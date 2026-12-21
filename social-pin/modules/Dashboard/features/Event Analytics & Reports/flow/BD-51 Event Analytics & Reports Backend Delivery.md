---
id: BD-51
type: backend-delivery
module: dashboard
feature: event-analytics
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-51 Event Analytics & Reports Frontend Requirements"]
affects: ["backend-integration"]
related: ["BD-48 Attendees Backend Delivery", "BD-49 Exhibitors & Booths Backend Delivery", "BD-50 Check-in Backend Delivery", "S-125 Event Analytics & Reports Story", "FR-51 Event Analytics & Reports Frontend Requirements", "D-43 An organizer sees only what the attendee gave at registration", "D-51 A lead is someone who connected or met", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "BD-24 Exhibitor Backend Delivery", "BD-25 Post-Event Backend Delivery"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Event Analytics & Reports · Backend Delivery

**Feature:** [[F-51 Event Analytics & Reports]] · **Status:** In progress · **Integration guide:** [[Event Analytics & Reports Backend Integration]] · **Requirements:** [[FR-51 Event Analytics & Reports Frontend Requirements]] · **QA:** [[Event Analytics & Reports QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]] was approved; nothing of the organizer's side is on `main` yet. It comes last in the code order: its figures read the attendees, the check-ins and the exhibitors.

## Endpoints, tables and code

**Endpoints:** none of the organizer's yet. Related on `main`: an exhibitor's own booth figures and leads, `GET /businesses/:id/events/:eventId/analytics`, `…/leads`, `…/leads.csv` ([[BD-24 Exhibitor Backend Delivery|BD-24]]); the attendee's `GET /events/:id/summary` ([[BD-25 Post-Event Backend Delivery|BD-25]]).

**Tables / models:** `AnalyticsEvent`, `EventSummary`, `Connection`, `Meeting` exist.

**Code:** `src/modules/analytics/`, `src/modules/event/` in the backend repository.

## How it works

Not built. Every figure is a count that cannot be narrowed to one person ([[D-43 An organizer sees only what the attendee gave at registration]], [[D-51 A lead is someone who connected or met]]); sales are marked simulated while the checkout is ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

### What exists

- An exhibitor's leads and booth figures for their own company; the attendee's post-event summary.

### Gaps

Every row of [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]]:

- S1 · the event's figures (registered, checked in, sales, connections, meetings); registrations by week and by level → [[S-125 Event Analytics & Reports Story|S-125]].
- S2 · leads per exhibitor, as counts, for the organizer.
- S3 · the report as a server-made PDF.
- S4 · the ended event's final report: arrivals by hour, by level with came and sales; kept unchanged after the end or a take-down.
- The [[Event Analytics & Reports Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]] approved by khaled; gaps listed against S-125 · `/backend`
