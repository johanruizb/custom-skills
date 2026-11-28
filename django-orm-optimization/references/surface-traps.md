# Surface-Specific Django ORM Traps

Reference for Phase 3 and Phase 4 when the target path passes through DRF, Django Admin, templates, GraphQL, or model properties/signals.

---

## 1. Django REST Framework (DRF)

### `SerializerMethodField` and Nested Serializers
- **Trap:** `get_<field>(self, obj)` accessing `obj.items.filter(...)`, `obj.items.count()`, or `obj.author.name` executes per-object SQL during serialization.
- **Fix:** Precompute on the ViewSet/APIView queryset and read pure Python attributes in the serializer:
  - Scalar counts/sums/flags → `.annotate(...)` on the queryset; read `obj.<annotation>` with a safe fallback only if the serializer is reused outside the optimized view.
  - Nested lists → `Prefetch("items", queryset=..., to_attr="prefetched_items")` and read `obj.prefetched_items` inside `get_<field>` or pass `source="prefetched_items"` to a nested `Serializer(many=True)`.
  - `setup_eager_loading(queryset)` classmethod on serializers keeps eager-loading requirements co-located with the serializer fields that consume them.

### Related Field Types
- `PrimaryKeyRelatedField(read_only=True)` on a forward `ForeignKey` reads `obj.<fk>_id` directly — 0 extra queries even without `select_related`.
- `StringRelatedField`, `SlugRelatedField`, `HyperlinkedRelatedField`, and nested model serializers dereference `obj.<fk>` (or call `.all()` for `many=True`) — require `select_related` (single) or `prefetch_related` (`many=True`).
- Calling `.values(...)` and passing dicts directly into a read-only `Serializer` (or assembling JSON from `.values()` / `.values_list()`) avoids model hydration overhead altogether for large unpaginated collections, as long as output keys/types stay identical.

### ViewSet Lifecycle, Permissions, and `django-filter`
- `filter_queryset()` runs after `get_queryset()`. Custom `FilterSet` methods or `ModelChoiceFilter` querysets can fire queries per request or introduce unindexed `icontains` / join filters.
- `has_object_permission(self, request, view, obj)` runs **once per object** on detail views (or if manually looped in custom views) and often reads `obj.owner` or `obj.org.members` — include those relations in `select_related`/`prefetch_related` or read `obj.<fk>_id`.

### Contract Rule for DRF
- Keep `pagination_class` unset when the view does not already paginate, and do not introduce `DEFAULT_PAGINATION_CLASS` globally or per-view while optimizing. Switching a raw list `[{...}, ...]` to `{"count": N, "next": ..., "results": [...]}` breaks external consumers.

---

## 2. Django Admin

- **`list_display` FK/O2O columns:** Set `list_select_related = ("author", "category")` (prefer an explicit tuple over `True` if the model has wide or rarely displayed FKs).
- **Custom `list_display` callables & M2Ms:** Override `get_queryset(self, request)` with `prefetch_related` (using `Prefetch(..., to_attr=...)`) and `annotate(...)` for counts/sums instead of querying inside admin methods.
- **Change-form FK/M2M widgets:** Replace `<select>` dropdowns on large related tables with `raw_id_fields` or `autocomplete_fields` so loading one edit form does not fetch the entire related table.
- **Inlines (`TabularInline` / `StackedInline`):** Override `get_queryset(self, request)` on the inline class to `select_related` FKs displayed in inline rows.
- **Admin changelist count query:** For multi-million-row admin tables (separate from external API contracts), `show_full_result_count = False` avoids running a second `SELECT COUNT(*)` on every admin search.

---

## 3. Django Templates

- **`{{ obj.rel.field }}` inside `{% for %}`:** Requires `select_related("rel")` (FK/O2O) or `prefetch_related` (reverse/M2M).
- **`{{ obj.items.count }}` or `{{ obj.items.exists }}` inside `{% for %}`:** Always triggers an N+1 query per item, even when `items` was prefetched!
  - Fix: Use `{{ obj.items.all|length }}` on an unfiltered `prefetch_related("items")`, or `{{ obj.prefetched_items|length }}` with `Prefetch(..., to_attr=...)`, or `.annotate(items_count=...)` and `{{ obj.items_count }}`.
- **`{% if obj.items.all %}` vs `{{ obj.items.all|length }}`:** Verify the queryset wasn't filtered in the template via custom template tags, and check `{% with %}` blocks that accidentally re-evaluate managers.

---

## 4. Model `@property`, `__str__`, and Signals

- **Hidden `@property` queries:** Properties like `@property def total_items(self): return self.items.filter(active=True).count()` hide N+1s from view inspection.
  - Fix: Read pre-annotated/prefetched attributes (`getattr(self, "_active_items_count", None)` or `to_attr` list) when present, or refactor call sites to use SQL annotations directly.
- **`__str__` traversing FKs:** Django Admin, DRF `StringRelatedField`, logging, and form labels call `__str__`. If `Order.__str__` formats `f"{self.customer.name}"`, every caller printing orders needs `select_related("customer")` (or `__str__` should use local columns/`customer_id`).
- **Signals (`post_save`, `m2m_changed`, `post_delete`):** Looping `obj.save()` or `obj.tags.add(...)` invokes signals on every iteration. Trace signal receivers in `apps.py` / `signals.py` during Phase 3 before deciding between loop saves vs batched `.bulk_update()` + explicit post-batch sync.

---

## 5. GraphQL (Graphene / Strawberry)

- Resolver functions for nested object fields run once per parent node — classic N+1 source.
- Fix with **DataLoader** (batching by parent keys within the request context) or AST lookahead / eager `Prefetch` + `select_related` attached at the root queryset resolver.
- Verify no pagination wrapper (`connection` / `edges`) is injected where the schema defines a plain list field.
