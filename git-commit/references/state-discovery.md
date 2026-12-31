# `.commit/` State Discovery and Maintenance

Load this reference when `.commit/config.json` or `.commit/conventions.md` is absent, incomplete, or stale (triggers defined in `SKILL.md § State`).

## 1. Detect Repository Conventions

Inspect the repository root (`git rev-parse --show-toplevel`) directly without running tests or builds:

1. **Commit history (`git log -n 20 --format=%s`):**
   - **Style:** `"conventional"` if subjects follow `type(scope): summary` or `type: summary`; `"freeform"` otherwise (record the exact pattern in `conventions.md`).
   - **Language:** ISO 639-1 code of the subject summary (`"es"`, `"en"`, or `"mixed"`). Note whether `type`/`scope` stay English while the summary is another language — Conventional Commit types always stay English.
   - **Diacritics:** `false` if Spanish/accented-language subjects consistently strip accents (`sin tildes`, e.g. `accion`, `anio`); omit or `true` otherwise.
   - **Scopes:** `false` if the history consistently omits scopes (`feat:`, `fix:`); a JSON array of established scope names if a bounded set recurs; `true` if open/optional scopes are used.
2. **Changelog and release ownership:**
   - Scan the repo root (`ls` or targeted `Glob` for `CHANGELOG*`, `CHANGES*`, `HISTORY*`) and check for release automation (`.release/`, `scripts/release-wizard.sh`, `.cz.toml`, `cliff.toml`, `.release-please*`, `.releaserc*`, `AGENTS.md` release notes).
   - Pick `changelogMode`:
     - `"unreleased"` — a root changelog exists and collects per-change bullets under `## [Unreleased]` (or another unreleased section). Set `"changelog"` to that relative path, `"changelogLang"` (`"en"` / `"es"`), and `"changelogOrder"` (`"prepend"` if newest bullets sit at the top of a category, else `"append"`).
     - `"release-owned"` — a changelog exists **and** is frozen, generated, or cut exclusively by release tooling or PR titles. **Omit `"changelog"`** so automated readers and commits never edit it. Record the owning tool/reason in `conventions.md`.
     - `"none"` — no changelog file exists (this skill never creates one). **Omit `"changelog"`**.
3. **Hooks and git environment:**
   - Check `.pre-commit-config.yaml`, `.husky/`, `lefthook.yml`, or `.git/hooks/pre-commit`. Set `"mutatingHooks": true` if auto-fixers run on commit (`trailing-whitespace`, `end-of-file-fixer`, `mixed-line-ending`, `prettier`, `eslint --fix`, `ruff`, `rustfmt`); omit or `false` otherwise.
   - Note commit-relevant traps only: protected branches (`no-commit-to-branch`), `core.autocrlf` phantom diffs, gitlink subrepos, force-staged `.gitignore` exceptions, or repo-specific ignored/local directories.

## 2. Write `.commit/config.json`

Store only machine-readable conventions. Omit optional fields that do not apply (`diacritics` when true/N/A, `changelog`/`changelogLang`/`changelogOrder` when `changelogMode` is not `"unreleased"`, `mutatingHooks` when false):

```json
{
  "conventions": {
    "style": "conventional",
    "language": "es",
    "diacritics": false,
    "scopes": ["auth", "web"],
    "changelog": "CHANGELOG.md",
    "changelogMode": "unreleased",
    "changelogLang": "es",
    "changelogOrder": "append",
    "mutatingHooks": true
  }
}
```

## 3. Write `.commit/conventions.md`

Keep `conventions.md` focused strictly on **committing, staging, hooks, and changelog** (aim for under 40 lines). Use short bullets under three headings:

- **Why:** rationale behind non-default `config.json` values (e.g., why `changelogMode` is `"release-owned"`, freeform subject pattern, extra changelog categories like `### Docs`).
- **Gotchas:** git, staging, or hook traps a future commit would hit (protected branches, mutating hooks, phantom `core.autocrlf` files, gitlinks, untracked tool state such as `.codegraph/`, `.goal/`, `.unlazy/`, `.scratch/`, `.feedback/`, `.code-health-state.json`).
- **Preferences:** standing human commit corrections (granularity, excluded commit types for changelog, commit-body expectations).

**Exclusion boundary:** Keep `conventions.md` strictly to commit, staging, hook, and changelog rules not already covered in `git-commit/SKILL.md`; omit application architecture, runtime/DB debugging, and test commands. When refreshing an existing `conventions.md`, prune stale or out-of-scope entries.

**Completion criterion:** `.commit/config.json` contains `style`, `language`, and `changelogMode` matching inspected repo evidence (with `"changelog"` present iff `changelogMode == "unreleased"`), and `.commit/conventions.md` holds only concise commit/staging/hook/changelog notes ready to stage with the commit.
