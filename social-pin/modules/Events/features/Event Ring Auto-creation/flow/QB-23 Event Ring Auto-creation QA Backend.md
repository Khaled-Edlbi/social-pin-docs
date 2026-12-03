---
id: QB-23
type: qa-backend
module: events
feature: event-ring-auto
status: draft
scope: feature
screens: [s52, s16]
depends: ["BD-21 Event Ring Auto-creation Backend Delivery", "BI-25 Event Ring Auto-creation Backend Integration", "S-47 Event Ring Auto-creation Story"]
affects: []
related: ["FR-21 Event Ring Auto-creation Frontend Requirements", "BI-22 Events Before Backend Integration", "BI-08 Rings Backend Integration", "D-45 Each attendee owns their own Event Ring", "D-43 An organizer sees only what the attendee gave at registration", "Ring Access Model", "POST /events/:id/registrations", "GET /events/:id", "GET /rings", "GET /rings/:id", "POST /rings", "GET /views/ring/:ringId", "POST /rings/:id/disposition", "E_RING_02", "E_RING_11", "E_EVENT_01", "E_EVENT_03", "E_EVENT_05"]
pending: ["@khaled: B2–B11, B15's draft half and B16–B19 not run: the local database needs a free level (0.00, buyable, on sale) on a published event, a second published event with a free level, and a DRAFT event; then /qa runs them"]
unmet: []
created: 2026-12-03
updated: 2026-12-03
tags: [qa-backend, qa-backend/draft, module/events, layer/qa]
---

# 🧪 Event Ring Auto-creation · QA Backend

**Feature:** [[F-21 Event Ring Auto-creation]] · **Verifies:** [[BD-21 Event Ring Auto-creation Backend Delivery]] against [[S-47 Event Ring Auto-creation Story]] and [[FR-21 Event Ring Auto-creation Frontend Requirements]], with the shapes and codes of [[BI-25 Event Ring Auto-creation Backend Integration]] and [[BI-22 Events Before Backend Integration]] · **Verdict:** Draft, partly run (5 of 19 rows, all as expected)

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against the Backend Integration and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** what BD-21 says shipped on backend `main` `01de38d` (first run planned on `f8b2e2f`): S-47 S1 (the Ring made in a free RSVP, owned by the attendee, one per registration, never by the app), S2's `eventRingId` (on the registration's answer and on `GET /events/:id`), S6's server side (the organizer and other attendees learn nothing of the Ring), and the Ring routes the Event Ring is read and settled with (S3).

**Not covered here:**

- **The Ring after a paid registration** (S1): not built, BD-21's `pending` ([[BD-27 Payments & Orders Backend Delivery]]). Its rows are added when it ships.
- **The pass** (S5): [[BD-23 Events During Backend Delivery|BD-23]]'s route and QA.
- **S4 event mode:** phone-only, no call; QA Frontend.
- **The registration call's own behaviour** beyond what makes or refuses the Ring (answers, questions, capacity, sold out): Events Before's QA Backend. B13–B15 touch it only to check that no Ring is made.
- **A stand team member's Ring** ([[D-52 Each stand team member gets their own Event Ring and pass|D-52]]): not in the story yet.
- **A failure inside the transaction** (the Ring written, the registration not, or the reverse): no route can provoke it; the backend's specs cover it.

## How to run

- **The build:** export the commit alone with `git archive`, install from the lockfile, `pnpm typecheck` and `pnpm test`, start the built API on `localhost:3115` (`API_PREFIX=api`). Routes under `/api/v1`, signed in through the real auth routes.
- **The database:** a fresh local PostgreSQL, `prisma migrate deploy` (record the count; `20261201130000_event_ring_per_registration` among them), dropped after the run.
- **The fixture** (written directly where no route makes it): users O (organizer), A, C, D, each signed up with a default Ring. Event X, `PUBLISHED`, organizer O, in the future, with a free level (`0.00`, buyable, on sale), a paid level and the exhibitor level (`is_buyable false`). Event Y, `PUBLISHED`, with a free level. Event Z, `DRAFT`. Before B16, D owns a `PERSONAL` Ring named "{Y} Event Ring".
- **The rows** run in order: later rows build on earlier ones. "No new Ring" is checked in the database (count of `rings` for that owner before and after).

## Expected behaviour

### Made in the registration (S1, S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | no token | `POST /events/X/registrations` | 401 | ✅ |
| B2 | A, not registered for X | `POST /events/X/registrations` with X's free level, `Idempotency-Key: K1` | 201, `registrationId` and `eventRingId` both uuids, `eventRingId` not `null` | ⬜ |
| B3 | B2 | A `GET /rings/:eventRingId` | 200, `type: "EVENT"`, `isTemporary: true`, `isDefault: false`, `status: "ACTIVE"`, `name` "{X} Event Ring", `startsAt` = X's start, `expiresAt` = X's end, `memberCount: 0`; in the database the Ring's owner is A and A's `event_participants.event_ring_id` is that id | ⬜ |
| B4 | B2 | A `GET /rings` | the Event Ring is listed, `type: "EVENT"`, temporary; A's default Ring is still the default | ⬜ |
| B5 | B2 | A `GET /events/X` | `myRegistration.eventRingId` = B2's `eventRingId` | ⬜ |

### One registration, one Ring (S1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B6 | B2 | A repeats B2 with the same `Idempotency-Key: K1` | the same `registrationId` and `eventRingId`; A owns exactly one `EVENT` Ring | ⬜ |
| B7 | B2 | A registers X again with a new key, then with no key | 409 `E_EVENT_03` each; still one `EVENT` Ring for A | ⬜ |
| B8 | C, not registered for X | two registrations for X's free level at the same moment, different keys | one 201, one 409 `E_EVENT_03`; C owns exactly one `EVENT` Ring; no `EVENT` Ring in the database that no registration points at | ⬜ |

### The organizer and the others learn nothing (S1, S6 · D-45, D-43)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B9 | B2 | O (X's organizer) `GET /rings/<A's Event Ring>`, then `GET /views/ring/<it>` | 404 `E_RING_02`, then 404; no `ring_members` row for O on A's Ring | ⬜ |
| B10 | B8 | C `GET /rings/<A's Event Ring>` | 404 `E_RING_02` | ⬜ |
| B11 | B8 | O and C `GET /events/X` | the raw body never holds A's Event Ring id; C's `myRegistration.eventRingId` is C's own | ⬜ |

### Never made otherwise (S1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B12 | A | `POST /rings` with `type: "EVENT"` | 400 `E_RING_11`; no new Ring | ✅ |
| B13 | D, not registered for X | registers X's paid level | 400, no code; no registration, no new Ring | ✅ |
| B14 | D | registers X's exhibitor level | 400 `E_EVENT_05`; no registration, no new Ring | ✅ |
| B15 | A | registers Z (draft), then an unknown uuid | 404 `E_EVENT_01` each; no new Ring | 🟡 unknown uuid ✅, draft not run |

### Its name, its end, older registrations (S1, S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B16 | D owns a `PERSONAL` Ring "{Y} Event Ring" | D registers Y's free level | 201; the new Ring's `name` is "{Y} Event Ring (2)"; D's `PERSONAL` Ring keeps its name | ⬜ |
| B17 | A's Event Ring with `starts_at` and `expires_at` set in the past (stands for the event over) | A `GET /views/ring/<it>`, then `GET /rings/<it>` | 404 `E_RING_ACCESS_02`, then 200 | ⬜ |
| B18 | B17 | A `POST /rings/<it>/disposition` with `{ "disposition": "KEEP" }` | 200; the Ring is kept as A's | ⬜ |
| B19 | a registration of C on Y written directly with no Event Ring (stands for one made before the migration) | C `GET /events/Y` | `myRegistration.eventRingId` is `null` | ⬜ |

## State diagram

```mermaid
stateDiagram-v2
  [*] --> NotRegistered
  NotRegistered --> Registered: POST registrations, free level · 201, Ring made in the same transaction
  NotRegistered --> NotRegistered: paid level 400 · exhibitor level 400 E_EVENT_05 · draft or unknown event 404 E_EVENT_01 · no Ring
  Registered --> Registered: same Idempotency-Key · same registrationId and eventRingId
  Registered --> Registered: new key or none · 409 E_EVENT_03 · no second Ring
  Registered --> Ended: the Ring's expiresAt passes
  Ended --> Settled: POST /rings/:id/disposition (keep, merge, let go)
```

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| no token on the registration | 401 | — | any signed-out call |
| registering again without the first key | 409 | `E_EVENT_03` | — |
| the exhibitor level | 400 | `E_EVENT_05` | — |
| a paid level (not on sale yet) | 400 | — | any validation 400 |
| a draft or unknown event | 404 | `E_EVENT_01` | each other: a draft and an unknown event answer alike |
| `POST /rings` with `type: "EVENT"` | 400 | `E_RING_11` | — |
| another person's Event Ring by id (organizer or attendee) | 404 | `E_RING_02` | a Ring that does not exist |
| *View as* an Event Ring whose window is over | 404 | `E_RING_ACCESS_02` | — |

## Privacy and access checks

- The organizer is never a member of the attendee's Ring and reads nothing of it (B9): a 404 indistinguishable from a Ring that does not exist.
- Another attendee gets the same 404 (B10).
- No event read given to someone else carries the attendee's Event Ring id (B11).

## Verdict

- Run on: 2026-12-03 · build: backend `main` `490c16c` (one merge past `f8b2e2f`: the business setup, `21effdb`, which also touches `ring.service.ts`) · result: **partial, no failure** · failing rows: none · story parts unmet: none · bugs: none
- **How it was run:** against the API you started on `localhost:3000` from the backend checkout at `490c16c`, on its local database with the seed (not a fresh one; `typecheck` and `pnpm test` not run for this run). Signed in as the seeded test user Sara with the development `devCode`; every call over HTTP with `curl`.
- **Ran, as expected:** B1 (401), B12 (400 `E_RING_11`, "EVENT rings are created by their own flow, not directly"), B13 (the Standard pass: 400, no code, "levelId is a paid level: it goes through an order, not a free registration"), B14 (the Exhibitor team level: 400 `E_EVENT_05`), B15's unknown event (404 `E_EVENT_01`). After them Sara still had her 3 `PERSONAL` Rings and `myRegistration: null`: none of the refused calls made a Ring or a registration.
- **Not run:** B2–B11 and B16–B18 need a free level, and the seeded TechSummit ’26 has only paid levels and the exhibitor level; B15's draft half needs a `DRAFT` event; B19 needs a registration with no Event Ring, and the seeded Omar is not registered in this database. No route makes any of these and the QA agent can't write to the database from the vault, so they wait for the fixture (`pending`).
- S-47 is not ready to fulfil: 14 rows are not run.

## Log

- 2026-12-03 · `docs/qa/M-05-events/F-21-event-ring-auto/BD-21-qb-draft` · written as a draft, B1–B19, from [[S-47 Event Ring Auto-creation Story]], [[BD-21 Event Ring Auto-creation Backend Delivery]], [[BI-25 Event Ring Auto-creation Backend Integration]] and [[BI-22 Events Before Backend Integration]]; not run
- 2026-12-03 · `docs/qa/M-05-events/F-21-event-ring-auto/QB-23-first-run` · first run, partial, on backend `main` `490c16c` against the local API and its seeded database: B1, B12, B13, B14 and B15's unknown event as expected; B2–B11, B15's draft half and B16–B19 not run (no free level, no draft event, no registration without a Ring in the seed). Stays `draft`; no bug, nothing unmet
