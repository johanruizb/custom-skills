# Django ORM Query & Hydration Patterns

Reference for Phase 4. Select only the patterns matching the bottleneck class found in Phase 3, and apply the paired traps check before committing any rewrite.

---

## 1. Round-Trip Elimination (Relations & Lookups)

### `select_related` (Single-Valued Relations)
- **Use for:** Forward `ForeignKey`, forward `OneToOneField`, and reverse `OneToOneField`. Generates a SQL `JOIN` in the main query.
- **Nested chains:** `Order.objects.select_related("customer__country", "shipping_address")`.
- **Traps:**
  - Nullable FKs and reverse `OneToOneField` produce `LEFT OUTER JOIN` (safe, slightly wider scan). Non-nullable FKs produce `INNER JOIN`.
  - Deep chains (`a__b__c__d`) join many wide tables; pair with `.only()` or `.values()` when only a few fields are read.
  - Reverse `OneToOneField` access (`user.profile`) raises `RelatedObjectDoesNotExist` when missing even with `select_related`, though it costs 0 extra queries if `select_related("profile")` was applied.

### `prefetch_related` & `Prefetch` (Multi-Valued Relations)
- **Use for:** Reverse `ForeignKey`, `ManyToManyField`, `GenericRelation`, `GenericForeignKey`. Executes 1 extra `WHERE id IN (...)` query per lookup and stitches in Python.
- **Filtered / trimmed / sorted children (`to_attr`):**
  ```python
  active_items = Prefetch(
      "items",
      queryset=(
          OrderItem.objects
          .filter(is_active=True)
          .select_related("product")
          .only("id", "order_id", "qty", "product_id", "product__sku")
          .order_by("id")
      ),
      to_attr="active_items_list",
  )
  orders = Order.objects.prefetch_related(active_items)
  ```
- **Traps:**
  - **Cache bypass:** Calling `order.items.filter(...)`, `order.items.order_by(...)`, `order.items.count()`, or `order.items.exists()` in Python ignores `prefetch_related` and runs an N+1 query per row. Always iterate `order.active_items_list` (a plain Python `list`, so `len(...)`, `bool(...)`, and comprehension cost 0 queries).
  - **Missing join key in `only()`:** When using `.only(...)` inside a reverse-FK `Prefetch`, always include the FK pointing back to the parent (e.g., `"order_id"`). Omitting it forces Django to lazy-load that FK per child row.
  - **`Prefetch` + `select_related` nesting:** Prefetched querysets can chain `.select_related(...)` and `.annotate(...)` cleanly.
  - **Already-materialized instances:** Use `prefetch_related_objects(instances, *lookups)` when objects came from `RawSQL`, polymorphic assembly, or multiple filtered slices.

### `in_bulk` (Batch Dictionary Lookups)
- **Use for:** Mapping IDs or unique keys to objects in one query (`User.objects.filter(is_active=True).in_bulk(user_ids)` → `{id: User}`), or avoiding per-row `get()` inside sync/import loops.
- Combine with `.only(...)` or `.values(...)` indexed by key when full models are unnecessary.

---

## 2. SQL Pushdown (`annotate`, `Subquery`, `Exists`, `FilteredRelation`)

### Scalar `Subquery` + `OuterRef` (Avoids Multi-Join Blowup)
- **Problem:** Annotating two multi-valued relations in one query:
  `Author.objects.annotate(books_n=Count("books"), awards_n=Count("awards"))`
  multiplies `books × awards` rows before counting, inflating both numbers (and `distinct=True` is slow and breaks `Sum` when duplicates share values).
- **Fix:** Push each aggregate into an independent correlated `Subquery`, clearing `Meta.ordering` with `.order_by()`:
  ```python
  book_count_sq = (
      Book.objects
      .filter(author_id=OuterRef("pk"))
      .order_by()  # critical: clears Meta.ordering before values/annotate
      .values("author_id")
      .annotate(c=Count("*"))
      .values("c")
  )
  authors = Author.objects.annotate(
      book_count=Coalesce(Subquery(book_count_sq, output_field=IntegerField()), 0)
  )
  ```
- **Latest-child-per-parent pattern (top-1 without N+1):**
  ```python
  latest_note = (
      Note.objects
      .filter(ticket_id=OuterRef("pk"))
      .order_by("-created_at", "-id")
      .values("body")[:1]
  )
  tickets = Ticket.objects.annotate(last_note=Subquery(latest_note))
  ```

### `Exists` (Short-Circuit Membership)
- **Use instead of:** `.filter(items__status="paid").distinct()` or `pk__in=subquery` when checking relation existence or adding boolean flags:
  ```python
  has_paid = OrderItem.objects.filter(order_id=OuterRef("pk"), status="paid")
  orders = Order.objects.annotate(has_paid_item=Exists(has_paid)).filter(has_paid_item=True)
  ```
- Compiles to `EXISTS (SELECT 1 ...)` and avoids `JOIN` row multiplication, `DISTINCT` sorts, and `NOT IN (...)` `NULL` pitfalls (`~Exists(...)`).

### `FilteredRelation` (Conditional `LEFT OUTER JOIN`)
- **Use when:** You need conditional join columns or `select_related`-like access on a filtered one-to-one/unique subset without multiplying rows:
  ```python
  qs = Author.objects.annotate(
      primary_bio=FilteredRelation("bios", condition=Q(bios__is_primary=True))
  ).select_related("primary_bio")
  ```

### Conditional Aggregation & Math in SQL
- `Count("id", filter=Q(status="paid"))` / `Sum("total", filter=Q(refunded=False))` computes multiple conditional metrics in one table scan.
- `Case(When(..., then=...), default=..., output_field=...)` replaces per-row Python classification loops.
- `F("stock") - 1` executes atomic SQL updates without read-modify-write races.
- `Window(expression=RowNumber(), partition_by=[F("account_id")], order_by=F("created_at").desc())` solves per-group ranking in one query (Django 2.0+, PostgreSQL / MySQL 8+ / SQLite 3.25+).

### Existence, Counting & Slicing Rules
- Only need count (will not iterate rows): `qs.count()`.
- Only need existence (will not iterate rows): `qs.exists()`.
- Already iterating/materializing the full `QuerySet`: convert/iterate once and use `len(rows)` / `if rows:` — never add `.exists()` or `.count()` beforehand (each fires an extra SQL query).
- Beware `.exclude(rel__field=val)` on multi-valued nullable relations: `.exclude()` uses `NOT (EXISTS ...)` semantics differently from `.filter(~Q(rel__field=val))` (the latter joins and drops `NULL` rows unexpectedly). Verify parity on `NULL` and empty children.

---

## 3. Column Projection & Memory Hydration

### `values()` and `values_list()`
- **Highest hydration win:** Bypasses `Model.__init__`, descriptors, `_state`, and post-init signals. When a view/serializer/job only reads scalar fields and FK IDs, `.values(...)` or `.values_list(..., named=True / flat=True)` cuts CPU and memory dramatically while returning the exact fields needed to construct the response contract.
- **Trap:** Calling `.values()` on multi-valued joins (`values("id", "tags__name")`) yields one dict per joined row — stitch in Python or combine with `Subquery` / `ArrayAgg` (Postgres) / separate `in_bulk` lookup.

### `only()` and `defer()`
- **Use only when:** Downstream code genuinely requires `Model` instances (e.g., model methods, DRF model serializers) and the model has wide `TextField` / `JSONField` / `BinaryField` columns never read in this path.
- **Hard requirement:** Audit every attribute accessed downstream (serializer fields, `__str__`, properties, signals) and prove zero deferred-field queries with `assertNumQueries`. Any missed field triggers an N+1 lazy `SELECT` per row.

### `iterator(chunk_size=...)` (Internal Streaming Only)
- **Use for:** Management commands, Celery batch jobs, or contract-identical `StreamingHttpResponse` generators where caching all rows in `QuerySet._result_cache` would blow memory.
- **Version rule:** In **Django 4.1+**, `iterator(chunk_size=N)` supports `prefetch_related` (evaluating prefetches per chunk) and requires `chunk_size` when combined with `prefetch_related`. Before Django 4.1, `iterator()` cannot combine with `prefetch_related`.
- **PostgreSQL + PgBouncer:** Server-side cursors used by `iterator()` fail under PgBouncer transaction pooling unless `DISABLE_SERVER_SIDE_CURSORS = True` is configured in `DATABASES` (in which case Django still chunks client-side or you should use keyset chunking `id__gt=last_id` internally).
- **Contract boundary:** Never expose `iterator()` as API pagination or row truncation; if returning an HTTP payload, output must remain the exact unpaginated format.

---

## 4. Bulk Writes & Lock Scope

### `bulk_create` & `bulk_update`
- Batch loop `save()` calls into `Model.objects.bulk_create(objs, batch_size=500)` or `Model.objects.bulk_update(objs, fields=[...], batch_size=500)`.
- Upserts (Django 4.1+): `bulk_create(objs, update_conflicts=True, unique_fields=[...], update_fields=[...], batch_size=500)` replaces loop `update_or_create` calls (verify backend `unique_fields` support on MySQL vs PostgreSQL/SQLite).
- **Traps:**
  - `bulk_create` and `bulk_update` do **not** call `Model.save()` or fire `pre_save` / `post_save` / `m2m_changed` signals.
  - `bulk_update` does **not** refresh `auto_now` fields unless you set them explicitly and include them in `fields`.
  - Keep `batch_size` bounded (typically 200–1000) to avoid huge SQL strings and SQLite variable-count limits (`SQLITE_MAX_VARIABLE_NUMBER`).

### Set-Based `.update()` and `.delete()`
- Prefer `qs.update(status="archived", updated_at=Now())` over looping and saving; skips signals and `save()` hooks intentionally.
- `qs.delete()` runs pure SQL `DELETE` only when no related models need Python-level `CASCADE` signal handling or `on_delete=SET_NULL`/`PROTECT` traversal; otherwise Django fetches related PKs first.

### `select_for_update()` Lock Scope
- Add `of=("self",)` (PostgreSQL/Oracle) when chaining `select_for_update().select_related(...)` so row locks do not lock unrelated joined lookup tables.
- Use `skip_locked=True` or `nowait=True` for worker queues to prevent pileups.

---

## 5. `RawSQL` / Custom SQL Fallback

Reach for `RawSQL`, CTEs (`django-cte` or raw cursor), or `Model.objects.raw(...)` **only** after verifying the ORM cannot generate a sound plan (e.g., recursive CTEs, complex lateral joins, `VALUES` list joins).

- Always bind parameters safely via params list/tuple — never string-format user values into SQL.
- Preserve exact column aliases and ordering expected by downstream callers, and wrap with `assertNumQueries` + parity tests.
