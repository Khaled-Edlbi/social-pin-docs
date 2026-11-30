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

**Feature:** [[F-16 Delegated Admins]] · **Status:** In progress · **Integration guide:** [[Delegated Admins Backend Integration]] · **Requirements:** [[FR-16 Delegated Admins Frontend Requirements]] (approved 2026-11-30) · **Story:** [[S-31 Delegated Admins Story]] (approved 2026-11-30, A1–A10) · **QA:** [[Delegated Admins QA Backend]]

What the backend has for this feature today, as it is on `main` @ `198d76f`, and what [[FR-16 Delegated Admins Frontend Requirements]] still asks of it. Nothing of this feature's own has shipped yet: the levels are enforced, but no route makes, changes or removes an admin.

## Endpoints, tables and code

**Endpoints:** none of this feature's own yet.

**Tables / models:** `RingAdmin` (`ring_admins`: one row per Ring and user, `level` `CONTENT_MANAGER` or `MEMBER_MANAGER`)

**Code:** `src/modules/ring-access/` (`assertCanAdminister`)

### How it works

`assertCanAdminister(ringId, actor, minimumLevel)` is the one write decision ([[Ring Access Model]]): the owner always passes; anyone else needs a `RingAdmin` row at or above the level asked, else 403 `E_RING_05`; a Ring that does not exist answers 404 `E_RING_02`. It does not look at the Ring's end date. `MEMBER_MANAGER` includes `CONTENT_MANAGER`.

### What exists

Routes of other features that already accept a delegated admin:

| What | Level asked | Where |
|---|---|---|
| `PATCH /rings/:id`: the Ring's fields and all six settings alike | `CONTENT_MANAGER`+ | [[BD-11 Rings Backend Delivery]] |
| The projection, *What this Ring shows* | `CONTENT_MANAGER`+ | [[BI-07 Ring Projection Backend Integration]] |
| Member reads and writes, reassign | `MEMBER_MANAGER`+ | [[BD-09 Ring Members Backend Delivery]] |
| Join codes; invitations (list, withdraw); join requests (list, approve, decline) | `MEMBER_MANAGER`+ | [[BD-17 Ring Invitations & Join Backend Delivery]] |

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
