# Release Patterns

Modular bash recipes for adapting `templates/release-wizard.sh` to a target repository. Read only the sections matching the repository surveyed in Phase 1.

## 1. Version files & lockfiles

Replace `read_manifest_version`, `bump_manifest_version`, and the staged manifest list (`git add ...` in `stage_prepare`). Keep edits portable across Linux, macOS/BSD, and Git Bash on Windows (use `awk` + `mktemp` instead of GNU-only `sed -i`).

### Node (`package.json` + lockfile)

```bash
read_manifest_version() {
  node -p "require('./package.json').version"
}

bump_manifest_version() {
  if [[ "$(read_manifest_version)" != "$VERSION" ]]; then
    run_logged "Bumping package.json" npm version "$VERSION" --no-git-tag-version
  fi
}
```

Stage `package.json`, `CHANGELOG.md`, and whichever lockfile exists (`package-lock.json`, `pnpm-lock.yaml`, `bun.lock`, or `bun.lockb`). Note that `npm version` executes `preversion`/`version`/`postversion` scripts if defined and refreshes `package-lock.json`; for `pnpm` or `bun`, update `package.json` via `node -e` and run `run_logged "Refreshing lockfile" pnpm install --lockfile-only` or `run_logged "Refreshing lockfile" bun install --lockfile-only`.

### Rust / Cargo (`Cargo.toml` + `Cargo.lock`)

For workspace crates (`[workspace.package].version`):

```bash
read_manifest_version() {
  awk '
    /^\[workspace\.package\]/ { in_sec = 1; next }
    /^\[/ { in_sec = 0 }
    in_sec && !found && /^version[[:space:]]*=/ {
      sub(/^[^=]*=[[:space:]]*["'\'']/, "")
      sub(/["'\''].*$/, "")
      print
      found = 1
    }
    END { if (!found) exit 1 }
  ' Cargo.toml
}

bump_manifest_version() {
  if [[ "$(read_manifest_version)" != "$VERSION" ]]; then
    local tmp
    tmp="$(mktemp)"
    register_tmp "$tmp"
    awk -v v="$VERSION" '
      /^\[workspace\.package\]/ { in_sec = 1; print; next }
      /^\[/ { in_sec = 0 }
      in_sec && !done && /^version[[:space:]]*=/ {
        sub(/["'\''][^"'\'']*["'\'']/, "\"" v "\"")
        done = 1
      }
      { print }
      END { if (!done) exit 2 }
    ' Cargo.toml > "$tmp" || return 1
    cat "$tmp" > Cargo.toml
    rm -f "$tmp"
  fi
  [[ "$(read_manifest_version)" == "$VERSION" ]] || return 1
  run_logged "Syncing Cargo.lock" cargo metadata --format-version 1 --offline
}
```

For single-package crates, swap `[workspace\.package]` for `[package]`. Always stage both `Cargo.toml` and `Cargo.lock`.

### Python (`pyproject.toml`, Python 3.11+ for `tomllib`)

```bash
read_manifest_version() {
  python3 -c 'import tomllib; print(tomllib.load(open("pyproject.toml","rb"))["project"]["version"])'
}
```

Refresh `uv.lock` (`run_logged "Refreshing uv.lock" uv lock`) or `poetry.lock` (`run_logged "Refreshing poetry.lock" poetry lock` on Poetry 2.0+; Poetry 1.x uses `poetry lock --no-update`) when tracked in git, and stage it alongside `pyproject.toml`.

## 2. Protected `main` / `no-commit-to-branch` hooks (Worktree pattern)

When a pre-commit hook or branch rule rejects direct commits on `main`/`master`, prepare the release commit inside a temporary `git worktree`, run any `run_post_bump_checks` there **before** tagging or fast-forwarding `$DEFAULT_BRANCH`, and only then merge back into `$ROOT`:

```bash
# Always initialize state used under `set -u`.
ON_MAIN=0
WORKTREE=""
WORKTREE_BRANCH=""
MANIFEST_FILES=(CHANGELOG.md Cargo.toml Cargo.lock) # CUSTOMIZE

cleanup_worktree_hint() {
  if [[ -n "${WORKTREE:-}" && -d "$WORKTREE" ]]; then
    note "  temp worktree: $WORKTREE"
    # Remove any symlinked build cache (e.g., Rust target/) before removing the worktree.
    note "  cleanup:       ([[ -L \"$WORKTREE/target\" ]] && rm -f \"$WORKTREE/target\") && git worktree remove --force \"$WORKTREE\""
  fi
}

die() {
  printf '\n  %s✗ %s%s\n' "$RED" "$1" "$RESET" >&2
  cleanup_worktree_hint >&2
  exit 1
}

# Inside stage_preflight (after DEFAULT_BRANCH matches HEAD):
if [[ "$branch" == "main" || "$branch" == "master" ]]; then
  ON_MAIN=1
  note "On $branch: release commit will run in a temporary worktree before fast-forwarding $branch."
fi

# Inside stage_prepare:
BASE_HEAD="$(git rev-parse HEAD)"
if (( ON_MAIN )); then
  WORKTREE="$(mktemp -d "${TMPDIR:-/tmp}/release-v$VERSION.XXXXXX")"
  if (( USE_RELEASE_BRANCH )); then
    WORKTREE_BRANCH="$BRANCH"
    if (( CLEAN_STALE_BRANCH )); then
      git branch -D "$BRANCH" >/dev/null || fail_prepare "Failed to delete stale local branch $BRANCH."
      CLEAN_STALE_BRANCH=0
    fi
  else
    WORKTREE_BRANCH="tmp/release-v$VERSION-$$"
  fi
  git worktree add -b "$WORKTREE_BRANCH" "$WORKTREE" HEAD >/dev/null ||
    fail_prepare "Could not create temporary worktree at $WORKTREE."
  [[ -d "$ROOT/target" ]] && ln -s "$ROOT/target" "$WORKTREE/target"
  cd "$WORKTREE" || fail_prepare "Could not enter temporary worktree."
fi

CHECK_LOG="/tmp/release-prepare-v$VERSION.log"
: > "$CHECK_LOG"
bump_manifest_version || fail_prepare "Failed to bump manifest version."
has_changelog_version "$VERSION" || cut_changelog

git add "${MANIFEST_FILES[@]}" || fail_prepare "Failed to stage release files."
step "Creating release commit..."
if ! git commit -m "chore(release): v$VERSION"; then
  if [[ -n "$(git diff --name-only)" ]]; then
    note "Hooks reformatted files; retrying commit once."
    git add "${MANIFEST_FILES[@]}" || fail_prepare "Failed to re-stage reformatted files."
    git commit -m "chore(release): v$VERSION" || fail_prepare "Release commit failed."
  else
    fail_prepare "Release commit failed."
  fi
fi
RELEASE_COMMIT="$(git rev-parse --short HEAD)"

CHECK_LOG="/tmp/release-post-check-v$VERSION.log"
: > "$CHECK_LOG"
if ! run_post_bump_checks; then
  # $DEFAULT_BRANCH in $ROOT is untouched because fast-forward has not run yet.
  cd "$ROOT" || true
  DEPLOY_STATUS="post_checks_failed"
  finish_release
  exit 1
fi

if (( CLEAN_STALE_TAG )); then
  git tag -d "v$VERSION" >/dev/null || fail_prepare "Failed to delete stale local tag v$VERSION."
  CLEAN_STALE_TAG=0
fi

local section subject tag_message
section="$(changelog_section "$VERSION")"
subject="$(first_changelog_bullet "$VERSION")"
[[ -n "$subject" ]] || subject="Release v$VERSION"
tag_message="$(mktemp)"
register_tmp "$tag_message"
printf '%s\n\n%s\n' "$subject" "$section" > "$tag_message"
git tag -a "v$VERSION" -F "$tag_message" --cleanup=verbatim || fail_prepare "Failed to create tag v$VERSION."
rm -f "$tag_message"
CREATED_TAG=1

if (( ON_MAIN )); then
  cd "$ROOT" || fail_prepare "Could not return to $ROOT."
  git merge --ff-only "$WORKTREE_BRANCH" || fail_prepare "Failed to fast-forward $DEFAULT_BRANCH."
  [[ -L "$WORKTREE/target" ]] && rm -f "$WORKTREE/target"
  if git worktree remove "$WORKTREE"; then
    WORKTREE=""
  else
    SKIPPED+=("remove temp worktree: $WORKTREE")
  fi
  if (( USE_RELEASE_BRANCH )); then
    CREATED_BRANCH=1
  else
    git branch -D "$WORKTREE_BRANCH" >/dev/null 2>&1 || SKIPPED+=("delete temp branch: $WORKTREE_BRANCH")
  fi
elif (( USE_RELEASE_BRANCH )); then
  git branch "$BRANCH" HEAD || fail_prepare "Failed to create branch $BRANCH."
  CREATED_BRANCH=1
fi
```

When `ON_MAIN=0`, `git branch "$BRANCH" HEAD` keeps the user checked out on `$DEFAULT_BRANCH` and avoids the `(( ! ON_MAIN )) && ...` non-zero exit status trap. Call `cleanup_worktree_hint` inside `finish_release` for `prepare_failed` and `post_checks_failed` as well.

If `USE_RELEASE_BRANCH=1` and a confirmed stale local `$BRANCH` already exists when `ON_MAIN=1`, delete `$BRANCH` (`git branch -D "$BRANCH"`) only after `run_release_checks` passed and right before `git worktree add -b "$BRANCH"`.

## 3. Pre-mutation vs post-bump checks

- **Default (`run_release_checks` in `stage_gate`)**: run tests, lint, typecheck, and builds that do not require the bumped manifest version **before** `stage_prepare`. Any failure leaves git completely untouched so re-running the same version works immediately.
- **Post-bump exception (`run_post_bump_checks` in `stage_prepare`)**: use only when a verifier asserts that manifest version, changelog header, and `HEAD` commit match (for example `npm run release -- --check-only` paired with `--verified-head`). Running it before `git tag` and before `git merge --ff-only` (in worktree mode) keeps `$DEFAULT_BRANCH` and local tag/branch refs clean on failure.
- Remember: Bash disables `set -e` inside functions invoked by `if ! fn; then`. Chain every command inside `run_release_checks` and `run_post_bump_checks` with `&&` (or explicit `|| return 1`).
- **Live progress:** Wrap each test, lint, typecheck, compile, build, and lockfile command in `run_logged "Label" <cmd>` instead of silent `>/dev/null` or bare `>"$CHECK_LOG" 2>&1`. Truncate `: > "$CHECK_LOG"` at the start of each stage/phase so retries never surface stale output; `run_logged` displays a spinner, elapsed time, and latest log line on TTYs (15s heartbeats on non-TTY, full `tee -a` stream with `--verbose`), appends every command under a `==> Label` header in `$CHECK_LOG`, and records `LAST_LOG` on failure so `finish_release` prints the log tail. Keep `git commit` and `git push` foreground so hook output and passphrase prompts stay interactive.

## 4. Changelog, branch & tag-prefix variations

- **Keep a Changelog (`## [Unreleased]`)**: use `cut_changelog` from the template. It validates `## [Unreleased]` exists and stops before the next `## [` heading or EOF reference-link block (`[Unreleased]: ...`).
- **No `CHANGELOG.md`**: omit `stage_changelog`, pass generated commit notes (`git log --oneline "$range"`) directly into the annotated tag body, and create GitHub releases with `--generate-notes` or `--notes-from-tag`.
- **Auto-drafted entries**: when `CHANGELOG.md` exists without `## [Unreleased]`, generate categorized entries (`feat`, `fix`, `perf`) into a temporary section, open `${EDITOR:-vi}` unless `--yes` is set, then preview before `stage_gate`.
- **Opt-in `release/vX.Y.Z` branches**: leave `USE_RELEASE_BRANCH=0` unless the repository maintains release branches. When set to `1`, the template checks remote/local collisions, confirms stale local cleanup, creates `$BRANCH` after post-bump checks pass, and pushes it atomically with `$DEFAULT_BRANCH` and `v$VERSION`.
- **No `v` prefix**: when tags use bare SemVer (`1.2.0`), drop every hardcoded `v` literal across `last_tag`, `propose_version`, `validate_version`, `build_compare_url`, `stage_version`, `stage_gate`, `stage_prepare` (`git tag`), `PUSH_REFS`, `stage_deploy` (`gh release create`), `finish_release`, and `run_wizard` (e.g., `tag=v$VERSION`).

## 5. Publish targets & tag-triggered CI

- **GitHub Release only**: `gh release create "v$VERSION" --title "v$VERSION" --notes-from-tag`
- **GitHub Release + built artifacts**: build into `dist/` (ignored or outside git), collect regular files explicitly so directories or an empty `dist/` fail cleanly:
  ```bash
  assets=()
  while IFS= read -r f; do assets+=("$f"); done < <(find dist -maxdepth 1 -type f | sort)
  [[ -f SHA256SUMS ]] && assets+=(SHA256SUMS)
  (( ${#assets[@]} )) || die "No release assets found in dist/."
  gh release create "v$VERSION" "${assets[@]}" --title "v$VERSION" --notes-from-tag
  ```
- **Tag-triggered GitHub Actions**: push the refs in `stage_push`, then omit `stage_deploy` or watch the triggered run (`gh run watch`).
- **`workflow_dispatch` fallback**: `gh workflow run release.yml -f tag="v$VERSION"`.
- **Package registries**: set `CHECK_LOG="/tmp/release-publish-v$VERSION.log"` and `: > "$CHECK_LOG"`, then run `run_logged "Publishing package" npm publish` (or `cargo publish` / `uv publish`) inside `stage_deploy`, keeping `finish_release`'s `failed` retry command aligned with what is already pushed.
