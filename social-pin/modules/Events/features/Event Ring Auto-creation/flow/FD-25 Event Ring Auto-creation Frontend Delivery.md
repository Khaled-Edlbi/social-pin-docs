---
id: FD-25
type: frontend-delivery
module: events
feature: event-ring-auto
status: todo
scope: feature
deployedTo: []
screens: [s52, s53, s56]
owner: "Omar Fostok"
depends: []
affects: []
related: ["S-47 Event Ring Auto-creation Story", "FR-21 Event Ring Auto-creation Frontend Requirements", "BD-21 Event Ring Auto-creation Backend Delivery", "D-45 Each attendee owns their own Event Ring", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "S-49 Events Before Story", "S-53 Events During Story"]
pending: []
created: 2026-11-30
updated: 2026-11-30
tags: [frontend-delivery, frontend-delivery/todo, module/events, layer/frontend]
---

# ⬜ Event Ring Auto-creation · Frontend Delivery

> ⚠ Affected by [[BD-21 Event Ring Auto-creation Backend Delivery]] (2026-12-01): Shipped on backend main 01de38d (local, not pushed): the server makes my own Event Ring in the free RSVP POST /events/:id/registrations; eventRingId on its answer (never null after a free RSVP) and on GET /events/:id myRegistration; the organizer is never a member. BI-25 has the calls and is current, so this note is no longer blocked by the flow. Still not available: the Ring after a paid registration, the pass for the Ring's id. For /frontend

> Blocked by default until [[BI-25 Event Ring Auto-creation Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-21 Event Ring Auto-creation]] · **Status:** To do · **Built from:** [[BI-25 Event Ring Auto-creation Backend Integration]] (not written: no events API yet) · **Against:** [[S-47 Event Ring Auto-creation Story]] (draft, 2026-11-30) · **Requirements:** [[FR-21 Event Ring Auto-creation Frontend Requirements]] · **QA:** [[Event Ring Auto-creation QA Frontend]]

What the client has for the Event Ring, on `social_pin` `main`: s52 "You're registered", event mode (s53) and the event pass (s56), **on demo data only** (one sample event, TechSummit '26; `SummitSession` and `DemoWorld` in memory, nothing stored). There is no events API, so no Event Ring is made and nothing here is delivered against a backend: the note stays `todo` and blocked by the flow. The last change, `4432a60` (2026-11-30), is on the local `main` and **not pushed to `origin/main` yet**.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s52\|s52]] You're registered | 🟡 demo | "You're registered", "{event} Event Ring", "{level} · Badge #TS-2213 · {dates} · {venue}" (the badge number fixed), **"Your Event Ring ends after the event."**; **Enter event mode** (→ s53) and **See it in my Ring hub** (→ My Rings). **No referral link** (`4432a60` removed the "Invite a colleague" panel). Reached after the demo payment or a free order; the purchase screens are cleared behind it. |
| [[Screen Index#s53\|s53]] Event mode | 🟡 demo | "Event mode", "{event} · Event Ring active · {when}", *Exit*; the pass, schedule, floor map, catalogue, exhibitors, Smart Match, lounges, nearby by Ring and my meetings as tiles. The phone's active Ring **does not change** on entering, and *Exit* only goes back. |
| [[Screen Index#s56\|s56]] Event pass | 🟡 demo | "Event pass", "Show at the gate. The code rotates every 60s." (a sample code); ticket, access and days. The note reads **"Show this pass at the gate. Your {event} Event Ring came with your registration and ends after the event, on {date}."** (`4432a60`; it no longer says scanning grants the Ring). |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| none | s52, s53, s56 | Demo data. The events data source is empty: no events, registration, order or payment endpoint exists yet. |

## State kept on the client

- `SummitSession` (the pass level, set by the demo payment), `EventGrantedController`, the event mode and pass controllers, under `lib/src/features/events/`; in memory for the app's lifetime, nothing stored.

## Deviations from the story or the integration note

- **Demo data, no API**: no Event Ring exists; s52 and the pass describe one that was never made ([[S-47 Event Ring Auto-creation Story|S-47 S1]]).
- **No pending state**: s52 never shows "Setting up your Ring…" ([[S-47 Event Ring Auto-creation Story|S-47 S2]]).
- **Event mode switches no Ring**: entering doesn't make the Event Ring the active Ring, and *Exit* doesn't switch back ([[S-47 Event Ring Auto-creation Story|S-47 S4]]).

## Not done yet

- The pending state on s52 while the Ring is written (S-47 S2).
- The real active-Ring switch on *Enter event mode* and back on *Exit* (S-47 S4).
- The pass bound to the Event Ring, its code requested for the Ring's id (S-47 S5).
- Everything on a real backend → [[FR-21 Event Ring Auto-creation Frontend Requirements]], [[BD-21 Event Ring Auto-creation Backend Delivery]].

## Log

- 2026-11-30 · `main` @ `4432a60` (social_pin, local, not pushed) · s52 without the referral link and with "Your Event Ring ends after the event."; the pass note "Show this pass at the gate. Your {event} Event Ring came with your registration and ends after the event, on {date}." · S-47 S2, S5 · s52, s53, s56 on demo data (TechSummit '26) · flagged nothing
