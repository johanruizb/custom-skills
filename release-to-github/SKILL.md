---
name: release-to-github
description: "Install, update, or run a project's bash release wizard (`scripts/release-wizard.sh`). Triggers: setting up automated releases ('instala release wizard', 'configura script de release'), updating a release script after pipeline changes ('update release wizard'), or cutting a release ('release to github')."
license: MIT
metadata:
  author: johanruizb, OpenCode
  version: "2.2.1"
  platforms: [linux, macos, windows]
  hermes:
    tags: [release, github, wizard, bash, changelog, semver, automation]
    related_skills: [wizard, git-commit, fork-pr]
---

# release-to-github

## Overview

Encode a repository's release rules once in a committed bash script (`scripts/release-wizard.sh`).

```
survey repo → scope stages → author from template & patterns → verify statically & hand off
```

- **Script as single source of truth:** Manifest bumps, lockfile syncs, checks, changelog cuts, and publish commands live in executable bash.
- **Retry-safe order:** Validation, pre-release checks, and confirmation run *before* `stage_prepare` mutates git.
- **Live progress:** Long checks, compiles, builds, lockfile syncs, and publish steps run through `run_logged` (spinner, elapsed time, and latest line on TTYs; 15s heartbeats on non-TTY; `--verbose` streams full output via `tee -a`), logging under `/tmp/` and printing the failing log tail in `finish_release`.
- **Read-only `--check`:** Exits right after `stage_changelog` with `CHECK_OK` without fetching or writing.

## When to Use

- **Install:** No release wizard exists (`"instala release wizard"`, `"configura script de release"`, `"set up releases"`).
- **Update:** `scripts/release-wizard.sh` exists and hooks, manifests, checks, or publish targets changed (`"update release wizard"`, `"fix release script"`).
- **Release request:** The user asks to cut a release (`/release-to-github`, `"release a new version"`).
  - No wizard installed: propose installing `scripts/release-wizard.sh` first so releases run deterministically.
  - Wizard installed: point the user to `./scripts/release-wizard.sh` (offer `./scripts/release-wizard.sh --check` or drafting `CHANGELOG.md` `## [Unreleased]` entries) instead of tagging and pushing manually.

Don't use when:

- Provisioning secrets, `.env`, or a non-release setup/migration wizard — use `wizard`.
- Committing working changes — use `git-commit`.
- Syncing a fork branch upstream — use `fork-pr`.

## Phase 1: Survey the Repository

Inspect the repository before asking questions:

1. **Existing release artifacts:** `scripts/release-wizard.sh` (or custom scripts), `.release/config.json`, `.release/conventions.md`, `.commit/`, and `package.json` release scripts. Fold documented `.release/` gotchas into preflight checks.
2. **Version sources & lockfiles:** `package.json` (`package-lock.json`, `pnpm-lock.yaml`, `bun.lock`, `bun.lockb`), `Cargo.toml` (`[workspace.package]` vs `[package]`, `Cargo.lock`), `pyproject.toml` (`uv.lock`, `poetry.lock`), `*.csproj`, `VERSION`, and `git tag --sort=-v:refname` (empty means initial-release support).
3. **Changelog format:** `CHANGELOG.md` (`## [Unreleased]`, reference links at EOF, prose language matching the repo) or automated changelog tooling.
4. **Git & hook rules:** Canonical default branch (`origin/HEAD`, `main`/`master`, or custom `EXPECTED_BRANCH`), whether the repo keeps `release/*` branches (opt-in; default is none), tag prefix (`v` vs bare SemVer), and `.pre-commit-config.yaml` / `.husky/` / `.githooks/` (specifically `no-commit-to-branch`).
5. **Checks & publish targets:** `.github/workflows/*.yml`, `publishConfig`, `.env*` (presence and key names only), required CLIs (`gh`, `docker`, `npm`, `cargo`, signing tools), and whether test/build checks run on pre-bump `HEAD` (default) or require the bumped commit (`run_post_bump_checks`).

Ask the user once only for conventions unsettled by files or `git` output: `release/vX.Y.Z` branch policy (default: none), publish targets, script path (`scripts/release-wizard.sh`), and prompt language.

**Completion criterion:** Every manifest, lockfile refresh, default branch, release-branch decision, tag prefix, check placement (pre-mutation vs post-bump), changelog mode, and publish command traces to an inspected file, `git` output, or an explicit user answer.

## Phase 2: Scope Stages & Confirm

Load the `wizard` skill (when installed) to align stage scoping and UX pacing. Map the release into focused, single-screen stages, omitting unused stages:

1. `Preflight` — branch matches `DEFAULT_BRANCH`, clean tree, read-only remote sync, required files/hooks/tools, and `gh auth status`.
2. `Version` — resolve last remote tag on `origin`, show commits, propose SemVer (`0.x`-aware), apply the remote-only collision gate, and handle confirmed cleanup of local-only leftover refs.
3. `Changelog` — preview `## [Unreleased]`, compute header hash and compare URL, confirm. (`--check` exits here with `CHECK_OK`.)
4. `Checks & gate` — run `run_release_checks` with live progress (`run_logged`, log under `/tmp/`), display release summary and changelog preview, and confirm before touching git.
5. `Prepare` — bump manifests/lockfiles, cut `CHANGELOG.md`, commit `chore(release): vX.Y.Z` (in a temporary worktree if `main` blocks direct commits), run optional `run_post_bump_checks` with live progress, clean confirmed stale local refs, tag (`--cleanup=verbatim`), and create `release/vX.Y.Z` only when `USE_RELEASE_BRANCH=1`.
6. `Push` — push `DEFAULT_BRANCH`, optional `release/vX.Y.Z`, and `refs/tags/vX.Y.Z` via `git push --atomic`.
7. `Publish` — run `gh release create`, registry publish, or project release script, capturing `RELEASE_URL`.

Show the ordered stage list, target path, `USE_RELEASE_BRANCH` choice, and CLI flags (`--check`, `--version X.Y.Z`, `--yes`, `--verbose`), and confirm before authoring.

**Completion criterion:** The user has confirmed the stage list, branch policy, script path, and publish actions.

## Phase 3: Author from Template & References

Copy and adapt `templates/release-wizard.sh` to the target path. Read only the matching sections of `references/release-patterns.md` (manifests, protected-branch worktree, post-bump checks, changelog/branch variations, publish targets) and calibrate complexity with `references/examples.md` (minimal Node CLI vs `greenhouse-launcher` post-bump worktree app).

Preserve these invariants:

- **Retry-safe order:** Keep `stage_gate` (`run_release_checks` + confirmation) ahead of `stage_prepare`. Use `run_post_bump_checks` only when a verifier asserts the bumped commit, and run it before tagging, branching, or fast-forwarding `DEFAULT_BRANCH`.
- **Remote-only collision gate:** Hard-block versions only when the tag, release branch (if enabled), or GitHub Release exists remotely on `origin`/GitHub. Treat local-only refs as recoverable: warn in `--check`, refuse deletion with exact cleanup commands in `--yes`, and confirm deferred replacement during `Prepare` interactively.
- **Opt-in release branches:** Keep `USE_RELEASE_BRANCH=0` unless Phase 1 or the user opts into `release/vX.Y.Z`.
- **Live progress & failure diagnostics:** Wrap every check, test, compile, build, lockfile sync, and long publish command in `run_logged "Label" <cmd>` (replace silent `>/dev/null` or bare `>"$CHECK_LOG" 2>&1`). Truncate `: > "$CHECK_LOG"` at the start of each stage/phase so retries never show stale output, keep all logs under `/tmp/` so the working tree stays clean, and let `finish_release` print the failing log tail (`LAST_LOG` / `CHECK_LOG`). Keep `git commit` and `git push` foreground so hook output and passphrase prompts stay interactive.
- **UX & prompt isolation:** Preserve the template's UX helpers, set `TOTAL_STAGES` to the executed `stage` count, keep `ask` free of `.env` lookup (so keys like `VERSION=` never hijack version selection), and keep `run_wizard "$@"; exit` as the final line.
- **Portable Bash safety:**
  - Chain commands inside `run_release_checks` and `run_post_bump_checks` with `&&` (Bash disables `set -e` inside functions called by `if ! fn; then`).
  - Prevent `SIGPIPE` under `set -euo pipefail`: let `awk` consume pipelines to EOF instead of early `exit`, `grep -q`, or `grep -m1`.
  - Match version strings literally (`awk index()` / exact field match), not as unescaped regex dots.
  - Edit files portably across Linux, macOS/BSD, and Git Bash (`awk` + `mktemp`, registered with `register_tmp` so `trap cleanup_tmp EXIT` removes scratch files).
  - Initialize state flags (`ON_MAIN=0`, `WORKTREE=""`, etc.) before conditionals for `set -u`, and guard array expansion with `(( ${#ARR[@]} ))` for macOS Bash 3.2.
- **Actionable failure states:** Populate `finish_release` for every outcome (`ok`, `checks_failed`, `skipped`, `prepare_failed`, `post_checks_failed`, `push_failed`, `failed`) with exact recovery commands matching git/remote state.
- **Zero leftovers:** Replace every `# CUSTOMIZE:` placeholder. When a project has no pre-mutation checks, remove `run_release_checks` and its call/log setup in `stage_gate`.

**Completion criterion:** The script exists at the target path, satisfies every invariant above with real repo commands, and contains zero `# CUSTOMIZE:` placeholders.

## Phase 4: Verify & Hand Off

1. Run `bash -n <script>` and `chmod +x <script>`.
2. Run `shellcheck <script>` when installed and fix every warning or error.
3. Run `<script> --help` to confirm argument parsing succeeds.
4. Trace statically against Phases 1 and 3: confirm every manifest path, lockfile command, default branch check, `USE_RELEASE_BRANCH` setting, retry path for local-only refs, `run_logged` coverage on every long check/compile/build/lockfile/publish step (with log truncation and foreground `git commit`/`git push`), `&&` chaining, `SIGPIPE`/regex/portability rules, `set -u` initialization, and recovery commands.
5. Run `<script> --check` only when the working tree is clean, tags exist, and network/env access is ready; otherwise explain why `--check` is left for the user.
6. Hand off with exact commands (`./scripts/release-wizard.sh --check`, `./scripts/release-wizard.sh`, and `./scripts/release-wizard.sh --verbose` for raw streaming), leaving interactive execution to the user.

**Completion criterion:** `bash -n` and `--help` pass, `shellcheck` (if installed) is clean, executable bit is set, static trace satisfies Phases 1 and 3, and hand-off commands are delivered.

## Common Pitfalls

- **Dead-looking terminal during builds or tests:** Redirecting checks/compiles with `>"$CHECK_LOG" 2>&1` or `>/dev/null` hides progress until exit; wrap them in `run_logged`.
- **Copying `greenhouse-launcher` ceremony onto simple repos:** Enable worktrees, Docker checks, `USE_RELEASE_BRANCH=1`, or `run_post_bump_checks` only when Phase 1 finds those constraints.
- **Dirtying the repo with logs:** Keep all build/check/publish logs under `/tmp/`.
- **Bypassing `no-commit-to-branch` hooks:** Use the temporary `git worktree` + `merge --ff-only` recipe from `references/release-patterns.md`.
- **Losing Markdown headings in tag annotations:** Pass `--cleanup=verbatim` with `git tag -a ... -F <file>` so `#` lines survive.
- **Running the interactive wizard in an agent session:** Invoke only `--help` or `--check`; interactive runs clear the terminal and wait on human input.

## Completion Checklist

- [ ] Phase 1 surveyed manifests, lockfiles, default branch, release-branch policy, check placement, hooks, changelog, and `.release/` (if present).
- [ ] Phase 2 confirmed stage order (`Checks & gate` before `Prepare`), branch policy, script path, CLI flags, and publish actions.
- [ ] Phase 3 adapted `templates/release-wizard.sh` with zero `# CUSTOMIZE:` leftovers, retry-safe remote-only blocking, `run_logged` live progress (plus failure tail and `--verbose`), and portable Bash invariants.
- [ ] `bash -n <script>`, `chmod +x <script>`, `<script> --help`, and `shellcheck` (if installed) passed.
- [ ] Static trace verified against Phases 1 and 3, and hand-off commands delivered.
