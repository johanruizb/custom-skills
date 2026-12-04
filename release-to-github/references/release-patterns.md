# Release Patterns

Modular bash recipes for adapting `templates/release-wizard.sh` to a target repository. Read only the sections matching the repository surveyed in Phase 1.

## 1. Version files & lockfiles

Replace `read_manifest_version`, `bump_manifest_version`, and the `git add` list in `stage_prepare`.

### Node (`package.json` + lockfile)

```bash
read_manifest_version() {
  node -p "require('./package.json').version"
}

bump_manifest_version() {
  if [[ "$(read_manifest_version)" != "$VERSION" ]]; then
    npm version "$VERSION" --no-git-tag-version >/dev/null
  fi
}
```

Stage `package.json`, `CHANGELOG.md`, and whichever lockfile exists (`package-lock.json`, `pnpm-lock.yaml`, `bun.lock`). For `pnpm` or `bun` without `npm version`, update `package.json` via `node -e` and run the package manager's lockfile refresh.

### Rust / Cargo (`Cargo.toml` + `Cargo.lock`)

For workspace crates (`[workspace.package].version`):

```bash
read_manifest_version() {
  awk '
    /^\[workspace\.package\]/ { in_sec = 1; next }
    /^\[/ { in_sec = 0 }
    in_sec && /^version[[:space:]]*=/ {
      gsub(/.*=[[:space:]]*"|".*/, ""); print; exit
    }
  ' Cargo.toml
}

bump_manifest_version() {
  if [[ "$(read_manifest_version)" != "$VERSION" ]]; then
    sed -i "/^\[workspace\.package\]/,/^\[/ s/^version = \".*\"/version = \"$VERSION\"/" Cargo.toml
  fi
  [[ "$(read_manifest_version)" == "$VERSION" ]] || die "Failed to update Cargo.toml to $VERSION."
  cargo metadata --format-version 1 --offline >/dev/null || die "cargo metadata failed; check Cargo.lock."
}
```

For single-package crates, swap `[workspace.package]` for `[package]`. Always stage both `Cargo.toml` and `Cargo.lock`.

### Python (`pyproject.toml`)

```bash
read_manifest_version() {
  python3 -c 'import tomllib; print(tomllib.load(open("pyproject.toml","rb"))["project"]["version"])'
}
```

Refresh `uv.lock` (`uv lock`) or `poetry.lock` (`poetry lock --no-update`) when tracked in git, and stage it alongside `pyproject.toml`.

## 2. Protected `main` / `no-commit-to-branch` hooks (Worktree pattern)

When a pre-commit hook or branch rule rejects direct commits on `main`/`master`, prepare the release commit inside a temporary `git worktree` on `release/vX.Y.Z`, create the tag there, then fast-forward `main` back in `$ROOT`:

```bash
WORKTREE=""

die() {
  printf '\n  ✗ %s\n' "$1" >&2
  if [[ -n "${WORKTREE:-}" && -d "$WORKTREE" ]]; then
    printf '  Temp worktree left intact: %s\n' "$WORKTREE" >&2
  fi
  exit 1
}

# Inside stage_preflight:
if [[ "$branch" == "main" || "$branch" == "master" ]]; then
  ON_MAIN=1
  DEFAULT_BRANCH="$branch"
  note "On $branch: release commit will run in a temporary worktree and fast-forward $branch."
fi

# Inside stage_prepare:
if (( ON_MAIN )); then
  WORKTREE="$(mktemp -d "${TMPDIR:-/tmp}/release-v$VERSION.XXXXXX")"
  git worktree add -b "$BRANCH" "$WORKTREE" HEAD >/dev/null ||
    die "Could not create temporary worktree at $WORKTREE."
  [[ -d "$ROOT/target" ]] && ln -s "$ROOT/target" "$WORKTREE/target"
  cd "$WORKTREE"
fi

# ... bump manifest, cut changelog, git add ...
if ! git commit -m "chore(release): v$VERSION"; then
  note "Hooks may have reformatted files; retrying commit once."
  git add CHANGELOG.md <manifest-files>
  git commit -m "chore(release): v$VERSION" || die "Commit failed. Fix and commit manually."
fi
(( ! ON_MAIN )) && git switch -c "$BRANCH"

# ... create annotated tag -a "v$VERSION" -F "$tag_message" --cleanup=verbatim ...

if (( ON_MAIN )); then
  cd "$ROOT"
  git merge --ff-only "$BRANCH" || die "Failed to fast-forward $DEFAULT_BRANCH to $BRANCH."
  [[ -L "$WORKTREE/target" ]] && rm -f "$WORKTREE/target"
  git worktree remove "$WORKTREE" && WORKTREE="" || SKIPPED+=("remove temp worktree: $WORKTREE")
fi
```

## 3. Changelog modes

- **Keep a Changelog (`## [Unreleased]`)**: use `cut_changelog` from the template. The header hash `(SHORT_HASH)` is the parent of the release commit (`HEAD` before `stage_prepare`), showing where the release's content ends.
- **No `CHANGELOG.md`**: omit `stage_changelog`, pass generated commit notes (`git log --oneline "$range"`) directly into the annotated tag body, and create GitHub releases with `--generate-notes` or `--notes-from-tag`.
- **Auto-drafted entries**: when `CHANGELOG.md` exists without `## [Unreleased]`, generate categorized entries (`feat`, `fix`, `perf`) into a temporary section, open `${EDITOR:-vi}` unless `--yes` is set, then preview before `stage_prepare`.

## 4. Publish targets & tag-triggered CI

- **GitHub Release only**: `gh release create "v$VERSION" --title "v$VERSION" --notes-from-tag`
- **GitHub Release + built artifacts**: build into `dist/` (outside tracked git paths or ignored), attach files plus `SHA256SUMS` (`gh release create "v$VERSION" dist/* SHA256SUMS --notes-from-tag`).
- **Tag-triggered GitHub Actions**: push the branch and tag in `stage_push`, then omit `stage_deploy` or watch the triggered run (`gh run watch`).
- **`workflow_dispatch` fallback**: `gh workflow run release.yml -f tag="v$VERSION"`.
- **Package registries**: run `npm publish` / `cargo publish` / `uv publish` inside `stage_deploy`, keeping `DEPLOY_STATUS="failed"` recovery instructions aligned with what is already pushed.

## 5. Pre-release & tag-prefix variations

- When tags have no `v` prefix (`1.2.0`), drop the `v` literal from `last_tag`, `validate_version`, `build_compare_url`, `git tag`, and `gh release create`.
- When the repository does not keep `release/vX.Y.Z` branches, omit `$BRANCH` creation and push only `$DEFAULT_BRANCH` and the tag.
