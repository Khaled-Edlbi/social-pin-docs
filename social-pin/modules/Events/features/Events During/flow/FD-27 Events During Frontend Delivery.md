---
id: FD-27
type: frontend-delivery
module: events
feature: events-during
status: done
scope: feature
deployedTo: []
screens: [s53, s54, s55, s56, s57, s58, s59, s60, s61]
owner: "Omar Fostok"
depends: []
affects: []
related: ["S-53 Events During Story", "FR-23 Events During Frontend Requirements", "BD-23 Events During Backend Delivery", "BI-26 Events During Backend Integration", "FD-25 Event Ring Auto-creation Frontend Delivery", "FD-26 Events Before Frontend Delivery", "FD-28 Exhibitor Frontend Delivery", "FD-29 Post-Event Frontend Delivery", "BI-28 Post-Event Backend Integration", "F-49 Exhibitors & Booths", "F-27 Payments & Orders", "S-64 Meetings Story", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "S-45 PinCast & Nearby Story", "S-89 Gemma AI Story", "GET /events/:id/mode", "POST /rings/:eventRingId/pass", "GET /events/:id/exhibitors", "GET /events/:id/exhibitors/:exhibitorId", "POST /events/:id/exhibitors/:exhibitorId/views", "GET /events/:id/catalogue", "GET /events/:id/smart-match"]
pending: ["[[F-49 Exhibitors & Booths]]: S4 · the floor map (s57), until the organizer's map exists", "[[F-49 Exhibitors & Booths]]: S5 · products in the catalogue (s58), until the organizer's products exist", "[[F-27 Payments & Orders]]: S7 · upgrades show Not on sale yet, until the shared checkout exists", "[[S-64 Meetings Story]]: My meetings (s61) and meeting requests (s59), until the meetings routes"]
created: 2026-11-30
updated: 2026-12-09
tags: [frontend-delivery, frontend-delivery/done, module/events, layer/frontend]
---

# ✅ Events During · Frontend Delivery

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): Since backend main 86a4826 (F-24 S5): a Smart Match card's booth is null unless the person's company turned on Discoverable via Gemma for the event, and only such stands are isSmartMatch true on the exhibitor list and detail. BI-26 updated. For /frontend

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): levelLabel is new on POST /rings/:eventRingId/pass and on GET /events/:id/mode (pass.levelLabel), backend main 5ba81b1: the level's words, Exhibitor · {company} for a stand team member, whose ticket.type reads the same and ticket.price and currency are null. BI-26 updated. For /frontend

> Blocked by default until [[BI-26 Events During Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-23 Events During]] · **Status:** Done · **Built from:** [[BI-26 Events During Backend Integration]] · **Against:** [[S-53 Events During Story]] (approved 2026-11-30) · **Requirements:** [[FR-23 Events During Frontend Requirements]] · **QA:** [[Events During QA Frontend]]

What the client has for the visitor at the event, **on the real API** ([[BI-26 Events During Backend Integration|BI-26]]) for S1, S2, S3, S5 (sessions), S6 and S7 (lounge states), committed on `social_pin` `main` @ `b21fd8d` (2026-12-09). The floor map and the catalogue's products wait on [[F-49 Exhibitors & Booths|F-49]], upgrades on [[F-27 Payments & Orders|F-27]], and My meetings and meeting requests on [[S-64 Meetings Story|S-64]]: all `pending`. No QA run is recorded yet.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s53\|s53]] Event mode (S1, S7) | ✅ API | The hub from `GET /events/:id/mode`. *Enter event mode* makes **my own Event Ring the active Ring**, and *Exit* puts mine back. **Nothing is called before the start**: "Opens on {date}". Ending event mode opens the recap ([[Screen Index#s62\|s62]], `24ebbfd`, [[FD-29 Post-Event Frontend Delivery\|FD-29]]) instead of *Event ended*. Connection requests sent while event mode is live carry `eventId` ([[BI-28 Post-Event Backend Integration\|BI-28]]). The lounge states (S7). Event mode starts only from the event page or s52 (see Deviations). The Nearby row, the Pro badge and the meetings row are removed. |
| [[Screen Index#s56\|s56]] The pass (S2) | ✅ API | **The server's code as a QR** (`POST /rings/:eventRingId/pass`), asked for again 5 s before it expires, at least 2 s between requests; offline, the last code is kept and marked "may be expired". The ticket and the access. *Show my badge* opens the badge **for the Event Ring**. |
| [[Screen Index#s54\|s54]] Exhibitors (S3) | ✅ API | The stands, paged (`GET /events/:id/exhibitors`), with search and *Saved*; save and unsave (`PUT` / `DELETE …/exhibitors/:exhibitorId/save`). |
| [[Screen Index#s55\|s55]] Exhibitor (S3) | ✅ API | The stand (`GET /events/:id/exhibitors/:exhibitorId`), its materials; opening the deck or playing the video is reported with `POST …/views` ([[FD-28 Exhibitor Frontend Delivery\|FD-28]]'s counts). |
| [[Screen Index#s57\|s57]] Floor map (S4) | 🟡 not on the API | `pending`, [[F-49 Exhibitors & Booths\|F-49]]. |
| [[Screen Index#s58\|s58]] Catalogue (S5) | ✅ API (sessions) | The sessions with their access state and *Save* (`PUT` / `DELETE …/sessions/:sessionId/save`); the *Exhibitors* chip searches the stands. **Products**: `pending`, [[F-49 Exhibitors & Booths\|F-49]]. |
| [[Screen Index#s60\|s60]] Smart Match (S6) | ✅ API | `GET /events/:id/smart-match`: each card with its strength and reason; *Skip* kept on the phone. |
| Upgrades (S7) | 🟡 not on sale | "Not on sale yet" (`pending`, [[F-27 Payments & Orders\|F-27]]). |
| [[Screen Index#s59\|s59]] Pick a slot · [[Screen Index#s61\|s61]] My meetings | 🟡 not on the API | The Meetings flow's (`pending`, [[S-64 Meetings Story\|S-64]]). |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `GET /events/:id/mode` | s53 | never before the event starts |
| `POST /rings/:eventRingId/pass` | s56 | again 5 s before expiry, at least 2 s between requests; offline keeps the last code, "may be expired" |
| `GET /events/:id/exhibitors` | s54 | paged; search and *Saved*; also the catalogue's *Exhibitors* chip |
| `GET /events/:id/exhibitors/:exhibitorId` | s55 | |
| `PUT` / `DELETE /events/:id/exhibitors/:exhibitorId/save` | s54, s55 | |
| `POST /events/:id/exhibitors/:exhibitorId/views` | s55, the deck or the video opened | `{ kind: DECK \| VIDEO }` |
| `GET /events/:id/catalogue` | s58 | the sessions with their access state |
| `PUT` / `DELETE /events/:id/sessions/:sessionId/save` | s58 | |
| `GET /events/:id/smart-match` | s60 | *Skip* stays on the phone |
| `POST /connections/requests` | any connection request while event mode is live | carries `eventId` (`24ebbfd`, BI-28) |

## State kept on the client

- The active Ring set to my Event Ring while in event mode, and mine put back on *Exit*; the pass's last code, kept for offline; the Smart Match cards skipped, on the phone. The rest is not described for `b21fd8d`.

## Deviations from the story or the integration note

- **Event mode starts only from the event page or s52**: the Event Ring doesn't name its event, so it can't be entered from the Ring itself.
- **Removed from s53**: the Nearby row, the Pro badge and the meetings row.

## Not done yet

- The floor map (S4) and the catalogue's products (S5) → [[F-49 Exhibitors & Booths]] (`pending`).
- Upgrades (S7) → [[F-27 Payments & Orders]] (`pending`).
- My meetings and meeting requests → [[S-64 Meetings Story]] (`pending`).

## Log

- 2026-11-30 · `main` @ `e7def59` (social_pin, pushed) · event mode without the PRO badge, the lounge lock naming the ticket level, no Nearby by Ring row; the floor map with halls, booths, the entrance and saved booths only (no "You are here", no "Nearest to you", no distances); Smart Match without the PRO pill or the "Near me" sort · S-53 S1, S4, S6, S7 · s53–s61 on demo data (TechSummit '26) · flagged nothing
- 2026-12-09 · `main` @ `b21fd8d` (social_pin) · S-53 S1, S2, S3, S5 (sessions), S6, S7 (lounge states) on the API (BI-26): s53 from `GET /events/:id/mode`, *Enter* making my Event Ring the active Ring and *Exit* putting mine back, nothing called before the start ("Opens on {date}"), *Event ended* after; s56 the server's code as a QR, renewed 5 s before expiry, at least 2 s apart, the last code kept offline ("may be expired"), *Show my badge* for the Event Ring; s54 and s55 paged with search and *Saved*, save and unsave, materials, deck and video views reported; s58 sessions with access state and save, the *Exhibitors* chip searching stands; s60 strength and reason, *Skip* on the phone · `todo` → `done`; four `pending` entries (F-49 floor map, F-49 products, F-27 upgrades, S-64 meetings) · cleared BD-23's flag of 2026-12-01 and BD-24's of 2026-12-04 (the views), now covered here; BD-24's two of 2026-12-03 (Smart Match `booth`, `levelLabel`) kept · flagged nothing
- 2026-12-09 · `main` @ `24ebbfd` (social_pin) · ending event mode opens the recap s62 instead of *Event ended* ([[FD-29 Post-Event Frontend Delivery|FD-29]]); connection requests sent while event mode is live carry `eventId` (`POST /connections/requests`, BI-28) · flagged nothing
