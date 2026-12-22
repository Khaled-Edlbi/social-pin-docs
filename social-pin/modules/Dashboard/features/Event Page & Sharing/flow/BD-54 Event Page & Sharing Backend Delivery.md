---
id: BD-54
type: backend-delivery
module: dashboard
feature: event-page
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-53 Event Page & Sharing Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-127 Event Page & Sharing Story", "FR-53 Event Page & Sharing Frontend Requirements", "D-72 The app builds the event page", "D-70 Speakers without a Pin get a private invitation", "BD-46 Event Setup & Publishing Backend Delivery", "BD-53 Event Settings & Templates Backend Delivery", "BD-58 Sub-events Backend Delivery", "BD-22 Events Before Backend Delivery"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Event Page & Sharing · Backend Delivery

**Feature:** [[F-53 Event Page & Sharing]] · **Status:** In progress · **Integration guide:** [[Event Page & Sharing Backend Integration]] · **Requirements:** [[FR-53 Event Page & Sharing Frontend Requirements]] · **QA:** [[Event Page & Sharing QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-22, after [[FR-53 Event Page & Sharing Frontend Requirements|FR-53]] was approved; nothing of this feature is on `main` yet. It is built after the event settings and the sub-events, whose parts it shows.

## Endpoints, tables and code

**Endpoints:** none of its own yet. Related on `main`: `GET /organizer/events/:eventId/preview`, the app's event detail for the organizer, a draft included ([[BD-46 Event Setup & Publishing Backend Delivery|BD-46]]).

**Tables / models:** none yet.

**Code:** nothing yet; the event's reads are `src/modules/event/` and `src/modules/event-setup/` in the backend repository.

## How it works

Not built. The app builds the page from the event's own data; nothing edits it ([[D-72 The app builds the event page]]).

### What exists

- The organizer's preview of the event detail, a draft included.

### Gaps

Every row of [[FR-53 Event Page & Sharing Frontend Requirements|FR-53]]:

- S1 · the page's parts, shown or not, with the figure of each → [[S-127 Event Page & Sharing Story|S-127]].
- S2, S3 · the share link, the link straight to the form, and the organizer's own page link.
- S4 · the preview with a sample of each part; the read-only web page at the share link, with Open in app.
- **Open on S-127:** how Private differs from Unlisted.
- The [[Event Page & Sharing Backend Integration]] note.

## Log

- 2026-12-22 · `in-progress`: work started in the session that builds the event settings first; branch `dashboard/F-53/event-page`; gaps listed against S-127 · `/backend`
