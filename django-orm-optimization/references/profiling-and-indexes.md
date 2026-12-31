# Profiling Recipes & Database Indexing

Reference for Phase 2 (measuring SQL/plans) and Phase 4 (adding justified indexes and lock-safe migrations).

---

## 1. Measuring Queries & Duplicates (Phase 2 & Phase 5)

### Snippet: Query Count, Duplicates & Slowest SQL (`CaptureQueriesContext`)
Run via `manage.py shell` or a temporary test against realistic multi-row data:

```python
import re
import time
from collections import Counter
from django.db import connection, reset_queries
from django.test.utils import CaptureQueriesContext

def normalize_sql(sql: str) -> str:
    s = re.sub(r"'(?:''|[^'])*'", "?", sql)
    s = re.sub(r"\b\d+\b", "?", s)
    return re.sub(r"\bIN\s*\([^)]*\)", "IN (?)", s, flags=re.IGNORECASE)

reset_queries()
t0 = time.perf_counter()
with CaptureQueriesContext(connection) as ctx:
    result = run_target_call()  # execute view / serializer / service / task
elapsed_ms = (time.perf_counter() - t0) * 1000

sql_times = [float(q.get("time", 0)) * 1000 for q in ctx.captured_queries]
normalized = Counter(normalize_sql(q["sql"]) for q in ctx.captured_queries)

print(f"Total queries: {len(ctx)} | SQL time: {sum(sql_times):.2f} ms | Wall time: {elapsed_ms:.2f} ms")
print("Top repeated SQL templates:", normalized.most_common(5))
for q in sorted(ctx.captured_queries, key=lambda x: float(x.get("time", 0)), reverse=True)[:5]:
    print(f"{float(q.get('time', 0)) * 1000:.2f} ms -> {q['sql'][:240]}")
```

Note: `CaptureQueriesContext` captures SQL even when `DEBUG = False`! (Whereas `connection.queries` requires `DEBUG = True`.)

### Regression Guard in Tests
Lock the optimized query ceiling in the test suite:

```python
# unittest / django.test.TestCase
with self.assertNumQueries(3):
    response = self.client.get("/api/orders/")

# pytest-django
def test_orders_query_count(client, django_assert_num_queries):
    with django_assert_num_queries(3):
        response = client.get("/api/orders/")
```

Remember to seed **at least 3 parent rows × 3 child rows** in query-count tests so any N+1 immediately exceeds the expected constant query count.

---

## 2. Execution Plan Inspection (`EXPLAIN`)

Always inspect the plan of the top slowest queries and any query scanning growing tables:

```python
# PostgreSQL (shows actual row counts, buffers, and timing — read-only SELECT only!)
print(qs.explain(analyze=True, buffers=True, verbose=True))

# MySQL 8+ / MariaDB / SQLite (analyze support varies by backend/version)
print(qs.explain(analyze=True))
# Fallback if analyze=True is unsupported on the backend/version:
print(qs.explain())
```

Safety note: `EXPLAIN ANALYZE` executes the query. Only run `analyze=True` on read `SELECT` querysets (or inside a rolled-back transaction).

### Plan Signals to Fix
- **PostgreSQL `Seq Scan` with high `Rows Removed by Filter`:** Missing selective index, non-sargable predicate (`LOWER(col)` without functional index, `EXTRACT(...)`, leading-wildcard `LIKE '%foo%'`), or low selectivity where a partial index (`condition=Q(...)`) fits better.
- **PostgreSQL `Sort Method: external merge` / `Sort` before `Limit`:** Missing trailing sort column in composite index.
- **`Nested Loop` over large inner table without `Index Scan`:** Unindexed join/FK column or correlated `Subquery` lacking composite `(outer_fk, filter_col, sort_col)` index.
- **SQLite `SCAN TABLE` instead of `SEARCH TABLE USING INDEX`:** Missing index or mismatched column order.

---

## 3. Index Design Rules

Only add indexes backed by Phase-2/Phase-3 query shapes and `EXPLAIN` output. Every extra index slows `INSERT`/`UPDATE`/`DELETE` and takes storage.

### Composite Index Column Order (ESR Rule)
Order columns in `models.Index(fields=[...])`:
1. **E — Equality** predicates (`tenant_id`, `status`, `is_active`) — most selective or always-filtered first.
2. **S — Sort** columns (`-created_at`, `priority`).
3. **R — Range** predicates (`created_at__gte`, `amount__gt`).

```python
class Meta:
    indexes = [
        models.Index(fields=["account", "status", "-created_at"], name="ord_acct_stat_created_idx"),
    ]
```

### Partial Indexes (High Impact on Skewed Data)
When 95% of rows are archived/processed and queries target `status="pending"` or `deleted_at__isnull=True`:

```python
models.Index(
    fields=["account", "-created_at"],
    condition=Q(deleted_at__isnull=True),
    name="ord_active_acct_created_idx",
)
```
Supported on PostgreSQL and SQLite (Django 2.2+). Not supported on MySQL.

### Covering Indexes (`include`, PostgreSQL 11+ / Django 3.2+)
When hot `.values(...)` or `.only(...)` queries scan an index only to fetch 1–2 extra non-key columns:

```python
models.Index(
    fields=["account", "-created_at"],
    include=["total_cents", "currency"],
    name="ord_acct_cover_idx",
)
```
Enables `Index Only Scan` without bloating the B-tree search keys.

### Case-Insensitive & Text / JSON Lookups (PostgreSQL)
- Standard B-tree indexes do **not** speed up `icontains` or `iexact`.
- **`iexact`:** Functional index on `Lower("email")`:
  `models.Index(Lower("email"), name="user_email_lower_idx")` (Django 3.2+).
- **`icontains` / `istartswith`:** `GinIndex(OpClass(Upper("name"), name="gin_trgm_ops"), name="...")` (requires `pg_trgm` extension) or `SearchVectorField` + `GinIndex` for full-text search.
- **`JSONField` `__contains` / `__has_key`:** `GinIndex(fields=["payload"], name="...")`.

### ForeignKey Index Awareness
- Django sets `db_index=True` on `ForeignKey` by default.
- If a composite index already starts with that exact FK column (e.g., `["account", "-created_at"]`), keeping the redundant single-column FK index is sometimes unnecessary — check whether queries filter on `account` alone (the composite index's leading column already serves `account`-only lookups!).

---

## 4. Lock-Safe Index Migrations (PostgreSQL)

Standard `migrations.AddIndex` acquires a `SHARE` lock on PostgreSQL, blocking concurrent writes while the index builds. On non-trivial production tables:

```python
from django.contrib.postgres.operations import AddIndexConcurrently
from django.db import migrations, models

class Migration(migrations.Migration):
    atomic = False  # required for CONCURRENTLY

    operations = [
        AddIndexConcurrently(
            model_name="order",
            index=models.Index(
                fields=["account", "status", "-created_at"],
                name="ord_acct_stat_created_idx",
            ),
        ),
    ]
```

Checklist when authoring concurrent index migration files for operator review:
- Verify `makemigrations` matches `Meta.indexes` state if using `AddIndexConcurrently` (replace `migrations.AddIndex` with `AddIndexConcurrently` and set `atomic = False`, keeping the exact `model_name` and `index` definition so Django's migration state stays in sync).
- `AddIndexConcurrently` cannot run inside a transaction (`atomic = False`); if a run fails mid-build on Postgres, report the resulting `INVALID` index name with a `DROP INDEX CONCURRENTLY` recovery note for the operator to review and execute after approval. Leave live `migrate` and `DROP INDEX` execution to the operator.
- Always run `python3 manage.py makemigrations --check --dry-run` (or the project virtualenv's `python`) after editing models/migrations to verify state consistency.
