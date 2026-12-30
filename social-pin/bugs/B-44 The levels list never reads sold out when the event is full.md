---
id: B-44
type: bug
module: dashboard
feature: tickets-registration
status: todo
priority: medium
effort: S
foundOn: "BI-32 Tickets & Registration Backend Integration"
screens: []
depends: []
affects: ["QB-31 Tickets & Registration QA Backend"]
related: ["BI-32 Tickets & Registration Backend Integration", "BD-47 Tickets & Registration Backend Delivery", "S-121 Tickets & Registration Story"]
pending: []
created: 2026-12-30
updated: 2026-12-30
tags: [bug, bug/todo, module/dashboard, priority/medium]
---

# ⬜ B-44 · The levels list never reads sold out when the event is full

**Found against:** [[BI-32 Tickets & Registration Backend Integration]] · **Feature:** [[F-47 Tickets & Registration]] · **Status:** To do · **Priority:** Medium · **Deadline:** — · **Effort:** S

**Found by:** the run of [[QB-31 Tickets & Registration QA Backend]], outside its rows (beside B45), on build backend `main` `dd01990` (2026-12-30).

## What

**What happens.** An event has a total capacity and it is reached. The app shows its tickets as sold out and refuses a registration, but the organizer's list, `GET /organizer/events/:eventId/levels`, still gives `soldOut: false` on every level that has places of its own left. The organizer sees levels on sale that nobody can take.

**What should happen.** "With a total capacity, every level also reads sold out once the event is full" ([[BD-47 Tickets & Registration Backend Delivery|BD-47]] *How it works*); the total capacity comes on top of each level's own ([[S-121 Tickets & Registration Story|S-121]] S10). The exhibitor level is not a ticket and stays as it is, as in the app.

**Where.** `event-ticket.service.ts` line 264: `soldOut` is worked out from the level's own status and capacity only; the app's list also applies the event's (`withinEvent` in `event-levels.ts`).

**On which build.** Backend `main` `dd01990`, built on its own, fresh database with the 46 migrations, 2026-12-30. The code is the same on `main` `666ae57`.

The fix is the backend's: `/backend` sets this bug `in-progress` when it starts and `ready` when the fix is on `main`; QA re-tests it on that build and closes or reopens it. If the list is meant to show each level's own places only, the backend says so in BD-47 and BI-32 instead, and QA closes it `by-design`.

## Design

No screen id: the organizer's Tickets & registration page, "Sold out · {n}".

## Impact

- [[BD-47 Tickets & Registration Backend Delivery]], [[BI-32 Tickets & Registration Backend Integration]]: the fix to record, or the sentence to correct
- [[QB-31 Tickets & Registration QA Backend]]: a row for the organizer's list, `pending` until the re-test

## Definition of done

- [ ] With the event's total capacity reached, the organizer's list and the app's agree on what is sold out, or the notes say why not
- [ ] QB-31 has a row for it, run against the fix on a named build
- [ ] `resolution` and its tag set by QA after the re-test
- [ ] `node scripts/build-tree.mjs` run; the generated files committed

## Log

- 2026-12-30 · filed with --scaffold bug, found against BI-32 Tickets & Registration Backend Integration
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · found by the QB-31 run on backend `main` `dd01990`, outside its rows; confirmed in the code. For `/backend`
