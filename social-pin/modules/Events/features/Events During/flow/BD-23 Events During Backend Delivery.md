---
id: BD-23
type: backend-delivery
module: events
feature: events-during
status: in-progress
scope: feature
screens: [s53, s54, s55, s56, s57, s58, s60]
depends: ["FR-23 Events During Frontend Requirements", "S-53 Events During Story"]
affects: []
related: ["BD-21 Event Ring Auto-creation Backend Delivery", "BD-22 Events Before Backend Delivery", "BD-27 Payments & Orders Backend Delivery", "BD-18 Badge & QR Backend Delivery", "BD-36 Gemma AI Backend Delivery", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-51 A lead is someone who connected or met", "F-46 Event Setup & Publishing", "F-49 Exhibitors & Booths", "Ring Access Model"]
created: 2026-10-18
updated: 2026-12-01
tags: [backend-delivery, backend-delivery/in-progress, module/events, layer/backend]
---

# 🟡 Events During · Backend Delivery

**Feature:** [[F-23 Events During]] · **Status:** In progress · **Integration guide:** [[Events During Backend Integration]] · **Requirements:** [[FR-23 Events During Frontend Requirements]] (approved 2026-11-30) · **Story:** [[S-53 Events During Story]] (approved 2026-11-30, S1–S7) · **QA:** [[Events During QA Backend]]

What the backend has for this feature today, as it is on `main` @ `5260b55`, and what [[FR-23 Events During Frontend Requirements]] asks of it. **Nothing of this feature has shipped.** Since backend `main` `01de38d` (2026-12-01, local, not pushed) the events module exists with the visitor's reads, the free RSVP and the attendee's own Event Ring ([[BD-22 Events Before Backend Delivery|BD-22]], [[BD-21 Event Ring Auto-creation Backend Delivery|BD-21]]); nothing for during the event. No code work has started; the note is `in-progress` because its requirements are approved.

## Endpoints, tables and code

**Endpoints:** none yet. The one route FR-23 marks ✅, `GET /rings/:id`, is Rings' ([[BD-11 Rings Backend Delivery]]).

**Tables / models** (`prisma/schema/event.prisma`, no service reads or writes them yet): `Event`, `EventParticipant`, `EventPackage` (the ticket level), `PackageEntitlement`, `Exhibitor`, `ExhibitorDocument`, `Booth`, `MiniEvent` (sessions and lounges), `MiniEventAccess`; `MatchResult` (`discovery.prisma`: `strength` `STRONG` / `GOOD` / `WEAK`, `reasons`); `RingQrToken` (`ring.prisma`, the badge's code).

**Code:** none of this feature's. `src/modules/event/` holds BD-22's reads and registration and BD-21's `EventRingService`; this feature's routes go there.

### What exists

- The schema above. `PackageEntitlement` maps a level to what it opens (`MINI_EVENT_ACCESS`, `LOUNGE_ACCESS`, `SMART_MATCH` …) as data; `MiniEventAccess` records why a person may enter a session or lounge (`PACKAGE`, `PURCHASE`, `ORGANIZER_GRANT` …).
- The badge's code ([[BD-18 Badge & QR Backend Delivery]]): `POST /rings/:ringId/qr`, opaque, hashed, revocable, a **24 h** window. The pass asks for the same kind of token with a 60 s window; that is not there.

### Gaps

What FR-23 asks and is not there, by story part:

- **S1 · the hub:** `GET /events/:id/mode` (my pass level, the counts, the lounges' states, my meetings' counts). Needs the events module and the attendee's own Event Ring ([[BD-21 Event Ring Auto-creation Backend Delivery]], [[D-45 Each attendee owns their own Event Ring|D-45]]); `Event.ringId` still describes one Ring per event.
- **S2 · the pass:** a code for the Event Ring with a 60 s window, the ticket (type, order, purchased, price, simulated) and the access (days, halls, included, not included). No route, and no 60 s code.
- **S3 · exhibitors:** the list (search, tag, hall, saved, Smart Match ones first) and the stand as a Ring view; *Save*. No route; **no table for a saved stand**; `Booth` has `code`, `name`, `area`, no hall of its own.
- **S4 · floor map:** the plan, halls, booths with a position, the entrance, my saved booths. **No plan and no booth position in the schema.** No location is read or stored (S4).
- **S5 · catalogue:** approved products and the agenda sessions; *Save* a session. **No products table, no approval state, no saved session**; `MiniEvent` has no room, speakers or day fields beyond its window and a location.
- **S6 · Smart Match:** for every attendee, no Pro gate; a general reason. `MatchResult` exists, nothing fills or serves it ([[BD-36 Gemma AI Backend Delivery]]).
- **S7 · lounges, sessions, upgrades:** the three states read from the server; `POST /events/:id/upgrades` for the difference, paid through the simulated checkout ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]], [[BD-27 Payments & Orders Backend Delivery]]). No route; **no price on a session or lounge** for "can buy". Never by Pro: `ACCESS_SOURCE.PRO_SUBSCRIPTION` stays unused here.
- **Stand opens** ([[D-51 A lead is someone who connected or met|D-51]]): opening a stand records a count, never who. Nothing counts it yet.

### Settled at the review of FR-23 (2026-11-30)

FR-23 was approved as written. These are the backend's to settle when it builds; none changes what the client is asked to show:

- **Error codes.** `E_EVENT_01`–`04` are proposed; none is in `error-code.enum.ts`. FR-23 uses `E_EVENT_03` for "already at that level" and [[FR-22 Events Before Frontend Requirements|FR-22]] for "already registered": a code means one thing, so the upgrade gets its own. The codes ship as the code spells them, and the rows are corrected then.
- **An ended Event Ring.** On the event-scoped reads (exhibitors, a stand, the map, the catalogue, Smart Match) an attendee whose Ring has ended gets the one `E_RING_ACCESS_01` body, the same as a non-attendee (S-53 S3). `E_RING_ACCESS_02` is for the routes that name the Ring (the pass, the Ring's view).
- **The pass route's method.** Asked as `GET /rings/:eventRingId/pass`; the badge issues its code with `POST`. Which one ships is said in the integration note.
- **Paging.** Exhibitors are paged as asked (`limit` 20, at most 50, `meta.total`). FR-23 leaves the catalogue's products unpaged by silence; a list that grows with every exhibitor is paged the same way.
- **`errorCode` on the body.** FR-23 says it is not on the wire yet. On `main` the filter writes `errorCode` (camelCase) on every domain error since `70068f3` (2026-11-11); the vault says so once [[BD-35 Error Contract Backend Delivery]] is updated.

**Order of work:** this feature builds on [[BD-21 Event Ring Auto-creation Backend Delivery]] (the Event Ring), [[BD-22 Events Before Backend Delivery]] (the events module, registration) and [[BD-27 Payments & Orders Backend Delivery]] (the order and the simulated payment), whose requirements are not approved yet; the organizer's data comes from [[F-46 Event Setup & Publishing]] and [[F-49 Exhibitors & Booths]].

## Log

- 2026-10-18 · split out of [[F-23 Events During]] when the vault moved to layers
- 2026-11-30 · `tickets/backend/M-05-events/F-23-events-during/FR-23-accepted` · [[FR-23 Events During Frontend Requirements]] approved by the backend; this note brought to the code on `main` @ `5260b55` and to S-53 as approved 2026-11-30: what exists (tables only), the gaps by story part, and what the review settled. The old gap "lounges gate on package and Pro" dropped (S7: never Pro). Cleared the two FR-23 flags of 2026-11-30. `todo` → `in-progress`; no code shipped
- 2026-12-01 · `docs/backend/M-05-events/F-22-events-before/BD-22-free-rsvp` · two lines brought to backend `main` `01de38d`: the events module now exists (BD-22's reads and free RSVP, BD-21's Event Ring), nothing of this feature in it. Still no code shipped
