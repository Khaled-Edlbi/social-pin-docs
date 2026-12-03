---
id: BD-24
type: backend-delivery
module: events
feature: exhibitor
status: in-progress
scope: feature
screens: [s63, s64, s65]
created: 2026-10-18
updated: 2026-12-03
tags: [backend-delivery, backend-delivery/in-progress, module/events, layer/backend]
---

# 🟡 Exhibitor · Backend Delivery

**Feature:** [[F-24 Exhibitor]] · **Status:** In progress · **Integration guide:** [[Exhibitor Backend Integration]] · **Requirements:** [[FR-24 Exhibitor Frontend Requirements]] · **QA:** [[Exhibitor QA Backend]]

What the backend shipped for this feature and how it works. The sum of this feature's task-level Backend Delivery notes (see the *Tasks* table below).

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** `Business`, `BusinessMember`, `Exhibitor`, `ExhibitorDocument`, `Booth`, `AnalyticsEvent`

### What exists

- Exhibitor, document and booth schema; `AnalyticsEvent` table.

### Gaps

Every route of [[FR-24 Exhibitor Frontend Requirements|FR-24]] (approved 2026-12-03) is still to build:

- S1, the setup: `POST /businesses` (the `DRAFT` with its first company Ring in one transaction; a second 409 `E_BUSINESS_07`), `PATCH /businesses/:id` (each step, `setupStep`; owner only), `POST /businesses/:id/finish` (`ACTIVE`, or 400 `E_BUSINESS_08` with `missing`); which fields *Finish* requires is to be named here. New columns: `setupStep`, `socialLinks` (`about` is `description`).
- S2, the team: an accepted company Ring invitation makes a `BusinessMember` `ACTIVE` with `joinedAt`; the stand team per event, each registered as an exhibitor with their own Event Ring and pass (D-52). Its path is to be named here: `/events/:id/exhibitors/:exhibitorId` is F-23's.
- S3, the booth: the organizer's invitations, accept (an order through the shared checkout, none for a free booth) and decline (409 `E_EXHIBITOR_01` once answered), file requests with an upload each. `ExhibitorDocument.fileId` is required today, so a request with no file yet needs a schema change.
- S5: *Discoverable* per event (today `Business.isAiDiscoverable` is per company).
- S6: analytics as counts only, leads only who connected or met, the leads CSV (D-51). No service writes `AnalyticsEvent` yet.

## Log

- 2026-10-18 · split out of [[F-24 Exhibitor]] when the vault moved to layers
- 2026-12-03 · `tickets/backend/M-05-events/F-24-exhibitor/FR-24-accepted` · [[FR-24 Exhibitor Frontend Requirements]] approved by khaled after the backend review against S-59 and backend `main` `f8b2e2f`: `todo` → `in-progress`. *Gaps* rewritten from the approved list. Cleared FR-24's two flags (2026-11-30, 2026-12-01): both answered by the review. Nothing shipped yet
