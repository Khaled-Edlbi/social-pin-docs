---
id: BD-16
type: backend-delivery
module: shared-rings
feature: delegated-admins
status: done
scope: feature
deployedTo: []
screens: [s15, s16, s22, s69, s73]
depends: ["FR-16 Delegated Admins Frontend Requirements", "S-31 Delegated Admins Story"]
affects: ["BI-23 Delegated Admins Backend Integration", "BD-15 Companies Backend Delivery", "BI-21 Companies Backend Integration"]
related: ["BD-08 Ring Access Engine Backend Delivery", "BD-09 Ring Members Backend Delivery", "BD-11 Rings Backend Delivery", "BD-17 Ring Invitations & Join Backend Delivery", "BI-07 Ring Projection Backend Integration", "BI-08 Rings Backend Integration", "D-46 Parent Ring, profile and temporary stay the owner's", "D-47 Every admin reads the joining settings, the owner the rest", "D-48 Every admin of a Ring sees its member count", "D-49 A lapsed membership suspends admin rights until it is renewed", "D-50 FULL stays unused until a later part adds levels", "S-96 Notifications Story", "Ring Access Model", "GET /rings/:ringId/admins", "POST /rings/:ringId/admins", "PATCH /rings/:ringId/admins/:userId", "DELETE /rings/:ringId/admins/:userId", "GET /rings/managed", "GET /rings/:id", "PATCH /rings/:id", "GET /rings/:ringId/members", "POST /businesses/:id/leave", "E_RING_02", "E_RING_05"]
pending: ["[[S-96 Notifications Story]]: S-31 S9, the notification on appointment: no notifications module; RingAdminService.add is the one place to send it from", "@khaled: pnpm test:e2e was not run on ea0648f (it needs a disposable database)"]
created: 2026-10-18
updated: 2026-12-01
tags: [backend-delivery, backend-delivery/done, module/shared-rings, layer/backend]
---

# ✅ Delegated Admins · Backend Delivery

**Feature:** [[F-16 Delegated Admins]] · **Status:** Done · **Integration guide:** [[BI-23 Delegated Admins Backend Integration]] · **Requirements:** [[FR-16 Delegated Admins Frontend Requirements]] (approved 2026-12-01, with D-46 to D-50) · **Story:** [[S-31 Delegated Admins Story]] (approved 2026-11-30, A1–A10) · **QA:** [[QB-26 Delegated Admins QA Backend]]

What the backend shipped for [[S-31 Delegated Admins Story]] S1–S8 and how it works, as on backend `main` @ `ea0648f` (2026-12-01, pushed to both remotes): the merge of `ring/F-16/admin-routes`, commits `c306644` (the admin routes and the level order), `1027fbd` (`main` brought in, with the companies module), `d51cdd4` (the owner's decisions [[D-46 Parent Ring, profile and temporary stay the owner's|D-46]] to [[D-50 FULL stays unused until a later part adds levels|D-50]]) and `6567157` (`main` brought in again, with the events read API). On `ea0648f`: type check and build clean, 63 suites / 1,516 unit tests passing; the e2e suite was not run. No migration: the schema did not change. What S-31 asks that is not there is in *Gaps* and in `pending`.

## Endpoints, tables and code

**Endpoints** (all signed in, `/api/v1`)

| Endpoint | Who | Answers | Story |
|---|---|---|---|
| `GET /rings/:ringId/admins?limit=&skip=` | the owner | 200 `{ data, meta: { total } }`, the live admins A to Z by name, the owner not a row; `limit` default 50, at most 50; a personal Ring answers `[]` | S1, S2 |
| `POST /rings/:ringId/admins` `{ userId, level }` | the owner | 201, the admin; 400 `E_RING_ADMIN_01`, `E_RING_ADMIN_02`; 409 `E_RING_ADMIN_04` | S2 |
| `PATCH /rings/:ringId/admins/:userId` `{ level }` | the owner | 200, the admin; 404 `E_RING_ADMIN_03` | S3 |
| `DELETE /rings/:ringId/admins/:userId` | the owner | 204, no body; 404 `E_RING_ADMIN_03`; the membership stays | S4 |
| `GET /rings/managed?limit=&skip=` | anyone | 200 `{ data, meta: { total } }`, the Rings I administer, A to Z by name; `limit` default 20, at most 50 | S5 |
| `GET /rings/:id` | the owner, or a live admin of the Ring | 200, the Ring with `myLevel` and `memberCount`; an admin's read leaves out `purpose`, `membersCanSeeEachOther`, `membersCanSaveAttachments`; 404 `E_RING_02` for anyone else | S6 |
| `PATCH /rings/:id` | by level (*How it works*) | 200, the Ring without `memberCount` and `myLevel`, and without the three owner-only keys for an admin; 403 `E_RING_05` when one field is above my level | S6, S7 |

The four admin routes answer 403 `E_RING_05` to anyone who is not the owner, an admin included, and 404 `E_RING_02` when the Ring is gone. Validation (a `userId` that is not a uuid, a `level` that is not one of the two, `FULL` included, an unknown field) is a 400 without `errorCode`.

**Error codes** (`src/common/enums/error-code.enum.ts`), the names FR-16 proposed, kept:

| Code | Status | Meaning |
|---|---|---|
| `E_RING_ADMIN_01` | 400 | Admins are for company (`CORPORATE`) Rings only; on `POST` only |
| `E_RING_ADMIN_02` | 400 | This person cannot be made an admin: not a current member (removed, left, a window ended or not started, a block either way, a deleted or unknown user: one body), or the owner |
| `E_RING_ADMIN_03` | 404 | This person is not an admin of the Ring (any more) |
| `E_RING_ADMIN_04` | 409 | This person is already an admin of the Ring |
| `E_RING_05` | 403 | (existing) on the admin routes, anyone who is not the owner; on `PATCH /rings/:id`, a field above my level |
| `E_RING_02` | 404 | (existing) the Ring is gone; on `GET /rings/:id`, also "you don't run this Ring" |

**Tables / models:** `RingAdmin` (`ring_admins`: one row per Ring and user, `level`). The enum `RING_ADMIN_LEVEL` keeps its three stored values, `CONTENT_MANAGER`, `MEMBER_MANAGER` and `FULL`; no route writes `FULL` ([[D-50 FULL stays unused until a later part adds levels|D-50]]).

**Code:** `src/modules/ring-access/ring-access.service.ts` (the level order, `assertCanAdminister`, `assertCanAppointAdmin`, `managedRingsFilter`, `liveAdminsFilter`, `endAdminRights`, `resolveCompanyStandings`), `src/modules/ring/ring-admin.{service,controller}.ts`, `ring.service.ts` (`OWNER_ONLY_FIELDS`, `OWNER_ONLY_READ`, `ringAsReadBy`, `findOne`, `update`), `entities/{ring-admin,managed-ring,ring-detail,ring-for-role}.entity.ts`, `dto/*ring-admin*`, `dto/search-managed-ring.dto.ts`; the rights ending in `ring-member.service.ts`, `ring-membership.service.ts`, `connection/block.service.ts`, `connection/connection.service.ts`.

## How it works

**One decision, one order** ([[Ring Access Model]]). `assertCanAdminister(ringId, actor, minimumLevel)` lets the owner through, and anyone else with live admin rights at or above the level asked; else 403 `E_RING_05`, and a Ring that does not exist 404 `E_RING_02`. The order is S-31 A3's: `CONTENT_MANAGER`, then `MEMBER_MANAGER`, which includes it. **Fixed on `ea0648f`:** `main` had the levels the other way round (and `FULL` on top), so a `CONTENT_MANAGER` passed the member checks and a `MEMBER_MANAGER` was refused on `PATCH /rings/:id` and the projection. No admin row could exist before this merge, so nobody's rights changed in practice. The routes of other features ask for the same level names as before; they now mean what the story says.

**`FULL` is stored, never sent** ([[D-50 FULL stays unused until a later part adds levels|D-50]]). It stays in the database enum, no route gives it, and a row holding it acts and reads as `MEMBER_MANAGER` everywhere: on `GET /rings/:id`, `GET /rings/managed`, the admins list, and `rings[].myAdminLevel` and `adminRights.level` on `GET /businesses/:id` ([[BD-15 Companies Backend Delivery]]), whose Swagger enum is now the two-value `RING_ADMIN_APPOINTABLE_LEVEL`.

**Appointing** (S2–S4, A1–A3, A8). The owner only, on a `CORPORATE` Ring only, a current member only, never the owner. The checks run in that order: owner → company Ring → member → already an admin. A level change applies from the admin's next request. Removing an admin leaves the membership alone.

**What each level may write on `PATCH /rings/:id`** (A4, [[D-46 Parent Ring, profile and temporary stay the owner's|D-46]]):

| Fields | Who |
|---|---|
| `name`, `colorHex`, `style`, `startsAt`, `expiresAt` | owner, `CONTENT_MANAGER`, `MEMBER_MANAGER` |
| `joinPolicy`, `requireApproval`, `membersCanInvite` | owner, `MEMBER_MANAGER` |
| `purpose`, `membersCanSeeEachOther`, `membersCanSaveAttachments`, `parentRingId`, `profileId`, `isTemporary` | owner only |

A field counts when it is present, whatever its value (`null`, `false`, its current value). One field above the caller's level refuses the **whole** request with 403 `E_RING_05`; nothing is saved. Delete, default, copy and disposition stay the owner's (404 `E_RING_02` for an admin); badge codes and PinCasts stay the owner's.

**What an admin reads** ([[D-47 Every admin reads the joining settings, the owner the rest|D-47]], [[D-48 Every admin of a Ring sees its member count|D-48]]). `GET /rings/:id` for an admin at either level carries the Ring with `joinPolicy`, `requireApproval`, `membersCanInvite`, and **no key** for `purpose`, `membersCanSeeEachOther`, `membersCanSaveAttachments`; the answer of `PATCH /rings/:id` is cut the same way (beyond the card's letter, which names `GET`: otherwise an admin saving a name would receive the three). `parentRingId`, `profileId` and `isTemporary` are still read, never written. `memberCount` is the live count for the owner and every admin, never `null`. `myLevel` is `OWNER`, `MEMBER_MANAGER` or `CONTENT_MANAGER`. The roster, `GET /rings/:ringId/members`, stays the owner's and a `MEMBER_MANAGER`'s: a `CONTENT_MANAGER` gets 403 `E_RING_05` there.

**Live rights** (A6, [[D-49 A lapsed membership suspends admin rights until it is renewed|D-49]]). Rights are a `RingAdmin` row **and**, on every request: the admin's membership live now (status and window), no block either way with the owner, the owner's account not deleted, the Ring not deleted. The Ring's own dates are not read, so an admin keeps editing an ended Ring.

- **A lapsed membership suspends them.** While the window has ended or not started, every admin call answers as for a non-admin (writes 403 `E_RING_05`, `GET /rings/:id` 404 `E_RING_02`), the Ring is not on `GET /rings/managed`, and the person is not on the owner's `GET /rings/:ringId/admins`. The row is kept: when the membership is live again (a new window, a re-add, an invitation or code, a merge or a reassign into the Ring), the same level applies from the next request, nobody told. While lapsed, `POST` for them is 400 `E_RING_ADMIN_02`, `PATCH` 404 `E_RING_ADMIN_03`, and `DELETE` still removes the row (204).
- **The row is deleted, in the same transaction,** on: removal from the Ring, leaving the Ring, reassign (from the source Ring), a block either way, removal from the owner's contacts, Ring delete, Ring merge (the merged Ring's rows), **leaving the company** (`POST /businesses/:id/leave`, through `endAdminRights({ userId, businessId })`: the leaver's rows on every Ring of the company), and deletion of either account. A membership that ended `REMOVED` or `LEFT` and is later made again has no row to bring back.
- Nothing is sent when rights end or are suspended.

### What exists

- The four admin routes, `GET /rings/managed`, the admin read of a Ring with `myLevel`, the settings by level on `PATCH /rings/:id`, and `E_RING_ADMIN_01`–`04`.
- The level order of S-31 A3 in the engine, for every route that asks for a level:

| What | Level asked | Who passes | Where |
|---|---|---|---|
| `PATCH /rings/:id`: name, colour, style, dates | `CONTENT_MANAGER` | the owner, both levels | [[BD-11 Rings Backend Delivery]] |
| `PATCH /rings/:id`: the three joining settings | `MEMBER_MANAGER` | the owner, `MEMBER_MANAGER` | [[BD-11 Rings Backend Delivery]] |
| The projection, *What this Ring shows* | `CONTENT_MANAGER` | the owner, both levels | [[BI-07 Ring Projection Backend Integration]] |
| Member reads (the roster) and writes, reassign | `MEMBER_MANAGER` | the owner, `MEMBER_MANAGER` | [[BD-09 Ring Members Backend Delivery]] |
| Join codes; invitations (list, withdraw); join requests (list, approve, decline) | `MEMBER_MANAGER` | the owner, `MEMBER_MANAGER` | [[BD-17 Ring Invitations & Join Backend Delivery]] |

- The rights suspended with a lapsed membership and ended with every way out listed above, leaving the company included.
- `FULL` read as `MEMBER_MANAGER` on every route, the companies read included.
- Unit tests for every route and rule (`ring-admin.service.spec.ts`, `ring-admin.http.spec.ts` for the routes, statuses, wire bodies and Swagger, `ring-admin-dto.validation.spec.ts`, `ring-admin.entity.spec.ts`, and additions to the Ring, Ring member, Ring access, companies and business specs): 63 suites, 1,516 tests passing on `ea0648f`; type check and build clean.

### Gaps

- **Removal from a company** (S8, A6): the companies module has only `POST /businesses/:id/leave`; nothing lets the owner remove a team member and nothing ends a business. When such a path is built it must end the person's memberships in the company's Rings and call `endAdminRights({ userId, businessId })` in the same transaction.
- **The notification on appointment** (S9, A7): no notifications module; it waits on [[S-96 Notifications Story]]. Until then the Ring simply appears in *Rings you manage*. In `pending`.
- **Not run:** `pnpm test:e2e` on `ea0648f` (it needs a disposable database); in `pending`.
- **Company-wide admins** (A9): out of scope by decision.

## Log

- 2026-10-18 · split out of [[F-16 Delegated Admins]] when the vault moved to layers
- 2026-11-30 · `tickets/backend/M-03-shared-rings/F-16-delegated-admins/FR-16-accepted` · [[FR-16 Delegated Admins Frontend Requirements]] approved by the backend; this note brought to the code on `main` @ `198d76f` and to S-31 as approved 2026-11-30: *How it works*, the routes that already accept an admin, and the gaps FR-16 asks for. Cleared the S-31 flags (2026-11-05, 2026-11-16, 2026-11-30) and the FR-16 flags (2026-11-16, 2026-11-30). No code shipped; stays `in-progress`
- 2026-11-30 · `ring/F-16/admin-routes` @ `c306644` (backend repository, not merged, not pushed) · S-31 S2–S8 built on the branch: the admin routes, `GET /rings/managed`, the admin read with `myLevel`, settings by level, the rights ending with the membership, `E_RING_ADMIN_01`–`04`. Found while building: `main` ranks the two levels the reverse of S-31 A3; *How it works* and *What exists* corrected to say so (the 2026-11-30 text above read the levels the story's way). Five choices listed for the PM or the owner. Flagged [[FR-16 Delegated Admins Frontend Requirements]]. Stays `in-progress` until the merge
- 2026-11-30 · `docs/backend/M-03-shared-rings/F-16-delegated-admins/BD-16-open-choices` · the five choices raised as needs-decision cards for the owner, `open`: ND-46 to ND-50. This note is Blocked on them until each is decided
- 2026-12-01 · `tickets/backend/M-03-shared-rings/F-16-delegated-admins/FR-16-accepted-decisions` · ND-46 to ND-50 decided by Omar Fostok (D-46 to D-50); [[FR-16 Delegated Admins Frontend Requirements]], back at `ready` with them, approved again by the backend. The list of choices replaced by what each decision asks of `ring/F-16/admin-routes`: four changes before the merge (D-46, D-47, D-48, D-49), and `FULL` on `GET /businesses/:id` (D-50). Cleared the FR-16, D-46 and D-48 flags of 2026-12-01. No code shipped; stays `in-progress`
- 2026-12-01 · `ring/F-16/admin-routes` (`c306644`, `1027fbd`, `d51cdd4`, `6567157`) merged to backend `main` as `ea0648f`, pushed to both remotes · S-31 S1–S8 · shipped `GET` / `POST /rings/:ringId/admins`, `PATCH` / `DELETE /rings/:ringId/admins/:userId`, `GET /rings/managed`, `GET /rings/:id` for an admin with `myLevel`, settings by level on `PATCH /rings/:id`; `E_RING_ADMIN_01`–`04`; the level order of S-31 A3; D-46 to D-50 applied (owner-only `parentRingId`, `profileId`, `isTemporary`; an admin's read without `purpose` and the two privacy settings, on `GET` and on `PATCH`'s answer; `memberCount` for every admin; a lapsed membership suspends the rights and keeps the row; `FULL` read as `MEMBER_MANAGER`, `GET /businesses/:id` included); leaving the company ends the rights on its Rings. 63 suites / 1,516 tests pass; e2e not run. `in-progress` → `done`, Partial with two `pending` entries (the notification, e2e). The branch's sections and the *To change before the merge* table replaced by what is on `main`. [[BI-23 Delegated Admins Backend Integration]] written and `current`; [[BD-15 Companies Backend Delivery]] and [[BI-21 Companies Backend Integration]] brought to the two levels and the roster for a `MEMBER_MANAGER` only; the stale admin lines of [[BD-09 Ring Members Backend Delivery]], [[BD-11 Rings Backend Delivery]], [[BI-08 Rings Backend Integration]], [[BD-17 Ring Invitations & Join Backend Delivery]], [[BI-05 Ring Access Engine Backend Integration]] and [[Frontend API Guide]] corrected; FR-16's Field map and Endpoints rows ✅; F-16's `**Backend:**` line
- 2026-12-01 · flagged [[FR-16 Delegated Admins Frontend Requirements]]: Backend main ea0648f (pushed) has F-16: the four admin routes, GET /rings/managed, GET /rings/:id for an admin with myLevel, PATCH /rings/:id by level, E_RING_ADMIN_01-04 as proposed, D-46 to D-50 applied; the Field map and Endpoints rows are ticked, shapes in BI-23. Your two flags above (level order, FULL on GET /businesses/:id) are answered: the order is S-31 A3's and FULL is never sent. Still stale here: the Status line's 'Backend Integration: not yet', What exists today, and the ❌ marks in the per-screen text. Not built: the notification (S-96). For /frontend
- 2026-12-01 · flagged [[S-31 Delegated Admins Story]]: Backend main ea0648f (pushed) has S1-S8: the admin routes, Rings you manage (GET /rings/managed), the admin's Edit Ring by level, rights suspended by a lapsed membership and ended by leaving the Ring or the company, a block, removal or deletion (D-46 to D-50 applied). Their Not available yet lines no longer hold. Not built: S9's notification (S-96), and removal from a company by its owner (no such route; leaving is built). For /pm
- 2026-12-01 · flagged [[FR-15 Companies Frontend Requirements]]: Backend main ea0648f: on GET /businesses/:id myAdminLevel and adminRights.level are CONTENT_MANAGER or MEMBER_MANAGER, never FULL (D-50); adminRights is the highest, MEMBER_MANAGER over CONTENT_MANAGER. The roster GET /rings/:ringId/members answers the owner and a MEMBER_MANAGER only: a CONTENT_MANAGER gets 403 E_RING_05 and sees the count, not the names. The colleagues list answers them only while the Ring lets members see each other, which rings[] does not say (404 E_RING_ACCESS_01 otherwise). BI-21 Flow 3 says how to choose. For /frontend
- 2026-12-01 · flagged [[FD-20 Companies Frontend Delivery]]: Backend main ea0648f: on s73 call the roster only for the owner or a MEMBER_MANAGER; a CONTENT_MANAGER gets 403 E_RING_05 there (BI-21 Flow 3). myAdminLevel and adminRights.level are CONTENT_MANAGER or MEMBER_MANAGER, never FULL. For /frontend
- 2026-12-01 · flagged [[F-16 Delegated Admins]]: Backend main ea0648f has the admin routes: the summary line and Product rules ('no way to add, change or remove an admin', 'admins can change all settings') no longer hold; settings are by level (D-46, D-47). For /owner
- 2026-12-01 · flagged [[Frontend Contract]]: Backend main ea0648f (F-16): five new endpoints, GET /rings/managed and GET, POST /rings/:ringId/admins, PATCH, DELETE /rings/:ringId/admins/:userId; new codes E_RING_ADMIN_01 (400), _02 (400), _03 (404), _04 (409); GET /rings/:id answers a live admin with myLevel; PATCH /rings/:id by level; the roster is the owner's and a MEMBER_MANAGER's. Shapes in BI-23 and the Frontend API Guide. For /frontend
- 2026-12-01 · flagged [[QB-20 Companies QA Backend]]: Backend main ea0648f: on GET /businesses/:id myAdminLevel and adminRights.level are CONTENT_MANAGER or MEMBER_MANAGER, a stored FULL reads as MEMBER_MANAGER, and adminRights is the highest with MEMBER_MANAGER over CONTENT_MANAGER (B35's expectation changes). Leaving the company ends admin rights through the engine, same behaviour. For /qa: re-run on ea0648f
