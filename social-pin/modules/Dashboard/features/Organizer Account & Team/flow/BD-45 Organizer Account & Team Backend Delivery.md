---
id: BD-45
type: backend-delivery
module: dashboard
feature: organizer-account
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-45 Organizer Account & Team Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-119 Organizer Account & Team Story", "FR-45 Organizer Account & Team Frontend Requirements", "D-42 An organizer is an approved company", "F-15 Companies", "F-24 Exhibitor", "F-02 Auth & Sign-up", "BD-44 Organizers & Events Oversight Backend Delivery", "BD-50 Check-in Backend Delivery"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Organizer Account & Team · Backend Delivery

**Feature:** [[F-45 Organizer Account & Team]] · **Status:** In progress · **Integration guide:** [[Organizer Account & Team Backend Integration]] · **Requirements:** [[FR-45 Organizer Account & Team Frontend Requirements]] · **QA:** [[Organizer Account & Team QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] was approved. This is the first Dashboard feature the code takes up: the other organizer features stand on its workspaces and team roles.

## Endpoints, tables and code

**Endpoints** already on `main` that the Dashboard reuses as they are: `POST /auth/login`, `POST /auth/login/verify`, the refresh, logout and current-user routes ([[F-02 Auth & Sign-up]]); `GET /businesses/mine`, `POST /businesses/:id/organizer-request` ([[F-15 Companies]]). None of the Dashboard's own routes exist yet.

**Tables / models:** `Business`, `BusinessMember`, `BusinessOrganizerRequest`, `UserRole` exist; an events team with its roles (and a scanner's door) does not.

**Code:** `src/modules/business/` and a new organizer module in the backend repository.

## How it works

Not built. A workspace is an approved company ([[D-42 An organizer is an approved company]]); only its owner sends the organize request and manages the team.

### What exists

- Sign-in by code, the session and the current user, as the app uses them.
- A company, its members and its organize request, from the app side.

### Gaps

Every ❌ row of [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]]:

- S3 · my organizer workspaces: company, state, events count, my team role → [[S-119 Organizer Account & Team Story|S-119]].
- S4, S5 · my company with its organize-request state; send or send again with an optional note (the existing route, to confirm against the story's shape).
- S6 · the events team of a company; members not on the team; add with a role, change a role, remove; "last here" per member and a scanner's door ([[BD-50 Check-in Backend Delivery|BD-50]]).
- Whether the door scanner is a team role or the `EVENT_SCANNER` grant: open on [[S-124 Check-in Story|S-124]].
- The [[Organizer Account & Team Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] approved by khaled; gaps listed against S-119; the code starts here, in its own session in the backend repository · `/backend`
