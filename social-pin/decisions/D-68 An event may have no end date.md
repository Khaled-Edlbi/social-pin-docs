---
id: D-68
type: decision
status: decided
features: [event-setup, event-settings, event-analytics, messages, event-ring-auto, events-during, post-event]
decision: ND-68
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["F-46 Event Setup & Publishing", "S-120 Event Setup & Publishing Story", "F-52 Event Settings & Templates", "F-51 Event Analytics & Reports", "S-125 Event Analytics & Reports Story", "F-55 Messages", "F-21 Event Ring Auto-creation", "S-47 Event Ring Auto-creation Story", "F-23 Events During", "S-53 Events During Story", "F-25 Post-Event"]
related: ["ND-68 Events with no end date", "D-45 Each attendee owns their own Event Ring", "D-71 Event messages go by email only"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-68 · An event may have no end date

**Answers:** [[ND-68 Events with no end date]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-46 Event Setup & Publishing]]

> This card is the answer to [[ND-68 Events with no end date]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-68 Events with no end date]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- An event may have **no end date**. It stays **open until the organizer closes it**; closing it is what ends it.
- For each attendee, the **Event Ring, event mode and the visitor's code stay active** until that person **leaves** the event or the event **closes**, whichever comes first.
- **Reminders go only before the opening**; nothing is scheduled against an end that does not exist.
- The **final report** is made **when the organizer closes** the event.
- **Ruled out:** an automatic close after a fixed time (option 2); requiring an end date (option 3).

## Why

- On Omar Fostok's word, 2026-12-22 (the event decisions of 22 Dec 2026).
- Some events are places more than dates (a community space, a running exhibition); forcing an invented end date would close their Rings and codes too early.

## What it changes

- [[F-46 Event Setup & Publishing]] and [[S-120 Event Setup & Publishing Story]]: the end date is optional; an event with none gets a **Close event** action, and closing it moves it to ended (`/pm`).
- [[F-52 Event Settings & Templates]]: "no end date" is one of the event's settings.
- [[F-21 Event Ring Auto-creation]] and [[S-47 Event Ring Auto-creation Story]]: the Event Ring lasts until the person leaves or the event closes ([[D-45 Each attendee owns their own Event Ring]] stands).
- [[F-23 Events During]] and [[S-53 Events During Story]]: event mode and the visitor's code stay active for the same span.
- [[F-55 Messages]]: reminders only before the opening; the organizer-email limit for an event with no end date is in [[D-71 Event messages go by email only]].
- [[F-51 Event Analytics & Reports]] and [[S-125 Event Analytics & Reports Story]]: the final report is made on close.
- [[F-25 Post-Event]]: the after-event part starts when the event closes, or for one person when they leave.

## Answered since (2026-12-22, Omar Fostok)

- **While an event with no end date is open, its analytics are live and can be read**; the **final report is made when it closes** ([[F-51 Event Analytics & Reports]], [[S-125 Event Analytics & Reports Story]] S4).
- **A closed event can't be reopened** ([[S-120 Event Setup & Publishing Story]] S16).
- **A sub-event of an open-ended event may fall on any day the event is open** ([[S-130 Sub-events Story]]).

## Still open

- What "leaving" an event is in the app (a button, or leaving the Event Ring) is [[F-23 Events During]]'s to say.

## Log

- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: an event may have no end date: open until the organizer closes it; Event Ring, event mode and the visitor's code active until the person leaves or the event closes; reminders only before the opening; final report on close
- 2026-12-22 · flagged [[S-125 Event Analytics & Reports Story]]: an event may have no end date: open until the organizer closes it; Event Ring, event mode and the visitor's code active until the person leaves or the event closes; reminders only before the opening; final report on close
- 2026-12-22 · flagged [[S-47 Event Ring Auto-creation Story]]: an event may have no end date: open until the organizer closes it; Event Ring, event mode and the visitor's code active until the person leaves or the event closes; reminders only before the opening; final report on close
- 2026-12-22 · flagged [[S-53 Events During Story]]: an event may have no end date: open until the organizer closes it; Event Ring, event mode and the visitor's code active until the person leaves or the event closes; reminders only before the opening; final report on close
- 2026-12-22 · flagged [[FR-46 Event Setup & Publishing Frontend Requirements]]: an event may have no end date: open until the organizer closes it; Event Ring, event mode and the visitor's code active until the person leaves or the event closes; reminders only before the opening; final report on close
- 2026-12-22 · flagged [[FR-51 Event Analytics & Reports Frontend Requirements]]: an event may have no end date: open until the organizer closes it; Event Ring, event mode and the visitor's code active until the person leaves or the event closes; reminders only before the opening; final report on close
- 2026-12-22 · flagged [[F-25 Post-Event]]: when an event with no end date closes, the app asks each person to keep, merge or let go of their Event Ring
- 2026-12-22 · flagged [[S-118 Organizers & Events Oversight Story]]: events with no end date: the admin's events list shows them open, with no end, until the organizer closes them. For /pm
- 2026-12-22 · flagged [[S-125 Event Analytics & Reports Story]]: S4: while an event with no end date is open its analytics are live and readable; the final report is made when it closes. For /pm
- 2026-12-22 · flagged [[FR-51 Event Analytics & Reports Frontend Requirements]]: while an event with no end date is open its analytics are live and readable; the final report is made when it closes. For /frontend
- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: S16: a closed event can't be reopened. For /pm
