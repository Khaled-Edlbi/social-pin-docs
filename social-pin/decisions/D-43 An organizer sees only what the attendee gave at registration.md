---
id: D-43
type: decision
status: decided
features: [attendees, check-in, event-analytics]
decision: ND-43
decidedBy: "Omar Fostok"
decidedAt: 2026-11-30
owner: "Omar Fostok"
affects: ["F-48 Attendees", "F-50 Check-in", "F-51 Event Analytics & Reports", "Ring Access Model", "F-24 Exhibitor"]
related: ["ND-43 What an organizer sees of attendees"]
created: 2026-11-30
updated: 2026-11-30
tags: [decision, decision/decided]
---

# ✅ D-43 · An organizer sees only what the attendee gave at registration

**Answers:** [[ND-43 What an organizer sees of attendees]] · **Decided by:** Omar Fostok · **On:** 2026-11-30 · **Feature:** [[F-48 Attendees]], [[F-50 Check-in]], [[F-51 Event Analytics & Reports]]

> This card is the answer to [[ND-43 What an organizer sees of attendees]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-43 What an organizer sees of attendees]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: only what the attendee handed the organizer.**

- An organizer sees what the attendee gave at registration: name, email, ticket, and the answers to the event's questions.
- Plus their payment status and check-in status, and counts that point to no one.
- Never their profile, Rings, connections or other events.
- An organizer sees a person's card only through the app, as anyone does, if the person connects with them.
- Who connected with whom at the event is never shown.

## Why

- On Omar Fostok's word, 2026-11-30.
- It follows the [[Ring Access Model]]: what a person shows is decided by the person, per Ring; registering for an event hands over the registration and nothing else.
- **Ruled out:** showing the attendee's Social Pin profile to the organizer.

## What it changes

- [[F-48 Attendees]]: the list and the export carry exactly these fields (`/owner`, done: its *Decisions* line).
- [[F-50 Check-in]]: the door shows the ticket and check-in, nothing of the profile (`/owner`, done: its *Decisions* line).
- [[F-51 Event Analytics & Reports]]: counts only; never who connected with whom (`/owner`, done: its *Decisions* line).
- [[Ring Access Model]]: an organizer is no viewer of an attendee's Rings by registering (`/backend`).
- [[F-24 Exhibitor]]: exhibitor leads stay open, below (`/pm`).

## Still open

- Exhibitor leads: decided with the Exhibitor story ([[F-24 Exhibitor]]).

## Log

- 2026-11-30 · decided by Omar Fostok; flagged [[Ring Access Model]], [[F-24 Exhibitor]]
