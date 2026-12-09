---
id: FR-21
type: frontend-requirements
module: events
feature: event-ring-auto
status: approved
scope: feature
screens: [s52, s16, s53, s56]
approvedBy: "khaled"
approvedAt: 2026-11-30
owner: "Omar Fostok"
depends: ["S-47 Event Ring Auto-creation Story"]
affects: ["BD-21 Event Ring Auto-creation Backend Delivery"]
related: ["D-45 Each attendee owns their own Event Ring", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-07 Stripe for all four flows", "D-43 An organizer sees only what the attendee gave at registration", "FR-22 Events Before Frontend Requirements", "FR-23 Events During Frontend Requirements", "FD-25 Event Ring Auto-creation Frontend Delivery", "S-49 Events Before Story", "S-62 Post-Event Story", "S-69 Payments & Orders Story", "Ring Access Model"]
created: 2026-10-18
updated: 2026-12-09
tags: [frontend-requirements, frontend-requirements/approved, module/events, layer/frontend]
---

# 📨 Event Ring Auto-creation · Frontend Requirements

**Feature:** [[F-21 Event Ring Auto-creation]] · **Status:** Approved 2026-11-30 by khaled · **Story:** [[S-47 Event Ring Auto-creation Story]] (approved 2026-11-30) · **API Integration:** [[BI-25 Event Ring Auto-creation Backend Integration]] · **Delivery:** [[FD-25 Event Ring Auto-creation Frontend Delivery]] (done @ `71d3243` on the API, S2 and S3 after a free RSVP; the paid registration, event mode and the pass pending, 2026-12-09)

What the client needs from the backend to build every part of [[S-47 Event Ring Auto-creation Story]], S1 to S6, and whether each need is met today. **Rewritten 2026-11-30** against the approved story and the decisions of that day.

**Three rules that shape every row below:**

1. **The Event Ring is the attendee's own** ([[D-45 Each attendee owns their own Event Ring]]): a temporary `EVENT` Ring owned by me, its window the event's dates. The organizer is tied to me by the registration (`EventParticipant`), never by membership, and reads nothing of it ([[D-43 An organizer sees only what the attendee gave at registration]]).
2. **The server makes it, in the registration** (S1): after a free RSVP, or after a succeeded payment, simulated on development and staging until Stripe is connected, real through Stripe after ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]], [[D-07 Stripe for all four flows]]). Never on a pending or failed payment, never by scanning the pass, never by the app (`POST /rings` refuses `EVENT`, 400 `E_RING_11`).
3. **The active Ring is the phone's** (S4): switching to the Event Ring writes nothing to the server.

## Per screen

### Registration → [[Screen Index#s52|s52]] (S1, S2)

- **The registration answers with the Ring:** the call that registers me (a free RSVP, or the payment's success, [[FR-22 Events Before Frontend Requirements|FR-22]], [[S-69 Payments & Orders Story|S-69]]) returns `eventRingId` ✅ (`POST /events/:id/registrations`; the payment's success not built), `null` while the Ring is still being written. The app never guesses the Ring from `GET /rings`.
- **"Setting up your Ring…"** while `eventRingId` is `null` or `GET /rings/:eventRingId` answers 404: the app reads again (every 2 s, up to 30 s), then "We couldn't find your Event Ring yet" with *See my Rings* (s16). s52 is never shown empty.
- **Then s52**, from `GET /rings/:id` ✅ (owner view): "You're registered", "{event} Event Ring" (`name`), the dates (`startsAt`, `expiresAt`, shown in the event's timezone: the Ring carries none, it comes with the event, [[FR-22 Events Before Frontend Requirements|FR-22]]), "Your Event Ring ends after the event.", my level and badge number (from the registration, [[FR-22 Events Before Frontend Requirements|FR-22]]), the venue.
- **Two buttons only:** *Enter event mode* (→ s53, S4) and *See it in my Ring hub* (→ s16, S3). **No referral link.** Both are hidden while the Ring is being set up.
- Reached only from a free RSVP or a succeeded payment; leaving s52 never goes back to the purchase screens.

### [[Screen Index#s16|s16]] My Rings (S3)

- The Event Ring in `GET /rings` ✅ with `type = EVENT`, `isTemporary = true`, its window; never the default Ring. Drawn as temporary (by its shape, not its colour) in the hub, the switcher and the badge.
- *View as* while the event is on: `GET /views/ring/:ringId` ✅. After the event: 404 `E_RING_ACCESS_02` → "This event has ended" and what happens next ([[S-62 Post-Event Story]]: keep, merge or let go, `POST /rings/:id/disposition` ✅, mine as its owner).

### [[Screen Index#s53|s53]] Enter and exit event mode (S4)

- *Enter event mode* sets the phone's **active Ring** to the Event Ring id and opens s53 ("{event} · Event Ring active"); the previous active Ring id is kept.
- *Exit* sets the active Ring back to the kept one and leaves event mode.
- Both are phone-only: no call. The active Ring and the kept one are stored per device, so event mode survives a restart; when the Event Ring's `expiresAt` passes, the phone switches back by itself.
- Not offered until the Ring exists (the setting-up state). The Ring re-compose motion; reduced motion: a fade.
- Everything else on s53 is [[FR-23 Events During Frontend Requirements|FR-23]]'s.

### [[Screen Index#s56|s56]] The pass (S5)

- The pass and its rotating code are requested **for the Event Ring's id**, never the default Ring's; the endpoint and its refresh are [[FR-23 Events During Frontend Requirements|FR-23]]'s ❌.
- The note: "Show this pass at the gate. Your {event} Event Ring came with your registration and ends after the event, on {date}." It never says scanning grants the Ring.
- Not shown before the Ring exists.

### What others learn (S6)

- Nothing the app shows another attendee, an exhibitor or the organizer carries a Ring id or a membership; what they see of me is a Ring view (`RingProfileViewEntity` has no `ringId`).
- Lists in event mode are read from the server on every open; nothing is kept past the event's end.

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The server makes the attendee's Event Ring in the registration (free RSVP or succeeded payment, simulated or real) | — (server side) | ✅ free RSVP (`POST /events/:id/registrations`); ❌ after a succeeded payment ([[BD-27 Payments & Orders Backend Delivery\|BD-27]]) | S1 · D-45, D-44 |
| The registration answers with `eventRingId` (`null` while it's written) | `POST /events/:id/registrations`, and `myRegistration` on `GET /events/:id` ([[FR-22 Events Before Frontend Requirements\|FR-22]]) | ✅ | S1, S2 |
| The Ring's name and window | `GET /rings/:id` | ✅ | S2 |
| My Rings, the Event Ring in it | `GET /rings` (`type`, `isTemporary`) | ✅ | S3 |
| *View as* | `GET /views/ring/:ringId` | ✅ | S3 |
| Keep, merge or let go after the event | `POST /rings/:id/disposition` | ✅ | S3 · [[S-62 Post-Event Story\|S-62]] |
| The pass for the Event Ring's id | [[FR-23 Events During Frontend Requirements\|FR-23]]'s pass route | ❌ | S5 |
| The organizer never a member of the attendee's Ring | — (server side) | ✅ | S1, S6 · D-45, D-43 |

## Behaviour expectations

- **After registering:** drop `rings:list` and read the Ring by `eventRingId`; poll only while setting up (every 2 s, 30 s at most), never after.
- **Caching keys:** `rings:list` (per filter set), `ring:{id}`, `ringView:{id}`; `ringView:{id}` dropped at the Ring's `expiresAt`.
- **Active Ring:** phone-only, per device; the previous id kept for *Exit*; cleared at `expiresAt`.
- **Never** call `POST /rings` with `type = EVENT`.

## Error states the UI must handle

The code is on the wire as camelCase `errorCode` on every domain error (backend `main` since 2026-11-11, `70068f3`; [[S-87 Error Contract Story|Error Contract · S4–S8]]): branch on it.

| Status | ErrorCode | Where | Show |
|---|---|---|---|
| 404 | `E_RING_02` | `GET /rings/:eventRingId` while setting up | "Setting up your Ring…", then "We couldn't find your Event Ring yet" with *See my Rings* |
| 404 | `E_RING_ACCESS_02` | `GET /views/ring/:ringId` after the event | "This event has ended" and what happens next (s62) |
| — | payment pending or failed | registration | stay on s51 with the payment's state ([[FR-22 Events Before Frontend Requirements\|FR-22]]); never open s52 |
| 400 | `E_RING_11` | `POST /rings` with `type = EVENT` | never shown: the app doesn't make this call |

## Blocked by

The story is approved and its decisions are made (D-45, D-44, D-07, D-43).

- [[BD-21 Event Ring Auto-creation Backend Delivery|BD-21]]: making the Ring in the registration, `eventRingId` on the registration's answer, the organizer never a member.
- [[FR-22 Events Before Frontend Requirements|FR-22]]: the registration call itself (free RSVP, simulated or real payment).
- [[FR-23 Events During Frontend Requirements|FR-23]]: the pass for the Event Ring's id.
- [[S-87 Error Contract Story|Error Contract · S4–S8]]: `errorCode` is on the body (backend `main`, `70068f3`); nothing waits on it here.

## Sign-off

- Approved by: khaled (backend) · on: 2026-11-30

## Log

- 2026-11-30 · `tickets/frontend/M-05-events/F-21-event-ring-auto/FR-21-rewrite-draft` · rewritten from [[S-47 Event Ring Auto-creation Story]] (approved 2026-11-30) and [[D-45 Each attendee owns their own Event Ring|D-45]]: the attendee owns the Ring, made at registration after a free RSVP or a succeeded payment (D-07, D-44), never by scanning the pass; `eventRingId` on the registration's answer; s52 with "Setting up your Ring…", then the Ring, its dates, "Your Event Ring ends after the event.", two buttons, no referral link; event mode switches the phone's active Ring and *Exit* switches back; the pass bound to the Event Ring. The "payment provider undecided" lines and the old task links dropped; the S-47 flag cleared. `draft` for review; flagged [[BD-21 Event Ring Auto-creation Backend Delivery]]
- 2026-11-30 · `docs/admin/project/fr-21-fr-22-back-to-ready` · `/admin` undid the owner's approval of 2026-11-30 (`60795964`, the tag in `02857c8a`): it skipped the backend's review, and the rules have the backend set `approved`. Decided by Omar Fostok 2026-11-30: back to `ready` (📨) for the backend to review; `approvedBy` and `approvedAt` cleared, the Sign-off line left empty. The content is unchanged.
- 2026-11-30 · `tickets/backend/M-05-events/F-21-event-ring-auto/FR-21-accepted` · approved by the backend (khaled), reviewed against [[S-47 Event Ring Auto-creation Story]] (approved 2026-11-30) and the API on `main` @ `5260b55`: every part S1 to S6 has its rows and the ✅ / ❌ column is right (`GET /rings`, `GET /rings/:id`, `GET /views/ring/:ringId` and `POST /rings/:id/disposition` exist; nothing makes an Event Ring and no registration call exists). Three lines corrected to the code, none a change to what is asked: `POST /rings` refuses `EVENT` with 400 `E_RING_11`, not `E_RING_01` (the 409 name clash; split 2026-11-11, `cbe617c`); `errorCode` is on the error body (`70068f3`), so the client branches on the code; the Ring carries no timezone, s52 takes it from the event (FR-22). Flagged [[S-47 Event Ring Auto-creation Story]] for /pm (the same `E_RING_01`). The accepted asks are in [[BD-21 Event Ring Auto-creation Backend Delivery]].
- 2026-11-30 · flagged [[S-47 Event Ring Auto-creation Story]]: the backend's review: POST /rings refuses EVENT with 400 E_RING_11, not E_RING_01 (the 409 name clash; split on backend main 2026-11-11, cbe617c). S1's fifth criterion and the first line of Rules the backend already enforces. For /pm
