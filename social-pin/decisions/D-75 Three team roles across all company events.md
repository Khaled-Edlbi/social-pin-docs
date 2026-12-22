---
id: D-75
type: decision
status: decided
features: [organizer-account]
decision: ND-75
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["S-119 Organizer Account & Team Story", "F-42 Operator Panel", "F-49 Exhibitors & Booths", "F-60 Exhibitor Workspace", "F-45 Organizer Account & Team", "F-50 Check-in", "F-55 Messages"]
related: ["ND-75 Roles on the events team", "S-120 Event Setup & Publishing Story"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-75 · Three team roles across all company events

**Answers:** [[ND-75 Roles on the events team]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-45 Organizer Account & Team]]

> This card is the answer to [[ND-75 Roles on the events team]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-75 Roles on the events team]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- An events team has **three roles**: **Owner**, **Staff** and **Door scanner**, as [[S-119 Organizer Account & Team Story|Organizer Account & Team · S6]] describes them.
- **One role per person, across all the company's events.**
- **Later:** roles built from modules (S8), a role for chosen events only (S9) and the event's activity log (S12).
- **Ruled out for now:** roles built from modules from the start (option 2).

## Why

- On Omar Fostok's word, 2026-12-22 (the event decisions of 22 Dec 2026).
- The first organizers are small teams; three roles cover them, and the module-based model can come when a team needs it.

## What it changes

- [[S-119 Organizer Account & Team Story]] and [[F-45 Organizer Account & Team]]: S6 is the first release; S8, S9 and S12 move later (`/pm`).
- [[F-50 Check-in]]: a door scanner sees only the check-in of the events on today, on every event of the company.
- [[F-55 Messages]]: who may email everyone follows the three roles until sensitive actions exist.

## Answered since (2026-12-22, Omar Fostok)

- **S10 (sensitive actions) and S11 (an owner per module) come later, with S8** ([[S-119 Organizer Account & Team Story]]). Until then the three roles of S6 decide who does what.
- **The door scanner is its own team role**, not the platform's `EVENT_SCANNER` scoped grant ([[S-117 Operator Panel Story]] S9).
- **The scanner types the door name on the scan screen** ("Door 1"); nothing else sets it ([[S-124 Check-in Story]]).
- **The role stays when entry control is off** (None or tick-off); the person simply has nothing to scan.
- **An exhibiting company's stand roles map onto Owner and Staff:** the design's Stand owner is the company's **Owner**; Catalogue editor and Stand staff are **Staff** ([[S-131 Exhibitor Workspace Story]] S7, S11).
- **The organizer's Owner and Staff add and change lounges** ([[S-123 Exhibitors & Booths Story]] S5).

## Still open

- Nothing on this card.

## Log

- 2026-12-22 · flagged [[S-119 Organizer Account & Team Story]]: three team roles, Owner, Staff, Door scanner, one per person across all company events; roles built from modules (S8), per-event roles (S9) and the activity log (S12) later
- 2026-12-22 · flagged [[FR-45 Organizer Account & Team Frontend Requirements]]: three team roles, Owner, Staff, Door scanner, one per person across all company events; roles built from modules (S8), per-event roles (S9) and the activity log (S12) later
- 2026-12-22 · flagged [[S-124 Check-in Story]]: three team roles, Owner, Staff, Door scanner, one per person across all company events; roles built from modules (S8), per-event roles (S9) and the activity log (S12) later
- 2026-12-22 · flagged [[FR-45 Organizer Account & Team Frontend Requirements]]: S10 sensitive actions and S11 an owner per module come later, with S8 (the open point is answered). For /frontend
- 2026-12-22 · flagged [[S-119 Organizer Account & Team Story]]: The door scanner is its own team role, not EVENT_SCANNER; it stays when entry control is off. For /pm
- 2026-12-22 · flagged [[S-117 Operator Panel Story]]: S9: the door scanner of an organizer's team is a team role, not the EVENT_SCANNER scoped grant. For /pm
- 2026-12-22 · flagged [[S-124 Check-in Story]]: The scanner types the door name on the scan screen; the door scanner role stays when entry control is None or tick-off. For /pm
- 2026-12-22 · flagged [[S-123 Exhibitors & Booths Story]]: S5: the organizer's Owner and Staff add and change lounges. For /pm
- 2026-12-22 · flagged [[S-131 Exhibitor Workspace Story]]: S7, S11: stand roles map onto Owner (Stand owner) and Staff (Catalogue editor, Stand staff); no per-booth roles. For /pm
- 2026-12-22 · flagged [[FR-50 Check-in Frontend Requirements]]: The door name is typed on the scan screen; the door scanner role stays when entry control is off. For /frontend
- 2026-12-22 · flagged [[FR-43 Operator Panel Frontend Requirements]]: The door scanner is a team role of the organizer, not the EVENT_SCANNER scoped grant. For /frontend
- 2026-12-22 · flagged [[FR-49 Exhibitors & Booths Frontend Requirements]]: Lounges: the organizer's Owner and Staff add and change them. For /frontend
