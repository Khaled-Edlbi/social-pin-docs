---
id: B-38
type: bug
module: dashboard
feature: event-setup
status: done
resolution: fixed
priority: high
effort: S
foundOn: "BI-31 Event Setup & Publishing Backend Integration"
screens: []
depends: []
affects: ["QB-29 Event Setup & Publishing QA Backend"]
related: ["BI-31 Event Setup & Publishing Backend Integration", "BI-32 Tickets & Registration Backend Integration", "BD-46 Event Setup & Publishing Backend Delivery", "BD-47 Tickets & Registration Backend Delivery", "S-120 Event Setup & Publishing Story"]
pending: []
created: 2026-12-30
updated: 2026-12-30
tags: [bug, bug/done, resolution/fixed, module/dashboard, priority/high]
---

# ✅ B-38 · Someone can register while the event is being closed

**Found against:** [[BI-31 Event Setup & Publishing Backend Integration]] · **Feature:** [[F-46 Event Setup & Publishing]] · **Status:** Done · **Priority:** High · **Deadline:** — · **Effort:** S

**Found by:** [[QB-29 Event Setup & Publishing QA Backend]] row B42, on build backend `main` `dd01990` (2026-12-30).

## What

**What happens.** When a person registers at the same moment as the organizer unpublishes the event, both can succeed: the event is a draft again with someone registered. The same for an event being cancelled, or paused or taken down by staff. In the run it happened 4 times of 30 with the two calls simply sent together, and every time with the order forced.

**What should happen.** An event is unpublished only while nobody is registered ([[S-120 Event Setup & Publishing Story|S-120]] S6), so one of the two calls is refused: never a draft with someone registered.

**Where.** `POST /events/:id/registrations`, in `event-registration.service.ts`: the event was read at line 119, before the lock on it was taken at line 148, so the state it was checked against could already be old.

**On which build.** Backend `main` `dd01990`, built on its own, fresh database with the 46 migrations, 2026-12-30.

The fix was the backend's.

## Design

No screen of its own: the app's Register and the organizer's Unpublish and Cancel.

## Impact

- [[QB-29 Event Setup & Publishing QA Backend]]: row B42, re-run
- [[BD-46 Event Setup & Publishing Backend Delivery]], [[BD-47 Tickets & Registration Backend Delivery]]: the fix to record; the contract does not change

## Definition of done

- [x] Registering checks the event's state under the same lock as the change of state
- [x] QB-29 B42 re-run against the fix, on a named build
- [x] `resolution: fixed`, the tag `resolution/fixed`, set by QA after the re-test passes
- [x] `node scripts/build-tree.mjs` run; the generated files committed

## Log

- 2026-12-30 · filed with --scaffold bug, found against BI-31 Event Setup & Publishing Backend Integration
- 2026-12-30 · fixed by the backend, `e864d89` (`BD-47/event/register-under-the-event-lock`), on `main` by `068654e`
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · re-test on backend `main` `068654e`, built alone with a fresh database: passed. QB-29 B42 as expected 60 times of 60 sent together and 20 of 20 with the order forced. Recorded as `done`, `resolution: fixed`.
