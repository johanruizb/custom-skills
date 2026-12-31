# Canonical Intake & Confirmation Questions

Reference for **Phase 0** (bare invocations or messages missing a target) and **Phase 3 → Phase 4** (`propose` approval). Use the exact questions, headers, options, order, and selection modes below so repeated invocations behave identically.

---

## Protocol

1. **Complete call.** Always pass the entry's exact `question`, `header`, `options`, order, and selection mode. Never emit an empty ask call, guess missing targets, or invent extra options.
2. **One decision per question.** Keep `execution_mode` and `target_scope` as separate questions.
3. **Batching.**
   - Bare invocation Batch 1: ask `execution_mode` and `target_scope` together when the structured ask tool supports multiple questions; otherwise ask `execution_mode` first, then `target_scope`.
   - Batch 2: ask only the conditional follow-up(s) required by `target_scope`. When `target_scope=app`, batch `target_apps` and `surface_focus` together.
4. **Language.** Use the catalog text verbatim on English or bare invocations without prior language context. When the conversation is already in another language (e.g., Spanish), translate question text and option labels directly while keeping canonical `value`s, order, selection mode, and defaults fixed.
5. **Custom free-text shortcut.** If the user enters an explicit path, endpoint, view, serializer, or task via the custom answer field on `target_scope`, record `target_scope=specific` and `target_identifier=<input>`, and skip asking `target_identifier`.
6. **Free-text entries.** Use the harness's custom input affordance or present the exact prompt in conversation. When a structured ask tool requires at least one option, pass the single option `Enter value` (`Type the value in the custom answer`). Re-ask the same exact question on invalid or empty input.

---

## Batch 1: Bare-Invocation Intake

### `execution_mode`

- **Header**: `Mode`
- **Question**: `How should this Django ORM run proceed?`
- **Selection**: single
- **Default**: `optimize`

| Value | Label | Description |
|---|---|---|
| `optimize` | Optimize end-to-end (Recommended) | Measure baseline, apply contract-preserving ORM/index fixes, and verify parity and tests. |
| `propose` | Audit first, then approve fixes | Measure baseline and trace query triggers, present the plan, and edit only after approval. |
| `audit` | Audit only (read-only) | Measure baseline, trace query triggers, and deliver a prioritized report without editing files. |

### `target_scope`

- **Header**: `Scope`
- **Question**: `What should this run target?`
- **Selection**: single
- **Default**: none
- **Condition**: Ask in Batch 1 on bare invocation, or alone in Phase 0 when a user message states an intent without a target.

| Value | Label | Description | Follow-up |
|---|---|---|---|
| `specific` | Specific endpoint, view, task, or file | Target a named URL, view, DRF ViewSet/serializer, Admin class, task, command, or file path. | `target_identifier` |
| `app` | Specific Django app(s) | Cover ORM queries across one or more Django apps in this repository. | `target_apps` + `surface_focus` |
| `diff` | Recent git changes | Focus on ORM paths touched by uncommitted changes or the current branch. | `diff_range` (conditional) |
| `project` | Whole project sweep | Survey Django ORM paths across the repository and prioritize top bottlenecks. | `surface_focus` |

---

## Batch 2: Conditional Scope Follow-Ups

### `target_identifier`

- **Condition**: Ask when `target_scope=specific` and no target identifier was given yet.
- **Header**: `Target`
- **Question**: `Which endpoint, URL, view, serializer, admin class, task, command, or file path should be targeted?`
- **Selection**: free text
- **Validation**: Must be non-empty and resolve to at least one matching route, symbol, or file in the workspace; if not found, state what failed to match and re-ask this exact question.

### `target_apps`

- **Condition**: Ask when `target_scope=app`.
- **Preparation (before asking)**: Scan `INSTALLED_APPS` in project settings (excluding `django.*` and third-party packages) and local directories containing `apps.py`, `models.py`, or `views.py` (ignoring `.venv`, `venv`, `node_modules`, migrations, and test-only folders). Sort detected local apps alphabetically by app name.
- **Header**: `Django apps`
- **Question**: `Which Django apps should be covered?`
- **Selection**: multiple
- **Options**: One option per detected local app, sorted alphabetically (`label` = app name, `description` = relative path).
- **Fallback**: If zero local apps are auto-detected or the list exceeds the structured ask tool's option limit, print the sorted app list (when detected) in conversation and ask `target_app_paths` instead.

### `target_app_paths`

- **Condition**: Fallback only when `target_apps` cannot present the option list directly.
- **Header**: `App paths`
- **Question**: `Which Django app(s) should be covered? Enter comma-separated app names or relative folder paths.`
- **Selection**: free text
- **Validation**: Every entry must resolve to an existing app or folder in the repository; reject invalid entries and re-ask this exact question.

### `diff_range`

- **Condition**: Evaluate when `target_scope=diff`. Check `git status --porcelain` and branch commits ahead of the default/base branch (`main`/`master`/`origin/HEAD`).
  - If git is unavailable or not a git repository, report that and re-ask `target_scope` without `diff`.
  - If only uncommitted changes exist, record `diff_range=uncommitted` without asking.
  - If the tree is clean and only branch commits exist, record `diff_range=branch` without asking.
  - If neither uncommitted changes nor branch commits exist, report that the working tree and branch have no diff and re-ask `target_scope`.
  - Ask `diff_range` **only** when both uncommitted changes and branch commits exist:
- **Header**: `Diff range`
- **Question**: `Both uncommitted changes and branch commits exist. Which changes should be covered?`
- **Selection**: single
- **Default**: `uncommitted`

| Value | Label | Description |
|---|---|---|
| `uncommitted` | Uncommitted changes (Recommended) | Staged and unstaged working-tree changes against `HEAD`. |
| `branch` | Branch commits | Committed changes on the current branch relative to the base branch. |
| `both` | Uncommitted + branch commits | All working-tree and branch changes relative to the base branch. |

### `surface_focus`

- **Condition**: Ask when `target_scope=app` (batched with `target_apps`) or `target_scope=project`.
- **Header**: `Surfaces`
- **Question**: `Which ORM surfaces should be prioritized?`
- **Selection**: multiple
- **Default**: `all`
- **Rule**: If `all` is included in the selection, cover all ORM surfaces present in scope.

| Value | Label | Description |
|---|---|---|
| `all` | All ORM surfaces (Recommended) | Views, DRF, Admin, templates, tasks, commands, and GraphQL. |
| `views_drf` | Views & DRF APIs | Django views, DRF ViewSets/serializers, permissions, and filters. |
| `admin` | Django Admin | ModelAdmin changelists, inlines, forms, and admin methods. |
| `tasks_commands` | Tasks & commands | Celery/background tasks, management commands, and batch jobs. |
| `templates_graphql` | Templates & GraphQL | Django templates, GraphQL resolvers, and model properties/signals. |

---

## Phase 3 → Phase 4 Gate (`propose` Mode Only)

### `apply_confirmation`

- **Condition**: Ask after Phase 3 when `execution_mode=propose`. Present the ranked findings, proposed ORM rewrites, and any proposed model indexes/migrations before calling this question.
- **Header**: `Apply fixes`
- **Question**: `Proceed with these ORM optimizations?`
- **Selection**: single
- **Default**: none (edits start only on explicit approval)

| Value | Label | Description | Next |
|---|---|---|---|
| `apply_all` | Apply all proposed fixes (Recommended) | Apply ORM rewrites, justified index migration files (unapplied to live DBs), and regression tests. | Phase 4 (full) → Phase 5 |
| `orm_only` | Apply ORM fixes only (no migrations) | Apply query, prefetch, pushdown, and projection fixes; skip model indexes and migrations. | Phase 4 (skip step 4 indexes) → Phase 5 |
| `select_targets` | Choose specific targets | Provide which targets or numbered findings from the plan to fix. | Ask `selected_targets` → Phase 4 → Phase 5 |
| `audit_only` | Stop with audit report | Keep files untouched and close with the measured audit ledger. | Phase 5 (read-only ledger) |

### `selected_targets`

- **Condition**: Ask when `apply_confirmation=select_targets`.
- **Header**: `Selected targets`
- **Question**: `Which targets or finding numbers from the plan should be fixed? Enter comma-separated numbers or names.`
- **Selection**: free text
- **Validation**: Every entry must match a target or numbered finding in the presented plan; reject unrecognized entries and re-ask this exact question.
