---
id: QB-22
type: qa-backend
module: events
feature: events-before
status: passing
scope: feature
screens: [s48, s49, s50, s51, s52]
depends: ["BD-22 Events Before Backend Delivery", "BI-22 Events Before Backend Integration", "S-49 Events Before Story"]
affects: ["S-49 Events Before Story"]
related: ["FR-22 Events Before Frontend Requirements", "BD-21 Event Ring Auto-creation Backend Delivery", "BI-25 Event Ring Auto-creation Backend Integration", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "Ring Access Model", "GET /events", "GET /events/:id", "GET /events/:id/levels", "GET /events/:id/questions", "POST /events/:id/registrations", "E_EVENT_01", "E_EVENT_02", "E_EVENT_03", "E_EVENT_05"]
pending: []
unmet: []
created: 2026-12-03
updated: 2026-12-03
tags: [qa-backend, qa-backend/passing, module/events, layer/qa]
---

# 🧪 Events Before · QA Backend

> ⚠ Affected by [[BD-53 Event Settings & Templates Backend Delivery]] (2026-12-30): main ca2d955: an event's settings switch its parts on and off (access, levels, speakers, stands, door, badge), which this run predates; no row covers a part that is off. For /qa

**Feature:** [[F-22 Events Before]] · **Verifies:** [[BD-22 Events Before Backend Delivery]] against [[S-49 Events Before Story]] and [[FR-22 Events Before Frontend Requirements]], with the shapes, errors and rules of [[BI-22 Events Before Backend Integration]] · **Verdict:** Passing on backend `main` `f8b2e2f`, 2026-12-03: B1–B37, all as expected

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against the Backend Integration and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** the five routes of BI-22 and what BD-22 says they decide, across S-49 S1, S2, S3, S5, S6 and S8:
- the Events tab: which events are listed, in what order, the card's fields, the filters, paging, *My events* and past events, contacts going;
- the event landing: the schedule by day in the event's timezone, speakers, rooms, passes, counts, lounges, `myRegistration`, `onSale`, `allSoldOut`, and the one 404 for an event that is not published;
- the levels: order, pills, places left, sold out, the exhibitor level not buyable, sessions sold on their own;
- the organizer's questions and what they pre-fill from;
- the free RSVP: what it writes, the attendee's own Event Ring (D-45), idempotency, every refusal.

**Not covered:**
- **S4 · booking for my team** and **S7 · pay**: not built. They are on BD-22's `pending`; their rows are written when they ship. The story cannot be fulfilled until then.
- **S8's badge number:** always `null` on this build (BD-22's `pending`). B14 and B33 check that it is `null`.
- **`onSale: false`** in a production build: the run is `NODE_ENV=development`, so every level is on sale (B16, B18). Not checked with `NODE_ENV=production`.
- **The cover as a signed link** (D-16): no event in the fixture has a cover; B3 checks `coverUrl: null` only.
- **The organizer's view of a registration** (D-43): no route reads it yet. B28 checks that the answers are stored as sent and B30 that the organizer has no path to the attendee's Ring.
- **A paid registration's Event Ring:** no payment route exists ([[BD-21 Event Ring Auto-creation Backend Delivery|BD-21]]'s `pending`).
- **Two registrations racing for the last place:** cannot be timed over sequential HTTP. B35 checks a full level refuses the next one.
- **The screens:** BI-22's *Checklist* is the client's, for the Events Before QA Frontend note.

**How the run was made:** over HTTP against backend `main` `f8b2e2f` (pushed; the merge of `BD-23/events/event-mode-hub`, which carries F-22's two slices, `a186503` and `01de38d`), 2026-12-03.
- **The build:** exported alone with `git archive`, installed from the lockfile, built and started on `localhost:3115` (`NODE_ENV=development`, `API_PREFIX=api`). `pnpm typecheck` was clean and `pnpm test` gave 72 suites, 1,704 tests passing.
- **The database:** `social_pin_qa_f22b` on the local PostgreSQL, created fresh, 21 migrations applied with `prisma migrate deploy`, seeded with `prisma/seed.ts` (the demo users and the demo event `techsummit-26`). An earlier attempt on `social_pin_qa_f22` stopped partway on a fault in the run's own script, not in the build; that database was left aside and not reused.
- **The people:** Sara, Omar and the organizer GulfExpo from the seed, signed in through the OTP flow; Lea, Max and Ned signed up through it.
- **Writes to the database** (12): the four events no route makes yet ([[F-46 Event Setup & Publishing]] and [[F-47 Tickets & Registration]] are not built), each with one free level named *RSVP*: *Beirut Founders Meetup* (`PUBLISHED`, `MEETUP`, in 20 days, 2 places) with three questions (a required `TEXT` pre-filled from `COMPANY`, an optional `CHOICE` *Meet* / *Learn*, an optional `MULTI_CHOICE` *AI* / *Cloud* / *Payments*); *Draft Expo* (`DRAFT`); *Cancelled Workshop* (`CANCELLED`); *Last Year Summit* (`PUBLISHED`, ended 39 days ago); and Omar's registration for *Last Year Summit* (no route registers for a past event).
- **Reads from the database** (12): the migrations table (B1), the registration, answer, Ring, membership and order rows after a registration (B22, B23, B28, B29, B31, B36).
- **One run:** B1–B37 ran once, in order, 80 HTTP calls; no row was re-run.
- **One expectation corrected before it was recorded:** B7's `from` filter was first expected to keep TechSummit for an instant 15 days ahead. TechSummit ends on its second day, 13 days ahead, so "still running at or after" rightly leaves it out. The row below states the corrected expectation; the API was not changed and the row was not re-run.

**The fixture**

| Who | Is |
|---|---|
| Sara | seeded; connected with Omar |
| Omar | seeded; holds a **Standard pass** for TechSummit (seeded, no Event Ring); registered for *Last Year Summit* (written) |
| GulfExpo | seeded; organizer of every event |
| Lea, Max | signed up; register for the meetup in the run |
| Ned | signed up; no connections; part of nothing |

| Event | Is |
|---|---|
| TechSummit ’26 | seeded: `PUBLISHED`, `CONFERENCE`, topics *AI, cloud, payments*, Seaside Arena, Beirut, `Asia/Beirut`, 12 days ahead for two days; Standard pass $120 (was $150, early bird), Pro pass $260 (popular), Exhibitor team $900 (not buyable); two sessions sold on their own ($40, $75), a lounge, five questions |
| Beirut Founders Meetup | written: free, 2 places, three questions |
| Draft Expo, Cancelled Workshop | written: not published |
| Last Year Summit | written: published, ended |

## Expected behaviour

Rows run in order: later rows build on earlier ones.

### The build (B1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | an empty database | `prisma migrate deploy`, the seed, start | 21 migrations applied; the app starts and answers the events routes | ✅ |

### The Events tab (S1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B2 | the fixture | Sara `GET /events` | 200; TechSummit, then the meetup (soonest first); never the draft, the cancelled or the ended event; `meta.total: 2` | ✅ |
| B3 | TechSummit's card | read on B2 | exactly `id`, `name`, `coverUrl`, `startsAt`, `endsAt`, `timezone`, `venueName`, `city`, `category`, `topics`, `fromPrice`, `currency`, `myLevel`, `isPast`, `contactsGoing`; `fromPrice: "120.00"`, `currency: "USD"`, `CONFERENCE`, topics *AI, cloud, payments*, `Seaside Arena`, `Beirut`, `Asia/Beirut`, `coverUrl: null`, `myLevel: null`, `isPast: false` | ✅ |
| B4 | Sara is connected with Omar, who is registered | read on B2 | `contactsGoing: { count: 1, faces: [Omar's card] }`; the face carries `displayName`, `pinName`, `avatarUrl` and no user id | ✅ |
| B5 | Ned has no connections | Ned `GET /events` | `contactsGoing: null` on every card | ✅ |
| B6 | the meetup's only level is free | read on B2 | `fromPrice: null`, `currency: "USD"` | ✅ |
| B7 | the fixture | Sara with `q=beirut` · `q=payments` · `category=MEETUP` · `city=BEIRUT` · `maxPrice=0` · `maxPrice=150` · `maxPrice=100` · `to=` 15 days ahead · `from=` 15 days ahead | both · TechSummit (a topic) · the meetup · both (case ignored) · the meetup · both · the meetup · TechSummit · the meetup (TechSummit has ended by then) | ✅ |
| B8 | the fixture | Sara `GET /events?view=&q=&category=&city=&from=&to=&maxPrice=` | 200, the same as no filter: `meta.total: 2` | ✅ |
| B9 | the fixture | `limit=1`; `limit=1&skip=1`; then `limit=51`, `view=foo`, `category=FOO`, `maxPrice=-1`, `from=notadate` | one row with `meta.total: 2`; the meetup; each of the five 400, with no code | ✅ |
| B10 | Omar holds a Standard pass | Omar `GET /events?view=mine` | TechSummit first, `myLevel: "Standard pass"`, `isPast: false` | ✅ |
| B11 | Ned is registered for nothing | Ned `GET /events?view=mine` | 200, `data: []`, `meta.total: 0` | ✅ |
| B12 | Omar is also registered for *Last Year Summit* | read on B10; Omar `GET /events` | *Last Year Summit* last on *mine*, `isPast: true`, `myLevel: "RSVP"`, `meta.total: 2`; never on Discover | ✅ |

### The event landing (S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B13 | TechSummit | Sara `GET /events/:id` | 200; two schedule days whose `date` is the calendar day in Beirut (3 sessions, then 2); the keynote with its speaker *Lina Haddad* and room *Main hall*, on every pass (`onEveryPass: true`); the workshop with `price: "40.00"`, `currency: "USD"`, passes Pro and Exhibitor; `counts: { booths: 0, sessions: 5, lounges: 1 }`; one lounge, *Founders lounge*; `myRegistration: null`, `onSale: true`, `allSoldOut: false`, `amExhibitor: false`, `fromPrice: "120.00"` | ✅ |
| B14 | Omar's seeded registration | Omar `GET /events/:id` | `myRegistration: { levelId: Standard's, level: "Standard pass", badgeNumber: null, eventRingId: null }` (seeded before the Event Ring existed: no backfill) | ✅ |
| B15 | the draft, the cancelled event, an unknown id; a malformed id; the ended event | Sara `GET /events/:id` | 404 `E_EVENT_01` for each of the three; 400 for the malformed id; the ended published event 200 with `isPast: true` | ✅ |

### Levels and sessions (S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B16 | TechSummit | Sara `GET /events/:id/levels` | levels cheapest first: Standard `"120.00"`, `wasPrice: "150.00"`, pill `EARLY_BIRD` with its `endsAt`, 399 places left (Omar holds one), `buyable`, `onSale`, `taxIncluded`; Pro `"260.00"`, pill `POPULAR` with `endsAt: null`, 120 left; Exhibitor team `"900.00"`, `buyable: false`, 40 left; none `soldOut`; a level carries `id`, `name`, `description`, `includes`, `price`, `wasPrice`, `currency`, `taxIncluded`, `pill`, `capacityLeft`, `soldOut`, `buyable`, `onSale`, `features` and nothing else | ✅ |
| B17 | read on B16 | `sessions` | the two sessions sold on their own: the workshop `"40.00"`, included in Pro and Exhibitor team, not in Standard; the roundtable `"75.00"` | ✅ |
| B18 | the meetup | Sara `GET /events/:id/levels` | its level `"0.00"`, `onSale: true`, 2 left, `pill: null`, `wasPrice: null` | ✅ |
| B19 | the draft | `GET /events/:id/levels` | 404 `E_EVENT_01` | ✅ |

### The organizer's questions (S5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B20 | TechSummit | Sara `GET /events/:id/questions` | 5 in order, `meta.total: 5`; `prefillFrom` `COMPANY`, `ROLE`, `HEADLINE`, `null`, `null` (the interests question never pre-fills); the first two required; kinds `TEXT` ×3, `CHOICE`, `MULTI_CHOICE`; each row exactly `id`, `kind`, `options`, `prefillFrom`, `required`, `text` | ✅ |
| B21 | the draft | `GET /events/:id/questions` | 404 `E_EVENT_01` | ✅ |

### The free RSVP (S6, S8)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B22 | the meetup, both places free | Ned `POST /events/:id/registrations` with: the required question missing · a choice not among the options · two values on a `CHOICE` · TechSummit's question · the same question twice · the draft's level · an `Idempotency-Key` of 256 characters · no `levelId` | each 400 with no code; no registration written | ✅ |
| B23 | TechSummit's Standard pass is paid | Ned registers with it | 400 with no code, "levelId is a paid level: it goes through an order, not a free registration"; nothing written | ✅ |
| B24 | the Exhibitor team level | Ned registers with it | 400 `E_EVENT_05` | ✅ |
| B25 | the draft, the ended event, the cancelled event, each with a free level | Ned registers | 404 `E_EVENT_01` for each | ✅ |
| B26 | no token | `POST /events/:id/registrations`; `GET /events` | 401 for both. The body is Nest's plain 401 with no `errorCode` (see *Verdict*) | ✅ |
| B27 | the meetup | Lea registers with the three answers and a fresh `Idempotency-Key` | 201, exactly `{ registrationId, eventRingId }`, `eventRingId` not null | ✅ |
| B28 | read on B27 | the database | Lea's registration on the *RSVP* level, pointing at that Ring, with the key stored; the answers exactly as sent (*Cedar Pay*, *Learn*, *AI* + *Payments*); no order for the meetup | ✅ |
| B29 | read on B27 | the Ring | `EVENT`, owned by Lea, temporary, not the default, named "Beirut Founders Meetup Event Ring", `startsAt` and `expiresAt` the event's own; no membership row | ✅ |
| B30 | Lea's Event Ring | Lea `GET /rings/:id`; GulfExpo `GET /rings/:id` and `GET /views/ring/:id` | Lea 200 (`type: EVENT`); the organizer 404 `E_RING_02` and 404 `E_RING_ACCESS_02`: no path to it (D-45, D-43) | ✅ |
| B31 | read on B27 | Lea sends the same request with the same key | 201 with the same body; still one registration and one Event Ring of Lea's | ✅ |
| B32 | read on B27 | Lea again with no key; with another key | 409 `E_EVENT_03` both | ✅ |
| B33 | Lea is registered | Lea `GET /events/:id`; `GET /events?view=mine` | `myRegistration: { level: "RSVP", badgeNumber: null, eventRingId: B27's }`; the meetup on *mine* with `myLevel: "RSVP"` | ✅ |
| B34 | one place left | Max registers with the required answer and an optional one sent as `values: []` | 201 with an Event Ring | ✅ |
| B35 | no place left | Ned registers; then `GET /events/:id/levels` and `GET /events/:id` | 409 `E_EVENT_02`; the level `soldOut: true`, `capacityLeft: 0`; `allSoldOut: true` | ✅ |
| B36 | read on B34 | the database | Max has one stored answer: the empty one is not stored | ✅ |

### Contacts going after a block (S1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B37 | Omar blocks Sara (`POST /blocks`) | Sara `GET /events` | TechSummit's `contactsGoing: null`: a blocked connection is not counted | ✅ |

## State diagram

```mermaid
stateDiagram-v2
  [*] --> NotRegistered
  NotRegistered --> Registered: POST registrations (free level, places left) / 201, Event Ring made
  NotRegistered --> NotRegistered: 400 validation, paid level, E_EVENT_05 · 404 E_EVENT_01 · 409 E_EVENT_02
  Registered --> Registered: same Idempotency-Key / 201 same body
  Registered --> Registered: another attempt / 409 E_EVENT_03
```

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| no such event, a draft, cancelled, archived or deleted (every events route) | 404 | `E_EVENT_01` | each other |
| a registration for an event that has ended | 404 | `E_EVENT_01` | an unknown event |
| the level has no place left | 409 | `E_EVENT_02` | — |
| already registered, no matching key | 409 | `E_EVENT_03` | — |
| the exhibitor level | 400 | `E_EVENT_05` | — |
| a paid level on the RSVP route | 400 | — | a validation error |
| a bad answer, a missing required answer, a level of another event, a key over 255 characters, no `levelId` | 400 | — | — |
| a bad filter or `limit` above 50 on `GET /events` | 400 | — | — |
| a malformed event id | 400 | — | — |
| no token or a bad one | 401 | — (no code on the body) | — |

## Privacy and access checks

- Contacts going counts only my connections, and drops a blocked one (B4, B5, B37); a face carries no user id (B4).
- An event that is not published answers exactly as one that does not exist (B15, B19, B21, B25).
- The organizer has no path to the attendee's Event Ring: it is owned by the attendee and has no membership (B29, B30).
- The answers are stored as sent; nothing is added from the Pin or interests (B28, B36). The interests question never pre-fills (B20).

## Verdict

- **Run on:** 2026-12-03 · **build:** backend `main` `f8b2e2f` (`typecheck` clean, `pnpm test` 72 suites, 1,704/1,704) · **result:** **passing**, B1–B37 as expected, in one run · **failing rows:** none · **story parts unmet:** none on this build's scope (S4, S7 and the badge number are not built: BD-22's `pending`) · **bugs:** none.
- **Differs from BI-22, flagged for `/backend`:** BI-22's *Errors to handle* gives 401 `E_AUTH_04` for every route. On this build a missing or bad access token gets Nest's plain 401 (`statusCode`, `message: "Unauthorized"`, `error`, `path`, `timestamp`) with no `errorCode`; `E_AUTH_04` is the refresh token's code (`POST /auth/refresh`). The client should treat a bare 401 as "refresh, then sign in again". FR-22 has the same line (the frontend's).
- **For the PM:** S-49 is **not** ready to fulfil: S4 and S7 are not built, and the Events Before QA Frontend has not run.

## Log

- 2026-12-03 · `docs/qa/M-05-events/F-22-events-before/BI-22-qb-first-run` · written (B1–B37) and run on backend `main` `f8b2e2f`: passing, no bug, nothing unmet. S4, S7 and the badge number not covered (not built). Flagged [[BI-22 Events Before Backend Integration]] (the 401 carries no `errorCode`)
- 2026-12-03 · flagged [[BI-22 Events Before Backend Integration]]: QB-22 ran on backend main f8b2e2f: B1-B37 passing, no bug, nothing unmet. One line differs: Errors to handle gives 401 E_AUTH_04 for every route, but a missing or bad access token gets Nest's plain 401 with no errorCode (E_AUTH_04 is the refresh token's code). For /backend
- 2026-12-03 · flagged [[BD-22 Events Before Backend Delivery]]: QB-22 Events Before QA Backend written and passing on backend main f8b2e2f (B1-B37, one run, no bug, nothing unmet). Not covered, not built: S4, S7, the badge number. For /backend
