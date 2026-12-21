---
id: F-46
type: feature
module: dashboard
feature: event-setup
screens: []
owner: "Omar Fostok"
depends: ["F-45 Organizer Account & Team"]
affects: ["F-47 Tickets & Registration", "F-49 Exhibitors & Booths"]
related: ["F-22 Events Before", "F-21 Event Ring Auto-creation"]
created: 2026-11-30
updated: 2026-11-30
tags: [feature, module/dashboard]
---

# Event Setup & Publishing

**Backend:** not started · **Priority:** — · **Release:** — · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-120 Event Setup & Publishing Story|Story]] · [[FR-46 Event Setup & Publishing Frontend Requirements|Frontend Requirements]] · [[BD-46 Event Setup & Publishing Backend Delivery|Backend Delivery]] · [[Event Setup & Publishing Backend Integration|Backend Integration]] · [[Event Setup & Publishing Frontend Delivery|Frontend Delivery]] · [[Event Setup & Publishing QA Backend|QA Backend]] · [[Event Setup & Publishing QA Frontend|QA Frontend]]

An approved organizer's team creates an event: its details, venue, dates, agenda and speakers. The event moves through **draft**, **published** and **ended**; only a published event is seen by people in the app, where [[F-22 Events Before]] shows it. This is the organizer's side of what the app's event pages display.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. What the app shows of an event: [[F-22 Events Before]] (s48, s49).

## Product rules

- An event is draft, published or ended; a draft is seen only by the organizer's team.
- Staff can pause or take down any event ([[F-44 Organizers & Events Oversight]]).

## Decisions

- [[ND-45 Who owns the Event Ring]] → [[D-45 Each attendee owns their own Event Ring]] (decided 2026-11-30): an event is tied to its attendees by their registrations; each attendee owns their own Event Ring, and the organizer never reads it.

## Related

- [[F-45 Organizer Account & Team]] — the team that sets the event up.
- [[F-22 Events Before]] — the app's events list and landing page show what is set up here.
- [[F-21 Event Ring Auto-creation]] — the Event Ring that comes with an event.
- [[F-47 Tickets & Registration]], [[F-49 Exhibitors & Booths]] — set up on the event created here.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-11-30 · created on Omar Fostok's word, with the Dashboard's Organizer Workspace features
