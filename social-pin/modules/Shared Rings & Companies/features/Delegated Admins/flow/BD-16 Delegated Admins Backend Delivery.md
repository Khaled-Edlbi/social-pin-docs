---
id: BD-16
type: backend-delivery
module: shared-rings
feature: delegated-admins
status: in-progress
scope: feature
screens: [s15, s16, s22, s69, s73]
depends: ["FR-16 Delegated Admins Frontend Requirements", "S-31 Delegated Admins Story"]
affects: []
related: ["BD-08 Ring Access Engine Backend Delivery", "BD-09 Ring Members Backend Delivery", "BD-11 Rings Backend Delivery", "BD-17 Ring Invitations & Join Backend Delivery", "BI-07 Ring Projection Backend Integration", "Ring Access Model"]
created: 2026-10-18
updated: 2026-11-30
tags: [backend-delivery, backend-delivery/in-progress, module/shared-rings, layer/backend]
---

# 🟡 Delegated Admins · Backend Delivery

> ⚠ Affected by [[FR-16 Delegated Admins Frontend Requirements]] (2026-12-01): back to `ready` for your review with D-46 to D-50: the admin read of GET /rings/:id carries the joining settings and memberCount (a number for every admin) but not purpose or the two privacy settings, and never FULL; PATCH /rings/:id refuses parentRingId, profileId and isTemporary from an admin with 403 E_RING_05; rights suspended while the membership has lapsed, back at the same level when renewed. Three new endpoint rows. For /backend

> ⚠ Affected by [[D-46 Parent Ring, profile and temporary stay the owner's]] (2026-12-01): ND-46, ND-47, ND-49 and ND-50 decided by Omar Fostok. D-46: parentRingId, profileId and isTemporary are the owner's only, 403 E_RING_05 for an admin. D-47 ([[D-47 Every admin reads the joining settings, the owner the rest]]): every admin reads the three joining settings; purpose and the two privacy settings go to the owner only. D-49 ([[D-49 A lapsed membership suspends admin rights until it is renewed]]): a lapsed membership suspends the rights; renewed, the same level returns; the row ends only on leaving, removal, a block or deletion. D-50 ([[D-50 FULL stays unused until a later part adds levels]]): FULL stays unused, no migration. Change ring/F-16/admin-routes for D-46, D-47 and D-49 before the merge. For /backend

> ⚠ Affected by [[D-48 Every admin of a Ring sees its member count]] (2026-12-01): ND-48 decided, option 2: memberCount on GET /rings/:id is the number for an admin at any level, CONTENT_MANAGER included (not null), as the Companies API does; the roster and names stay with the owner and MEMBER_MANAGER. Change it on ring/F-16/admin-routes before the merge. For /backend

**Feature:** [[F-16 Delegated Admins]] · **Status:** In progress · **Integration guide:** [[Delegated Admins Backend Integration]] · **Requirements:** [[FR-16 Delegated Admins Frontend Requirements]] (approved 2026-11-30) · **Story:** [[S-31 Delegated Admins Story]] (approved 2026-11-30, A1–A10) · **QA:** [[Delegated Admins QA Backend]]

What the backend has for this feature today, as it is on `main` @ `198d76f`, and what [[FR-16 Delegated Admins Frontend Requirements]] still asks of it. Nothing of this feature's own has shipped yet: the levels are enforced, but no route makes, changes or removes an admin.

## Endpoints, tables and code

**Endpoints:** none of this feature's own yet.

**Tables / models:** `RingAdmin` (`ring_admins`: one row per Ring and user, `level` `CONTENT_MANAGER` or `MEMBER_MANAGER`)

**Code:** `src/modules/ring-access/` (`assertCanAdminister`)

### How it works

`assertCanAdminister(ringId, actor, minimumLevel)` is the one write decision ([[Ring Access Model]]): the owner always passes; anyone else needs a `RingAdmin` row at or above the level asked, else 403 `E_RING_05`; a Ring that does not exist answers 404 `E_RING_02`. It does not look at the Ring's end date.

**The level order on `main` is the reverse of S-31 A3.** `main` ranks `MEMBER_MANAGER` lowest, `CONTENT_MANAGER` above it and a third level, `FULL`, on top. So on `main` a `CONTENT_MANAGER` passes every member check, and a `MEMBER_MANAGER` is refused on `PATCH /rings/:id` and the projection. The story says the opposite: `MEMBER_MANAGER` includes `CONTENT_MANAGER`. It has no effect yet, because nothing on `main` can create a `RingAdmin` row. Corrected on the branch below.

### What exists

Routes of other features that ask for an admin level, as `main` ranks the levels:

| What | Level asked | Who passes on `main` | Where |
|---|---|---|---|
| `PATCH /rings/:id`: the Ring's fields and all six settings alike | `CONTENT_MANAGER` | the owner, `CONTENT_MANAGER`; not `MEMBER_MANAGER` | [[BD-11 Rings Backend Delivery]] |
| The projection, *What this Ring shows* | `CONTENT_MANAGER` | the owner, `CONTENT_MANAGER`; not `MEMBER_MANAGER` | [[BI-07 Ring Projection Backend Integration]] |
| Member reads and writes, reassign | `MEMBER_MANAGER` | the owner, both levels | [[BD-09 Ring Members Backend Delivery]] |
| Join codes; invitations (list, withdraw); join requests (list, approve, decline) | `MEMBER_MANAGER` | the owner, both levels | [[BD-17 Ring Invitations & Join Backend Delivery]] |

### Built, not on `main` yet

Branch `ring/F-16/admin-routes` @ `c306644` in the backend repository, cut from `main` @ `198d76f`: committed, **not merged, not pushed**. Type check, build and the 1319 unit tests pass; the e2e suite was not run. Nothing below is available to the client until the branch is on `main`; the *Gaps* list stays as it is until then.

What the branch holds:

- **The level order of S-31 A3**: `CONTENT_MANAGER`, then `MEMBER_MANAGER` (which includes it). `FULL` stays in the database enum; no route gives it, and a row holding it acts as `MEMBER_MANAGER`.
- **The admin routes**, owner only: `GET` / `POST /rings/:ringId/admins`, `PATCH` / `DELETE /rings/:ringId/admins/:userId`.
- **`GET /rings/managed`**, a route of its own rather than a flag on `GET /rings`: `id`, `name`, `colorHex`, `style`, `ownerDisplayName`, `myLevel`.
- **`GET /rings/:id` for the owner or an admin**, with `myLevel`; 404 `E_RING_02` for anyone else.
- **Settings by level on `PATCH /rings/:id`**; one field above the caller's level refuses the whole request (403 `E_RING_05`).
- **The codes** `E_RING_ADMIN_01` (400, not a company Ring), `E_RING_ADMIN_02` (400, not a current member, or the owner), `E_RING_ADMIN_03` (404, not an admin), `E_RING_ADMIN_04` (409, already an admin).
- **Ending the rights**: the rights need the `RingAdmin` row, a live membership, no block with the owner and an owner whose account exists. The row is removed in the same step on remove, leave, reassign, Ring delete or merge, a block either way, removal from the owner's contacts, and deletion of either account.

Choices made on the branch that the story does not state, each waiting on a word from the PM or the owner before the merge:

1. `parentRingId`, `profileId` and `isTemporary` on `PATCH /rings/:id` are unchanged: any admin can still send them. → [[ND-46 Ring fields an admin may not change]]
2. A `CONTENT_MANAGER` reads the six settings and `purpose` on `GET /rings/:id`, read-only. → [[ND-47 What a content admin reads of a Ring's settings]]
3. `memberCount` on `GET /rings/:id` is `null` for a `CONTENT_MANAGER`. → [[ND-48 Member count for a content admin]]
4. A membership window that runs out ends the admin rights too, and they do not return if the membership is renewed. → [[ND-49 Admin rights when a membership window runs out]]
5. `FULL` is kept in the enum; dropping it needs a migration. → [[ND-50 The unused FULL admin level]]

Not built on the branch: leaving a company and `adminRights` (no company module); the appointment notification (no notifications module).

### Gaps

What FR-16 asks and is not there:

- **The admin routes** (S2–S4): `GET` / `POST /rings/:ringId/admins`, `PATCH` / `DELETE /rings/:ringId/admins/:userId`, owner only, on a company Ring only (A1), for a current member only (A2). Nothing writes a `RingAdmin` row today.
- **The Rings I manage** (S5): no `GET /rings/managed` and no flag on `GET /rings`.
- **The admin read of a Ring** (S6): `GET /rings/:id` answers the owner only (404 `E_RING_02` for anyone else) and carries no `myLevel`.
- **Settings by level** (S6, S7, A4): a `CONTENT_MANAGER` can change all six settings. Asked: `joinPolicy`, `requireApproval`, `membersCanInvite` at `MEMBER_MANAGER`+; `purpose`, `membersCanSeeEachOther`, `membersCanSaveAttachments` the owner only. Not said by the story: whether `parentRingId`, `profileId` and `isTemporary`, which an admin can also send today, stay the owner's.
- **Ending the rights** (S8, A6): nothing removes a `RingAdmin` row when the admin leaves the Ring, is removed from it or leaves the company; the row goes only with the Ring's or the user's database row.
- **Error codes**: none for admins yet; FR-16 proposes `E_RING_ADMIN_01`–`04`.
- **The notification** on appointment (S9, A7): waits on [[S-96 Notifications Story]].
- `adminRights` on the company's detail (s73) belongs to Companies ([[FR-15 Companies Frontend Requirements]]); there is no company module yet.

## Log

- 2026-10-18 · split out of [[F-16 Delegated Admins]] when the vault moved to layers
- 2026-11-30 · `tickets/backend/M-03-shared-rings/F-16-delegated-admins/FR-16-accepted` · [[FR-16 Delegated Admins Frontend Requirements]] approved by the backend; this note brought to the code on `main` @ `198d76f` and to S-31 as approved 2026-11-30: *How it works*, the routes that already accept an admin, and the gaps FR-16 asks for. Cleared the S-31 flags (2026-11-05, 2026-11-16, 2026-11-30) and the FR-16 flags (2026-11-16, 2026-11-30). No code shipped; stays `in-progress`
- 2026-11-30 · `ring/F-16/admin-routes` @ `c306644` (backend repository, not merged, not pushed) · S-31 S2–S8 built on the branch: the admin routes, `GET /rings/managed`, the admin read with `myLevel`, settings by level, the rights ending with the membership, `E_RING_ADMIN_01`–`04`. Found while building: `main` ranks the two levels the reverse of S-31 A3; *How it works* and *What exists* corrected to say so (the 2026-11-30 text above read the levels the story's way). Five choices listed for the PM or the owner. Flagged [[FR-16 Delegated Admins Frontend Requirements]]. Stays `in-progress` until the merge
- 2026-11-30 · `docs/backend/M-03-shared-rings/F-16-delegated-admins/BD-16-open-choices` · the five choices raised as needs-decision cards for the owner, `open`: ND-46 to ND-50. This note is Blocked on them until each is decided
