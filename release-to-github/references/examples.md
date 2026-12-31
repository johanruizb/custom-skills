# Release Wizard Examples

Two calibrated implementations showing how `templates/release-wizard.sh` adapts from a minimal single-package repository (pre-mutation checks, no release branch) to a multi-target desktop application (protected `main` worktree, opt-in release branch, post-bump verifier).

## Example 1: Standard Node / CLI Repo (`package.json` + `gh release create`)

Minimal repository with `package.json`, `package-lock.json`, `CHANGELOG.md` (`## [Unreleased]`), `npm test`, and GitHub Releases (`USE_RELEASE_BRANCH=0`, no worktree workaround). Because `npm test` runs in `stage_gate` **before** `stage_prepare`, a failing test or declined confirmation leaves git completely clean for retrying the same version.

```bash
USE_RELEASE_BRANCH=0

read_manifest_version() {
  node -p "require('./package.json').version"
}

bump_manifest_version() {
  if [[ "$(read_manifest_version)" != "$VERSION" ]]; then
    run_logged "Bumping package.json" npm version "$VERSION" --no-git-tag-version
  fi
}

# Wrap commands in run_logged and chain with && (set -e is disabled inside `if ! fn; then`).
run_release_checks() {
  run_logged "Running npm test" npm test
}

stage_preflight() {
  stage "Preflight"
  say "Checking branch, clean tree, remote sync, Node toolchain, and GitHub CLI auth."

  local branch dirty local_head remote_head file cmd
  branch="$(git symbolic-ref --quiet --short HEAD || true)"
  [[ -n "$branch" ]] || die "HEAD is detached."

  DEFAULT_BRANCH="$(detect_default_branch)"
  [[ -n "$DEFAULT_BRANCH" ]] || die "Set EXPECTED_BRANCH in scripts/release-wizard.sh."
  [[ "$branch" == "$DEFAULT_BRANCH" ]] || die "On branch '$branch'; switch to '$DEFAULT_BRANCH'."

  dirty="$(git status --porcelain)"
  [[ -z "$dirty" ]] || die "Working tree is dirty. Commit or stash changes first."

  for file in package.json CHANGELOG.md; do
    [[ -f "$file" ]] || die "Missing $file."
  done
  for cmd in git gh node npm; do
    command -v "$cmd" >/dev/null 2>&1 || die "Missing $cmd in PATH."
  done
  gh auth status >/dev/null 2>&1 || die "Run: gh auth login"

  remote_head="$(git ls-remote origin "refs/heads/$DEFAULT_BRANCH" | awk 'NR == 1 { print $1 }')" ||
    die "Could not query origin/$DEFAULT_BRANCH."
  if [[ -n "$remote_head" ]]; then
    local_head="$(git rev-parse HEAD)"
    if [[ "$remote_head" != "$local_head" ]]; then
      git cat-file -e "${remote_head}^{commit}" 2>/dev/null &&
        git merge-base --is-ancestor "$remote_head" HEAD ||
        die "Local $DEFAULT_BRANCH is behind or diverged from origin/$DEFAULT_BRANCH."
    fi
  fi
}

stage_gate() {
  stage "Checks & gate"
  CHECK_LOG="/tmp/release-check-v$VERSION.log"
  : > "$CHECK_LOG"
  say "Running pre-release checks before modifying git (log: $CHECK_LOG)"
  if ! run_release_checks; then
    DEPLOY_STATUS="checks_failed"
    finish_release
    exit 1
  fi
  (( ASSUME_YES )) || confirm "Prepare commit and tag, push $DEFAULT_BRANCH, and publish v$VERSION?" || {
    DEPLOY_STATUS="skipped"
    finish_release
    exit 0
  }
}

stage_prepare() {
  stage "Prepare commit & tag"
  BASE_HEAD="$(git rev-parse HEAD)"
  CHECK_LOG="/tmp/release-prepare-v$VERSION.log"
  : > "$CHECK_LOG"
  bump_manifest_version || fail_prepare "Failed to bump package.json."
  has_changelog_version "$VERSION" || cut_changelog

  git add package.json CHANGELOG.md || fail_prepare "Failed to stage release files."
  if [[ -f package-lock.json ]]; then
    git add package-lock.json || fail_prepare "Failed to stage package-lock.json."
  fi
  git commit -m "chore(release): v$VERSION" || fail_prepare "Release commit failed."
  RELEASE_COMMIT="$(git rev-parse --short HEAD)"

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
}
```

---

## Example 2: Multi-Target Tauri / Rust + Node App (`greenhouse-launcher`)

Exception pattern where a verifier (`npm run release -- --check-only`) checks the bumped commit before `npm run release -- --verified-head <sha>` builds and publishes:

1. **Workspace version + lockfile**: version lives in `[workspace.package].version` of `Cargo.toml`, edited portably with `awk` + `mktemp`, then verified and synced with `cargo metadata --format-version 1 --offline`.
2. **Host toolchain & secret preflight**: checks `pre-commit` hook installation, `docker -c default info`, `makensis`, `cargo-xwin`, `rustup` Windows target, `.env`, `node_modules/.bin/vitest`, and `node scripts/release.mjs --check-secrets`.
3. **Pre-commit `no-commit-to-branch` on `main` + post-bump verifier**: creates a temporary `git worktree` (symlinking `target/`), commits with one retry only when hooks reformatted files, runs `run_post_bump_checks` (`--check-only`) **inside the worktree before** creating the tag/release branch or fast-forwarding `main`. A failed `--check-only` leaves `main` untouched.
4. **Live progress & logs outside the repo**: runs lockfile sync, `--check-only`, and `--verified-head` through `run_logged` (spinner, elapsed time, latest line on TTY; `--verbose` streams full output via `tee -a`), storing logs at `/tmp/greenhouse-prepare-v$VERSION.log`, `/tmp/greenhouse-check-v$VERSION.log`, and `/tmp/greenhouse-release-v$VERSION.log` so `finish_release` prints the failing log tail.
5. **Opt-in release branch**: sets `USE_RELEASE_BRANCH=1` because this repo explicitly maintains `release/vX.Y.Z`.

Key customized state and stages:

```bash
USE_RELEASE_BRANCH=1
ON_MAIN=0
WORKTREE=""
MANIFEST_FILES=(Cargo.toml Cargo.lock CHANGELOG.md)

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

run_post_bump_checks() {
  run_logged "Running post-bump checks" npm run release -- --check-only
}

stage_preflight() {
  stage "Preflight"
  say "Verifying branch, host toolchain, hooks, and release secrets."

  local branch dirty hook cmd file remote_head local_head
  branch="$(git symbolic-ref --quiet --short HEAD || true)"
  [[ -n "$branch" ]] || die "HEAD is detached."
  DEFAULT_BRANCH="$(detect_default_branch)"
  [[ -n "$DEFAULT_BRANCH" ]] || die "Set EXPECTED_BRANCH in scripts/release-wizard.sh."
  [[ "$branch" == "$DEFAULT_BRANCH" ]] || die "On branch '$branch'; switch to '$DEFAULT_BRANCH'."
  if [[ "$branch" == "main" || "$branch" == "master" ]]; then
    ON_MAIN=1
    note "On $branch: release commit runs in a temporary worktree before fast-forwarding $branch."
  fi

  dirty="$(git status --porcelain)"
  if [[ -n "$dirty" ]]; then
    printf '%s\n' "$dirty" | sed 's/^/    /'
    die "Working tree is not clean."
  fi

  for file in Cargo.toml Cargo.lock CHANGELOG.md .release/config.json; do
    [[ -f "$file" ]] || die "Missing $file."
  done
  hook="$(git rev-parse --git-path hooks/pre-commit)"
  [[ -x "$hook" ]] || die "Pre-commit hook not installed. Run: pre-commit install"

  for cmd in git gh docker makensis cargo-xwin rustup node npm cargo; do
    command -v "$cmd" >/dev/null 2>&1 || die "Missing $cmd in PATH."
  done
  docker -c default info >/dev/null 2>&1 || die "Docker default context is not running."
  rustup target list --installed | awk '$0 == "x86_64-pc-windows-msvc" { found = 1 } END { exit !found }' ||
    die "Missing Rust target x86_64-pc-windows-msvc."
  gh auth status >/dev/null 2>&1 || die "Run: gh auth login"
  [[ -f .env ]] || die "Missing production .env."
  [[ -x node_modules/.bin/vitest ]] || die "Run: npm ci"
  node scripts/release.mjs --check-secrets || die "Secret check failed."

  remote_head="$(git ls-remote origin "refs/heads/$DEFAULT_BRANCH" | awk 'NR == 1 { print $1 }')" ||
    die "Could not query origin/$DEFAULT_BRANCH."
  if [[ -n "$remote_head" ]]; then
    local_head="$(git rev-parse HEAD)"
    if [[ "$remote_head" != "$local_head" ]]; then
      git cat-file -e "${remote_head}^{commit}" 2>/dev/null &&
        git merge-base --is-ancestor "$remote_head" HEAD ||
        die "Local $DEFAULT_BRANCH is behind or diverged from origin/$DEFAULT_BRANCH."
    fi
  fi
}

stage_prepare() {
  stage "Commit, verify, tag & branch"
  BASE_HEAD="$(git rev-parse HEAD)"

  if (( ON_MAIN )); then
    if (( CLEAN_STALE_BRANCH )); then
      git branch -D "$BRANCH" >/dev/null || fail_prepare "Failed to delete stale local branch $BRANCH."
      CLEAN_STALE_BRANCH=0
    fi
    WORKTREE="$(mktemp -d "${TMPDIR:-/tmp}/greenhouse-release-v$VERSION.XXXXXX")"
    git worktree add -b "$BRANCH" "$WORKTREE" HEAD >/dev/null || fail_prepare "Failed to create worktree."
    [[ -d "$ROOT/target" ]] && ln -s "$ROOT/target" "$WORKTREE/target"
    cd "$WORKTREE" || fail_prepare "Could not enter worktree."
  fi

  CHECK_LOG="/tmp/greenhouse-prepare-v$VERSION.log"
  : > "$CHECK_LOG"
  bump_manifest_version || fail_prepare "Failed to bump Cargo.toml / Cargo.lock."
  has_changelog_version "$VERSION" || cut_changelog

  git add "${MANIFEST_FILES[@]}" || fail_prepare "Failed to stage release files."
  step "Creating release commit..."
  if ! git commit -m "chore(release): v$VERSION"; then
    if [[ -n "$(git diff --name-only)" ]]; then
      git add "${MANIFEST_FILES[@]}" || fail_prepare "Failed to re-stage reformatted files."
      git commit -m "chore(release): v$VERSION" || fail_prepare "Release commit failed."
    else
      fail_prepare "Release commit failed."
    fi
  fi
  RELEASE_COMMIT="$(git rev-parse --short HEAD)"

  CHECK_LOG="/tmp/greenhouse-check-v$VERSION.log"
  : > "$CHECK_LOG"
  if ! run_post_bump_checks; then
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
  [[ -n "$subject" ]] || subject="Greenhouse v$VERSION"
  tag_message="$(mktemp)"
  register_tmp "$tag_message"
  printf '%s\n\n%s\n' "$subject" "$section" > "$tag_message"
  git tag -a "v$VERSION" -F "$tag_message" --cleanup=verbatim || fail_prepare "Failed to create tag v$VERSION."
  rm -f "$tag_message"
  CREATED_TAG=1

  if (( ON_MAIN )); then
    cd "$ROOT" || fail_prepare "Could not return to $ROOT."
    git merge --ff-only "$BRANCH" || fail_prepare "Failed to fast-forward $DEFAULT_BRANCH."
    CREATED_BRANCH=1
    [[ -L "$WORKTREE/target" ]] && rm -f "$WORKTREE/target"
    git worktree remove "$WORKTREE" && WORKTREE="" || SKIPPED+=("remove temp worktree: $WORKTREE")
  else
    if (( CLEAN_STALE_BRANCH )); then
      git branch -D "$BRANCH" >/dev/null || fail_prepare "Failed to delete stale local branch $BRANCH."
      CLEAN_STALE_BRANCH=0
    fi
    git branch "$BRANCH" HEAD || fail_prepare "Failed to create branch $BRANCH."
    CREATED_BRANCH=1
  fi
}

stage_deploy() {
  stage "Build & publish"
  CHECK_LOG="/tmp/greenhouse-release-v$VERSION.log"
  : > "$CHECK_LOG"
  local verified_head
  verified_head="$(git rev-parse HEAD)"
  if run_logged "Building & publishing v$VERSION" npm run release -- --verified-head "$verified_head"; then
    DEPLOY_STATUS="ok"
    RELEASE_URL="$(gh release view "v$VERSION" --json url --jq .url 2>/dev/null || true)"
  else
    DEPLOY_STATUS="failed"
    note "Release log: $CHECK_LOG"
  fi
}
```

Include `cleanup_worktree_hint` and the `die()` override from `references/release-patterns.md` (printing `cleanup_worktree_hint` in `finish_release` for `prepare_failed` and `post_checks_failed`), and update `stage_gate`'s summary label (`GitHub Release v$VERSION`) and `finish_release`'s `failed` retry hint to match `npm run release -- --verified-head`. `finish_release` already prints the failing log tail from `LAST_LOG`.
