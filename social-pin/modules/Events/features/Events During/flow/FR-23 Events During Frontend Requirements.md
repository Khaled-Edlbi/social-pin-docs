---
id: FR-23
type: frontend-requirements
module: events
feature: events-during
status: approved
scope: feature
screens: [s53, s54, s55, s56, s57, s58, s60]
approvedBy: "khaled"
approvedAt: 2026-11-30
owner: "Omar Fostok"
depends: ["S-53 Events During Story"]
affects: ["BD-23 Events During Backend Delivery"]
related: ["FR-21 Event Ring Auto-creation Frontend Requirements", "FR-22 Events Before Frontend Requirements", "FR-27 Payments & Orders Frontend Requirements", "FR-36 Gemma AI Frontend Requirements", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-40 The bell count, the tab cross-fade and Go Pro coming soon stay", "S-47 Event Ring Auto-creation Story", "S-64 Meetings Story", "F-46 Event Setup & Publishing", "F-49 Exhibitors & Booths", "Ring Access Model"]
created: 2026-10-18
updated: 2026-12-09
tags: [frontend-requirements, frontend-requirements/approved, module/events, layer/frontend]
---

# 📨 Events During · Frontend Requirements

> ⚠ Affected by [[BD-23 Events During Backend Delivery]] (2026-12-01): rows set by the backend from main f8b2e2f (see its log): left for /frontend, the per-screen ❌ marks of the shipped routes, the first line's API Integration segment (BI-26), the pass's method (POST), and what to show before startsAt (the reads answer E_RING_ACCESS_01 and the pass E_RING_ACCESS_02 until the event starts; decided by the user 2026-12-01). For /frontend

**Feature:** [[F-23 Events During]] · **Status:** Approved 2026-11-30 by khaled · **Story:** [[S-53 Events During Story]] (approved 2026-11-30) · **API Integration:** [[BI-26 Events During Backend Integration]] · **Delivery:** [[FD-27 Events During Frontend Delivery]] (done @ `b21fd8d` on the API, S1, S2, S3, S5 sessions, S6, S7 lounge states; the floor map, products, upgrades and meetings pending, 2026-12-09)

What the client needs from the backend to build every part of [[S-53 Events During Story]], S1 to S7, and whether each need is met today. **Rewritten 2026-11-30** from the story's draft of that day and Omar Fostok's decisions. Checked again against the story as approved on 2026-11-30: unchanged.

**Four rules that shape every row below:**

1. **Scoped by my Event Ring, on the server.** Every list in event mode (exhibitors, booths, catalogue, Smart Match, lounge states) is answered for the attendee whose Event Ring is live ([[D-45 Each attendee owns their own Event Ring|D-45]], [[Ring Access Model]]). Any 404 is "Not available for this event"; the app never tries another Ring id.
2. **No position, no distance** (S4): nothing in event mode asks for or shows where I am, how far a booth is, or what's nearest.
3. **Ticket level, never Pro** (S6, S7): Smart Match is open to every attendee; lounges and sessions are reached by ticket level or an upgrade only ([[D-40 The bell count, the tab cross-fade and Go Pro coming soon stay|D-40]]). No Pro gate is read here.
4. **No Nearby by Ring in v1** (S1, [[S-45 PinCast & Nearby Story|S-45 N10]]): no tile and no call.

## Per screen

### [[Screen Index#s53|s53]] Event mode (S1)

- *Enter event mode* and *Exit* switch the phone's active Ring as [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]] says (S-47 S4): no call; the previous Ring kept for *Exit*.
- `GET /events/:id/mode` ❌ → the hub's counts and states for me: `pass { level, code? }`, `scheduleOpensAt`, `boothCount`, `exhibitorCount`, `smartMatchCount`, `lounges[]` (S7's states), `meetings { confirmed, waiting }` ([[S-64 Meetings Story|S-64]]).
- Tiles: my pass, Schedule (→ the agenda in the Catalogue, S5), Floor map, Catalogue, Exhibitors, Smart Match, Lounges, My meetings at the event, *Upgrade access*, *Get help*. No Pro badge; no Nearby by Ring.
- When the Event Ring's `expiresAt` passes: leave event mode, open what comes next ([[S-62 Post-Event Story]]).

### [[Screen Index#s56|s56]] The pass (S2)

- `GET /rings/:eventRingId/pass` ❌ → `{ code, expiresAt, level, ticket { type, orderRef, purchasedAt, price, simulated }, access { days, halls, included[], notIncluded[] } }`. The code is the Event Ring's (S-47 S5), a 60 s window, the same kind of token as the badge ([[F-18 Badge & QR]]).
- **Refetched before it lapses:** when `expiresAt` is 5 s away; the countdown follows the server's `expiresAt`, never a local 60 s timer.
- **Offline:** the last code with "may be expired" once its window has passed; no code is ever made on the phone.
- The note: "Show this pass at the gate. Your {event} Event Ring came with your registration and ends after the event, on {date}."
- *Show my badge* → the badge for the Event Ring ([[FR-18 Badge & QR Frontend Requirements|FR-18]]). "Not on your pass" → S7.

### [[Screen Index#s54|s54]] Exhibitors, [[Screen Index#s55|s55]] Exhibitor (S3)

- `GET /events/:id/exhibitors?q=&tag=&hall=&saved=&limit=&skip=` ❌ → `{ data: [{ id, name, logoUrl, field, booth, hall, tags, isSmartMatch, saved }], meta: { total } }`; Smart Match ones first, then by booth.
- `GET /events/:id/exhibitors/:exhibitorId` ❌ → the stand as a Ring view (no Ring id, no membership): field, booth, hall, tags, about, materials (signed `url`s, D-16), the people on the stand.
- *Save*: `PUT` / `DELETE /events/:id/exhibitors/:exhibitorId/save` ❌.
- *Meet* / *Request a meeting* → the Meetings flow ([[S-64 Meetings Story|S-64]], s59); its calls are that story's.
- Nothing here tells the exhibitor who opened the stand: that is still open ([[S-59 Exhibitor Story]], D-43).

### [[Screen Index#s57|s57]] Floor map (S4)

- `GET /events/:id/floor-map` ❌ → `{ planUrl, halls[], booths[{ id, label, exhibitorId, hall, x, y, saved }], entrance }`. **Only halls, booths, the entrance and my saved booths**: no "You are here", no distance, no "nearest", and no location is read.
- Search by booth, brand or hall, hall chips, *Saved*; a booth → s55; *List* → s54.

### [[Screen Index#s58|s58]] Catalogue (S5)

- `GET /events/:id/catalogue?q=&kind=everything|exhibitors|products|sessions` ❌ → **products** (only those the organizer **approved**, [[F-49 Exhibitors & Booths|F-49]]: `id`, `name`, `imageUrl`, `exhibitorId`) and **the agenda sessions** set in the Dashboard ([[F-46 Event Setup & Publishing|F-46]]: `id`, `title`, `day`, `startsAt`, `room`, `speakers`, `access`, `saved`).
- *Save* a session: `PUT` / `DELETE /events/:id/sessions/:sessionId/save` ❌. A product → its exhibitor (s55).
- "Nothing matches. Try another word."

### [[Screen Index#s60|s60]] Smart Match (S6)

- `GET /events/:id/smart-match` ❌ → `[{ person, work, booth?, strength: STRONG|GOOD|WEAK, reason }]`, **for every attendee** (no Pro gate); the reason is general and never names a private interest ([[FR-36 Gemma AI Frontend Requirements|FR-36]]). No percent.
- *Request meeting* → [[S-64 Meetings Story|S-64]]; *Skip* hides the card on the phone.

### Lounges, sessions and upgrades (S7)

- From `lounges[]` and each session's `access`: `ON_PASS` / `CAN_BUY { price }` / `LOCKED { level }`, read, never worked out on the phone. Never "with Pro".
- *Upgrade access* / "Upgrade to {level} · {price}": `POST /events/:id/upgrades { toLevelId }` ❌ → an order for **the difference**, paid through **the simulated checkout** on development and staging until Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]; Pay / Fail as in [[FR-22 Events Before Frontend Requirements|FR-22]] S7, [[FR-27 Payments & Orders Frontend Requirements|FR-27]]); on success the states refetch and I stay in event mode. In production, `onSale: false` → "Not on sale yet".

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The Event Ring and its window | `GET /rings/:id` | ✅ | S1 |
| The hub's counts and states | `GET /events/:id/mode` | ✅ (`meetings` always `null` until S-64) | S1 |
| The pass: the Event Ring's 60 s code, ticket, access | `POST /rings/:eventRingId/pass` (shipped as `POST`, not `GET`) | ✅ (`ticket.orderRef`, `simulated`, `access.halls` wait on F-27, F-46) | S2 · S-47 S5 |
| Exhibitors, scoped by my Event Ring | `GET /events/:id/exhibitors` | ✅ | S3 |
| An exhibitor's stand as a Ring view | `GET /events/:id/exhibitors/:exhibitorId` | ✅ (`people` always empty until F-24 / F-49) | S3 |
| Save a stand | `PUT` / `DELETE …/exhibitors/:exhibitorId/save` | ✅ | S3, S4 |
| The floor map: halls, booths, entrance, my saved booths | `GET /events/:id/floor-map` | ❌ | S4 · F-49 |
| The catalogue: approved products, agenda sessions | `GET /events/:id/catalogue` | ✅ sessions; ❌ products (always empty until F-49) | S5 · F-46, F-49 |
| Save a session | `PUT` / `DELETE …/sessions/:sessionId/save` | ✅ | S5 |
| Smart Match for every attendee, Strong / Good / Weak | `GET /events/:id/smart-match` (paged) | ✅ (empty until [[FR-36 Gemma AI Frontend Requirements\|FR-36]] fills it) | S6 · [[FR-36 Gemma AI Frontend Requirements\|FR-36]] |
| An upgrade order for the difference, simulated until Stripe | `POST /events/:id/upgrades`, then FR-27's simulated payment | ❌ | S7 · D-44 |
| Requesting a meeting | [[S-64 Meetings Story\|S-64]]'s calls | — | linked, not here |

## Behaviour expectations

- **Refetch:** the pass code 5 s before `expiresAt`; exhibitors, the map and the catalogue on focus; the hub and S7's states after an upgrade and on focus.
- **Caching keys:** `event:{id}:mode`, `event:{id}:exhibitors:{query}`, `exhibitor:{id}`, `event:{id}:floorMap`, `event:{id}:catalogue:{query}`, `event:{id}:smartMatch`, `pass:{ringId}` (never stored on disk). All dropped at the Event Ring's `expiresAt`.
- **Paging:** exhibitors `limit` 20, ≤ 50, `meta.total`; booths, sessions and lounges unpaged.
- **Never:** read a location; show a distance; read a Pro state; call a Nearby by Ring route; try another Ring id after a 404.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]]); branch on status and endpoint until it is. The `E_EVENT_*` codes are proposed.

| Status | ErrorCode | Where | Show |
|---|---|---|---|
| 404 | `E_RING_ACCESS_01` | a stand, any event-scoped read; also **before the event starts** and after it ends | "Not available for this event", the same for every cause |
| 404 | `E_RING_ACCESS_02` | the pass, outside the Event Ring's window: **before `startsAt`** or after the end | after the end: "This event has ended", what happens next (s62) |
| 404 | `E_RING_02` | the pass: not my Event Ring | leave event mode |
| 404 | `E_EVENT_01` | the event | "This event is no longer available", leave event mode |
| 404 | `E_EVENT_09` | save a session: not a session of this event, or a lounge | refetch the catalogue |
| — | offline, pass | s56 | the last code with "may be expired", retry |
| 403 | `E_EVENT_04` not on sale (production) | upgrade | "Not on sale yet" |
| 409 | `E_EVENT_06` already at that level | upgrade | refetch the states, no error |
| — | simulated payment failed | upgrade | the failure state, retry on the same order (FR-27) |
| 401 | `E_AUTH_04` | all | sign in again |

## Blocked by

- [[BD-23 Events During Backend Delivery|BD-23]]: every events route above.
- [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]]: the Event Ring and the active-Ring switch; [[FR-18 Badge & QR Frontend Requirements|FR-18]]: the badge's token, reused for the pass.
- [[FR-27 Payments & Orders Frontend Requirements|FR-27]]: the order and the simulated payment for upgrades.
- [[F-46 Event Setup & Publishing|F-46]], [[F-49 Exhibitors & Booths|F-49]]: the agenda, the exhibitors, booths, map and approved products the organizer sets.
- [[FR-36 Gemma AI Frontend Requirements|FR-36]]: Smart Match.
- [[S-87 Error Contract Story|Error Contract · S4–S8]]: the codes above are by status until then.

## Sign-off

- Approved by: khaled (backend) · on: 2026-11-30

## Log

- 2026-11-30 · `tickets/frontend/M-05-events/F-23-events-during/FR-23-rewrite` · rewritten from the [[S-53 Events During Story]] draft of 2026-11-30 and Omar Fostok's decisions, on his word while the story is a draft: event mode as S-47 S4; the pass the Event Ring's 60 s code, refetched before it lapses, offline "may be expired"; exhibitors scoped by my Event Ring; the floor map with halls, booths, entrance and saved booths only; Smart Match for every attendee; lounges and sessions by ticket level or upgrade, upgrades for the difference through the simulated checkout (D-44); no Nearby by Ring; the catalogue's approved products (F-49) and agenda sessions (F-46); meetings linked to S-64. The old task links, the Pro lock and the Pro error row dropped; the S-53 flag cleared. Kept `draft`: it goes `ready` once S-53 is approved. Flagged [[BD-23 Events During Backend Delivery]]
- 2026-11-30 · `tickets/frontend/M-05-events/F-23-events-during/FR-23-ready` · [[S-53 Events During Story]] approved by Omar Fostok 2026-11-30; checked again: the approval changed only its sign-off, so every row stands. Set `ready` (📨) on his word, handed to the backend; flagged [[BD-23 Events During Backend Delivery]]
- 2026-11-30 · `tickets/backend/M-05-events/F-23-events-during/FR-23-accepted` · approved by the backend (khaled), reviewed against [[S-53 Events During Story]] (approved 2026-11-30) and the API on `main` @ `5260b55`: every part S1 to S7 has its rows, and the ✅ / ❌ column is right (`GET /rings/:id` exists; no events route does). No row changed. What the backend settles when it builds, none of it a change to what is asked, is in [[BD-23 Events During Backend Delivery]]: the error codes as the code will spell them, which 404 an ended Event Ring gets, paging of the catalogue's products, the pass route's method
- 2026-12-01 · `tickets/frontend/M-05-events/F-22-events-before/FR-22-backend-points` · one meaning per code, agreed with [[FR-22 Events Before Frontend Requirements|FR-22]] (the backend's point 4 there): the upgrade's "already at that level" is now `E_EVENT_06`; `E_EVENT_03` means "already registered" everywhere. The code list is on FR-22's error table. Nothing else changes; the status stays as it is.
- 2026-12-01 · `docs/backend/M-05-events/F-23-events-during/BD-23-shipped` · rows by the backend, from its `main` @ `f8b2e2f` (pushed): ✅ the hub, the pass, the exhibitors, the stand, saving a stand and a session, the catalogue's sessions, Smart Match, each with what it still leaves out; the pass shipped as `POST /rings/:eventRingId/pass`; still ❌ the floor map, the catalogue's products and the upgrade. Error rows: `E_RING_ACCESS_01` and the pass's `E_RING_ACCESS_02` also answer **before the event starts** (decided by the user 2026-12-01: event mode stays inside the Event Ring's window); `E_RING_02` and the new `E_EVENT_09` added. How to call it: [[BI-26 Events During Backend Integration]]. The per-screen ❌ marks, the first line and what to show before `startsAt` are the frontend's (flagged)
