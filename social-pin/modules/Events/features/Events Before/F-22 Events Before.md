---
id: F-22
type: feature
module: events
feature: events-before
screens: [s48, s49, s50, s51, s52]
related: ["F-11 Rings"]
created: 2026-10-15
updated: 2026-12-01
tags: [feature, module/events]
---

# Events Before

> ⚠ Affected by [[D-53 A freed team seat is reassigned or released and refunded]] (2026-12-01): a team booking's seat is freed when the teammate declines or the invitation expires unanswered (7 days, never later than 3 days before the event); the booker may reassign it or release it (refunded, back on sale); released automatically after 3 days, never later than 1 day before. For /pm: the Decisions list

**Backend:** Partial: the reads (S1–S3, S5) and the free RSVP with the Event Ring (S6, S8) on the backend's local `main` @ `01de38d`, not pushed; pay (S7) and team booking (S4) not built ([[BD-22 Events Before Backend Delivery|BD-22]]) · **Module:** [[M-05 Events Module|Events]]

**Layers:** [[S-49 Events Before Story|Story]] · [[FR-22 Events Before Frontend Requirements|Frontend Requirements]] · [[BD-22 Events Before Backend Delivery|Backend Delivery]] · [[BI-22 Events Before Backend Integration|Backend Integration]] · [[FD-26 Events Before Frontend Delivery|Frontend Delivery]] · [[QB-22 Events Before QA Backend|QA Backend]] · [[Events Before QA Frontend|QA Frontend]]

Events list with filters and "your contacts are going" (s48), event landing page and schedule (s49), tickets, access levels, sub-events, sold out (s50), payment (s51), Event Ring granted on registration (s52).

**Organizer's side:** in [[M-10 Dashboard Module]] since 2026-11-30 (decided by Omar Fostok): the event's details, agenda and publishing in [[F-46 Event Setup & Publishing]], tickets, levels, capacity and registration questions in [[F-47 Tickets & Registration]]. This card keeps the app's side.

## Design reference

| Screen | Name | Note |
|---|---|---|
| [[Screen Index#s48|s48]] | Events tab |  |
| [[Screen Index#s49|s49]] | Event landing |  |
| [[Screen Index#s50|s50]] | Tickets & levels |  |
| [[Screen Index#s51|s51]] | Payment |  |
| [[Screen Index#s52|s52]] | Event Ring granted |  |

Wireframe brief sections: [[Wireframe Brief#Before-event journeys|§7 Before-event journeys]]

Prototype: `socialPin-design/.proto2.json` (screen ids above), click-through map in [[Navigation Map]], see [[Design Reference]].

## Work

One story per feature (since 2026-10-27): all of this feature's work is in [[S-49 Events Before Story]]. The tasks merged into it on 2026-10-27:

| Was | Title | Status then | Priority | Now in the story |
|---|---|---|---|---|
| T-033 | Events list, detail, schedule | To do | critical | S7 |
| T-034 | Tickets, packages, levels, sold-out | To do | critical | S8 |
| T-035 | Registration transaction with order and payment | Blocked | critical | S9 |

### Log of the merged tasks

- T-033 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-033 · 2026-10-18 · created as the backend half of T-033
- T-033 · 2026-10-18 · created as the frontend half of T-033
- T-034 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-034 · 2026-10-18 · created as the backend half of T-034
- T-034 · 2026-10-18 · created as the frontend half of T-034
- T-035 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-035 · 2026-10-18 · created as the backend half of T-035
- T-035 · 2026-10-18 · created as the frontend half of T-035

## Decisions

- [[ND-44 Payments until a Stripe account exists]] → [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] (decided 2026-11-30): free events (RSVP) are real; paid events go through a simulated checkout on development and staging, and read as not on sale in production until Stripe is connected ([[S-49 Events Before Story|S-49]] S2, S6, S7).

## Related

- [[F-21 Event Ring Auto-creation]]
- [[F-27 Payments & Orders]]
- [[F-23 Events During]]
- [[F-14 Connections]]
- [[F-39 Notifications]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
