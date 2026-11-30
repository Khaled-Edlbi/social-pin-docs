---
id: BD-21
type: backend-delivery
module: events
feature: event-ring-auto
status: in-progress
scope: feature
screens: [s52, s16, s53, s56]
depends: ["FR-21 Event Ring Auto-creation Frontend Requirements", "S-47 Event Ring Auto-creation Story"]
affects: []
related: ["BD-22 Events Before Backend Delivery", "BD-23 Events During Backend Delivery", "BD-27 Payments & Orders Backend Delivery", "BD-11 Rings Backend Delivery", "D-45 Each attendee owns their own Event Ring", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-43 An organizer sees only what the attendee gave at registration", "D-52 Each stand team member gets their own Event Ring and pass", "Ring Access Model"]
created: 2026-10-18
updated: 2026-11-30
tags: [backend-delivery, backend-delivery/in-progress, module/events, layer/backend]
---

# 🟡 Event Ring Auto-creation · Backend Delivery

**Feature:** [[F-21 Event Ring Auto-creation]] · **Status:** In progress · **Integration guide:** [[Event Ring Auto-creation Backend Integration]] · **Requirements:** [[FR-21 Event Ring Auto-creation Frontend Requirements]] (approved 2026-11-30) · **QA:** [[Event Ring Auto-creation QA Backend]]

What the backend has for this feature and what it still owes, against [[S-47 Event Ring Auto-creation Story]] (approved 2026-11-30) and the code on `main` @ `5260b55`. **Nothing of this feature has shipped:** no route makes an Event Ring and no registration call exists.

## Endpoints, tables and code

**Endpoints:** none of this feature's own. The Ring routes the client reads the Event Ring with are [[BD-11 Rings Backend Delivery|BD-11]]'s and exist: `GET /rings`, `GET /rings/:id`, `GET /views/ring/:ringId`, `POST /rings/:id/disposition`.

**Tables / models:** `Ring`, `Event`, `EventParticipant` (tables only; no events module in `src/`).

**Code:** `src/modules/ring/ring.service.ts`

### What exists

- `RING_TYPE.EVENT`, `MINI_EVENT`, `MEETING`; `isTemporary`, the window (`startsAt`, `expiresAt`) and the disposition flow (keep, merge, let go) on any temporary Ring, the owner's.
- `POST /rings` refuses a type that is made by its own flow, `EVENT` among them: 400 `E_RING_11` (since 2026-11-11, `cbe617c`; before that it was `E_RING_01`, which is now only the 409 name clash).
- An ended Ring can't be viewed: `GET /views/ring/:ringId` answers 404 `E_RING_ACCESS_02`, to its owner too. The owner still reads it with `GET /rings/:id` and settles it with `POST /rings/:id/disposition`.
- A viewer never gets a Ring id: `RingProfileViewEntity` has no `ringId` (S6).
- `EventParticipant` is unique per event and user, so one registration per person per event.

### Gaps

By story part, what [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]] asks and the backend accepted:

- **S1 · make the Ring in the registration.** After a free RSVP or a succeeded payment, simulated or real (D-44): a temporary `EVENT` Ring owned by the attendee, its window the event's dates; never on a pending or failed payment; one registration, one Ring. The registration call itself is [[BD-22 Events Before Backend Delivery|BD-22]]'s, the payment [[BD-27 Payments & Orders Backend Delivery|BD-27]]'s.
- **S1 · the registration points at the Ring.** `EventParticipant` has no Ring column today; it needs one (a migration).
- **S1, S6 · the organizer is never a member** of the attendee's Ring and reads nothing of it (D-45, D-43). The schema still carries the older model, one Ring per event with the participants added to it (`Event.ringId`, unique): superseded by D-45, to be settled in the same migration.
- **S1, S2 · `eventRingId` on the registration's answer**, `null` while the Ring is not written yet. A free RSVP can write the Ring in the same transaction, so `null` is for a payment that succeeds after the answer.
- **S5 · the pass for the Event Ring's id**: [[BD-23 Events During Backend Delivery|BD-23]]'s.
- **Not in the story yet:** a stand team member registered as an exhibitor also gets an Event Ring, with no ticket and no payment ([[D-52 Each stand team member gets their own Event Ring and pass|D-52]]). It waits for the story and the requirements to take it in.

Nothing to build for S3 (the Ring routes exist) and S4 (the active Ring is the phone's; no call).

## Log

- 2026-10-18 · split out of [[F-21 Event Ring Auto-creation]] when the vault moved to layers
- 2026-11-30 · `tickets/backend/M-05-events/F-21-event-ring-auto/FR-21-accepted` · [[FR-21 Event Ring Auto-creation Frontend Requirements]] approved by the backend; this note brought to the code on `main` @ `5260b55`, to S-47 as approved 2026-11-30 and to D-45: what exists (the Ring routes and tables only), the gaps by story part. The old gap "grant the organizer / exhibitor side membership rules" dropped (D-45: the organizer is never a member). Cleared the FR-21 and D-45 flags of 2026-11-30. Stays `in-progress`; no code shipped
