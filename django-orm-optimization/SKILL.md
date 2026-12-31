---
name: django-orm-optimization
description: "Optimize or audit Django ORM queries (views, DRF serializers, admin, templates, tasks) while preserving unpaginated response contracts. Triggers: slow Django paths, N+1 or duplicate SQL, over-fetching, 'optimizar queries de django', 'optimizar el ORM', 'quitar N+1'."
license: MIT
metadata:
  author: johanruizb, OpenCode
  version: "1.2.0"
  platforms: [linux, macos, windows]
  hermes:
    tags: [django, orm, python, sql, performance, queries, n-plus-one, database, optimization]
    related_skills: [code-health]
---

# Django ORM Optimization

## Overview

End-to-end optimization of Django ORM queries grounded in measured SQL counts, execution plans, and hydration cost rather than guesswork.

**Contract Invariant:** Keep every external boundary **contract-preserving** — identical payload schema, field types, ordering, and the **complete matching dataset**. External consumers (including services written in other languages) break when a response switches to a paginated envelope or truncates rows. Optimize *how* SQL executes and Python materializes the full dataset; keep pagination, offset envelopes, and implicit row caps out of the solution unless the user explicitly asks for a contract change.

**Volume ceiling:** If eliminating round-trips, pushing computation into SQL, adding indexes, and projecting to lightweight dicts or contract-identical `StreamingHttpResponse` still hits a memory or timeout limit strictly from total row count, stop and report the measured ceiling with explicit trade-off options — never alter the caller contract silently.

**Iron law:** Measure query count, duplicate SQL, and execution plans on multi-row data before editing, and prove output **parity** plus before/after numbers before claiming a win.

## When to Use

- A Django view, DRF endpoint, GraphQL resolver, Admin changelist, Celery task, or management command is slow or memory-heavy on DB operations.
- Code triggers N+1 queries, duplicate SQL statements, per-row saves/deletes, or Python-side filtering/aggregation over QuerySets.
- User asks to optimize or audit Django ORM performance (`"optimize Django queries"`, `"optimizar queries de django"`, `"optimizar el ORM"`, `"quitar N+1"`, `"mejorar consultas django"`), or invokes the skill bare to select mode and scope interactively.

Don't use when:

- The bottleneck is frontend rendering, bundle weight, or UI fluidity — use `web-perf-tuning`.
- The task is a broad codebase security/complexity audit across non-ORM modules — use `code-health`.
- The user explicitly asks to design a new paginated API contract or change external response shapes.

## Harness Adaptation

Write and execute checks using whatever tools the harness provides; label unexecuted checks as unmeasured instead of guessing.

| Capability | Preferred | Fallback |
|---|---|---|
| Read/search/edit project code | File tools | Shell |
| Run tests, `manage.py shell`, or profiler scripts | Shell | Ask user to run the command and paste output |
| Ask canonical intake, confirmations, or contract clarifications | Structured ask tool | Exact numbered choices in conversation |

## Phase 0: Route Invocation & Lock Scope

Classify the invocation before inspecting target files or running queries:

1. **Bare invocation** (invoked with no message, or only naming/triggering the skill with no target or action):
   - Load `references/intake-questions.md` and execute its **Batch 1** and conditional **Batch 2** catalog questions verbatim.
   - Wait for the user's answers before scanning target code, running baselines, or editing files.
2. **Message invocation** (user provided a request or target):
   - Resolve **execution mode** from the message:
     - `audit` — message asks only to audit, inspect, check, or report without changing files (`"audit"`, `"auditar"`, `"sin editar"`, `"report only"`).
     - `propose` — message asks to diagnose and confirm a plan before editing (`"propose"`, `"plan fixes"`, `"ask before editing"`).
     - `optimize` (default) — message asks to fix, optimize, speed up, eliminate N+1, reduce queries, or add indexes.
   - Resolve **target scope** from the message (`specific` endpoint/view/serializer/admin/task/file, `app`, `diff`, or `project`, defaulting `surface_focus` to `all` unless narrowed by the message).
   - When the message already resolves scope, skip `references/intake-questions.md` and proceed directly to **Phase 1**.
   - When the message states an intent without a target (e.g., `"optimize Django ORM"`), keep the resolved `execution_mode`, load `references/intake-questions.md`, and ask only `target_scope` (plus its Batch 2 follow-up).

**Completion criterion:** `execution_mode` (`optimize` | `propose` | `audit`) and `target_scope` (`specific` | `app` | `diff` | `project`, plus concrete target paths, apps, or diff range) are locked before Phase 1 begins.

## Phase 1: Orient & Lock Contract

1. Detect exact versions and stack from `pyproject.toml`, `requirements*`/lockfiles, and Django settings:
   - **Django & Python versions** (controls `bulk_create(update_conflicts=...)`, `iterator(chunk_size=...)` + `prefetch_related`, `GeneratedField`, async ORM).
   - **Database engine** (`ENGINE` — PostgreSQL, MySQL/MariaDB, SQLite, Oracle; dictates index types, partial/concurrent index support, subquery optimization).
   - **ORM surfaces** in scope (Django views, DRF serializers/viewsets, `django-filter`, Admin, templates, GraphQL, signals, Celery/tasks) and **test runner** (`pytest-django` vs `manage.py test`).
2. Pin the target entry points matching the Phase-0 scope (`specific` named paths/symbols; `app`/`project` entry points filtered by `surface_focus`, prioritizing collection views/viewsets, list templates, admin changelists, GraphQL lists, and batch loops; `diff` touched ORM paths and direct callers) and map every downstream consumer of each `QuerySet` (loops, `@property` methods, serializers, templates, permissions, signals).
3. Lock the **caller contract**: external response format, field names/types, ordering guarantees (including tie-breakers), and full-set cardinality.

**Completion criterion:** Stack/DB versions, every entry point and downstream consumer, and the locked caller contract are written down before any profiling or edit.

## Phase 2: Measure Baseline

Load `references/profiling-and-indexes.md` when you need measurement snippets (`CaptureQueriesContext`, duplicate SQL detection, or `EXPLAIN` recipes).

1. Run the target path against realistic **multi-row** data (multiple parents each owning multiple related rows) so N+1 loops and sequential scans surface; 0–1 row fixtures hide both. When sweeping an `app` or `project`, measure the highest-impact collection paths first.
2. Record four baseline measurements:
   - Total SQL query count and duplicate SQL templates.
   - Total DB time and top slowest individual queries.
   - `EXPLAIN` / `EXPLAIN ANALYZE` plan for the heaviest queries (sequential scans, sort spills, unindexed predicates).
   - Python elapsed time and row volume when large result sets are hydrated.
3. If no runnable DB/test fixture is available, document the block and label static findings as *unmeasured*.

**Completion criterion:** Every target path has a recorded multi-row baseline with query count, duplicate count, slowest SQL, and execution plan (or a documented runtime block).

## Phase 3: Trace Every Query Trigger

1. Follow execution from `QuerySet` creation through every evaluation trigger: iteration, `len()`/`bool()`/`list()`, indexing/slicing, `.count()`/`.exists()`, FK/OneToOne/reverse/M2M attribute access, `@property` DB calls, serializers, permissions, filters, templates, admin methods, and `save()`/`m2m_changed` signals.
2. Load `references/surface-traps.md` whenever the target path runs through DRF, Django Admin, templates, GraphQL, or signals/model properties.
3. Map every SQL query from Phase 2 (and any static trigger site) to a `file:line` cause and classify it:
   - **Round-trip excess** — N+1 loads, duplicate identical queries, per-row reads/writes.
   - **Missing pushdown** — filtering, counting, existence checks, conditional logic, sorting, or aggregating in Python.
   - **Over-fetching / hydration waste** — unused heavy columns, full `Model` hydration when dicts/tuples suffice, unchunked internal loops.
   - **Plan / index bottleneck** — sequential scans, unindexed filter/join/sort columns, suboptimal subquery/OR/wildcard SQL.

**Completion criterion:** Every query observed in Phase 2 (or static trigger when blocked) is mapped to `file:line` and one of the four classes, with zero unattributed queries in the target path.

## Phase 4: Optimize (Contract-Preserving)

Check `execution_mode` before editing any file:

- **`audit` mode:** Skip Phase 4 edits and proceed directly to **Phase 5** to deliver the read-only findings ledger.
- **`propose` mode:** Present the prioritized findings, planned ORM rewrites, and any proposed model indexes/migrations; load `references/intake-questions.md` and ask `apply_confirmation` (plus `selected_targets` when chosen). Proceed below only for approved changes (`apply_all`, `orm_only`, or `select_targets`); on `audit_only`, jump to **Phase 5** read-only reporting.
- **`optimize` mode:** Proceed directly below.

Load `references/orm-patterns.md` for ORM rewrite patterns and semantic traps. Load `references/profiling-and-indexes.md` whenever `EXPLAIN` points to missing indexes or migration lock risks.

Apply changes in descending impact order (restricted to approved targets when `apply_confirmation=select_targets`):

1. **Eliminate round-trips:** `select_related` (FK/OneToOne), `prefetch_related` + custom `Prefetch(queryset=..., to_attr=...)` (reverse FK/M2M, filtered or column-trimmed prefetches), `prefetch_related_objects`, `in_bulk`, `bulk_create` / `bulk_update` / queryset `.update()` and `.delete()`.
2. **Push computation into SQL:** `annotate` / `aggregate`, `Subquery` + `OuterRef` (clearing default `.order_by()` when grouping), `Exists`, `FilteredRelation`, `Case`/`When`, `F`/`Q`, `Window`, DB `.count()`/`.exists()` when rows are not iterated, and `RawSQL` / CTEs only when the ORM cannot produce an efficient plan.
3. **Trim payload & hydration:** `.values()` / `.values_list()` when downstream code does not need model instances; `.only()` / `.defer()` only after auditing every downstream attribute read; `.iterator(chunk_size=...)` strictly for internal batch/streaming processing (following the project's Django version rules with `prefetch_related`).
4. **Align DB indexes (skip when `apply_confirmation=orm_only`):** Add composite (Equality → Sort → Range), partial (`condition=Q(...)`), covering (`include=[...]`), or GIN/trigram `Meta.indexes` backed by `EXPLAIN` evidence; author lock-safe migration **files** locally for review (e.g., `AddIndexConcurrently` with `atomic = False` on large PostgreSQL tables), validate with `makemigrations --check --dry-run`, and leave running `migrate` or any live DDL (`CREATE`/`DROP INDEX`) to the operator after explicit approval.
5. **Preserve semantics:** Avoid multi-M2M `Count` cartesian products (`Subquery` instead of wide joins), guard `NULL` three-valued logic (`exclude` vs `~Q`), and keep explicit `order_by` tie-breakers when caller ordering matters.
6. **Respect the contract ceiling:** If full-set serialization remains CPU/memory-bound after steps 1–4, switch serialization input to `.values()` dicts or stream the identical unpaginated payload shape (`StreamingHttpResponse`), or escalate to the user instead of adding pagination.

**Completion criterion:** All approved bottlenecks are addressed (or Phase 4 is cleanly skipped in `audit`/`audit_only` runs), the locked caller contract is intact (zero pagination or row truncation introduced), and any new indexes include valid migrations.

## Phase 5: Verify Parity, Lock Regressions & Report

- **Edit runs (`optimize` or approved `propose`):**
  1. Re-run the exact Phase-2 baseline measurement on the modified code and multi-row fixture.
  2. Verify **parity**: compare before/after payloads or return values across normal, empty, `NULL`, and multi-child cases — identical schema, types, ordering, and complete row count.
  3. Run the test suite and add or update `assertNumQueries` (`django_assert_num_queries` in pytest) assertions so query-count regressions fail CI.
  4. Revert any change that adds complexity without a measured win or fails parity.
  5. Present the **ledger** and summary:

| Target | Class | Fix | Queries (Before → After) | DB / Total Time | Parity & Migrations |
|---|---|---|---|---|---|

- **Read-only runs (`audit` or `propose` stopped at `audit_only`):** confirm zero files were modified and present the prioritized **audit ledger**:

| Target | Class | Baseline Queries & Time | Trigger (`file:line`) | Recommended Fix & Contract Notes |
|---|---|---|---|---|

Include any unmeasured constraints, migrations added, tests added/run, and volume ceilings if encountered.

**Completion criterion:** Output matches the active mode — fresh before/after metrics, parity verification, passing tests, and ledger for edits; or a verified read-only findings ledger with zero file edits for `audit` / `audit_only`.

## Common Pitfalls

- **Improvising intake or editing out of mode.** Bare invocations follow `references/intake-questions.md` verbatim instead of guessing targets or inventing questions; `audit` runs and unapproved `propose` runs leave project files untouched.
- **Judging from 0–1 row fixtures.** Single-row tests hide N+1 loops and let sequential scans look instant.
- **Breaking external consumers with pagination.** Wrapping a list response in `{count, next, results}` or adding `pagination_class` / `LIMIT` breaks cross-language callers.
- **Defeating `prefetch_related` downstream.** Calling `.filter()`, `.order_by()`, `.count()`, or `.exists()` on a prefetched manager re-queries the DB per parent; use `Prefetch(..., to_attr=...)` and plain Python ops on the list.
- **Multi-join `Count` / `Sum` inflation.** Annotating aggregates across two `many` relations in one query creates a SQL cross-product; use scalar `Subquery` annotations with `.order_by()` cleared.
- **Forgetting `Meta.ordering` inside `Subquery` / `values().annotate()`.** Default model ordering injects unexpected `GROUP BY` columns and breaks aggregation grouping or adds sort overhead.
- **Deferred-field N+1s from `only()` / `defer()`.** Every deferred column read later by a serializer, `__str__`, template, or signal triggers a per-row `SELECT`.
- **Silent side-effect skips in bulk ops.** `bulk_create`, `bulk_update`, and `.update()` skip `Model.save()`, `pre_save`/`post_save` signals, and `bulk_update` skips `auto_now` unless explicitly listed.
- **Speculative indexing.** Adding indexes without `EXPLAIN` evidence slows writes and risks table locks in production migrations.

## Verification Checklist

- [ ] Phase 0 locked `execution_mode` and `target_scope` (from user message or canonical intake) before inspecting targets or editing.
- [ ] Django, Python, and DB engine versions confirmed from project files.
- [ ] Caller contract locked; zero pagination, offset envelopes, or row caps introduced.
- [ ] Multi-row baseline measured before editing (or runtime block explicitly documented).
- [ ] Every observed query mapped to `file:line` and classified (round-trip, pushdown, hydration, plan/index).
- [ ] Rewrites preserve SQL semantics (`Subquery` vs multi-M2M cross-products, `NULL` logic, ordering tie-breakers).
- [ ] Any new indexes justified by `EXPLAIN`, backed by lock-safe migration files authored for review (when permitted by mode), with live DDL left operator-run.
- [ ] Before/after parity verified and query-count regression tests (`assertNumQueries`) added and passing (for edit runs).
- [ ] Final ledger matches active mode (before → after metrics for edits; read-only prioritized findings for `audit`).
