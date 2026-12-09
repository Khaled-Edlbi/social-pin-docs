---
id: FD-25
type: frontend-delivery
module: events
feature: event-ring-auto
status: done
scope: feature
deployedTo: []
screens: [s52, s53, s56]
owner: "Omar Fostok"
depends: []
affects: []
related: ["S-47 Event Ring Auto-creation Story", "FR-21 Event Ring Auto-creation Frontend Requirements", "BD-21 Event Ring Auto-creation Backend Delivery", "BI-25 Event Ring Auto-creation Backend Integration", "FD-26 Events Before Frontend Delivery", "FD-27 Events During Frontend Delivery", "F-27 Payments & Orders", "D-45 Each attendee owns their own Event Ring", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "S-49 Events Before Story", "S-53 Events During Story", "GET /rings/:id", "POST /events/:id/registrations"]
pending: ["[[F-27 Payments & Orders]]: S1, S2 · the Event Ring after a paid registration, until the shared checkout exists", "[[FD-27 Events During Frontend Delivery]]: S6 · what others learn in event mode (s53) is not recorded yet", "[[BD-21 Event Ring Auto-creation Backend Delivery]]: S5 · the pass (s56) is still a sample code, until a pass for the Ring's id is available"]
created: 2026-11-30
updated: 2026-12-09
tags: [frontend-delivery, frontend-delivery/done, module/events, layer/frontend]
---

# ✅ Event Ring Auto-creation · Frontend Delivery

> Blocked by default until [[BI-25 Event Ring Auto-creation Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-21 Event Ring Auto-creation]] · **Status:** Done · **Built from:** [[BI-25 Event Ring Auto-creation Backend Integration]] · **Against:** [[S-47 Event Ring Auto-creation Story]] (approved 2026-11-30) · **Requirements:** [[FR-21 Event Ring Auto-creation Frontend Requirements]] · **QA:** [[Event Ring Auto-creation QA Frontend]]

What the client has for the Event Ring, committed on `social_pin` `main` @ `71d3243` (2026-12-09): after a free RSVP ([[FD-26 Events Before Frontend Delivery|FD-26]] S6), s52 reads **my own Event Ring** by the registration's `eventRingId` on the real API ([[BI-25 Event Ring Auto-creation Backend Integration|BI-25]]), and My Rings refreshes. Since `b21fd8d`, event mode switches the phone's active Ring to my Event Ring and back (S4, [[FD-27 Events During Frontend Delivery|FD-27]]). What others learn in event mode (S6) is not recorded yet, the event pass (s56) is recorded here as a sample code, and the Ring after a paid registration waits on [[F-27 Payments & Orders|F-27]]: all three `pending`. No QA run is recorded yet.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s52\|s52]] You're registered (S2) | ✅ API | After a free RSVP: reads my Event Ring by `eventRingId` (`GET /rings/:id`); **"Setting up your Event Ring…"** until it loads; then the Ring's name, my level, the dates and the venue. My Rings refreshes (S3). After a paid registration: not available yet (`pending`, F-27). |
| [[Screen Index#s53\|s53]] Event mode (S4, S6) | ✅ API (S4) | *Enter event mode* switches the phone's active Ring to my Event Ring, and *Exit* switches it back (`b21fd8d`, [[FD-27 Events During Frontend Delivery\|FD-27]]). What others learn in event mode (S6): not recorded yet (`pending`). |
| [[Screen Index#s56\|s56]] Event pass (S5) | 🟡 demo | Unchanged: a sample code; the note reads "Show this pass at the gate. Your {event} Event Ring came with your registration and ends after the event, on {date}." (`pending`, [[BD-21 Event Ring Auto-creation Backend Delivery\|BD-21]]: no pass for the Ring's id yet). |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `GET /rings/:id` | s52, by the free RSVP's `eventRingId` | "Setting up your Event Ring…" until it answers |
| `GET /rings` | My Rings, after the registration | refreshed so the new Ring shows |

## State kept on the client

- Not described for `71d3243` beyond the calls above; s53 and s56 still keep the demo's `SummitSession` and `DemoWorld` in memory.

## Deviations from the story or the integration note

- **The pass is not the Ring's** ([[S-47 Event Ring Auto-creation Story|S-47 S5]]): a sample code, until BD-21 offers a pass for the Ring's id.

## Not done yet

- The Event Ring after a paid registration → [[F-27 Payments & Orders]] (`pending`).
- What others learn in event mode (S-47 S6) → [[FD-27 Events During Frontend Delivery]] (`pending`).
- The pass bound to the Event Ring, its code requested for the Ring's id (S-47 S5) → [[BD-21 Event Ring Auto-creation Backend Delivery]] (`pending`).

## Log

- 2026-11-30 · `main` @ `4432a60` (social_pin, local, not pushed) · s52 without the referral link and with "Your Event Ring ends after the event."; the pass note "Show this pass at the gate. Your {event} Event Ring came with your registration and ends after the event, on {date}." · S-47 S2, S5 · s52, s53, s56 on demo data (TechSummit '26) · flagged nothing
- 2026-12-09 · `main` @ `71d3243` (social_pin) · S-47 S2, S3 on the API (BI-25): after a free RSVP, s52 reads my own Event Ring by `eventRingId` (`GET /rings/:id`), "Setting up your Event Ring…" until it loads, then the Ring's name, my level, dates and venue; My Rings refreshes · `todo` → `done`; three `pending` entries (F-27 the Ring after a paid registration, FD-27 event mode S4 and S6, BD-21 the pass S5) · cleared BD-21's flag of 2026-12-01, now covered here · flagged nothing
- 2026-12-09 · `main` @ `b21fd8d` (social_pin) · S-47 S4: *Enter event mode* switches the phone's active Ring to my Event Ring and *Exit* switches it back ([[FD-27 Events During Frontend Delivery|FD-27]]) · the FD-27 `pending` entry narrowed to S6; F-27 and BD-21 (S5) entries kept · flagged nothing
