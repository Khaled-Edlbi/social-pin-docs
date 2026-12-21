---
id: BD-09
type: backend-delivery
module: identity
feature: ring-members
status: done
scope: feature
screens: [s15, s47]
depends: ["FR-09 Ring Members Frontend Requirements", "S-16 Ring Members Story"]
affects: ["BI-06 Ring Members Backend Integration", "QB-11 Ring Members QA Backend"]
related: ["BD-17 Ring Invitations & Join Backend Delivery", "D-18 Ring names shown when joined knowingly", "D-29 Connection detail opens a member who is not a connection", "GET /rings/:ringId/members", "POST /rings/:ringId/members", "PATCH /rings/:ringId/members/:userId", "DELETE /rings/:ringId/members/:userId", "POST /rings/:ringId/members/:userId/reassign", "GET /connections/:userId", E_RING_02, E_RING_05, E_RING_07]
pending: []
created: 2026-10-15
updated: 2026-12-01
tags: [backend-delivery, backend-delivery/done, module/identity, layer/backend]
---

# ✅ Ring Members · Backend Delivery

> ⚠ Affected by [[D-65 Add back places them straight into your Ring]] (2026-12-21): Add back on Shared with me uses POST /rings/:ringId/members (no change expected, to confirm)

**Feature:** [[F-09 Ring Members]] · **Status:** Done · **Integration guide:** [[BI-06 Ring Members Backend Integration]] · **Requirements:** [[FR-09 Ring Members Frontend Requirements]] · **QA:** [[QB-11 Ring Members QA Backend]]

What the backend shipped for this feature and how it works.

## Endpoints, tables and code

**Endpoints**

- `GET /rings/:ringId/members`
- `POST /rings/:ringId/members`
- `PATCH /rings/:ringId/members/:userId`
- `POST /rings/:ringId/members/:userId/reassign`
- `DELETE /rings/:ringId/members/:userId`

**Tables / models:** `RingMember`

**Code:** `src/modules/ring/ring-member.service.ts`, `src/modules/ring/ring-member.controller.ts`

## How it works

`RingMemberService` is owner-or-admin only on every method, through `assertCanAdminister(…, 'MEMBER_MANAGER')`; there is no member-facing read path because the row names the Ring. `POST /rings/:ringId/members` refuses the owner (400 `E_RING_MEMBER_03`); refuses, before any write, a `userId` that names no user or a deleted one, and a pair with a block in either direction (the row could never resolve to access), all three with **one body**, 409 `E_RING_MEMBER_04` "This user cannot be added", so the owner cannot probe which ids exist or tell "blocked" from "deleted"; refuses a member who is **live right now** (409 `E_RING_MEMBER_01`), "live" being the engine's `RingAccessService.membershipLiveFilter` (`ACTIVE` and inside the membership's own window); and otherwise **upserts** on the unique `(ring, user)` pair, so re-adding a `REMOVED` or lapsed member (an `ACTIVE` row whose window has closed) reactivates the same row with the new window. A row whose `startsAt` is still in the future is not live either, so re-adding it replaces its window. `PATCH …/:userId` edits `startsAt` / `expiresAt` in place, `null` clearing a bound. `POST …/:userId/reassign` moves the person **out of** the URL's `:ringId` **into** the body's `toRingId`; it checks the actor may administer both Rings and that they share an owner (400 `E_RING_07`), then marks the source row `REMOVED` and upserts the target row with the same window, in one transaction, so there is no instant where the member sees both or neither; the engine reads these rows per request, so "live" needs no cache invalidation. `DELETE …/:userId` marks the row `REMOVED` rather than deleting it (it is the record that the person was once in the Ring). `GET …/members` lists newest first with an optional `status` filter. `RING_MEMBER_STATUS.EXPIRED` is never written; the engine evaluates the window live.

### What exists

- Owner or delegated admin only. A member cannot read their own row, because the row names the Ring.
- **Names on the roster and search by name** (since `main` `516a78f`, [[FR-09 Ring Members Frontend Requirements|FR-09]] M10). `GET /rings/:ringId/members` answers `RingRosterMemberEntity`: the row plus `displayName`, `pinName`, `avatarUrl`, the member **as the caller sees them**, through `PersonCardService.cardsAsSeenBy` (`src/modules/ring-profile/person-card.service.ts`), the same card `GET /connections/:userId` answers: a connection whose request the caller accepted shows their public card, someone who shares with the caller the card they share (the engine's `resolvePeopleSharingWith`), anyone else only their Pin name. A delegated admin sees the admin's view, never the owner's. `?name=` (≤ 100, trimmed) matches display name or Pin name, any case, on that card; without it only the page is read, with it every row of the `where` is read, filtered and paged in memory and `meta.total` counts the matches. Order `createdAt desc, id asc`. The write routes still answer `RingMemberEntity`.
- Reassign and expiry take effect immediately: access is resolved per request.
- Membership carries its own `startsAt` / `expiresAt` window, checked alongside the Ring's.
- Membership records **how it was made** (`origin`, since `main` `1c460b0`): `PLACED` (the default: an owner or admin add, a connection accepted into the Ring, a reassign) or joined knowingly through an `INVITATION`, a `JOIN_CODE` or an approved `JOIN_REQUEST` ([[BD-17 Ring Invitations & Join Backend Delivery]]). The roster returns it to the owner. `POST /rings/:ringId/members` and reassign always write `PLACED`, even when they re-activate a row first made by joining knowingly, so a Ring the owner places someone in is never named to them (D-18).

### Gaps

- s15 "+ Add" picks from my connections (`GET /connections`, [[F-14 Connections]], on `main`) and adds through `POST /rings/:ringId/members`; "Scan someone in" is not in the MVP ([[D-28 Scan someone in is not in the MVP]]).
- **The member-facing roster** ([[FR-09 Ring Members Frontend Requirements|FR-09]] S8) shipped on `main` `14c6916` under [[BD-17 Ring Invitations & Join Backend Delivery]] (S-33 S11): `GET /rings/:ringId/colleagues`, for any live member while `membersCanSeeEachOther` is on (else the not-shared 404), each colleague as the card of the Ring they picked ([[D-34 A member shows one of their own Rings]]). The owner's routes here are unchanged, except that every write that ends or re-makes a membership clears the member's card choice (`shown_ring_id`), which `RingMemberEntity` does not expose.
- Search by name on a very large Ring reads every row and builds every card before paging (the card is computed per viewer, so it cannot be a SQL `where`); fine at today's sizes, the first thing to revisit if a Ring grows to thousands.
- Delegated admins: since backend `main` `ea0648f` the owner appoints them ([[BD-16 Delegated Admins Backend Delivery]]); the roster and every member write accept the owner and a `MEMBER_MANAGER` only, a `CONTENT_MANAGER` gets 403 `E_RING_05` (the levels were ranked the other way round before).

## Log

- 2026-10-18 · split out of [[F-09 Ring Members]] when the vault moved to layers
- 2026-11-05 · `docs/backend/M-01-identity/F-09-ring-members/BD-09-links-and-flags` · checked against backend `main` f186ba1, no code change: the S-23 parts repointed (flag cleared), ND-04 replaced by its decision D-04 (flag cleared), the reassign direction stated, the delegated-admin gap added. [[FR-09 Ring Members Frontend Requirements]] sent back to `draft` the same day on its own branch.
- 2026-11-08 · `docs/backend/M-01-identity/F-09-ring-members/BD-09-bugs-fixed` · backend branch `B-09/ring/member-reactivate-and-unknown-user` (e3e32b6) merged to backend `main` e483d49: [[B-09 Re-adding a lapsed member answers 409, not a reactivation|B-09]] fixed, only a member live right now answers 409 `E_RING_MEMBER_01` and a lapsed member is reactivated with the new window (201); [[B-10 Adding an unknown userId answers 500|B-10]] fixed, an unknown or deleted `userId` answers 409 `E_RING_MEMBER_04`, the same body as a block, so the owner cannot probe which ids exist (it was a 500 from the foreign key). Both bugs set `ready` for QA's re-test on their own branches. The [[QB-11 Ring Members QA Backend]] flag cleared; [[BI-06 Ring Members Backend Integration]] Flow 2 and *Errors to handle* updated.
- 2026-11-08 · backend `main` `1c460b0` (merge of `FR-17/ring-invitation/invitations-codes-origin` @ `21899a6`, [[BD-17 Ring Invitations & Join Backend Delivery]]) · membership origin recorded: column `ring_members.origin` (enum `RING_MEMBER_ORIGIN`, default `PLACED`, every existing row placed) in migration `20261108150000_ring_invitations_and_join`; `RingMemberEntity` returns `origin` on every members route; add and reassign write `PLACED`; the knowing ways in write through `RingMemberService.admitKnowingly`. No route takes `origin` as input. [[BI-06 Ring Members Backend Integration]] updated on its own branch
- 2026-11-09 · `tickets/backend/M-01-identity/F-09-ring-members/FR-09-accepted` · [[FR-09 Ring Members Frontend Requirements]] reviewed against backend `main` `d8267d3` and **approved**. Three asks not on `main` go in `pending`, so this note is `done`, Partial: names on the roster (M10), `?name=` search on the roster (M10), the member-facing roster (S8). FR-09's join-requests row flipped ✅ (shipped by [[BD-17 Ring Invitations & Join Backend Delivery]]). *Gaps* brought up to date (connections, the setting, D-29). No code change.
- 2026-11-09 · backend branch `FR-09/ring/roster-names-search` (`7c35817`, from `main` `d8267d3`), **not pushed, not merged** · [[FR-09 Ring Members Frontend Requirements|FR-09]] M10 built: `GET /rings/:ringId/members` returns each row as `RingRosterMemberEntity` (the row plus `displayName`, `pinName`, `avatarUrl`, composed from `ConnectionPersonEntity`), the member **as the caller sees them**, the same card `GET /connections/:userId` answers (a delegated admin sees the admin's view, never the owner's); `?name=` (≤ 100 chars, trimmed) matches display name or Pin name, any case, on that card, so it never matches a name the member has not shown; without `name` only the page is read, with it every row of the `where` is read, filtered and paged in memory and `meta.total` counts the matches (the trade `GET /connections?q=` makes). Order is now `createdAt desc, id asc`. The card rule moved from `ConnectionService` into `PersonCardService` (`src/modules/ring-profile/person-card.service.ts`, exported by `RingProfileModule`) so `RingModule` can reach it without a cycle; Connections behave as before. No migration, no new error code. Typecheck clean, 1002/1002 unit tests; e2e on a throwaway database (`social_pin_fr09`, migrated and seeded, dropped after) 46/49, the new roster case passing, the 3 failures the 2 Swagger mounts and the sign-in lockout case already failing on `main` (BD-11's log). The two M10 `pending` entries name the branch and wait on the merge; S8 stays pending on [[ND-34 What a member contributes to a shared Ring]]. [[BI-06 Ring Members Backend Integration]] and FR-09's rows change with the merge, not before.
- 2026-11-09 · backend `main` `516a78f` (merge of `FR-09/ring/roster-names-search` @ `7c35817`, pushed) · **shipped** [[FR-09 Ring Members Frontend Requirements|FR-09]] M10: names on the roster and `?name=` search, as the entry above. The two M10 `pending` entries leave; S8 stays, on [[ND-34 What a member contributes to a shared Ring]], so this note is `done`, Partial. [[BI-06 Ring Members Backend Integration]] matches `main` (Flow 1, *Shapes*, *Not available yet*, checklist); [[Frontend API Guide]]'s roster row updated; FR-09's two M10 rows and its field-map row ✅; FR-09 flagged for `/frontend` (its s15 "Names today", search and *Source today* lines still describe one call per member).
- 2026-11-09 · `docs/backend/M-01-identity/F-09-ring-members/BD-09-s8-points-to-d34` · correction: the two entries above say S8 waits on ND-34; it does not. ND-34 was answered by [[D-34 A member shows one of their own Rings]] on 2026-11-08 (each colleague shows the Ring they picked). No needs-decision card is needed. The S8 `pending` entry, *Gaps* and [[BI-06 Ring Members Backend Integration]]'s *Not available yet* now point to D-34 and to [[BD-17 Ring Invitations & Join Backend Delivery]] (S-33 S10, S11), where the backend work is tracked. No code change.
- 2026-11-09 · flagged [[FR-09 Ring Members Frontend Requirements]]: membersCanSeeEachOther exists on a Ring since backend main 12172c6 (BD-11), so the 'the setting doesn't exist' lines (s15 footnote, s17 Source today, Blocked by S-18 S9) are stale; only the member-facing roster read is missing, pending on BD-09 (/frontend)
- 2026-11-09 · flagged [[FR-09 Ring Members Frontend Requirements]]: backend main 516a78f: GET /rings/:ringId/members rows now carry displayName, pinName, avatarUrl (as GET /connections/:userId answers) and take ?name= with paging, so s15's 'Names today' (one call per member), on-phone search and 'Source today' lines are stale; shapes in BI-06 (/frontend)
- 2026-11-09 · S8's `pending` entry names backend branch `FR-17/ring-invitation/picked-ring-and-roster` @ `75fdabd` (not merged), where [[BD-17 Ring Invitations & Join Backend Delivery]] built the member-facing roster, `GET /rings/:ringId/colleagues`. The owner's routes are unchanged apart from every write that ends or re-makes a membership (`add`, `reassign`, `remove`) now also clearing the member's card choice (`shown_ring_id`, D-34); `RingMemberEntity` does not expose it. [[BI-06 Ring Members Backend Integration]] and FR-09's S8 row change with the merge.
- 2026-11-09 · backend `main` `14c6916` (merge of `FR-17/ring-invitation/picked-ring-and-roster`) · S8 shipped with [[BD-17 Ring Invitations & Join Backend Delivery]]: the `pending` entry leaves (none left), *Gaps* says where the roster is. [[BI-06 Ring Members Backend Integration]] points to the route; FR-09's S8 row ✅.
- 2026-12-01 · `docs/backend/M-03-shared-rings/F-16-delegated-admins/BD-16-merged` · backend `main` `ea0648f` (merge of `ring/F-16/admin-routes`, [[BD-16 Delegated Admins Backend Delivery]]): admins can be appointed, and the level order is S-31 A3's, so the roster and the member writes answer the owner and a `MEMBER_MANAGER`, no longer a `CONTENT_MANAGER`; every write that ends a membership also deletes the person's admin row (D-49). No route of this note changed shape. *Gaps* line corrected
