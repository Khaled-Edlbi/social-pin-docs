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
updated: 2026-12-04
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Check-in · Backend Delivery

**Feature:** [[F-50 Check-in]] · **Status:** In progress · **Integration guide:** [[Check-in Backend Integration]] · **Requirements:** [[FR-50 Check-in Frontend Requirements]] · **QA:** [[Check-in QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-50 Check-in Frontend Requirements|FR-50]] was approved; nothing of this feature is on `main` yet.

## Endpoints, tables and code

**Endpoints:** none yet. The attendee's pass is on `main`: `GET /rings/:eventRingId/pass` ([[BD-23 Events During Backend Delivery|BD-23]]).

**Tables / models:** `EventParticipant` exists; a check-in record (who, when, which door, by which scanner) does not.

**Code:** `src/modules/event/` in the backend repository.

## How it works

Not built. A scan sends the pass's code; the server answers let in, code expired (over 60 seconds), already checked in, or not for this event, and returns only the name, the level and what it includes ([[D-43 An organizer sees only what the attendee gave at registration]]).

### What exists

- The pass and its code, as the app shows it.

### Gaps

Every row of [[FR-50 Check-in Frontend Requirements|FR-50]]:

- S2 · check in a pass from its code, with the result → [[S-124 Check-in Story|S-124]].
- S1 · the counts (in, to come, last 15 minutes, doors and scanners); the latest scans at every door; push, or a poll interval the backend sets.
- S3 · the scanner's event on today and their door; where the door is set and whether the scanner is a team role or the `EVENT_SCANNER` grant are open on S-124 ([[BD-45 Organizer Account & Team Backend Delivery|BD-45]]).
- The [[Check-in Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-50 Check-in Frontend Requirements|FR-50]] approved by khaled; gaps listed against S-124 · `/backend`
