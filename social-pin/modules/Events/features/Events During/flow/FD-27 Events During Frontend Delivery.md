---
id: FD-27
type: frontend-delivery
module: events
feature: events-during
status: todo
scope: feature
deployedTo: []
screens: [s53, s54, s55, s56, s57, s58, s59, s60, s61]
owner: "Omar Fostok"
depends: []
affects: []
related: ["S-53 Events During Story", "FR-23 Events During Frontend Requirements", "BD-23 Events During Backend Delivery", "FD-25 Event Ring Auto-creation Frontend Delivery", "FD-26 Events Before Frontend Delivery", "S-64 Meetings Story", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "S-45 PinCast & Nearby Story", "S-89 Gemma AI Story"]
pending: []
created: 2026-11-30
updated: 2026-11-30
tags: [frontend-delivery, frontend-delivery/todo, module/events, layer/frontend]
---

# ⬜ Events During · Frontend Delivery

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-04): New on backend main 7b1af11 (BI-26, BI-27): on s55, when an attendee opens the stand's deck or plays its video, send POST /events/:id/exhibitors/:exhibitorId/views { kind: DECK | VIDEO } once, fire and forget, never retried; 404 E_RING_ACCESS_01 means not counted, never block the material. For /frontend

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): Since backend main 86a4826 (F-24 S5): a Smart Match card's booth is null unless the person's company turned on Discoverable via Gemma for the event, and only such stands are isSmartMatch true on the exhibitor list and detail. BI-26 updated. For /frontend

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): levelLabel is new on POST /rings/:eventRingId/pass and on GET /events/:id/mode (pass.levelLabel), backend main 5ba81b1: the level's words, Exhibitor · {company} for a stand team member, whose ticket.type reads the same and ticket.price and currency are null. BI-26 updated. For /frontend

> ⚠ Affected by [[BD-23 Events During Backend Delivery]] (2026-12-01): the hub, the pass, exhibitors and the stand, saving, the catalogue's sessions and Smart Match are on the backend's main @ f8b2e2f (pushed); how to call them: BI-26 (current). The pass is POST /rings/:eventRingId/pass, not GET. Before startsAt every event-mode read is 404 E_RING_ACCESS_01 and the pass E_RING_ACCESS_02: call nothing until the event starts. Floor map, products and upgrades not built. For /frontend

> Blocked by default until [[BI-26 Events During Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-23 Events During]] · **Status:** To do · **Built from:** [[BI-26 Events During Backend Integration]] (not written: no events API yet) · **Against:** [[S-53 Events During Story]] (approved 2026-11-30) · **Requirements:** [[FR-23 Events During Frontend Requirements]] · **QA:** [[Events During QA Frontend]]

What the client has for the visitor at the event, on `social_pin` `main`: event mode (s53), the pass (s56), exhibitors (s54, s55), the floor map (s57), the catalogue (s58), Smart Match (s60), and, from the Meetings flow, *Pick a slot* (s59) and *My meetings* (s61), **on demo data only** (one sample event, TechSummit '26; `DemoWorld`, `SummitSession` in memory, nothing stored). The events data source is empty: no events endpoint exists. Nothing here is delivered against a backend: the note stays `todo` and blocked by the flow. `e7def59` (2026-11-30, pushed to `origin/main`) brought event mode, the floor map and Smart Match in line with S-53.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s53\|s53]] Event mode | 🟡 demo | "{event} · Event Ring active · {when}", *Exit*; my pass (fixed code), Schedule (opens the Catalogue), Floor map, Catalogue, Exhibitors, Smart Match, Lounges, My meetings at the event, *Upgrade access*, *Get help* ("Coming soon"). **No PRO badge**, the lounge lock **names the ticket level** ("with the {level} pass"), and **no Nearby by Ring row** (`e7def59`). Entering switches no Ring, and *Exit* only goes back. |
| [[Screen Index#s56\|s56]] The pass | 🟡 demo | "Show at the gate. The code rotates every 60s." over a **fixed pattern that doesn't rotate**; the ticket ("demo card"), the access, "Not on your pass" with "Upgrade to {level} · {price}"; the note "Show this pass at the gate. Your {event} Event Ring came with your registration and ends after the event, on {date}." *Show my badge* opens the default Ring's badge; *Wallet* and *Transfer* "Coming soon"; an "Invite a colleague" sheet. |
| [[Screen Index#s54\|s54]] Exhibitors | 🟡 demo | Search, chips (All, AI, Fintech, Hall B, Saved), "Your Smart Matches are here" then "Everyone else", *Meet* → Pick a slot. "No stand matches. Try another word or chip." |
| [[Screen Index#s55\|s55]] Exhibitor | 🟡 demo | Field, booth and hall, tags, about, materials ("Coming soon"), who is on the stand, *Save*, *Request a meeting* → Pick a slot. |
| [[Screen Index#s57\|s57]] Floor map | 🟡 demo | **Halls, booths, the entrance ("Entrance · Gate 2") and saved booths only**: no "You are here", no "Nearest to you", no distances (`e7def59`). Search, hall chips, *Saved*, a booth → s55, *List* → s54. |
| [[Screen Index#s58\|s58]] Catalogue | 🟡 demo | Search, chips (Everything, Exhibitors, Products, Talks), "Gemma picks for you", demo products (one per booth, no approval), demo talks with *Save*; "Nothing matches. Try another word." *Saved* opens the exhibitors list. |
| [[Screen Index#s60\|s60]] Smart Match | 🟡 demo | Open to anyone, **no PRO pill** and **no "Near me" sort** (`e7def59`); chips Best first, Free now, Exhibitors; cards with *Request meeting* and *Skip*. Still a **percent** (94%, 88%, 81%) and a reason naming the interest. |
| [[Screen Index#s59\|s59]] Pick a slot · [[Screen Index#s61\|s61]] My meetings | 🟡 demo | The Meetings flow's ([[S-64 Meetings Story\|S-64]]): demo slots, a message, *Send request*; confirmed, waiting on you, requests sent. Nothing is sent. |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| none | s53 to s61 | Demo data. Only my own name is read (the pass). |

## State kept on the client

- `SummitSession` (my pass level, saved booths, sent meeting requests), `DemoWorld`, `event_mode_data.dart`, `events_data.dart`, and the event mode, pass, exhibitors, floor map, catalogue, Smart Match, pick-a-slot and my-meetings controllers, under `lib/src/features/events/`. In memory only.

## Deviations from the story or the integration note

- **Demo data, no API**: one sample event; nothing is scoped by an Event Ring on a server.
- **Event mode switches no Ring**: *Enter* and *Exit* don't change the active Ring ([[S-53 Events During Story|S-53 S1]], [[S-47 Event Ring Auto-creation Story|S-47 S4]]).
- **The pass's code doesn't rotate**, and *Show my badge* opens the default Ring ([[S-53 Events During Story|S-53 S2]]); the "Invite a colleague" sheet isn't in the story.
- **Smart Match shows a percent and a reason naming the interest**, not Strong / Good / Weak with a general reason ([[S-53 Events During Story|S-53 S6]], [[S-89 Gemma AI Story|S-89 S4]]).
- **The catalogue has no approval**: every demo product shows ([[S-53 Events During Story|S-53 S5]]).
- **An upgrade charges the full order** through the booking flow and leaves event mode, not the difference ([[S-53 Events During Story|S-53 S7]]); it does use the simulated checkout (D-44, `4912ec8`).

## Not done yet

- Everything against a real API → [[FR-23 Events During Frontend Requirements]], [[BD-23 Events During Backend Delivery]].
- The active-Ring switch on *Enter* and *Exit* (S1).
- The pass's real rotating code, for the Event Ring (S2).
- The catalogue's approved products (S5).
- Smart Match's Strong / Good / Weak and general reasons (S6).
- An upgrade for the difference that stays in event mode (S7).

## Log

- 2026-11-30 · `main` @ `e7def59` (social_pin, pushed) · event mode without the PRO badge, the lounge lock naming the ticket level, no Nearby by Ring row; the floor map with halls, booths, the entrance and saved booths only (no "You are here", no "Nearest to you", no distances); Smart Match without the PRO pill or the "Near me" sort · S-53 S1, S4, S6, S7 · s53–s61 on demo data (TechSummit '26) · flagged nothing
