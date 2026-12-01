---
id: BI-23
type: backend-integration
module: shared-rings
feature: delegated-admins
status: current
scope: feature
screens: [s15, s16, s22, s24, s73]
depends: ["BD-16 Delegated Admins Backend Delivery"]
affects: ["FR-16 Delegated Admins Frontend Requirements"]
related: ["S-31 Delegated Admins Story", "BI-06 Ring Members Backend Integration", "BI-07 Ring Projection Backend Integration", "BI-08 Rings Backend Integration", "BI-17 Ring Invitations & Join Backend Integration", "BI-21 Companies Backend Integration", "D-14 Shared with me lists people, never the Ring", "D-18 Ring names shown when joined knowingly", "D-46 Parent Ring, profile and temporary stay the owner's", "D-47 Every admin reads the joining settings, the owner the rest", "D-48 Every admin of a Ring sees its member count", "D-49 A lapsed membership suspends admin rights until it is renewed", "D-50 FULL stays unused until a later part adds levels", "S-96 Notifications Story", "GET /rings/:ringId/admins", "POST /rings/:ringId/admins", "PATCH /rings/:ringId/admins/:userId", "DELETE /rings/:ringId/admins/:userId", "GET /rings/managed", "GET /rings/:id", "PATCH /rings/:id", "GET /rings/:ringId/members", "E_RING_02", "E_RING_05"]
pending: []
created: 2026-12-01
updated: 2026-12-01
tags: [backend-integration, backend-integration/current, module/shared-rings, layer/backend]
---

# 🔌 Delegated Admins · Backend Integration

**Feature:** [[F-16 Delegated Admins]] · **Backend:** [[BD-16 Delegated Admins Backend Delivery]] · **Requirements:** [[FR-16 Delegated Admins Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

How the app calls the admins of a company Ring (s15), *Rings you manage* (s16) and Edit Ring as an admin (s22), as on backend `main` @ `ea0648f` (2026-12-01, pushed). All routes are under `/api/v1`, signed in (`Authorization: Bearer <access token>`). A domain error's body carries its code as `errorCode`; a validation 400 and a 401 carry none.

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| [[Screen Index#s15|s15]] People tab, the owner of a company Ring | opens ADMINS | `GET /rings/:ringId/admins` |
| s15 | *Add admin*: picks a member | `GET /rings/:ringId/members?status=ACTIVE&name=` ([[BI-06 Ring Members Backend Integration|BI-06]]), then `POST /rings/:ringId/admins { userId, level }` |
| s15 | changes a level | `PATCH /rings/:ringId/admins/:userId { level }` |
| s15 | *Remove as admin*, confirms | `DELETE /rings/:ringId/admins/:userId` |
| s15, an admin | sees the People tab | `MEMBER_MANAGER`: the member, join-code, invitation and join-request routes ([[BI-06 Ring Members Backend Integration|BI-06]], [[BI-17 Ring Invitations & Join Backend Integration|BI-17]]); `CONTENT_MANAGER`: none of them |
| [[Screen Index#s16|s16]] My Rings | opens; *Rings you manage* | `GET /rings/managed` |
| [[Screen Index#s22|s22]] Edit Ring, owner or admin | opens | `GET /rings/:id` → `myLevel` decides what shows |
| s22 | *Save* | `PATCH /rings/:id` with only what changed and only what `myLevel` allows |
| [[Screen Index#s24|s24]] *What this Ring shows*, `CONTENT_MANAGER`+ | edits | the projection routes ([[BI-07 Ring Projection Backend Integration|BI-07]]) |
| [[Screen Index#s73|s73]] Company detail | MY ROLE HERE | `adminRights` on `GET /businesses/:id` ([[BI-21 Companies Backend Integration|BI-21]]) |

## Flow

1. **Show ADMINS** only when the Ring's `type` is `CORPORATE` and `myLevel` is `OWNER` (from `GET /rings/:id`). Put the owner first, marked *Owner*, from the Ring (the owner is never a row); then the rows as they arrive (A to Z).
2. **Add.** The picker lists this Ring's live members; leave out those already in the admins list. `POST` → 201 with the admin; add the row. Each change saves on its own call, at once, never with Edit Ring's *Save*.
3. **Change / remove.** `PATCH` → 200 with the admin; `DELETE` → 204. The person stays a member.
4. **Rings you manage.** `GET /rings/managed`; show the section only when `meta.total > 0`. Never infer it from `GET /rings/shared-with-me`.
5. **Edit Ring.** `GET /rings/:id`; show what `myLevel` allows (*Rules*). On a 403 `E_RING_05` from any write: "Your role on this Ring has changed", once, refetch `GET /rings/:id` and redraw. A 404 `E_RING_02` there: close, back to My Rings, refetch.

## Shapes that matter

`GET /rings/:ringId/admins?limit=50&skip=0` (`limit` default 50, at most 50; no filter):

```json
{
  "data": [
    {
      "userId": "uuid",
      "displayName": "Noor Haddad",
      "pinName": "noor",
      "avatarUrl": "https://…signed… | null",
      "level": "CONTENT_MANAGER | MEMBER_MANAGER",
      "createdAt": "2026-11-30T09:00:00.000Z"
    }
  ],
  "meta": { "total": 1 }
}
```

`POST` and `PATCH` answer one admin object as above. `displayName`, `pinName` and `avatarUrl` are the person as the owner sees them, each may be `null`.

`GET /rings/managed?limit=20&skip=0` (`limit` default 20, at most 50; no filter):

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Acme Team",
      "colorHex": "#1E88E5",
      "style": { "icon": "briefcase" },
      "ownerDisplayName": "Omar Fostok | null",
      "myLevel": "CONTENT_MANAGER | MEMBER_MANAGER"
    }
  ],
  "meta": { "total": 1 }
}
```

`GET /rings/:id` for the **owner** (every field):

```json
{
  "id": "uuid", "ownerUserId": "uuid", "name": "Acme Team", "type": "CORPORATE",
  "parentRingId": null, "profileId": "uuid", "businessId": "uuid",
  "isDefault": false, "isTemporary": false, "startsAt": null, "expiresAt": null,
  "status": "ACTIVE", "disposition": "KEEP", "mergedIntoRingId": null,
  "colorHex": "#1E88E5", "style": { "icon": "briefcase" },
  "joinPolicy": "CODE_OR_INVITATION", "requireApproval": true, "membersCanInvite": false,
  "purpose": "The people who run Acme", "membersCanSeeEachOther": true,
  "membersCanSaveAttachments": false,
  "createdAt": "2026-11-30T09:00:00.000Z", "updatedAt": "2026-11-30T09:00:00.000Z",
  "memberCount": 12, "myLevel": "OWNER"
}
```

`GET /rings/:id` for an **admin**, either level: the same, **without the keys** `purpose`, `membersCanSeeEachOther`, `membersCanSaveAttachments`:

```json
{
  "id": "uuid", "ownerUserId": "uuid", "name": "Acme Team", "type": "CORPORATE",
  "parentRingId": null, "profileId": "uuid", "businessId": "uuid",
  "isDefault": false, "isTemporary": false, "startsAt": null, "expiresAt": null,
  "status": "ACTIVE", "disposition": "KEEP", "mergedIntoRingId": null,
  "colorHex": "#1E88E5", "style": { "icon": "briefcase" },
  "joinPolicy": "CODE_OR_INVITATION", "requireApproval": true, "membersCanInvite": false,
  "createdAt": "2026-11-30T09:00:00.000Z", "updatedAt": "2026-11-30T09:00:00.000Z",
  "memberCount": 12, "myLevel": "CONTENT_MANAGER"
}
```

- `myLevel`: `OWNER`, `MEMBER_MANAGER` or `CONTENT_MANAGER`. `FULL` never reaches the app ([[D-50 FULL stays unused until a later part adds levels|D-50]]).
- `memberCount`: always a number, for the owner and every admin (`0` for an empty Ring, [[D-48 Every admin of a Ring sees its member count|D-48]]).
- The three owner-only keys are **absent** for an admin, not `null` ([[D-47 Every admin reads the joining settings, the owner the rest|D-47]]). For the owner `purpose` is `null` when empty.
- An admin still receives `parentRingId`, `profileId` and `isTemporary`, read only.

`PATCH /rings/:id` answers the same Ring without `memberCount` and `myLevel`, and without the three owner-only keys for an admin.

## State to keep on the client

- Admins by `ringId`; Rings I manage by signed-in user; the read of a Ring by (user, `ringId`). Refetch the admins on opening the People tab and after every write; *Rings you manage* when My Rings opens; `GET /rings/:id` on opening Edit Ring and after a 403. No polling.
- After a 403 `E_RING_05` or a 404 `E_RING_02`, drop that Ring's read and *Rings you manage*. On sign-out, everything.

## Errors to handle

| Status | ErrorCode | Where | Meaning | Show |
|---|---|---|---|---|
| 403 | `E_RING_05` | the admin routes | not the owner (an admin included) | not reachable: ADMINS is hidden for an admin |
| 403 | `E_RING_05` | `PATCH /rings/:id`, any admin write | a field above my level, or my level changed or my rights ended since the screen opened | "Your role on this Ring has changed", once; refetch and redraw |
| 404 | `E_RING_02` | `GET /rings/:id`, any route | the Ring is gone, or I no longer run it (a plain member and a suspended admin get the same) | close, back to My Rings, refetch |
| 400 | `E_RING_ADMIN_01` | add | not a company Ring | not reachable (hidden); "Admins are for company Rings" |
| 400 | `E_RING_ADMIN_02` | add | not a current member (any reason), or the owner | "Can't add this person"; the picker refetches |
| 409 | `E_RING_ADMIN_04` | add | already an admin | refetch the list, no error |
| 404 | `E_RING_ADMIN_03` | change, remove | not an admin (any more) | refetch the list, no error |
| 400 | none | add, change | validation: `userId` not a uuid, `level` not one of the two (`FULL` too), an unknown field | not reachable; "Couldn't save" |

## Rules the UI must respect

- **What each level writes on `PATCH /rings/:id`**, the whole request refused (403 `E_RING_05`, nothing saved) when one field is above my level, whatever its value:

  | Fields | Who |
  |---|---|
  | `name`, `colorHex`, `style`, `startsAt`, `expiresAt` | owner, `CONTENT_MANAGER`, `MEMBER_MANAGER` |
  | `joinPolicy`, `requireApproval`, `membersCanInvite` | owner, `MEMBER_MANAGER` |
  | `purpose`, `membersCanSeeEachOther`, `membersCanSaveAttachments`, `parentRingId`, `profileId`, `isTemporary` | owner only |

  Send only what changed and only what `myLevel` allows; hide what it does not allow, never disable it.
- Delete, *Make this my default Ring*, copy and disposition are the owner's: hidden for an admin (404 `E_RING_02` if called).
- **The roster** (`GET /rings/:ringId/members` and the member writes): the owner and a `MEMBER_MANAGER` only. A `CONTENT_MANAGER` gets 403 `E_RING_05` there: never call it for them. A `CONTENT_MANAGER` reads `memberCount`, not the names.
- **Join codes, invitations, join requests:** the owner and a `MEMBER_MANAGER` ([[BI-17 Ring Invitations & Join Backend Integration|BI-17]]).
- **The projection** (s24): the owner and both levels, with BI-07's two limits (no edit or delete of a link or field; the photo must be the admin's own upload).
- **Rights end or pause without a call** ([[D-49 A lapsed membership suspends admin rights until it is renewed|D-49]]): removed as admin, left or removed from the Ring, moved out, left the company, a block with the owner, the Ring or an account deleted end them; a lapsed membership window suspends them, and they come back at the same level when the owner renews it. The app learns either on the next refetch (the Ring leaves or rejoins *Rings you manage*) or from a 403 / 404 on an open screen. A suspended admin also drops off the owner's ADMINS list until renewed.
- Admins are per Ring: there is no company-wide admin call, and a Ring I manage is never shown on Shared with me ([[D-14 Shared with me lists people, never the Ring|D-14]]).
- No optimistic writes: each admin change waits for its answer.

## Not available yet

- **The notification on appointment** ([[S-31 Delegated Admins Story|S-31]] S9): no notifications module → [[S-96 Notifications Story]]. Until then the Ring simply appears in *Rings you manage*.
- **Removal from a company by its owner:** no route; only leaving (`POST /businesses/:id/leave`, which ends the rights) exists ([[BI-21 Companies Backend Integration|BI-21]]).

## Checklist

- [ ] ADMINS shows only for the owner of a `CORPORATE` Ring; the owner first, then the rows as sent
- [ ] Each add, change and remove is its own call; the 409 and the 404 `E_RING_ADMIN_03` refetch without an error
- [ ] *Rings you manage* comes from `GET /rings/managed` only, hidden at `total: 0`
- [ ] Edit Ring reads `myLevel`; the three owner-only settings, *Who it's for*, parent Ring, profile, temporary, delete and default are absent for an admin
- [ ] `PATCH /rings/:id` sends only the changed fields `myLevel` allows
- [ ] A `CONTENT_MANAGER` never calls the roster; the count comes from `memberCount`
- [ ] 403 `E_RING_05` → "Your role on this Ring has changed" once, refetch; 404 `E_RING_02` → back to My Rings
