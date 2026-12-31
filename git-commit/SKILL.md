---
name: git-commit
description: |
  Commit working-tree or staged changes autonomously from task context. Use when the
  user asks to commit changes or invokes /git-commit ('commit', 'haz el commit',
  'commitea los cambios', '/git-commit'). For message-only requests, use a
  commit-message skill instead.
license: MIT
allowed-tools: Bash(git:*), Read, Write, Edit, Glob, Grep
metadata:
  author: johanruizb, OpenCode
  version: "2.1.0"
  platforms: [linux, macos, windows]
  hermes:
    tags: [git, commit, conventional-commits, changelog, hooks]
    related_skills: [release-to-github, fork-pr]
---

# git-commit

**Packaging-only perimeter:** Inspect git state, maintain `.commit/` and an existing
changelog when configured, stage target paths, and run `git commit`. Preserve every
change outside the intended commit.

## Fast path

1. Resolve the repository root with `git rev-parse --show-toplevel` (nested subrepos
   and gitlinks govern their own root).
2. Read `.commit/config.json` and `.commit/conventions.md` **directly by path** with
   `Read` — never rely on `Glob` or `ls`, which skip dotfiles. If either file is missing
   or `config.json` is stale/incomplete (§ State), load
   `references/state-discovery.md` to initialize or refresh `.commit/` first.
3. Reuse task intent and paths already known; inspect `git status --short --branch` and
   `git diff --cached --stat` only when Git state is unknown, reading targeted `git diff`
   hunks only for pre-existing, mixed, or unexpectedly large changes.
4. Settle all **Safety stops** before editing any file.
5. When `changelogMode` is `"unreleased"`, extend the configured changelog (§ Changelog)
   for eligible user-visible changes. When `mutatingHooks` is `true`, ensure
   agent-written files end with `\n`.
6. Stage and commit without asking unless a Safety stop applies:
   - **Non-empty index:** treat staged paths as authoritative; `git add --` **only**
     the `.commit/` and changelog edits authored in steps 2 and 5, then
     `git commit --message "type(scope): summary"`.
   - **Empty index:** stage only known task paths plus `.commit/` and changelog edits
     (`git add -- <paths>`), then `git commit --message "type(scope): summary"`.

**Completion criterion:** One cohesive commit is created (or halted at an explicit
Safety stop), `.commit/` is current, and any required changelog bullet rides inside the
commit.

## State (`.commit/`)

`.commit/` at the repository root persists commit conventions so later runs apply them
without re-discovering them. `.commit/` is tracked content: stage updates inside the
commit that taught them.

- **`config.json`** holds machine-readable values under `"conventions"`:
  `style` (`"conventional"` | `"freeform"`), `language`, optional `diacritics` (`false`
  when subjects strip accents), `scopes` (`false`, array of names, or `true`),
  `changelogMode` (`"unreleased"` | `"release-owned"` | `"none"`), `changelog` (path, set
  **only** when `changelogMode` is `"unreleased"`), optional `changelogLang` /
  `changelogOrder` (`"prepend"` | `"append"`), and optional `mutatingHooks`.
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

## Changelog

Active only when `config.json` sets `"changelogMode": "unreleased"` and names
`"changelog"`. Never create a changelog file, and never edit a `"release-owned"`
changelog (maintained by release wizards, `.cz.toml`, `release-please`, or `git-cliff`).

- **Eligible change:** an entry is earned when someone using the project can observe a
  difference or must adapt to one — new capability, changed behavior, bug fix,
  performance, security, removal, deprecation, or any breaking change (always). Judge
  the user effect, not the type alone: `feat`, `fix`, `perf`, `revert`, and removals
  default to eligible; `chore`, `docs`, `test`, `ci`, `build`, `style`, and internal
  `refactor` default to none unless the diff changes user-observable behavior;
  `.commit/conventions.md` overrides either way.
- **One bullet per user-visible change:** fold follow-up commits for an unreleased
  change into its existing bullet; split unrelated changes in one commit into separate
  bullets; delete the bullet when a revert cancels an unreleased change (a revert of
  released behavior earns its own entry).
- **User-impact wording:** state what changed for the user and name the affected
  feature, command, screen, API, or setting. One line, no conventional prefix, no
  commit hash unless the file links them. Skip implementation detail and internal
  process: no counts of findings/tests/issues, no module or file names or
  "refactor"/"cleanup" unless that name is part of the public surface, no "various
  improvements" or "misc fixes".
- **Category:** match the file's categories and order over the baseline. Keep a
  Changelog 1.1.0 baseline: `Added` (new capability), `Changed` (behavior change in
  existing capability), `Deprecated` (still works, slated for removal), `Removed`
  (capability removed), `Fixed` (bug fix), `Security` (vulnerability fix). Put a
  breaking change under its category and mark it the way the file marks breaking
  changes; with no precedent, prefix `**Breaking:**`.
- **Format:** read the top of the file first and copy its heading depth, bullet marker,
  `changelogLang`, diacritics, tense/voice, issue/PR link style, and `changelogOrder`
  (`prepend` or `append`) within the category. Write only under the unreleased section;
  leave released sections untouched.
- **Anti-duplicate:** check the unreleased section before writing. If a bullet already
  covers the change (including uncommitted human edits), add nothing; ask before
  editing or staging human edits.

**Completion criterion:** When `changelogMode` is `"unreleased"` and the change is
eligible, each user-visible change has exactly one accurate bullet under the right
category matching the file's language and format, and it is staged in the commit;
otherwise the changelog stays untouched.

## Hook failure recovery

When `git commit` aborts in a hook:

1. Report the hook output and verify no commit was created (`git rev-parse HEAD` unchanged).
2. Act by failure kind — never pass `--no-verify` (`-n`) or run unrelated test suites:
   - **Mutating auto-fixer** (`trailing-whitespace`, `end-of-file-fixer`, `mixed-line-ending`, `prettier`,
     `eslint --fix`, `ruff`, `rustfmt`): the hook already rewrote staged files and left
     `MM`/`AM` in `git status`. Inspect the diff on those paths. If a file had unstaged
     human edits outside the task before committing, do **not** blind-stage the worktree
     (`git add` would sweep them in) — stage the task blob (`git hash-object -w` +
     `git update-index --cacheinfo`) or ask. Otherwise stage only the hook-reformatted
     task paths (`git add -- <paths>`) and retry `git commit`.
   - **Branch protection** (`no-commit-to-branch`): report the blocked branch and ask
     whether to switch to or create a feature branch.
   - **Check failure** (`tsc`, `clippy`, `cargo test`, `gitleaks`, syntax checks): fix
     only the specific issue reported within task scope, stage the fix, and retry.

**Completion criterion:** Either the specific hook issue or auto-fixer mutation is
resolved and committed cleanly without `--no-verify`, or the human has been given the
exact block/branch choice.

## Commit invariants

Every commit satisfies each invariant before `git commit` runs:

- **Packaging-only.** Execute git commands and `.commit/` or changelog edits only — never
  run test suites, linters, formatters, dev servers, or pre-commit hooks manually; git
  invokes native hooks during `git commit`.
- **Scoped staging.** Use explicit `git add -- <paths>` inside the repo root (never
  `git add .` or `git add -A`). Ignore phantom `core.autocrlf` clean-diff entries and
  untracked local tool state (`.codegraph/`, `.goal/`, `.unlazy/`, `.scratch/`,
  `.feedback/`, `.code-health-state.json`) unless explicitly part of the task; never
  stage nested repo gitlinks as paths.
- **Authoritative index.** With a non-empty index, never add task paths and never pass
  path arguments to `git commit` (which drop other staged changes).
- **Unclaimed work.** Stop and ask before staging or altering any path outside the
  current task whose ownership is unclear.
- **Clean commit.** Create one new commit with plain `git commit --message` (no
  `--amend`, `reset`, `push`, `--force`, or AI/co-author trailers). Rewrite any subject
  exceeding 72 characters before running.

## Safety stops

Stop, explain the reason, and confirm with the user before committing when any holds:

- A sensitive path enters the commit: `.env` or `.env.*` (excluding secret-free
  templates `.env.example`, `.env.sample`, `.env.template`, `.env.dist`), `*.pem`,
  `*.key`, `*.p12`, `*.pfx`, `id_rsa*`/`id_ed25519*`/`id_ecdsa*`, `*credentials*.json`,
  `*service[-_]account*.json`, or files matching repo-specific secret patterns.
- The repository is on a detached `HEAD`.
- A commit invariant cannot be satisfied safely (unresolvable ownership, conflicting
  index state, active merge/rebase).

Proceed only with the explicitly confirmed commit; never infer permission beyond it.
