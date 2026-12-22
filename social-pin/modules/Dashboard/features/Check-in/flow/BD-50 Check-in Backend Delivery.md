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
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Check-in · Backend Delivery

**Feature:** [[F-50 Check-in]] · **Status:** In progress · **Integration guide:** [[Check-in Backend Integration]] · **Requirements:** [[FR-50 Check-in Frontend Requirements]] · **QA:** [[Check-in QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-50 Check-in Frontend Requirements|FR-50]] was approved; the first part, built to the story of that day, is on `main` since 2026-12-22 (merge `e8bb219`).

## Endpoints, tables and code

**Endpoints** (on `main`): `POST /events/:id/check-in/scans`, `GET /events/:id/check-in/scans`, `GET /events/:id/check-in/counts`, `GET /organizer/check-in/today`. The attendee's pass: `GET /rings/:eventRingId/pass` ([[BD-23 Events During Backend Delivery|BD-23]]).

**Tables / models:** `EventParticipant`; the check-in record of migration `20261205150000_check_in`.

**Code:** `src/modules/check-in/` in the backend repository.

## How it works

A scan sends the pass's code; the server answers let in, code expired (over 60 seconds), already checked in, or not for this event, and returns only the name, the level and what it includes ([[D-43 An organizer sees only what the attendee gave at registration]]).

### What exists

- The pass and its code, as the app shows it.
- Checking a pass in from its code with its result, the counts, the latest scans, and the scanner's events on today.

### Gaps

Against [[FR-50 Check-in Frontend Requirements|FR-50]] as approved 2026-12-22:

- S3 · the door as the name the scanner types (a number from 1 to 999 today); the Door scanner team role ([[D-75 Three team roles across all company events]], [[BD-45 Organizer Account & Team Backend Delivery|BD-45]]) → [[S-124 Check-in Story|S-124]].
- S10 · the fixed ticket code on the badge ([[D-73 One downloadable event badge per registration]]). S11 · undo a check-in, check in by name.
- S5 tick-off, S7 walk-ins, S8 headcount: after the event settings ([[F-52 Event Settings & Templates]]).
- S2 · the scan at an open event with no registration: held until S-124 names the code the person shows.
- The [[Check-in Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-50 Check-in Frontend Requirements|FR-50]] approved by khaled; gaps listed against S-124 · `/backend`
- 2026-12-22 · the first part merged to the backend's `main` (`e8bb219`, branch `BD-50/check-in/door-scan`); [[FR-50 Check-in Frontend Requirements|FR-50]] approved again by khaled with the badge, the typed door, tick-off, walk-ins, headcount and undo; the note stays `in-progress` for them · `/backend`
- 2026-12-22 · flagged [[S-124 Check-in Story]]: S2: which code does a person show at an open event with no registration? The pass needs a registration and the Pin badge is never used at the door. Held until answered. For /pm
