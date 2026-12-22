---
id: BD-53
type: backend-delivery
module: dashboard
feature: event-settings
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-52 Event Settings & Templates Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-126 Event Settings & Templates Story", "FR-52 Event Settings & Templates Frontend Requirements", "D-67 One standard event, templates later", "D-68 An event may have no end date", "D-75 Three team roles across all company events", "BD-46 Event Setup & Publishing Backend Delivery", "BD-47 Tickets & Registration Backend Delivery", "BD-50 Check-in Backend Delivery"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Event Settings & Templates · Backend Delivery

**Feature:** [[F-52 Event Settings & Templates]] · **Status:** In progress · **Integration guide:** [[Event Settings & Templates Backend Integration]] · **Requirements:** [[FR-52 Event Settings & Templates Frontend Requirements]] · **QA:** [[Event Settings & Templates QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-22, after [[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] was approved; nothing of this feature is on `main` yet.

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** none of its own yet; `Event` holds no settings and no modules.

**Code:** nothing yet; the organizer's setup it joins is `src/modules/event-setup/` in the backend repository.

## How it works

Not built. The event's settings and modules decide which organizer screens and routes exist for that event, so the other Dashboard features read them.

### What exists

- Nothing of the settings or the modules. An event with no end date exists on its own (`Event.endsAt` may be null, [[BD-46 Event Setup & Publishing Backend Delivery|BD-46]]).

### Gaps

Every row of [[FR-52 Event Settings & Templates Frontend Requirements|FR-52]]:

- S1 · the five settings, with Online, Hybrid and Self check-in refused → [[S-126 Event Settings & Templates Story|S-126]].
- S2, S3 · what a set of answers would do, with its counts; saving, with the modules switched, their data archived, and the notice sent.
- S4, S5 · the modules, what each one holds, switching one on or off with the ones that need it.
- S6 · a module's options.
- **Waits on the PM:** the starting modules. S1 starts an event as Free RSVP and S4 with Tickets on, while S2 says Free RSVP switches Tickets off; whether Check-in and Guest list start on is not said either (flagged on S-126).
- **Waits on other work:** confirming the people waiting (the waitlist and the approval queue are [[F-48 Attendees]]'s); the emails ([[BD-55 Messages Backend Delivery|BD-55]]).
- The [[Event Settings & Templates Backend Integration]] note.

## Log

- 2026-12-22 · `in-progress`: work started on branch `dashboard/F-52/event-settings-modules`; gaps listed against S-126 · `/backend`
