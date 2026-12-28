---
id: BD-50
type: backend-delivery
module: dashboard
feature: check-in
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-50 Check-in Frontend Requirements"]
affects: ["backend-integration"]
related: ["BD-45 Organizer Account & Team Backend Delivery", "S-124 Check-in Story", "FR-50 Check-in Frontend Requirements", "F-23 Events During", "BD-23 Events During Backend Delivery", "D-43 An organizer sees only what the attendee gave at registration", "D-52 Each stand team member gets their own Event Ring and pass"]
pending: []
created: 2026-12-04
updated: 2026-12-28
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Check-in · Backend Delivery

**Feature:** [[F-50 Check-in]] · **Status:** In progress · **Integration guide:** [[Check-in Backend Integration]] · **Requirements:** [[FR-50 Check-in Frontend Requirements]] · **QA:** [[Check-in QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-50 Check-in Frontend Requirements|FR-50]] was approved; the first part, built to the story of that day, is on `main` since 2026-12-22 (merge `e8bb219`); the door's name, the badge, undo and check-in by name followed (merge `4801101`, on the local `main`, not pushed yet).

## Endpoints, tables and code

**Endpoints** (on `main`): `POST /events/:id/check-in/scans`, `GET /events/:id/check-in/scans`, `POST /events/:id/check-in/scans/:scanId/undo`, `GET /events/:id/check-in/counts`, `GET /events/:id/check-in/attendees?q=`, `POST /events/:id/check-in/attendees/:attendeeId`, `POST …/:attendeeId/undo`, `GET /organizer/check-in/today`. The attendee's badge: `POST /events/:id/badge`; their pass: `POST /rings/:eventRingId/pass` ([[BD-23 Events During Backend Delivery|BD-23]]).

**Tables / models:** `EventParticipant`; `EventCheckInScan` and `EventTicketCode` (migrations `20261205150000_check_in`, `20261222160000_check_in_door_badge_undo`).

**Code:** `src/modules/check-in/` in the backend repository.

## How it works

A scan sends the code of a pass or a badge, with the door's name; the server answers let in, code expired (a pass over 60 seconds old), already checked in, ticket no longer valid (a badge of a cancelled registration), or not for this event, and returns only the name, the level and what it includes ([[D-43 An organizer sees only what the attendee gave at registration]]).

### What exists

- The pass and its code, as the app shows it.
- Checking a pass in from its code with its result, the counts, the latest scans, and the scanner's events on today.
- S3 the door's typed name and the Door scanner role; S10 the badge with its fixed ticket code ([[D-73 One downloadable event badge per registration]]); S11 undo, and check-in by name.

### Gaps

Against [[FR-50 Check-in Frontend Requirements|FR-50]] as approved 2026-12-28:

- S13 · **Exit scan**: a scan with a mode (entry or exit), someone scanned out let back in with the same pass or badge, inside now and the latest to leave, the two refusals (not inside; Exit scan off). A check-in is once per event today → [[S-124 Check-in Story|S-124]].
- S8 · the headcount with Entry · None. The branch of the event settings refuses the whole door there; it has to stay open for the counter.
- S5 · tick-off: the search and check-in by name work; that branch refuses scans at a tick-off event (409 `E_CHECK_IN_05`), and gives the scanner each event's entry control. Not on `main`.
- S7 · walk-in registration.
- S2 · the scan at an open event with no registration: held until S-124 names the code the person shows.
- The [[Check-in Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-50 Check-in Frontend Requirements|FR-50]] approved by khaled; gaps listed against S-124 · `/backend`
- 2026-12-22 · the first part merged to the backend's `main` (`e8bb219`, branch `BD-50/check-in/door-scan`); [[FR-50 Check-in Frontend Requirements|FR-50]] approved again by khaled with the badge, the typed door, tick-off, walk-ins, headcount and undo; the note stays `in-progress` for them · `/backend`
- 2026-12-22 · flagged [[S-124 Check-in Story]]: S2: which code does a person show at an open event with no registration? The pass needs a registration and the Pin badge is never used at the door. Held until answered. For /pm
- 2026-12-28 · [[FR-50 Check-in Frontend Requirements|FR-50]] approved again by khaled with S13 Exit scan and the headcount kept at Entry · None; the gaps rewritten, and what the merge `4801101` built moved to What exists · `/backend`
- 2026-12-28 · flagged [[S-124 Check-in Story]]: S2: which code does a person show at an open event with no registration? The pass needs a registration and the Pin badge is never used at the door. Held until answered. For /pm
