---
id: BI-25
type: backend-integration
module: events
feature: event-ring-auto
status: current
scope: feature
screens: [s52, s16, s53, s56]
depends: ["BD-21 Event Ring Auto-creation Backend Delivery"]
affects: ["FR-21 Event Ring Auto-creation Frontend Requirements", "FD-25 Event Ring Auto-creation Frontend Delivery"]
related: ["S-47 Event Ring Auto-creation Story", "BD-22 Events Before Backend Delivery", "BI-08 Rings Backend Integration", "D-45 Each attendee owns their own Event Ring", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "POST /events/:id/registrations", "GET /events/:id", "GET /rings", "GET /rings/:id", "GET /views/ring/:ringId", "POST /rings/:id/disposition", "E_RING_02", "E_RING_11"]
pending: []
created: 2026-12-01
updated: 2026-12-01
tags: [backend-integration, backend-integration/current, module/events, layer/backend]
---

# 🔌 Event Ring Auto-creation · Backend Integration

**Feature:** [[F-21 Event Ring Auto-creation]] · **Backend:** [[BD-21 Event Ring Auto-creation Backend Delivery]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

How the app gets and shows the attendee's own Event Ring (s52, s16, s53), as on backend `main` `01de38d` (**local, not pushed**). The server makes the Ring inside the registration; the app never makes it and never guesses it. All routes under `/api/v1`, signed in. Today the Ring is made after a **free RSVP** only; a paid registration is not available yet.

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| s50 → [[Screen Index#s52|s52]] | taps *Register · Free* | `POST /events/:id/registrations` → `{ registrationId, eventRingId }` (BI-24, the Events Before Backend Integration ([[BD-22 Events Before Backend Delivery|BD-22]])) |
| s52 You're registered | sees the Ring, its dates | `GET /rings/:eventRingId` (owner view) |
| s52, s49 | comes back later | `GET /events/:id` → `myRegistration.eventRingId` |
| [[Screen Index#s16|s16]] My Rings | sees the Event Ring among the others | `GET /rings` ([[BI-08 Rings Backend Integration]]) |
| s16 | *View as* while the event is on | `GET /views/ring/:ringId` |
| s16, after the event | keeps, merges or lets go | `POST /rings/:id/disposition` |
| [[Screen Index#s53|s53]] Event mode | enters or exits | no call: the active Ring is the phone's |
| [[Screen Index#s56|s56]] The pass | shows the pass | not available yet (FR-23's route) |

## Flow

1. **Register.** The registration's 201 answers `eventRingId`. After a free RSVP it is never `null`: the Ring is written in the same transaction.
2. **s52.** `GET /rings/:eventRingId` as its owner: `name` ("{event} Event Ring"), `startsAt`, `expiresAt` (the event's dates; shown in the event's `timezone`, from `GET /events/:id`, the Ring carries none), `type: "EVENT"`, `isTemporary: true`, `memberCount: 0`. Keep FR-21's setting-up state for `eventRingId: null` (a registration made before the Event Ring existed, or a paid one later) and for a 404 `E_RING_02`: read again every 2 s, 30 s at most, then *See my Rings*.
3. **Later.** `myRegistration.eventRingId` on `GET /events/:id` is the way back to the Ring from the event; never pick it out of `GET /rings` by name or date.
4. **After the event.** `GET /views/ring/:ringId` answers 404 `E_RING_ACCESS_02`; the owner still reads it with `GET /rings/:id` and settles it with `POST /rings/:id/disposition`.

## Shapes that matter

The registration's answer:

```json
{ "registrationId": "uuid", "eventRingId": "uuid" }
```

`GET /rings/:eventRingId` (owner), the fields s52 reads (the rest as in [[BI-08 Rings Backend Integration]]):

```json
{ "id": "uuid", "name": "TechSummit '26 Event Ring", "type": "EVENT", "isTemporary": true, "isDefault": false,
  "startsAt": "2026-12-13T07:00:00.000Z", "expiresAt": "2026-12-14T15:00:00.000Z", "status": "ACTIVE", "memberCount": 0 }
```

When I already own a Ring of that name, the new one is "… Event Ring (2)", then "(3)".

## State to keep on the client

- `eventRingId` from the registration; `ring:{eventRingId}` and `rings:list` dropped after registering.
- The active Ring and the previous one, per device, for event mode (S4); cleared at the Ring's `expiresAt`.

## Errors to handle

| Status | ErrorCode | Where | Meaning | Show |
|---|---|---|---|---|
| 404 | `E_RING_02` | `GET /rings/:eventRingId` | not mine, or not there | the setting-up state, then "We couldn't find your Event Ring yet" with *See my Rings* |
| 404 | `E_RING_ACCESS_02` | `GET /views/ring/:ringId` after the event | the Ring's window is over | "This event has ended" and what happens next (s62) |
| 400 | `E_RING_11` | `POST /rings` with `type = EVENT` | made by its own flow | never shown: the app never makes this call |

The registration's own errors (`E_EVENT_01`, `_02`, `_03`, `_05`) are in BI-24, the Events Before Backend Integration ([[BD-22 Events Before Backend Delivery|BD-22]]).

## Rules the UI must respect

- The Event Ring is mine ([[D-45 Each attendee owns their own Event Ring|D-45]]): the organizer is not a member, and nothing the app shows another person carries its id ([[D-43 An organizer sees only what the attendee gave at registration|D-43]]).
- Never call `POST /rings` with `type = EVENT`; never make or find the Ring on the phone.
- Open s52 only from a 201 of the registration (later, a succeeded payment), never from a pending or failed payment.

## Not available yet

- The Ring after a **paid** registration (simulated or Stripe) → [[S-47 Event Ring Auto-creation Story|S-47 S1]], [[BD-27 Payments & Orders Backend Delivery]]
- The pass for the Event Ring's id → [[S-47 Event Ring Auto-creation Story|S-47 S5]], [[BD-23 Events During Backend Delivery]]
- An Event Ring for a registration made before `01de38d` (no backfill): `eventRingId` is `null` for it

## Checklist

- [ ] s52 from `eventRingId`, with the setting-up state for `null` and 404
- [ ] the Ring in s16 drawn as temporary; *View as* while it is on; disposition after
- [ ] event mode switches the phone's active Ring, no call
- [ ] no `POST /rings` with `EVENT`
