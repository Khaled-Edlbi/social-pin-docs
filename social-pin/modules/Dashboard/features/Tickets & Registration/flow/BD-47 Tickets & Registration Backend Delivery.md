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
updated: 2026-12-04
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Tickets & Registration · Backend Delivery

**Feature:** [[F-47 Tickets & Registration]] · **Status:** In progress · **Integration guide:** [[Tickets & Registration Backend Integration]] · **Requirements:** [[FR-47 Tickets & Registration Frontend Requirements]] · **QA:** [[Tickets & Registration QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] was approved; nothing of the organizer's side is on `main` yet.

## Endpoints, tables and code

**Endpoints:** none of the organizer's yet. The app's levels, questions and registration routes are [[BD-22 Events Before Backend Delivery|BD-22]]'s.

**Tables / models:** `EventPackage`, `PackageEntitlement`, `EventQuestion`, `EventRegistrationAnswer`, `Order`, `OrderItem`, `Payment` exist.

**Code:** `src/modules/event/` and the commerce module of [[BD-27 Payments & Orders Backend Delivery|BD-27]] in the backend repository.

## How it works

Not built. Amounts and capacity are the server's; the organizer sees only what the attendee gave at registration ([[D-43 An organizer sees only what the attendee gave at registration]]).

### What exists

- The app's read side of levels and questions, and the registration.

### Gaps

Every row of [[FR-47 Tickets & Registration Frontend Requirements|FR-47]]:

- S1, S2 · the event's levels with prices, capacity, counts, includes, sale state; the parts to include; create a level → [[S-121 Tickets & Registration Story|S-121]].
- S3 · registration questions: list, add.
- S4 · the environment and whether Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- S5, S6 · the event's paid orders, single or team, with tiles; one order with its seats; refunded orders and seats marked simulated ([[D-53 A freed team seat is reassigned or released and refunded]], [[D-54 The organizer refunds in full until the event starts]]); the orders come from [[BD-27 Payments & Orders Backend Delivery|BD-27]].
- An ended event refuses changes.
- The [[Tickets & Registration Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] approved by khaled; gaps listed against S-121 · `/backend`
