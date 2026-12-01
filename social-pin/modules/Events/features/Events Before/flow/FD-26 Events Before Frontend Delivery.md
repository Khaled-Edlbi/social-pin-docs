---
id: FD-26
type: frontend-delivery
module: events
feature: events-before
status: todo
scope: feature
deployedTo: []
screens: [s48, s49, s50, s51, s52]
owner: "Omar Fostok"
depends: []
affects: []
related: ["S-49 Events Before Story", "FR-22 Events Before Frontend Requirements", "BD-22 Events Before Backend Delivery", "FD-25 Event Ring Auto-creation Frontend Delivery", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-43 An organizer sees only what the attendee gave at registration", "S-89 Gemma AI Story", "S-59 Exhibitor Story"]
pending: []
created: 2026-11-30
updated: 2026-11-30
tags: [frontend-delivery, frontend-delivery/todo, module/events, layer/frontend]
---

# ⬜ Events Before · Frontend Delivery

> ⚠ Affected by [[BD-22 Events Before Backend Delivery]] (2026-12-01): the reads (GET /events, /events/:id, /levels, /questions) and the free RSVP (POST /events/:id/registrations, eventRingId) are on the backend's local main @ 01de38d, not pushed; how to call them: BI-22 (draft until BD-22 is done). Pay (S7) and team booking (S4) not built. For /frontend

> Blocked by default until [[BI-22 Events Before Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-22 Events Before]] · **Status:** To do · **Built from:** [[BI-22 Events Before Backend Integration]] (not written: no events API yet) · **Against:** [[S-49 Events Before Story]] (draft, 2026-11-30) · **Requirements:** [[FR-22 Events Before Frontend Requirements]] · **QA:** [[Events Before QA Frontend]]

What the client has for the visitor's path before an event, on `social_pin` `main`: the Events tab (s48), the event landing (s49), choosing access (s50: levels, team booking, the organizer's questions), paying (s51) and "You're registered" (s52), **on demo data only** (one sample event, TechSummit '26; `DemoWorld`, `Summit`, `SummitSession` in memory, nothing stored). The events data source is empty: no events, registration, order or payment endpoint exists. Nothing here is delivered against a backend: the note stays `todo` and blocked by the flow. `4432a60` and `4912ec8` (2026-11-30) brought the screens in line with S-49; both are on the local `main` and **not pushed to `origin/main` yet**.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s48\|s48]] Events tab | 🟡 demo | *Discover* and *My events · N* (the count fixed at 1), search, category chips, removable filter chips (city, months, price), event cards with the countdown pill, dates and venue, price or "You're registered · {level} pass", and "{names} you know are going". "No events match…" when filtered out. *Filters* says "Coming soon". |
| [[Screen Index#s49\|s49]] Event landing | 🟡 demo | Collapsing cover, the four tiles (Exhibitors, Talks & workshops, Lounges, Floor map), the schedule by day with "On every pass" / "Pro and up", the ⋯ menu (copy link, add to calendar "Coming soon", the recap), "From $120" and **Get tickets**. The "You exhibit · Booth" panel **only for an exhibitor of the event** (`4912ec8`). The action is always *Get tickets*. |
| [[Screen Index#s50\|s50]] Choose access | 🟡 demo | "Who are you booking for?": *Just me* / *My team*; three sample levels (Standard, Pro, Exhibitor team) as cards or *Compare*; the sold-out look (none sold out); *Add sessions*; "Continue · {total}" or "Register · Free". **The Exhibitor team level can't be bought here**: *Exhibiting?* → *Set up* (s63), and *Compare* still shows it (`4912ec8`). |
| s50 · My team | 🟡 demo | A Ring picker and a summary that pays once for the team through the simulated checkout (`4912ec8`). No invitation goes to the teammates. |
| s50 · The organizer's questions | 🟡 demo | "A few questions", "Asked by the organizer · 5 questions": company, role and headline pre-filled from my real Pin ("From your Pin" / "Not on your Pin yet"); **no interest picked to start with** and **"What are you hoping to get?" empty** (`4912ec8`); "The organizer sees these answers. Other attendees never do."; *Edit answers* says "Coming soon". A free order skips payment. |
| [[Screen Index#s51\|s51]] Register & pay | 🟡 demo | My details from my Pin, the price lines and the total. **The simulated checkout** (`4912ec8`): "Test payment: no money moves", **Pay** and **Fail**, "Paying…", the failure with a retry on the same order, and the order marked simulated; a production build shows paid tickets as not on sale. **No payment method choice and no promo code** (`4912ec8`). |
| [[Screen Index#s52\|s52]] You're registered | 🟡 demo | "You're registered", the Event Ring, level, badge number (fixed), dates and venue, "Your Event Ring ends after the event.", *Enter event mode* and *See it in my Ring hub*; **no referral link** (`4432a60`). The purchase screens are cleared behind it. Its Ring side is [[FD-25 Event Ring Auto-creation Frontend Delivery\|FD-25]]'s. |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| none | s48 to s52 | Demo data. Only my own profile is read (`CurrentProfileController`, `CurrentAccountController`) to pre-fill the questions and s51; the answers and the order are sent nowhere. |

## State kept on the client

- `DemoWorld`, `Summit` and the constants of `events_data.dart` (the event, levels, sessions); `SummitSession` (my level, set by the demo payment); the tickets, questions, payment, team and granted controllers, under `lib/src/features/events/`. In memory for the app's lifetime; nothing stored.

## Deviations from the story or the integration note

- **Demo data, no API**: one sample event; nothing is registered, ordered or paid on a server.
- **s49's action never varies**: always *Get tickets*; no *RSVP*, *Registered · Enter event mode*, *Sold out* or not-on-sale variant ([[S-49 Events Before Story|S-49 S2]]).
- **Times in the phone's locale**, not the event's timezone ([[S-49 Events Before Story|S-49 S2]]).
- **No teammate invitation** after a team booking, and teammates don't answer their own questions ([[S-49 Events Before Story|S-49 S4]]).

## Not done yet

- Everything against a real API → [[FR-22 Events Before Frontend Requirements]], [[BD-22 Events Before Backend Delivery]].
- The *RSVP*, registered and sold-out variants on s49, and the not-on-sale one in production (S2).
- The event's timezone (S2).
- The teammates' invitations and their own questions (S4).
- The past events on My events, the full filter sheet, *Add to calendar*, *Edit answers*.

## Log

- 2026-11-30 · `main` @ `4432a60`, `4912ec8` (social_pin, local, not pushed) · s52 without the referral link; s51 and the team summary on the simulated checkout (Pay, Fail, Paying…, retry, simulated mark, not on sale in production), no method choice and no codes; s50's Exhibitor team level not bought here; the questions with no interests picked and an empty "hoping" answer; s49's exhibitor panel only for an exhibitor · S-49 S2–S8 · s48–s52 on demo data (TechSummit '26) · flagged nothing
