---
id: QB-25
type: qa-backend
module: events
feature: post-event
status: draft
scope: feature
screens: [s62, s46]
depends: ["BD-25 Post-Event Backend Delivery", "BI-28 Post-Event Backend Integration", "S-62 Post-Event Story"]
affects: ["S-62 Post-Event Story"]
related: ["FR-25 Post-Event Frontend Requirements", "BI-16 Connections Backend Integration", "QB-12 Rings QA Backend", "QB-15 Connections QA Backend", "D-45 Each attendee owns their own Event Ring", "D-51 A lead is someone who connected or met", "GET /events/:id/summary", "GET /connections/requests", "POST /connections/requests", E_EVENT_01]
pending: []
unmet: []
created: 2026-12-03
updated: 2026-12-03
tags: [qa-backend, qa-backend/draft, module/events, layer/qa]
---

# 🧪 Post-Event · QA Backend

**Feature:** [[F-25 Post-Event]] · **Verifies:** [[BD-25 Post-Event Backend Delivery]] against [[S-62 Post-Event Story]] and [[FR-25 Post-Event Frontend Requirements]], with the shapes and codes of [[BI-28 Post-Event Backend Integration]] · **Verdict:** Draft, not run

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against [[BI-28 Post-Event Backend Integration]] and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** what BD-25 says shipped on backend `main` `b0a41db`: S-62 S1 (the attendee's recap: who may read it, `PENDING` until the event's end, the counts stored on the first open after it), S2 (the event's requests still waiting on me: the request tagged with the event when sent from event mode, the `eventId` filter, the live `pendingRequests`), S5 (the booth team's scans, meetings and leads, D-51), and that no figure names a person.

**Not covered here:**

- **S3, S4 keep, merge or let go:** unchanged by BD-25; [[QB-12 Rings QA Backend]] covers `POST /rings/:id/disposition` and its codes (passing). B27 only checks that the recap survives a disposition.
- **The leads export (CSV):** not built, [[BD-24 Exhibitor Backend Delivery|BD-24]]'s.
- **The rest of `POST /connections/requests` and the incoming list** (keys, notes, again-for, accept, decline): [[QB-15 Connections QA Backend]]; this note checks only what `eventId` adds.
- **What the screen shows** (the tiles, "Your numbers are on their way", hiding the follow-ups at 0, the motion): QA Frontend, blocked until [[FD-29 Post-Event Frontend Delivery]] is done.
- **A summary worked out by a job at the event's end:** this build has none; the first open after the end is the trigger.

## How to run

- **The build:** export the commit alone with `git archive`, install from the lockfile, `pnpm typecheck` and `pnpm test`, start the built API on a free local port (`API_PREFIX=api`). Routes under `/api/v1`, signed in through the real auth routes.
- **The database:** a fresh local PostgreSQL, `prisma migrate deploy` (record the count; `20261203160000_connection_request_event` among them), dropped after the run.
- **The fixture** (written directly where no route makes it): users A, B, F (attendees), C (signed up, not at the event), E (an outsider), T1 and T2 (the owner and an `ACTIVE` team member of company K), U (joined one of K's Rings only, not the team). Event X, `PUBLISHED`, **live now**, with a free level; A, B, F, T1, T2 registered (`REGISTERED`), each with their own live Event Ring; K's stand at X **approved** by the organizer. Event Y, `PUBLISHED`, live, with a free level: A registered, B not. Event Z, a draft. Company J's stand at X **not approved**, with J's owner V registered at X. G registered at X, then cancelled.
- **The end of the event** is simulated by moving X's `endsAt` (and the Event Rings' `expiresAt`) into the past in the database, at the step the rows name.
- **The rows** run in order: later rows build on earlier ones. "In the database" means the `connection_requests` and `event_summaries` rows read directly.

## Expected behaviour

### Who may read the recap (S1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | no token | `GET /events/X/summary` | 401 | ⬜ |
| B2 | E, no registration and no team at X | `GET /events/X/summary` | 404 `E_EVENT_01` | ⬜ |
| B3 | A | `GET /events/<unknown uuid>/summary`, then `GET /events/Z/summary` (the draft) | 404 `E_EVENT_01` each, the same body as B2 | ⬜ |
| B4 | A | `GET /events/not-a-uuid/summary` | 400, validation, no `errorCode` | ⬜ |
| B5 | G, whose registration was cancelled | `GET /events/X/summary` | 404 `E_EVENT_01`, as B2 | ⬜ |

### A request sent from event mode carries the event (S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B6 | A and B both at X (live Event Rings) | A `POST /connections/requests { pinName: B, eventId: X }` | 201; in the database the request has `event_id` X and `source` `EVENT` | ⬜ |
| B7 | F and A both at X | F `POST /connections/requests { pinName: A, eventId: X }` | 201, tagged with X as B6 | ⬜ |
| B8 | C not at X | A `POST /connections/requests { pinName: C, eventId: X }` | 201, **not refused**; in the database `event_id` null and `source` not `EVENT` | ⬜ |
| B9 | B not at Y | A `POST /connections/requests { qrToken: <B's>, eventId: Y }` (A is at Y) | 201 or 200, untagged as B8: the answer says nothing about whether B is at Y | ⬜ |
| B10 | — | A `POST /connections/requests { pinName: B, eventId: "nope" }` | 400, validation | ⬜ |
| B11 | B, before B6, also had a request from C sent without `eventId` | B `GET /connections/requests?direction=incoming&eventId=X` | only A's request (B6); `meta.total: 1`; C's request is not listed | ⬜ |
| B12 | — | B `GET /connections/requests?direction=incoming&eventId=nope` | 400, validation | ⬜ |

### Pending until the event ends (S1, S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B13 | X still live; B6 pending | B `GET /events/X/summary` | 200 `status: "PENDING"`; `newConnections`, `meetingsHeld`, `badgeScansOfMe` `null`; `pendingRequests: 1` (= B11's `meta.total`); `booth: null`; `generatedAt: null`; no `event_summaries` row | ⬜ |
| B14 | X still live | T1 `GET /events/X/summary` | `PENDING`, `booth: { scans: null, meetings: null, leads: null }` | ⬜ |

### Ready after the end, stored on the first open (S1)

Before these rows, during X: B accepts B6; A and B hold a meeting at X marked `COMPLETED`; A has a second meeting at X still `SCHEDULED` whose end is past at the time of B15, one `CANCELLED`, and one where A `DECLINED`; C and T1 scan A's Event Ring badge (record the scan count in the database). For the booth rows, also during X: a visitor opens K's stand (record the stand's `open_count`); B connects with T1 from event mode (tagged, accepted) and also meets T2 at X (completed); F meets T1 at X (completed); T1 and T2 connect with each other from event mode (accepted). Then X's end is moved into the past. F's request (B7) is still pending.

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B15 | the above | A `GET /events/X/summary` | 200 `status: "READY"`; `newConnections: 1` (B); `meetingsHeld: 2` (the completed one and the scheduled one that is over; not the cancelled, not the declined); `badgeScansOfMe` = the recorded scan count; `pendingRequests: 1` (F's); `booth: null`; `generatedAt` set; one `event_summaries` row for (X, A) | ⬜ |
| B16 | B15 | A opens it again | the same figures and the same `generatedAt`; still one row | ⬜ |
| B17 | B15 | A accepts F's request (B7), then `GET /events/X/summary` | `pendingRequests: 0` (live); `newConnections` still 1 (stored at B15) and the same `generatedAt` | ⬜ |
| B18 | B has not opened the recap since the end | two `GET /events/X/summary` for B at the same moment | both 200 `READY` with the same figures and `generatedAt`; exactly one `event_summaries` row for (X, B) | ⬜ |
| B19 | A's figures | B's recap (B18) | `newConnections: 2` (A, T1), `meetingsHeld: 2` (with A, with T2); A's scans never appear in B's `badgeScansOfMe` | ⬜ |

### The booth team (S5 · D-51)

The booth set-up is in the paragraph before B15.

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B20 | the above, after the end | T1 `GET /events/X/summary` | `booth.scans` = K's stand `open_count`; `booth.meetings: 2` (B–T2 and F–T1); `booth.leads: 2` (B, counted once though B both connected and met; F); T1 and T2 never counted as leads | ⬜ |
| B21 | B20 | T2 `GET /events/X/summary` | the same `booth` as T1's | ⬜ |
| B22 | — | A `GET /events/X/summary` | `booth: null` | ⬜ |
| B23 | U only joined one of K's Rings, not registered at X | U `GET /events/X/summary` | 404 `E_EVENT_01`: a customer is not the team | ⬜ |
| B24 | V, J's owner, registered at X; J's stand not approved | V `GET /events/X/summary` | 200 with `booth: null` | ⬜ |

### Counts, never names (S1, S5 · D-45, D-51)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B25 | B15, B20 | the raw bodies of A's and T1's recaps | only the fields of [[BI-28 Post-Event Backend Integration|BI-28]]; no user id, Pin name, display name or Ring id of anyone | ⬜ |
| B26 | B15 | the stored `metrics` of (X, A) | counts only, no user id | ⬜ |
| B27 | B15; A then lets go of the Event Ring (`POST /rings/:id/disposition { disposition: AUTO_DELETE }`) | A `GET /events/X/summary` | still 200 `READY` with the same figures: the recap is read through the registration, not the Event Ring | ⬜ |

## State diagram

```mermaid
stateDiagram-v2
  [*] --> NoAccess: no registration that holds a place, no booth team
  NoAccess --> NoAccess: GET summary · 404 E_EVENT_01
  [*] --> Pending: registered, or on an approved stand's team
  Pending --> Pending: GET summary before endsAt · counts null, pendingRequests live
  Pending --> Ready: first GET summary at or after endsAt · counts worked out and stored
  Ready --> Ready: later GET summary · stored counts, pendingRequests live
```

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| no token | 401 | — | any signed-out call |
| `:id` or `eventId` not a UUID | 400 | — (validation) | any validation 400 |
| an unknown event, a draft, an event I did not register for and have no team at, a cancelled registration, a customer of the exhibitor | 404 | `E_EVENT_01` | each other |
| `eventId` on a request to someone not at the event | — | — | 201 / 200, untagged: never an error |

## Privacy and access checks

- The recap is a set of counts: no body names who scanned me, who I met or who became a lead (B25, B26).
- One 404 for every reason the recap is refused, so it tells nobody whether an event exists or who is registered (B2, B3, B5, B23).
- `eventId` never refuses a request, so a sender learns nothing about whether the other person is at the event (B8, B9).
- The booth team is the company's owner and active team, of an approved stand only (B20–B24).

## Verdict

- Run on: — · build: — · result: **draft, not run**. The first run needs backend `main` `b0a41db` or later, with `20261203160000_connection_request_event` applied to a fresh database.

## Log

- 2026-12-03 · `docs/qa/M-05-events/F-25-post-event/BD-25-qb-draft` · written as a draft, B1–B27, from [[S-62 Post-Event Story]] S1, S2, S5, [[BD-25 Post-Event Backend Delivery]] and [[BI-28 Post-Event Backend Integration]] (backend `main` `b0a41db`); S3, S4 left to [[QB-12 Rings QA Backend]]; not run.
