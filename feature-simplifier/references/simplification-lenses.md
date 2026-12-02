# Simplification Lenses & Disposition Rules

Consult this catalog during **Phase 3** to systematically reduce, deduplicate, and re-order a bloated feature proposal.

## Dispositions

Every requirement `R-xx` receives exactly one disposition:

| Disposition | Meaning | Evidence Required |
|---|---|---|
| `KEEP` | Core business rule or entity absent from the app; stays in v1 as-is. | Ties directly to Core Job. |
| `REUSE` | Existing app capability already handles it unchanged. | Verified `file:symbol` path in target repo. |
| `EXTEND` | Existing model, service, or screen covers it with a minor addition (field, filter, role check, type enum). | Verified `file:symbol` path + exact delta. |
| `MERGE` | Collapsed into another requirement, unified screen, shared state, or single audit stream. | Target `R-yy` or unified concept named. |
| `SIMPLIFY` | Business intent kept; heavy UI or infra mechanism replaced with a lighter native/standard one. | Lighter mechanism named explicitly. |
| `DEFER` | Useful enhancement, unnecessary for v1's end-to-end loop. | Assigned to `Slice 2+`. |
| `CUT` | UI micromanagement, duplicate ceremony, or non-requirement removed. | Concrete reason (redundant / premature / zero domain value). |

## The Seven Lenses

Apply in sequence — structural cuts first, UI cuts last:

### 1. Infrastructure Deduplication
Never build a second platform primitive inside a feature module.
- **Notifications / alerts** → `REUSE` or `EXTEND` existing notification/realtime/email pipeline with new event types; separate channel delivery (`EXTEND` existing email/realtime) from an in-app notification inbox/bell (`DEFER` if no inbox exists).
- **Actors / groups / roles** → `REUSE` existing user, group, committee, or RBAC tables instead of creating feature-local copies.
- **Periods / years / tenants** → `EXTEND` or link to existing period/cycle/scope models.
- **File uploads & storage** → `REUSE` existing media/document upload utility and storage backend.
- **Calendars & events** → If an event/schedule model exists, evaluate `EXTEND` (e.g., `source` / `plan_id` FK or status) before adding a separate events table.

### 2. Entity & Schema Collapse
- Merge parallel entities that share lifecycle and ownership (e.g., separate "PlanObservation" + "DateAdjustmentNote" + "RevisionCycle" tables can often collapse into one append-only `PlanActivity` / `AuditLog` event stream + optional `Event.original_start/end` fields).
- Replace multi-table snapshot archives with a simple version counter or attachment log unless legal compliance requires frozen historical clones.
- Keep `original_*` fields or event metadata only for business invariants stakeholders explicitly depend on (e.g., preserving a committee's proposed date when overridden).

### 3. State Machine Pruning
- Collapse synonymous statuses and transitions:
  - *"Request corrections"* and *"Return with observations"* are one transition (`submitted → changes_requested`).
  - *"Re-submit after corrections"* is the same transition as initial submit (`changes_requested → submitted`).
- Aim for 3–4 clear states (`draft`, `submitted`, `changes_requested`, `approved`) unless distinct side effects force another state.
- Clarify side-effect rules once: e.g., if date adjustments on an approved plan keep it `approved`, record that invariant in one line instead of building special sub-states.

### 4. View & Portal Consolidation
Client specs often invent a separate "User Portal" and "Admin Portal" with duplicate lists, filters, and details.
- Collapse into **one feature workspace with role-scoped permissions**:
  - Same list view: scoped to *my committee* for committee members, *all committees* with filter for pastor/admin.
  - Same detail view: committee sees upload/edit/submit controls (when `draft` or `changes_requested`); pastor sees review/return/approve + event date override controls.
- Collapse redundant displays of the same dataset on one screen:
  - A calendar *plus* an always-rendered chronological list below it (`SIMPLIFY` or `DEFER` into a `Calendar | List` view toggle, or reuse the existing calendar view).

### 5. Mechanism Downgrade
Replace bespoke heavy widgets with standard platform/browser capabilities when the business need is simply *viewing* or *editing*:
- **"Integrated PDF viewer without download"** → `SIMPLIFY` to inline browser `<iframe src>` / `<object>` preview or presigned link (or `DEFER` custom viewer controls), and note browser PDF toolbar limits explicitly in **Scope Boundary** so stakeholders do not assume strict DRM.
- **"Google Calendar-like edit modal without drag-and-drop"** → `CUT` the implementation micromanagement; `SIMPLIFY` to a standard edit modal/drawer using the app's existing form dialog component, leaving the interaction detail to UI conventions.
- **"Automated real-time sync between calendar and list"** → standard shared query invalidation / state refresh, not a bespoke requirement.

### 6. Audit & History Unification
Instead of three separate history panels (*Observation History*, *Revision History*, *Date Adjustment History*):
- `MERGE` into **one unified chronological Activity / Review Timeline** on the plan detail, typed by entry (`submitted`, `comment`, `returned`, `approved`, `date_adjusted`), storing `actor`, `timestamp`, `note`, and structured `metadata` (e.g., `{event_id, old_dates, new_dates}`).
- Filter chips (`All | Observations | Date Adjustments`) deliver the client's exact lookup need at near-zero extra schema or UI cost.

### 7. Vertical MVP Slicing
Separate the **smallest shippable loop** from nice-to-haves:
- **Slice 1 (Core Loop):** Create/attach plan PDF + events → submit → review/return with observation or approve → adjust event date with required note + unified timeline + existing notifications.
- **Slice 2 (Enhancements / `DEFER`):** Multi-view Day/Week/Month calendar grid (if not already built), PDF cycle archive comparison, extra filters/exports, rich inline PDF annotations.
