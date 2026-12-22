---
id: D-79
type: decision
status: decided
features: [event-page, event-settings, sub-events]
decision: ND-79
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["F-63 Sub-events", "F-52 Event Settings & Templates", "F-53 Event Page & Sharing", "F-46 Event Setup & Publishing", "F-47 Tickets & Registration", "D-77 Sub-events come later", "D-55 One level of events only", "S-126 Event Settings & Templates Story", "FR-52 Event Settings & Templates Frontend Requirements", "S-127 Event Page & Sharing Story", "FR-47 Tickets & Registration Frontend Requirements"]
related: ["ND-79 Revisit sub-events in the first release", "ND-77 Sub-events in the first release", "D-45 Each attendee owns their own Event Ring"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-79 · Sub-events in the first release

**Answers:** [[ND-79 Revisit sub-events in the first release]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-63 Sub-events]] · **Replaces:** [[D-77 Sub-events come later]]

> This card is the answer to [[ND-79 Revisit sub-events in the first release]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes.

## What was decided

Option 1: **sub-events are in the first release**, in a new Dashboard feature, [[F-63 Sub-events]] (release MVP). This replaces [[D-77 Sub-events come later]].

- A sub-event is **a panel, show or forum inside the event**, with its **own name, time, place and speakers**, and an **optional own sign-up with a capacity**.
- The **ticket, check-in and the Event Ring stay the main event's** ([[D-55 One level of events only]]). A sub-event **never has its own Ring, ticket or payment**.

## Why

The owner's word, 2026-12-22: events like the Damascus City Programme hold panels, shows and forums that people reserve, and the design already draws them. Keeping the ticket, check-in and Ring on the main event keeps one event one event.

## What it changes

- [[F-63 Sub-events]]: the new feature, release MVP, depending on [[F-46 Event Setup & Publishing]] and [[F-48 Attendees]].
- [[D-77 Sub-events come later]]: replaced by this card.
- [[D-55 One level of events only]]: stands; its sub-events are back in the first release.
- [[F-52 Event Settings & Templates]], [[S-126 Event Settings & Templates Story]] and [[FR-52 Event Settings & Templates Frontend Requirements]]: the Sub-events module is offered again as an MVP switch (`/pm`, `/frontend`).
- [[F-53 Event Page & Sharing]] and [[S-127 Event Page & Sharing Story]]: the page shows the sub-events with the agenda (`/pm`).
- [[F-47 Tickets & Registration]] and [[FR-47 Tickets & Registration Frontend Requirements]]: a ticket level never sells a sub-event; its sign-up is free and within the main ticket (`/frontend`).
- [[F-46 Event Setup & Publishing]]: a sub-event's speakers are the event's speakers.

## Answered since (2026-12-22, Omar Fostok)

- **No waiting list:** a full sub-event shows **Full** and takes no more sign-ups.
- **No check-in of its own:** only the main event's check-in; the **Attended column is dropped** ([[S-130 Sub-events Story]]).
- **For an event with no end date, a sub-event may fall on any day the event is open** ([[D-68 An event may have no end date]]).

## Still open

- Nothing on this card.

## Log

- 2026-12-22 · raised and decided in one step on Omar Fostok's word; replaces D-77 · `/owner`
- 2026-12-22 · flagged [[S-126 Event Settings & Templates Story]]: sub-events are in the first release: the Sub-events module is an MVP switch again (S4); F-63 holds the feature. For /pm
- 2026-12-22 · flagged [[FR-52 Event Settings & Templates Frontend Requirements]]: sub-events are in the first release: the Sub-events module is an MVP switch again. For /frontend
- 2026-12-22 · flagged [[S-127 Event Page & Sharing Story]]: the page shows the event's sub-events with the agenda (F-63). For /pm
- 2026-12-22 · flagged [[FR-47 Tickets & Registration Frontend Requirements]]: a ticket level never sells a sub-event; a sub-event's sign-up is free and within the main ticket (F-63). For /frontend
- 2026-12-22 · flagged [[D-55 One level of events only]]: sub-events are in the first release again (F-63): a panel, show or forum inside the event; never its own Ring, ticket or payment
- 2026-12-22 · flagged [[S-130 Sub-events Story]]: No waiting list: a full sub-event shows Full; no own check-in, the Attended column is dropped; for an open-ended event, any day it is open. For /pm
- 2026-12-22 · flagged [[FR-56 Sub-events Frontend Requirements]]: Full instead of a waiting list; drop the Attended column; any day of an open-ended event. For /frontend
