---
id: BD-43
type: backend-delivery
module: dashboard
feature: operator-panel
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-43 Operator Panel Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-117 Operator Panel Story", "FR-43 Operator Panel Frontend Requirements", "F-44 Organizers & Events Oversight", "S-74 Audit Log Story", "Ring Access Model"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Operator Panel · Backend Delivery

**Feature:** [[F-42 Operator Panel]] · **Status:** In progress · **Integration guide:** [[Operator Panel Backend Integration]] · **Requirements:** [[FR-43 Operator Panel Frontend Requirements]] · **QA:** [[Operator Panel QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-43 Operator Panel Frontend Requirements|FR-43]] was approved. The admin routes below are on `main` in the backend repository (`src/modules/admin/`); no Backend Integration note documents their shapes yet.

## Endpoints, tables and code

**Endpoints** (on `main`, every one behind `RolesGuard`: `PANEL_OPERATOR` is `SUPER_ADMIN` and `ADMIN`, `PANEL_SUPER_ADMIN` is `SUPER_ADMIN` alone; `admin.roles.ts`)

- `GET /admin/stats`: platform totals, lifecycle counts, audit events in 24 h, `activeLast30Days`, Pro accounts, `generatedAt`
- `GET /admin/users` (filters `search` on email or phone, `status`, `accountType`, `role`, `createdFrom`, `createdTo`, `includeDeleted`; newest sign-ups first, paginated), `GET /admin/users/:id`
- `PATCH /admin/users/:id/role`, `PATCH /admin/users/:id/status`, both with an optional `reason`
- `GET` / `POST /admin/users/:userId/roles`, `DELETE /admin/users/:userId/roles/:assignmentId`
- `GET /admin/roles`, `GET /admin/roles/permissions`
- `GET /admin/audit-logs`, `GET /admin/audit-logs/:id` (the detail is super-admin-only)

**Tables / models:** `User`, `RoleAssignment`, `Role`, `Permission`, `AuditLog` (existing).

**Code:** `src/modules/admin/` in the backend repository.

## How it works

Every route names its roles explicitly; `RolesGuard` knows no hierarchy. The account detail returns counts of the Rings and profiles behind an account, never the rows: an operator is not a viewer in anybody's Ring ([[Ring Access Model]]). The refusals are `E_ADMIN_01` to `E_ADMIN_08` (off-limits target, grant rules, audit entry not found).

### What exists

- [[S-117 Operator Panel Story|S-117]] S3–S7 as listed above: the totals with "signed in, last 30 days" (`activeLast30Days`) and Pro accounts, which answers the story's open question on `GET /admin/stats`; the plan filter (`accountType`); the reason on a role or status change.
- Since 2026-12-22 (merges `b611dbd`, `3439b18`): the count behind each status chip (`meta.statusCounts` on `GET /admin/users`), the readable scope name on a grant (`scopeName`), the published events and paused events counts on `GET /admin/stats`, and the `event.*` audit actions.
- With the licences (merge `929242b`): on `GET /admin/stats`, the organizers tile counts companies with a live licence, `openLicenceRequests` replaces `openOrganizerRequests`, and `businessesToVerify` is new; the audit actions `licence.verify`, `licence.ask`, `licence.grant`, `licence.decline`, `licence.change`, `licence.suspend` and `licence.restore`.

### Gaps

- The waiting-on-staff list itself (licence requests, verifications, paused events, each with company, date and tag): only its counts are returned → [[S-117 Operator Panel Story|S-117]] S1.
- The 403 for a non-staff caller has no `ErrorCode` of its own until the error contract lands → [[S-87 Error Contract Story|S-87]].
- The [[Operator Panel Backend Integration]] note with the wire shapes.

## Log

- 2026-12-04 · `in-progress`: [[FR-43 Operator Panel Frontend Requirements|FR-43]] approved by khaled; the admin routes already on `main` recorded, the gaps listed against S-117 · `/backend`
- 2026-12-04 · flagged [[S-117 Operator Panel Story]]: the open question on GET /admin/stats is answered: it returns activeLast30Days and the Pro count; per-status counts on GET /admin/users and a readable scope name in the grants are gaps on BD-43. For /pm
- 2026-12-22 · [[FR-43 Operator Panel Frontend Requirements|FR-43]] approved again by khaled, on the licence model; *What exists* and *Gaps* brought to `main`; what is left waits on the licences · `/backend`
- 2026-12-22 · the licences merged to the backend's `main` (`929242b`, not pushed): the live-licence tile, the two counts and the `licence.*` actions recorded; the waiting-on-staff list started on branch `dashboard/F-42/waiting-on-staff` · `/backend`
