# Simplified Feature Blueprint: <Feature Name>

> **Codebase grounding:** `<repo path + inspected modules>` | *or* `ungrounded (no target repo)`

## 1. Core Job & Scope Boundary

**Core Job:** <1–2 sentences: actor, outcome, and coordination/business problem solved.>

- **In scope (v1):** <3–5 crisp bullets>
- **Out of scope / Deferred:** <what is reused elsewhere, cut, or deferred to Slice 2+>

## 2. Complexity Delta (Before vs After)

| Dimension | Raw Proposal | Simplified Design | How Reduced |
|---|---|---|---|
| New domain models / tables | | | |
| Separate views / portals | | | |
| States / transitions | | | |
| Custom infra subsystems | | | |

## 3. Simplified Domain & State Machine

### Entities & Extensions
- **New:** `<Entity>` (`fields...`) — minimal ownership and invariants.
- **Extended existing:** `<ExistingModel>` (`file:symbol`) — `+ fields/relations`.

### State Machine
```
<state_a> --(action / actor)--> <state_b>
```
- **Invariants:** <key rules preserved from original spec, e.g., original dates retained, justification note required on override, post-approval edits.>

## 4. Reuse & Integration Map

| Capability | Decision | Existing Target (`file:symbol`) | Notes |
|---|---|---|---|
| | `REUSE` / `EXTEND` / `REJECTED` / `NEW` (absent from repo) | | |

## 5. Consolidated Flow & Minimal UI

- **View 1 (<Name>):** Role-scoped access (`Actor A` vs `Actor B`), filters, and primary actions.
- **View 2 (<Name>, if needed):** Unified detail + activity timeline (`All | ...`).
- **Shared surface integration (if applicable):** <how data surfaces in existing calendar, feed, or list views>.

## 6. Phased Delivery Order

1. **Slice 1 — Core End-to-End Loop:** <schema/extensions → state transitions & permissions → minimal UI → existing notification hooks>.
2. **Slice 2 — Deferred Enhancements:** <optional views, rich previews, secondary filters>.

## 7. Requirement Accounting Table

| ID | Original Requirement | Disposition | Target / Rationale |
|---|---|---|---|
| `R-01` | | `KEEP` / `REUSE` / `EXTEND` / `MERGE` / `SIMPLIFY` / `DEFER` / `CUT` | |

## 8. Open Decisions

- [ ] **<Decision title>:** <Option A (simpler default)> vs <Option B> — *Recommendation: ...*
