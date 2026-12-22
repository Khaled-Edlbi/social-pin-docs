---
id: BD-46
type: backend-delivery
module: dashboard
feature: event-setup
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-46 Event Setup & Publishing Frontend Requirements"]
affects: ["backend-integration"]
related: ["BD-45 Organizer Account & Team Backend Delivery", "S-120 Event Setup & Publishing Story", "FR-46 Event Setup & Publishing Frontend Requirements", "F-22 Events Before", "BD-22 Events Before Backend Delivery", "BD-44 Organizers & Events Oversight Backend Delivery"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Event Setup & Publishing · Backend Delivery

**Feature:** [[F-46 Event Setup & Publishing]] · **Status:** In progress · **Integration guide:** [[Event Setup & Publishing Backend Integration]] · **Requirements:** [[FR-46 Event Setup & Publishing Frontend Requirements]] · **QA:** [[Event Setup & Publishing QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] was approved; nothing of the organizer's side is on `main` yet. It follows [[BD-45 Organizer Account & Team Backend Delivery|BD-45]] in the code order.

## Endpoints, tables and code

**Endpoints:** none of the organizer's yet. The app reads events with `GET /events`, `GET /events/:id` ([[BD-22 Events Before Backend Delivery|BD-22]]).

**Tables / models:** `Event`, `MiniEvent`, `MiniEventSpeaker`, `File`, `Location` exist; the event's publish state as the story needs it is to confirm.

**Code:** `src/modules/event/` in the backend repository.

## How it works

Not built. Only the owner and staff of the company's events team write its events; an ended, closed, cancelled or taken-down event is read-only.

### What exists

- The app's read side of events, sessions (mini-events) and speakers.

### Gaps

Every row of [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]]:

- S1 · the company's events with state, dates, venue, registrations, capacity, counts per state → [[S-120 Event Setup & Publishing Story|S-120]].
- S2, S3 · create a draft; one event for setup with its staff state and reason; save details, dates, venue, cover.
- S4 · sessions: list, add. S5 · speakers: list, find by Pin name, invite.
- S6 · the publish checklist; publish, unpublish (open question on S-120); the preview.
- S7, S8 · a taken-down event shows its reason ([[BD-44 Organizers & Events Oversight Backend Delivery|BD-44]]); an ended event refuses changes.
- The [[Event Setup & Publishing Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] approved by khaled; gaps listed against S-120 · `/backend`
- 2026-12-22 · [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] approved again by khaled, on the licence model; still nothing on `main`. New since the first build: no end date, speakers by hand with a private invitation, the Licence line and its refusals at Publish, Cancel event, Close event, the open event's figures. The first build, stopped on 2026-12-05 and never committed, is taken up again on `BD-46/event-setup/organizer-event-setup` · `/backend`
- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: S4 and S5: the agenda shows a session's speaker and a linked speaker keeps their talk title, but no screen sets either; the backend will take optional speakers on a session, its title being the talk title, unless the story says otherwise. For /pm
