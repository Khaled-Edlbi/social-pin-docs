---
id: BD-21
type: backend-delivery
module: events
feature: event-ring-auto
status: done
scope: feature
deployedTo: []
screens: [s52, s16, s53, s56]
depends: ["FR-21 Event Ring Auto-creation Frontend Requirements", "S-47 Event Ring Auto-creation Story"]
affects: ["BI-25 Event Ring Auto-creation Backend Integration", "BD-22 Events Before Backend Delivery", "BD-27 Payments & Orders Backend Delivery"]
related: ["BD-22 Events Before Backend Delivery", "BD-23 Events During Backend Delivery", "BD-27 Payments & Orders Backend Delivery", "BD-11 Rings Backend Delivery", "D-45 Each attendee owns their own Event Ring", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-43 An organizer sees only what the attendee gave at registration", "D-52 Each stand team member gets their own Event Ring and pass", "Ring Access Model", "Database & Migrations", "POST /events/:id/registrations", "GET /events/:id", "GET /rings/:id", "E_RING_02", "E_RING_11"]
pending: ["[[FR-21 Event Ring Auto-creation Frontend Requirements]]: S1 the Ring after a succeeded payment, simulated or real: the orders module (BD-27) calls EventRingService.ensureForRegistration on success; not built", "@khaled: the migration 20261201130000_event_ring_per_registration has run only on scratch databases: apply it to the real ones (pnpm prisma:deploy)"]
created: 2026-10-18
updated: 2026-12-03
tags: [backend-delivery, backend-delivery/done, module/events, layer/backend]
---

# ✅ Event Ring Auto-creation · Backend Delivery

**Feature:** [[F-21 Event Ring Auto-creation]] · **Status:** Done · **Integration guide:** [[BI-25 Event Ring Auto-creation Backend Integration]] · **Requirements:** [[FR-21 Event Ring Auto-creation Frontend Requirements]] (approved 2026-11-30) · **QA:** [[QB-23 Event Ring Auto-creation QA Backend]]

What the backend shipped for [[S-47 Event Ring Auto-creation Story]] S1 and S6 (and S2's `eventRingId`), and how it works, as on backend `main` `01de38d` (pushed to `origin`), the merge of `events/F-22/free-rsvp-registration`: `73bb034` (the registration points at the attendee's Ring), `8dde99a` (the Ring made in the registration), then `4a76e4e` (the free RSVP that makes it, [[BD-22 Events Before Backend Delivery|BD-22]]). The Ring is made after a **free RSVP** only: the paid path ([[BD-27 Payments & Orders Backend Delivery|BD-27]]) is not built.

## Endpoints, tables and code

**Endpoints:** none of this feature's own. The Ring is made inside `POST /events/:id/registrations` ([[BD-22 Events Before Backend Delivery|BD-22]]), whose answer carries `eventRingId`, as does `myRegistration` on `GET /events/:id`. The client reads the Ring with [[BD-11 Rings Backend Delivery|BD-11]]'s routes: `GET /rings`, `GET /rings/:id`, `GET /views/ring/:ringId`, `POST /rings/:id/disposition`.

**Tables / models:**

- `event_participants.event_ring_id` (`EventParticipant.eventRingId`, relation `Ring.eventRegistration`): uuid, nullable, **unique** (one registration, one Ring), FK to `rings` `ON DELETE SET NULL`. Migration `20261201130000_event_ring_per_registration`, additive; registrations made before it have none.
- `events.ring_id` is **kept, superseded**: the older one-Ring-per-event model [[D-45 Each attendee owns their own Event Ring|D-45]] ruled out. No code writes or reads it; a database comment says so; it is dropped once every environment holds no value (dropping a column is not additive).

**Code:** `src/modules/event/event-ring.service.ts` (`EventRingService.ensureForRegistration`, exported from `EventModule` for the payments slice), `src/modules/ring/ring.service.ts` (`RingService.createEventRing`), `src/modules/event/event-registration.service.ts` (the caller), `src/prisma/validators/event.validator.ts`.

## How it works

- **The attendee's own Ring** ([[D-45 Each attendee owns their own Event Ring|D-45]]): `createEventRing` writes a temporary `EVENT` Ring owned by the attendee, named "{event name} Event Ring" (" (2)", " (3)" when the owner already uses that name), its window the event's `startsAt` / `endsAt`, `status ACTIVE`, not the default Ring, presenting the attendee's default profile.
- **The organizer is never a member** and is not read at all: no member row and no admin row is written. The organizer is tied to the attendee only by the registration (`EventParticipant`), and reads nothing of the Ring ([[D-43 An organizer sees only what the attendee gave at registration|D-43]]); to anyone but its owner, the organizer included, `GET /rings/:id` answers 404 `E_RING_02`.
- **In the registration.** The free RSVP calls `ensureForRegistration(registrationId)` in its own transaction, so the registration, its answers and the Ring are written together and `eventRingId` is never `null` on its answer. The payments slice is to call the same method on a succeeded payment (simulated or real, [[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]), never on a pending or failed one: that rule is the caller's.
- **Idempotent.** A registration that already has a Ring answers with it. Two concurrent calls: the pointer is claimed only `where eventRingId is null`; the loser deletes the Ring it made and answers with the winner's. A cancelled or no-show registration taken up again keeps the Ring it has.
- **Never by the app:** `POST /rings` with `type = EVENT` is still 400 `E_RING_11`; never by scanning the pass.

### What exists

- S1: the Ring made at a free RSVP, owned by the attendee, the event's dates, one per registration, the organizer never a member.
- S1, S2: `eventRingId` on the registration's answer and on `GET /events/:id`'s `myRegistration`.
- S3: the Ring in `GET /rings` (`type EVENT`, `isTemporary true`), read by its owner with `GET /rings/:id` (`memberCount 0`), *View as* while the event is on, keep / merge / let go after ([[BD-11 Rings Backend Delivery|BD-11]]).
- S6: nobody else gets the Ring's id or a membership in it; a viewer's Ring view has no `ringId`.

### Gaps

- **S1 · after a succeeded payment:** not built; the orders module ([[BD-27 Payments & Orders Backend Delivery|BD-27]]) is to call `ensureForRegistration` on success.
- **S5 · the pass for the Event Ring's id:** [[BD-23 Events During Backend Delivery|BD-23]]'s, not built.
- **Registrations made before `01de38d`** (the seeded Omar) have no Event Ring; there is no backfill, and `eventRingId` reads `null` for them.
- **`events.ring_id`** still to drop.
- **Not in the story yet:** a stand team member registered as an exhibitor also gets an Event Ring, with no ticket and no payment ([[D-52 Each stand team member gets their own Event Ring and pass|D-52]]). `ensureForRegistration` takes any registration, so it can serve it once the story and the requirements take it in.

Nothing to build for S4 (the active Ring is the phone's; no call).

## Log

- 2026-10-18 · split out of [[F-21 Event Ring Auto-creation]] when the vault moved to layers
- 2026-11-30 · `tickets/backend/M-05-events/F-21-event-ring-auto/FR-21-accepted` · [[FR-21 Event Ring Auto-creation Frontend Requirements]] approved by the backend; this note brought to the code on `main` @ `5260b55`, to S-47 as approved 2026-11-30 and to D-45: what exists (the Ring routes and tables only), the gaps by story part. The old gap "grant the organizer / exhibitor side membership rules" dropped (D-45: the organizer is never a member). Cleared the FR-21 and D-45 flags of 2026-11-30. Stays `in-progress`; no code shipped
- 2026-12-01 · `events/F-22/free-rsvp-registration` @ `8dde99a` merged to backend `main` `01de38d` (**local, not pushed**) · S-47 S1, S2, S6 · shipped `EventRingService.ensureForRegistration` and `RingService.createEventRing`, called by the free RSVP `POST /events/:id/registrations` ([[BD-22 Events Before Backend Delivery|BD-22]]) in its transaction; `eventRingId` on its answer and on `GET /events/:id`; migration `20261201130000_event_ring_per_registration` (`event_participants.event_ring_id`, `events.ring_id` superseded); a Ring name clash gets " (2)", " (3)" (kept on the user's word, 2026-12-01). Checks: `pnpm test` 65 suites / 1,569 tests, the migrations on a fresh PostgreSQL 17.4, one throwaway end-to-end run; no QA Backend run yet. `in-progress` → `done`, Partial with three `pending` entries (the paid path, the push, the migration on the real databases). [[BI-25 Event Ring Auto-creation Backend Integration]] written and `current`; FR-21's three delivered rows ✅; flagged [[FD-25 Event Ring Auto-creation Frontend Delivery]] and [[S-47 Event Ring Auto-creation Story]]
- 2026-12-03 · `docs/backend/M-05-events/F-21-event-ring-auto/BD-21-pushed` · backend `main` `01de38d` is on `origin/main` (not yet on the `github` mirror): the "push it" `pending` entry cleared. Still pending: the paid path (BD-27) and the migration on the real databases
