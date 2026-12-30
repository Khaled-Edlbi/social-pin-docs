---
id: BI-32
type: backend-integration
module: dashboard
feature: tickets-registration
status: current
scope: feature
screens: []
depends: ["BD-47 Tickets & Registration Backend Delivery"]
affects: ["frontend-delivery"]
related: ["S-121 Tickets & Registration Story", "FR-47 Tickets & Registration Frontend Requirements", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "D-69 One registration form for every event", "D-71 Event messages go by email only", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "BI-31 Event Setup & Publishing Backend Integration", "BI-34 Licences Backend Integration", "BI-22 Events Before Backend Integration", "Frontend Contract", "Frontend API Guide"]
pending: []
created: 2026-12-28
updated: 2026-12-30
tags: [backend-integration, backend-integration/current, module/dashboard, layer/backend]
---

# 🔌 Tickets & Registration · Backend Integration

> ⚠ Affected by [[B-39 A session added on the agenda is not counted as a talk]] (2026-12-30): main 068654e: a session added on the agenda counts in TALKS_DAY of its day, whatever it is; the part's description does not say it. For /backend

**Feature:** [[F-47 Tickets & Registration]] · **Backend:** [[BD-47 Tickets & Registration Backend Delivery]] · **Requirements:** [[FR-47 Tickets & Registration Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how the Dashboard calls what was delivered for [[S-121 Tickets & Registration Story|S-121]] S1–S6, S10, S12 and S16. It matches the backend's `main` at `ca2d955` (pushed 2026-12-30). The screens are Organizer · Tickets & registration, Registration form, Orders and Ticket dialogs of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); they have no ids in [[Screen Index]]. Every path is under `/api/v1` with the bearer token.

The `/organizer/events/:eventId/…` routes are for the **owner** of the event's company and its events team as **staff**. A door scanner is refused like a stranger ([[D-75 Three team roles across all company events]]).

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| Tickets & registration (S1) | opens the levels | `GET /organizer/events/:eventId/levels` |
| Tickets & registration (S4) | reads the notice above the levels | `GET /organizer/payments` |
| Ticket dialogs, Add a level (S2) | opens the dialog | `GET /organizer/events/:eventId/level-parts` |
| Ticket dialogs, Add a level (S2) | **Add level** | `POST /organizer/events/:eventId/levels` |
| Registration form (S3) | opens the form and its preview | `GET /events/registration-form`: the two choice lists; the five questions are the client's own copy |
| Registration form, window and limits (S10) | opens, saves | `GET` and `PATCH /organizer/events/:eventId/registration-settings` |
| Registration form, the licence's limit (S10) | sees whether new registrations have stopped | `GET /businesses/:id/licence` → `usage.attendees` ([[BI-34 Licences Backend Integration\|BI-34]]) |
| Registration form, editing answers (S12) | switches it on, sets the cut-off | the same `PATCH …/registration-settings` |
| Orders (S5) | opens the tab, picks a chip, pages | `GET /organizer/events/:eventId/orders?type=&limit=&skip=` |
| Orders, the tiles (S5) | opens the tab | `GET /organizer/events/:eventId/orders/summary` |
| Orders, one order (S5, S6) | opens a row | `GET /organizer/events/:eventId/orders/:orderId` |
| Attendees, Refund (S5; the action is [[FR-48 Attendees Frontend Requirements\|FR-48]]'s) | refunds a paid order | `POST /events/:eventId/orders/:orderId/refund`, no body |
| Cancel the event (S16) | confirms | `POST /organizer/events/:eventId/cancel`, no body ([[BI-31 Event Setup & Publishing Backend Integration\|BI-31]]) |

**The app's side**, which reads what is set here. The screens are [[F-22 Events Before]]'s and [[F-27 Payments & Orders]]'s; only what this feature changes on them is written below.

| The attendee does | Calls |
|---|---|
| opens the event, then its tickets | `GET /events/:id`, `GET /events/:id/levels`: both carry `registration`, the window |
| registers on a free level | `POST /events/:id/registrations` `{ levelId, form }`, header `Idempotency-Key` |
| buys a paid level, alone or for a team | `GET /payments/availability`, `POST /orders` `{ eventId, levelId, teamSeats?, form, sessionIds? }`, `POST /orders/:id/simulated-payment` `{ outcome }`, `GET /orders/:id`, `GET /orders` |
| reads and edits their own answers (S12) | `GET` and `PATCH /events/:id/registrations/mine/form` |

## Flow

**First, the event's settings** ([[BI-35 Event Settings & Templates Backend Integration|BI-35]]). `GET /organizer/events/:eventId/modules` says whether `TICKETS` and `REGISTRATION_FORM` are on. A new event is Free RSVP: Tickets is off, and the levels, their parts and the orders answer 404 `E_EVENT_MODULE_01` until its access is changed.

1. Open Tickets & registration: `GET …/levels` and `GET /organizer/payments` together. `readOnly: true` on the levels: hide **+ Add a level**.
2. The notice (S4): `simulatedCheckout: true` → "Paid levels use a simulated checkout", tagged with `environment`. `paidLevelsOnSale: false` → "Paid levels aren't on sale yet". The *In the app* column is each level's `onSaleInApp`.
3. Add a level: `GET …/level-parts` fills *What it includes*. Send the `key` of each ticked part in `includes`. The 201 is the level, last in the organizer's order: append it.
4. Registration form: `GET /events/registration-form` once, cached for long. `GET …/registration-settings` fills the window, the limits and editing.
5. Save with `PATCH`: send only what changed. `null` clears a date or a limit. The answer is the settings as saved: replace the form with it.
6. Orders: the list and the summary together. A chip changes `type` on the list only; the tiles always count every order.
7. Cancel the event: read `registrations` from `GET /organizer/events/:eventId` (Event Setup's) and `totalTaken` from the summary for the confirm, then `POST …/cancel`. The answer's `refunds` says what was refunded. The levels and the settings then say `readOnly: true`, and the orders read `REFUNDED`.

## Shapes that matter

```json
// GET /organizer/events/:eventId/levels
{ "eventId": "uuid", "readOnly": false, "levels": [
  { "id": "uuid", "name": "Delegate", "kind": "PAID",
    "price": "160.00", "earlyBirdPrice": "120.00", "earlyBirdEndsAt": "2027-02-20T21:00:00.000Z",
    "earlyBirdActive": true, "currency": "USD", "taxIncluded": true,
    "capacity": 300, "registered": 84, "soldOut": false,
    "includes": ["Talks · day 1", "Exhibitor floor"], "label": "POPULAR",
    "status": "ACTIVE", "onSaleInApp": true }
] }

// GET /organizer/events/:eventId/level-parts
{ "parts": [
  { "key": "talks:2027-03-10", "kind": "TALKS_DAY", "label": "Talks · day 1", "day": "2027-03-10", "sessions": 4 },
  { "key": "exhibitor-floor", "kind": "EXHIBITOR_FLOOR", "label": "Exhibitor floor", "day": null, "sessions": 0 },
  { "key": "session:uuid", "kind": "LOUNGE", "label": "VIP lounge", "day": null, "sessions": 1 }
] }

// POST /organizer/events/:eventId/levels → 201, one level as above
{ "name": "Delegate", "kind": "PAID", "price": "160.00", "currency": "USD", "capacity": 300,
  "earlyBirdPrice": "120.00", "earlyBirdEndsAt": "2027-02-20T21:00:00.000Z",
  "includes": ["talks:2027-03-10", "exhibitor-floor"], "label": "POPULAR" }

// GET /organizer/payments
{ "environment": "STAGING", "stripeConnected": false, "simulatedCheckout": true, "paidLevelsOnSale": true }
```

**A level.**
- `kind` is `FREE | PAID | EXHIBITOR | TEAM_ONLY`. `TEAM_ONLY` is declared and never sent today.
- `price` is always the full price, `"0.00"` when free. `earlyBirdPrice` and `earlyBirdEndsAt` are null together when there is no early bird.
- `capacity` null is no limit. `registered` counts the places held: registrations and paid team seats nobody is on yet.
- `label` is `NONE | POPULAR`. `status` is `DRAFT | ACTIVE | SOLD_OUT | RETIRED`; an added level is `ACTIVE`.

**A part.** `kind` is `TALKS_DAY | EXHIBITOR_FLOOR | WORKSHOPS | LOUNGE | SESSION`. `day` is set for `TALKS_DAY` only, in the event's timezone. `sessions` is how many sessions the part opens today.

**Adding a level.** `name` (1 to 80 characters) and `kind` (`PAID | FREE`) are required. The rest is left out when unused, never sent as `null`. Money is a string with at most two decimals (`"160"`, `"160.00"`). `capacity` is 1 to 1,000,000. Without `currency` the level takes the currency of the event's other levels, or USD for the first.

```json
// GET /events/registration-form
{ "industries": [ { "id": "TECHNOLOGY", "label": "Technology" } ],
  "goals": [ { "id": "MEET_PEOPLE", "label": "Meet people" } ] }

// GET and PATCH /organizer/events/:eventId/registration-settings
{ "eventId": "uuid", "readOnly": false,
  "opensAt": "2027-01-10T08:00:00.000Z", "closesAt": null,
  "totalCapacity": 1500, "registered": 412, "perPersonLimit": 4,
  "attendeesCanEditAnswers": true, "answersEditableUntil": "2027-03-08T21:00:00.000Z" }
```

- Industry ids, in order: `TECHNOLOGY`, `FINANCE`, `HEALTH`, `EDUCATION`, `RETAIL`, `FOOD_HOSPITALITY`, `MANUFACTURING`, `MEDIA_MARKETING`, `GOVERNMENT_NONPROFIT`, `OTHER`. Goal ids: `MEET_PEOPLE`, `FIND_SUPPLIERS`, `LEARN`, `HIRE`, `INVEST`.
- `opensAt` null: open since the event was published. `closesAt` null: open until the event ends. `totalCapacity` and `perPersonLimit` null: no limit; otherwise 1 to 1,000,000.
- `registered` is read only. It is every place taken in the event: registrations, stand team members included, and paid team seats nobody is on yet.
- The `PATCH` body takes the six settings and nothing else; `attendeesCanEditAnswers` is a boolean, never `null`. `answersEditableUntil` is kept while editing is off.

```json
// GET /organizer/events/:eventId/orders → { "data": [ … ], "meta": { "total": 37 } }
{ "id": "uuid", "reference": "SP-2026-7K3M9QXD", "placedAt": "2026-12-20T10:12:00.000Z",
  "bookedBy": { "name": "Lina Haddad", "email": "lina@example.com" },
  "level": "Delegate", "levelId": "uuid", "seats": 3, "total": "360.00", "currency": "USD",
  "status": "PAID", "simulated": true, "type": "TEAM",
  "teamSeats": { "accepted": 0, "notAccepted": 2, "released": 0 },
  "refundedTotal": "0.00", "refundedAt": null }

// GET /organizer/events/:eventId/orders/:orderId → the same fields, and
{ "seatLines": [
  { "number": 1, "state": "BOOKER", "name": "Lina Haddad", "registered": true,
    "acceptedAt": null, "releasedAt": null, "refundedAt": null },
  { "number": 2, "state": "NOT_ACCEPTED", "name": null, "registered": false,
    "acceptedAt": null, "releasedAt": null, "refundedAt": null }
] }

// GET /organizer/events/:eventId/orders/summary
{ "orders": 37, "since": "2026-12-01T09:00:00.000Z", "paidSeats": 52, "paidCapacity": 420,
  "totalTaken": "6240.00", "currency": "USD", "simulated": true, "teamBookings": 6 }

// POST /events/:eventId/orders/:orderId/refund → 201
{ "orderId": "uuid", "status": "REFUNDED", "refundId": "uuid", "amount": "360.00", "currency": "USD",
  "reason": "ORGANIZER", "simulated": true, "refundedAt": "2026-12-28T09:00:00.000Z" }
```

**An order.**
- `status` is `PAID | PARTIALLY_REFUNDED | REFUNDED`; an unpaid, failed or abandoned order is never listed. `type` is `SINGLE | TEAM`; `teamSeats` is null on a single ticket and leaves out the booker's own seat.
- `bookedBy.name` and `.email` are what they registered with, else their card's name and their account's email; either can be null. `level` and `levelId` can be null. `level` is the name at checkout.
- `total` never changes; what went back is `refundedTotal`. `seats` is 0 and `seatLines` empty for an order of an upgrade alone.
- A seat's `state` is `BOOKER | ACCEPTED | NOT_ACCEPTED | RELEASED`. Today only `BOOKER` and `NOT_ACCEPTED` occur (see *Not available yet*). The booker's line reads "Registered" from `registered`.
- `limit` is 20 by default, at most 50. `type` empty is both chips. Newest first.

**The tiles.** `orders` and `teamBookings` count refunded orders too. `paidSeats` and `totalTaken` leave out what was refunded. `since` is null with no order. `paidCapacity` is null when a paid level has no limit, or there is no paid level. `currency` is null with no order and no paid level.

**The cancel answer** is `{ event, refunds: { ordersRefunded, totals: [{ currency, amount }], simulated } }`; `event` is Event Setup's ([[BI-31 Event Setup & Publishing Backend Integration|BI-31]]).

**On the app's side:**

```json
// "registration" on GET /events/:id and GET /events/:id/levels
{ "state": "NOT_OPEN_YET", "opensAt": "2027-01-10T08:00:00.000Z", "closesAt": null, "perPersonLimit": 4 }

// "form" on POST /events/:id/registrations, POST /orders and PATCH …/registrations/mine/form
{ "fullName": "Sara Haddad", "email": "sara@example.com", "company": "Cedar Pay",
  "jobRole": "Head of Design", "industry": "FINANCE", "goals": ["LEARN", "HIRE"] }

// GET and PATCH /events/:id/registrations/mine/form
{ "form": { "…": "the six fields" }, "canEdit": true, "editableUntil": "2027-03-08T21:00:00.000Z" }

// GET /payments/availability
{ "paidOnSale": true, "checkout": "SIMULATED", "stripeConnected": false,
  "environment": "staging", "pollIntervalMs": 2000 }
```

- `state` is `NOT_OPEN_YET | OPEN | CLOSED`; the other three are null when not set.
- `fullName` (up to 120) and `email` are required when registering. `company` (120), `jobRole` (80) and `industry` can be null; `goals` is a list, empty when unanswered. The `PATCH` body is the form's fields themselves, not wrapped in `form`; only what is sent changes.
- `form` in the answer is null for a registration made before the form existed or on a stand team. `editableUntil` is null when the organizer does not let attendees edit.
- `GET /events/:id` and `GET /events/:id/levels` also carry `access` (`OPEN | FREE_RSVP | PAID_TICKETS | APPROVAL_REQUIRED | INVITE_ONLY`). While Tickets is off, `levels` and the paid `sessions` are empty.
- `levelId` on `POST /events/:id/registrations` is required while the event has levels, and is a 400 while it has none. An event with no levels is full, 409 `E_EVENT_02`, at its total capacity.
- **An early bird, in the app.** Until `earlyBirdEndsAt`, `price` is the lower price and `wasPrice` the full one. From then on `price` is the full price and `wasPrice` null, and that is what an order charges. An order already placed keeps its price; an upgrade costs the difference of the two prices of the moment. On the organizer's levels `price` stays the full price throughout.
- **The pass.** `ticket.price` is what was paid for the level held: the ticket and its upgrades, one seat's price in a team booking; `ticket.currency` is the order's. With no paid order it is the level's price of the moment, and null for a stand's team member.
- `POST /events/:id/registrations` answers `{ registrationId, eventRingId }`. The `/orders` routes answer the buyer's own order: `id`, `reference`, `status`, `currency`, `total`, `simulated`, `isTeamBooking`, `placedAt`, `createdAt`, `event`, `items`, `payment`, `refundedTotal`, `refundedAt`, `refunds`, `registration`, `pollAfterMs`. `teamSeats` is 1 to 50; `outcome` is `PAY | FAIL`; `checkout` is `SIMULATED | NOT_ON_SALE`.

## State to keep on the client

- Caching keys, as [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] names them: `event:{id}:levels`, `event:{id}:parts`, `form:choices` (for long), `event:{id}:orders:{filter}`, `order:{id}`, `platform:payments`. The registration window and answer editing are **one** read and one `PATCH`: keep them under one key.
- After adding a level: refetch `event:{id}:levels`. After a session is added in Event Setup: refetch `event:{id}:parts`.
- After a refund: refetch the order, the list, the tiles, the levels and the registration settings. After a cancel: drop everything of the event.
- Counts (`registered`, `paidSeats`) are as of the read; there is no realtime.

## Errors to handle

The body is `{ statusCode, errorCode, message, error, path, timestamp, … }`. Branch on `errorCode`. A validation failure has none, and its `message` is a string or a list. Extra fields named below sit beside the code.

**The Dashboard's routes**

| Status | ErrorCode | Where | Meaning | Show |
|---|---|---|---|---|
| 403 | `E_EVENT_MANAGE_01` | every `/organizer/events/:eventId/…` route | not the owner or staff of the event's company; a door scanner too | back to the workspace chooser |
| 404 | `E_EVENT_01` | the same, and the refund | no such event, or deleted. **On the refund also: not on its events team** | back to the events list |
| 404 | `E_EVENT_MODULE_01` | the levels, the parts, the orders; the registration settings | the module is off: `module` is `TICKETS` or `REGISTRATION_FORM` | refetch the modules, back to Setup |
| 409 | `E_EVENT_MANAGE_02` | add a level, save the settings | the event has ended, or is cancelled or archived; also a draft whose end date has passed | refetch, show it read-only; for a draft, set its dates first |
| 400 | `E_TICKET_LEVEL_01` | add a level | the level does not hold; `field` is `price`, `earlyBirdPrice`, `earlyBirdEndsAt`, `currency` or `includes` | the message under that field; on `includes`, refetch the parts |
| 409 | `E_TICKET_LEVEL_02` | add a level | the event already has a level with this name; `field` is `name` | under the name |
| 400 | `E_EVENT_REGISTRATION_01` | save the settings | `field` is `closesAt` (not after the opening), `totalCapacity` (below those registered) or `answersEditableUntil` (missing while editing is on, or after the event's start) | the message under that field |
| 404 | `E_EVENT_ORDER_01` | one order | no such paid order of this event | back to the list, refetch |
| 404 | `E_ORDER_01` | the refund | not an order of this event | refetch the list |
| 409 | `E_ORDER_04` | the refund; the cancel | cannot be refunded; `reason` is `EVENT_STARTED`, `ALREADY_REFUNDED`, `NOT_PAID` or `PROVIDER_NOT_CONNECTED`. On the cancel: nothing was cancelled | refetch the order; the action goes |
| 400 | — | all | an id that is not a UUID, an unknown or badly formed field, `limit` above 50, an unknown `type` | the field's error |
| 401 | — | all | the access token is missing or expired | refresh once, then sign in |
| 401 | `E_AUTH_03`, `E_AUTH_04` | all | the account is not active; the token is not an access token | sign in again |
| 404 | `E_USER_01` | all | the account was deleted | sign out |

`GET /organizer/payments`, `GET /events/registration-form` and `GET /payments/availability` are for any signed-in user and refuse only with the last three rows. The cancel's own refusals (not published, paused, taken down) are in [[BI-31 Event Setup & Publishing Backend Integration|BI-31]].

**The app's routes**

| Status | ErrorCode | Where | Meaning | Show |
|---|---|---|---|---|
| 404 | `E_EVENT_01` | the event, its levels, registering, my form, ordering, paying | not published, or **paused or taken down by staff**; to register, order or pay, also over | "This event is no longer available" |
| 409 | `E_EVENT_REGISTRATION_02` | registering, ordering a ticket, paying | registration is not open; `reason` is `NOT_OPEN_YET` or `CLOSED`, with `opensAt` and `closesAt` | when it opens, or that it closed |
| 409 | `E_EVENT_REGISTRATION_06` | registering, ordering, paying | the event's access takes no registration this way; `access` is `OPEN` (nothing to register for), `APPROVAL_REQUIRED` (nobody can approve yet) or `INVITE_ONLY` (no invitation or free ticket waiting for me) | the line for that access; refetch the event |
| 404 | `E_EVENT_MODULE_01` | ordering, paying | tickets, or the agenda for a session, are switched off at this event | refetch the event and its levels |
| 409 | `E_LICENCE_06` | registering, ordering a ticket, paying | the organizer's attendee limit is reached, on all its events | the event is full; nothing was ordered or charged |
| 409 | `E_EVENT_02` | registering, ordering, paying | the level or the whole event is full; on an order `soldOut` lists `{ kind, id }` | "Sold out", refetch the levels |
| 409 | `E_EVENT_REGISTRATION_03` | ordering a ticket | more tickets than one person may take; `limit` says how many | "At most {limit} tickets per person" |
| 409 | `E_EVENT_03` | registering, ordering a ticket, paying | already registered | open the registration |
| 400 | `E_EVENT_05` | registering, ordering | the exhibitor level is not bought here | never offered: `buyable: false` |
| 403 | `E_EVENT_04` | ordering, paying | paid tickets are not on sale in this build | "Not on sale yet" |
| 409 | `E_EVENT_06` | ordering an upgrade | already at that level | refetch the event |
| 409 | `E_ORDER_05` | ordering a session or an upgrade | not registered | offer the tickets |
| 409 | `E_ORDER_06` | ordering a session | already mine; `sessionIds` names them | drop them from the selection |
| 404 | `E_ORDER_01` | reading, paying | no such order of mine | back to my orders |
| 409 | `E_ORDER_02` | paying | already paid | treat it as success |
| 409 | `E_ORDER_03` | paying | the order can no longer be paid | make a new order |
| 404 | `E_EVENT_REGISTRATION_05` | my form | I hold no registration for this event | back to the event |
| 409 | `E_EVENT_REGISTRATION_04` | saving my form | cannot be edited; `reason` is `OFF` or `CUT_OFF_PASSED` | show the answers read-only |
| 400 | — | all | validation: a paid level on a free registration, a free level on an order, no name or email, a choice not on the lists, an `Idempotency-Key` over 255 characters | the field's error |

## Rules the UI must respect

- **Amounts are the server's**, decimal strings with a currency. Never add them up on the client. Show "Simulated · no money moved" wherever `simulated` is true.
- **Nothing here changes a level once it is added**: no edit, no removal, no reordering, no "sold out" switch. Say so before **Add level**.
- **What a level includes is fixed when it is added.** It opens the sessions its parts held at that moment. A session added later goes on a level only through the session's own `levelIds` in Event Setup.
- **All levels of an event share one currency.** The level's name is unique in the event.
- **Free levels are not orders.** Their people are on Attendees ([[FR-48 Attendees Frontend Requirements|FR-48]]).
- **A teammate has a name only once they accepted.** Show no name for the other states ([[D-43 An organizer sees only what the attendee gave at registration]]).
- **Turning editing on needs a cut-off** in the same `PATCH`, or one already saved.
- **The licence's limit is not in the settings.** `registered` counts one event; the licence counts the year on every event of the company. Paid team seats nobody is on yet are not in `usage.attendees.used`, but they do count when a new registration is refused, so refusals can start a little before `limitReached`.
- **Offer Refund only before the event starts**, and Cancel the event only once `registrations` is above 0. The server enforces the first and not the second.
- **An event staff took down still reads `readOnly: false` here**, and these routes still take changes to it. Hide the changes from the state Event Setup gives ([[BI-31 Event Setup & Publishing Backend Integration|BI-31]]).

## Not available yet

- **The on-sale window of a level** ("On sale: {window}"): not stored → [[S-121 Tickets & Registration Story|S-121]] S1.
- **A level given by the team only**: no way to make one → S1.
- **Waiting, freed and released seats**: team invitations do not exist. A seat nobody is on is `NOT_ACCEPTED`, with no sent or freed date; `ACCEPTED`, `RELEASED` and `PARTIALLY_REFUNDED` cannot happen yet → S6, [[D-53 A freed team seat is reassigned or released and refunded]], [[S-49 Events Before Story|S-49]] S4.
- **The email and the notice when an event is cancelled**: nothing is sent, to anyone → S16, [[D-71 Event messages go by email only]].
- **The exact counts for the cancel confirm**: `orders` includes refunded ones, and an order of sessions alone is refunded by the cancel but is not in the Orders tab or its tiles → S16.
- **The event reading full in the app at the licence's limit**: the levels still show places; the refusal comes on registering or ordering → S10.
- **Smart Match reading industry and goal**: the answers are stored and shown on Attendees; Smart Match does not read them → S3, [[F-36 Gemma AI]].
- **A real payment or refund**: every order is simulated until a provider is connected → [[D-44 Paid tickets use a simulated checkout until Stripe is connected]].

## Checklist

- [ ] The levels table reads `kind`, `registered`, `soldOut`, `onSaleInApp`; the notice reads `GET /organizer/payments`.
- [ ] Add a level sends part keys, money as strings, and shows each `field` error in its place.
- [ ] The form's choices come from `GET /events/registration-form`; there is no Add a question.
- [ ] The settings `PATCH` sends only what changed, `null` to clear, and redraws from the answer.
- [ ] Orders: chips by `type`, count line from `meta.total`, tiles from the summary, seats from `seatLines`.
- [ ] Every simulated amount says so.
- [ ] Cancel the event asks to confirm, then shows `refunds` and turns the event's screens read-only.
- [ ] Each error above maps to its screen.

## Log

- 2026-12-28 · flagged [[BI-22 Events Before Backend Integration]]: main at 929242b replaced the event's questions with the fixed form: GET /events/:id/questions is gone, POST /events/:id/registrations takes form and not answers, registration is on the event and its levels, paying is live through /orders, and E_EVENT_REGISTRATION_02 and E_LICENCE_06 are new refusals; BI-32 has the shapes. For /backend
- 2026-12-28 · flagged [[S-121 Tickets & Registration Story]]: S1-S6, S10, S12 and S16 are on main, so Not available yet is out of date. Open: S2 the early-bird price is still charged after it ends; S16 the server accepts a cancel once started or with nobody registered. For /pm
