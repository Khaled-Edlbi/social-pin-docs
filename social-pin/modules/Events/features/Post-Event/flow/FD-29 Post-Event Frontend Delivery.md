---
id: FD-29
type: frontend-delivery
module: events
feature: post-event
status: done
scope: feature
deployedTo: []
screens: [s62, s16, s14]
owner: "Omar Fostok"
depends: []
affects: []
related: ["S-62 Post-Event Story", "FR-25 Post-Event Frontend Requirements", "BD-25 Post-Event Backend Delivery", "BI-28 Post-Event Backend Integration", "BI-27 Exhibitor Backend Integration", "FD-12 Rings Frontend Delivery", "FD-25 Event Ring Auto-creation Frontend Delivery", "FD-26 Events Before Frontend Delivery", "FD-27 Events During Frontend Delivery", "FD-28 Exhibitor Frontend Delivery", "BI-08 Rings Backend Integration", "D-45 Each attendee owns their own Event Ring", "GET /events/:id/summary", "GET /connections/requests", "POST /connections/requests", "GET /businesses/:id/events/:eventId/leads.csv", "POST /rings/:id/disposition", E_EVENT_01]
pending: []
created: 2026-11-30
updated: 2026-12-09
tags: [frontend-delivery, frontend-delivery/done, module/events, layer/frontend]
---

# ✅ Post-Event · Frontend Delivery

> Blocked by default until [[BI-28 Post-Event Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-25 Post-Event]] · **Status:** Done · **Built from:** [[BI-28 Post-Event Backend Integration]]; the disposition from [[BI-08 Rings Backend Integration]] · **Against:** [[S-62 Post-Event Story]] (approved 2026-11-30) · **Requirements:** [[FR-25 Post-Event Frontend Requirements]] · **QA:** [[Post-Event QA Frontend]]

What the client has after an event, **on the real API** ([[BI-28 Post-Event Backend Integration|BI-28]]), committed on `social_pin` `main` @ `24ebbfd` (2026-12-09): the recap s62 with its numbers, the event's follow-ups, the Ring choice and the exhibitor's recap (S-62 S1, S2, S3, S5), and the **"Event ended"** screen on `POST /rings/:id/disposition` since `bf5b5ae` (2026-11-08, S3, S4, recorded with [[FD-12 Rings Frontend Delivery]]). No QA run is recorded yet.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s62\|s62]] The recap (S1) | ✅ API | From `GET /events/:id/summary`: "Your {event}", "{dates} · {level}", new connections, meetings held, badge scans of me; the counts build up, shown at once with reduced motion. `PENDING` reads **"Your numbers are on their way"** and is read again when the app comes back. No certificate, no LinkedIn, no Gemma. `E_EVENT_01` shows the recap without numbers and keeps the Ring choice. |
| s62 · Follow-ups (S2) | ✅ API | *Review {N} pending requests*, hidden at 0; the Requests screen shows **only the event's Incoming** (`GET /connections/requests?direction=incoming&eventId=`); *Sent* hidden and never read. Requests sent while event mode is live carry `eventId` (`POST /connections/requests`). |
| s62 · The Ring choice (S3) | ✅ API | While my Event Ring is temporary, undecided and past its end, **"Decide what happens"** opens the existing "Event ended" flow. |
| s62 · The exhibitor's recap (S5) | ✅ API | A stand team member sees the stand's opens, meetings and leads; the owner gets *Export leads* → [[Screen Index#s65\|s65]] ([[FD-28 Exhibitor Frontend Delivery\|FD-28]], `GET /businesses/:id/events/:eventId/leads.csv`). |
| "Event ended" (Rings, S3, S4) | ✅ API | Unchanged since `bf5b5ae`: for an ended temporary Ring still undecided, from My Rings (*Decide*), the Ring page's banner, and now the recap. "The event for {ring} is over. Choose what happens to the Ring and the people in it."; **Keep it** / **Merge into…** / **Let it go**; nothing picked to start with; *Later*; the confirmations; `POST /rings/:id/disposition` (`KEEP`, `MERGE` + `mergedIntoRingId`, `AUTO_DELETE`); the 650 ms motion (a fade with reduced motion), My Rings refreshed; `E_RING_07`, `E_RING_02` / 404, `E_RING_10` handled. |

**Ways in to the recap:** ending event mode opens it ([[FD-27 Events During Frontend Delivery|FD-27]]); s49 shows **"See your recap"** for a registered event that has ended, and the ⋯ menu opens it for someone registered ([[FD-26 Events Before Frontend Delivery|FD-26]]). My Rings' *Decide* still opens "Event ended".

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `GET /events/:id/summary` | s62 | `PENDING` read again when the app comes back; `E_EVENT_01` → the recap without numbers |
| `GET /connections/requests?direction=incoming&eventId=` | s62 follow-ups, the Requests screen | only the event's Incoming; *Sent* never read |
| `POST /connections/requests` | while event mode is live | carries `eventId` |
| `GET /businesses/:id/events/:eventId/leads.csv` | s62 exhibitor's recap, *Export leads* (owner) | via s65 |
| `GET /rings` | "Event ended" (merge targets), after a disposition | refreshed after every disposition |
| `POST /rings/:id/disposition` | "Event ended" | one call per choice; `E_RING_07` reselects Merge and clears the target; `E_RING_02` / 404 leaves with "gone"; `E_RING_10` refreshes My Rings |

## State kept on the client

- The "Event ended" controller (choice, target, motion) under `lib/src/features/rings/`. The recap's state is not described for `24ebbfd`; the demo `kEventStats` is no longer its source.

## Deviations from the story or the integration note

- None recorded for `24ebbfd`.

## Not done yet

- Nothing in S-62's scope.

## Log

- 2026-11-08 · `main` @ `bf5b5ae` (social_pin) · the "Event ended" screen on `POST /rings/:id/disposition` (keep, merge, let go), recorded with [[FD-12 Rings Frontend Delivery]] · S-62 S3, S4
- 2026-11-30 · `main` @ `bf1a0cd` (social_pin, pushed) · the recap follows S-62: three counts, no certificate or LinkedIn, "Waiting on you" with *Review* opening Requests, no Gemma, the Ring choice in the real "Event ended" words with nothing picked until chosen · S-62 S1–S3 · s62 on demo data · flagged nothing
- 2026-12-09 · `main` @ `24ebbfd` (social_pin) · S-62 S1, S2, S3, S5 on the API (BI-28): s62 from `GET /events/:id/summary` (the counts building up, at once with reduced motion; `PENDING` "Your numbers are on their way", read again on coming back; `E_EVENT_01` without numbers, the Ring choice kept); *Review {N} pending requests* (hidden at 0) to the event's Incoming only, *Sent* never read; requests from live event mode carry `eventId`; "Decide what happens" into "Event ended"; the stand team's opens, meetings and leads, the owner's *Export leads* → s65; ways in from ending event mode, s49's "See your recap" and its ⋯ menu · `todo` → `done`, nothing `pending` · cleared BD-24's flag and BD-25's flag of 2026-12-03, now covered here · flagged nothing
