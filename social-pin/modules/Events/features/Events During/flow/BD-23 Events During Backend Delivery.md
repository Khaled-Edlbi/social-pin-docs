---
id: BD-23
type: backend-delivery
module: events
feature: events-during
status: done
scope: feature
screens: [s53, s54, s55, s56, s57, s58, s60]
depends: ["FR-23 Events During Frontend Requirements", "S-53 Events During Story"]
affects: ["BI-26 Events During Backend Integration"]
related: ["BI-26 Events During Backend Integration", "BD-18 Badge & QR Backend Delivery", "BD-21 Event Ring Auto-creation Backend Delivery", "BD-22 Events Before Backend Delivery", "BD-27 Payments & Orders Backend Delivery", "BD-36 Gemma AI Backend Delivery", "D-16 Files load from signed links that expire in 15 minutes", "D-40 The bell count, the tab cross-fade and Go Pro coming soon stay", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-51 A lead is someone who connected or met", "F-46 Event Setup & Publishing", "F-49 Exhibitors & Booths", "API Conventions", "Ring Access Model", "GET /events/:id/mode", "POST /rings/:eventRingId/pass", "GET /events/:id/exhibitors", "GET /events/:id/exhibitors/:exhibitorId", "DELETE /events/:id/exhibitors/:exhibitorId/save", "GET /events/:id/catalogue", "DELETE /events/:id/sessions/:sessionId/save", "GET /events/:id/smart-match", "E_EVENT_01", "E_EVENT_09", "E_RING_02"]
pending: ["[[FR-23 Events During Frontend Requirements]]: S4 floor map, GET /events/:id/floor-map (waits on F-49: plan, halls, booth positions, entrance)", "[[FR-23 Events During Frontend Requirements]]: S5 the catalogue's products, the page is always empty (waits on F-49: products and their approval)", "[[FR-23 Events During Frontend Requirements]]: S7 upgrades, POST /events/:id/upgrades { toLevelId }, E_EVENT_04, E_EVENT_06 (waits on F-27: the order and the simulated payment)", "[[FR-23 Events During Frontend Requirements]]: S3 the people on the stand, always empty (waits on F-24 / F-49: a stand team)", "[[FR-23 Events During Frontend Requirements]]: S2 the pass's ticket.orderRef and ticket.simulated (F-27) and access.halls (F-46)", "[[FR-23 Events During Frontend Requirements]]: S1 the hub's meetings, always null (waits on S-64)"]
created: 2026-10-18
updated: 2026-12-01
tags: [backend-delivery, backend-delivery/done, module/events, layer/backend]
---

# ✅ Events During · Backend Delivery

> ⚠ Affected by [[QB-21 Events During QA Backend]] (2026-12-03): QB-21 Events During QA Backend written and passing on backend main f8b2e2f (B1-B63, one run, no bug, nothing unmet). Not pinned by a row: a stand with no booth lists after the stands with one; the one E_RING_ACCESS_01 body reads 'This profile is not shared with you' on event routes too. B23-B25 and B29 also cover the badge's purpose change. For /backend

**Feature:** [[F-23 Events During]] · **Status:** Done, with the floor map, products, upgrades and three fields pending · **Integration guide:** [[BI-26 Events During Backend Integration]] · **Requirements:** [[FR-23 Events During Frontend Requirements]] (approved 2026-11-30) · **Story:** [[S-53 Events During Story]] (approved 2026-11-30, S1–S7) · **QA:** [[QB-21 Events During QA Backend]]

What the backend has for this feature, as it is on the backend's `main` @ `f8b2e2f` (2026-12-01, pushed to `origin`, GitLab; merge request !1). **Six slices shipped:** the exhibitors and saving a stand, the stand, the pass, the catalogue's sessions and saving one, Smart Match, and the hub (S1, S2, S3, S5, S6, and S7's states). The floor map (S4), the catalogue's products (S5) and the upgrade (S7) are not built: they wait on [[F-49 Exhibitors & Booths]] and [[F-27 Payments & Orders]].

## Endpoints, tables and code

**Endpoints** (any signed-in user; every route asks the attendee gate first, *How it works*):

| Method | Path | Story | What it does |
|---|---|---|---|
| GET | `/events/:id/mode` | S1, S7 | the hub: `event`, `pass { level }`, `scheduleOpensAt`, `exhibitorCount`, `boothCount`, `smartMatchCount`, `lounges[]` with their access state, `meetings` (always `null`), `upgradesOnSale` |
| POST | `/rings/:eventRingId/pass` | S2 | 201: the Event Ring's 60 s code with `issuedAt`, `expiresAt`, `level`, `event`, `ticket`, `access`. No body. **POST, not FR-23's GET**: a call may mint and rotate a code, like `POST /rings/:ringId/qr` |
| GET | `/events/:id/exhibitors?q=&tag=&hall=&saved=&limit=&skip=` | S3 | the stands I may see, my Smart Match ones first, then by booth and name; paged (`limit` 20, at most 50), `{ data, meta: { total } }` |
| GET | `/events/:id/exhibitors/:exhibitorId` | S3 | the stand: the list row plus `about`, `materials[]` (signed links, D-16), `people[]` (always empty). Counts one open (D-51) |
| PUT / DELETE | `/events/:id/exhibitors/:exhibitorId/save` | S3, S4 | 200 `{ saved: true \| false }`, idempotent, no body |
| GET | `/events/:id/catalogue?q=&kind=&limit=&skip=` | S5, S7 | `{ sessions, products: { data, meta: { total } } }`: the agenda unpaged with each session's access state, the products paged (always empty) |
| PUT / DELETE | `/events/:id/sessions/:sessionId/save` | S5 | 200 `{ saved: true \| false }`, idempotent, no body. 404 `E_EVENT_09` |
| GET | `/events/:id/smart-match?limit=&skip=` | S6 | people at the event I may see, `STRONG` / `GOOD` / `WEAK` with a general reason; paged, `{ data, meta: { total } }` |

The one route FR-23 marks ✅ from another feature, `GET /rings/:id`, is Rings' ([[BD-11 Rings Backend Delivery]]), unchanged.

**Tables / models** (four migrations, all additive):

- `20261201150000_saved_exhibitors`: new `SavedExhibitor` (`saved_exhibitors`: `user_id`, `exhibitor_id`, unique per pair, both cascade).
- `20261201160000_exhibitor_open_count`: `exhibitors.open_count` (integer, default 0, CHECK not negative).
- `20261201170000_qr_token_purpose`: enum `QR_TOKEN_PURPOSE` (`BADGE`, `PASS`), `ring_qr_tokens.purpose` (default `BADGE`), index `(ring_id, purpose, revoked_at)`. Touches [[F-18 Badge & QR]]: every existing code is a badge code.
- `20261201180000_saved_mini_events`: new `SavedMiniEvent` (`saved_mini_events`: `user_id`, `mini_event_id`, unique per pair, both cascade).

Read, not changed: `Event`, `EventParticipant` (the registration and its `eventRingId`), `EventPackage` and `PackageEntitlement` (the level and what it opens), `MiniEvent`, `MiniEventSpeaker`, `MiniEventAccess`, `Exhibitor`, `Booth`, `Business`, `MatchResult`.

**Code:** `src/modules/event/`: `event-mode.{controller,service}.ts`, `event-pass.{controller,service}.ts` (mounted on `rings`), `event-exhibitor.{controller,service,query-builder.service}.ts`, `event-catalogue.{controller,service}.ts`, `smart-match.{controller,service}.ts`, `event-levels.ts` (`sessionAccess`, `roomOf`), `EventService.assertReadable`, `assertAtEvent`, `isPaidOnSale`; `src/modules/ring-access/ring-access.service.ts` (six methods, below); `src/modules/badge/` (`issuePass`, the `purpose` filter, `PASS_CODE_TTL_MS`, `PASS_REUSE_MIN_LEFT_MS`); `src/prisma/validators/event.validator.ts`.

**Error codes:** added `E_EVENT_09` (404, no such session at this event: unknown, another event's, or a lounge). Reused: `E_EVENT_01` (404, the event is not readable), `E_RING_ACCESS_01` (404, the one body), `E_RING_ACCESS_02` and `E_RING_02` (404, the pass only). `E_EVENT_04` and `E_EVENT_06` stay reserved for the upgrade.

### How it works

- **The attendee gate** (`EventService.assertAtEvent`), first on every `/events/:id/…` route of this feature: the event is readable (else `E_EVENT_01`), then `RingAccessService.assertEventAttendee`: a registration of mine for this event, `REGISTERED`, `CONFIRMED` or `CHECKED_IN`, not left, whose Event Ring is mine, of type `EVENT` and **live now** (D-45). Anything else is the one `E_RING_ACCESS_01` body: not registered, no Event Ring yet, an ended Ring, and **before the event starts** (decided by the user 2026-12-01: event mode stays inside the Event Ring's window, whose dates are the event's).
- **Which stands I see** (`eventExhibitorVisibleFilter`): `APPROVED`, the company visible, no block with its owner either way. A stand off my list is `E_RING_ACCESS_01`, the same body. Unsave does not ask, so a withdrawn stand can be taken off.
- **The stand** (`resolveEventStand`): the materials are the attachments the company's card Ring shows, rendered by the same `toView` as every `/views` route, only while that Ring is live and no block stands; the Ring is presented, like a badge, never joined. The card's personal fields are not copied. **D-51:** each open passing every check adds one to `open_count`, unless the opener is the company's owner; nothing records who, and an open makes no lead. No route reads the count yet ([[F-24 Exhibitor]], [[F-51 Event Analytics & Reports]]).
- **The pass:** my registration with that `eventRingId` (else `E_RING_02`), the event readable (`E_EVENT_01`), then `assertRingReadable` (outside the Ring's window, **before the start too**: `E_RING_ACCESS_02`). `BadgeService.issuePass` reuses the live `PASS` code while it has more than 15 s left, so two phones show the same code; with 15 s or less it issues a new one and revokes the older pass codes, so a refetch at T−5 s gets a fresh minute. The code carries no link. `ticket.type` is the level's name, `purchasedAt` the registration, `price` the level's; `access.days` the event's calendar days in its timezone, `included` the level's `includes`, `notIncluded` the sessions and lounges the level does not open. Nothing checks a pass at the gate yet (the organizer's check-in, [[F-50 Check-in]]).
- **Badge codes are `BADGE` only now** ([[BD-18 Badge & QR Backend Delivery]]): issue, rotation, scan count and `GET /views/qr/:token` ask `purpose = BADGE`, so a pass scanned as a badge is the one `E_RING_ACCESS_01` body, showing the pass never revokes the badge, and the scan count counts badge scans only.
- **Access states** (`sessionAccess`, S7), for sessions and lounges: `ON_PASS` when my level opens it (the same `opens()` as `GET /events/:id`) or I hold a live grant; `CAN_BUY` when it has its own price; else `LOCKED`. `upgrade` is the cheapest buyable, on-sale or sold-out level in my currency that opens it and costs more than mine, priced as **the difference** (D-44). **Never Pro:** `PRO_SUBSCRIPTION` grants are left out of the query.
- **Smart Match:** `eventPeopleShownFilter` sits in the match query itself, so `meta.total` counts only people I may see: a held, not-left registration whose `EVENT` Ring is live, an active account, no block either way, not me. Each person is their own Event Ring's card (`resolveEventPeopleRings`), presented, never joined. A match only orders people the engine already lets through. Order: strength, then score, then id; dismissed matches left out. Never sent: a user or Ring id, the score, a percent.
- **The hub** counts with the same rule as the screen each number opens: `exhibitorCount` the stand filter, `boothCount` those with a booth, `smartMatchCount` the Smart Match query; `scheduleOpensAt` the first session that is not a lounge; `upgradesOnSale` the paid-tickets switch (`false` in production until Stripe, D-44).
- **Never sent** on any route: a Ring id (but the one in the pass's own path), a user id, a company id, a token hash, a location, a distance, a Pro state, a Nearby block.

### What exists

- S1 (the hub, without meetings), S2 (the pass, without the order fields and halls), S3 (the list, the stand, save), S5 (the agenda, save a session), S6 (the list; empty until [[BD-36 Gemma AI Backend Delivery|BD-36]] fills `match_results`), S7's states on sessions and lounges.
- Tests on `main` @ `f8b2e2f`: type-check clean; 72 suites, 1,704 unit tests pass; the events-during e2e cases 19 of 19. The rest of the e2e suite fails 33 cases that already failed on `main` before this work. ESLint clean on the changed files; the 5 errors in the badge and ring-profile files were there before. The migrations applied to the local database; `prisma migrate diff` was not run (no shadow database).
- The seed has no business, so the demo event lists no exhibitor until [[F-49 Exhibitors & Booths]] or a seed adds one.

### Gaps

What FR-23 asks and is not there (`pending` above):

- **S4 · floor map:** `GET /events/:id/floor-map`. No plan, halls or booth positions in the schema ([[F-49 Exhibitors & Booths]]).
- **S5 · products:** the catalogue's `products` page is always empty: no products table, no approval ([[F-49 Exhibitors & Booths]]).
- **S7 · upgrades:** `POST /events/:id/upgrades { toLevelId }` (`toLevelId` is the `upgrade.levelId` the hub and the catalogue already send), `E_EVENT_04`, `E_EVENT_06`: no orders module ([[BD-27 Payments & Orders Backend Delivery]]).
- **S3 · people on the stand:** `people[]` is always empty: no stand team ([[F-24 Exhibitor]], [[F-49 Exhibitors & Booths]]).
- **S2 · the pass:** `ticket.orderRef` is `null` and `ticket.simulated` `false` until [[F-27 Payments & Orders]]; `access.halls` is `[]` until [[F-46 Event Setup & Publishing]].
- **S1 · the hub:** `meetings` is `null` until [[S-64 Meetings Story|S-64]].
- **Level order:** a level's price stands in for its rank (for `LOCKED`'s upgrade) until the organizer gives levels an order ([[F-47 Tickets & Registration]]).
- **Before the event:** every event-mode read is `E_RING_ACCESS_01`, the pass `E_RING_ACCESS_02`. FR-23 shows "This event has ended" for `E_RING_ACCESS_02`; the app has to tell "not open yet" from `startsAt`. Opening event mode earlier (from doors-open, say) would be a product decision.

### Settled at the review of FR-23 (2026-11-30), and how it shipped

- **Error codes:** one meaning per code. `E_EVENT_09` is new; the upgrade's "already at that level" is `E_EVENT_06` (FR-23, 2026-12-01).
- **An ended Event Ring:** the one `E_RING_ACCESS_01` body on the event-scoped reads; `E_RING_ACCESS_02` on the pass, which names the Ring. As settled.
- **The pass route's method:** `POST /rings/:eventRingId/pass` shipped.
- **Paging:** exhibitors, the catalogue's products and Smart Match are paged (`limit` 20, at most 50, `meta.total`); the agenda and the lounges are not.
- **`errorCode` on the body:** on `main` since `70068f3` (2026-11-11).

## Log

- 2026-10-18 · split out of [[F-23 Events During]] when the vault moved to layers
- 2026-11-30 · `tickets/backend/M-05-events/F-23-events-during/FR-23-accepted` · [[FR-23 Events During Frontend Requirements]] approved by the backend; this note brought to the code on `main` @ `5260b55` and to S-53 as approved 2026-11-30: what exists (tables only), the gaps by story part, and what the review settled. The old gap "lounges gate on package and Pro" dropped (S7: never Pro). Cleared the two FR-23 flags of 2026-11-30. `todo` → `in-progress`; no code shipped
- 2026-12-01 · `docs/backend/M-05-events/F-22-events-before/BD-22-free-rsvp` · two lines brought to backend `main` `01de38d`: the events module now exists (BD-22's reads and free RSVP, BD-21's Event Ring), nothing of this feature in it. Still no code shipped
- 2026-12-01 · `docs/backend/M-05-events/F-23-events-during/BD-23-shipped` · six slices merged to the backend's `main` as `f8b2e2f` and pushed to `origin` (merge request !1), stacked on `BD-23/events/*`: attendee gate and exhibitors (`d5ff6a2`, `8ba6ef6`), the stand (`174f06b`, `b3879e6`), the pass (`675975f`, `dfcf9e3`), the catalogue's sessions (`bffbf44`, `a238431`), Smart Match (`8a588d2`), the hub (`ea63987`). Ten operations on eight paths, four migrations, `E_EVENT_09`, six access-engine methods ([[Ring Access Model]]), badge codes now `BADGE` only ([[BD-18 Badge & QR Backend Delivery]]). Decided by the user 2026-12-01: event mode stays inside the Event Ring's window. [[BI-26 Events During Backend Integration]] written and set `current`; FR-23's rows ✅ for the shipped routes, its error rows corrected. `in-progress` → `done` with the floor map, products, upgrades, the stand's people, the pass's order fields and halls, and the hub's meetings in `pending` (Partial until they are cleared)
- 2026-12-01 · flagged [[FD-27 Events During Frontend Delivery]]: the hub, the pass, exhibitors and the stand, saving, the catalogue's sessions and Smart Match are on the backend's main @ f8b2e2f (pushed); how to call them: BI-26 (current). The pass is POST /rings/:eventRingId/pass, not GET. Before startsAt every event-mode read is 404 E_RING_ACCESS_01 and the pass E_RING_ACCESS_02: call nothing until the event starts. Floor map, products and upgrades not built. For /frontend
- 2026-12-01 · flagged [[FR-23 Events During Frontend Requirements]]: rows set by the backend from main f8b2e2f (see its log): left for /frontend, the per-screen ❌ marks of the shipped routes, the first line's API Integration segment (BI-26), the pass's method (POST), and what to show before startsAt (the reads answer E_RING_ACCESS_01 and the pass E_RING_ACCESS_02 until the event starts; decided by the user 2026-12-01). For /frontend
- 2026-12-01 · flagged [[Frontend Contract]]: new error code E_EVENT_09 (404, no such session at this event: unknown, another event's, or a lounge) on PUT/DELETE /events/:id/sessions/:sessionId/save; ten F-23 operations on backend main f8b2e2f (BI-26) for the endpoint table; E_RING_ACCESS_01 / E_RING_ACCESS_02 on event mode also before the event starts. For /frontend
- 2026-12-01 · flagged [[S-53 Events During Story]]: decided by the user 2026-12-01 while building: event mode stays inside the Event Ring's window, so before the event starts every event-mode read is 'not available' and the pass is refused; S1 and S2 do not say what the app shows before the start. 'Rules the backend already enforces' and each part's 'Today' can now cite backend main f8b2e2f (BD-23). For /pm
- 2026-12-01 · flagged [[QB-16 Badge & QR QA Backend]]: backend main f8b2e2f: ring_qr_tokens has a purpose (BADGE, PASS); every badge query asks BADGE, so a pass code never resolves as a badge, never revokes it, and is not counted in scanCount. No badge route's shape changed; worth a re-run. For /qa
