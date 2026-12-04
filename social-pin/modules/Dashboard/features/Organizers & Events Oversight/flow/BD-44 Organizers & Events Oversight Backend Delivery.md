---
id: BD-44
type: backend-delivery
module: dashboard
feature: organizers-oversight
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-44 Organizers & Events Oversight Frontend Requirements"]
affects: ["backend-integration"]
related: ["BD-43 Operator Panel Backend Delivery", "S-118 Organizers & Events Oversight Story", "FR-44 Organizers & Events Oversight Frontend Requirements", "D-42 An organizer is an approved company", "D-54 The organizer refunds in full until the event starts", "BD-27 Payments & Orders Backend Delivery", "S-74 Audit Log Story"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Organizers & Events Oversight · Backend Delivery

**Feature:** [[F-44 Organizers & Events Oversight]] · **Status:** In progress · **Integration guide:** [[Organizers & Events Oversight Backend Integration]] · **Requirements:** [[FR-44 Organizers & Events Oversight Frontend Requirements]] · **QA:** [[Organizers & Events Oversight QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]] was approved; nothing of this feature is on `main` yet.

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** `BusinessOrganizerRequest`, `Business`, `Event`, `AuditLog` exist; a staff state on `Event` (paused, taken down, with a reason) does not.

**Code:** to be added beside `src/modules/admin/` in the backend repository.

## How it works

Not built. Staff routes follow the admin module's roles (`PANEL_OPERATOR`, `PANEL_SUPER_ADMIN`; [[BD-43 Operator Panel Backend Delivery|BD-43]]); approve, decline, make and undo are super-admin-only.

### What exists

- The request itself: `POST /businesses/:id/organizer-request` and the `BusinessOrganizerRequest` model, from the company side ([[D-42 An organizer is an approved company]]).

### Gaps

Every row of [[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]]:

- S1, S3 · organizer requests by state with counts per tab; approve; decline with a staff-only reason; undo the last decision → [[S-118 Organizers & Events Oversight Story|S-118]].
- S2 · search companies staff-wide with "already an organizer"; make a company an organizer without a request.
- S3 · stop organizing (open question on S-118).
- S4 · every non-draft event with its staff state; pause, resume, take down with a reason; a take-down refunds every paid order ([[D-54 The organizer refunds in full until the event starts]], the refund in [[BD-27 Payments & Orders Backend Delivery|BD-27]]).
- S5 · organizers and published events counts in `GET /admin/stats`.
- S1, S4 · `organizer.*` and `event.*` actions in the audit trail.
- The [[Organizers & Events Oversight Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]] approved by khaled; gaps listed against S-118 · `/backend`
