---
id: BD-21
type: backend-delivery
module: events
feature: event-ring-auto
status: in-progress
scope: feature
screens: [s52]
created: 2026-10-18
updated: 2026-10-29
tags: [backend-delivery, backend-delivery/in-progress, module/events, layer/backend]
---

# 🟡 Event Ring Auto-creation · Backend Delivery

> ⚠ Affected by [[FR-21 Event Ring Auto-creation Frontend Requirements]] (2026-11-30): rewritten as a draft from the approved S-47 and D-45: the registration (free RSVP, or a succeeded payment, simulated or real) makes the attendee's own EVENT Ring and answers with eventRingId (null while it is written); the organizer is never a member; the pass is requested for the Event Ring's id (FR-23). For /backend, once it is ready

> ⚠ Affected by [[D-45 Each attendee owns their own Event Ring]] (2026-11-30): the registration creates a temporary EVENT Ring owned by the attendee, its window the event's dates; the event is linked by EventParticipant and the organizer is never a member of it. For /backend

**Feature:** [[F-21 Event Ring Auto-creation]] · **Status:** In progress · **Integration guide:** [[Event Ring Auto-creation Backend Integration]] · **Requirements:** [[FR-21 Event Ring Auto-creation Frontend Requirements]] · **QA:** [[Event Ring Auto-creation QA Backend]]

What the backend shipped for this feature and how it works. The sum of this feature's task-level Backend Delivery notes (see the *Tasks* table below).

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** `Ring`, `Event`, `EventParticipant`

**Code:** `src/modules/ring/ring.service.ts`

### What exists

- `RING_TYPE.EVENT`, `MINI_EVENT`, `MEETING`; `parentRingId` for MiniRings; `isTemporary` and the disposition flow.

### Gaps

- Create the Event Ring inside the registration transaction.
- Grant the organizer / exhibitor side membership rules.
- Enter event mode switches the active Ring (frontend) but needs the Ring to exist.

## Log

- 2026-10-18 · split out of [[F-21 Event Ring Auto-creation]] when the vault moved to layers
