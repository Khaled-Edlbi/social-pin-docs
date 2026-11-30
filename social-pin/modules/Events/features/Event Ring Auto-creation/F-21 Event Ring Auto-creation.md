---
id: F-21
type: feature
module: events
feature: event-ring-auto
screens: [s52]
related: ["F-12 View As & Pin Views"]
created: 2026-10-15
updated: 2026-11-30
tags: [feature, module/events]
---

# Event Ring Auto-creation

> ⚠ Affected by [[D-45 Each attendee owns their own Event Ring]] (2026-11-30): the Event Ring is the attendee's own, a temporary EVENT Ring created by the registration (a free RSVP or a succeeded payment, simulated or real), its window the event's dates; the organizer is linked by the registration, never a member. For /pm: the Decisions list

> ⚠ Affected by [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] (2026-11-30): a simulated payment (development and staging, until Stripe) grants the registration and the Event Ring as a real payment would. For /pm

> ⚠ Affected by [[S-69 Payments & Orders Story]] (2026-10-25): when the registration carries a payment, the Ring on s52 is granted only after the payment is succeeded, never on pending or failed (S3, S4).

**Backend:** Partial (needs more) · **Module:** [[M-05 Events Module|Events]]

**Layers:** [[S-47 Event Ring Auto-creation Story|Story]] · [[FR-21 Event Ring Auto-creation Frontend Requirements|Frontend Requirements]] · [[BD-21 Event Ring Auto-creation Backend Delivery|Backend Delivery]] · [[Event Ring Auto-creation Backend Integration|Backend Integration]] · [[Event Ring Auto-creation Frontend Delivery|Frontend Delivery]] · [[Event Ring Auto-creation QA Backend|QA Backend]] · [[Event Ring Auto-creation QA Frontend|QA Frontend]]

The `EVENT` Ring type exists and is rejected on manual create; nothing creates one when a registration succeeds (s52 "Event Ring granted").

**Organizer's side:** in [[M-10 Dashboard Module]] since 2026-11-30 (decided by Omar Fostok): the event an Event Ring comes from is set up in [[F-46 Event Setup & Publishing]]. This card keeps the app's side.

## Design reference

| Screen | Name | Note |
|---|---|---|
| [[Screen Index#s52|s52]] | Event Ring granted |  |

Wireframe brief sections: [[Wireframe Brief#Tickets, access levels, RSVP, payment|§7.3 Tickets, access levels, RSVP, payment]], [[Wireframe Brief#In-event hub|§8.1 In-event hub]]

Prototype: `socialPin-design/.proto2.json` (screen ids above), click-through map in [[Navigation Map]], see [[Design Reference]].

## Work

One story per feature (since 2026-10-27): all of this feature's work is in [[S-47 Event Ring Auto-creation Story]]. The tasks merged into it on 2026-10-27:

| Was | Title | Status then | Priority | Now in the story |
|---|---|---|---|---|
| T-011 | Create the Event Ring on registration | Blocked | critical | S6 |

### Log of the merged tasks

- T-011 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-011 · 2026-10-18 · created as the backend half of T-011

## Related

- [[F-11 Rings]]
- [[F-22 Events Before]]
- [[F-23 Events During]]
- [[F-25 Post-Event]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
