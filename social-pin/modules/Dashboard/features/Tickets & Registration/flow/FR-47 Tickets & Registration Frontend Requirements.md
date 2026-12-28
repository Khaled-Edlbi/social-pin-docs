---
id: FR-47
type: frontend-requirements
module: dashboard
feature: tickets-registration
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-121 Tickets & Registration Story", "D-69 One registration form for every event", "F-36 Gemma AI", "F-27 Payments & Orders", "FR-27 Payments & Orders Frontend Requirements", "F-22 Events Before", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "D-43 An organizer sees only what the attendee gave at registration", "FR-46 Event Setup & Publishing Frontend Requirements", "FR-48 Attendees Frontend Requirements", "FR-54 Messages Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-28
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Tickets & Registration · Frontend Requirements

> Blocked by default until [[S-121 Tickets & Registration Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-47 Tickets & Registration]] · **Status:** Approved 2026-12-22 by khaled, brought to the approved S-121 and D-79 (the licence's attendee limit, Cancel the event offered once someone registered, no ticket for a sub-event; approved 2026-12-22 by Omar Fostok; S1–S6 first approved 2026-12-04 by khaled; S3 rewritten as the fixed form, S10, S12 and S16 added) · **Story:** [[S-121 Tickets & Registration Story]] · **Backend Integration:** [[BI-32 Tickets & Registration Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's ticket levels, registration form and orders need, and whether each need is met today. The screens are Organizer · Tickets & registration, Registration form, Orders and Ticket dialogs on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer). They have no ids in [[Screen Index]], so each section links its artboard. The app's tickets screen and its form ([[F-22 Events Before]]) read what is set here; the checkout and the order are [[FR-27 Payments & Orders Frontend Requirements|FR-27]]'s. Nothing here exists yet.

**Since 2026-12-22** (the story approved by Omar Fostok): the registration form is **one fixed form, the same for every event** ([[D-69 One registration form for every event]]). There is no "Add a question" and no question editor. S7–S9, S11 (the organizer's own questions), S13 add-ons, S14 donations, S15 timed entry, S17 payouts and S18 invoices are **later**: this list asks nothing for them. S10 (registration window), S12 (editing answers) and S16 (cancel the event and refund everyone) are in.

## Per screen

### [Organizer · Tickets & registration](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTickets): levels (S1, S4)

- Needs: the event's levels: id, name, kind (free RSVP, paid, exhibitor, given by the team only), price incl. tax, early-bird price and end, capacity, registered count, sold out, what it includes, label (none, popular), on-sale window. In production before Stripe, whether each is on sale in the app ("Open", "Not on sale yet"). The environment (development, staging, production) and whether Stripe is connected, for the notice of S4.
- Source today: not yet ([[S-121 Tickets & Registration Story|S-121]] S1, S4).

### [Organizer · Ticket dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTicketDialogs): Add a level (S2)

- Needs: the event's parts to tick for "What it includes" (talks per day, exhibitor floor, workshops, lounges, dinner…); create a level (name, paid or free, price incl. tax, capacity, early-bird price and end, includes, label).
- Source today: not yet (S2). Where the event's parts come from (a fixed list, or the event's agenda) is for the backend to say; a level **never sells a sub-event**: a sub-event's sign-up is free and covered by the main ticket ([[D-79 Sub-events in the first release]], [[FR-56 Sub-events Frontend Requirements|FR-56]]), so "What it includes" lists no sub-event.

### [Organizer · Registration form](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgForm): the form (S3)

- Needs: nothing to load for the form itself. It is fixed, so the client draws the five questions and the preview from its own copy: full name and email (always asked), company and role, industry, and "What do you want to get out of this event?" (optional).
- Needs from the server: **the industry list**, one choice, fixed and the same for the whole app: Technology, Finance, Health, Education, Retail, Food and hospitality, Manufacturing, Media and marketing, Government and nonprofit, Other; and **the goal choices**, several may be picked: meet people, find suppliers, learn, hire, invest. Each with a stable id and its label. They must be the same lists the app's form and Smart Match use ([[F-36 Gemma AI]], [[D-69 One registration form for every event]]).
- Only Smart Match reads industry and goal; nothing on the attendee side of the app shows them to other attendees. On the Dashboard the organizer sees them as answers on Attendees ([[FR-48 Attendees Frontend Requirements|FR-48]]).
- The app's side (filling the form in, with name, email, company and role prefilled from the account, and saving the answers per registration) is [[F-22 Events Before]]'s. The answers are what Attendees shows ([[FR-48 Attendees Frontend Requirements|FR-48]]).
- Source today: not yet (S3, [[D-69 One registration form for every event]]). The registration has no industry or goal field.

### [Organizer · Registration form](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgForm): registration window and editing answers (S10, S12)

- Needs, the window: opens and closes (date and time), the total capacity of the event, the limit per person, and "{n} of {total} registered"; save them. Before the window opens and after it closes, the app's tickets screen says so ([[F-22 Events Before]]).
- Needs, editing: whether attendees can edit their own answers in the app, and the cut-off date; save them. The team's correction of one attendee's answers is a row on [[FR-48 Attendees Frontend Requirements|FR-48]].
- Needs, the licence: on top of the event's capacity and limit per person, the **licence's attendee limit** counts registrations across the licence year on **all the company's events**; a cancellation frees the place. The registered count against it and whether it is reached, so the window says new registrations have stopped on every event of the company; the 80% and 100% warnings to the owner are [[FR-55 Licences Frontend Requirements|FR-55]] S3's ([[D-78 Licences in the first release]]).
- Source today: not yet (S10, S12).

### Cancel the event and refund everyone (S16)

- Needs: **Cancel the event**, one action, offered **once someone has registered** (before that the organizer unpublishes, [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] S6). It refunds every paid order in full (simulated until Stripe), tells everyone registered by email and in the app ([[FR-54 Messages Frontend Requirements]], [[D-71 Event messages go by email only]]), and makes the event Cancelled, read-only for good. For the confirm: how many people are registered, how many paid orders, and the total that goes back.
- Source today: not yet (S16, [[D-54 The organizer refunds in full until the event starts]]); each refund is [[FR-27 Payments & Orders Frontend Requirements|FR-27]]'s.

### [Organizer · Orders](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOrders) (S5, S6)

- Needs: the event's paid orders: id, when, booked by (name, email), level, seats, total, status (paid, refunded; simulated or real), single or team. The tiles: orders since, paid seats against capacity, total taken, team bookings. One order with its seats: for a team booking, each seat's state (the booker; accepted, with the date; invitation waiting, with sent and freed-on dates; freed, with what the booker can still do and until when; released and refunded). The teammate's name only once they accepted.
- Source today: not yet (S5, S6); the order and its refund are [[FR-27 Payments & Orders Frontend Requirements|FR-27]]'s, the team-seat rules [[D-53 A freed team seat is reassigned or released and refunded]], the refund [[D-54 The organizer refunds in full until the event starts]].

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The event's levels with prices, capacity, counts, includes, sale state | `GET /organizer/events/:eventId/levels` | ✅ | [[S-121 Tickets & Registration Story\|S-121]] S1 |
| The event's parts to include in a level | `GET /organizer/events/:eventId/level-parts` | ✅ | S2 |
| Create a level | `POST /organizer/events/:eventId/levels` | ✅ | S2 |
| Environment and whether Stripe is connected (for the S4 notice and the "In the app" column) | `GET /organizer/payments` | ✅ | S4, [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] |
| The industry list (ten, one choice) and the goal choices (five, several) of the fixed form, shared with the app and Smart Match | `GET /events/registration-form` | ✅ | S3, [[D-69 One registration form for every event\|D-69]] |
| The registration window, total capacity and limit per person: read, save | `GET`, `PATCH /organizer/events/:eventId/registration-settings` | ✅ | S10 |
| The licence's attendee limit: registrations across the licence year on all the company's events (a cancellation frees the place), reached or not; registration refused at the limit | `GET /businesses/:id/licence` | ✅ | S10, [[D-78 Licences in the first release\|D-78]] |
| Attendees may edit their own answers, and the cut-off: read, save | `GET`, `PATCH /organizer/events/:eventId/registration-settings` | ✅ | S12 |
| Cancel the event: refund every paid order, email everyone, make it Cancelled; the counts for the confirm | `POST /organizer/events/:eventId/cancel` | ✅ | S16, [[D-54 The organizer refunds in full until the event starts]] |
| The event's paid orders, filtered single or team, with tiles | `GET /organizer/events/:eventId/orders`, `GET /organizer/events/:eventId/orders/summary` | ✅ | S5 |
| One order with its seats and their states | `GET /organizer/events/:eventId/orders/:orderId` | ✅ | S5, S6, [[D-53 A freed team seat is reassigned or released and refunded]] |
| Refunded orders and seats, marked simulated until Stripe | `GET /organizer/events/:eventId/orders`, `GET /organizer/events/:eventId/orders/:orderId` | ✅ | S5, [[D-54 The organizer refunds in full until the event starts]] |

The old "Registration questions: list, add" row is gone: there are no organizer questions until the later parts (D-69).

## Behaviour expectations

- Amounts: show the server's currency and amounts, never computed on the client; every simulated amount carries "Simulated · no money moved" (S4).
- The form: drawn by the client and the same for every event; the only data are the two choice lists, cached for long.
- Refetch / realtime: none; levels and orders refetch on open and after a change; the registered counts are as of the last read.
- Cancel the event: one request in flight, after a confirm that names the people, orders and total; on success the event reads Cancelled everywhere and its screens go read-only.
- Caching keys: `event:{id}:levels`, `event:{id}:parts`, `form:choices` (industries and goals), `event:{id}:registration-window`, `event:{id}:answer-editing`, `event:{id}:orders:{filter}`, `order:{id}` (shared with [[FR-27 Payments & Orders Frontend Requirements|FR-27]]), `platform:payments` (environment and Stripe connected).
- Pagination / ordering: orders newest first, paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`) with `meta.total` for the count line; levels in the organizer's order.
- Privacy: a teammate's name shows only once they accepted; the order shows nothing of anyone's profile ([[D-43 An organizer sees only what the attendee gave at registration]]).

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not on the event's team | to be defined by [[S-121 Tickets & Registration Story\|S-121]] S1 | Back to the workspace chooser |
| 400 invalid level (price, capacity, early-bird after the end) | to be defined by S2 | The field's error under it |
| 400 a window that closes before it opens, a capacity below the registered count, a limit under 1 | to be defined by S10 | The field's error under it |
| 400 a cut-off after the event's start | to be defined by S12 | The field's error under it |
| 409 change to an ended or cancelled event | to be defined by S1, S16 | Refetch, show it read-only |
| 409 cancel an event that has started, ended or is already cancelled, or that nobody has registered for | to be defined by S16 | Refetch the event |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card. Social Pin's fee on paid tickets is still open on [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]; no row shows a fee until it is decided.
- The orders, their refunds and S16 wait on the order and refund in [[FR-27 Payments & Orders Frontend Requirements|FR-27]].
- S16 is limited to before the event starts ([[D-54 The organizer refunds in full until the event starts]]); what cancelling does after it starts is not written in the story.

## Sign-off

- Approved by: khaled · on: 2026-12-04 (S1–S6 as written then)
- 2026-12-22 · set 📨 ready again by the frontend: S3 is the one fixed form (D-69); S10, S12 and S16 added; waiting on the backend's review
- 2026-12-22 · still 📨 ready: S3's fixed industry list of ten and the five goal choices, used only by Smart Match (D-69); S2's parts never a sub-event (D-77); the D-69 flag cleared
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-121 and D-79: S2 a level never sells a sub-event; S10 the licence's attendee limit across the licence year on all events, a cancellation frees the place (warnings on FR-55); S16 offered once someone has registered, the email and the app tell everyone; the D-79 flag cleared; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-121 · the server also refuses a door scanner on these routes (S-124 S3, D-75) · `/backend`
