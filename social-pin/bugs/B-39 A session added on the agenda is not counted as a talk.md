---
id: B-39
type: bug
module: dashboard
feature: tickets-registration
status: done
resolution: fixed
priority: high
effort: S
foundOn: "BI-32 Tickets & Registration Backend Integration"
screens: []
depends: []
affects: ["QB-31 Tickets & Registration QA Backend"]
related: ["BI-32 Tickets & Registration Backend Integration", "BD-47 Tickets & Registration Backend Delivery", "S-121 Tickets & Registration Story", "S-120 Event Setup & Publishing Story"]
pending: []
created: 2026-12-30
updated: 2026-12-30
tags: [bug, bug/done, resolution/fixed, module/dashboard, priority/high]
---

# ✅ B-39 · A session added on the agenda is not counted as a talk

**Found against:** [[BI-32 Tickets & Registration Backend Integration]] · **Feature:** [[F-47 Tickets & Registration]] · **Status:** Done · **Priority:** High · **Deadline:** — · **Effort:** S

**Found by:** [[QB-31 Tickets & Registration QA Backend]] row B4, on build backend `main` `dd01990` (2026-12-30).

## What

**What happens.** A session the organizer adds on the agenda never becomes part of "Talks · day N" when a ticket level is made. The parts a level can include have no talks at all for an agenda made in the dashboard, and each session is offered on its own instead.

**What should happen.** The parts are the talks of each day, the exhibitor floor, the workshops, each lounge and each other session ([[BD-47 Tickets & Registration Backend Delivery|BD-47]] *How it works*, [[BI-32 Tickets & Registration Backend Integration|BI-32]] *A part*, [[S-121 Tickets & Registration Story|S-121]] S2).

**Where.** `GET /organizer/events/:eventId/level-parts`: `event-agenda.service.ts` line 107 stores a session with no type of its own (`OTHER`), and `event-parts.ts` line 31 did not count that type as a talk.

**On which build.** Backend `main` `dd01990`, built on its own, fresh database with the 46 migrations, 2026-12-30.

**What the fix means.** Every session added on the agenda now counts as a talk of its day, a dinner or a coffee break too, because the agenda does not ask what kind a session is. Whether it should is the PM's question on S-120 S4, not part of this bug.

The fix was the backend's.

## Design

No screen id: the organizer's **Add level** dialog.

## Impact

- [[QB-31 Tickets & Registration QA Backend]]: row B4, re-run
- [[BD-47 Tickets & Registration Backend Delivery]], [[BI-32 Tickets & Registration Backend Integration]]: to say that a session added on the agenda counts as a talk

## Definition of done

- [x] Sessions added on the agenda are in the talks of their day
- [x] QB-31 B4 re-run against the fix, on a named build
- [x] `resolution: fixed`, the tag `resolution/fixed`, set by QA after the re-test passes
- [x] `node scripts/build-tree.mjs` run; the generated files committed

## Log

- 2026-12-30 · filed with --scaffold bug, found against BI-32 Tickets & Registration Backend Integration
- 2026-12-30 · fixed by the backend, `0605466` (`BD-47/event/organizer-sessions-are-talks`), on `main` by `068654e`
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · re-test on backend `main` `068654e`, built alone with a fresh database: passed. QB-31 B4: two talks on day 1, one on day 2, then the exhibitor floor, the workshops and the lounge. Recorded as `done`, `resolution: fixed`.
- 2026-12-30 · flagged [[BI-32 Tickets & Registration Backend Integration]]: main 068654e: a session added on the agenda counts in TALKS_DAY of its day, whatever it is; the part's description does not say it. For /backend
- 2026-12-30 · flagged [[S-120 Event Setup & Publishing Story]]: S4: every session added on the agenda now counts as a talk of its day in the ticket levels (S-121 S2), a dinner or a break too, because the agenda does not ask what kind it is. Is that right? For /pm
