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
Reuse or extend the existing platform primitive instead of building a second copy inside a feature module.
- **Notifications / alerts** → `REUSE` or `EXTEND` existing notification/realtime/email pipeline with new event types; separate channel delivery (`EXTEND` existing email/realtime) from an in-app notification inbox/bell (`DEFER` if no inbox exists).
- **Actors / groups / roles** → `REUSE` existing user, group/team, or RBAC tables instead of creating feature-local copies.
- **Periods / years / tenants** → `EXTEND` or link to existing period/cycle/scope models.
- **File uploads & storage** → `REUSE` existing media/document upload utility and storage backend.
- **Schedules / events** → If an event/schedule model exists, evaluate `EXTEND` (e.g., a `source` or parent FK) before adding a separate events table.

### 2. Entity & Schema Collapse
- Merge parallel entities that share lifecycle and ownership (e.g., separate observation, adjustment-note, and revision tables often collapse into one append-only `Activity` / `AuditLog` event stream plus targeted `original_*` fields).
- Replace multi-table snapshot archives with a simple version counter or attachment log unless legal compliance requires frozen historical clones.
- Keep `original_*` fields or event metadata only for business invariants stakeholders explicitly depend on (e.g., preserving a submitted value when overridden).

### 3. State Machine Pruning
- Collapse synonymous statuses and transitions (e.g., *"request corrections"* and *"return with notes"* are one transition: `submitted → changes_requested`; *"re-submit"* reuses `changes_requested → submitted`).
- Aim for 3–4 clear states (`draft`, `submitted`, `changes_requested`, `approved`) unless distinct side effects force another state.
- Clarify side-effect rules once (e.g., whether post-approval edits keep the record `approved`) instead of building special sub-states.

### 4. View & Portal Consolidation
Client specs often invent separate user and admin portals with duplicate lists, filters, and details.
- Collapse into **one feature workspace with role-scoped permissions**:
  - Same list view: scoped to the requester's own records for contributors, and all records with filters for reviewers/admins.
  - Same detail view: contributors see edit/submit controls when editable; reviewers/admins see review/return/approve and override controls.
- Collapse redundant simultaneous displays of the same dataset (e.g., grid plus full list below it) into a view toggle or reuse an existing shared view.

### 5. Mechanism Downgrade
Replace bespoke heavy widgets with standard platform/browser capabilities when the business need is simply *viewing* or *editing*:
- **Custom document viewers** (e.g., "integrated PDF viewer without download") → `SIMPLIFY` to inline browser `<iframe src>` / `<object>` preview or presigned link (or `DEFER` custom viewer controls), and note browser toolbar limits explicitly in **Scope Boundary** so stakeholders do not assume strict DRM.
- **Widget micromanagement** (e.g., "custom modal without drag-and-drop") → `CUT` the prescription; `SIMPLIFY` to the app's existing form dialog component, leaving interaction detail to UI conventions.
- **Implicit sync claims** (e.g., "real-time sync between two views of the same data") → standard shared query invalidation / state refresh, not a bespoke requirement.

### 6. Audit & History Unification
Instead of multiple separate history panels per action type:
- `MERGE` into **one unified chronological Activity / Timeline** on the detail view, typed by entry (`submitted`, `comment`, `returned`, `approved`, `override`), storing `actor`, `timestamp`, `note`, and structured `metadata` (e.g., `{target_id, old_value, new_value}`).
- Filter chips (`All | ...`) deliver per-type lookup at near-zero extra schema or UI cost.

### 7. Vertical MVP Slicing
Separate the **smallest shippable loop** from nice-to-haves:
- **Slice 1 (Core Loop):** Create/attach primary artifact → submit → review/return with notes or approve → required overrides + unified timeline + existing notification hooks.
- **Slice 2 (Enhancements / `DEFER`):** Secondary view modes, historical archive comparisons, extra filters/exports, and rich inline annotations.
