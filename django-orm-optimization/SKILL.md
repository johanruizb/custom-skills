---
name: django-orm-optimization
description: "Optimize Django ORM queries across views, DRF serializers, admin, templates, and tasks while preserving response contracts without pagination. Use when a Django path is slow, triggers N+1 or duplicate SQL, over-fetches rows or columns, or the user asks to optimize Django queries ('optimizar queries de django', 'optimizar el ORM', 'quitar N+1', 'mejorar consultas django')."
license: MIT
metadata:
  author: johanruizb, OpenCode
  version: "1.0.0"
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
- User asks to optimize Django ORM performance (`"optimize Django queries"`, `"optimizar queries de django"`, `"optimizar el ORM"`, `"quitar N+1"`, `"mejorar consultas django"`).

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
| Clarify contract ambiguities or volume ceilings | Structured ask tool | Numbered choices in conversation |

## Phase 1: Orient & Lock Contract

1. Detect exact versions and stack from `pyproject.toml`, `requirements*`/lockfiles, and Django settings:
   - **Django & Python versions** (controls `bulk_create(update_conflicts=...)`, `iterator(chunk_size=...)` + `prefetch_related`, `GeneratedField`, async ORM).
   - **Database engine** (`ENGINE` — PostgreSQL, MySQL/MariaDB, SQLite, Oracle; dictates index types, partial/concurrent index support, subquery optimization).
   - **ORM surfaces** in scope (Django views, DRF serializers/viewsets, `django-filter`, Admin, templates, GraphQL, signals, Celery/tasks) and **test runner** (`pytest-django` vs `manage.py test`).
2. Pin the target entry points and map every downstream consumer of each `QuerySet` (loops, `@property` methods, serializers, templates, permissions, signals).
3. Lock the **caller contract**: external response format, field names/types, ordering guarantees (including tie-breakers), and full-set cardinality.

**Completion criterion:** Stack/DB versions, every entry point and downstream consumer, and the locked caller contract are written down before any profiling or edit.

## Phase 2: Measure Baseline

Load `references/profiling-and-indexes.md` when you need measurement snippets (`CaptureQueriesContext`, duplicate SQL detection, or `EXPLAIN` recipes).

1. Run the target path against realistic **multi-row** data (multiple parents each owning multiple related rows) so N+1 loops and sequential scans surface; 0–1 row fixtures hide both.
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

Load `references/orm-patterns.md` for ORM rewrite patterns and semantic traps. Load `references/profiling-and-indexes.md` whenever `EXPLAIN` points to missing indexes or migration lock risks.

Apply changes in descending impact order:

1. **Eliminate round-trips:** `select_related` (FK/OneToOne), `prefetch_related` + custom `Prefetch(queryset=..., to_attr=...)` (reverse FK/M2M, filtered or column-trimmed prefetches), `prefetch_related_objects`, `in_bulk`, `bulk_create` / `bulk_update` / queryset `.update()` and `.delete()`.
2. **Push computation into SQL:** `annotate` / `aggregate`, `Subquery` + `OuterRef` (clearing default `.order_by()` when grouping), `Exists`, `FilteredRelation`, `Case`/`When`, `F`/`Q`, `Window`, DB `.count()`/`.exists()` when rows are not iterated, and `RawSQL` / CTEs only when the ORM cannot produce an efficient plan.
3. **Trim payload & hydration:** `.values()` / `.values_list()` when downstream code does not need model instances; `.only()` / `.defer()` only after auditing every downstream attribute read; `.iterator(chunk_size=...)` strictly for internal batch/streaming processing (following the project's Django version rules with `prefetch_related`).
4. **Align DB indexes:** Add composite (Equality → Sort → Range), partial (`condition=Q(...)`), covering (`include=[...]`), or GIN/trigram `Meta.indexes` backed by `EXPLAIN` evidence; author lock-safe migrations (e.g., `AddIndexConcurrently` with `atomic = False` on large PostgreSQL tables).
5. **Preserve semantics:** Avoid multi-M2M `Count` cartesian products (`Subquery` instead of wide joins), guard `NULL` three-valued logic (`exclude` vs `~Q`), and keep explicit `order_by` tie-breakers when caller ordering matters.
6. **Respect the contract ceiling:** If full-set serialization remains CPU/memory-bound after steps 1–4, switch serialization input to `.values()` dicts or stream the identical unpaginated payload shape (`StreamingHttpResponse`), or escalate to the user instead of adding pagination.

**Completion criterion:** All prioritized bottlenecks are addressed, the locked caller contract is intact (zero pagination or row truncation introduced), and any new indexes include valid migrations.

## Phase 5: Verify Parity, Lock Regressions & Report

1. Re-run the exact Phase-2 baseline measurement on the modified code and multi-row fixture.
2. Verify **parity**: compare before/after payloads or return values across normal, empty, `NULL`, and multi-child cases — identical schema, types, ordering, and complete row count.
3. Run the test suite and add or update `assertNumQueries` (`django_assert_num_queries` in pytest) assertions so query-count regressions fail CI.
4. Revert any change that adds complexity without a measured win or fails parity.
5. Present the **ledger** and summary:

| Target | Class | Fix | Queries (Before → After) | DB / Total Time | Parity & Migrations |
|---|---|---|---|---|---|

Include any unmeasured constraints, migrations added, tests added/run, and volume ceilings if encountered.

**Completion criterion:** Fresh before/after metrics, parity verification, and passing tests (with query-count regression checks where supported) are observed and reported in the ledger.

## Common Pitfalls

- **Judging from 0–1 row fixtures.** Single-row tests hide N+1 loops and let sequential scans look instant.
- **Breaking external consumers with pagination.** Wrapping a list response in `{count, next, results}` or adding `pagination_class` / `LIMIT` breaks cross-language callers.
- **Defeating `prefetch_related` downstream.** Calling `.filter()`, `.order_by()`, `.count()`, or `.exists()` on a prefetched manager re-queries the DB per parent; use `Prefetch(..., to_attr=...)` and plain Python ops on the list.
- **Multi-join `Count` / `Sum` inflation.** Annotating aggregates across two `many` relations in one query creates a SQL cross-product; use scalar `Subquery` annotations with `.order_by()` cleared.
- **Forgetting `Meta.ordering` inside `Subquery` / `values().annotate()`.** Default model ordering injects unexpected `GROUP BY` columns and breaks aggregation grouping or adds sort overhead.
- **Deferred-field N+1s from `only()` / `defer()`.** Every deferred column read later by a serializer, `__str__`, template, or signal triggers a per-row `SELECT`.
- **Silent side-effect skips in bulk ops.** `bulk_create`, `bulk_update`, and `.update()` skip `Model.save()`, `pre_save`/`post_save` signals, and `bulk_update` skips `auto_now` unless explicitly listed.
- **Speculative indexing.** Adding indexes without `EXPLAIN` evidence slows writes and risks table locks in production migrations.

## Verification Checklist

- [ ] Django, Python, and DB engine versions confirmed from project files.
- [ ] Caller contract locked; zero pagination, offset envelopes, or row caps introduced.
- [ ] Multi-row baseline measured before editing (or runtime block explicitly documented).
- [ ] Every observed query mapped to `file:line` and classified (round-trip, pushdown, hydration, plan/index).
- [ ] Rewrites preserve SQL semantics (`Subquery` vs multi-M2M cross-products, `NULL` logic, ordering tie-breakers).
- [ ] Any new indexes justified by `EXPLAIN` and backed by safe migrations.
- [ ] Before/after parity verified and query-count regression tests (`assertNumQueries`) added and passing.
- [ ] Final ledger reports measured before → after evidence.
