---
id: BD-49
type: backend-delivery
module: dashboard
feature: exhibitors-booths
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-49 Exhibitors & Booths Frontend Requirements"]
affects: ["backend-integration"]
related: ["BD-46 Event Setup & Publishing Backend Delivery", "S-123 Exhibitors & Booths Story", "FR-49 Exhibitors & Booths Frontend Requirements", "F-24 Exhibitor", "BD-24 Exhibitor Backend Delivery", "F-15 Companies", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "BD-27 Payments & Orders Backend Delivery"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Exhibitors & Booths · Backend Delivery

**Feature:** [[F-49 Exhibitors & Booths]] · **Status:** In progress · **Integration guide:** [[Exhibitors & Booths Backend Integration]] · **Requirements:** [[FR-49 Exhibitors & Booths Frontend Requirements]] · **QA:** [[Exhibitors & Booths QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]] was approved; nothing of the organizer's side is on `main` yet.

## Endpoints, tables and code

**Endpoints:** none of the organizer's yet. The exhibitor's side is on `main` ([[BD-24 Exhibitor Backend Delivery|BD-24]]): `GET /businesses/:id/event-invitations`, accept, decline, the file-request upload, the stand team; the visitor's side reads `GET /events/:id/exhibitors`.

**Tables / models:** `Exhibitor`, `ExhibitorDocument`, `Booth`, `MiniEvent`, `MiniEventAccess` exist; halls and floor plans are to confirm.

**Code:** `src/modules/exhibitor/` and `src/modules/event/` in the backend repository.

## How it works

Not built. The organizer invites and places; the exhibitor accepts and uploads ([[F-24 Exhibitor]]); visitors read what is set here.

### What exists

- The exhibitor's invitation, accept or decline, file requests and stand team, from the company side.

### Gaps

Every row of [[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]]:

- S1 · the event's exhibitors with booths, team count, payment, state, tab counts → [[S-123 Exhibitors & Booths Story|S-123]].
- S2 · search Social Pin companies; invite with a paid or free booth and file requests; the booth payment through [[BD-27 Payments & Orders Backend Delivery|BD-27]], simulated until Stripe.
- S3 · halls (list, add, floor plan) and booths (list, add, assign, free).
- S4 · catalogue items to review; approve; send back with a note.
- S5 · lounges with who gets in and how bought; who may change one is open on S-123.
- S6 · file requests: list, add; the exhibitors-by-requests grid.
- The [[Exhibitors & Booths Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]] approved by khaled; gaps listed against S-123 · `/backend`
