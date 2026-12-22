---
id: BD-52
type: backend-delivery
module: dashboard
feature: licences
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-55 Licences Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-129 Licences Story", "FR-55 Licences Frontend Requirements", "D-78 Licences in the first release", "D-42 An organizer is an approved company", "BD-45 Organizer Account & Team Backend Delivery", "BD-43 Operator Panel Backend Delivery", "BD-46 Event Setup & Publishing Backend Delivery"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Licences · Backend Delivery

**Feature:** [[F-62 Licences]] · **Status:** In progress · **Integration guide:** [[Licences Backend Integration]] · **Requirements:** [[FR-55 Licences Frontend Requirements]] · **QA:** [[Licences QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-22, when [[FR-55 Licences Frontend Requirements|FR-55]] was approved; nothing of this feature is on `main` yet.

## Endpoints, tables and code

**Endpoints:** none yet. The older model the licence replaces is on `main`: `GET` / `POST /businesses/:id/organizer-request` ([[BD-45 Organizer Account & Team Backend Delivery|BD-45]]) and the staff's `/admin/organizer-requests` routes ([[BD-44 Organizers & Events Oversight Backend Delivery|BD-44]]).

**Tables / models:** none yet; `BusinessOrganizerRequest` holds the older request.

**Code:** `src/modules/business/` and `src/modules/admin/` in the backend repository hold the older model.

## How it works

Not built. A company organizes events while it holds a live licence ([[D-78 Licences in the first release]]).

### What exists

- Nothing of the licence: a company organizes today by its approved request.

### Gaps

Every row of [[FR-55 Licences Frontend Requirements|FR-55]]:

- S1, S4, S5 · the plans; ask for a licence with a plan and the business details; renew or upgrade; change the business details → [[S-129 Licences Story|S-129]].
- S2, S3 · the licence with its use per limit and per event; the warnings at 80% and 100%; a refusal of its own at each limit.
- S6, S11 · the end, the warning 30 days before, suspend and restore: drafts stay, live events run on, nothing new is published.
- S7–S10 · the staff's list and detail; verify, ask for more details, grant, decline, change the limits; the `licence.*` audit entries.
- The older organizer request replaced, and the companies approved under it carried over.
- **Held:** refusing to create an event at the event limit (S3). S-120 S2 always allows a draft and D-78 puts the limit on publishing; the PM settles it on S-129.
- The [[Licences Backend Integration]] note.

## Log

- 2026-12-22 · `in-progress`: [[FR-55 Licences Frontend Requirements|FR-55]] approved by khaled; gaps listed against S-129 · `/backend`
- 2026-12-22 · flagged [[S-129 Licences Story]]: S3 refuses to create an event at the event limit, while S-120 S2 always allows a draft and D-78 puts the limit on publishing: which one? Held until answered. For /pm
