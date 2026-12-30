---
id: QB-33
type: qa-backend
module: dashboard
feature: operator-panel
status: failing
scope: feature
screens: []
depends: ["BD-43 Operator Panel Backend Delivery", "BI-30 Operator Panel Backend Integration", "S-117 Operator Panel Story"]
affects: ["S-117 Operator Panel Story"]
related: ["FR-43 Operator Panel Frontend Requirements", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "S-74 Audit Log Story", "BI-34 Licences Backend Integration", "GET /admin/stats", "GET /admin/waiting-on-staff", "GET /admin/users", "GET /admin/users/:id", "PATCH /admin/users/:id/status", "PATCH /admin/users/:id/role", "GET /admin/users/:userId/roles", "POST /admin/users/:userId/roles", "DELETE /admin/users/:userId/roles/:assignmentId", "GET /admin/roles", "GET /admin/roles/permissions", "GET /admin/audit-logs", "GET /admin/audit-logs/:id", "E_ADMIN_01", "E_ADMIN_02", "E_ADMIN_03", "E_ADMIN_04", "E_ADMIN_05", "E_ADMIN_06", "E_ADMIN_07", "E_ADMIN_08", "E_USER_01", "E_AUTH_03", "E_AUTH_04"]
pending: ["[[B-43 A null character in a staff search answers 500]]: fix, then re-test the two searches on a named build"]
unmet: ["[[BD-43 Operator Panel Backend Delivery]]: S8 · an operator cannot act on an account at or above their level; one who is staff by a GLOBAL grant can be suspended (B32)", "[[BD-43 Operator Panel Backend Delivery]]: S2 · a GLOBAL role makes the person an operator; the console is not offered to them (B31)", "[[BD-43 Operator Panel Backend Delivery]]: S2 · the Rings owned and the memberships; deleted and ended ones are counted (B17)", "[[BD-43 Operator Panel Backend Delivery]]: S2, S8 · BUSINESS_STAFF and EVENT_SCANNER can be granted; they are not seeded (B37)", "[[BD-43 Operator Panel Backend Delivery]]: S9 · a role's number of holders; grants are counted (B40)", "[[BD-43 Operator Panel Backend Delivery]]: S8 · refusals carry the admin errors; a role refusal has no code (B46)", "[[BD-43 Operator Panel Backend Delivery]]: S10 · recording a payment is an audit entry; it has none of its own (B47)", "[[BD-43 Operator Panel Backend Delivery]]: S10 · an entry says what it was on; it gives only an id (B49)"]
created: 2026-12-30
updated: 2026-12-30
tags: [qa-backend, qa-backend/failing, module/dashboard, layer/qa]
---

# 🧪 Operator Panel · QA Backend

**Feature:** [[F-42 Operator Panel]] · **Verifies:** [[BD-43 Operator Panel Backend Delivery]] against [[S-117 Operator Panel Story]] and [[FR-43 Operator Panel Frontend Requirements]], with the shapes and codes of [[BI-30 Operator Panel Backend Integration]] · **Verdict:** Failing on backend `main` `dd01990` (2026-12-30): 8 story parts unmet, B-43 open; B-40 and B-42 are fixed and their rows pass on `068654e`

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against [[BI-30 Operator Panel Backend Integration]] and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** [[S-117 Operator Panel Story|S-117]] S1 to S10: the totals, what waits on staff, accounts, the platform role, suspending, scoped grants, the role catalogue and the audit trail, for a super admin and for an operator.

**Not covered here:**

- **The words on the screens**, the sidebar, the dialogs, and what an operator is shown in place of an action (S1, S2, S8): QA Frontend. The refusals behind them are here.
- **The Licences and Events screens** and their actions: [[QB-27 Licences QA Backend]] and [[F-44 Organizers & Events Oversight]]. Here only their audit entries and their rows on Overview.
- **A suspension ending a live PinCast:** [[B-32 A live PinCast outlives its session]].
- **The audit entry written in the same transaction as the change:** not visible from outside; the specs of the backend repository. B43 checks that each change has its entry and a refused one has none.

**Recorded only**, without a verdict on the story:

- **A super admin acting on another super admin** (B25): the story's rules and [[F-42 Operator Panel]] say nobody acts on an account at their own level; the build allows it, and the question is open for the PM.
- **What a Ring, business or event grant gives** (B36): S2 says a revoke stops the person administering the Ring; the build stores the grant and nothing reads it. Open for the PM.

**The role names** (B37): S2 and S8 name `BUSINESS_STAFF` and `EVENT_SCANNER`, S9 calls the design's names placeholders. The row follows S2 and S8.

## How to run

- **The build:** the commit alone, installed from the lockfile, type check and unit tests first, then the built API on a free local port. Routes under `/api/v1`.
- **The database:** a fresh local PostgreSQL with PostGIS, every migration applied, the reference data seeded (roles, permissions), dropped after the run.
- **People:** SA and SA2 super admins, AD and AD2 operators, by platform role. P a user with an email and a phone, signed in on two devices, whose live Rings include R1 and R2, with one deleted Ring, and who is in one Ring and left another. V a user, a member of R1 and of CR, a Ring of company K. G a user, made an operator by a GLOBAL grant during the run. OR an account with the platform role `ORGANIZER`. D a deleted account that still holds one Ring grant. X any signed-in user.
- **Fixtures:** company K, active, whose owner has asked for a licence with the business details. Company L with a live licence and a verified business, with one published event, one draft, and one published event paused by staff. Company N, verified, with a suspended licence. One Pro account. One account last signed in 31 days ago. One audit row of a payment.
- **Pausing an event:** no note gives the route yet. The paused state may be written in the database for B5 and B7; B48 needs the real route.
- **Dates** are moved in the database where no route sets them.
- Rows run in order; later rows build on earlier ones.

## Expected behaviour

### Who reaches the panel (S1, S8)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | — | no token, then X, then K's owner, on each `GET /admin/…` route of the list | 401; 403; 403. No figure or account in any body | ✅ |
| B2 | — | AD, then SA, on stats, waiting-on-staff, users, one account, its grants, roles, permissions and the audit list | 200 each, for both | ✅ |

### Overview (S1, S7)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B3 | the fixtures | AD `GET /admin/stats` | no field is null; `users.total` is `active` + `pending` + `suspended` + `deleted`; `generatedAt` is the time of the call | ✅ |
| B4 | the fixtures | the figures against the database | `users.pro`, `rings` and `profiles` leave the deleted ones out; `users.activeLast30Days` leaves out the account of 31 days ago | ✅ |
| B5 | L live, N suspended, K waiting | AD reads the stats | `organizers` counts L only; `publishedEvents` counts L's published event, not the draft or the paused one; `pausedEvents` 1 | ✅ |
| B6 | B5 | the stats' body | counts and a time only: no name, contact or id | ✅ |
| B7 | B5 | AD `GET /admin/waiting-on-staff` | K twice, `LICENCE_REQUEST` and `VERIFICATION`, and L's event as `PAUSED` with `eventId` and `eventName`; each with its company and `date`, the longest waiting first; `meta.total` is `openLicenceRequests` + `businessesToVerify` + `pausedEvents` | ✅ |
| B8 | B7 | AD reads it with `limit=1&skip=1`, with `limit=51`, with an unknown parameter | the second item and the same `meta.total`; 400; 400 | ✅ |
| B9 | B7 | SA grants K's request with a payment, AD reads the list; SA verifies K, AD reads again | the `LICENCE_REQUEST` row is gone, then the `VERIFICATION` row; the stats' numbers follow | ✅ |

### Accounts (S2, S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B10 | — | AD `GET /admin/users?search=` with part of P's email in capitals, then part of P's phone | P each time, with `email`, `phone`, `accountType`, `role`, `status`, `createdAt` | ✅ |
| B11 | — | AD filters by `accountType=PRO`, by `role=ORGANIZER`, by `createdFrom` and `createdTo`, by two at once, by an unknown role | only the matching accounts, the newest sign-up first; 400 for the unknown role | ✅ |
| B12 | — | AD reads the list with no filter, then with `status=SUSPENDED` | `meta.statusCounts` is the same in both; `meta.total` follows the filter | ✅ |
| B13 | D deleted | AD lists with no filter, with `status=DELETED`, with `includeDeleted=true` | D is absent from the first and listed in the other two, with `email` and `phone` null and `deletedAt` set | ✅ |
| B14 | — | AD `GET /admin/users/:id` on P; on an unknown id; on an id that is not a UUID | 200 with the row, `findableByPinName`, `counts` and `roleAssignments`; 404 `E_USER_01`; 400 | ✅ |
| B15 | B14 | P's body read in full | `counts` holds numbers only; no Ring, profile, Pin name or membership anywhere | ✅ |
| B16 | P on two devices | P signs out of one; AD reads P | `counts.activeSessions` goes from 2 to 1 | ✅ |
| B17 | P's deleted Ring and the Ring P left | AD reads P | `counts.ownedRings` leaves out the deleted Ring and `counts.ringMemberships` the Ring P left (S2, "Rings owned", "Ring memberships") | ❌ differs: both are counted |

### Platform role (S2, S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B18 | V a `USER` | SA `PATCH /admin/users/:id/role { role: ADMIN, reason }`; V calls `GET /admin/stats` and `GET /organizer/workspaces`; SA sets `USER` back, V calls the stats | 200 with the list row, the reason not in it; 200 and `adminConsoleRole` `ADMIN` on the same token; then 403 | ✅ |
| B19 | — | SA on SA's own account; an unknown role; a `reason` of null, then of 501 characters; an unknown account | 403 `E_ADMIN_01`; 400; 400 twice; 404 `E_USER_01`. Nothing is written | ✅ |

### Suspend and reactivate (S2, S3, S8)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B20 | P signed in | AD `PATCH /admin/users/:id/status { status: SUSPENDED, reason }`; P calls any route, refreshes, and signs in with a right code | 200, `SUSPENDED`; 401 `E_AUTH_03`; 401 `E_AUTH_03`; 403 `E_AUTH_03`. The reason is in none of the bodies | ✅ on `068654e` (failed on `dd01990`: [[B-42 Refresh after a suspension gives the wrong code\|B-42]], fixed) |
| B21 | B20 | AD sets `ACTIVE`; P sends the old refresh token, then signs in and reads their Rings | 200; 401 `E_AUTH_04`; 201; R1 and R2 are there as before | ✅ |
| B22 | — | AD sends `PENDING`, `DELETED`, no status; AD on AD; SA on SA | 400 three times; 403 `E_ADMIN_01` twice | ✅ |
| B23 | — | AD suspends OR, then reactivates; AD suspends AD2, then SA | 200 twice; 403 `E_ADMIN_02` twice, the same message for both; neither is changed | ✅ |
| B24 | D deleted | SA sends a status, a platform role and a grant; then revokes the grant D still holds | 404 `E_USER_01` three times; 200 | ✅ |
| B25 | — | SA suspends SA2, then reactivates | recorded only: 200 in this build (see *Scope*) | recorded |

### Scoped grants (S2, S4, S8)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B26 | `RING_ADMIN` in the catalogue | AD `POST /admin/users/:userId/roles { roleId, scopeId: R1 }` for V, then reads V's grants and V's account | 201 with `scopeType` `RING`, `scopeName` R1's name and `grantedById` AD; the grant is in both answers | ✅ |
| B27 | — | AD grants V the same role on R2 twice at the same moment | one 201, one 409 `E_ADMIN_05`; one grant | ✅ on `068654e` (failed on `dd01990`: [[B-40 Two identical role changes at once answer 500\|B-40]], fixed) |
| B28 | — | a Ring role with no `scopeId`; a GLOBAL role with one, by SA; a `scopeId` that is not a UUID; an unknown role | 400 `E_ADMIN_06` twice; 400; 404 `E_ADMIN_03` | ✅ |
| B29 | a GLOBAL role named `ADMIN` | SA grants it to G twice at the same moment; G calls `GET /admin/stats` | one 201 with `scopeId` and `scopeName` null, one 409 `E_ADMIN_05`; 200 | ✅ on `068654e` (failed on `dd01990`: [[B-40 Two identical role changes at once answer 500\|B-40]], fixed) |
| B30 | B29 | AD grants X the GLOBAL role, then revokes G's | 403 `E_ADMIN_07` twice; nothing is written | ✅ |
| B31 | B29 | G `GET /organizer/workspaces` | `adminConsoleRole` is `ADMIN` (S2, a GLOBAL role "makes them an operator") | ❌ differs: null |
| B32 | B29 | AD suspends G | 403 `E_ADMIN_02`: G is an operator, at AD's level (S8) | ❌ differs: 200, G is suspended; the same for a holder of a GLOBAL `SUPER_ADMIN` grant |
| B33 | — | AD grants a Ring role to AD, then to AD2; SA grants one to SA | 403 `E_ADMIN_01`, 403 `E_ADMIN_02`, 403 `E_ADMIN_01` | ✅ |
| B34 | B26 | AD revokes V's R1 grant through P's route; then through V's, twice at the same moment | 404 `E_ADMIN_04` and the grant stays; then one 200 with an empty body, one 404 `E_ADMIN_04`; V is still a member of R1 | ✅ on `068654e` (failed on `dd01990`: [[B-40 Two identical role changes at once answer 500\|B-40]], fixed) |
| B35 | B29; if B32 suspended G, SA reactivates them and G signs in again | SA revokes G's GLOBAL role; G calls `GET /admin/stats` | 200; 403 on the next request | ✅ |
| B36 | AD grants V `RING_ADMIN` on CR | V `GET /rings/managed`; AD revokes; V reads again | recorded only: CR is in neither answer in this build (see *Scope*) | recorded |

### Roles and permissions (S5, S9)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B37 | — | AD `GET /admin/roles?limit=50` | `RING_ADMIN` (`RING`), `BUSINESS_STAFF` (`BUSINESS`) and `EVENT_SCANNER` (`EVENT`) are there to grant (S2, S8) | ❌ not built: the last two are not seeded |
| B38 | — | AD reads the roles, then with `scope=GLOBAL`, then with part of a `name` | each has `scope`, `permissions` and `assignmentCount`; ordered by scope, then name; the filters keep only what matches | ✅ |
| B39 | — | AD `GET /admin/roles/permissions` against the roles | the whole catalogue in one answer, by key, A to Z, each with `description` and the `roles` that have it; the two routes agree | ✅ |
| B40 | V holds `RING_ADMIN` on R2 (B27), AD grants it on R1 again; nobody else holds it | AD reads the role | `assignmentCount` is 1: a count of holders (S9, "its number of holders") | ❌ differs: it counts grants |
| B41 | — | SA sends `POST /admin/roles`, then `PATCH` and `DELETE` on one role | 404 each; the catalogue is unchanged | ✅ |

### Audit trail (S1, S6, S10)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B42 | the run so far | AD, then SA, `GET /admin/audit-logs`; then with `limit=5` | newest first, each with `actor` (contact, `role`), `action`, `resourceType`, `resourceId`, `ipAddress`, `userAgent`, `createdAt`; no `metadata` for either; the five newest | ✅ |
| B43 | the run so far | the entries on P, V, G and OR against the rows above | one `user.suspend`, `user.reactivate`, `admin.user.role_changed`, `role.grant` or `role.revoke` for each change made, by the one who made it; none for a refused call | ✅ |
| B44 | — | AD filters by `actorId`, `action=user.suspend`, `action=licence.grant`, `resourceType=user_role`, `resourceId`, by `from` and `to`, by two at once; an `actorId` that is not a UUID | only the matching entries; 400 | ✅ |
| B45 | P's suspension | SA `GET /admin/audit-logs/:id`; an unknown id; AD on the first | 200 with `metadata` `from`, `to` and `reason`; 404 `E_ADMIN_08`; 403 | ✅ |
| B46 | — | AD sends a platform role for V, and opens an audit entry | 403 each with a coarse admin code in `errorCode` (S8, "with the coarse admin errors") | ❌ differs: 403 with no code |
| B47 | SA granted K with a payment (B9) | AD filters `resourceType=licence` and K's id as `resourceId` | beside `licence.grant` and `licence.verify`, an entry of its own for the payment recorded (S10, "record a payment") | ❌ not built: no entry of its own |
| B48 | staff pause an event of L through the panel's route | AD filters `action=event.pause` | one entry, `resourceType` `event`, the event's id, the staff member as `actor` | ✅ |
| B49 | B42 | AD reads any entry on an account, a licence or an event | it says by name what it was on, not only by id (S10, "Action (with what it was on)") | ❌ not built: ids only |
| B50 | the audit row of a payment | AD filters by its action; SA opens it by id; the stats' `auditEventsLast24Hours` against the list from 24 hours ago; SA sends `PATCH` and `DELETE` on a staff entry | an empty list; 404 `E_ADMIN_08`; the two numbers are equal; 404 each, and the entry is unchanged | ✅ |

## State diagram

An account, as staff see and change it.

```mermaid
stateDiagram-v2
  [*] --> PENDING: signs up
  PENDING --> ACTIVE: finishes sign-up
  PENDING --> SUSPENDED: staff suspend
  ACTIVE --> SUSPENDED: staff suspend, every session ends
  SUSPENDED --> ACTIVE: staff reactivate, signs in again
  ACTIVE --> DELETED: the person deletes it
  DELETED --> [*]
```

Staff never set `PENDING` or `DELETED`, and change nothing on a deleted account but a grant to revoke.

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| no token | 401 | — | — |
| the caller's own account was suspended | 401 | `E_AUTH_03` | — |
| not staff | 403 | — | any role refusal |
| an operator on the platform role or one audit entry | 403 | none, by BI-30 (B46) | any role refusal |
| own account | 403 | `E_ADMIN_01` | — |
| an operator on an operator or a super admin | 403 | `E_ADMIN_02` | each other |
| an operator on a GLOBAL role | 403 | `E_ADMIN_07` | — |
| no such account · a deleted one, on a change | 404 | `E_USER_01` | each other |
| no such role | 404 | `E_ADMIN_03` | — |
| no such grant · another account's grant · already revoked | 404 | `E_ADMIN_04` | each other |
| the same role in the same scope again | 409 | `E_ADMIN_05` | — |
| a scope id missing · one too many | 400 | `E_ADMIN_06` | — |
| no such audit entry · not a staff change | 404 | `E_ADMIN_08` | each other |
| a bad filter, id, status, role or reason | 400 | — | — |

## Privacy and access checks

- The totals are counts nobody can be read from (B6).
- An account shows how many Rings, profiles and memberships it has, never which (B15).
- The person suspended is never told the reason (B20).
- A refusal never says whether the target is an operator or a super admin (B23).
- `metadata` is in no list, for anyone; an operator never opens it (B42, B45).
- A grant cannot be revoked, or found, through another account's route (B34).
- Payments are not shown in the staff trail (B50).

## Verdict

- Re-run on: 2026-12-30 · build: backend `main` `068654e` (built alone, fresh database) · rows: B20, B27, B29, B34 · result: as expected, the three parallel rows 20 times of 20. The other rows were not run again; their results are those of `dd01990` below.
- Run on: 2026-12-30 · build: backend `main` `dd01990` (cloned alone; type check and build clean, unit tests 3,490/3,490; 46 migrations on an empty database, PostgreSQL 17.4 with PostGIS 3.6.2; the built API on a local port) · result: **failing** · failing rows: B17, B20, B27, B29, B31, B32, B34, B37, B40, B46, B47, B49 · story parts unmet: S2, S8, S9, S10 · bugs: [[B-40 Two identical role changes at once answer 500|B-40]] and [[B-42 Refresh after a suspension gives the wrong code|B-42]], fixed since; [[B-43 A null character in a staff search answers 500|B-43]], open
- **As expected:** B1–B16, B18, B19, B21–B24, B26, B28, B30, B33, B35, B38, B39, B41–B45, B48, B50.
- **Other than the story:** an operator by GLOBAL grant is not offered the console (B31) and **is not protected from another operator, nor is a super admin by grant** (B32); the panel's counts include deleted Rings and ended memberships (B17); a role's holders are counted as grants (B40); a role refusal has no code (B46).
- **Not built:** the roles `BUSINESS_STAFF` and `EVENT_SCANNER` (B37), an entry for a payment recorded (B47), the name of what an entry is on (B49).
- **Outside the rows:** a null character in the accounts or the roles search answers 500 (B-43).
- **Recorded only:** B25, B36; the questions stay with the PM.
- P's sessions and G's sign-in went through the real routes, the rest used signed tokens.

## Log

- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · written as a draft, B1–B50, from S-117 S1–S10, BD-43 and BI-30; not run
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · first run on backend `main` `dd01990`: 8 rows of the story unmet; B20, B27, B29, B34 failing ([[B-40 Two identical role changes at once answer 500|B-40]], [[B-42 Refresh after a suspension gives the wrong code|B-42]]), as expected when re-run on `068654e` with the fixes; [[B-43 A null character in a staff search answers 500|B-43]] filed. `draft` → `failing`
- 2026-12-30 · flagged [[BD-43 Operator Panel Backend Delivery]]: QA on main dd01990, failing. First: an ADMIN can suspend someone who is staff by a GLOBAL grant, a super admin by grant included (S8, B32). Also unmet: B17, B31, B37, B40, B46, B47, B49. B-40 and B-42 fixed (613c37e, 7a8d59e), to record in the Log; B-43 open. For /backend
