---
id: F-21
type: feature
module: events
feature: event-ring-auto
screens: [s52]
related: ["F-12 View As & Pin Views"]
created: 2026-10-15
updated: 2026-12-01
tags: [feature, module/events]
---

# Event Ring Auto-creation

> ⚠ Affected by [[D-52 Each stand team member gets their own Event Ring and pass]] (2026-11-30): an exhibitor registration (a stand team member, no ticket bought) also makes that member's own Event Ring and pass, level "Exhibitor · {company}". For /pm: the Decisions list

**Backend:** Partial (the attendee's own Event Ring, made in the free RSVP `POST /events/:id/registrations`, `eventRingId` on its answer and on `GET /events/:id`, on backend `main` `01de38d`, local, not pushed; after a paid registration not built; three entries pending on [[BD-21 Event Ring Auto-creation Backend Delivery]]) · **Module:** [[M-05 Events Module|Events]]

**Layers:** [[S-47 Event Ring Auto-creation Story|Story]] · [[FR-21 Event Ring Auto-creation Frontend Requirements|Frontend Requirements]] · [[BD-21 Event Ring Auto-creation Backend Delivery|Backend Delivery]] · [[BI-25 Event Ring Auto-creation Backend Integration|Backend Integration]] · [[FD-25 Event Ring Auto-creation Frontend Delivery|Frontend Delivery]] · [[QB-23 Event Ring Auto-creation QA Backend|QA Backend]] · [[Event Ring Auto-creation QA Frontend|QA Frontend]]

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

## Decisions

- [[ND-45 Who owns the Event Ring]] → [[D-45 Each attendee owns their own Event Ring]] (decided 2026-11-30): the attendee owns the Event Ring, a temporary `EVENT` Ring made by the registration, its window the event's dates; the organizer is tied by the registration, never a member.
- [[ND-44 Payments until a Stripe account exists]] → [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] (decided 2026-11-30): a simulated payment on development and staging grants the registration and the Event Ring as a real one would.

## Related

- [[F-11 Rings]]
- [[F-22 Events Before]]
- [[F-23 Events During]]
- [[F-25 Post-Event]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
