---
id: BD-59
type: backend-delivery
module: dashboard
feature: meeting-settings
status: todo
scope: feature
deployedTo: []
screens: []
depends: ["FR-59 Meeting Settings Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-133 Meeting Settings Story", "BD-53 Event Settings & Templates Backend Delivery", "BD-51 Event Analytics & Reports Backend Delivery", "F-26 Meetings", "FR-26 Meetings Frontend Requirements"]
pending: []
created: 2026-12-28
updated: 2026-12-28
tags: [backend-delivery, backend-delivery/todo, module/dashboard, layer/backend]
---

# ⬜ Meeting Settings · Backend Delivery

> Blocked by default until [[FR-59 Meeting Settings Frontend Requirements]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-58 Meeting Settings]] · **Status:** To do · **Integration guide:** [[Meeting Settings Backend Integration]] · **Requirements:** [[FR-59 Meeting Settings Frontend Requirements]] · **QA:** [[Meeting Settings QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. [[FR-59 Meeting Settings Frontend Requirements|FR-59]] was approved on 2026-12-28; no code is written yet.

## Endpoints, tables and code

**Endpoints:** none of its own. The switch belongs to the modules routes of [[BD-53 Event Settings & Templates Backend Delivery|BD-53]], the counts to the analytics routes of [[BD-51 Event Analytics & Reports Backend Delivery|BD-51]].

**Tables / models:** `AvailabilitySlot`, `MeetingRequest`, `Meeting`, `MeetingParticipant` exist; no route writes them.

**Code:** nothing yet.

## How it works

Not built.

### What exists

- The meeting tables only. The modules branch `dashboard/F-52/event-settings-modules` (not merged) lists Meetings as a later module, which cannot be switched on.

### Gaps

- S1 · Meetings as a switch, off on every event, needing Exhibitors and booths and registration, with every missing need named; what it holds (its meetings); switching off with Exhibitors and booths, or when Access is set to Open → [[S-133 Meeting Settings Story|S-133]].
- S1 · whether Meetings is on, sent with the event, for the app and the exhibitor's workspace.
- S2 · the counts: requested, confirmed, declined, held (confirmed and not cancelled once its time passed) and the acceptance rate, in total, per exhibitor and by hour, only while Meetings is on → [[S-125 Event Analytics & Reports Story|S-125]] S6.
- **Waits on [[F-26 Meetings]]:** nothing creates a meeting yet, so what the module holds and its counts read 0 until then. Its list [[FR-26 Meetings Frontend Requirements|FR-26]] still waits for the backend's review.
- The [[Meeting Settings Backend Integration]] note.

## Log

- 2026-12-28 · written: [[FR-59 Meeting Settings Frontend Requirements|FR-59]] approved by khaled; gaps listed against S-133 · `/backend`
