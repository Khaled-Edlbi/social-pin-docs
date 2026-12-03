---
id: B-33
type: bug
module: events
feature: post-event
status: ready
priority: high
effort: S
foundOn: "BI-28 Post-Event Backend Integration"
screens: [s62, s46]
depends: []
affects: ["QB-25 Post-Event QA Backend", "QB-15 Connections QA Backend"]
related: ["BI-28 Post-Event Backend Integration", "BI-16 Connections Backend Integration", "BD-25 Post-Event Backend Delivery", "S-62 Post-Event Story", "POST /connections/requests", "GET /events/:id/summary"]
pending: []
created: 2026-12-03
updated: 2026-12-03
tags: [bug, bug/ready, module/events, priority/high]
---

# 📨 B-33 · A request is tagged with the event when the other person is not at it

> ⚠ Affected by [[BD-25 Post-Event Backend Delivery]] (2026-12-03): fixed, ready for re-test on backend local `main` `60a52c3` (not pushed): the tag now needs the person asked at the event; the sender always sees how they addressed the request, never `EVENT` (the person asked sees `EVENT`); `eventId` on `GET /connections/requests` is incoming only, a 400 with `sent`. Re-run QB-25 B8, B9 and QB-15 B107; the migration `20261203190000_connection_request_event_any_source` must be applied.

**Found against:** [[BI-28 Post-Event Backend Integration]] · **Feature:** [[F-25 Post-Event]] · **Status:** Ready · **Priority:** High · **Deadline:** — · **Effort:** S

**Found by:** [[QB-25 Post-Event QA Backend]] row B8, and [[QB-15 Connections QA Backend]] row B107, on build backend `main` `b0a41db` (2026-12-03).

## What

**What happens.** `POST /connections/requests` with `eventId` tags the request with the event (`event_id` set, `source: EVENT`) whenever the sender is at the event and **anyone else** is at it too, even when the person asked is not there. In the run, A (at X) asked C (no registration anywhere) with `eventId: X`: 201, the row has `event_id` X and `source` `EVENT`, and the answer says `source: "EVENT"`. The same for Sara asking Dana (QB-15 B107). Once accepted, such a request counts in the sender's `newConnections` and in a booth team's `leads`, and before that it shows in the target's event follow-ups.

**What should happen.** The request is tagged only while **both** people are at the event ([[BI-28 Post-Event Backend Integration|BI-28]] *Shapes that matter*, [[BI-16 Connections Backend Integration|BI-16]], [[BD-25 Post-Event Backend Delivery|BD-25]] *How it works*); otherwise it is sent untagged and never refused (QB-25 B8, QB-15 B107).

**Where.** `POST /connections/requests`; `RingAccessService.areAtEventTogether` (`src/modules/ring-access/ring-access.service.ts`, line 2117 on `b0a41db`): the filter `{ id: otherUserId, ...this.eventPeopleShownFilter(eventId, viewerUserId, now) }` is overwritten by the spread's own `id: { not: viewerUserId }`, so the count asks "is anyone other than me at the event", not "is this person". A probe in the run agrees: A asking E with `eventId: Y`, where nobody else is at Y, came back untagged.

**On which build.** Backend `main` `b0a41db`, built on its own, fresh database with the 24 migrations, 2026-12-03.

**For the fix to decide (not a QA call).** The sender's answer and their Sent list carry `source`. Once the bug is fixed, an untagged request answers `PIN_NAME` or `SCAN` where a tagged one answers `EVENT`, so the sender learns whether the other person is at the event, which BI-28 and QB-25 B8, B9 and QB-15 B107 say they must not. Today the bug hides it. The fix should also say what `source` the sender sees (for example, the same answer either way); if it changes the contract, BI-16 and BI-28 follow.

The fix is the backend's: `/backend` sets this bug `in-progress` when it starts and `ready` when the fix is on `main`; QA re-runs QB-25 B8, B9 and QB-15 B107 on that build and closes or reopens it.

## Design

- [[Screen Index#s62|s62]] the recap's numbers · [[Screen Index#s46|s46]] the follow-ups

## Impact

- [[BI-28 Post-Event Backend Integration]], [[BI-16 Connections Backend Integration]]: the contract the fix must meet (and update if `source` changes)
- [[BD-25 Post-Event Backend Delivery]]: the fix recorded in its `## Log`
- [[QB-25 Post-Event QA Backend]], [[QB-15 Connections QA Backend]]: the rows to re-run

## Definition of done

- [ ] A request to someone not at the event is sent untagged (`event_id` null), and its answer does not tell the sender whether they are at the event
- [ ] QB-25 B8 and B9 and QB-15 B107 re-run against the fix, on a named build
- [ ] `resolution: fixed`, the tag `resolution/fixed`, set by QA after the re-test passes
- [ ] `node scripts/build-tree.mjs` run; the generated files committed

## Log

- 2026-12-03 · filed with --scaffold bug, found against BI-28 Post-Event Backend Integration
- 2026-12-03 · `tickets/qa/M-05-events/F-25-post-event/B-33-filed` · found by the run of QB-25 and QB-15's B106–B110 on backend `main` `b0a41db`: B8 and B107 tagged a request to someone not at the event; cause in `areAtEventTogether` (the spread overwrites `id`); the `source` leak named for the fix to decide. For `/backend`.
