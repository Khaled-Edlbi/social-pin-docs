---
id: BD-47
type: backend-delivery
module: dashboard
feature: tickets-registration
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-47 Tickets & Registration Frontend Requirements"]
affects: ["backend-integration"]
related: ["BD-46 Event Setup & Publishing Backend Delivery", "S-121 Tickets & Registration Story", "FR-47 Tickets & Registration Frontend Requirements", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "BD-27 Payments & Orders Backend Delivery", "BD-22 Events Before Backend Delivery"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Tickets & Registration · Backend Delivery

**Feature:** [[F-47 Tickets & Registration]] · **Status:** In progress · **Integration guide:** [[Tickets & Registration Backend Integration]] · **Requirements:** [[FR-47 Tickets & Registration Frontend Requirements]] · **QA:** [[Tickets & Registration QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] was approved; the first part, built to the story of that day, is on `main` since 2026-12-22 (merge `cbcdb91`).

## Endpoints, tables and code

**Endpoints** (on `main`, under `/organizer`): `GET /organizer/payments`; `GET` / `POST /organizer/events/:eventId/levels`, `GET …/level-parts`; `GET` / `POST …/questions` (the older model, replaced by the fixed form); `GET …/orders`, `…/orders/summary`, `…/orders/:orderId`. The app's levels, questions and registration routes are [[BD-22 Events Before Backend Delivery|BD-22]]'s.

**Tables / models:** `EventPackage`, `PackageEntitlement`, `EventQuestion`, `EventRegistrationAnswer`, `Order`, `OrderItem`, `Payment` exist.

**Code:** `src/modules/event/` and the commerce module of [[BD-27 Payments & Orders Backend Delivery|BD-27]] in the backend repository.

## How it works

Amounts and capacity are the server's; the organizer sees only what the attendee gave at registration ([[D-43 An organizer sees only what the attendee gave at registration]]).

### What exists

- The app's read side of levels and questions, and the registration.
- The organizer's levels (list, add, the parts to include), the payments status and the orders list, tiles and detail.

### Gaps

Against [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] as approved 2026-12-22:

- S3 · the one fixed form in place of the organizer's questions ([[D-69 One registration form for every event]]) → [[S-121 Tickets & Registration Story|S-121]].
- S5, S6 · a team order is not told from a single one (checkout writes one line per seat, the organizer's reads look for a quantity above 1), and an order's detail shows only the booker's seat ([[D-53 A freed team seat is reassigned or released and refunded]]).
- S10 · the registration window, the event's total and per-person limits, the licence's attendee limit ([[D-78 Licences in the first release]]).
- S12 · changing answers until the cut-off. S16 · Cancel event with its refunds, email and notice ([[D-54 The organizer refunds in full until the event starts]]).
- The [[Tickets & Registration Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] approved by khaled; gaps listed against S-121 · `/backend`
- 2026-12-22 · the first part merged to the backend's `main` (`cbcdb91`, branch `BD-47/event/tickets-registration`); [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] approved again by khaled with the fixed form, the limits and Cancel event; the note stays `in-progress` for them · `/backend`
