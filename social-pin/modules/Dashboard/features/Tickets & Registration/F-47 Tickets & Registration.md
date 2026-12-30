---
id: F-47
type: feature
module: dashboard
feature: tickets-registration
release: mvp
screens: []
owner: "Omar Fostok"
depends: ["F-46 Event Setup & Publishing", "F-27 Payments & Orders"]
affects: ["F-48 Attendees"]
related: ["F-22 Events Before"]
created: 2026-11-30
updated: 2026-12-28
tags: [feature, module/dashboard, release/mvp]
---

# Tickets & Registration

> ⚠ Affected by [[D-54 The organizer refunds in full until the event starts]] (2026-12-04): a refunded order's seats go back to the level's capacity; Orders shows Refunded. For /pm: the Decisions list

**Backend:** S1–S6, S10, S12, S16 on `main` 2026-12-28, with gaps ([[BD-47 Tickets & Registration Backend Delivery|BD-47]], [[BI-32 Tickets & Registration Backend Integration|BI-32]]) · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-121 Tickets & Registration Story|Story]] · [[FR-47 Tickets & Registration Frontend Requirements|Frontend Requirements]] · [[BD-47 Tickets & Registration Backend Delivery|Backend Delivery]] · [[BI-32 Tickets & Registration Backend Integration|Backend Integration]] · [[Tickets & Registration Frontend Delivery|Frontend Delivery]] · [[QB-31 Tickets & Registration QA Backend|QA Backend]] · [[Tickets & Registration QA Frontend|QA Frontend]]

The organizer decides how people get into an event: free tickets (RSVP) and paid levels and packages, their prices, the capacity of each and when it is sold out, and the questions people answer when they register. The app's ticket and payment screens ([[F-22 Events Before]], s50, s51) show and sell what is set up here; payment itself is [[F-27 Payments & Orders]].

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. What the app shows: [[F-22 Events Before]] (s50 tickets and levels, s51 payment).

## Product rules

- A level with a capacity is sold out once it is full.
- The registration questions are the event's own, set by its organizer.

## Decisions

- [[ND-44 Payments until a Stripe account exists]] → [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] (decided 2026-11-30): free events are real; paid ones sell through a simulated checkout on development and staging, and are not on sale in production until Stripe is connected.
- [[ND-53 A team booking's freed seat]] → [[D-53 A freed team seat is reassigned or released and refunded]] (decided 2026-12-01): a team booking takes its seats from the level's capacity when paid; a freed seat the booker releases (or that is released automatically) is refunded and goes back on sale; on a free level it just goes back to the event.

## Related

- [[F-46 Event Setup & Publishing]] — the event the tickets belong to.
- [[F-27 Payments & Orders]] — how a paid ticket is paid for.
- [[F-22 Events Before]] — the app's side: tickets, levels, sold out and payment (its organizer side is here now).
- [[F-48 Attendees]] — the people who registered.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-11-30 · created on Omar Fostok's word, with the Dashboard's Organizer Workspace features
