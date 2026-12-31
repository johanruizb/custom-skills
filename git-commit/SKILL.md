---
name: git-commit
description: |
  Commit working-tree or staged changes autonomously from task context. Use when the
  user asks to commit changes or invokes /git-commit ('commit', 'haz el commit').
  For message-only requests, use a commit-message skill instead.
license: MIT
allowed-tools: Bash(git:*), Read, Write, Edit, Glob, Grep
metadata:
  author: johanruizb, OpenCode
  version: "2.1.1"
  platforms: [linux, macos, windows]
  hermes:
    tags: [git, commit, conventional-commits, changelog, hooks]
    related_skills: [release-to-github, fork-pr]
---

# git-commit

**Packaging-only perimeter:** Inspect git state, maintain `.commit/` and an existing
changelog when configured, stage target paths, and run `git commit`. Never run test
suites, linters, formatters, dev servers, or pre-commit hooks manually — git invokes
native hooks. Preserve every change outside the intended commit.

## Fast path

1. Resolve the repository root with `git rev-parse --show-toplevel` (nested subrepos
   and gitlinks govern their own root).
2. Read `.commit/config.json` and `.commit/conventions.md` **directly by path** with
   `Read` — never rely on `Glob` or `ls`, which skip dotfiles. If either file is missing
   or `config.json` is stale/incomplete (§ State), load `references/state-discovery.md`
   to initialize or refresh `.commit/` first.
3. Reuse task intent and paths already known. Inspect `git status --short --branch` and
   `git diff --cached --stat` only when Git state is unknown; read targeted `git diff`
   hunks only for pre-existing, mixed, or unexpectedly large changes.
4. Settle every **Safety stop** before editing any file.
5. Apply the branch rules from `.commit/config.json`:
   - `changelogMode: "unreleased"` → load `references/changelog.md` and extend the
     configured changelog for eligible user-visible changes.
   - `mutatingHooks: true` → end agent-written files with `\n`.
6. Stage and commit without asking unless a Safety stop applies:
   - **Non-empty index:** staged paths are authoritative. `git add --` only the `.commit/`
     and changelog edits authored in steps 2 and 5; never pass paths to `git commit` (it
     drops other staged changes).
   - **Empty index:** `git add --` only known task paths plus `.commit/` and changelog
     edits.
   - Stage inside the repo root by explicit path with `git add -- <paths>` — never
     `git add .` or `git add -A`. Skip phantom `core.autocrlf` diffs and untracked local
     tool state (`.codegraph/`, `.goal/`, `.unlazy/`, `.scratch/`, `.feedback/`,
     `.code-health-state.json`) unless the task includes it; never stage nested gitlinks.
   - Create one new commit with plain `git commit --message "type(scope): summary"` — no
     `--amend`, `reset`, `push`, `--force`, or AI/co-author trailers.
   - If a hook aborts the commit, load `references/hook-failure.md`.

**Completion criterion:** One cohesive commit is created (or halted at an explicit
Safety stop), `.commit/` is current, and any required changelog bullet rides inside the
commit.

## State (`.commit/`)

`.commit/` at the repository root persists commit conventions so later runs apply them
without re-discovering them. It is tracked content: stage updates inside the commit that
taught them.

- **`config.json`** holds machine-readable values under `"conventions"`:
  `style` (`"conventional"` | `"freeform"`), `language`, optional `diacritics` (`false`
  when subjects strip accents), `scopes` (`false`, array of names, or `true`),
  `changelogMode` (`"unreleased"` | `"release-owned"` | `"none"`), `changelog` (path, set
  **only** when `changelogMode` is `"unreleased"`), optional `changelogLang` /
  `changelogOrder` (`"prepend"` | `"append"`), and optional `mutatingHooks`. Omit
  optional values that do not apply.
- **`conventions.md`** holds only concise prose on **committing, staging, hooks, and
  changelog** (*Why*, *Gotchas*, *Preferences*). Keep application architecture, runtime
  debugging, test commands, and rules already stated here out of `.commit/`.
- **Stale check:** `config.json` is stale or incomplete when `style`, `language`, or
  `changelogMode` is missing (including legacy `{}`), when `changelogMode` is
  `"unreleased"` and the configured file is missing, or when `changelogMode` is `"none"`
  and a root `CHANGELOG*`/`CHANGES*`/`HISTORY*` has appeared. Contradicted lines in
  `conventions.md` are rewritten in the same commit.

## Scope and message

- Default to one cohesive commit: keep implementation, tests, docs, config, and
  lockfiles serving one intent together. Split only independent, separately revertible
  changes — never split by file extension or commit type alone.
- Apply `style`, `language`, `diacritics`, and `scopes` from `.commit/config.json`:
  - `conventional`: `type(scope): imperative summary` (or `type: summary` when `scopes`
    is `false`), subject `<= 72` characters. Conventional types always stay English. Read
    `references/conventional-commits.md` only when type or breaking-change syntax is
    unclear.
  - `freeform`: follow the pattern recorded in `.commit/conventions.md` while keeping the
    subject concise (`<= 72` characters).
- Add a commit body only for non-obvious rationale, breaking changes, migrations,
  security notes, reverts, or issue references.

## Safety stops

Stop, explain the reason, and proceed only after the user confirms the commit, when any
holds:

- A sensitive path enters the commit: `.env` or `.env.*` (excluding secret-free
  templates `.env.example`, `.env.sample`, `.env.template`, `.env.dist`), `*.pem`,
  `*.key`, `*.p12`, `*.pfx`, `id_rsa*`/`id_ed25519*`/`id_ecdsa*`, `*credentials*.json`,
  `*service[-_]account*.json`, or files matching repo-specific secret patterns.
- The repository is on a detached `HEAD`.
- **Unclaimed work:** a path outside the current task has unclear ownership.
- A staging or commit constraint cannot be satisfied safely (conflicting index state,
  active merge/rebase).
