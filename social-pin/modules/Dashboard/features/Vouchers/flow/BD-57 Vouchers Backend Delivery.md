---
id: BD-57
type: backend-delivery
module: dashboard
feature: vouchers
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-58 Vouchers Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-132 Vouchers Story", "FR-58 Vouchers Frontend Requirements", "D-74 Exhibitors publish vouchers, staff scan them", "D-75 Three team roles across all company events", "BD-56 Exhibitor Workspace Backend Delivery", "BD-53 Event Settings & Templates Backend Delivery", "BD-51 Event Analytics & Reports Backend Delivery"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Vouchers · Backend Delivery

**Feature:** [[F-61 Vouchers]] · **Status:** In progress · **Integration guide:** [[Vouchers Backend Integration]] · **Requirements:** [[FR-58 Vouchers Frontend Requirements]] · **QA:** [[Vouchers QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-22, after [[FR-58 Vouchers Frontend Requirements|FR-58]] was approved; nothing of this feature is on `main` yet. It is built after the exhibitor workspace, whose roles and stand scan it uses.

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** none yet.

**Code:** nothing yet.

## How it works

Not built. A voucher is live at once, is used only by the stand's scan, and its figures are counts that name nobody ([[D-74 Exhibitors publish vouchers, staff scan them]]).

### What exists

- Nothing of the vouchers.

### Gaps

Every row of [[FR-58 Vouchers Frontend Requirements|FR-58]]:

- S1, S2 · publish one; the company's vouchers with their counts and state; end one now → [[S-132 Vouchers Story|S-132]].
- S3 · use one by scanning the visitor's code, with its limits per person and in total; the tile.
- S4 · the organizer's list and tiles; hide and show; the module off, with the counts kept ([[BD-53 Event Settings & Templates Backend Delivery|BD-53]]).
- S5 · an exhibitor's live vouchers for people registered at the event; save and unsave.
- The [[Vouchers Backend Integration]] note.

## Log

- 2026-12-22 · `in-progress`: work started in the session that builds the exhibitor workspace first; branch `dashboard/F-61/vouchers`; gaps listed against S-132 · `/backend`
