---
name: release-to-github
description: "Install or update a custom bash release wizard (`scripts/release-wizard.sh`) for any repository using the `wizard` skill. Use when setting up automated releases, replacing manual release steps with a project-specific script, updating an existing release wizard after pipeline changes, or asking to release when no release script is installed yet ('instala release wizard', 'configura script de release', 'create release script', 'update release wizard', 'release to github')."
license: MIT
metadata:
  author: johanruizb, OpenCode
  version: "2.0.0"
  platforms: [linux, macos, windows]
  hermes:
    tags: [release, github, wizard, bash, changelog, semver, automation]
    related_skills: [wizard, git-commit, fork-pr]
---

# release-to-github

## Overview

Releases break when an agent re-discovers lockfiles, pre-commit branch hooks, build toolchains, and publish order from scratch on every tag. This skill encodes the repository's release rules once into a committed bash script — `scripts/release-wizard.sh` — built on the `wizard` skill's interactive UX.

```
survey repo → scope stage map (with wizard) → author from template & examples → verify statically & hand off
```

- **Script as single source of truth:** Every version bump, lockfile sync, preflight check, changelog cut, and publish command lives in executable bash, not in agent memory.
- **`wizard` UX foundation:** Invoke or read the `wizard` skill when available for stage scoping and terminal primitives (`_clear`, `stage`, `say`, `note`, `warn`, `pause`, `confirm`, `ask`, `run_wizard "$@"; exit`), combined with `templates/release-wizard.sh` for CLI flags (`--check`, `--version`, `--yes`) and Git/SemVer logic.
- **Safe gating:** `--check` is strictly read-only; interactive runs confirm version and changelog before writing anything, and pause at one final gate before push or publish.

## When to Use

- **Install:** No release wizard exists yet and the user wants a repeatable script (`"instala release wizard"`, `"configura script de release"`, `"set up releases"`).
- **Update:** `scripts/release-wizard.sh` already exists and hooks, manifests, build gates, or publish targets changed (`"update release wizard"`, `"fix release script"`).
- **Release request:** The user asks to cut a release (`/release-to-github` or `"release a new version"`).
  - When no wizard exists yet: propose installing `scripts/release-wizard.sh` first so this and every future release run deterministically.
  - When a wizard already exists: point the user to `./scripts/release-wizard.sh` (running `./scripts/release-wizard.sh --check` if safe and requested, or drafting `CHANGELOG.md` `## [Unreleased]` entries) instead of tagging and pushing manually.

Don't use when:

- The task is provisioning secrets, `.env`, or a non-release setup/migration wizard — use `wizard` directly.
- The task is committing working changes — use `git-commit`.
- The task is syncing a fork branch upstream — use `fork-pr`.

## Phase 1: Survey the Repository

Inspect the repository directly before asking questions:

1. **Existing release artifacts:** Check for `scripts/release-wizard.sh` (or custom release scripts), `.release/config.json`, `.release/conventions.md`, `.commit/`, and `package.json` release scripts. Fold any documented gotchas from `.release/` directly into the script's checks.
2. **Version sources & lockfiles:** Inspect `package.json` (`package-lock.json`, `pnpm-lock.yaml`, `bun.lock`), `Cargo.toml` (`[workspace.package]` vs `[package]`, `Cargo.lock`), `pyproject.toml` (`uv.lock`, `poetry.lock`), `*.csproj`, `VERSION`, and `git tag --sort=-v:refname` (empty means first-release support is needed).
3. **Changelog format:** Check `CHANGELOG.md` for `## [Unreleased]`, inline vs reference links, prose language (match the repo's language in user-facing prompts), or automated changelog tooling.
4. **Git & hook rules:** Check the default branch (`main`/`master`), existing `release/*` branches, tag prefix (`v` vs bare SemVer), and `.pre-commit-config.yaml` / `.husky/` / `.githooks/` (specifically `no-commit-to-branch`, which requires the temporary `git worktree` + fast-forward pattern).
5. **Preflight & publish targets:** Check `.github/workflows/*.yml`, `publishConfig`, `.env*`, test/build commands, and required host CLIs (`gh`, `docker`, `npm`, `cargo`, signing tools).

Ask the user once only for conventions not settled by files or `git` output: release branch policy (`release/vX.Y.Z` vs none), publish targets (GitHub Release, registry, CI `workflow_dispatch`, or custom script), target script path (`scripts/release-wizard.sh` by default), and prompt language.

**Completion criterion:** Every version file, lockfile refresh, changelog mode, branch/tag rule, preflight check, and publish command traces to an inspected file, `git` output, or an explicit user answer.

## Phase 2: Scope Stages & Confirm

Load the `wizard` skill (when installed) to follow its stage-scoping rules. Map the repository's release into focused, single-screen `stage`s, omitting stages the repository does not use:

1. `Preflight` — branch check, clean tree, required files/hooks/tools, `gh auth status`, env/secret validation.
2. `Version` — resolve last tag (or initial release), show commits in range, propose SemVer bump (with `0.x` rules), validate against local and `origin` refs.
3. `Changelog` — check/preview `## [Unreleased]` (or generate/edit notes), compute `(short_hash)` header and compare URL, confirm.
4. `Prepare` — bump manifests and lockfiles, cut changelog, commit `chore(release): vX.Y.Z` (via temporary worktree if `main` blocks direct commits), create release branch and annotated tag (`--cleanup=verbatim`).
5. `Gate` — run pre-push checks/tests (logging to `/tmp/`), display release summary and changelog preview, confirm before irreversible actions.
6. `Push` — push default branch, release branch, and tag.
7. `Publish` — run `gh release create`, registry publish, or project release script, capturing `RELEASE_URL`.

Show the user the ordered stage list, target script path, and CLI flags (`--check`, `--version X.Y.Z`, `--yes`), and confirm before authoring.

**Completion criterion:** The user has confirmed the stage list, script path, and publish actions.

## Phase 3: Author from Template & Examples

Copy and adapt `templates/release-wizard.sh` to the target path. Consult `references/release-patterns.md` for stack-specific bump, lockfile, worktree, and publish recipes, and `references/examples.md` to calibrate complexity (lightweight Node CLI vs multi-target app like `greenhouse-launcher`).

Hold these invariants while customizing:

- Keep the `wizard` UX library (`_clear`, `stage`, `say`, `note`, `warn`, `pause`, `confirm`, `ask`, `run_wizard "$@"; exit`) consistent, and set `TOTAL_STAGES` to the exact count of `stage` calls executed.
- Keep `--check` strictly read-only (exits right after `stage_changelog` with `CHECK_OK`) and require `--version X.Y.Z` whenever `--yes` is passed.
- Direct check/build logs to `/tmp/` so untracked log files never dirty the git working tree mid-release.
- Create annotated tags with `git tag -a ... -F <file> --cleanup=verbatim` so `#` headings inside changelog notes survive intact.
- Populate `finish_release` for every outcome (`ok`, `failed`, `checks_failed`, `skipped`) with exact recovery commands matching what is already pushed or local.
- Remove every `# CUSTOMIZE:` placeholder and unused check stub (`run_release_checks` must run the real check command or be removed when no pre-push checks apply).

**Completion criterion:** The script exists at the target path, implements every confirmed stage with real repo commands, and contains zero unadapted placeholders.

## Phase 4: Verify & Hand Off

1. Run `bash -n <script>` and `chmod +x <script>`.
2. Run `shellcheck <script>` when available and fix all warnings or errors.
3. Run `<script> --help` to confirm argument parsing succeeds.
4. Trace the script statically against Phase 1: confirm every manifest path, lockfile command, hook retry, preflight check, and publish command matches the repository, and keep interactive release execution solely for the user.
5. Run `<script> --check` only when the working tree is clean, tags exist, and no runtime env blocks it; otherwise note why `--check` was left for the user.
6. Hand off with the exact commands to validate (`./scripts/release-wizard.sh --check`) and cut a release (`./scripts/release-wizard.sh`).

**Completion criterion:** `bash -n` and `--help` pass, `shellcheck` (when installed) is clean, executable bit is set, static trace matches Phase 1, and hand-off commands are delivered.

## Common Pitfalls

- **Re-implementing `greenhouse-launcher` bloat on simple repos:** Only include Docker, cross-compilers, or worktrees when Phase 1 actually finds those constraints.
- **Dirtying the repo mid-release:** Writing check or build logs inside the repository breaks dirty-tree checks in `npm run release` or later git steps; always log to `/tmp/`.
- **Breaking `no-commit-to-branch` on `main`:** When pre-commit blocks direct commits on `main`, use the temporary `git worktree` + `merge --ff-only` recipe from `references/release-patterns.md` instead of asking the user to bypass hooks.
- **Stripping Markdown headers from tag annotations:** `git tag -a` strips `#` lines by default; pass `--cleanup=verbatim`.
- **Running the interactive wizard yourself:** Never run `<script>` without `--check` or `--help` inside the agent session — it clears the screen and blocks on human prompts.

## Completion Checklist

- [ ] Phase 1 surveyed manifests, lockfiles, changelog, git/hook rules, and `.release/` (if present).
- [ ] Phase 2 confirmed the stage map and target path with the user (aligning with `wizard`).
- [ ] Phase 3 adapted `templates/release-wizard.sh` using `references/release-patterns.md` and `references/examples.md` with zero `# CUSTOMIZE:` leftovers.
- [ ] `bash -n <script>`, `chmod +x <script>`, `<script> --help`, and `shellcheck` (if installed) passed.
- [ ] Static trace verified against Phase 1 and hand-off commands delivered.
