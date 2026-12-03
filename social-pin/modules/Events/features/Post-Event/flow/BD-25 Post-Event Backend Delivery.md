---
id: BD-25
type: backend-delivery
module: events
feature: post-event
status: in-progress
scope: feature
screens: [s62]
created: 2026-10-18
updated: 2026-12-03
tags: [backend-delivery, backend-delivery/in-progress, module/events, layer/backend]
---

# 🟡 Post-Event · Backend Delivery

**Feature:** [[F-25 Post-Event]] · **Status:** In progress · **Integration guide:** [[Post-Event Backend Integration]] · **Requirements:** [[FR-25 Post-Event Frontend Requirements]] · **QA:** [[Post-Event QA Backend]]

What the backend shipped for this feature and how it works. The sum of this feature's task-level Backend Delivery notes (see the *Tasks* table below).

## Endpoints, tables and code

**Endpoints**

- `POST /rings/:id/disposition`

**Tables / models:** `EventSummary`, `AnalyticsEvent`, `FollowUpAutomation`

**Code:** `src/modules/ring/ring.service.ts`

### What exists

- Ring disposition: `POST /rings/:id/disposition` (`KEEP`, `MERGE` + `mergedIntoRingId`, `AUTO_DELETE`) on a temporary Ring whose window has ended, owner only, read through `GET /rings/:id` ([[BI-08 Rings Backend Integration|BI-08]]). Nothing new is needed there for S3 and S4.
- `EventSummary` is modelled (one row per event and user, `metrics` JSON, `generatedAt`); nothing writes it.

### Gaps

From the approved [[FR-25 Post-Event Frontend Requirements]] (2026-12-03):

- `GET /events/:id/summary` → `{ status: PENDING | READY, newConnections, meetingsHeld, badgeScansOfMe, pendingRequests }` for the attendee, and `booth: { scans, meetings, leads }` for an exhibitor of the event, leads only who connected or met (D-51); counts only, never names; 404 `E_EVENT_01` for an event nobody can open (S1, S5).
- Compute and store `EventSummary`: what starts it (a job at the event's end, or the first open) is still open in [[S-62 Post-Event Story|S-62]]; needs the scans from [[F-18 Badge & QR]], the connections from [[F-14 Connections]] and the meetings from [[F-26 Meetings]].
- The `eventId` filter on `GET /connections/requests?direction=incoming` (S2): a `ConnectionRequest` carries only `source: EVENT` today, not which event, so the request needs the event it was sent from.
- The exhibitor's *Export leads* is [[BD-24 Exhibitor Backend Delivery|BD-24]]'s `…/leads.csv` (S5).
- No Gemma follow-up suggestions in v1 (S-62 S2, decided 2026-11-30).

## Log

- 2026-10-18 · split out of [[F-25 Post-Event]] when the vault moved to layers
- 2026-12-03 · `tickets/backend/M-05-events/F-25-post-event/FR-25-accepted` · [[FR-25 Post-Event Frontend Requirements]] approved by khaled against backend `main` `f8b2e2f`: `todo` → `in-progress`, the gaps rewritten from the approved list (the summary route, the stored `EventSummary`, the event filter on incoming requests; the Gemma suggestions dropped); its 2026-11-30 flag cleared.
