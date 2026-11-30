---
id: BD-16
type: backend-delivery
module: shared-rings
feature: delegated-admins
status: in-progress
scope: feature
screens: [s26, s27]
created: 2026-10-18
updated: 2026-10-29
tags: [backend-delivery, backend-delivery/in-progress, module/shared-rings, layer/backend]
---

# 🟡 Delegated Admins · Backend Delivery

> ⚠ Affected by [[FR-16 Delegated Admins Frontend Requirements]] (2026-11-30): asks that FR-17's join-request routes (GET /rings/:ringId/join-requests, approve, decline) and invitation routes (GET /rings/:ringId/invitations, withdraw) accept a MEMBER_MANAGER admin, not only the owner; the projection writes already accept CONTENT_MANAGER+ (BI-07), nothing new there; no company-wide admin route (A9). For /backend

> ⚠ Affected by [[S-31 Delegated Admins Story]] (2026-11-30): a MEMBER_MANAGER admin may approve and decline join requests and withdraw invitations on their Ring (S6, A4, as S-33); admins stay per Ring (A9); a Ring admin has no Dashboard rights and an organizer role no Ring admin rights (A10). For /backend

> ⚠ Affected by [[FR-16 Delegated Admins Frontend Requirements]] (2026-11-16): FR-16 is `ready` for review, rewritten to S-31 approved 2026-11-16: `GET` / `POST /rings/:ringId/admins`, `PATCH` / `DELETE /rings/:ringId/admins/:userId` (owner only, company Rings, members only, each saved at once); `GET /rings/managed` (or a flag on `GET /rings`) with `myLevel`; `GET /rings/:id` for an admin with `myLevel`; settings by level on `PATCH /rings/:id`; FR-17's join-code and invitation routes for `MEMBER_MANAGER`; proposed `E_RING_ADMIN_01`–`04`

> ⚠ Affected by [[S-31 Delegated Admins Story]] (2026-11-16): A8: each admin add, level change and removal is its own call that saves at once (People tab s15). Settings by level (item 5): today a `CONTENT_MANAGER` changes all six settings through `PATCH /rings/:id` (BD-11); A4 allows only `MEMBER_MANAGER` on the joining settings (`joinPolicy`, `requiresApproval`, `membersCanInvite`) and the join codes (D-32), and `purpose`, `membersCanSeeEachOther`, `membersCanSaveAttachments` stay owner-only. No work email domain (D-33)

> ⚠ Affected by [[S-31 Delegated Admins Story]] (2026-11-05): S-31 was rewritten (2026-11-05) to match the app's one Edit Ring screen, with rules A1–A7 decided inside the story (no decision cards): company Rings only; an admin must be a member of the Ring; two levels (edit what it shows / also manage who's in it), owner-only appointing; member-managers change the joining settings, who it's for, delete and default stay owner-only; Rings you manage on My Rings and Company detail; rights end on removal, leaving the Ring or the company, silently. The old Delegated Admins · S6 (T-006, the admin routes) is now its 'What the backend has to build'; the levels are S3/A3. Repoint the links that name Delegated Admins · S6.

**Feature:** [[F-16 Delegated Admins]] · **Status:** In progress · **Integration guide:** [[Delegated Admins Backend Integration]] · **Requirements:** [[FR-16 Delegated Admins Frontend Requirements]] · **QA:** [[Delegated Admins QA Backend]]

What the backend shipped for this feature and how it works. The sum of this feature's task-level Backend Delivery notes (see the *Tasks* table below).

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** `RingAdmin`

**Code:** `src/modules/ring-access/`

### What exists

- `RingAdmin` table with permission levels; `PATCH /rings/:id` accepts an admin at CONTENT_MANAGER or above.

### Gaps

- No list / add / change-level / remove admin endpoints.
- No notification to the person made admin.

## Log

- 2026-10-18 · split out of [[F-16 Delegated Admins]] when the vault moved to layers
