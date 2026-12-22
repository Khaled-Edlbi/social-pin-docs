---
id: D-45
type: decision
status: decided
features: [event-ring-auto, post-event, event-setup]
decision: ND-45
decidedBy: "Omar Fostok"
decidedAt: 2026-11-30
owner: "Omar Fostok"
affects: ["F-21 Event Ring Auto-creation", "F-48 Attendees", "S-47 Event Ring Auto-creation Story", "F-25 Post-Event", "S-62 Post-Event Story", "F-46 Event Setup & Publishing", "BD-21 Event Ring Auto-creation Backend Delivery", "Ring Access Model"]
related: ["ND-45 Who owns the Event Ring", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "F-24 Exhibitor"]
created: 2026-11-30
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-45 · Each attendee owns their own Event Ring

**Answers:** [[ND-45 Who owns the Event Ring]] · **Decided by:** Omar Fostok · **On:** 2026-11-30 · **Feature:** [[F-21 Event Ring Auto-creation]], [[F-25 Post-Event]], [[F-46 Event Setup & Publishing]]

> This card is the answer to [[ND-45 Who owns the Event Ring]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-45 Who owns the Event Ring]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: each attendee owns their own Event Ring.**

- Registering creates a temporary `EVENT` Ring **owned by the attendee**. Registering is a free RSVP, or a succeeded payment, simulated or real ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- Its window is the event's dates; its card is the attendee's event-only view of themselves.
- After the event the attendee keeps it, merges it or lets it go ([[S-62 Post-Event Story]]).
- The event and its organizer are linked to the attendee by the **registration** (`EventParticipant`), never by membership of the attendee's Ring, so the organizer never reads it ([[D-43 An organizer sees only what the attendee gave at registration]]).

## Why

- On Omar Fostok's word, 2026-11-30.
- A Ring is how a person shows themselves; the attendee decides what their event self shows, as with every other Ring of theirs.
- It keeps D-43 true by construction: the organizer has no way into the Ring.
- **Ruled out:** one organizer-owned Ring with every attendee as a member.

## What it changes

- [[F-21 Event Ring Auto-creation]] and [[S-47 Event Ring Auto-creation Story]]: the Ring is the attendee's own, created by the registration, its window the event's dates (`/pm`).
- [[F-25 Post-Event]] and [[S-62 Post-Event Story]]: keep, merge or let go are the attendee's, as the Ring's owner (`/pm`).
- [[F-46 Event Setup & Publishing]]: an event is tied to its attendees by registrations, never to their Rings (`/owner`, done: its *Decisions* line).
- [[BD-21 Event Ring Auto-creation Backend Delivery]]: the Ring's owner is the attendee; the organizer is never a member (`/backend`).
- [[Ring Access Model]]: an event's organizer reads nothing of an attendee's Event Ring (`/backend`).

## Answered since

- 2026-11-30: exhibitors' stand teams get their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]).
- 2026-12-22, Omar Fostok: **for an open event with no registration, the Event Ring is given at check-in** ([[S-122 Attendees Story]] S13).
- 2026-12-22, Omar Fostok: **a refund removes the person from the Event Ring** ([[D-54 The organizer refunds in full until the event starts]]).

## Still open

- Nothing on this card.

## Log

- 2026-11-30 · decided by Omar Fostok; flagged [[F-21 Event Ring Auto-creation]], [[S-47 Event Ring Auto-creation Story]], [[F-25 Post-Event]], [[S-62 Post-Event Story]], [[BD-21 Event Ring Auto-creation Backend Delivery]], [[Ring Access Model]]
- 2026-12-22 · flagged [[S-122 Attendees Story]]: S13: for an open event with no registration, the Event Ring is given at check-in. For /pm
