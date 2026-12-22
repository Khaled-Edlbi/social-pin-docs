---
id: BD-56
type: backend-delivery
module: dashboard
feature: exhibitor-workspace
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-57 Exhibitor Workspace Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-131 Exhibitor Workspace Story", "FR-57 Exhibitor Workspace Frontend Requirements", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "BD-24 Exhibitor Backend Delivery", "BD-45 Organizer Account & Team Backend Delivery", "BD-52 Licences Backend Delivery", "FR-49 Exhibitors & Booths Frontend Requirements"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Exhibitor Workspace · Backend Delivery

**Feature:** [[F-60 Exhibitor Workspace]] · **Status:** In progress · **Integration guide:** [[Exhibitor Workspace Backend Integration]] · **Requirements:** [[FR-57 Exhibitor Workspace Frontend Requirements]] · **QA:** [[Exhibitor Workspace QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-22, after [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] was approved.

## Endpoints, tables and code

**Endpoints** (on `main`, built for the app by [[BD-24 Exhibitor Backend Delivery|BD-24]] and the workspace chooser)

- `GET /businesses/:id/event-invitations`, `POST …/:eventId/accept`, `POST …/:eventId/decline`, `PUT …/:eventId/file-requests/:requestId`
- `GET` / `PUT /businesses/:id/events/:eventId/team`
- `GET /businesses/:id/events/:eventId/leads`, `…/leads.csv`, `…/analytics`
- `GET /organizer/workspaces`: the exhibitor workspaces beside the organizer ones, with the person's role, the first booth and the invitations to answer

**Tables / models:** `Exhibitor`, `ExhibitorDocument`, `Booth` exist.

**Code:** `src/modules/exhibitor/` in the backend repository (`exhibitor-workspace.service.ts` for the chooser).

## How it works

A company sees only its own booth and figures. The invitation, file, leads and analytics routes answer the company's owner only; Staff and Door scanner have no way in yet ([[D-75 Three team roles across all company events]]).

### What exists

- The routes above. Accepting is refused at the organizer's exhibitor limit with 409 `E_LICENCE_07`: the invitation stays open and the organizer is told ([[D-78 Licences in the first release]]).

### Gaps

Against [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]]:

- S1, S2 · the things to do; the venue, organizer, answer-by date and checklist of each event → [[S-131 Exhibitor Workspace Story|S-131]].
- S3, S4 · the simulated checkout for a paid booth; the invoice PDF.
- S6, S9 · the catalogue, its import, the products of an event and sending them for review; the new profile fields.
- S11 · scanning a visitor to add a lead; the leads and the CSV for Staff, on the default Ring only; the average across exhibitors; the report PDF; the roles on every route.
- **Held, needs [[F-49 Exhibitors & Booths]], whose list is back in draft:** packages with their limits, guest passes, staff passes given, applications, picking a booth, the organizer's review.
- The [[Exhibitor Workspace Backend Integration]] note.

## Log

- 2026-12-22 · `in-progress`: work started on branch `dashboard/F-60/exhibitor-workspace`; what `main` already has recorded, gaps listed against S-131 · `/backend`
