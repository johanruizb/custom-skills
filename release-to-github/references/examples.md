# Release Wizard Examples

Two calibrated implementations showing how `templates/release-wizard.sh` adapts from a minimal single-package repository to a multi-target desktop application.

## Example 1: Standard Node / CLI Repo (`package.json` + `gh release create`)

For a simple repository with `package.json`, `package-lock.json`, `CHANGELOG.md` (`## [Unreleased]`), `npm test`, and GitHub Releases (no worktree workaround, no external builders):

```bash
read_manifest_version() {
  node -p "require('./package.json').version"
}

bump_manifest_version() {
  if [[ "$(read_manifest_version)" != "$VERSION" ]]; then
    npm version "$VERSION" --no-git-tag-version >/dev/null
  fi
}

stage_preflight() {
  stage "Preflight"
  say "Checking clean tree, Node toolchain, and GitHub CLI auth."

  local branch dirty
  branch="$(git symbolic-ref --quiet --short HEAD || true)"
  [[ -n "$branch" ]] || die "HEAD is detached."
  DEFAULT_BRANCH="$branch"

  dirty="$(git status --porcelain)"
  [[ -z "$dirty" ]] || die "Working tree is dirty. Commit or stash changes first."

  for file in package.json CHANGELOG.md; do
    [[ -f "$file" ]] || die "Missing $file."
  done
  for cmd in git gh node npm; do
    command -v "$cmd" >/dev/null 2>&1 || die "Missing $cmd in PATH."
  done
  gh auth status >/dev/null 2>&1 || die "Run: gh auth login"
}

stage_prepare() {
  stage "Prepare commit, tag & branch"
  bump_manifest_version
  grep -q "^## \[$VERSION\]" CHANGELOG.md || cut_changelog

  git add package.json CHANGELOG.md
  [[ -f package-lock.json ]] && git add package-lock.json
  git commit -m "chore(release): v$VERSION"
  git branch "$BRANCH" HEAD

  local section subject tag_message
  section="$(changelog_section "$VERSION")"
  subject="$(changelog_section "$VERSION" | grep -m1 '^- ' | sed 's/^- //' || true)"
  [[ -n "$subject" ]] || subject="Release v$VERSION"
  tag_message="$(mktemp)"
  printf '%s\n\n%s\n' "$subject" "$section" > "$tag_message"
  git tag -a "v$VERSION" -F "$tag_message" --cleanup=verbatim
  rm -f "$tag_message"
}

stage_gate() {
  stage "Final gate"
  CHECK_LOG="/tmp/release-check-v$VERSION.log"
  say "Running npm test (log: $CHECK_LOG)..."
  if ! npm test >"$CHECK_LOG" 2>&1; then
    DEPLOY_STATUS="checks_failed"
    finish_release
    exit 1
  fi
  (( ASSUME_YES )) || confirm "Push $DEFAULT_BRANCH, $BRANCH, tag v$VERSION and publish?" || {
    DEPLOY_STATUS="skipped"
    finish_release
    exit 0
  }
}
```

---

## Example 2: Multi-Target Tauri / Rust + Node App (`greenhouse-launcher`)

Real-world pattern from `greenhouse-launcher/scripts/release-wizard.sh` solving five hard repo constraints in code instead of relying on an agent to remember them:

1. **Workspace version + lockfile**: version lives only in `[workspace.package].version` of `Cargo.toml`; `cargo metadata --format-version 1 --offline` refreshes `Cargo.lock` and verifies all workspace crates match `$VERSION`.
2. **Host toolchain & secret preflight**: checks `pre-commit` hook installation, `docker -c default info`, `makensis`, `cargo-xwin`, `rustup` Windows target, `.env`, `node_modules/.bin/vitest`, and `node scripts/release.mjs --check-secrets`.
3. **Pre-commit `no-commit-to-branch` on `main`**: creates a temporary `git worktree`, symlinks `target/` so Rust hooks do not recompile from scratch, commits with one automatic retry if hooks reformat files, tags with `--cleanup=verbatim`, fast-forwards `main`, and removes the worktree.
4. **Logs outside the repo**: `npm run release -- --check-only` logs to `/tmp/greenhouse-check-v$VERSION.log` and `npm run release -- --verified-head <sha>` logs to `/tmp/greenhouse-release-v$VERSION.log`, because `npm run release` aborts if any untracked log dirties the tree.
5. **Actionable failure states**: `finish_release` branches on `ok`, `failed`, `checks_failed`, and `skipped`, printing exact recovery commands (e.g., `npm run release` or `gh release edit v$VERSION --draft=false --latest`).

Key customized stages from `greenhouse-launcher`:

```bash
stage_preflight() {
  stage "Preflight"
  say "Verifying host toolchain, hooks, and release secrets."

  local branch dirty hook cmd file
  branch="$(git symbolic-ref --quiet --short HEAD || true)"
  [[ -n "$branch" ]] || die "HEAD is detached."
  if [[ "$branch" == "main" || "$branch" == "master" ]]; then
    ON_MAIN=1
    DEFAULT_BRANCH="$branch"
    note "On $branch: release commit uses a temporary worktree and fast-forwards $branch."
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
  rustup target list --installed | grep -qx 'x86_64-pc-windows-msvc' ||
    die "Missing Rust target x86_64-pc-windows-msvc."
  gh auth status >/dev/null 2>&1 || die "Run: gh auth login"
  [[ -f .env ]] || die "Missing production .env."
  [[ -x node_modules/.bin/vitest ]] || die "Run: npm ci"
  node scripts/release.mjs --check-secrets || exit 1
}

stage_prepare() {
  stage "Commit, tag & branch"
  if (( ON_MAIN )); then
    WORKTREE="$(mktemp -d "${TMPDIR:-/tmp}/greenhouse-release-v$VERSION.XXXXXX")"
    git worktree add -b "$BRANCH" "$WORKTREE" HEAD >/dev/null || die "Failed to create worktree."
    [[ -d "$ROOT/target" ]] && ln -s "$ROOT/target" "$WORKTREE/target"
    cd "$WORKTREE"
  fi

  if [[ "$(read_cargo_version)" != "$VERSION" ]]; then
    sed -i "/^\[workspace\.package\]/,/^\[/ s/^version = \".*\"/version = \"$VERSION\"/" Cargo.toml
  fi
  cargo metadata --format-version 1 --offline >/dev/null 2>/tmp/greenhouse-cargo-metadata.err ||
    die "cargo metadata failed."
  grep -q "^## \[$VERSION\]" CHANGELOG.md || cut_changelog

  git add Cargo.toml Cargo.lock CHANGELOG.md
  if ! git commit -m "chore(release): v$VERSION"; then
    git add Cargo.toml Cargo.lock CHANGELOG.md
    git commit -m "chore(release): v$VERSION" || die "Release commit failed."
  fi
  (( ! ON_MAIN )) && git switch -c "$BRANCH"

  local section subject tag_message
  section="$(changelog_section "$VERSION")"
  subject="$(changelog_section "$VERSION" | grep -m1 '^- ' | sed 's/^- //' || true)"
  [[ -n "$subject" ]] || subject="Greenhouse v$VERSION"
  tag_message="$(mktemp)"
  printf '%s\n\n%s\n' "$subject" "$section" > "$tag_message"
  git tag -a "v$VERSION" -F "$tag_message" --cleanup=verbatim
  rm -f "$tag_message"

  if (( ON_MAIN )); then
    cd "$ROOT"
    git merge --ff-only "$BRANCH" || die "Failed to fast-forward $DEFAULT_BRANCH."
    [[ -L "$WORKTREE/target" ]] && rm -f "$WORKTREE/target"
    git worktree remove "$WORKTREE" && WORKTREE="" || SKIPPED+=("remove temp worktree: $WORKTREE")
  fi
}

stage_gate() {
  stage "Final gate"
  CHECK_LOG="/tmp/greenhouse-check-v$VERSION.log"
  if ! npm run release -- --check-only 2>&1 | tee "$CHECK_LOG"; then
    DEPLOY_STATUS="checks_failed"
    finish_release
    exit 1
  fi
  (( ASSUME_YES )) || confirm "Push branch, tag, and $DEFAULT_BRANCH, and publish?" || {
    DEPLOY_STATUS="skipped"
    finish_release
    exit 0
  }
}

stage_deploy() {
  stage "Build & publish"
  LOG_FILE="/tmp/greenhouse-release-v$VERSION.log"
  local verified_head
  verified_head="$(git rev-parse HEAD)"
  if npm run release -- --verified-head "$verified_head" 2>&1 | tee "$LOG_FILE"; then
    DEPLOY_STATUS="ok"
    RELEASE_URL="$(gh release view "v$VERSION" --json url --jq .url 2>/dev/null || true)"
  else
    DEPLOY_STATUS="failed"
  fi
}
```
