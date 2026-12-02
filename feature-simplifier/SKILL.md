---
name: feature-simplifier
description: "Simplify, deduplicate, and re-order an overly complex feature proposal against an existing codebase before building it. Use when a client spec or feature idea is bloated, overlaps with modules the app already has, or mixes domain logic with premature UI details ('simplifica esta idea', 'simplificar requerimiento', 'deduplicar con lo que ya existe', 'reordena esta propuesta', 'reducir complejidad')."
license: MIT
metadata:
  author: johanruizb, OpenCode
  version: "1.0.0"
  platforms: [linux, macos, windows]
  hermes:
    tags: [simplification, feature-design, deduplication, scope, architecture, requirements, planning]
    related_skills: [code-health, codegraph, prompt-enhancer]
---

# feature-simplifier

## Overview

A client spec or raw feature idea usually arrives bloated: two parallel portals for one workflow, bespoke calendars and notification systems where the app already has them, three separate history tables, and rigid UI prescriptions hiding a three-entity domain core.

This skill **distills** the core job, **inventories** the target codebase for **overlap**, applies explicit **cuts** and merges, and **re-orders** what survives into a minimal, phased blueprint — keeping full **traceability** back to every original clause.

```
distill (ledger) → inventory (codebase) → cut & deduplicate → re-order (blueprint)
```

- **Traceability invariant:** Account for every numbered requirement (`R-01..R-N`) in the Accounting Table with one disposition (`KEEP`, `REUSE`, `EXTEND`, `MERGE`, `SIMPLIFY`, `DEFER`, `CUT`) and a concrete rationale.
- **Evidence invariant:** Ground every `REUSE` or `EXTEND` claim in inspected `file:symbol` or module paths from the repository; label proposals without an available repo as `ungrounded`.
- **Design-only boundary:** Deliver the simplified blueprint for review; start code changes only after the user approves a slice to build.

## When to Use

- A client brief, PRD, or feature idea feels oversized, repetitive, or over-specified for what it actually needs to achieve.
- A proposed module risks duplicating models, permissions, notifications, calendars, file handling, or UI patterns that already exist in the app (`"deduplicar con lo que ya existe"`).
- Requirements mix core business rules with premature UI micromanagement and need to be re-ordered into clean domain boundaries and delivery slices (`"simplifica esta idea"`, `"reordena esta propuesta"`).

Don't use when:

- The target is existing source code rather than a proposed feature — use `code-health`.
- The user wants only wording cleanup on a prompt with no structural reduction — use `prompt-enhancer`.
- The requirement is already minimal and unambiguous — proceed straight to design or implementation.

## Harness Adaptation

| Capability | Preferred | Fallback |
|---|---|---|
| Inspect codebase structure and symbols | `codegraph_explore` (when `.codegraph/` exists) or file/search tools | Shell (`rg`, `find`) |
| Read existing models, routes, and UI pages | File read tools | Shell |
| Clarify blocking domain ambiguities | Structured ask tool | List under **Open Decisions** in the blueprint |

## Phase 1: Lock Input & Distill the Core

1. Lock three inputs before scanning code:
   - **Raw proposal** (text, spec, screenshots, or referenced doc). If missing or empty, ask for it before proceeding.
   - **Target codebase** (current workspace, an explicit repo path, or `none` when greenfield).
   - **Output target** (chat response by default, or a specified markdown path).
2. State the **Core Job** in 1–2 plain sentences: *who needs what outcome, and what decision or coordination problem it solves*.
3. Decompose the raw proposal into an atomic **Requirement Ledger** (`R-01`, `R-02`, ...), splitting compound clauses that mix a domain rule with an infrastructure or UI detail into separate rows so each gets one disposition. Tag each item by kind:
   - `domain` — data entity, invariant, or business rule.
   - `workflow` — actor, state, transition, or permission boundary.
   - `infra` — notifications, file storage/preview, audit logs, scheduling, search.
   - `ui` — layout, modal behavior, widget prescriptions, parallel role views.
4. Flag obvious internal bloat at sight: parallel role portals for the same entity, synonymous actions/states, and duplicate display formats of the same dataset.

**Completion criterion:** Inputs are locked, the Core Job fits in 1–2 sentences, and every clause in the proposal is captured and tagged in `R-01..R-N`.

## Phase 2: Inventory the Existing App

Skip to Phase 3 (marking the run `ungrounded`) only when no target codebase exists.

1. When `.codegraph/` exists at the target repo root, query `codegraph_explore` (or `codegraph explore`) first to map relevant domains and call paths.
2. Sweep the codebase across four layers for primitives that overlap with Phase 1 items:
   - **Domain & Data:** existing models/schemas covering actors, groups/committees, periods/years, events/calendars, documents/attachments, approvals, or logs.
   - **Cross-cutting Services:** notifications, realtime updates, file upload/storage, RBAC/permissions, activity/audit trails.
   - **API & Workflows:** existing endpoints, status enums, review/approval flows, or filtering conventions.
   - **Frontend Surfaces:** shared calendar, table, modal, drawer, PDF/document preview, badge, and filter components, plus pages solving adjacent jobs.
3. Read the candidate files enough to verify what each primitive actually stores and does (fields, permissions, couplings) rather than matching on directory names alone.
4. Build an **Overlap Map** linking Phase 1 nouns/capabilities to verified `file:symbol` paths — marking whether each candidate fits (`REUSE`/`EXTEND`), was inspected and disqualified (`REJECTED` with coupling reason), or is `absent`.

**Completion criterion:** Every `domain`, `workflow`, and `infra` cluster from Phase 1 is verified against real `file:symbol` paths in the repo (or marked `absent` / `ungrounded`).

## Phase 3: Cut, Merge & Deduplicate

Load `references/simplification-lenses.md` and apply its seven lenses in order across the Requirement Ledger and Overlap Map.

1. Assign exactly one disposition to each `R-xx`:
   - `KEEP` — essential to the Core Job and absent from the app.
   - `REUSE` — fulfilled as-is by an existing capability (cite verified `file:symbol`).
   - `EXTEND` — fulfilled by adding minimal fields, roles, or filters to an existing model/view (cite verified `file:symbol`).
   - `MERGE` — collapsed with another requirement, role view, state, or log.
   - `SIMPLIFY` — core intent kept with a lighter mechanism (e.g., native PDF link instead of embedded viewer; role-scoped actions on one screen instead of two portals).
   - `DEFER` — valid enhancement pushed out of v1 into a later slice.
   - `CUT` — redundant UI micromanagement or ceremony with no domain necessity.
2. Stress-test the surviving `KEEP`/`EXTEND`/`SIMPLIFY` set against four checks:
   - **Entity count:** Can two proposed entities become one entity with a type/scope or an attribute on an existing table?
   - **View count:** Can separate role views share one permission-aware screen?
   - **State count:** Can synonymous statuses or transitions collapse into a linear 3–4 state cycle?
   - **History count:** Can separate comment/revision/adjustment logs become one append-only activity log?

**Completion criterion:** Every `R-01..R-N` holds one disposition with a concrete rationale, and every `REUSE`/`EXTEND` entry cites an inspected repo path.

## Phase 4: Re-order into the Simplified Blueprint

Load `templates/simplified-feature.md` and emit the blueprint in strict dependency order — domain first, UI last:

1. **Core Job & Scope Boundary** — what v1 solves and what it leaves out.
2. **Complexity Delta (Before vs After)** — count of entities, views, states, and custom subsystems before vs after simplification.
3. **Simplified Domain & State Machine** — minimal new tables/fields, extensions to existing models, and the pruned state transitions.
4. **Reuse & Integration Map** — exact existing modules reused or extended (`file:symbol`), and what new code stays strictly new.
5. **Consolidated Flow & Minimal UI** — role-scoped screens and user actions, stripped of redundant views and premature widget rules.
6. **Phased Delivery Order** — Slice 1 (smallest end-to-end usable loop) followed by Slice 2+ (deferred enhancements), each shippable independently.
7. **Requirement Accounting Table** — full `R-01..R-N` traceability ledger (`Original` | `Disposition` | `Where it lives / Rationale`).
8. **Open Decisions** — only genuine product choices where two lean options exist (e.g., editability after approval, file versioning vs replace-in-place).

Write to the requested output file when one was specified; otherwise present directly in chat.

**Completion criterion:** All eight blueprint sections are populated in dependency order, every `R-01..R-N` appears in the Requirement Accounting Table, and zero unverified repo paths are cited.

## Common Pitfalls

- **Simplifying in a vacuum:** Proposing a "clean" greenfield design without reading the target repo creates a second notification system, second calendar, or second group model under cleaner names. Always run Phase 2 when a repo exists.
- **Matching on folder names alone:** Seeing `notifications/` or `events/` does not prove it fits; inspect the schema and permissions before marking `REUSE` or `EXTEND`.
- **Silent cuts:** Dropping inconvenient requirements without logging them in the Accounting Table guarantees pushback from stakeholders.
- **UI-first ordering:** Starting from screens and modals locks in duplicated views; lock entities, reuse boundaries, and states first so the minimal UI falls out naturally.
- **Over-cutting domain invariants:** Removing an essential audit requirement (such as keeping an original date or reason note) is data loss, not simplification; simplify the *mechanism* (`SIMPLIFY` into one unified audit event) instead of deleting the business rule.

## Completion Checklist

- [ ] Core Job stated in 1–2 sentences and raw proposal decomposed into `R-01..R-N`.
- [ ] Target repo inspected (or explicitly marked `ungrounded`), with verified `file:symbol` citations for all `REUSE`/`EXTEND` claims.
- [ ] All seven lenses from `references/simplification-lenses.md` applied.
- [ ] Blueprint follows `templates/simplified-feature.md` in domain → reuse → UI → slices order.
- [ ] Every `R-01..R-N` accounted for in the Requirement Accounting Table.
- [ ] Open Decisions limited to genuine product trade-offs; no code edited unless explicitly requested afterward.
