---
id: QB-31
type: qa-backend
module: dashboard
feature: tickets-registration
status: failing
scope: feature
screens: []
depends: ["BD-47 Tickets & Registration Backend Delivery", "BI-32 Tickets & Registration Backend Integration", "S-121 Tickets & Registration Story"]
affects: ["S-121 Tickets & Registration Story"]
related: ["FR-47 Tickets & Registration Frontend Requirements", "D-69 One registration form for every event", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-43 An organizer sees only what the attendee gave at registration", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "D-71 Event messages go by email only", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "GET /organizer/payments", "GET /organizer/events/:eventId/levels", "GET /organizer/events/:eventId/level-parts", "POST /organizer/events/:eventId/levels", "GET /organizer/events/:eventId/registration-settings", "PATCH /organizer/events/:eventId/registration-settings", "GET /organizer/events/:eventId/orders", "GET /organizer/events/:eventId/orders/summary", "GET /organizer/events/:eventId/orders/:orderId", "POST /events/:eventId/orders/:orderId/refund", "POST /organizer/events/:eventId/cancel", "GET /events/registration-form", "GET /events/:id", "GET /events/:id/levels", "POST /events/:id/registrations", "GET /events/:id/registrations/mine/form", "PATCH /events/:id/registrations/mine/form", "GET /payments/availability", "POST /orders", "POST /orders/:id/simulated-payment", "GET /orders", "GET /orders/:id", "E_EVENT_01", "E_EVENT_02", "E_EVENT_03", "E_EVENT_04", "E_EVENT_05", "E_ORDER_01", "E_ORDER_02", "E_ORDER_04", "E_LICENCE_06"]
pending: ["[[B-44 The levels list never reads sold out when the event is full]]: fix, then re-test on a named build"]
unmet: ["[[BD-47 Tickets & Registration Backend Delivery]]: S1 · each level has its own sale window; it has none (B11)", "[[BD-47 Tickets & Registration Backend Delivery]]: S1 · a level given by the team only; it cannot be made (B12)", "[[BD-47 Tickets & Registration Backend Delivery]]: S3 · Smart Match uses the industry and the goals given; its list is always empty (B24)", "[[BD-47 Tickets & Registration Backend Delivery]]: S6 · a team seat waits, is accepted, is freed and is released; no route invites or releases (B42)", "[[BD-47 Tickets & Registration Backend Delivery]]: S10 · the event reads full at the licence's attendee limit; it still reads open (B47)", "[[BD-47 Tickets & Registration Backend Delivery]]: S16 · everyone registered is told of the cancellation by email and in the app; nobody is (B50)"]
created: 2026-12-30
updated: 2026-12-30
tags: [qa-backend, qa-backend/failing, module/dashboard, layer/qa]
---

# 🧪 Tickets & Registration · QA Backend

**Feature:** [[F-47 Tickets & Registration]] · **Verifies:** [[BD-47 Tickets & Registration Backend Delivery]] against [[S-121 Tickets & Registration Story]] and [[FR-47 Tickets & Registration Frontend Requirements]], with the shapes and codes of [[BI-32 Tickets & Registration Backend Integration]] · **Verdict:** Failing on backend `main` `dd01990` (2026-12-30): 6 story parts unmet, B-44 open; B-39 is fixed and B4 passes on `068654e`

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against [[BI-32 Tickets & Registration Backend Integration]] and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** [[S-121 Tickets & Registration Story|S-121]] S1 to S6, S10, S12 and S16: the levels, the fixed form, the simulated checkout, the orders, team bookings, the refund, the window and the limits, editing answers, and Cancel the event.

**Recorded only**, without a verdict on the story, because an answer is still open:

- **Tickets on a new event** (B1): [[S-126 Event Settings & Templates Story|S-126]] says both on (S4) and off at Free RSVP (S2), and the PM has not answered.
- **Cancel with nobody registered, or once the event has started** (B48): S16 says when it is *offered*, [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] asks the server to refuse, and the server accepts. Flagged on S-121 for the PM.

**Not covered here:**

- **S7 to S9, S11, S13 to S15, S17, S18:** later.
- **The words on the screens**, the notice's text and the form's preview: QA Frontend.
- **The team correcting an attendee's answers** (S12) and **what a refund does to the Event Ring and who it tells** ([[D-54 The organizer refunds in full until the event starts|D-54]]): [[F-48 Attendees]]. No integration note gives the first call yet.
- **The owner's warnings at 80% and 100%** (S10): [[QB-27 Licences QA Backend]].
- **What each access answer lets in, and events staff paused or took down:** [[F-52 Event Settings & Templates]] and [[F-46 Event Setup & Publishing]].
- **A real payment or refund:** every order is simulated ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]).

## How to run

- **The build:** the commit alone, installed from the lockfile, type check and unit tests first, then the built API on a free local port. Routes under `/api/v1`. B15 needs a second instance of the same build, started as production, on the same database.
- **The database:** a fresh local PostgreSQL with PostGIS, every migration applied, dropped after the run.
- **People:** SA a super admin. Company K, active, verified, with a live licence for at least five events: owner O, ST staff of the events team, DS a door scanner, M a member outside the events team. X a stranger. Attendees and buyers A1 to A9 and two more for B46, each with a Pin card.
- **Events of K:** C, a conference of two days that starts in ten days, with talks on both days, a workshop, a lounge and its stands switched on; F, a Free RSVP event with no levels; Z, a paid event to cancel; S, a paid event with one paid order, for B40 and B48; V, for B48.
- **Written in the database**, where no route sets it: the workshop and the lounge session, the level of kind `EXHIBITOR` (B21), an early bird's end and a cut-off in the past, S's start in the past, C's dates for B24 only.
- **The licence's last place** (B46): SA sets the attendee limit. A5's two seats with nobody on them count when a registration is refused, but not in `usage.attendees.used`.
- **Every payment** is `POST /orders/:id/simulated-payment`; never a real provider.
- "At the same moment" means two calls sent together, not one after the other.
- Rows run in order; later rows build on earlier ones.

## Expected behaviour

### Ticket levels (S1, S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | C just created, no setting changed | O `GET /organizer/events/C/levels` | recorded only: 404 `E_EVENT_MODULE_01` with `module` `TICKETS` in this build (see *Scope*) | recorded |
| B2 | C's access set to `PAID_TICKETS` | O, ST, DS, M, X, then nobody signed in, `GET …/levels`; O on an unknown event | O and ST 200, `levels` empty, `readOnly` false; DS, M and X 403 `E_EVENT_MANAGE_01`; signed out 401; unknown 404 `E_EVENT_01` | ✅ |
| B3 | B2 | DS, then X: `level-parts`, add a level, read and save `registration-settings`, `orders`, `orders/summary` | 403 `E_EVENT_MANAGE_01` each; nothing is written | ✅ |
| B4 | C with its programme | ST `GET …/level-parts` | one `TALKS_DAY` part per day with its `day` and number of `sessions`, then `EXHIBITOR_FLOOR`, `WORKSHOPS` and the `LOUNGE`, each with a `key` and a `label` | ✅ on `068654e` (failed on `dd01990`: [[B-39 A session added on the agenda is not counted as a talk\|B-39]], fixed) |
| B5 | B4 | O adds "Delegate": `PAID`, `"160.00"`, `USD`, capacity 300, early bird `"120.00"` ending in five days, two part keys, label `POPULAR` | 201 with the level: `price` `"160.00"`, `earlyBirdActive` true, `taxIncluded` true, `registered` 0, `soldOut` false, `includes` the two labels, `status` `ACTIVE` | ✅ |
| B6 | B5 | ST adds "Community", `FREE`, capacity 50; then "Visitor", `PAID`, `"40"`, capacity 1, no currency | 201 each: Community `price` `"0.00"`, early bird null; Visitor `"40.00"` in `USD` | ✅ |
| B7 | — | O adds a level with no name, a name of 81 characters, kind `EXHIBITOR`, capacity 0, a price with three decimals | 400 each, no `errorCode`; nothing is written | ✅ |
| B8 | — | O adds a paid level with no price; an early bird not under the price; one ending in the past, then after the event; another currency; a part key that does not exist | 400 `E_TICKET_LEVEL_01` each, `field` `price`, `earlyBirdPrice`, `earlyBirdEndsAt` twice, `currency`, `includes` | ✅ |
| B9 | — | O adds "Delegate" again; then O and ST add "VIP" at the same moment | 409 `E_TICKET_LEVEL_02` with `field` `name`; one 201 and one 409 `E_TICKET_LEVEL_02` | ✅ |
| B10 | B9 | ST `GET …/levels` | the four levels in the order they were added, each with kind, price, capacity, registered, includes, label and `onSaleInApp` | ✅ |
| B11 | B10 | ST looks for each level's sale window | each level carries its own "On sale: {window}" (S1) | ❌ not built: a level has no sale window |
| B12 | — | O adds a level given by the team only | the level is made, reads `TEAM_ONLY`, and is never sold in the app (S1) | ❌ not built: `TEAM_ONLY` is a 400 |
| B13 | C published | A1 `GET /events/C/levels` | Delegate at `price` `"120.00"` with `wasPrice` `"160.00"` and its `includes`; Community at `"0.00"`; `registration.state` `OPEN` | ✅ |

### Where paid levels sell (S4)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B14 | the build as development or staging | O `GET /organizer/payments`; A1 `GET /payments/availability`; signed out, both | `environment`, `stripeConnected` false, `simulatedCheckout` true, `paidLevelsOnSale` true; `paidOnSale` true, `checkout` `SIMULATED`; 401 each | ✅ |
| B15 | the build started as production | O reads `/organizer/payments` and C's levels; A9 orders Delegate | `simulatedCheckout` and `paidLevelsOnSale` false; `onSaleInApp` true on Community and false on each paid level; the order 403 `E_EVENT_04` | ✅ |

### The registration form (S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B16 | any signed-in user | `GET /events/registration-form` | the ten industries in the story's order, the five goals, each `{ id, label }` | ✅ |
| B17 | C published | A1 registers on Community with no `fullName`; no `email`; an industry, then a goal, not on the lists; then on Delegate, a paid level | 400 each, no `errorCode`; nobody is registered | ✅ |
| B18 | B17 | A1 registers on Community with the six fields and an `Idempotency-Key`; again with the same key; again with none | 201 with `registrationId` and `eventRingId`; the same 201 body; 409 `E_EVENT_03`. One registration, no order | ✅ |
| B19 | — | A2 registers on Community with only `fullName` and `email` | 201; the form reads null for company, role and industry, and `goals` empty | ✅ |
| B20 | F published, free to join, no levels | A1 registers with the form and no `levelId`; A2 sends a `levelId` | 201 with no checkout and no order; 400 | ✅ |
| B21 | a level of kind `EXHIBITOR` on C | A3 registers on it, then orders it | 400 `E_EVENT_05` each | ✅ |
| B22 | B18 | A2 reads C, its levels and `GET /events/C/registrations/mine/form` | nothing A1 wrote is in any body; the form is A2's own | ✅ |
| B23 | B18 | ST `GET /organizer/events/C/attendees` and opens A1 | the answers as A1 sent them, industry and goals included, and nothing else of A1's profile | ✅ |
| B24 | two people at C with the same industry and goals, C's dates moved to today, then put back | one of them `GET /events/C/smart-match` | the suggestions use industry and goals (S3) | ❌ not built: the list is always empty |

### Editing answers (S12)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B25 | editing never switched on | A1 `GET`, then `PATCH /events/C/registrations/mine/form`; X, not registered, `GET` | `canEdit` false, `editableUntil` null; 409 `E_EVENT_REGISTRATION_04` with `reason` `OFF`; X 404 `E_EVENT_REGISTRATION_05` | ✅ |
| B26 | — | O switches editing on with no cut-off; then with one after C's start | 400 `E_EVENT_REGISTRATION_01` with `field` `answersEditableUntil` each | ✅ |
| B27 | O switched it on with a cut-off in three days | A1 changes only `fullName`; then sends an industry not on the list | 200, `canEdit` true, the other five fields unchanged; 400 | ✅ |
| B28 | the cut-off is past | A1 reads, then changes | `canEdit` false; 409 `E_EVENT_REGISTRATION_04` with `reason` `CUT_OFF_PASSED` | ✅ |

### The registration window (S10)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B29 | nothing set but B27 | ST `GET …/registration-settings` | `opensAt`, `closesAt`, `totalCapacity` and `perPersonLimit` null; `registered` the people registered; `readOnly` false | ✅ |
| B30 | — | O sets `closesAt` before `opensAt`; `totalCapacity` under those registered; then `perPersonLimit` 0; then an unknown field | 400 `E_EVENT_REGISTRATION_01` with `field` `closesAt`, then `totalCapacity`; 400 with no `errorCode` for the last two | ✅ |
| B31 | `opensAt` set to tomorrow | A3 reads C and its levels, registers on Community, orders Delegate | `registration.state` `NOT_OPEN_YET` with `opensAt`; 409 `E_EVENT_REGISTRATION_02` with `reason` `NOT_OPEN_YET` twice | ✅ |
| B32 | the window closed a minute ago | A3 does the same; then O clears both dates with `null` | `CLOSED`, 409 with `reason` `CLOSED` twice; then `state` `OPEN` | ✅ |

### Buying, orders and refunds (S2, S4, S5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B33 | B13 | A4 orders Delegate with the form; ST reads the orders; A4 pays with `FAIL` on it | 201, `total` `"120.00"`, `simulated` true; the order is not in ST's list before or after, and A4 is not registered | ✅ |
| B34 | — | A4 orders Delegate again and pays with `PAY`, then pays once more; X reads the order | paid, A4 registered and `registered` on Delegate up by one; 409 `E_ORDER_02`; X 404 `E_ORDER_01` | ✅ |
| B35 | A5 paid for 3 Delegate seats in one order | ST `GET …/orders` with no `type`, `SINGLE`, `TEAM`, an unknown type, `limit` 51 | both orders newest first, without the free registrations; one each by chip; `meta.total` follows; 400; 400. Each row has the buyer's name and email from the form, seats, total, `status` `PAID`, `simulated` true | ✅ |
| B36 | B35 | ST `GET …/orders/summary` | `orders` 2, `teamBookings` 1, `paidSeats` 4, `totalTaken` `"480.00"`, `since` the first order's date, `simulated` true | ✅ |
| B37 | Delegate's early bird has ended | A6 reads the levels, orders Delegate and pays; ST reads A4's order | `price` `"160.00"`, `wasPrice` null, `total` `"160.00"`; A4's order still `"120.00"` (S2) | ✅ |
| B38 | B34 | X, then DS, refund A4's order; ST refunds an unknown order | 404 `E_EVENT_01` twice; 404 `E_ORDER_01` | ✅ |
| B39 | B34 | O and ST refund A4's order at the same moment | one 201 `REFUNDED`, `amount` `"120.00"`, `reason` `ORGANIZER`, `simulated` true; the other 409 `E_ORDER_04` with `reason` `ALREADY_REFUNDED`. The order reads `REFUNDED`, Delegate's `registered` is down by one, A4 has no registration | ✅ |
| B40 | S has a paid order, its start moved to the past | ST refunds the order | 409 `E_ORDER_04` with `reason` `EVENT_STARTED`; the order stays `PAID` | ✅ |

### Team bookings (S6)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B41 | A5's order of 3 seats (B35) | ST `GET …/orders/:orderId`; the same id under event S, another paid event | three `seatLines`: seat 1 `BOOKER` with the name and `registered` true, seats 2 and 3 with `name` null; `seats` 3 and Delegate's `registered` counts all three; under S 404 `E_EVENT_ORDER_01` | ✅ |
| B42 | B41 | A5 invites a teammate to seat 2, who accepts; seat 3 is left unanswered, freed, then released by A5 | seat 2 `ACCEPTED` with the name and the date; seat 3 waiting with its sent and freed-on dates, then freed, then released, refunded to A5 and back on sale (S6) | ❌ not built: no route invites to a seat or releases one; it reads `NOT_ACCEPTED` |

### The limits (S1, S10)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B43 | `perPersonLimit` 2 on C | A7 orders 3 Delegate seats, then 2 | 409 `E_EVENT_REGISTRATION_03` with `limit` 2; 201 | ✅ |
| B44 | Visitor has one place; A7 and A8 each hold an unpaid order for it | both pay at the same moment | one is paid and registered, the other 409 `E_EVENT_02` and not charged. Visitor reads `soldOut` true and stays in the app's list | ✅ |
| B45 | F's `totalCapacity` one above those registered; then C's set to those registered | A3 and A9 register at F at the same moment; A9 reads C's levels and registers on Community | one 201, one 409 `E_EVENT_02`; every level of C that can be bought reads sold out in the app (the `EXHIBITOR` one of B21 is not a ticket and stays as it is) and the answer is 409 `E_EVENT_02` | ✅ |
| B46 | the capacities cleared, one place left on K's licence | two people registered at neither event register at F and at C's Community at the same moment; then ST refunds A6's order and the refused one tries again | one 201, one 409 `E_LICENCE_06`; then 201, the place was freed | ✅ |
| B47 | B46, the licence's limit reached | X reads `GET /events/C/levels` and F | the app's tickets show each event as full (S10) | ❌ not built: both read open; registering is 409 `E_LICENCE_06` |

### Cancel the event (S16)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B48 | V published with nobody registered; S with a paid order, its start past | O `POST /organizer/events/V/cancel`, then the same on S | recorded only: 201 each in this build, S's order refunded (see *Scope*) | recorded |
| B49 | Z has a free registration, a single and a team order paid, and one order refunded before | DS, then X, cancel Z; then O and ST at the same moment; then ST adds a level, saves the settings and publishes | 403 `E_EVENT_MANAGE_01` twice; one 201 with `state` `CANCELLED`, `ordersRefunded` 2, `totals` their sum and `simulated` true, the other 409 `E_EVENT_MANAGE_02`; every order `REFUNDED`, levels and settings still read with `readOnly` true, each change 409 `E_EVENT_MANAGE_02`; in the app Z is 404 `E_EVENT_01` | ✅ |
| B50 | B49 | the people registered at Z look at their email and their notices in the app | each was told that Z is cancelled, by email and in the app (S16) | ❌ not built: nobody is told |

## State diagram

A paid order, as the organizer reads it. An order not paid is never listed.

```mermaid
stateDiagram-v2
  [*] --> Unpaid: buyer orders
  Unpaid --> PAID: simulated payment, PAY
  Unpaid --> Unpaid: refused, no place left
  PAID --> REFUNDED: organizer refunds, before the start
  PAID --> REFUNDED: the event is cancelled
```

The registration window, as the app reads it.

```mermaid
stateDiagram-v2
  [*] --> OPEN: no opening set
  [*] --> NOT_OPEN_YET: opening ahead
  NOT_OPEN_YET --> OPEN: opening passed
  OPEN --> CLOSED: closing passed, or the event ended
```

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| not the owner or staff of the event's company (a door scanner too) | 403 | `E_EVENT_MANAGE_01` | each other |
| the same people, on the refund | 404 | `E_EVENT_01` | no such event |
| no such event, or not available in the app | 404 | `E_EVENT_01` | each other |
| the Tickets or Registration form module is off | 404 | `E_EVENT_MODULE_01` | — |
| the event is over or cancelled, on a change | 409 | `E_EVENT_MANAGE_02` | — |
| a level that does not hold · its name is taken | 400 · 409 | `E_TICKET_LEVEL_01` · `E_TICKET_LEVEL_02` | — |
| settings that do not hold | 400 | `E_EVENT_REGISTRATION_01` | — |
| the window is not open | 409 | `E_EVENT_REGISTRATION_02` | — |
| over the limit per person | 409 | `E_EVENT_REGISTRATION_03` | — |
| my answers: cannot be edited · no registration | 409 · 404 | `E_EVENT_REGISTRATION_04` · `_05` | — |
| the level or the event is full | 409 | `E_EVENT_02` | — |
| the licence's attendee limit | 409 | `E_LICENCE_06` | — |
| already registered | 409 | `E_EVENT_03` | — |
| the exhibitor level · paid levels not on sale | 400 · 403 | `E_EVENT_05` · `E_EVENT_04` | — |
| no such paid order of this event, for the organizer | 404 | `E_EVENT_ORDER_01` | an order of another event |
| no such order of mine, or of this event on a refund | 404 | `E_ORDER_01` | someone else's order |
| already paid · cannot be refunded | 409 | `E_ORDER_02` · `E_ORDER_04` | — |

## Privacy and access checks

- The levels, the settings and the orders are for the owner and staff only; a door scanner is refused like a stranger (B2, B3).
- An attendee's answers reach that attendee and the organizer's team, never another attendee (B22, B23).
- The organizer sees what was given at registration and nothing else of the profile (B23, B35).
- A teammate has no name until they accept (B41).
- A stranger cannot tell someone else's order from one that does not exist (B34).

## Verdict

- Re-run on: 2026-12-30 · build: backend `main` `068654e` (built alone, fresh database) · row: B4 · result: as expected: two talks on day 1, one on day 2, then the exhibitor floor, the workshops and the lounge. The other rows were not run again; their results are those of `dd01990` below.
- Run on: 2026-12-30 · build: backend `main` `dd01990` (cloned alone; type check and build clean, unit tests 3,490/3,490; 46 migrations on an empty database, PostgreSQL 17.4 with PostGIS 3.6.2; the built API on a local port, signed tokens; a second instance as production for B15) · result: **failing** · failing rows: B4, B11, B12, B24, B42, B47, B50 · story parts unmet: S1 (two), S3, S6, S10, S16 · bugs: [[B-39 A session added on the agenda is not counted as a talk|B-39]], fixed since; [[B-44 The levels list never reads sold out when the event is full|B-44]], open
- **As expected:** B2, B3, B5–B10, B13–B23, B25–B41, B43–B46, B49. The last ticket, the last place of the event and of the licence, and two refunds at once never go wrong, each repeated five times.
- **Not built:** a level's own sale window (B11) and a team-only level (B12), Smart Match on the answers (B24), inviting to a team seat and releasing it (B42), the event reading full at the licence's limit (B47), telling people of a cancellation (B50).
- **Rows corrected:** B41 named F, a free event, where the answer is 404 `E_EVENT_MODULE_01`; under S it is as expected. B45 said every level; the exhibitor level is not a ticket.
- **Outside the rows, other than the delivery note says:** with the event's total capacity reached, `GET /organizer/events/:id/levels` still reads `soldOut` false while the app reads sold out; [[BD-47 Tickets & Registration Backend Delivery]] says every level reads sold out (B-44).
- **Recorded only:** B1, B48; the questions stay with the PM.
- **Written directly in the database:** the workshop, the lounge, the exhibitor level, the dates.

## Log

- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · written as a draft, not run: B1–B50, from S-121 S1–S6, S10, S12 and S16, BD-47 and BI-32
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · first run on backend `main` `dd01990`: 6 rows of the story unmet, B4 failing ([[B-39 A session added on the agenda is not counted as a talk|B-39]]); B4 re-run on `068654e` with its fix: as expected. [[B-44 The levels list never reads sold out when the event is full|B-44]] filed. B41 and B45 corrected. `draft` → `failing`
- 2026-12-30 · flagged [[BD-47 Tickets & Registration Backend Delivery]]: QA on main dd01990, failing: B11, B12, B24, B42, B47, B50 unmet. B-44 open: the organizer's levels list does not read sold out when the event is full, as this note says. B-38 and B-39 fixed (e864d89, 0605466), to record: a session added on the agenda now counts as a talk. For /backend
