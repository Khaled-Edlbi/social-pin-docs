---
id: BI-05
type: backend-integration
module: identity
feature: ring-access
status: current
scope: feature
screens: []
created: 2026-10-15
updated: 2026-12-21
tags: [backend-integration, backend-integration/current, module/identity, layer/backend]
---

# 🔌 Ring Access Engine · Backend Integration

> ⚠ Affected by [[S-31 Delegated Admins Story]] (2026-11-05): S-31 was rewritten (2026-11-05) to match the app's one Edit Ring screen, with rules A1–A7 decided inside the story (no decision cards): company Rings only; an admin must be a member of the Ring; two levels (edit what it shows / also manage who's in it), owner-only appointing; member-managers change the joining settings, who it's for, delete and default stay owner-only; Rings you manage on My Rings and Company detail; rights end on removal, leaving the Ring or the company, silently. The old Delegated Admins · S6 (T-006, the admin routes) is now its 'What the backend has to build'; the levels are S3/A3. Repoint the links that name Delegated Admins · S6.

> ⚠ Affected by [[S-23 Connections Story]] (2026-11-04): S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.

**Feature:** [[F-08 Ring Access Engine]] · **Backend:** ✅ Done · **Read first:** [[Ring Access Model]], [[Frontend Contract]]

The engine has no endpoints of its own; it is what decides every `/views` answer, every `/rings/shared-with-me` row and every 403 on an owner route. This note is what the client must **assume** because of it.

## What the client can rely on

- **Access is resolved on every request, against the server's `now`.** There is no state to refresh, no token to renew, no "access cache" to clear. Moving someone between Rings, revoking them, or a Ring expiring changes the next response.
- **Both windows count.** A viewer loses access when the Ring's `expiresAt` passes **or** the membership's does, and gains it only when both `startsAt` have passed. Expiry is exclusive: at the instant of `expiresAt` the Ring is already closed.
- **A block is mutual.** Neither party sees the other, whatever Rings they still share. (Nothing can create a block yet: [[S-23 Connections Story|Connections · S25]].)
- **The owner always sees their own Rings** on `/views/ring/:ringId` while they are live, and always edits them, live or not.
- **A stranger may open a Core Ring** (S-15 S9, [[D-62 Signed-in people may open a stranger's Core Ring|D-62]], since backend local `main` `312cff2`). On `GET /views/pin/:pinName` only, a signed-in person in none of the owner's Rings, with no block either way, gets the owner's live **Core (default) Ring**, read-only, while the owner's switch is on. A member always gets the Ring they were put in first, never the Core Ring. Switch off, blocked, or no live Core Ring: the same one 404 as an unknown Pin name. `GET /views/ring/:ringId` and the perspectives stay members-only. Discover's `canOpenCard` follows the same rule ([[BI-19 Discover Hub & Search Backend Integration|BI-19]]).
- **The switch** is `coreRingOpenToStrangers` on `GET /users/me` and `PATCH /users/me { coreRingOpenToStrangers: boolean }` (`true` / `false` only): **on by default** for every account, old ones included; the app shows it in Me › Privacy as "Strangers can see my Core Ring", beside "Let people find me by Pin name" (its own field, not merged). Off applies at the next request.

## What the client must do

| Situation | Do |
|---|---|
| Rendering another person | refetch on screen focus; keep any cache short-lived and keyed by (viewer, target) |
| A `/views` 404 | show one message; never infer "blocked" or "exists" |
| A 403 `E_RING_05` on `/rings/:id`, `/members`, `/projection` | the user is a member, not the owner or an admin at the needed level; hide the editing UI |
| Showing "expired" on an owner's Ring | compute from `expiresAt`; the backend never sets `RING_STATUS.EXPIRED` |
| Showing "lapsed" on a member row | compute from the row's `expiresAt`; `RING_MEMBER_STATUS.EXPIRED` is never set |
| Clock skew | trust the server: a Ring that looks live on the device may already 404 |

## Admin levels

Delegated admins (`RingAdmin`, [[F-16 Delegated Admins]]) are checked per route, in S-31 A3's order since backend `main` `ea0648f`: `CONTENT_MANAGER` for Ring edits and the projection, `MEMBER_MANAGER` (which includes it) for the roster, members, join codes, invitations, join requests and the joining settings. A stored `FULL` acts and reads as `MEMBER_MANAGER` and is never sent. Rights need a live membership on every request: a lapsed one suspends them. The owner appoints admins; routes, shapes and rules: [[BI-23 Delegated Admins Backend Integration]].

## What the client must never do

- Build a second permission model: no local "can this user see X" logic beyond reading the server's answer.
- Surface which Ring a viewer is in, or that a membership row exists.
- Distinguish the three 404 causes on `/views`.

## Log

- 2026-12-21 · `docs/backend/M-01-identity/F-08-ring-access/BD-08-core-ring-open-to-strangers` · checked against backend local `main` `312cff2` (not pushed): a stranger's Core Ring on `GET /views/pin/:pinName` and the switch `coreRingOpenToStrangers` on `GET` / `PATCH /users/me`, on by default (S-15 S9, D-62)

## Related frontend notes

[[BI-09 View As & Pin Views Backend Integration]] · [[BI-08 Rings Backend Integration]] · [[BI-06 Ring Members Backend Integration]] · [[BI-07 Ring Projection Backend Integration]]
