---
id: F-63
type: feature
module: dashboard
feature: sub-events
priority: high
release: mvp
screens: []
depends: ["F-46 Event Setup & Publishing", "F-48 Attendees"]
affects: ["F-52 Event Settings & Templates", "F-53 Event Page & Sharing", "F-47 Tickets & Registration", "F-50 Check-in", "F-22 Events Before"]
related: ["D-79 Sub-events in the first release", "D-77 Sub-events come later", "D-55 One level of events only", "D-45 Each attendee owns their own Event Ring"]
created: 2026-12-22
updated: 2026-12-22
tags: [feature, module/dashboard, priority/high, release/mvp]
---

# Sub-events

**Backend:** in progress · **Priority:** High · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]]

**Layers:** [[S-130 Sub-events Story|Story]] · [[FR-56 Sub-events Frontend Requirements|Frontend Requirements]] · [[BD-58 Sub-events Backend Delivery|Backend Delivery]] · [[Sub-events Backend Integration|Backend Integration]] · [[Sub-events Frontend Delivery|Frontend Delivery]] · [[Sub-events QA Backend|QA Backend]] · [[Sub-events QA Frontend|QA Frontend]]

A **sub-event** is a panel, a show or a forum **inside an event**, with its own name, time, place and speakers ([[D-79 Sub-events in the first release]]). It can have **its own sign-up with a capacity**, for a part people must reserve. It is still part of the one event: the **ticket, the check-in and the Event Ring stay the main event's** ([[D-55 One level of events only]]). It is a module of the event the organizer switches on ([[F-52 Event Settings & Templates]]).

## Design reference

| Screen | Name | Note |
|---|---|---|
| [Organizer · Sub-events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSubEvents) | The event's sub-events | list, add, sign-up and capacity |

No ids in [[Screen Index]]: the Dashboard design's artboards are linked by name.

## Product rules

- A sub-event is **inside one event**: a panel, show or forum with its **own name, time, place and speakers**.
- It may have an **optional own sign-up with a capacity**; only people registered for the main event can sign up.
- The **ticket, check-in and the Event Ring stay the main event's**: a sub-event **never has its own Ring, ticket or payment** ([[D-55 One level of events only]], [[D-45 Each attendee owns their own Event Ring]]).
- It is a module of the event, switched on by the organizer ([[F-52 Event Settings & Templates]]); switched off, its sub-events are archived, never deleted.
- The event page lists the sub-events with the agenda ([[F-53 Event Page & Sharing]]).

## Decisions

- [[ND-77 Sub-events in the first release]] → [[D-77 Sub-events come later]] (decided 2026-12-22): **replaced** by D-79.
- [[ND-79 Revisit sub-events in the first release]] → [[D-79 Sub-events in the first release]] (decided 2026-12-22): sub-events in the first release, as above.

## Related

- [[F-46 Event Setup & Publishing]] — the event it sits in; its speakers come from the event's speakers.
- [[F-48 Attendees]] — who signed up for a sub-event, among the event's attendees.
- [[F-52 Event Settings & Templates]] — the Sub-events module.
- [[F-53 Event Page & Sharing]] — the page shows the sub-events.
- [[F-47 Tickets & Registration]] — no ticket or payment of its own: the main event's ticket covers it.
- [[F-50 Check-in]] — one check-in, the main event's.
- [[F-22 Events Before]] — the attendee signs up for a sub-event in the app.

Project context: [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-22 · created on Omar Fostok's word, release MVP, from [[D-79 Sub-events in the first release]] · `/owner`
