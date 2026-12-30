---
id: BI-30
type: backend-integration
module: dashboard
feature: operator-panel
status: current
scope: feature
screens: []
depends: ["BD-43 Operator Panel Backend Delivery"]
affects: ["frontend-delivery"]
related: ["S-117 Operator Panel Story", "FR-43 Operator Panel Frontend Requirements", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "F-44 Organizers & Events Oversight", "F-62 Licences", "BI-29 Organizer Account & Team Backend Integration", "Frontend Contract", "Frontend API Guide"]
pending: []
created: 2026-12-28
updated: 2026-12-30
tags: [backend-integration, backend-integration/current, module/dashboard, layer/backend]
---

# 🔌 Operator Panel · Backend Integration

**Feature:** [[F-42 Operator Panel]] · **Backend:** [[BD-43 Operator Panel Backend Delivery]] · **Requirements:** [[FR-43 Operator Panel Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how the Admin Console calls what was delivered for [[S-117 Operator Panel Story|S-117]]. It matches the backend's `main` at `ca2d955` (pushed 2026-12-30). The screens are the Admin Console page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-admin); they have no ids in [[Screen Index]]. Every path is under `/api/v1` with the bearer token.

The Licences screen is [[F-62 Licences]] ([[BI-34 Licences Backend Integration|BI-34]]) and the Events screen is [[F-44 Organizers & Events Oversight]]; their routes are not here.

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| Frame (S1) | opens the console | `GET /organizer/workspaces` for `adminConsoleRole` ([[BI-29 Organizer Account & Team Backend Integration\|BI-29]]), `GET /users/me` for the signed-in contact and `role` |
| Overview (S1) | opens it, presses Refresh | `GET /admin/stats` |
| Overview, Waiting on staff (S1) | opens it, pages | `GET /admin/waiting-on-staff` |
| Overview, latest actions (S1) | opens it | `GET /admin/audit-logs?limit=5` |
| Accounts (S2, S8) | searches, filters, picks a status chip, pages | `GET /admin/users` |
| Account panel (S2, S8) | opens a row | `GET /admin/users/:id` (the grants are in it) |
| Account panel, platform role (S2) | saves a role | `PATCH /admin/users/:id/role` `{ role, reason? }`, super admin only |
| Suspend and reactivate dialogs (S2, S8) | suspends or reactivates | `PATCH /admin/users/:id/status` `{ status, reason? }` |
| Grant a role dialog (S2, S8) | opens it, grants | `GET /admin/roles?limit=50`, then `POST /admin/users/:userId/roles` `{ roleId, scopeId? }` |
| Revoke dialog (S2, S8) | revokes | `DELETE /admin/users/:userId/roles/:assignmentId` |
| Scoped role grants (S2, S8) | after a grant or a revoke | `GET /admin/users/:userId/roles` |
| Roles and permissions (S9) | opens it | `GET /admin/roles?limit=50`, `GET /admin/roles/permissions` |
| Audit trail (S10) | filters, pages | `GET /admin/audit-logs` |
| Audit entry (S10) | opens an entry | `GET /admin/audit-logs/:id`, super admin only; an operator reads the list row |

## Flow

1. Read `adminConsoleRole` from `GET /organizer/workspaces`. `SUPER_ADMIN` or `ADMIN` opens the console; null does not.
2. On Overview, read the stats, the waiting list and the newest audit entries side by side. Show `generatedAt` as "Figures as of". Refresh reads the stats again.
3. On Accounts, send the filters and `skip`/`limit`. The table comes from `data`, the count line from `meta.total`, the chips from `meta.statusCounts`.
4. Open a row with `GET /admin/users/:id`. Compare the target's `id` and `role` with your own before you show any action.
5. A role or status change answers the account in the **list row** shape, without counts or grants. Update the row from it, and read the panel again.
6. For a grant, read the roles first: the request takes the role's `id`, never its name. `scope` on the role says whether to ask for an id. The answer is the new grant, with its `scopeName`.
7. A revoke answers 200 with an empty body. Read the grants again.
8. In Audit trail, a super admin opens an entry by id to get `metadata`. An operator's entry card is drawn from the list row, which has everything else.

## Shapes that matter

### Lists

Every list answers `{ data, meta: { total } }`. The paged ones take `limit` (1 to 50, 20 by default) and `skip` (0 by default). A parameter that is not listed here is a 400.

| Route | Paged | Filters | Order |
|---|---|---|---|
| `GET /admin/waiting-on-staff` | yes | none | longest waiting first, no date last |
| `GET /admin/users` | yes | `search` (part of the email or the phone, any case), `status`, `accountType`, `role` (one value each), `createdFrom`, `createdTo` (ISO dates, both ends included), `includeDeleted` (`true` or `false`, `false` by default) | newest sign-up first |
| `GET /admin/users/:userId/roles` | no | none | newest grant first |
| `GET /admin/roles` | yes | `name` (part of it, any case), `scope` | scope, then name |
| `GET /admin/roles/permissions` | no | none | key, A to Z |
| `GET /admin/audit-logs` | yes | `actorId` (uuid), `action` (exact, up to 120 characters), `resourceType` (exact, up to 60 characters), `resourceId` (uuid), `from`, `to` (ISO dates, both ends included) | newest first |

A date without a time is read as midnight UTC, so send full instants for "to the end of this day".

### Enums

- `status`: `PENDING | ACTIVE | SUSPENDED | DELETED`. `PATCH …/status` takes only `ACTIVE` and `SUSPENDED`. Suspending ends the account's sessions and, since `dd01990`, its live PinCast; reactivating brings neither back.
- `accountType` (the plan): `FREE | PRO`.
- `role` on an account (the platform role): `SUPER_ADMIN | ADMIN | ORGANIZER | EXHIBITOR | USER`.
- `scope` and `scopeType`: `GLOBAL | EVENT | BUSINESS | RING`.

### Overview

```json
// GET /admin/stats: no field is ever null
{
  "users": { "total": 1284, "pending": 40, "active": 1200, "suspended": 4, "deleted": 40,
    "pro": 96, "newLast7Days": 31, "newLast30Days": 120, "activeLast30Days": 812 },
  "rings": 3920, "profiles": 1510, "roles": 7,
  "auditEventsLast24Hours": 18,
  "generatedAt": "2026-12-28T09:00:00.000Z",
  "organizers": 12, "publishedEvents": 9,
  "openLicenceRequests": 3, "businessesToVerify": 2, "pausedEvents": 1
}
```

| On the screen | Field |
|---|---|
| Accounts, "Of {n} not deleted" | `users.total` counts deleted accounts too; not deleted is `users.total - users.deleted` |
| Signed in, last 30 days | `users.activeLast30Days` |
| Pro accounts | `users.pro` (deleted accounts left out) |
| Live Rings, Profiles | `rings`, `profiles` (deleted ones left out) |
| Organizers | `organizers`: companies whose licence is neither suspended nor ended |
| Published events | `publishedEvents`: published or on now, not over, not paused or taken down |
| Audit events in 24 h | `auditEventsLast24Hours`: staff changes only |
| Accounts by status, "All {n}" | `users.active`, `users.pending`, `users.suspended`, `users.deleted`, `users.total` |
| Waiting on staff, the numbers | `openLicenceRequests`, `businessesToVerify`, `pausedEvents`; together they are the list's `meta.total` |

`roles` is the number of rows in the role catalogue. No tile uses it.

```json
// GET /admin/waiting-on-staff → { "data": [ … ], "meta": { "total": 6 } }
{ "tag": "LICENCE_REQUEST", "businessId": "uuid", "businessName": "Cedar Events",
  "eventId": null, "eventName": null, "date": "2026-12-20T10:00:00.000Z" }
```

- `tag` is `LICENCE_REQUEST | VERIFICATION | PAUSED`. The first two open the company's licence ([[BI-34 Licences Backend Integration|BI-34]]), the third the event in Events.
- A company that asked for a licence and is not verified has two rows, one per tag.
- `date` is when the licence was asked for, when the business details were sent, or when staff paused the event. It is null only on a `VERIFICATION` whose company never sent its details.
- `eventId` and `eventName` are set only on `PAUSED`. `businessId` and `businessName` are null only for a paused event that no company organizes.

### Accounts

```json
// GET /admin/users
{
  "data": [
    { "id": "uuid", "email": "lina@example.com", "phone": null, "status": "ACTIVE",
      "accountType": "FREE", "role": "USER",
      "emailVerifiedAt": "2026-11-02T08:00:00.000Z", "phoneVerifiedAt": null,
      "lastLoginAt": "2026-12-27T18:20:00.000Z",
      "createdAt": "2026-11-02T07:58:00.000Z", "updatedAt": "2026-12-27T18:20:00.000Z",
      "deletedAt": null }
  ],
  "meta": { "total": 1244, "statusCounts": { "pending": 40, "active": 1200, "suspended": 4, "deleted": 40 } }
}

// GET /admin/users/:id: every field of the row, and
{
  "findableByPinName": true,
  "counts": { "profiles": 2, "ownedRings": 4, "ringMemberships": 11, "refreshTokens": 23, "activeSessions": 2 },
  "roleAssignments": [
    { "id": "uuid", "role": { "id": "uuid", "name": "RING_ADMIN", "scope": "RING" },
      "scopeType": "RING", "scopeId": "uuid", "scopeName": "Alma Team",
      "grantedById": "uuid", "createdAt": "2026-12-20T10:00:00.000Z" }
  ]
}
```

- `email`, `phone`, `emailVerifiedAt`, `phoneVerifiedAt`, `lastLoginAt` and `deletedAt` can be null. A deleted account has neither email nor phone, so show its id.
- `statusCounts` follows every filter except `status` and `includeDeleted`: the chips keep their numbers when one is picked. `total` follows all of them.
- Deleted accounts are left out unless `status=DELETED` or `includeDeleted=true`.
- "Signed in on" is `counts.activeSessions`. `refreshTokens` is every session ever opened; do not show it.
- `counts.profiles`, `counts.ownedRings` and `counts.ringMemberships` count every stored row, deleted Rings and ended memberships included.
- "Joined" is `createdAt`; "This year" is `createdFrom` on 1 January.

```json
// PATCH /admin/users/:id/status → 200, the list row
{ "status": "SUSPENDED", "reason": "Spam reports" }

// PATCH /admin/users/:id/role → 200, the list row
{ "role": "ADMIN", "reason": "Joins the support team" }
```

`reason` is optional, trimmed, up to 500 characters. Leave it out when it is empty; `null` is a 400.

### Grants

```json
// POST /admin/users/:userId/roles
{ "roleId": "uuid", "scopeId": "uuid" }

// 201, and each item of GET /admin/users/:userId/roles
{ "id": "uuid", "userId": "uuid",
  "role": { "id": "uuid", "name": "RING_ADMIN", "scope": "RING", "description": "Delegated ring admin" },
  "scopeType": "RING", "scopeId": "uuid", "scopeName": "Alma Team",
  "grantedById": "uuid", "createdAt": "2026-12-28T09:00:00.000Z" }
```

- `id` is the assignment id that the revoke takes.
- `scopeId` and `scopeName` are null for a GLOBAL grant. `scopeName` is also null when no Ring, business or event has that id. A deleted Ring or business keeps its name here.
- `grantedById` is null once that account is gone; `role.description` can be null.
- The grants inside `GET /admin/users/:id` leave out `userId` and `role.description`.

### Roles and permissions

```json
// GET /admin/roles, one item
{ "id": "uuid", "name": "RING_ADMIN", "scope": "RING", "description": "Delegated ring admin",
  "permissions": [ { "id": "uuid", "key": "ring.member.manage", "description": "Add and remove ring members",
    "createdAt": "2026-10-07T12:00:00.000Z" } ],
  "assignmentCount": 3,
  "createdAt": "2026-10-07T12:00:00.000Z", "updatedAt": "2026-10-07T12:00:00.000Z" }

// GET /admin/roles/permissions, one item
{ "id": "uuid", "key": "ring.member.manage", "description": "Add and remove ring members",
  "createdAt": "2026-10-07T12:00:00.000Z",
  "roles": [ { "id": "uuid", "name": "RING_ADMIN", "scope": "RING" } ] }
```

- `description` can be null on both. `permissions` and `roles` are empty arrays when there is nothing.
- The keys inside a role come in no fixed order; sort them by `key`.
- `assignmentCount` counts grants, not people: a person granted the same role on two Rings counts twice. It does not count the accounts that have a platform role of the same name.
- Who can grant a role is not returned: GLOBAL is the super admin's, every other scope is any staff member's.

### Audit trail

```json
// GET /admin/audit-logs, one item
{ "id": "uuid", "actorId": "uuid",
  "actor": { "id": "uuid", "email": "sam@example.com", "phone": null, "role": "SUPER_ADMIN" },
  "action": "user.suspend", "resourceType": "user", "resourceId": "uuid",
  "ipAddress": "203.0.113.7", "userAgent": "Mozilla/5.0 …", "createdAt": "2026-12-28T08:40:00.000Z" }

// GET /admin/audit-logs/:id: the same fields, and
{ "metadata": { "from": "ACTIVE", "to": "SUSPENDED", "reason": "Spam reports" } }
```

`actorId` and `actor` are null together. `resourceId`, `ipAddress`, `userAgent` and `metadata` can be null. The list never carries `metadata`, for anyone. `actor.role` is the platform role the person has today, not the one they had then.

The trail holds **staff changes only**. Payments are recorded elsewhere: filtering on a payment action gives an empty list, and its entry's id a 404 `E_ADMIN_08`.

The keys written today, for the **Action** and **On** filters:

| `resourceType` | `action` | `resourceId` | `metadata` |
|---|---|---|---|
| `user` (Accounts) | `user.suspend`, `user.reactivate`, `admin.user.role_changed` | the account | `from`, `to`, `reason` when given |
| `user_role` (Role grants) | `role.grant`, `role.revoke` | the assignment | `userId`, `roleId`, `roleName`, `scopeType`, `scopeId` |
| `licence` (Licences) | `licence.verify`, `licence.ask`, `licence.grant`, `licence.decline`, `licence.change`, `licence.suspend`, `licence.restore` | the company | written by [[F-62 Licences]] |
| `event` (Events) | `event.pause`, `event.resume`, `event.take_down` | the event | written by [[F-44 Organizers & Events Oversight]] |

Entries from before 2026-12-28 keep the names of their day and are still listed: `admin.user.status_changed` (a suspension or a reactivation), `admin.role.granted`, `admin.role.revoked`, `organizer.approve`, `organizer.decline`, `organizer.undo`, `organizer.make`. Give each a line of its own; a filter on a new name does not find them.

`metadata` has no fixed shape. Draw it as a list of keys and values.

## State to keep on the client

- The signed-in person's `id` and platform role, to choose what to show on each account.
- Caching keys, as [[FR-43 Operator Panel Frontend Requirements|FR-43]] names them: `admin:stats`, `admin:users:{filters}`, `admin:user:{id}`, `admin:user:{id}:roles`, `admin:roles`, `admin:permissions`, `admin:audit:{filters}`, `admin:audit:{id}`.
- FR-43 names no key for the waiting list. Refetch it with `admin:stats`: the two show the same numbers.
- After a role or status change: refetch `admin:user:{id}` and `admin:users:*`, because the chips' counts move too.
- After a grant or a revoke: refetch `admin:user:{id}`, `admin:user:{id}:roles`, and `admin:roles` for `assignmentCount`.
- Every one of these changes adds an audit entry: drop `admin:audit:*`.
- `admin:roles` and `admin:permissions` change only with a backend release, apart from `assignmentCount`.

## Errors to handle

The body is `{ statusCode, errorCode, message, error, path, timestamp }`. `errorCode` is on the wire; it is absent on a validation error, on the role refusal and on a plain 401. No code of this feature sends extra fields. Branch on `errorCode` first, then on the status.

| Status | ErrorCode | Where | Meaning | Show |
|---|---|---|---|---|
| 400 | — | every route with a body, a filter or an id | validation: `message` is a list of sentences, or one sentence for an id that is not a uuid | the field's error |
| 400 | `E_ADMIN_06` | `POST …/roles` | a scoped role without `scopeId`, or a GLOBAL role with one | keep the dialog open, ask for the id |
| 401 | — | every route | no token, or one that is invalid or expired | refresh once, then sign in again |
| 401 | `E_AUTH_04` | every route | the token is not an access token; `POST /auth/refresh` answers it when the session is over | back to sign-in |
| 401 | `E_AUTH_03` | every route | the signed-in account is not active | signed out, the suspended screen |
| 403 | — | every route | not staff | leave the console for the chooser |
| 403 | — | `PATCH …/:id/role`, `GET /admin/audit-logs/:id` | staff, but not a super admin | "Ask the super admin if something needs doing here." |
| 403 | `E_ADMIN_01` | both `PATCH`, `POST` and `DELETE …/roles` | the target is your own account | "This is your account" and its line (S8) |
| 403 | `E_ADMIN_02` | `PATCH …/status`, `POST` and `DELETE …/roles`; on `PATCH …/role` only for a super admin made by a GLOBAL grant | someone whose own platform role is not `SUPER_ADMIN` acting on an account whose platform role is `ADMIN` or `SUPER_ADMIN` | "Ask the super admin if something needs doing here." |
| 403 | `E_ADMIN_07` | `POST` and `DELETE …/roles` | an operator granting or revoking a GLOBAL role | keep the dialog open; "Only a super admin can grant it" |
| 404 | `E_USER_01` | `GET` and both `PATCH` on `/admin/users/:id`, all three `/admin/users/:userId/roles` routes | no such account; on both `PATCH` and a grant, also a **deleted** one | close the panel, refetch the list |
| 404 | `E_USER_01` | every route | the signed-in account itself was deleted | on a route with no account in its path, sign out |
| 404 | `E_ADMIN_03` | `POST …/roles` | no such role | refetch `GET /admin/roles` |
| 404 | `E_ADMIN_04` | `DELETE …/roles/:assignmentId` | no such grant on this account, or already revoked | refetch the grants |
| 404 | `E_ADMIN_08` | `GET /admin/audit-logs/:id` | no such entry, or not a staff change | "This entry isn't there"; back to the list |
| 409 | `E_ADMIN_05` | `POST …/roles` | this person already has this role in this scope | keep the dialog open, refetch the grants |

## Rules the UI must respect

What each staff role may do, as the server enforces it:

| Action | Operator (`ADMIN`) | Super admin |
|---|---|---|
| Read the totals, accounts, grants, roles, permissions and the audit list | yes | yes |
| Open an audit entry with `metadata` | no | yes |
| Suspend or reactivate | an account whose platform role is `USER`, `ORGANIZER` or `EXHIBITOR` | any account but their own |
| Change a platform role | no | any account but their own |
| Grant or revoke a Ring, business or event role | on an account whose platform role is `USER`, `ORGANIZER` or `EXHIBITOR` | any account but their own |
| Grant or revoke a GLOBAL role | no | any account but their own |

- Nobody acts on their own account, a super admin included.
- A super admin can act on another super admin.
- A suspension ends every session at once: the next call of that account answers 401 `E_AUTH_03`. A role change or a revoked GLOBAL role counts from the person's next request.
- Offer no change on an account with `status: DELETED`: the server refuses a status, a role and a grant with 404 `E_USER_01`. Revoking a grant it still has is allowed.
- Offer Suspend only on an active or pending account and Reactivate only on a suspended one. The server accepts the same status twice and writes an entry each time.
- Build the grant dialog from `GET /admin/roles`, never from fixed names. Offer GLOBAL roles to a super admin only.
- `scopeId` is a uuid. The server does not check that such a Ring, business or event exists. If the new grant comes back with `scopeName: null`, say so and offer to revoke it.
- "Who" filters by `actorId`, not by name. To list staff, read `GET /admin/users?role=ADMIN` and `GET /admin/users?role=SUPER_ADMIN`; `role` takes one value.
- The reason is written to the audit entry and never sent to the person.
- Show counts only. No route here returns a profile, a Ring or a membership.
- The Door scanner of a company's team is a team role its owner gives ([[D-75 Three team roles across all company events]]), not a grant made here.

## Not available yet

- The name of what an audit entry is on: only `resourceType` and `resourceId` → [[S-117 Operator Panel Story|S-117]] S10.
- An audit action of its own for a recorded payment: the payment is in the `metadata` of `licence.grant` → [[S-117 Operator Panel Story|S-117]] S10.
- An `errorCode` on the 403 of someone who is not staff or not a super admin → [[S-117 Operator Panel Story|S-117]] S3.
- Any effect of a Ring, business or event grant: it is stored and listed, but nothing in the backend reads it. RING_ADMIN granted here does not make anyone an admin of that Ring, and a revoke stops nothing → [[S-117 Operator Panel Story|S-117]] S2, S4.
- Roles named `BUSINESS_STAFF` and `EVENT_SCANNER`: the catalogue has none → [[S-117 Operator Panel Story|S-117]] S2, S8.
- The Admin Console for someone made an operator by a GLOBAL grant: the admin routes let them in, but `adminConsoleRole` reads the platform role only and is null for them → [[S-117 Operator Panel Story|S-117]] S2. Make an operator with the platform role instead.

## Checklist

- [ ] The console opens from `adminConsoleRole` and is refused to everyone else.
- [ ] Overview shows `generatedAt`, and "not deleted" is the total less the deleted.
- [ ] Waiting on staff draws one row per item and opens Licences or Events by its `tag`.
- [ ] The chips read `meta.statusCounts` and the count line reads `meta.total`.
- [ ] A deleted account shows its id, no contact and no actions.
- [ ] "Signed in on" reads `counts.activeSessions`.
- [ ] A role or status change refetches the panel; its answer has no counts.
- [ ] The grant dialog is built from `GET /admin/roles` and sends `roleId`, and `scopeId` only for a scoped role.
- [ ] An operator sees no platform role control, no GLOBAL role, no action on staff accounts and no "What changed".
- [ ] The audit filters send the action and resource keys of the table above.
- [ ] A 403 without an `errorCode` is handled by its status.
- [ ] Each error above maps to its screen.

## Log

- 2026-12-28 · flagged [[S-117 Operator Panel Story]]: the admin routes are on main. Open: a Ring, business or event grant is stored but gives nothing; super admins can act on each other; a deleted account can still be changed. For /pm
- 2026-12-28 · flagged [[Frontend Contract]]: errorCode is on the wire since BI-18; the line that says it is not yet is out of date. It is absent on validation errors, a plain 401 and the role refusal's 403. For /frontend
