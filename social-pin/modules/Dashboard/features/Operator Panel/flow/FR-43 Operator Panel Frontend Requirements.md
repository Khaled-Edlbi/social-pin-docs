---
id: FR-43
type: frontend-requirements
module: dashboard
feature: operator-panel
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-117 Operator Panel Story", "F-44 Organizers & Events Oversight", "FR-44 Organizers & Events Oversight Frontend Requirements", "FR-45 Organizer Account & Team Frontend Requirements", "S-74 Audit Log Story", "D-78 Licences in the first release", "FR-55 Licences Frontend Requirements", "S-129 Licences Story", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-30
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Operator Panel · Frontend Requirements

> Blocked by default until [[S-117 Operator Panel Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-42 Operator Panel]] · **Status:** Approved 2026-12-22 by khaled, brought to the approved S-117 and D-75 (approved 2026-12-22 by Omar Fostok with the licence model of D-78; first approved 2026-12-04 by khaled) · **Story:** [[S-117 Operator Panel Story]] · **Backend Integration:** [[BI-30 Operator Panel Backend Integration]]

Written by the **frontend** team, read by the backend: what the client needs to build the Admin Console screens of the story, and whether each need is met today. The screens are the Admin Console page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-admin); they have no ids in [[Screen Index]], so each section links its artboard. The admin routes below are the ones [[S-117 Operator Panel Story|S-117]] S3–S7 records as built; **no Backend Integration note documents them yet**, so they are marked ✅ on the story's word and the backend confirms each one (shape, filters, role) in [[BI-30 Operator Panel Backend Integration]].

## Per screen

### [Admin · Overview](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminOverview) (S1)

- Needs: the platform totals with `generatedAt` (accounts not deleted, signed in in the last 30 days, Pro accounts, live Rings, profiles, organizers (companies with a live licence), published events, audit events in 24 h); the accounts by status (active, pending verification, suspended, deleted); **Waiting on staff**: licence requests to grant, businesses waiting for verification and events paused by staff, each with its company, date and tag (Licence request, Verification, Paused), each opening Licences or Events; the newest audit entries (when, who, action, on what). **Refresh** reads the totals again.
- Source today: `GET /admin/stats` for the totals (`activeLast30Days` and the Pro count included, [[BD-43 Operator Panel Backend Delivery|BD-43]]), the lifecycle counts and the 24 h audit count; `GET /admin/audit-logs` (newest first, small limit) for the latest actions. Not yet: organizers (companies with a live licence) and published events ([[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]]); the waiting-on-staff list ([[S-129 Licences Story|S-129]] S7–S8, [[S-118 Organizers & Events Oversight Story|S-118]] S4; the licence requests and verifications are [[FR-55 Licences Frontend Requirements|FR-55]]'s).

### The Admin Console frame (every screen, S1)

- Needs: who is signed in (name, contact) and their platform role (`SUPER_ADMIN` or `ADMIN`), to show the foot of the sidebar, to hide what an operator may not do (S8) and to refuse the console to anyone else.
- Source today: the session's user and role, as the app reads them ([[Frontend Contract]]); the chooser and "Switch workspace" are [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]].
- The sidebar carries **Licences** in place of Organizers, before Events ([[D-78 Licences in the first release]]: the Licences list replaces the Organizers tab); its screen is [[FR-55 Licences Frontend Requirements|FR-55]] S7–S11. No new need here: the entry shows to staff as the others do.

### [Admin · Accounts](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminAccounts) (S2)

- Needs: a list of accounts searched by email or phone and filtered by plan (free, pro), platform role, joined window (7 days, 30 days, this year, a date range) and status; the count per status for the chips; per row the contact, plan, role, status, joined date; the total for the count line.
- Source today: `GET /admin/users` (S3). The backend confirms it filters by plan and returns the per-status counts; if not, those two are new rows.

### Account panel (S2, S8)

- Needs: one account by id: id, contact, status, plan, last sign-in, email verified, phone verified, findable by Pin name, deleted on; **counts only** of Rings owned, Ring memberships, profiles and devices signed in on; its scoped role grants (role, scope type, scope name and id, assignment id). Actions: set the platform role with an optional reason; suspend with a reason; reactivate; grant and revoke scoped roles.
- Source today: `GET /admin/users/:id`, `PATCH /admin/users/:id/role`, `PATCH /admin/users/:id/status`, `GET` / `POST /admin/users/:userId/roles`, `DELETE /admin/users/:userId/roles/:assignmentId` (S3, S4). Needed in the grant list: a readable scope name (for example "Ring Alma Team"), not only its id.

### [Admin · Dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminDialogs) (S2)

- Needs: suspend (reason, kept in the audit trail); grant a role (the role, and the Ring, business or event id when the role is scoped); revoke (assignment id). The list of grantable roles with their scope type, so the dialog shows only the GLOBAL ones to a super admin.
- Source today: the routes above, and `GET /admin/roles` for the roles and their scope.

### [Admin · Accounts, as an operator](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminOperator) (S8)

- Needs: the signed-in role, to show the platform role read-only, to offer only the scoped roles and to replace actions with text on the operator's own account and on accounts at or above their level. The client cannot tell "at or above my level" from the list today: it needs the target's platform role (in the list and the panel) and compares it with its own.
- Source today: the role is in the list and panel rows (S3). The server refuses on its own whatever the screen shows (`E_ADMIN_01`, `E_ADMIN_02`).
- The operator notice also lists "Granting, verifying, changing or suspending a licence (you can read the requests and the list)": static text, no new need; the licence actions are refused to an operator by the server ([[FR-55 Licences Frontend Requirements|FR-55]]).

### [Admin · Roles & permissions](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminRoles) (S9)

- Needs: every role with its name, description, scope, permission keys and holder count; who can grant it; the whole permission catalogue (key, what it allows, the roles that have it), unpaged.
- Source today: `GET /admin/roles`, `GET /admin/roles/permissions` (S5). Who can grant a role is derived on the client from its scope (GLOBAL: super admin only) unless the backend returns it.
- `EVENT_SCANNER` is a platform grant made by staff; it is **not** the **Door scanner** of a company's team, which is a team role the company's owner gives ([[D-75 Three team roles across all company events]], [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]]). The screen says so where it describes `EVENT_SCANNER`; no new need here.

### [Admin · Audit trail](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminAudit) (S10)

- Needs: entries filtered by who, action, resource kind (accounts, role grants, licences, events) and time window (24 h, 7 days, 30 days, a range); per row when, who, action and what it was on. One entry: id, action, who, on what, when, IP, device, and `metadata` ("What changed") for a super admin only.
- Source today: `GET /admin/audit-logs`, `GET /admin/audit-logs/:id` (S6; the detail is super-admin-only). The **Action** filter offers `user.suspend`, `user.reactivate`, `role.grant`, `licence.grant`, `licence.suspend`, `event.pause`. Not yet: the `licence.*` actions (grant, verify, ask for more details, decline, change limits, record a payment, suspend, restore; [[FR-55 Licences Frontend Requirements|FR-55]]) and the `event.*` actions ([[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]]).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Platform totals, lifecycle counts, audit events in 24 h, `generatedAt` | `GET /admin/stats` | ✅ (per S-117; no Backend Integration note yet) | [[S-117 Operator Panel Story\|S-117]] S7 |
| "Signed in, last 30 days" and "Pro accounts" in the totals | `GET /admin/stats` | ✅ `activeLast30Days` and the Pro count are returned ([[BD-43 Operator Panel Backend Delivery\|BD-43]], 2026-12-04) | [[S-117 Operator Panel Story\|S-117]] S1 |
| Organizers and published events counts | `GET /admin/stats` | ✅ | [[S-118 Organizers & Events Oversight Story\|S-118]] S5 |
| Waiting on staff: licence requests to grant, businesses to verify, events paused by staff, each with company, date and tag | `GET /admin/waiting-on-staff` | ✅ | [[S-117 Operator Panel Story\|S-117]] S1, [[S-129 Licences Story\|S-129]] S7–S8, [[S-118 Organizers & Events Oversight Story\|S-118]] S4 |
| Accounts, searched and filtered, with per-status counts | `GET /admin/users` | ✅ (per S-117; the plan filter and the per-status counts to confirm) | [[S-117 Operator Panel Story\|S-117]] S3 |
| One account, counts only, with its grants | `GET /admin/users/:id` | ✅ (per S-117) | [[S-117 Operator Panel Story\|S-117]] S3 |
| Set the platform role, with a reason | `PATCH /admin/users/:id/role` | ✅ (per S-117; the reason field to confirm) | [[S-117 Operator Panel Story\|S-117]] S3 |
| Suspend or reactivate, with a reason | `PATCH /admin/users/:id/status` | ✅ (per S-117; the reason field to confirm) | [[S-117 Operator Panel Story\|S-117]] S3 |
| List, grant, revoke scoped roles, with a readable scope name | `GET` / `POST /admin/users/:userId/roles`, `DELETE /admin/users/:userId/roles/:assignmentId` | ✅ (per S-117; the scope name to confirm) | [[S-117 Operator Panel Story\|S-117]] S4 |
| Roles with scope, permissions and holder counts | `GET /admin/roles` | ✅ (per S-117) | [[S-117 Operator Panel Story\|S-117]] S5 |
| The whole permission catalogue, unpaged | `GET /admin/roles/permissions` | ✅ (per S-117) | [[S-117 Operator Panel Story\|S-117]] S5 |
| Audit entries, filtered by who, action, resource, window | `GET /admin/audit-logs` | ✅ (per S-117) | [[S-117 Operator Panel Story\|S-117]] S6 |
| One audit entry with `metadata`, super admin only | `GET /admin/audit-logs/:id` | ✅ (per S-117) | [[S-117 Operator Panel Story\|S-117]] S6 |
| `licence.*` (suspend and restore included) and `event.*` audit actions | `GET /admin/audit-logs` | ✅ | [[S-129 Licences Story\|S-129]] S8–S11, [[S-118 Organizers & Events Oversight Story\|S-118]] S4 |

## Behaviour expectations

- Refetch / realtime: no realtime. Overview reads on open and on **Refresh**, and shows "Figures as of {generatedAt}", never "live". After every mutation (role, status, grant, revoke) refetch the panel and the list row; the Overview totals refetch on next open.
- Caching keys: `admin:stats`, `admin:users:{filters}`, `admin:user:{id}`, `admin:user:{id}:roles`, `admin:roles`, `admin:permissions` (long-lived: seeded data), `admin:audit:{filters}`, `admin:audit:{id}`.
- Pagination / ordering: accounts and audit entries paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`), `meta.total` for the count line; audit newest first; the permission catalogue unpaged.
- Role-aware UI: what an operator may not do is shown as the story's text, never as a disabled button that fails (S8); the server stays the authority, and a refusal that still comes back is shown as below.
- Mutations: one request in flight per action; the reason is sent with the change and never shown to the person.
- Privacy: the client asks for and shows counts only; no route that returns a profile, a Ring or a membership is called from the console.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again, back to the sign-in screen ([[FR-45 Organizer Account & Team Frontend Requirements\|FR-45]]) |
| 401 (account suspended while signed in) | `E_AUTH_03` | Signed out at once, the suspended screen of FR-45 |
| 403 not staff, or not super admin for a super-admin-only route | to be defined by [[S-117 Operator Panel Story\|S-117]] S3 | Leave the console for the chooser; on a single action, "Ask the super admin if something needs doing here." |
| refusal on a target off-limits (own account, at or above the operator's level) | `E_ADMIN_01`, `E_ADMIN_02` | The S8 line for that case; no reason beyond it |
| refusal on a grant (missing or extra scope id, duplicate grant, GLOBAL by an operator, unknown assignment) | `E_ADMIN_03` to `E_ADMIN_07` | Keep the dialog open with a short line per case; refetch the grants |
| 404 audit entry | `E_ADMIN_08` | "This entry isn't there"; back to the list |
| network or 5xx | — | "This didn't load" · "Check your connection and try again." · Try again |

## Blocked by

- No decision card. Rows waiting on other work: the organizers and events counts, the waiting-on-staff list and the `licence.*` ([[FR-55 Licences Frontend Requirements|FR-55]]) / `event.*` audit actions on [[S-118 Organizers & Events Oversight Story|S-118]] ([[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]]).
- Every ✅ row waits on the backend confirming it in [[BI-30 Operator Panel Backend Integration]].

## Sign-off

- Approved by: khaled · on: 2026-12-04 (as written then)
- 2026-12-22 · set 📨 ready again by the frontend: the licence model of D-78: Waiting on staff lists licence requests to grant or verify, the audit trail's `licence.*` actions and the Licences resource kind, the Licences sidebar entry (FR-55); waiting on the backend's review
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-117 and D-75: Waiting on staff (licence requests, verifications, paused events, with tags); the stats question answered from BD-43; Licences in place of Organizers; the operator notice's licence line; EVENT_SCANNER is not the team's Door scanner; `licence.suspend` and `licence.restore` among the audit actions; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-117 · on `main`: the plan filter, the per-status counts (`meta.statusCounts`), the reason on a role or status change and the readable scope name (`scopeName`) · `/backend`
