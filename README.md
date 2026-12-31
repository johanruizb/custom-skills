# custom-skills

Personal collection of coding-agent skills, installable via [skills.sh](https://skills.sh).

[![skills.sh](https://skills.sh/b/johanruizb/custom-skills)](https://skills.sh/johanruizb/custom-skills)

## Install all skills

```bash
npx skills add johanruizb/custom-skills --global
```

Each skill can also be installed on its own; the command is listed under every entry below.

## Skills

### git-commit

Fast, autonomous commits built around the Git index and the current task context. Strictly packaging-only: plain Git commands, `.commit/` state, changelog maintenance, safe staging, hook failure recovery, and safety stops without running manual test suites or linters.

Commits the existing staged set as authoritative. When nothing is staged, it stages only the explicit paths changed for the task. It creates one cohesive commit by default and splits only genuinely independent changes.

Repository conventions persist in `.commit/` at the repo root (`config.json` for machine values: `style`, `language`, `diacritics`, `scopes`, `changelogMode`, `changelog`, `changelogLang`, `changelogOrder`, `mutatingHooks`; `conventions.md` strictly for commit, staging, hook, and changelog prose). When `changelogMode` is `"unreleased"`, every user-visible change extends the configured changelog before `git commit` runs — one bullet per user-visible change, written as user impact (no internal-process wording, vague batches, or duplicates), in the file's language, categories, and order — so the entry rides inside the commit; `"release-owned"` and `"none"` changelogs stay untouched, and the skill never creates a changelog.

**Structure:**

- `SKILL.md`: Packaging-only perimeter, fast path, `.commit/` state contract, scope & message rules, and safety stops
- `references/`: `.commit/` discovery and migration guide (`state-discovery.md`), changelog maintenance (`changelog.md`), hook failure recovery (`hook-failure.md`), and Conventional Commits quick reference (`conventional-commits.md`)

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill git-commit --global
```

**Usage:** Ask the agent to commit the current changes or invoke `/git-commit`. The skill reads `.commit/` directly by path, reuses task context, and commits the staged set or explicit task paths. When `.commit/` is absent, incomplete, or stale, it discovers and records repo conventions into `.commit/` before committing.

### changelog-audit

Compare a project's `CHANGELOG.md` against its git commit history to find missing user-facing entries and poorly written entries — internal-process wording ("Reparados 17 hallazgos en el código"), vague bullets, wrong category, wrong language/format, duplicates, or internal-only changes listed as user-facing. Audits read-only by default and edits the changelog only when asked to fix findings.

Shares `git-commit`'s `.commit/` conventions: uses the same user-visible effect vs internal commit eligibility rules, treats a revert that cancels an unreleased change as net-zero, follows the changelog's own categories, language, ordering, and breaking-change marking, and aligns changelog sections with git tags/dates to establish the audited commit window. Reports every finding with evidence (commit hash or `file:line`) plus a concrete rewrite or removal, and never creates a changelog or commits.

**Structure:**

- `SKILL.md`: Read-only perimeter, changelog/format discovery, commit window mapping, bidirectional audit (missing entries + defective entries), report format, optional apply rules, pitfalls, and checklist

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill changelog-audit --global
```

**Usage:** Ask the agent to audit the changelog or compare it with commits (*"revisa el changelog"*, *"faltan entradas en el changelog"*, *"entradas mal escritas en el changelog"*). The skill maps release sections to tags/date ranges, classifies every commit, reports missing entries with drafted bullets and defective entries with rewrites, and edits the file only when asked to apply the fixes.

### code-documentation

Generate, update, or regenerate inline documentation (docstrings, JSDoc, comments) across a codebase. Analyzes project structure, detects language/framework conventions, offers incremental or full-regeneration modes, and validates that docs match the code without changing behavior.

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill code-documentation --global
```

### code-health

Deep audit and cleanup of an entire codebase: performance, bugs, security, duplication, dead code, unnecessary abstractions, and accidental complexity. Reviews all source code (not just diffs), discovers available tools at runtime, adapts to any harness, uses a fixed question catalog, prioritizes findings by risk, and optionally applies and validates selected fixes. Merged from the former `codebase-audit` and `simplify-codebase` skills.

**Structure:**

- `SKILL.md`: Core methodology (discovery, planning, audit, consolidation, fix application, validation, reporting) and subagent strategy
- `references/`: Harness adapters, analysis checklists, finding schema, canonical user questions, and HTML report guide
- `scripts/`: Duplicate detection (`detect-duplicates.py`) and standalone HTML report generation (`generate-html-report.py`)

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill code-health --global
```

**Usage:** Ask the agent to audit, review, or find bugs, security issues, or performance bottlenecks in a codebase, or to simplify and deduplicate code. The skill maps modules, builds a local-first version risk profile (with optional primary-source lookups treated as untrusted data), redacts secrets from findings and reports, and produces a structured report before prompting for which fixes to apply. Setup and fix selection use a fixed question catalog, so the same decision offers the same options on every run.

### codegraph

Use a project's CodeGraph index correctly: route structural questions to `codegraph_explore` (MCP) or `codegraph explore` (CLI) before grep/read, treat the returned source as already read, respect freshness banners and per-project indexes, and keep index building a user decision.

**Structure:**

- `SKILL.md`: Preflight, graph-first routing, query craft, trust/freshness, edit loop, receipt, pitfalls, checklist
- `references/`: Exact CLI/MCP commands, status fields, failure messages, and freshness banners

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill codegraph --global
```

**Usage:** Ask the agent to explain, locate, trace, or change code in a project with a `.codegraph/` index. The skill checks the indexed project path, picks MCP or CLI, answers from the graph before grep/read, and reports the CodeGraph call it used. In CLI-only mode it syncs after edits before trusting the graph's structure.

### goal-runner

Turn a request into a verifiable goal and drive it to completion without check-ins within the local workspace (external/irreversible actions like push, deploy, publish, or new installs require explicit opt-in under `Authorized external actions` in `GOAL.md`). Freezes a contract before any work — one goal sentence, observable done criteria, a runnable gate per criterion, no-goals, constraints, assumptions, and a budget — then loops plan → act → verify → record until every gate is green. State lives in `.goal/<slug>/` (contract, plan and next action, append-only evidence, optional handoff), so a new session resumes from the folder alone, re-runs the recorded gate fresh — every gate when the goal was marked done — and never asks the user to re-explain the goal. It hands off exactly once — on missing access/authorization, an invalidating ambiguity, or a spent budget — with options and a recommendation, and it never marks a gate green from memory, weakens a gate to pass, or closes a turn asking whether to continue.

**Structure:**

- `SKILL.md`: Goal contract, gate proof, autonomous loop, cold start, handoff rules, and anti-false-done checks
- `references/`: Contract authoring, loop mechanics and no-progress guards, handoff anatomy, harness adapters
- `templates/`: `GOAL.md`, `STATE.md`, and `HANDOFF.md`

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill goal-runner --global
```

**Usage:** Ask for a goal ("keep going until it's done") or point the agent at an existing `.goal/<slug>/` folder. The first run writes and freezes the contract, proves the gates can fail, and works the loop; later runs resume from the state files. The final report maps every criterion to its gate, command output, and evidence line, with residual risks called out.

### release-to-github

Install, update, or run a project-specific bash release wizard (`scripts/release-wizard.sh`) built on UX primitives adapted from `wizard`. A repository survey inspects manifests, lockfiles, default branch, changelog format, git hooks, check placement, and publish targets once, confirms the stage map, and generates a deterministic, retry-safe script.

The generated script supports interactive releases as well as `--check` (strictly read-only validation and SemVer proposal), `--version X.Y.Z`, `--yes`, and `--verbose` (stream full check/build output) modes. Pre-release checks and final confirmation run **before** mutating git (with an optional `run_post_bump_checks` hook for repos that verify the bumped commit), `release/vX.Y.Z` branches are opt-in, remote refs/GitHub Releases hard-block collisions while local-only leftover refs remain recoverable, long checks/compiles/lockfile syncs show live progress via `run_logged` while logging under `/tmp/` (with failing log tails in `finish_release`), pushes run via `git push --atomic`, and `finish_release` prints exact recovery commands for every outcome.

**Structure:**

- `SKILL.md`: Four-phase workflow (`Survey → Scope Stages → Author → Verify & Hand Off`), retry-safe stage order, live progress rules, and Bash/portability invariants
- `templates/release-wizard.sh`: Base bash release wizard with `run_logged` live progress, `--verbose` streaming, read-only sync/remote checks, SemVer proposals, changelog cuts, atomic push, and failure recovery
- `references/release-patterns.md`: Portable recipes for Node/Rust/Python manifests & lockfiles, protected-branch worktrees, post-bump checks, opt-in release branches, and publish targets
- `references/examples.md`: Calibrated examples from a minimal Node CLI up to a multi-target Tauri/Cargo app (`greenhouse-launcher`)

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill release-to-github --global
```

**Usage:** Invoke `/release-to-github` inside a repository to install or update `scripts/release-wizard.sh`, then run `./scripts/release-wizard.sh --check` to validate or `./scripts/release-wizard.sh` to cut a release.

### prompt-enhancer

Rewrite and improve prompts to make them clear, actionable, and useful for ChatGPT, coding agents, design tools, product analysis, or any AI. Turns vague ideas, quick notes, or poorly written prompts into well-structured, ready-to-use instructions while preserving the original intent and technical terms.

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill prompt-enhancer --global
```

### screaming-architecture-refactor

Reorganize a specific subpath of a project to Screaming Architecture + feature-based folders. Designed to run repeatedly over different paths of the same project for incremental, consistent, and safe migration.

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill screaming-architecture-refactor --global
```

### web-perf-tuning

Restore fluidity to a web app that feels slow, heavy, or janky in normal use. For mature apps of any stack: records a measured baseline first, classifies findings into three layers (load, main thread, render churn), fixes one dominant bottleneck per lap using per-stack playbooks (React/Next, Vue/Nuxt, Angular, Svelte, vanilla), and verifies every fix with before/after numbers, reverting anything that doesn't measurably improve.

**Structure:**

- `SKILL.md`: The three layers, the lap method (orient → baseline → diagnose → fix → verify), the ledger report format
- `references/<stack>.md`: One playbook per stack: profiling recipes, static code sweeps, ranked bottlenecks. `references/vanilla.md` also holds the DOM/CSS layer shared by all stacks

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill web-perf-tuning --global
```

### anglicize-repo

Translate a repository fully to English in one ordered pass: a glossary of domain terms fixed before any edit, then prose, then identifiers and file names, ending with a grep sweep and a test run. A preserve list keeps tests, wire formats, and locale files untouched. Use on repos that mix another language with English.

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill anglicize-repo --global
```

**Usage:** Ask for the full translation or scope it to prose only. The glossary gets reviewed before any file changes, and the identifier pass runs the test suite before the skill reports done.

### visual-feedback-loop

Force the agent to actually look at what it changed instead of assuming it matches the request. When the user provides a screenshot, mockup, or reference URL, describes a target look in words, or the change touches anything visible (UI, styling, charts, reports, PDFs, generated images), the skill runs a closed loop: write a visual contract from the reference, capture the real output at every named state, compare side by side, and close every delta — with evidence — before reporting done. Loop state persists in the project's `.feedback/` folder (app capture recipe, contract, captures, deltas), so a later run resumes instead of starting over. It adapts to the harness at runtime and refuses to claim a visual match when it cannot see.

**Structure:**

- `SKILL.md`: The loop (contract → capture → compare → fix), the resumable `.feedback/` state, the delta list, stop rules, and the pitfalls that produce false greens

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill visual-feedback-loop --global
```

**Usage:** Give the agent a reference (image, URL, or description) with your request. The agent builds a visual contract, shows the final capture next to the reference, and reports the closed delta list instead of "should look like you asked". Re-invoking it later resumes from `.feedback/`, reusing the app's capture recipe and the open deltas.

### ui-coherence

Keep every screen of an app reading as one product across sessions, models, and agents. The skill adopts the project's existing design source (`DESIGN.md`, tokens, theme) instead of duplicating it, then runs a persisted loop: inventory screens, shared components, and their consumers; audit seven dimensions of visual consistency; classify every difference as a justified deviation, an accident, or a system gap; fix shared tokens/components before screens; and validate every affected screen with real captures. State lives in a committed `.ui/` folder (`state.md` + `backlog.md`), so a cold start resumes at the next backlog item instead of re-auditing the app.

**Structure:**

- `SKILL.md`: The loop (load → inventory → audit → prioritize → implement shared-first → validate → persist), the classification rule, modes, stop criteria, and the pitfalls that turn coherence into uniformity
- `references/audit-checklist.md`: What to compare per dimension, accidental vs justified examples, and the evidence standard for a finding
- `templates/`: Skeletons for `.ui/state.md`, `.ui/backlog.md`, and a design system when the project has none

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill ui-coherence --global
```

**Usage:** Ask to audit the whole app, unify duplicated components, improve one screen without breaking the rest, or continue the design cycle. An ambiguous request starts in audit mode and changes no code until the backlog exists. The agent reports which screens were validated and what remains open; a shared component change revalidates every consumer.

### fork-pr

Sync a fork's branch to its upstream parent in one pass. Pushes the branch to origin first (with confirmation around force pushes), then opens a PR in the original repo — or refreshes the existing one — regenerating its Conventional Commits title, its body (What / Changes / Badges / compare link), and one CI badge per workflow on the synced branch from the current state on every run.

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill fork-pr --global
```

**Usage:** Run it inside the fork's checkout. The agent verifies the parent repo, resolves the base branch, pushes, and shows the drafted title and body before creating; later runs refresh the same PR in place instead of opening duplicates.

### django-orm-optimization

Full-stack Django ORM query optimization grounded in measured SQL counts, execution plans, and hydration cost — while preserving external response contracts without pagination. Built for APIs and jobs consumed by external apps (including other languages) where changing cardinality or wrapping arrays in a paginated envelope would break callers.

Routes bare invocations through a deterministic intake catalog (`optimize`, `propose`, or `audit` + exact target scope) and message invocations straight into execution. Measures multi-row baselines first (`CaptureQueriesContext`, duplicate detection, `EXPLAIN`), traces every lazy evaluation trigger across views, DRF serializers, Django Admin, templates, properties, and signals, applies contract-preserving optimizations in impact order (round-trip elimination, SQL pushdown, column projection, bulk writes, and `EXPLAIN`-backed indexes with lock-safe migrations), and verifies output parity plus `assertNumQueries` regression guards before reporting the before/after ledger.

**Structure:**

- `SKILL.md`: Contract invariant, Phase 0 routing (bare intake vs direct message), five-phase workflow (`Orient → Measure → Trace → Optimize → Verify`), pitfalls, and checklist
- `references/intake-questions.md`: Canonical questions, options, order, and approvals for bare invocations, missing-target prompts, and `propose`-mode confirmations
- `references/orm-patterns.md`: Relation loading, SQL pushdown (`Subquery`, `Exists`, `FilteredRelation`, `Window`), projection, bulk writes, and semantic traps
- `references/surface-traps.md`: DRF serializers/permissions/filters, Django Admin, templates, model `@property`/`__str__`, signals, and GraphQL
- `references/profiling-and-indexes.md`: `CaptureQueriesContext` and `EXPLAIN` recipes, ESR/partial/covering/GIN index design, and `AddIndexConcurrently` migrations

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill django-orm-optimization --global
```

**Usage:** Invoke with a target/message (e.g., optimize a slow Django endpoint, serializer, view, admin view, or job, or audit N+1 queries) to jump straight into profiling and optimization/reporting, or invoke bare (`/django-orm-optimization`) to pick the execution mode and target scope through a fixed question catalog before touching any code.

### feature-simplifier

Simplify, deduplicate, and re-order an overly complex feature proposal or client spec against an existing codebase before building it. Distills the core job into an atomic requirement ledger, inventories the target repo for existing models, services, permissions, notifications, and UI components, applies seven simplification lenses (`KEEP`, `REUSE`, `EXTEND`, `MERGE`, `SIMPLIFY`, `DEFER`, `CUT`), and reconstructs a phased blueprint with full requirement traceability.

**Structure:**

- `SKILL.md`: Four-phase workflow (`Distill → Inventory → Cut & Deduplicate → Re-order`), traceability/evidence invariants, pitfalls, and checklist
- `references/simplification-lenses.md`: Disposition definitions and the seven simplification lenses (infrastructure deduplication, entity collapse, state pruning, view consolidation, mechanism downgrade, audit unification, MVP slicing)
- `templates/simplified-feature.md`: Eight-section output blueprint with complexity delta, reuse map, phased slices, and requirement accounting table

**Install:**

```bash
npx skills add johanruizb/custom-skills --skill feature-simplifier --global
```

**Usage:** Paste a bloated client brief or feature idea (and point at the target repo when available). The agent returns a simplified, deduplicated, re-ordered blueprint and an accounting table showing what happened to every original requirement before any code is written.

## Requirements

- Node.js >= 18 (for `npx skills`)
- Git

## Credits

- [github/awesome-copilot](https://github.com/github/awesome-copilot): original git-commit skill (MIT)
- [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode): inspiration for custom skills workflows (MIT)
