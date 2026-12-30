---
id: BD-48
type: backend-delivery
module: dashboard
feature: attendees
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-48 Attendees Frontend Requirements"]
affects: ["backend-integration"]
related: ["BD-47 Tickets & Registration Backend Delivery", "S-122 Attendees Story", "FR-48 Attendees Frontend Requirements", "D-43 An organizer sees only what the attendee gave at registration", "D-52 Each stand team member gets their own Event Ring and pass", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "BD-27 Payments & Orders Backend Delivery", "BD-50 Check-in Backend Delivery"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Attendees · Backend Delivery

> ⚠ Affected by [[QB-32 Check-in QA Backend]] (2026-12-30): This note says nothing of the feature is on main, but main has the organizer's attendees routes, free tickets and invitations. Since 666ae57 both are refused with 409 E_ATTENDEE_04 on a paused or taken-down event. For /backend

**Feature:** [[F-48 Attendees]] · **Status:** In progress · **Integration guide:** [[Attendees Backend Integration]] · **Requirements:** [[FR-48 Attendees Frontend Requirements]] · **QA:** [[Attendees QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-48 Attendees Frontend Requirements|FR-48]] was approved; nothing of this feature is on `main` yet.

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** `EventParticipant`, `EventRegistrationAnswer`, `Order`, `Payment` exist.

**Code:** `src/modules/event/` in the backend repository.

## How it works

Not built. Every row, the panel and the CSV carry only what the attendee gave at registration, their payment and their check-in ([[D-43 An organizer sees only what the attendee gave at registration]]); a stand team member reads "Exhibitor · {company}" ([[D-52 Each stand team member gets their own Event Ring and pass]]).

### What exists

- The registrations and their answers, written by the app's registration.

### Gaps

Every row of [[FR-48 Attendees Frontend Requirements|FR-48]]:

- S1 · the event's attendees searched and filtered, with question answers and tiles → [[S-122 Attendees Story|S-122]].
- S2 · one attendee with every answer. S5 · the same list as a server-made CSV.
- S3 · a free ticket to a Pin name on a free level. S4 · event invitations to several Pin names.
- S6 · refund a paid order in full until the event starts, and whether it may be ([[D-54 The organizer refunds in full until the event starts]]); the refund itself in [[BD-27 Payments & Orders Backend Delivery|BD-27]].
- S7 · an empty list and whether the event is a draft.
- The check-in column comes from [[BD-50 Check-in Backend Delivery|BD-50]].
- The [[Attendees Backend Integration]] note.

## Log

- 2026-12-04 · `in-progress`: [[FR-48 Attendees Frontend Requirements|FR-48]] approved by khaled; gaps listed against S-122 · `/backend`
