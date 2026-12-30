---
id: B-41
type: bug
module: dashboard
feature: organizer-account
status: done
resolution: fixed
priority: medium
effort: S
foundOn: "BI-29 Organizer Account & Team Backend Integration"
screens: []
depends: []
affects: ["QB-28 Organizer Account & Team QA Backend"]
related: ["BI-29 Organizer Account & Team Backend Integration", "BD-45 Organizer Account & Team Backend Delivery", "S-119 Organizer Account & Team Story"]
pending: []
created: 2026-12-30
updated: 2026-12-30
tags: [bug, bug/done, resolution/fixed, module/dashboard, priority/medium]
---

# ✅ B-41 · Two removals of one team member at once answer 500

**Found against:** [[BI-29 Organizer Account & Team Backend Integration]] · **Feature:** [[F-45 Organizer Account & Team]] · **Status:** Done · **Priority:** Medium · **Deadline:** — · **Effort:** S

**Found by:** [[QB-28 Organizer Account & Team QA Backend]] row B42, on build backend `main` `dd01990` (2026-12-30).

## What

**What happens.** The same person taken off the events team twice at the same moment answers 200 and 500. A change of role sent at the same moment as the removal can answer 500 the same way. The data is right: the person is off the team.

**What should happen.** The second call is told the person is not on the team, `E_EVENTS_TEAM_03` ([[BI-29 Organizer Account & Team Backend Integration|BI-29]]), as when the two are sent one after the other.

**Where.** The events team's remove and change of role: `events-team.service.ts` lines 205 and 186. The row was gone when the second write reached it, and that was not turned into the error of the contract.

**On which build.** Backend `main` `dd01990`, built on its own, fresh database with the 46 migrations, 2026-12-30.

The fix was the backend's.

## Design

No screen id: the organizer's Team page.

## Impact

- [[QB-28 Organizer Account & Team QA Backend]]: row B42, re-run
- [[BD-45 Organizer Account & Team Backend Delivery]]: the fix to record; the contract does not change

## Definition of done

- [x] Of two removals at once, the second answers the error of the contract
- [x] QB-28 B42 re-run against the fix, on a named build
- [x] `resolution: fixed`, the tag `resolution/fixed`, set by QA after the re-test passes
- [x] `node scripts/build-tree.mjs` run; the generated files committed

## Log

- 2026-12-30 · filed with --scaffold bug, found against BI-29 Organizer Account & Team Backend Integration
- 2026-12-30 · fixed by the backend, `ec5de2c` (`BD-45/business/parallel-team-removal`), on `main` by `068654e`
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · re-test on backend `main` `068654e`, built alone with a fresh database: passed. QB-28 B42 as expected 20 times of 20. Recorded as `done`, `resolution: fixed`.
