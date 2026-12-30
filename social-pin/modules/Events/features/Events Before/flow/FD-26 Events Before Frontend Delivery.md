---
id: FD-26
type: frontend-delivery
module: events
feature: events-before
status: done
scope: feature
deployedTo: []
screens: [s48, s49, s50, s51, s52]
owner: "Omar Fostok"
depends: []
affects: []
related: ["S-49 Events Before Story", "FR-22 Events Before Frontend Requirements", "BD-22 Events Before Backend Delivery", "BI-22 Events Before Backend Integration", "FD-25 Event Ring Auto-creation Frontend Delivery", "FD-27 Events During Frontend Delivery", "FD-28 Exhibitor Frontend Delivery", "F-23 Events During", "F-25 Post-Event", "FD-29 Post-Event Frontend Delivery", "F-49 Exhibitors & Booths", "F-27 Payments & Orders", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-43 An organizer sees only what the attendee gave at registration", "S-89 Gemma AI Story", "S-59 Exhibitor Story", "GET /events", "GET /events/:id", "GET /events/:id/levels", "GET /events/:id/questions", "POST /events/:id/registrations", E_EVENT_01, E_EVENT_02, E_EVENT_03]
pending: ["[[BD-22 Events Before Backend Delivery]]: S4 · booking for my team shows Coming soon, until the team booking is built", "[[F-27 Payments & Orders]]: S7 · a paid level shows Not on sale yet, until the shared checkout exists"]
created: 2026-11-30
updated: 2026-12-09
tags: [frontend-delivery, frontend-delivery/done, module/events, layer/frontend]
---

# ✅ Events Before · Frontend Delivery

> ⚠ Affected by [[BD-53 Event Settings & Templates Backend Delivery]] (2026-12-30): main ca2d955: an event carries its access; levels are empty while it has no tickets, and then POST /events/:id/registrations takes no levelId; new 409 E_EVENT_REGISTRATION_06 (BI-35, In the app). For /frontend

> Blocked by default until [[BI-22 Events Before Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-22 Events Before]] · **Status:** Done · **Built from:** [[BI-22 Events Before Backend Integration]] · **Against:** [[S-49 Events Before Story]] (approved 2026-11-30) · **Requirements:** [[FR-22 Events Before Frontend Requirements]] · **QA:** [[Events Before QA Frontend]]

What the client has for the visitor's path before an event, **on the real API** ([[BI-22 Events Before Backend Integration|BI-22]]) for S1, S2, S3, S5, S6 and S8, committed on `social_pin` `main` @ `71d3243` (2026-12-09). S4 (booking for my team) and S7 (pay) are not built against an API: `pending`. No QA run is recorded yet.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s48\|s48]] Events tab (S1) | ✅ API | *Discover* and *My events* (`GET /events?view=discover`, `GET /events?view=mine`), with search, the category chips and the filter sheet. |
| [[Screen Index#s49\|s49]] Event landing (S2) | ✅ API | Read from `GET /events/:id`; the schedule in **the event's timezone**; the bottom action chosen from the event's flags. "You exhibit" opens the owner's **booth invitations and analytics** ([[FD-28 Exhibitor Frontend Delivery\|FD-28]]). For someone registered, the Exhibitors and Talks tiles lead into event mode, and *Enter event mode* opens the real event mode (`b21fd8d`, [[FD-27 Events During Frontend Delivery\|FD-27]]). For a registered event that has ended, **"See your recap"**, and the ⋯ menu's recap row opens [[Screen Index#s62\|s62]] for someone registered (`24ebbfd`, [[FD-29 Post-Event Frontend Delivery\|FD-29]]). The Floor map tile, *Copy link* and *Add to calendar* say "Coming soon" (see Deviations). |
| [[Screen Index#s50\|s50]] Choose access (S3) | ✅ API | The levels (`GET /events/:id/levels`), the sessions, and *Compare* built from each level's includes. |
| s50 · My team (S4) | 🟡 not built | "Coming soon" (`pending`). |
| s50a · The organizer's questions (S5) | ✅ API | The organizer's questions (`GET /events/:id/questions`), pre-filled **only from the Pin's work fields**. |
| Free RSVP (S6) | ✅ API | `POST /events/:id/registrations` with an `Idempotency-Key`, the same key reused on a retry; `E_EVENT_01`, `E_EVENT_02` and `E_EVENT_03` handled as BI-22 lists them. |
| [[Screen Index#s51\|s51]] Register & pay (S7) | 🟡 not built | A paid level shows "Not on sale yet" (`pending`, until [[F-27 Payments & Orders\|F-27]]). |
| [[Screen Index#s52\|s52]] You're registered (S8) | ✅ API | After the registration. Its Ring side is [[FD-25 Event Ring Auto-creation Frontend Delivery\|FD-25]]'s. |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `GET /events?view=discover` | s48 Discover | search, category and the filter sheet's filters |
| `GET /events?view=mine` | s48 My events | |
| `GET /events/:id` | s49 | the schedule shown in the event's timezone; the bottom action from its flags |
| `GET /events/:id/levels` | s50 | *Compare* built from each level's includes |
| `GET /events/:id/questions` | s50a | pre-filled only from the Pin's work fields |
| `POST /events/:id/registrations` | free RSVP | `Idempotency-Key`, reused on a retry; `E_EVENT_01`, `E_EVENT_02`, `E_EVENT_03` |

## State kept on the client

- Not described for `71d3243` beyond the calls above; the earlier demo state (`DemoWorld`, `Summit`, `SummitSession`) is no longer the source of s48 to s50a and s52. To fill in with the next part.

## Deviations from the story or the integration note

- **"Coming soon" on s49** for the Floor map tile (the map is [[F-49 Exhibitors & Booths]]'s, [[FD-27 Events During Frontend Delivery|FD-27]] S4), *Copy link* and *Add to calendar*.

## Not done yet

- S4 booking for my team → [[BD-22 Events Before Backend Delivery]] (`pending`).
- S7 paying for a level through the shared checkout → [[F-27 Payments & Orders]] (`pending`).
- The s49 tile and actions listed in Deviations: the Floor map → F-49; *Copy link* and *Add to calendar* not planned to a card yet.

## Log

- 2026-11-30 · `main` @ `4432a60`, `4912ec8` (social_pin, local, not pushed) · s52 without the referral link; s51 and the team summary on the simulated checkout (Pay, Fail, Paying…, retry, simulated mark, not on sale in production), no method choice and no codes; s50's Exhibitor team level not bought here; the questions with no interests picked and an empty "hoping" answer; s49's exhibitor panel only for an exhibitor · S-49 S2–S8 · s48–s52 on demo data (TechSummit '26) · flagged nothing
- 2026-12-09 · `main` @ `71d3243` (social_pin) · S-49 S1, S2, S3, S5, S6, S8 on the API (BI-22): s48 Discover and My events with search, categories and the filter sheet; s49 from `GET /events/:id`, the schedule in the event's timezone, the bottom action from its flags, "You exhibit" opening the owner's real booth; s50 levels, sessions and *Compare* from each level's includes; s50a the organizer's questions pre-filled only from the Pin's work fields; the free RSVP with an `Idempotency-Key` reused on retry, `E_EVENT_01/02/03` handled; s52 · `todo` → `done`; two `pending` entries (S4 → BD-22, S7 → F-27) · cleared BD-22's flag of 2026-12-01, now covered here · flagged nothing
- 2026-12-09 · `main` @ `b21fd8d` (social_pin) · s49: for someone registered, the Exhibitors and Talks tiles lead into event mode, and *Enter event mode* opens the real event mode ([[FD-27 Events During Frontend Delivery|FD-27]]); "You exhibit" recorded as opening the owner's booth invitations and analytics · the two deviations narrowed to the Floor map tile (F-49), *Copy link*, *Add to calendar* and the recap (F-25) · flagged nothing
- 2026-12-09 · `main` @ `24ebbfd` (social_pin) · s49 shows "See your recap" for a registered event that has ended, and the ⋯ menu's recap row opens s62 for someone registered ([[FD-29 Post-Event Frontend Delivery|FD-29]]); the recap dropped from the "Coming soon" deviation, now the Floor map tile, *Copy link* and *Add to calendar* · flagged nothing
