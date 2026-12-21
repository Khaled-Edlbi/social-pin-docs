---
id: FR-08
type: frontend-requirements
module: identity
feature: ring-access
status: approved
scope: feature
screens: [s15, s16, s17, s26, s27, s31, s38, s44, s47, s62, s68]
approvedBy: "khaled"
approvedAt: 2026-12-21
owner: "Omar Fostok"
depends: ["S-15 Ring Access Engine Story"]
affects: ["BD-08 Ring Access Engine Backend Delivery"]
related: ["D-62 Signed-in people may open a stranger's Core Ring", "D-66 The default Ring is called the Core Ring", "FR-19 Discover Hub & Search Frontend Requirements", "FR-12 View As & Pin Views Frontend Requirements", "BI-05 Ring Access Engine Backend Integration", "Ring Access Model", "D-04 Ring settings at launch and their defaults", "D-14 Shared with me lists people, never the Ring", "D-15 Several Rings per connection, remove or disconnect", "D-18 Ring names shown when joined knowingly", "ND-23 Mutual connections and events in common", "FR-11 Rings Frontend Requirements", "FR-12 View As & Pin Views Frontend Requirements", "S-18 Rings Story", "S-16 Ring Members Story", "S-23 Connections Story", "S-31 Delegated Admins Story", "S-87 Error Contract Story", "GET /rings/shared-with-me", "GET /views/pin/:pinName", "GET /views/ring/:ringId", "GET /views/user/:userId/perspectives", E_RING_05, E_RING_02]
created: 2026-10-18
updated: 2026-12-21
tags: [frontend-requirements, frontend-requirements/approved, module/identity, layer/frontend]
---

# Ring Access Engine · Frontend Requirements


**Feature:** [[F-08 Ring Access Engine]] · **Status:** Approved 2026-12-21 by the backend (khaled): S9 added; the rest approved 2026-11-08 · **Story:** [[S-15 Ring Access Engine Story]] · **Backend Integration:** [[BI-05 Ring Access Engine Backend Integration]]

The engine exposes no endpoint. What the client needs from it is a set of guarantees that other endpoints carry: which rows appear on Shared with me and what each may say, what every `/views` route answers, and when an owner route says 403. This note lists those guarantees per surface and the client behaviour they require; the assumptions are spelled out in [[BI-05 Ring Access Engine Backend Integration]] and [[Ring Access Model]]. The screens themselves belong to other features ([[F-11 Rings]], [[F-09 Ring Members]], [[F-12 View As & Pin Views]], [[F-14 Connections]]); each section here is only what the engine decides on it.

## Per screen

### [[Screen Index#s17|s17]] Shared with me (S1)

- **One row per person** ([[D-14 Shared with me lists people, never the Ring]]):
  - a Ring the owner **placed** me in (connection accepted into it, added by the owner or an admin): the row is **the person**, their name and photo from the card they share with me; **no Ring name, colour or type**;
  - a Ring I **joined knowingly** (an invitation I accepted, a code, a verified work email): the row may carry **the Ring's name and who shared it** ("Acme Team · Shared by Acme Studio") ([[D-18 Ring names shown when joined knowingly]]);
  - one person who shares with me through several Rings: **one row**, rendering the Ring I was placed in first ([[D-15 Several Rings per connection, remove or disconnect]]).
- **A member count** ("· N people") only on a named-Ring row, and only when that Ring's "members can see each other" is on; never on a person row.
- **Until the backend records how a membership was made:** every row is shown as **the person**, with no Ring name and no count.
- Tap: opens that person's card for me (`GET /views/ring/:ringId`), never the owner's Ring data (s14).
- Source today: `GET /rings/shared-with-me` lists people, one row `{ ringId, pinName, displayName, avatarUrl, expiresAt, ringName, memberCount }` (backend `main` `12172c6`; `ringName` and `memberCount` only on a row joined knowingly, since `1c460b0`) ✅; shipped in [[FD-10 Ring Access Engine Frontend Delivery]].

### Any screen that renders another person ([[Screen Index#s44|s44]], [[Screen Index#s31|s31]] for a member, the perspective switcher, s17's cards)

- Needs: the server's answer to "may I see this, now"; one shape (`RingProfileViewEntity`) with no Ring or owner identifiers; one 404 for every refused case.
- Source today: `GET /views/pin/:pinName`, `GET /views/ring/:ringId`, `GET /views/user/:userId/perspectives`.

### [[Screen Index#s38|s38]] → [[Screen Index#s44|s44]] A stranger opens the Core Ring · [[Screen Index#s68|s68]] the switch (S9)

- **Viewer (s44):** a signed-in person I'm not connected with, found in search or Discover, opens my **Core Ring** read-only with `GET /views/pin/:pinName`, when my switch is on ([[D-62 Signed-in people may open a stranger's Core Ring|D-62]]). The card shows it as it is, with **Connect** and the main button ([[FR-10 Ring Projection Frontend Requirements|FR-10]], S12); no "Core" or "default" wording, no Ring id or name on the view.
- **Needs from the engine** (`RingAccessService`, next to the membership check): on `GET /views/pin/:pinName`, a signed-in, not-blocked viewer with no membership gets the owner's **live default Ring** when the owner's switch is on; a member keeps the Ring they're in (S1), never the Core Ring instead. ✅ on backend local `main` `312cff2` ([[BI-05 Ring Access Engine Backend Integration|BI-05]]).
- `GET /views/ring/:ringId` and `GET /views/user/:userId/perspectives` stay membership-only (only the Core Ring, and only by Pin name); the search row says whether the card opens: `canOpenCard: true` for a stranger whose switch is on ([[FR-19 Discover Hub & Search Frontend Requirements|FR-19]]).
- **Refusals:** blocked (either side), unknown and switched off are all **404 `E_RING_ACCESS_01`**, the same body and timing; the app shows the name and photo from the search row with Connect, and "This profile isn't available to you" when opened by a typed Pin name.
- **Owner (s68):** a switch **"Strangers can see my Core Ring"**, **on by default**, with the line "Signed-in people you're not connected with can open your Core Ring from search. Turned off, they see only your name and photo." Proposed field: `coreRingOpenToStrangers: boolean` on `GET /users/me` and `PATCH /users/me` (beside `findableByPinName`, [[FR-19 Discover Hub & Search Frontend Requirements|FR-19]] S5), `true` when never set; applies on the next request. ✅ as proposed (`312cff2`).
- Not decided yet (D-62, *Still open*): where the switch lives (Me › Privacy, or the Core Ring's settings) and whether it merges with `findableByPinName`. The app places it in Me › Privacy until the answer; the field name follows the backend.
- The public web page is unchanged ([[D-22 The public page only says the Pin exists|D-22]]).

### Any owner editing screen ([[Screen Index#s14|s14]], [[Screen Index#s15|s15]], [[Screen Index#s22|s22]] – [[Screen Index#s27|s27]])

- Needs: a 403 when the caller is below the required admin level; editing allowed on an expired Ring.
- Source today: `assertCanAdminister` behind `PATCH /rings/:id`, `/rings/:ringId/members/*`, `/rings/:ringId/projection/*` (403 `E_RING_05` below the level).
- **Owner-only, not a level:** making a Ring the default (`POST /rings/:id/default`), its disposition (`POST /rings/:id/disposition`) and deleting it (`DELETE /rings/:id`). Anyone else, an admin included, gets 404 `E_RING_02`, as if the Ring did not exist ([[S-31 Delegated Admins Story|Delegated Admins · A4]]): the client shows these actions to the owner only and treats the 404 as a missing Ring.

### [[Screen Index#s26|s26]], [[Screen Index#s27|s27]] Ring settings: what the engine enforces (S8)

- The six launch settings ([[D-04 Ring settings at launch and their defaults]]) are **built and saved** in [[S-18 Rings Story|Rings · S9]] (asked in [[FR-11 Rings Frontend Requirements|FR-11]]); this section is what the engine does with them.
- "Members can see each other" off (the default): no member-facing route shows the roster, **the member count included**. On: members see each other's full cards.
- "Members can invite others", "members can save attachments": checked before an invite or a download; a refusal is quiet (as a 403, S6).
- "Who can request to join" has **three choices**: anyone who scans, only with a code (default, with invitation), only invited. Not "Contacts of members". With "approve each one", it decides whether a request or a code creates a live membership at once.
- **Not shown in v1:** members can message me, see when I'm at an event, required work email domain (each with its feature).
- Source today: the six settings exist on a Ring (backend `main` `12172c6`); "members can see each other" is enforced, the rest are stored until their flows ship.

### [[Screen Index#s15|s15]] Ring people: the roster footnote (S8)

- Needs: the Ring's "members can see each other" value, to choose the footnote: off → "Members never see who else is in this Ring — only you do."; on → "Members of this Ring can see each other." ([[S-16 Ring Members Story]]).
- Source today: the setting exists on the Ring (backend `main` `12172c6`).

### [[Screen Index#s47|s47]] Connection detail: what we share (S-15 Open questions)

- "Mutual connections": a count, no names, `mutualCount` on `GET /connections/:userId` (backend `main` `1c460b0`, [[D-23 A count of mutual connections, events where both were visible]]) ✅; "events in common" stays hidden.

### Owner's View as ([[Screen Index#s31|s31]])

- Needs: the same code path a member gets; a distinguishable "expired" state for the owner only.
- Source today: `GET /views/ring/:ringId` with the owner's own Ring id; 404 `E_RING_ACCESS_02` when not live.

### [[Screen Index#s16|s16]] My Rings, [[Screen Index#s62|s62]] Post-event (S2, S5)

- s16: "expires 16 Mar" and the "expired" chip are computed from `expiresAt` on the owner's side.
- s62: the expired Ring is still editable so the disposition can be chosen; it is never previewed with the view route.
- Source today: `POST /rings/:id/disposition`, owner-only: anyone else, an admin included, gets 404 `E_RING_02`.

## Guarantees the client may rely on

| Guarantee | Where it shows | What the client does with it |
|---|---|---|
| Resolved per request against the server's `now` | every `/views` answer, Shared with me | no access cache to clear; refetch on focus |
| Both windows checked, expiry exclusive | a Ring or a membership lapsing | compute "expires in" for the owner only |
| Block is mutual and overrides membership | `/views` 404, empty `/perspectives` | one message; never say "blocked" |
| Owner always reads their live Rings, always edits them | View as, editing an expired Ring | View as only on live Rings; s62 edits without preview |
| Membership private to the owner | no `ringId` on a view, roster owner-only, no Ring name on a placed membership | no "you are in X" copy, switcher by position, s17 rows by person |
| Hidden rows excluded by the query | `links`, `infoBlocks`, `attachments` on a view | render what arrives; no `isVisible` to check |
| Sensitive fields gated in one place | `null` on a view | render "Not shared" |

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Shared with me, one row per person: the owner's card; a Ring's name and who shared it **only when joined knowingly**; a member count **only when members can see each other** | `GET /rings/shared-with-me` → one row per person `{ ringId, pinName, displayName, avatarUrl, expiresAt, ringName, memberCount }`; `ringName` set on a row the viewer joined knowingly, `memberCount` there when the Ring lets members see each other (since `main` `1c460b0`) | ✅ | S-15 S1 (D-14, D-18, D-15); listed under [[F-11 Rings]], asked in [[FR-11 Rings Frontend Requirements\|FR-11]] |
| How each membership was made (invitation, code, work email, placed) | server-side: `RingMember.origin` (`PLACED`, `INVITATION`, `JOIN_CODE`, `JOIN_REQUEST`; owner-facing on `GET /rings/:ringId/members`); work email is not in this version (D-33) | ✅ | S-15 S1 (recorded by [[F-17 Ring Invitations & Join]], [[BD-17 Ring Invitations & Join Backend Delivery\|BD-17]]) |
| Render one person, default access | `GET /views/pin/:pinName` | ✅ | — (listed under [[F-12 View As & Pin Views]]) |
| Render one Ring, if readable | `GET /views/ring/:ringId` | ✅ | — (listed under [[F-12 View As & Pin Views]]) |
| Every perspective I hold of one person | `GET /views/user/:userId/perspectives` | ✅ | — (listed under [[F-12 View As & Pin Views]]) |
| 403 when below the admin level | `PATCH /rings/:id`, `/rings/:ringId/members/*`, `/rings/:ringId/projection/*` | ✅ | — |
| Owner-only: 404 to anyone else, an admin included | `POST /rings/:id/default`, `POST /rings/:id/disposition`, `DELETE /rings/:id` | ✅ | — ([[S-31 Delegated Admins Story\|Delegated Admins · A4]]) |
| The six launch settings, saved and enforced | saved on the Ring (`GET` / `PATCH /rings/:id`); "members can see each other" enforced, the other five stored until their flows ship | ✅ | built in [[S-18 Rings Story\|Rings · S9]] (asked in FR-11); enforced per S-15 S8 |
| Create or remove a block | `POST /blocks`, `GET /blocks`, `DELETE /blocks/:id` (backend `main` `1c460b0`) | ✅ | [[S-23 Connections Story\|Connections · S13]] |
| Grant or revoke a delegated admin level | — | ❌ | [[S-31 Delegated Admins Story#What the backend has to build\|Delegated Admins · What the backend has to build]] |
| Mutual connections (a count, no names); events in common stay hidden | `GET /connections/:userId` → `mutualCount` (backend `main` `1c460b0`) | ✅ | [[D-23 A count of mutual connections, events where both were visible]] |
| Resolve a scanned QR token through the engine | `GET /views/qr/:token` (one 404 for every refused case) | ✅ | [[S-37 Badge & QR Story\|Badge & QR · S13–S18]] |
| A signed-in, not-blocked stranger reads the owner's live Core Ring by Pin name, when the owner allows it; members keep their Ring | `GET /views/pin/:pinName` (rule in `RingAccessService`) | ✅ (backend local `main` `312cff2`) | S-15 S9 · [[D-62 Signed-in people may open a stranger's Core Ring\|D-62]] |
| The owner's switch "Strangers can see my Core Ring", on by default | `GET /users/me`, `PATCH /users/me` → `coreRingOpenToStrangers` (its own field beside `findableByPinName`) | ✅ (`312cff2`) | S-15 S9 · D-62 |
| One 404 for blocked, unknown and switched off | `GET /views/pin/:pinName` → 404 `E_RING_ACCESS_01` | ✅ (`312cff2`) | S-15 S9, S7 |

## Behaviour expectations

- Refetch / realtime: there is nothing to invalidate server-side. Refetch any view of another person on screen focus; refetch Shared with me on focus; refetch the roster after every write. A reassign, a revoke or an expiry is reflected by the next request.
- Caching keys: views by `(viewerUserId, pinName)` or `(viewerUserId, ringId)`, never by the target alone; short TTL (seconds, not minutes). Owner lists by `userId`.
- Pagination / ordering: perspectives arrive default Ring first, then oldest, with no identifier; index by position. Shared with me is newest first.
- No second permission model: the client holds no "can this user see X" logic beyond reading the server's answer; the only client-side computation is "expired" / "lapsed" from timestamps on the **owner's** screens.
- **Shared with me rows:** never use a Ring's name as the row title unless the API marks the Ring as joined knowingly; never show "· N people" unless the API sends a count.
- **Settings screens:** never show a switch the backend doesn't save; the three later settings stay hidden.
- Clock: trust the server. Show "expires in" from `expiresAt` for the owner, but never pre-empt a 404 for a viewer.
- 403 handling: hide the editing UI, keep the read path (if any) working; no error toast.
- 404 handling on `/views`: one message for every cause; no cause-specific retry, copy or styling.
- Privacy: never surface a Ring name (except on a Ring joined knowingly, D-18), a Ring id or a membership row to a viewer; the switcher uses "View 1 / View 2" or the `themeConfig`.

## Error states the UI must handle

| Status | ErrorCode | Show |
|---|---|---|
| 404 | `E_RING_ACCESS_01` | "This profile isn't available to you" (no such Pin, not shared, blocked, or a stranger when the owner's Core Ring switch is off, S9); from a search row, the row's name and photo with Connect instead |
| 404 | `E_RING_ACCESS_02` | the same message to a viewer; "This Ring has expired" to the owner on View as |
| 403 | `E_RING_05` | hide the editing UI; the caller is a member or an admin below the level |
| 404 | `E_RING_02` | Ring not found, or an owner-only action (default, disposition, delete) by anyone but the owner: treat as missing |
| 409 | `E_RING_MEMBER_04` | "Cannot add this user" (a block exists; do not say so) |

Until [[S-87 Error Contract Story|Error Contract · S4–S8]] ships, the body carries no `ErrorCode`: branch on status and endpoint. The client shows one message for every `/views` 404 whatever the body says (on `GET /views/ring/:ringId` an expired Ring and a Ring not shared with you answer different messages; the backend records it as a gap in [[BD-08 Ring Access Engine Backend Delivery]]).

## Blocked by

- [[S-15 Ring Access Engine Story|Ring Access Engine · S9]]: a stranger reading the Core Ring, and the owner's switch ([[BD-08 Ring Access Engine Backend Delivery|BD-08]] takes it as `pending`).
- [[S-31 Delegated Admins Story#What the backend has to build|Delegated Admins · What the backend has to build]]: admin management behind Edit Ring's *Joining and permissions* (s26 / s27 merged); today only owners pass the level check.
- Settled: the six settings exist ([[S-18 Rings Story|Rings · S9]], backend `12172c6`); blocks can be made and removed ([[S-23 Connections Story|Connections · S13]], `1c460b0`); the mutual count is decided and served ([[D-23 A count of mutual connections, events where both were visible]]).

## Log

- 2026-12-21 · flagged [[BD-08 Ring Access Engine Backend Delivery]]: S-15 S9: a stranger reads the live Core Ring by Pin name when coreRingOpenToStrangers (proposed, on GET/PATCH /users/me) is on; one 404 E_RING_ACCESS_01; set ready for review: take as pending
- 2026-12-21 · `tickets/backend/M-01-identity/F-08-ring-access/FR-08-accepted` · approved by the backend (khaled): S9 matches D-62 (only the Core Ring, only by Pin name, members keep their Ring, one 404 for blocked, unknown and switched off). The switch is built as its own field on `GET` / `PATCH /users/me`, beside `findableByPinName`; the backend names it in [[BD-08 Ring Access Engine Backend Delivery]], where both asks are `pending`
- 2026-12-21 · `docs/backend/M-01-identity/F-08-ring-access/BD-08-core-ring-open-to-strangers` · S9 rows ✅ on backend local `main` `312cff2` (not pushed): a stranger reads the Core Ring on `GET /views/pin/:pinName` while `coreRingOpenToStrangers` is on (on by default, `GET` / `PATCH /users/me`); off, blocked or unknown is the one 404. Rules in [[BI-05 Ring Access Engine Backend Integration]]
