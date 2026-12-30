---
id: BD-47
type: backend-delivery
module: dashboard
feature: tickets-registration
status: done
scope: feature
deployedTo: []
screens: []
depends: ["FR-47 Tickets & Registration Frontend Requirements"]
affects: ["backend-integration"]
related: ["BD-46 Event Setup & Publishing Backend Delivery", "S-121 Tickets & Registration Story", "FR-47 Tickets & Registration Frontend Requirements", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "D-69 One registration form for every event", "D-71 Event messages go by email only", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "BD-27 Payments & Orders Backend Delivery", "BD-22 Events Before Backend Delivery", "BD-48 Attendees Backend Delivery"]
pending: ["[[FR-47 Tickets & Registration Frontend Requirements]]: S1 a level's own on-sale window, and a level given by the team only", "[[FR-47 Tickets & Registration Frontend Requirements]]: S6 waiting and freed seats with their dates, once team invitations exist", "[[FR-47 Tickets & Registration Frontend Requirements]]: S16 the email and notice of a cancelled event, the exact counts for the confirm, and the refusals once started or with nobody registered", "[[S-121 Tickets & Registration Story]]: S10 the event reads full in the app at the licence's attendee limit", "[[D-54 The organizer refunds in full until the event starts]]: a refund removes the person from the Event Ring and tells them", "[[S-120 Event Setup & Publishing Story]]: S7 a taken-down event refuses a new level and changed registration settings"]
created: 2026-12-04
updated: 2026-12-30
tags: [backend-delivery, backend-delivery/done, module/dashboard, layer/backend]
---

# ✅ Tickets & Registration · Backend Delivery

> ⚠ Affected by [[QB-31 Tickets & Registration QA Backend]] (2026-12-30): QA on main dd01990, failing: B11, B12, B24, B42, B47, B50 unmet. B-44 open: the organizer's levels list does not read sold out when the event is full, as this note says. B-38 and B-39 fixed (e864d89, 0605466), to record: a session added on the agenda now counts as a talk. For /backend

**Feature:** [[F-47 Tickets & Registration]] · **Status:** Done · **Integration guide:** [[BI-32 Tickets & Registration Backend Integration]] · **Requirements:** [[FR-47 Tickets & Registration Frontend Requirements]] · **QA:** [[QB-31 Tickets & Registration QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] was approved; the first part, built to the story of that day, is on `main` since 2026-12-22 (merge `cbcdb91`). The fixed form, the window and the limits, editing answers, team orders and the refunds followed. This note describes `main` at `ca2d955`, pushed 2026-12-30.

## Endpoints, tables and code

All under `/api/v1`, bearer auth. **Events team** means the owner of the event's company and its events team as staff; anyone else, a door scanner included, gets 403 `E_EVENT_MANAGE_01`, and an unknown or deleted event 404 `E_EVENT_01`. How to call each one is [[BI-32 Tickets & Registration Backend Integration|BI-32]].

**The organizer's routes**

| Method · path | Who | What | Story part |
|---|---|---|---|
| `GET /organizer/payments` | any signed-in user | `{ environment, stripeConnected, simulatedCheckout, paidLevelsOnSale }` | [[S-121 Tickets & Registration Story\|S-121]] S4 |
| `GET /organizer/events/:eventId/levels` | events team | every level in the organizer's order, with price, early bird, capacity, places held, sold out, includes, label, on sale in the app; `readOnly` once the event is over. Unpaged | S1, S4 |
| `GET /organizer/events/:eventId/level-parts` | events team | the parts of the event a level can include, worked out from its days and programme. Unpaged | S2 |
| `POST /organizer/events/:eventId/levels` | events team | adds a paid or free level, answers 201 with it; 400 `E_TICKET_LEVEL_01` with `field`, 409 `E_TICKET_LEVEL_02` name taken, 409 `E_EVENT_MANAGE_02` event over | S2 |
| `GET /organizer/events/:eventId/registration-settings` | events team | the window, total capacity, places taken, limit per person, editing and its cut-off | S10, S12 |
| `PATCH /organizer/events/:eventId/registration-settings` | events team | changes what is sent, `null` clears; 400 `E_EVENT_REGISTRATION_01` with `field`, 409 `E_EVENT_MANAGE_02` | S10, S12 |
| `GET /organizer/events/:eventId/orders` | events team | paid orders, refunded ones included, newest first; `type` `SINGLE` or `TEAM`; paged, `limit` 20, at most 50 | S5 |
| `GET /organizer/events/:eventId/orders/summary` | events team | the tiles, over every listed order | S5 |
| `GET /organizer/events/:eventId/orders/:orderId` | events team | one order with a line per seat; 404 `E_EVENT_ORDER_01` | S5, S6 |
| `POST /events/:eventId/orders/:orderId/refund` | events team, but anyone else gets 404 `E_EVENT_01` | refunds one paid order in full until the event starts; 404 `E_ORDER_01`, 409 `E_ORDER_04` with `reason` | S5 |

`POST /organizer/events/:eventId/cancel` (S16) is Event Setup's ([[BD-46 Event Setup & Publishing Backend Delivery|BD-46]]). For the orders it means: every paid order of the event is refunded in full in the same transaction, recorded as `EVENT_CANCELLED`, and the answer's `refunds` counts them. If one cannot be refunded (409 `E_ORDER_04`), nothing is cancelled.

**The app's routes this feature added or changed** (any signed-in user)

| Method · path | What | Story part |
|---|---|---|
| `GET /events/registration-form` | the ten industries and the five goals, each `{ id, label }` | S3 |
| `GET /events/:id`, `GET /events/:id/levels` | now carry `registration`: `{ state, opensAt, closesAt, perPersonLimit }`; places left never exceed the whole event's; 404 `E_EVENT_01` | S10 |
| `POST /events/:id/registrations` | takes `{ levelId, form }`, the fixed form, in place of answers to questions; 409 `E_EVENT_REGISTRATION_02` window not open, 409 `E_LICENCE_06` licence's limit, beside 400 `E_EVENT_05`, 404 `E_EVENT_01`, 409 `E_EVENT_02` and `E_EVENT_03` | S3, S10 |
| `GET /events/:id/registrations/mine/form` | my answers, `canEdit`, `editableUntil`; 404 `E_EVENT_01`, `E_EVENT_REGISTRATION_05` | S12 |
| `PATCH /events/:id/registrations/mine/form` | I correct my answers; 409 `E_EVENT_REGISTRATION_04` with `reason`, and the two 404s | S12 |
| `GET /payments/availability` | whether paid levels are on sale in this build, and through which checkout | S4 |
| `POST /orders` | an order for a paid level with the `form`, `teamSeats`, sessions, or an upgrade. For this feature: 409 `E_EVENT_REGISTRATION_02`, `E_EVENT_REGISTRATION_03` with `limit`, `E_LICENCE_06`. Also 400 `E_EVENT_05`, 403 `E_EVENT_04`, 404 `E_EVENT_01`, 409 `E_EVENT_02`, `E_EVENT_03`, `E_EVENT_06`, `E_ORDER_05`, `E_ORDER_06` | S4, S10 |
| `POST /orders/:id/simulated-payment` | Pay or Fail, off in production; the window, the places and the licence's limit are asked again. 403 `E_EVENT_04`, 404 `E_ORDER_01`, `E_EVENT_01`, 409 `E_ORDER_02`, `E_ORDER_03`, `E_EVENT_02`, `E_EVENT_03`, `E_EVENT_REGISTRATION_02`, `E_LICENCE_06` | S4 |
| `GET /orders`, `GET /orders/:id` | the buyer's own orders; 404 `E_ORDER_01` | S5 |

The visitor's screens are [[BD-22 Events Before Backend Delivery|BD-22]]'s and the order itself [[BD-27 Payments & Orders Backend Delivery|BD-27]]'s. The question routes (`GET /events/:id/questions`, `GET` and `POST /organizer/events/:eventId/questions`) are gone ([[D-69 One registration form for every event]]). The team's correction of one attendee's answers is on [[BD-48 Attendees Backend Delivery|BD-48]].

**Error codes of this feature:** `E_EVENT_MANAGE_01` (403), `E_EVENT_MANAGE_02` (409), `E_TICKET_LEVEL_01` (400), `E_TICKET_LEVEL_02` (409), `E_EVENT_ORDER_01` (404), `E_EVENT_REGISTRATION_01` (400), `E_EVENT_REGISTRATION_02`, `03`, `04` (409), `E_EVENT_REGISTRATION_05` (404).

**Tables / models:** `EventPackage` (the level; `position` is the organizer's order), `PackageEntitlement`, `Order`, `OrderItem` (one `LEVEL` line per seat), `Payment`, `Refund`. Migration `20261222150000_registration_form_limits`, additive only:

- `events`: `registration_opens_at`, `registration_closes_at`, `total_capacity`, `per_person_limit`, `attendees_can_edit_answers` (default false), `answers_editable_until`. CHECKs: closes after it opens, each limit at least 1, no editing without a cut-off.
- `event_registration_forms`: one row per registration, with name, email, company, job role, industry and goals; the enums `INDUSTRY` and `EVENT_GOAL`.
- `orders.registration_form`: the buyer's form, kept until the payment writes the registration.
- `REFUND_REASON` gains `EVENT_CANCELLED`.

`EventQuestion` and `EventRegistrationAnswer` stay for registrations made before the form; nothing new is written to them.

**Code:** `src/modules/event/` (`event-ticket.controller.ts`, `event-ticket.service.ts`, `event-parts.ts`, `event-payments.service.ts`, `event-registration-settings.service.ts`, `event-registration-form.service.ts`, `registration-form.ts`, `registration-window.ts`, `event-places.service.ts`, `event-order.controller.ts`, `event-order.service.ts`, `event-organizer-access.service.ts`) and `src/modules/payments/`.

## How it works

- **Who may.** One question for every organizer route: is the caller on the events team of the company the event belongs to? The access engine answers it; a door scanner is not ([[D-75 Three team roles across all company events]]). Reads work on a draft or an ended event; a change to one that is over is refused.
- **A level.** Prices are decimal strings, one currency per event. An early bird is a lower price with an end that is ahead and no later than the event's. From that end on, the full price is shown, sorted by and charged everywhere in the app; an order already placed keeps its price, and an upgrade costs the difference of the two prices of the moment. What a level includes is chosen among the event's own parts: the talks of each day, the exhibitor floor, the workshops, each lounge, each other session. The choice opens the sessions that exist at that moment.
- **A place** is taken by a registration, or by a paid team seat nobody is on yet. A cancelled registration and a refunded order give theirs back. A level is sold out when marked so or full; with a total capacity, every level also reads sold out once the event is full.
- **The form** is fixed: full name and email are asked, company, role, industry and goals are optional. It is stored as sent; nothing is read from the profile. Only the attendee and the organizer's team read it ([[D-43 An organizer sees only what the attendee gave at registration]]).
- **The window** is asked on a free registration, on an order for a ticket and again when it is paid. With no opening it is open since the event was published; with no closing, until the event ends.
- **The limits.** The total capacity cannot be set below the places taken. The limit per person counts the seats a buyer already paid for and were not refunded. The licence's attendee limit is asked at the same moments, over every event of the company, with the event and then the licence locked, so two people cannot both take the last place ([[D-78 Licences in the first release]]).
- **Editing answers** needs the organizer's switch and a cut-off no later than the event's start. After it, only the team can correct.
- **Orders.** The Orders tab lists what was paid, for at least one ticket level or an upgrade. A second seat makes it a team booking. The buyer is shown by the name and email they registered with; a teammate only once on a seat.
- **Payments.** Every order is simulated until a provider is connected; paid levels are off sale in production ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- **A refund** is always in full. The order reads Refunded, its registrations are cancelled, its places go back on sale, and an audit line is written. The organizer's stops when the event starts ([[D-54 The organizer refunds in full until the event starts]]); a cancelled event and a take-down have no such limit.
- **The pass** shows what was paid for the level held: the ticket and its upgrades, one seat's price in a team booking, in the order's currency. With no paid order it shows the level's price of the moment; a stand's team member has none.
- **The event's settings decide what exists** ([[BD-53 Event Settings & Templates Backend Delivery|BD-53]]). The levels, their parts and the orders need the Tickets module, the registration settings need Registration form: while it is off they answer 404 `E_EVENT_MODULE_01`. A new event is Free RSVP, so **it has no Tickets until its access is changed**. Registering and ordering are refused with 409 `E_EVENT_REGISTRATION_06` where the access takes no registration. A free event with no levels takes registrations without a `levelId`, up to its total capacity.
- **An event staff paused or took down** answers 404 `E_EVENT_01` to the app: nobody registers, orders or pays. After a resume the same order can be paid.

### What exists

- S1, S2: the levels list, the parts, adding a level.
- S3: the fixed form and its two lists, stored per registration, free or paid.
- S4: the environment and payments status; the simulated checkout on development and staging.
- S5, S6: the orders list with its chips, the tiles, one order with a line per seat, single and team told apart; the refund.
- S10: the window, the total capacity, the limit per person, the licence's attendee limit.
- S12: the organizer's switch and cut-off; the attendee reads and edits their own answers.
- S16: Cancel the event with its refunds, through Event Setup's route.

### Gaps

Against [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] as approved 2026-12-22 and [[S-121 Tickets & Registration Story|S-121]]:

- S1 · a level has no on-sale window of its own; only its status and whether this build sells it.
- S1 · a level "given by your team only" cannot be made or stored; the kind `TEAM_ONLY` is declared and never sent.
- S2 · Analytics and the event's report still show the early-bird price after its end ([[F-51 Event Analytics & Reports]]).
- S3 · Smart Match does not read industry or goal ([[F-36 Gemma AI]]).
- S6 · team invitations do not exist, so a seat nobody is on is only `NOT_ACCEPTED`: no waiting or freed state, no sent, freed-on or booker's deadline date. No route puts a teammate on a seat or releases one ([[D-53 A freed team seat is reassigned or released and refunded]]).
- S10 · at the licence's attendee limit the app's tickets screen does not show the event as full; registering and ordering are refused with `E_LICENCE_06`.
- S16 · nobody is told: no email service exists, and no notice is written in the app ([[D-71 Event messages go by email only]]).
- S16 · the counts for the confirm are not exact: the tiles' `orders` includes refunded orders, and an order of sessions alone is refunded by the cancel but counted nowhere.
- S16 · the server accepts a cancel after the event has started, and with nobody registered; FR-47 asks 409 for both.
- S1, S10 · on an event staff took down, adding a level and saving the settings are still accepted; Event Setup refuses such changes.
- S5 · a refund leaves the attendee's Event Ring as it is and tells nobody; D-54 says the person is removed from it and told by email and in the app.

## Log

- 2026-12-04 · `in-progress`: [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] approved by khaled; gaps listed against S-121 · `/backend`
- 2026-12-22 · the first part merged to the backend's `main` (`cbcdb91`, branch `BD-47/event/tickets-registration`); [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] approved again by khaled with the fixed form, the limits and Cancel event; the note stays `in-progress` for them · `/backend`
- 2026-12-28 · merged to the backend's `main` (`929242b`, pushed) · S-121 S3 the fixed form, S5 and S6 team orders and refunds, S10 the window and the limits, S12 editing answers, S16 the refunds of Cancel the event · BI-32 written · `/backend`
- 2026-12-28 · merged to the backend's `main` (`997fe14`; `4ef4918`, `c786c39`, no migration) · S2 the full price is back once an early bird ends, shown and charged; the pass shows what was paid; the levels, orders and registration follow the event's settings ([[BD-53 Event Settings & Templates Backend Delivery|BD-53]]). Written up 2026-12-30 · `/backend`
- 2026-12-30 · flagged [[S-121 Tickets & Registration Story]]: S2 the full price is back, shown and charged, once an early bird ends (main ca2d955), which closes that open point of the 2026-12-28 flag; a new event is Free RSVP, so it has no ticket levels until its access is changed. For /pm
