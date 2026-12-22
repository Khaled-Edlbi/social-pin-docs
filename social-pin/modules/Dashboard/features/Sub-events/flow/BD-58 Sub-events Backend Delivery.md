---
id: BD-58
type: backend-delivery
module: dashboard
feature: sub-events
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-56 Sub-events Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-130 Sub-events Story", "FR-56 Sub-events Frontend Requirements", "D-79 Sub-events in the first release", "D-55 One level of events only", "D-68 An event may have no end date", "BD-46 Event Setup & Publishing Backend Delivery", "BD-53 Event Settings & Templates Backend Delivery", "BD-54 Event Page & Sharing Backend Delivery"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Sub-events · Backend Delivery

**Feature:** [[F-63 Sub-events]] · **Status:** In progress · **Integration guide:** [[Sub-events Backend Integration]] · **Requirements:** [[FR-56 Sub-events Frontend Requirements]] · **QA:** [[Sub-events QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-22, after [[FR-56 Sub-events Frontend Requirements|FR-56]] was approved; nothing of this feature is on `main` yet. It is built after the event settings, whose modules switch it on.

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** none of its own yet. `MiniEvent`, `MiniEventSpeaker` and `MiniEventAccess` exist in the event schema; whether a sub-event uses them is decided with the build.

**Code:** nothing yet; the agenda and the speakers are `src/modules/event-setup/` in the backend repository.

## How it works

Not built. A sub-event sits inside one event, with no ticket, no Ring and no check-in of its own ([[D-79 Sub-events in the first release]]).

### What exists

- Nothing of the sub-events.

### Gaps

Every row of [[FR-56 Sub-events Frontend Requirements|FR-56]]:

- S1 · the list with sign-ups, capacity and Full; the tiles → [[S-130 Sub-events Story|S-130]].
- S2 · create, edit and remove one within the event's dates; the in-app notice to who signed up when it is removed.
- S3 · its own sign-up with a capacity, no waiting list.
- S4 · the sub-events a person signed up for, among the event's attendees.
- S5 · sub-events on the event page; signing up and cancelling in the app, for registered people only.
- The [[Sub-events Backend Integration]] note.

## Log

- 2026-12-22 · `in-progress`: work started in the session that builds the event settings first; branch `dashboard/F-63/sub-events`; gaps listed against S-130 · `/backend`
