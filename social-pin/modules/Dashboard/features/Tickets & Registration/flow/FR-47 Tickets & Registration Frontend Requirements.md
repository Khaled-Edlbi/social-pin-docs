---
id: FR-47
type: frontend-requirements
module: dashboard
feature: tickets-registration
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-121 Tickets & Registration Story", "F-27 Payments & Orders", "FR-27 Payments & Orders Frontend Requirements", "F-22 Events Before", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "D-43 An organizer sees only what the attendee gave at registration", "FR-46 Event Setup & Publishing Frontend Requirements", "FR-48 Attendees Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Tickets & Registration · Frontend Requirements

> ⚠ Affected by [[S-121 Tickets & Registration Story]] (2026-12-22): 22 Dec decisions: S3 is now the one fixed form (Organizer · Registration form), no Add a question; S10 and S12 drawn on that screen; S7-S9, S11, S13-S15, S17, S18 later. For /frontend

> ⚠ Affected by [[D-69 One registration form for every event]] (2026-12-22): one registration form: full name and email required; company and role, industry, goal optional; Smart Match uses industry and goal; organizer questions later; the Damascus event is free to join

> ⚠ Affected by [[S-121 Tickets & Registration Story]] (2026-12-09): S7-S18 added (question types, conditional and per-level questions, registration window, form library, edit answers, add-ons, donations, timed entry, cancel and refund everyone, payouts and fees, invoices); the story is back to draft. For /frontend

> Blocked by default until [[S-121 Tickets & Registration Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-47 Tickets & Registration]] · **Status:** Approved 2026-12-04 by khaled · **Story:** [[S-121 Tickets & Registration Story]] · **Backend Integration:** [[Tickets & Registration Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's ticket levels, registration questions and orders need, and whether each need is met today. The screens are Organizer · Tickets & registration, Orders and Ticket dialogs on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); they have no ids in [[Screen Index]], so each section links its artboard. The app's tickets screen ([[F-22 Events Before]]) reads what is set here; the checkout and the order are [[FR-27 Payments & Orders Frontend Requirements|FR-27]]'s. Nothing here exists yet.

## Per screen

### [Organizer · Tickets & registration](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTickets): levels (S1, S4)

- Needs: the event's levels: id, name, kind (free RSVP, paid, exhibitor, given by the team only), price incl. tax, early-bird price and end, capacity, registered count, sold out, what it includes, label (none, popular), on-sale window; in production before Stripe, whether each is on sale in the app ("Open", "Not on sale yet"); the environment (development, staging, production) and whether Stripe is connected, for the notice of S4.
- Source today: not yet ([[S-121 Tickets & Registration Story|S-121]] S1, S4).

### [Organizer · Ticket dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTicketDialogs): Add a level (S2)

- Needs: the event's parts to tick for "What it includes" (talks per day, exhibitor floor, workshops, lounges, dinner…); create a level (name, paid or free, price incl. tax, capacity, early-bird price and end, includes, label).
- Source today: not yet (S2). Where the event's parts come from (fixed list, or the agenda and lounges of the event) is for the backend to say.

### Registration questions (S3)

- Needs: the always-asked fields (full name, email: shown, not editable); the event's own questions: id, text, answer type (short text, one choice, several choices), choices, required; add a question.
- Source today: not yet (S3).

### [Organizer · Orders](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOrders) (S5, S6)

- Needs: the event's paid orders: id, when, booked by (name, email), level, seats, total, status (paid, refunded; simulated or real), single or team; the tiles (orders since, paid seats against capacity, total taken, team bookings); one order with its seats: for a team booking each seat's state (the booker, accepted with the date, invitation waiting with sent and freed-on dates, freed with what the booker can still do and until when, released and refunded), the teammate's name only once accepted.
- Source today: not yet (S5, S6); the order and its refund are [[FR-27 Payments & Orders Frontend Requirements|FR-27]]'s, the team-seat rules [[D-53 A freed team seat is reassigned or released and refunded]], the refund [[D-54 The organizer refunds in full until the event starts]].

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The event's levels with prices, capacity, counts, includes, sale state | — | ❌ | [[S-121 Tickets & Registration Story\|S-121]] S1 |
| The event's parts to include in a level | — | ❌ | S2 |
| Create a level | — | ❌ | S2 |
| Environment and whether Stripe is connected (for the S4 notice and the "In the app" column) | — | ❌ | S4, [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] |
| Registration questions: list, add | — | ❌ | S3, [[D-43 An organizer sees only what the attendee gave at registration]] |
| The event's paid orders, filtered single or team, with tiles | — | ❌ | S5 |
| One order with its seats and their states | — | ❌ | S5, S6, [[D-53 A freed team seat is reassigned or released and refunded]] |
| Refunded orders and seats, marked simulated until Stripe | — | ❌ | S5, [[D-54 The organizer refunds in full until the event starts]] |

## Behaviour expectations

- Amounts: show the server's currency and amounts, never computed on the client; every simulated amount carries "Simulated · no money moved" (S4).
- Refetch / realtime: none; levels and orders refetch on open and after a change; the registered counts are as of the last read.
- Caching keys: `event:{id}:levels`, `event:{id}:parts`, `event:{id}:questions`, `event:{id}:orders:{filter}`, `order:{id}` (shared with [[FR-27 Payments & Orders Frontend Requirements|FR-27]]), `platform:payments` (environment and Stripe connected).
- Pagination / ordering: orders newest first, paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`) with `meta.total` for the count line; levels in the organizer's order; questions in the order added.
- Privacy: a teammate's name shows only once they accepted; the order shows nothing of anyone's profile ([[D-43 An organizer sees only what the attendee gave at registration]]).

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not on the event's team | to be defined by [[S-121 Tickets & Registration Story\|S-121]] S1 | Back to the workspace chooser |
| 400 invalid level (price, capacity, early-bird after the end) | to be defined by S2 | The field's error under it |
| 400 a choice question with no choices | to be defined by S3 | The field's error under it |
| 409 change to an ended event | to be defined by S1 | Refetch, show it read-only |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card. Social Pin's fee on paid tickets is still open on [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]; no row shows a fee until it is decided.
- The orders and their refunds wait on the order and refund in [[FR-27 Payments & Orders Frontend Requirements|FR-27]].

## Sign-off

- Approved by: khaled · on: 2026-12-04
