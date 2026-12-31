---
name: changelog-audit
description: "Audit a project's CHANGELOG.md against its git commit history: find missing user-facing entries and defective entries (internal-process wording, vague bullets, wrong category, wrong language, duplicates). Triggers: 'audit changelog', 'missing changelog entries', 'revisa el changelog', 'faltan entradas en el changelog', 'entradas mal escritas en el changelog'."
license: MIT
allowed-tools: Bash(git:*), Read, Write, Edit, Glob, Grep
metadata:
  author: johanruizb, OpenCode
  version: "1.0.0"
  platforms: [linux, macos, windows]
  hermes:
    tags: [changelog, git, commits, audit, release-notes, documentation, quality]
    related_skills: [git-commit, release-to-github]
---

# changelog-audit

## Overview

A changelog drifts from the commit history in two ways: user-facing changes never get an entry, and entries describe the work badly — internal process instead of user impact ("Reparados 17 hallazgos en el código"), vague batches ("varias mejoras"), wrong category, wrong language, or duplication. This skill reconciles both directions: commits → changelog for gaps, changelog → quality rules for defective bullets.

It shares conventions with `git-commit`: reads `.commit/config.json` and `.commit/conventions.md` when present, applies the same user-facing vs internal commit eligibility, and follows the changelog's own format instead of imposing a template.

**Perimeter:** read-only by default (`git log`, `git show`, file reads). Edit only the changelog and only when the user asks to fix findings. Never create a changelog, run tests/builds/linters, stage, or commit (hand off to `git-commit`). Released sections stay untouched unless the user explicitly authorizes editing them; generated/release-owned changelogs stay untouched too — fixes belong in their generator's source.

## When to Use

- The user asks to audit the changelog against the commit tree: *"audit changelog"*, *"missing changelog entries"*, *"revisa el changelog"*, *"faltan entradas en el changelog"*, *"entradas mal escritas en el changelog"*.
- Before a release or after a batch of commits, when the changelog must match reality.

**Don't use when:**

- The user wants to create a changelog from scratch.
- The task is cutting a release or installing a release wizard (`release-to-github`).
- The task is writing or applying a commit message (`git-commit`).

## Phase 1: Resolve repository and changelog

1. Resolve the repository root with `git rev-parse --show-toplevel` (nested subrepos govern their own root).
2. Read `.commit/config.json` and `.commit/conventions.md` directly by path if they exist. Leave `.commit/` unchanged; this skill does not initialize or refresh it.
3. Locate the changelog:
   - If `changelogMode` is `"unreleased"` and `changelog` is set, use that path.
   - Otherwise scan the repo root for `CHANGELOG*`, `CHANGES*`, or `HISTORY*` (prefer `CHANGELOG.md`).
   - If none exists, stop and report that there is no changelog to audit.
4. Read the top of the changelog and record its conventions: heading levels, category names, bullet style, `changelogLang` / inferred language, diacritics, `changelogOrder` (`prepend`/`append`), tense/voice, issue/PR link style, and whether entries include commit hashes.
5. Note whether the changelog is generated or release-owned (e.g. `release-to-github`, `git-cliff`, `release-please`, `.cz.toml`) so findings point to the generator's source instead of the file.

**Completion criterion:** Existing changelog path and its format conventions are recorded, or the run stops with an explicit "no changelog" report.

## Phase 2: Establish the commit window

1. If the user named a range (tag, commit, version, or dates), use it; it wins over inference.
2. Otherwise align changelog sections with git history:
   - Match release headings to tags (`git tag --list`, allowing a `v` prefix or suffix differences).
   - Map each released section to `<previous-release>..<this-release>`; map `Unreleased` (or the next unreleased section) to `<latest-release>..HEAD`.
   - If tags are absent but headings carry dates, approximate boundaries with `git log --since/--until`.
   - If no Unreleased section exists while commits exist after the latest release, report the missing target section and list the uncovered eligible commits.
   - If boundaries cannot be inferred, audit the window you can defend (Unreleased vs `HEAD`) and flag the coverage gap instead of comparing the whole history against one section.
3. Collect commits in each window: hash, date, subject, body, and changed paths. Use `git log` first; inspect `git show` only for commits whose subject/body leave user impact or category unclear.
4. Classify every commit as:
   - **Eligible** — user-facing: `feat`, `fix`, `perf`, `revert`, security fixes, removals, deprecations, and any breaking change. Breaking changes always need an entry.
   - **Internal** — `chore`, `docs`, `test`, `ci`, `build`, `style`, internal `refactor`. Earn no entry unless `.commit/conventions.md` says otherwise.
   - **Excluded** — merge commits, release/version bumps, and generated artifacts.
   - Non-conventional subjects are judged by message and diff, not skipped for lacking a type.

**Completion criterion:** Every audited window is stated, every commit in it has a classification, and any boundary ambiguity is listed as a coverage caveat.

## Phase 3: Reconcile both directions

### A. Missing entries (commits → changelog)

1. Map each eligible commit to the bullet that covers it in its target section. Match by behavior and scope, not by subject equality: one bullet may legitimately cover several commits from one feature, and a hash match is only decisive when the file's own convention includes hashes.
2. A commit is **missing** when no bullet in its target section describes its user-visible effect.
3. For each missing commit, report:
   - short hash and subject,
   - target category (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`, or the repo's custom category),
   - a draft bullet in the changelog's language, voice, and bullet style that states observable behavior, not implementation detail.
   - If the commit message or diff does not suffice to state the user effect, say what must be confirmed instead of inventing specifics.

### B. Defective entries (changelog → quality rules)

Inspect every bullet in the audited sections for these defect classes:

| Defect | Looks like | Rewrite target |
|---|---|---|
| Internal-process wording | `Reparados 17 hallazgos en el código`, `refactorizado el módulo`, counts of tests/findings/review items | State the user-visible behavior fixed or improved; if none exists, recommend removal |
| Vague / unverifiable | `varias mejoras`, `arreglados varios bugs`, `misc fixes`, `update code` | Name the specific behavior change, or remove |
| Wrong category | Feature under `Fixed`, bug under `Added`, security fix outside `Security`, breaking change unmarked | Move to the right category and call out breaking changes per the file's convention |
| Language / format drift | Wrong language, diacritics, bullet prefix, tense/voice, heading depth, or ordering vs the rest of the file | Match the file's existing conventions |
| Duplicate / overlapping | Same change in two bullets or repeated across sections | Merge into one authoritative bullet |
| Internal-only change listed | `chore`, `docs`, `test`, `ci`, `build`, `style`, or internal refactor with a user-facing bullet | Remove unless `.commit/conventions.md` overrides the eligibility rule |
| Unsupported / orphan | User-facing bullet with no supporting commit in its window | Verify the bullet against the commits, then remove it or point to the right source |

For every finding, give `file:line`, the current text, the defect class, and a concrete rewrite or removal recommendation. Follow a repo-specific convention the file applies consistently instead of flagging it as a defect.

**Completion criterion:** Every eligible commit is either mapped to a bullet or reported missing; every bullet in the audited sections is checked against every defect class; every finding has evidence and a proposed rewrite or removal.

## Phase 4: Report, and apply only when asked

Present the audit grouped by finding type:

```
## Changelog audit — <path> (<windows>)
Coverage: <n> commits reviewed, <n> eligible, <n> missing, <n> defective bullets

### Missing entries (<n>)
- [<category>] "<draft bullet>" — from <short-hash> <subject> (needs confirmation: <what>)

### Defective entries (<n>)
- <path>:<line> [<defect>] "<current>" → "<proposed>" (or: remove)

### Coverage caveats (<n>)
- <range/boundary assumption>
```

If the user asked to apply fixes:

1. Edit only the changelog; preserve heading levels, category order, bullet order, language, and diacritics.
2. Default to fixing the `Unreleased` section only. Edit a released section only on explicit authorization.
3. Never fabricate a change; use commit bodies/diffs for accuracy. Remove a bullet only when it has no user-visible effect.
4. Re-read the edited sections to confirm valid headings/lists, no duplicates, and no remaining finding from the applied set. Report the changed path and leave staging/committing to `git-commit`.

**Completion criterion:** The report covers every finding with evidence and proposal, and if applying, the changelog is consistently edited, re-checked, and not committed.

## Common Pitfalls

- Requiring one bullet per commit: one bullet can cover a multi-commit feature, and internal commits earn none.
- Title-matching commits to bullets: behavior matching prevents missing-entry false positives.
- Auditing the whole history against `Unreleased`: establish the window first or the report fills with noise.
- Imposing English or Keep a Changelog defaults on a repo with its own language, categories, or bullet style.
- Citing internal counts or refactors as user-facing release notes ("17 hallazgos", test counts).
- Treating a non-conventional commit as ineligible without inspecting its diff.

## Verification Checklist

- [ ] Changelog path and its format conventions are recorded.
- [ ] Commit window is stated and any boundary assumptions are listed as caveats.
- [ ] Every in-window commit is classified (eligible, internal, or excluded).
- [ ] Every eligible commit is covered by a bullet or reported as missing.
- [ ] Every bullet is checked against every defect class, with evidence and a rewrite/removal.
- [ ] If edits were applied: only authorized sections changed, edits re-checked, nothing committed.
