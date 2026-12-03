---
id: FD-29
type: frontend-delivery
module: events
feature: post-event
status: todo
scope: feature
deployedTo: []
screens: [s62, s16, s14]
owner: "Omar Fostok"
depends: []
affects: []
related: ["S-62 Post-Event Story", "FR-25 Post-Event Frontend Requirements", "BD-25 Post-Event Backend Delivery", "FD-12 Rings Frontend Delivery", "FD-25 Event Ring Auto-creation Frontend Delivery", "BI-08 Rings Backend Integration", "D-45 Each attendee owns their own Event Ring"]
pending: []
created: 2026-11-30
updated: 2026-11-30
tags: [frontend-delivery, frontend-delivery/todo, module/events, layer/frontend]
---

# ⬜ Post-Event · Frontend Delivery

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): Export leads is available: GET /businesses/:id/events/:eventId/leads.csv for the company's owner (BI-27, backend main 3f453a7); BI-28 updated. booth.scans is the stand's opens, ringOpens in the booth analytics. For /frontend

> ⚠ Affected by [[BD-25 Post-Event Backend Delivery]] (2026-12-03): the recap's API is on backend main b0a41db and BI-28 is current: GET /events/:id/summary (PENDING until the event's end, READY after the first open past it; booth only for a stand's team), GET /connections/requests?direction=incoming&eventId= for the follow-ups, eventId on POST /connections/requests from event mode. The recap can be built on the real API; only the leads export (FR-24) is not available yet. (/frontend)

> Blocked by default until [[BI-28 Post-Event Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-25 Post-Event]] · **Status:** To do · **Built from:** [[BI-28 Post-Event Backend Integration]] (not written: no event summary API yet); the disposition from [[BI-08 Rings Backend Integration]] · **Against:** [[S-62 Post-Event Story]] (approved 2026-11-30) · **Requirements:** [[FR-25 Post-Event Frontend Requirements]] · **QA:** [[Post-Event QA Frontend]]

What the client has after an event, on `social_pin` `main`. Two screens: the **"Event ended"** screen in the Rings feature is **real**, on `POST /rings/:id/disposition` (`bf5b5ae`, 2026-11-08, recorded with [[FD-12 Rings Frontend Delivery]]); the **recap s62** is **demo data only** (TechSummit '26, no event summary API). `bf1a0cd` (2026-11-30, pushed to `origin/main`) brought the recap in line with S-62. The note stays `todo` and blocked by the flow until the event summary is delivered.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| "Event ended" (Rings) | ✅ real API | For an ended temporary Ring still undecided: from My Rings ("Decide") or the Ring page's banner ("This event has ended — decide what happens"). "The event for {ring} is over. Choose what happens to the Ring and the people in it."; **Keep it** / **Merge into…** (my other live Rings, not Public; "You have no other Ring to merge into yet."; "Choose the Ring to merge into.") / **Let it go**; nothing picked to start with ("Choose one"); *Later*; the merge and let-go confirmations; `POST /rings/:id/disposition` (`KEEP`, `MERGE` + `mergedIntoRingId`, `AUTO_DELETE`); the 650 ms motion (a fade with reduced motion), My Rings refreshed, the three success messages; `E_RING_07`, `E_RING_02` / 404, `E_RING_10` handled. |
| [[Screen Index#s62\|s62]] The recap | 🟡 demo | "Your {event}", "{dates} · {level}"; **three counts**: new connections, meetings held, badge scans of you; **no certificate and no LinkedIn**; **"Waiting on you"**, "{count} people from the event asked to connect. Review them while you remember who they are.", *Review* → the Requests screen; **no Gemma**; the Ring choice **in the real "Event ended" words**, nothing picked until chosen (`bf1a0cd`). The numbers are demo; the choice saves nothing (no real Event Ring). |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `GET /rings` | "Event ended" (merge targets), after a disposition | refreshed after every disposition |
| `POST /rings/:id/disposition` | "Event ended" | one call per choice; `E_RING_07` reselects Merge and clears the target; `E_RING_02` / 404 leaves with "gone"; `E_RING_10` refreshes My Rings |
| none | s62 | demo data |

## State kept on the client

- The "Event ended" controller (choice, target, motion) under `lib/src/features/rings/`; the recap's controller and the demo `kEventStats` under `lib/src/features/events/`. Nothing stored.

## Deviations from the story or the integration note

- **The recap's numbers are demo**, not from a stored event summary ([[S-62 Post-Event Story|S-62 S1]]).
- **The recap's Ring choice saves nothing**: there is no real Event Ring to decide yet ([[FD-25 Event Ring Auto-creation Frontend Delivery|FD-25]]); "Event ended" does call the API for any real ended temporary Ring.
- ***Review* opens the Requests screen**, not the accept sheet for the event's requests ([[S-62 Post-Event Story|S-62 S2]]).
- **No exhibitor recap** ([[S-62 Post-Event Story|S-62 S5]]).

## Not done yet

- The recap's counts from a real event summary → [[FR-25 Post-Event Frontend Requirements]], [[BD-25 Post-Event Backend Delivery]].
- The recap's Ring choice calling the real disposition (needs a real Event Ring, [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]]).
- The exhibitor's recap: scans, meetings, leads, *Export leads* (S5).
- *Review* filtered to the event's requests, opening s46 (S2).

## Log

- 2026-11-08 · `main` @ `bf5b5ae` (social_pin) · the "Event ended" screen on `POST /rings/:id/disposition` (keep, merge, let go), recorded with [[FD-12 Rings Frontend Delivery]] · S-62 S3, S4
- 2026-11-30 · `main` @ `bf1a0cd` (social_pin, pushed) · the recap follows S-62: three counts, no certificate or LinkedIn, "Waiting on you" with *Review* opening Requests, no Gemma, the Ring choice in the real "Event ended" words with nothing picked until chosen · S-62 S1–S3 · s62 on demo data · flagged nothing
