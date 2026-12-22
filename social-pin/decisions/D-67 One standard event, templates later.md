---
id: D-67
type: decision
status: decided
features: [event-settings, event-setup]
decision: ND-67
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["F-52 Event Settings & Templates", "F-46 Event Setup & Publishing", "S-120 Event Setup & Publishing Story", "D-55 One level of events only"]
related: ["ND-67 One standard event or templates", "F-45 Organizer Account & Team"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-67 · One standard event, templates later

**Answers:** [[ND-67 One standard event or templates]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-52 Event Settings & Templates]], [[F-46 Event Setup & Publishing]]

> This card is the answer to [[ND-67 One standard event or templates]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-67 One standard event or templates]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- Every event starts as **one standard event**. The organizer **switches its modules on or off and changes its settings** by hand; the module rules of [[F-52 Event Settings & Templates]] stay (a module that is off is invisible, dependencies hold, switching off a module with data archives it).
- **Later, not in the first release:** the ten **templates**, the **recurring series** and **duplicating** an event.
- **Ruled out for now:** templates from the start (option 2) and all three at once (option 3).

## Why

- On Omar Fostok's word, 2026-12-22 (the event decisions of 22 Dec 2026).
- One event shape is less to build and to explain; the shortcuts can sit on top of it once the modules and settings work.

## What it changes

- [[F-52 Event Settings & Templates]]: the first release is the modules and settings of one standard event; templates, the recurring series and duplicating move to a later release.
- [[F-46 Event Setup & Publishing]] and [[S-120 Event Setup & Publishing Story]]: *Create an event* picks no template; it opens the standard event (`/pm`).
- [[D-55 One level of events only]]: the recurring series it names as the way to repeat an event is now a later feature; until then a repeated event is created again.

## Answered since (2026-12-22, Omar Fostok)

- **The standard event's modules:** a new event starts with **Details, Event page, Analytics, Registration form, Tickets and Messages** switched on; the organizer switches on the rest ([[F-52 Event Settings & Templates]], [[S-126 Event Settings & Templates Story]] S4).
- **The standard event's five settings:** a new event starts as **Free RSVP** (Access), **In person** (Format), **Public in the app** (Visibility), **One day** (Schedule) and **QR scan** (Entry control); the organizer changes any of them ([[S-126 Event Settings & Templates Story]] S1).
- **Hidden in the first release:** the **Online** and **Hybrid** formats and **Self check-in** (the parts they rely on come later).
- **Switching access to Free RSVP confirms the people waiting** (waitlist or approval) **and emails them**.
- **No password for a private event:** **Private means by link only**.
- **Unpublish only while nobody is registered**; otherwise the organizer uses **Cancel event**, which emails everyone registered ([[S-120 Event Setup & Publishing Story]] S6).
- **A paused event** (paused by staff) **can be edited**, but **not published or unpublished** by its organizer while paused (S7).

## Still open

- When templates, the series and duplicating come: a release for the owner to set on F-52 later.

## Log

- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: one standard event: the organizer switches modules and settings; templates, recurring series and duplicating come later
- 2026-12-22 · flagged [[FR-46 Event Setup & Publishing Frontend Requirements]]: one standard event: the organizer switches modules and settings; templates, recurring series and duplicating come later
- 2026-12-22 · flagged [[D-55 One level of events only]]: one standard event: the organizer switches modules and settings; templates, recurring series and duplicating come later
- 2026-12-22 · flagged [[S-126 Event Settings & Templates Story]]: a new event starts with Details, Event page, Analytics, Registration form, Tickets and Messages switched on; the organizer switches on the rest (S4). For /pm
- 2026-12-22 · flagged [[FR-52 Event Settings & Templates Frontend Requirements]]: a new event starts with Details, Event page, Analytics, Registration form, Tickets and Messages switched on; the organizer switches on the rest. For /frontend
- 2026-12-22 · flagged [[S-126 Event Settings & Templates Story]]: S1: a new event starts as Free RSVP, In person, Public in the app, One day, QR scan; the organizer changes any of them (the open question is answered). For /pm
- 2026-12-22 · flagged [[FR-52 Event Settings & Templates Frontend Requirements]]: a new event starts as Free RSVP, In person, Public in the app, One day, QR scan; the server sets them on create. For /frontend
- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: S6: Unpublish only while nobody is registered, otherwise Cancel event with an email to everyone; S7: a paused event can be edited, not published or unpublished. For /pm
- 2026-12-22 · flagged [[S-126 Event Settings & Templates Story]]: Online, Hybrid and Self check-in are hidden in the first release; switching to Free RSVP confirms the people waiting and emails them; no password: Private means by link only. For /pm
- 2026-12-22 · flagged [[FR-46 Event Setup & Publishing Frontend Requirements]]: Unpublish only with no registrations, otherwise Cancel event (emails everyone); a paused event can be edited, not published or unpublished. For /frontend
- 2026-12-22 · flagged [[FR-52 Event Settings & Templates Frontend Requirements]]: Online, Hybrid and Self check-in hidden; Free RSVP confirms and emails the people waiting; no private password. For /frontend
