---
id: BD-43
type: backend-delivery
module: dashboard
feature: operator-panel
status: done
scope: feature
deployedTo: []
screens: []
depends: ["FR-43 Operator Panel Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-117 Operator Panel Story", "FR-43 Operator Panel Frontend Requirements", "BI-30 Operator Panel Backend Integration", "F-44 Organizers & Events Oversight", "F-62 Licences", "F-16 Delegated Admins", "S-74 Audit Log Story", "Ring Access Model"]
pending: ["[[FR-43 Operator Panel Frontend Requirements]]: S10 the name of what an audit entry is on", "[[S-117 Operator Panel Story]]: S2, S4 what a Ring, business or event grant gives; it is stored and nothing reads it"]
created: 2026-12-04
updated: 2026-12-30
tags: [backend-delivery, backend-delivery/done, module/dashboard, layer/backend]
---

# ✅ Operator Panel · Backend Delivery

> ⚠ Affected by [[QB-33 Operator Panel QA Backend]] (2026-12-30): QA on main dd01990, failing. First: an ADMIN can suspend someone who is staff by a GLOBAL grant, a super admin by grant included (S8, B32). Also unmet: B17, B31, B37, B40, B46, B47, B49. B-40 and B-42 fixed (613c37e, 7a8d59e), to record in the Log; B-43 open. For /backend

**Feature:** [[F-42 Operator Panel]] · **Status:** Done · **Integration guide:** [[BI-30 Operator Panel Backend Integration]] · **Requirements:** [[FR-43 Operator Panel Frontend Requirements]] · **QA:** [[QB-33 Operator Panel QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-43 Operator Panel Frontend Requirements|FR-43]] was approved. The admin routes below are on `main` in the backend repository, as of `ca2d955` (pushed 2026-12-30); [[BI-30 Operator Panel Backend Integration|BI-30]] says how to call them.

## Endpoints, tables and code

All under `/api/v1`, bearer auth, behind `RolesGuard`. "Staff" is `SUPER_ADMIN` and `ADMIN` (`PANEL_OPERATOR`); "super admin" is `SUPER_ADMIN` alone (`PANEL_SUPER_ADMIN`; `admin.roles.ts`). Anyone else gets a 403 with no `errorCode`.

| Method · path | Who | What | Story part |
|---|---|---|---|
| `GET /admin/stats` | staff | `users` (`total`, the count per status, `pro`, `newLast7Days`, `newLast30Days`, `activeLast30Days`), `rings`, `profiles`, `roles`, `auditEventsLast24Hours`, `organizers`, `publishedEvents`, `openLicenceRequests`, `businessesToVerify`, `pausedEvents`, `generatedAt` | [[S-117 Operator Panel Story\|S-117]] S1, S7 |
| `GET /admin/waiting-on-staff` | staff | licence requests to grant, businesses to verify, events paused by staff: each with its tag, company, event and date; the longest waiting first, paginated | S1 |
| `GET /admin/users` | staff | filters `search` (email or phone), `status`, `accountType`, `role`, `createdFrom`, `createdTo`, `includeDeleted`; newest sign-ups first, paginated; `meta.statusCounts` | S2, S3, S8 |
| `GET /admin/users/:id` | staff | one account, with `findableByPinName`, `counts` and `roleAssignments`; 404 `E_USER_01` | S2, S3 |
| `PATCH /admin/users/:id/status` | staff | `{ status: ACTIVE \| SUSPENDED, reason? }`; 403 `E_ADMIN_01`, `E_ADMIN_02`, 404 `E_USER_01` | S2, S3, S8 |
| `PATCH /admin/users/:id/role` | super admin | `{ role, reason? }`; 403 `E_ADMIN_01`, `E_ADMIN_02` (a super admin by GLOBAL grant only), 404 `E_USER_01` | S2, S3 |
| `GET /admin/users/:userId/roles` | staff | the grants of one account, newest first, unpaged; 404 `E_USER_01` | S2, S4 |
| `POST /admin/users/:userId/roles` | staff; a GLOBAL role, super admin | `{ roleId, scopeId? }`, answers 201 with the grant; 400 `E_ADMIN_06`, 403 `E_ADMIN_01`, `E_ADMIN_02`, `E_ADMIN_07`, 404 `E_USER_01`, `E_ADMIN_03`, 409 `E_ADMIN_05` | S2, S4, S8 |
| `DELETE /admin/users/:userId/roles/:assignmentId` | staff; a GLOBAL role, super admin | answers 200 with no body; 403 `E_ADMIN_01`, `E_ADMIN_02`, `E_ADMIN_07`, 404 `E_USER_01`, `E_ADMIN_04` | S2, S4, S8 |
| `GET /admin/roles` | staff | filters `name`, `scope`; each role with its `permissions` and `assignmentCount`; by scope then name, paginated | S5, S9 |
| `GET /admin/roles/permissions` | staff | the whole catalogue by key, unpaged, each permission with the `roles` that have it | S5, S9 |
| `GET /admin/audit-logs` | staff | filters `actorId`, `action`, `resourceType`, `resourceId`, `from`, `to`; staff changes only, newest first, paginated; each entry with its `actor`, never `metadata` | S1, S6, S10 |
| `GET /admin/audit-logs/:id` | super admin | one entry with `metadata`; 404 `E_ADMIN_08` | S6, S10 |

The `admin/licences` routes are [[F-62 Licences]]; `admin/companies` and `admin/events` are [[F-44 Organizers & Events Oversight]].

**Tables / models:** `User`, `UserRole` (the grants), `Role`, `Permission`, `RolePermission`, `AuditLog`; `RefreshToken` for the sessions. Read for the totals or a scope name: `Ring`, `Profile`, `Business`, `Event`, `Licence`, `LicenceRequest`.

**Code:** `src/modules/admin/` and `src/modules/audit/` in the backend repository.

## How it works

Every route names its roles explicitly; `RolesGuard` knows no hierarchy. It matches the platform role and the names of the person's GLOBAL grants, read again on every request. The account detail returns counts of the Rings and profiles behind an account, never the rows: an operator is not a viewer in anybody's Ring ([[Ring Access Model]]).

Every write on an account passes the same two checks: never your own account (`E_ADMIN_01`), and an operator never on an account whose platform role is `ADMIN` or `SUPER_ADMIN` (`E_ADMIN_02`). A super admin may act on another super admin. A GLOBAL grant or revoke is the super admin's, checked in the service (`E_ADMIN_07`).

A suspension revokes the account's live refresh tokens in the same transaction, and its access token stops working on the next request (401 `E_AUTH_03`). It ends the account's live PinCast there too, since `dd01990` ([[B-32 A live PinCast outlives its session|B-32]], [[BD-20 PinCast & Nearby Backend Delivery]]); reactivating does not bring it back. The scope of a grant comes from the role: GLOBAL takes no `scopeId`, every other scope needs one (`E_ADMIN_06`). The id is stored as sent; the server does not check that such a Ring, business or event exists.

A deleted account takes no status change, no role change and no grant: 404 `E_USER_01`. A grant it already has can still be revoked.

Each change writes its audit entry in the same transaction: `user.suspend`, `user.reactivate`, `admin.user.role_changed`, `role.grant`, `role.revoke`. Entries written before keep the old names (`admin.user.status_changed`, `admin.role.granted`, `admin.role.revoked`) and stay listed. **The trail is staff changes only**, by an explicit list of actions: payments are still recorded, but the list, a single entry and the 24 h count leave them out. No route edits or deletes an entry. The list never reads `metadata`; only the super admin's single-entry route does.

Errors carry `errorCode` in the body, except validation errors, the role refusal of `RolesGuard` and a plain 401.

### What exists

- [[S-117 Operator Panel Story|S-117]] S3–S7 as listed above: the totals with "signed in, last 30 days" (`activeLast30Days`) and Pro accounts, which answers the story's open question on `GET /admin/stats`; the plan filter (`accountType`); the reason on a role or status change.
- For the account panel: `findableByPinName`, and `counts.activeSessions` for "Signed in on" (sessions neither revoked nor expired).
- For the audit trail and the catalogue: the `actor` (contact and platform role) on each entry, and the roles that have each permission.
- Since 2026-12-22 (merges `b611dbd`, `3439b18`): the count behind each status chip (`meta.statusCounts` on `GET /admin/users`), the readable scope name on a grant (`scopeName`), the published events and paused events counts on `GET /admin/stats`, and the `event.*` audit actions (`event.pause`, `event.resume`, `event.take_down`).
- With the licences (merge `929242b`, pushed 2026-12-28): on `GET /admin/stats`, the organizers tile counts companies with a live licence, `openLicenceRequests` replaces `openOrganizerRequests`, and `businessesToVerify` is new; the audit actions `licence.verify`, `licence.ask`, `licence.grant`, `licence.decline`, `licence.change`, `licence.suspend` and `licence.restore`.
- Since 2026-12-28 (merge `997fe14`): the waiting-on-staff list; the staff-only trail; suspend, reactivate, grant and revoke as actions of their own; a deleted account refused.
- The wire shapes, filters and errors are in [[BI-30 Operator Panel Backend Integration|BI-30]].

### Gaps

- What an entry was on, by name: only `resourceType` and `resourceId` are returned → [[S-117 Operator Panel Story|S-117]] S10.
- An action of its own for a recorded payment: it is in the `metadata` of `licence.grant` → S10.
- An `errorCode` on the 403 of a caller who is not staff, or not a super admin: `RolesGuard` sends none → S3.
- What a Ring, business or event grant gives: the grant is stored and listed, but no access check reads it. RING_ADMIN granted here makes nobody an admin of the Ring (those are the `ring_admins` rows of [[F-16 Delegated Admins]]), and revoking it stops nothing → S2, S4.
- The roles `BUSINESS_STAFF` and `EVENT_SCANNER` of the grant dialog: the seeded catalogue has neither → S2, S8.
- An operator made by a GLOBAL grant: the routes let them in, but `adminConsoleRole` on `GET /organizer/workspaces` reads the platform role only, so the chooser does not offer them the console; `E_ADMIN_02` does not protect their account either → S2, S8.
- The number of holders of a role: `assignmentCount` counts grants, so a person with two counts twice, and accounts holding the platform role of the same name are not counted → S9.
- The counts of the account panel (`profiles`, `ownedRings`, `ringMemberships`) include deleted profiles and Rings and ended memberships → S2.
- "None acts on an account at or above its own privilege": a super admin can act on another super admin → [[F-42 Operator Panel]], product rules.

## Log

- 2026-12-04 · `in-progress`: [[FR-43 Operator Panel Frontend Requirements|FR-43]] approved by khaled; the admin routes already on `main` recorded, the gaps listed against S-117 · `/backend`
- 2026-12-04 · flagged [[S-117 Operator Panel Story]]: the open question on GET /admin/stats is answered: it returns activeLast30Days and the Pro count; per-status counts on GET /admin/users and a readable scope name in the grants are gaps on BD-43. For /pm
- 2026-12-22 · [[FR-43 Operator Panel Frontend Requirements|FR-43]] approved again by khaled, on the licence model; *What exists* and *Gaps* brought to `main`; what is left waits on the licences · `/backend`
- 2026-12-22 · the licences merged to the backend's `main` (`929242b`, not pushed): the live-licence tile, the two counts and the `licence.*` actions recorded; the waiting-on-staff list started on branch `dashboard/F-42/waiting-on-staff` · `/backend`
- 2026-12-28 · the backend's `main` pushed (`929242b`) · BI-30 written · `/backend`
- 2026-12-28 · merged to the backend's `main` (`997fe14`; branch `dashboard/F-42/waiting-on-staff` and `2cc5105`, no migration) · S1 the waiting-on-staff list; S10 the trail holds staff actions only, decided by khaled 2026-12-22, with the names S10 filters on; S2 a deleted account refuses a status, a role or a grant. Written up 2026-12-30 · `/backend`
- 2026-12-30 · merged to the backend's `main` (`dd01990`, pushed; branch `B-32/pincast/end-with-session`) · a suspension ends the account's live PinCast ([[B-32 A live PinCast outlives its session|B-32]]); the route's answer is unchanged · `/backend`
- 2026-12-30 · flagged [[S-117 Operator Panel Story]]: On main at ca2d955: the waiting-on-staff list, the audit trail showing staff changes only, and a deleted account can no longer be changed, which closes that open point of the 2026-12-28 flag. For /pm
