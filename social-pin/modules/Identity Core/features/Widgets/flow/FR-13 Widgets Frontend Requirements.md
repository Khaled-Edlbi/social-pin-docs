---
id: FR-13
type: frontend-requirements
module: identity
feature: widgets
status: draft
scope: feature
screens: [s14, s24, s36, s37, s44]
owner: "Omar Fostok"
depends: ["S-20 Widgets Story"]
affects: ["BD-13 Widgets Backend Delivery"]
related: ["D-56 The main button uses a contact detail on its Ring", "S-17 Ring Projection Story", "FR-10 Ring Projection Frontend Requirements", "D-03 Links entered once, switched on or off per Ring", "F-26 Meetings", "FR-26 Meetings Frontend Requirements"]
created: 2026-10-18
updated: 2026-12-27
tags: [frontend-requirements, frontend-requirements/draft, module/identity, layer/frontend]
---

# Widgets · Frontend Requirements

> ⚠ Affected by [[S-20 Widgets Story]] (2026-11-12): S1: the Widget entry on s36 and Gemma's "Booking availability" suggestion are shown disabled with "Coming soon" and don't open s37 until widget endpoints exist (app 778d9b4)

> ⚠ Affected by [[D-03 Links entered once, switched on or off per Ring]] (2026-10-25): ND-03 decided, links are entered once and only switched on or off per Ring; booking, Behance, Dribbble, GitHub and YouTube join the types, detected from the pasted link.

**Feature:** [[F-13 Widgets]] · **Status:** Draft · **Story:** [[S-20 Widgets Story]] · **API Integration:** not yet (backend not built)

What the client needs to build the widget picker and the widget rows on a Ring, and the fact that only the read side exists. The projection already returns `widgets[]` ([[BI-07 Ring Projection Backend Integration]]); everything else waits on two tasks and one decision.

**S8, the Availability widget, is later**, not the MVP (decided by Omar Fostok 2026-12-27, [[S-20 Widgets Story|S-20]] S8): booking a meeting from a Ring's Availability widget, outside events, comes later; meetings in the MVP are booked at events only ([[FR-26 Meetings Frontend Requirements|FR-26]]). This list asks nothing for S8 or for the widget as the main button's target; the Availability type stays greyed with "coming soon" in the picker (S6).

## Per screen

### [[Screen Index#s36|s36]] Add to this Ring

- Needs: an entry into the widget picker; a refetch of the projection on Done.
- Source today: `GET /rings/:ringId/projection` for the refetch. The picker entry: disabled.

### [[Screen Index#s37|s37]] Widgets

- Needs: the list of widget types; create several widgets with `type`, `config`, `sortOrder`, `isVisible`; per-type validation rules for `config`.
- States: selectable, "coming soon", selected count, saving.
- Source today: not yet. `WIDGET_TYPE` (8 values) is visible in `/docs`; the design's four extra types are not.

### [[Screen Index#s14|s14]] Ring data (widget rows)

- Needs: `widgets[]` with `id`, `type`, `config`, `sortOrder`, `isVisible`; reorder; hide / show; remove.
- Source today: read from `GET /rings/:ringId/projection`. Writes: not yet.

### Viewer card ([[Screen Index#s44|s44]], [[Screen Index#s31|s31]])

- Needs: visible widgets in the view, hidden ones excluded.
- Source today: `widgets[]` on `RingProfileViewEntity`; viewer rendering in `toView` is listed as a gap, so treat the array as present but unreliable until [[S-20 Widgets Story|Widgets · S7]].

### Availability as the Ring's main button · later ([[Screen Index#s24|s24]], [[Screen Index#s44|s44]]) ([[S-20 Widgets Story|Widgets · S2, S4, S6, S8]], [[S-17 Ring Projection Story|Ring Projection · S12]])

> **Later** (decided by Omar Fostok 2026-12-27): with S8. Kept for when it comes; no row below asks for it now.

- "Book a meeting" points at the Ring's booking link today ([[FR-10 Ring Projection Frontend Requirements|FR-10]], S12). Once an **Availability** widget exists and is switched on in the Ring, it can be the main button's target instead ([[D-56 The main button uses a contact detail on its Ring|D-56]]).
- Needs: the `AVAILABILITY` type in `WIDGET_TYPE` (❌, S6); an Availability widget created on the Ring with its `config` (❌, S7; what it carries is not defined yet); the main button able to name it, proposed `primaryAction: { type: "WIDGET", widgetId }` on `PATCH /rings/:ringId/projection`, accepted only for a visible Availability widget of this Ring, falling back to Connect when it is hidden or removed (❌).
- Viewer: the resolved `primaryAction` on the view responses (FR-10) says `WIDGET` with the widget's id; tapping **Book a meeting** opens the widget, which links into the meeting flow when [[F-26 Meetings]] exists (S4).
- Not available yet: the whole row, later with S8 (S8 defines the Availability `config`: the meeting length and how far ahead).

## Endpoints required

| Need | Endpoint | Available | Task / decision |
|---|---|---|---|
| Read a Ring's widgets (owner) | `GET /rings/:ringId/projection` → `widgets[]` | ✅ | — (listed under [[F-10 Ring Projection]]) |
| Read a Ring's widgets (viewer) | `GET /views/ring/:ringId` → `widgets[]` | ✅ | — (listed under [[F-12 View As & Pin Views]]; rendering in `toView` is a gap) |
| Types Availability, Payment, Now playing, Testimonial | — | ❌ | [[S-20 Widgets Story|Widgets · S6]] |
| Create a widget | — | ❌ | [[S-20 Widgets Story|Widgets · S7]] |
| Edit `config`, `sortOrder`, `isVisible` | — | ❌ | [[S-20 Widgets Story|Widgets · S7]] |
| Remove a widget | — | ❌ | [[S-20 Widgets Story|Widgets · S7]] |
| Per-type `config` validation rules | — | ❌ | [[S-20 Widgets Story|Widgets · S7]] |
| Decide the storage model first | — | ✅ decided: [[D-03 Links entered once, switched on or off per Ring]] | [[ND-03 Field library vs per-Ring copies]] |
| An Availability widget as the main button's target | `PATCH /rings/:ringId/projection` → `primaryAction: { type: "WIDGET", widgetId }` (proposed), resolved on the view responses | ❌ **later** (S8, decided by Omar Fostok 2026-12-27): not asked for now | [[S-17 Ring Projection Story\|Ring Projection · S12]], [[S-20 Widgets Story\|Widgets · S4, S6, S8]] ([[D-56 The main button uses a contact detail on its Ring\|D-56]]) |

## Behaviour expectations

- Refetch / realtime: when writes exist, refetch the projection after every widget write and invalidate `view:<viewer>:ring:<ringId>` so View as is current. Today: read with the projection, nothing to invalidate.
- Caching keys: none of its own; widgets live on `projection:<ringId>` and the view caches.
- Pagination / ordering: none; render by `sortOrder`. Reorder, once it exists, sends the new `sortOrder` per moved row, as links do.
- Renderer: one component per known `type`, plus a fallback that renders nothing for an unknown type, so a type added server-side does not break old clients.
- Picker: list the design's full set; grey the four missing types; show the selected count on the primary button; validate `config` per type on the client with the rules Widgets · S7 defines.
- Visibility: an `isVisible: false` widget appears greyed in the owner's editor and must not be rendered on the viewer card even if it arrives, until the backend excludes it by the query.

## Error states the UI must handle

| Status | ErrorCode | Show |
|---|---|---|
| — | — | no widget codes exist yet; they will be defined by [[S-20 Widgets Story|Widgets · S7]] |
| 403 | `E_RING_05` | the projection is not editable by this user: picker hidden |
| 404 | `E_RING_02` | Ring not found: back to My Rings |

Until [[S-87 Error Contract Story|Error Contract · S4–S8]] ships, branch on status and endpoint.

## Blocked by

- [[S-20 Widgets Story|Widgets · S7]] — the per-type `config` is not defined for Payment, Now playing and Testimonial (Availability's is S8's, later since 2026-12-27); this list stays `draft` until it is. The storage model is decided ([[D-03 Links entered once, switched on or off per Ring|D-03]]).
- [[S-20 Widgets Story|Widgets · S6]] — the four design types on s37.
- [[S-20 Widgets Story|Widgets · S7]] — every write on s37 and s14, and viewer rendering.

## Log

- 2026-12-27 · `tickets/frontend/M-08-platform/F-36-gemma/FR-36-story-flags` · brought to the approved S-20 (decided by Omar Fostok 2026-12-27): S8 the Availability widget later, so no rows for it and the main-button target marked later; the 2026-12-27 flag cleared, and the 2026-12-21 flag (add S8) with it, since S8 is now not asked for. Stays draft: S7's config for the other types is still undefined
