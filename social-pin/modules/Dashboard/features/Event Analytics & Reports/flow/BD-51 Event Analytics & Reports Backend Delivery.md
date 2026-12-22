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
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Event Analytics & Reports · Backend Delivery

**Feature:** [[F-51 Event Analytics & Reports]] · **Status:** In progress · **Integration guide:** [[Event Analytics & Reports Backend Integration]] · **Requirements:** [[FR-51 Event Analytics & Reports Frontend Requirements]] · **QA:** [[Event Analytics & Reports QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]] was approved; the first part, built to the story of that day, is on `main` since 2026-12-22 (merge `ba7ae27`). It comes last in the code order: its figures read the attendees, the check-ins and the exhibitors.

## Endpoints, tables and code

**Endpoints** (on `main`): `GET /organizer/events/:eventId/analytics`, `…/leads`, `…/report` (data only, no PDF). Related: an exhibitor's own booth figures and leads, `GET /businesses/:id/events/:eventId/analytics`, `…/leads`, `…/leads.csv` ([[BD-24 Exhibitor Backend Delivery|BD-24]]); the attendee's `GET /events/:id/summary` ([[BD-25 Post-Event Backend Delivery|BD-25]]).

**Tables / models:** `AnalyticsEvent`, `EventSummary`, `Connection`, `Meeting` exist.

**Code:** `src/modules/event-analytics/` in the backend repository.

## How it works

Every figure is a count that cannot be narrowed to one person ([[D-43 An organizer sees only what the attendee gave at registration]], [[D-51 A lead is someone who connected or met]]); sales are marked simulated while the checkout is ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

### What exists

- An exhibitor's leads and booth figures for their own company; the attendee's post-event summary.
- The organizer's figures, leads per exhibitor as counts, and the report as data.

### Gaps

Against [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]] as approved 2026-12-22:

- S1, S4 · **check-ins and sales always read 0**: the figures do not read the check-ins ([[BD-50 Check-in Backend Delivery|BD-50]]) and orders ([[BD-27 Payments & Orders Backend Delivery|BD-27]]) that are on `main` now, so no ended event's report is ever kept → [[S-125 Event Analytics & Reports Story|S-125]].
- S3 · the report as a server-made PDF.
- S4 · the report of an event taken down before its end, and of one with no end date, prepared when it closes ([[D-68 An event may have no end date]]).
- Figures only for the modules that are on ([[F-52 Event Settings & Templates]]); the live figures of an open event.
- The [[Event Analytics & Reports Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]] approved by khaled; gaps listed against S-125 · `/backend`
- 2026-12-22 · the first part merged to the backend's `main` (`ba7ae27`, branch `BD-51/event-analytics/organizer-figures-report`); [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]] approved again by khaled; the note stays `in-progress` for the gaps above · `/backend`
