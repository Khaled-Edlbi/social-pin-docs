---
id: BD-24
type: backend-delivery
module: events
feature: exhibitor
status: todo
scope: feature
screens: [s63, s64, s65]
created: 2026-10-18
updated: 2026-10-29
tags: [backend-delivery, backend-delivery/todo, module/events, layer/backend]
---

# ⬜ Exhibitor · Backend Delivery

> ⚠ Affected by [[FR-24 Exhibitor Frontend Requirements]] (2026-11-30): rewritten and `ready` for your review: POST /businesses (company and first Ring together, ACTIVE), the stand team per event with their own Event Rings (D-52), the organizer's invitations with booth, payment status and file requests, accepting through the shared checkout (simulated until Stripe; free booth no order), Discoverable as a suggestion switch only, analytics as counts and leads only who connected or met with a CSV of what their card shows (D-51); proposed E_BUSINESS_07, E_EXHIBITOR_01. For /backend

**Feature:** [[F-24 Exhibitor]] · **Status:** To do · **Integration guide:** [[Exhibitor Backend Integration]] · **Requirements:** [[FR-24 Exhibitor Frontend Requirements]] · **QA:** [[Exhibitor QA Backend]]

What the backend shipped for this feature and how it works. The sum of this feature's task-level Backend Delivery notes (see the *Tasks* table below).

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** `Business`, `BusinessMember`, `Exhibitor`, `ExhibitorDocument`, `Booth`, `AnalyticsEvent`

### What exists

- Exhibitor, document and booth schema; `AnalyticsEvent` table.

### Gaps

- Business account multi-step setup, creating a business `CORPORATE` Ring.
- Team members on the stand (business members → Ring members).
- Discoverable-via-AI toggle (feeds [[F-36 Gemma AI]]).
- Analytics: QR scans, video clicks, Rings opened, leads export.

## Log

- 2026-10-18 · split out of [[F-24 Exhibitor]] when the vault moved to layers
