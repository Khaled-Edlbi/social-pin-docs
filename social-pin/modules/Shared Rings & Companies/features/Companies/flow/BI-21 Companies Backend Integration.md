---
id: BI-21
type: backend-integration
module: shared-rings
feature: companies
status: current
scope: feature
screens: [s14, s15, s68, s72, s73]
depends: ["BD-15 Companies Backend Delivery"]
affects: ["FR-15 Companies Frontend Requirements", "FD-20 Companies Frontend Delivery"]
related: ["S-29 Companies Story", "BI-27 Exhibitor Backend Integration", "BI-04 Profiles & Pin Name Backend Integration", "BI-06 Ring Members Backend Integration", "BI-07 Ring Projection Backend Integration", "BI-09 View As & Pin Views Backend Integration", "BI-17 Ring Invitations & Join Backend Integration", "D-16 Files load from signed links that expire in 15 minutes", "D-18 Ring names shown when joined knowingly", "D-36 Who it's for stays the owner's alone", "D-42 An organizer is an approved company", "D-50 FULL stays unused until a later part adds levels", "BI-23 Delegated Admins Backend Integration", "GET /businesses/mine", "GET /businesses/:id", "POST /businesses/:id/leave", "POST /businesses/:id/organizer-request", "GET /views/ring/:ringId", "GET /rings/:ringId/members", "GET /rings/:ringId/colleagues", "E_BUSINESS_01", "E_BUSINESS_02", "E_BUSINESS_04", "E_BUSINESS_05", "E_BUSINESS_06"]
pending: []
created: 2026-11-30
updated: 2026-12-03
tags: [backend-integration, backend-integration/current, module/shared-rings, layer/backend]
---

# 🔌 Companies · Backend Integration

> ⚠ Affected by [[QB-24 Exhibitor QA Backend]] (2026-12-03): the QB-24 run on backend 3f453a7 saw GET /businesses/mine answer meta.ownsBusiness false while ownedBusinessId and ownedBusinessStatus are set, for a company under review, rejected or suspended. Not a QB-24 row: check whether that is the contract. For /backend

**Feature:** [[F-15 Companies]] · **Backend:** [[BD-15 Companies Backend Delivery]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

How the app calls My companies (s72) and Company detail (s73), as on backend `main` `20c596c` (pushed to both remotes on 2026-12-01; the routes since `5260b55`, the owner's unfinished business on the list's `meta` since `20c596c`; the two admin levels and the roster for a `MEMBER_MANAGER` only since `ea0648f`, the merge of [[F-16 Delegated Admins]], [[BI-23 Delegated Admins Backend Integration|BI-23]]). All routes are under `/api/v1`, signed in (`Authorization: Bearer <access token>`), open to any signed-in user. **Since backend `main` `490c16c` (2026-12-03) the setup creates businesses** ([[F-24 Exhibitor]]'s routes, called as [[BI-27 Exhibitor Backend Integration|BI-27]] says), and `GET /businesses/:id` answers the owner their own `DRAFT` with `setup`.

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| [[Screen Index#s68|s68]] Me | sees "Companies · 2" | `GET /businesses/mine?limit=1` → `meta.total`; no number at 0 |
| [[Screen Index#s72|s72]] My companies | opens, pulls to refresh, comes back from s73 or s74 | `GET /businesses/mine?limit=&skip=` |
| s72 | reads and taps *Business account* | nothing new, from `meta.ownedBusinessStatus`: `null` → the setup (s63); `ACTIVE` → s73 for `meta.ownedBusinessId`; `DRAFT` → the row reads "Finish setting up {`meta.ownedBusinessName`}" and opens the setup for `meta.ownedBusinessId` |
| s72 | sees what's waiting | `GET /rings/invitations/mine`, `GET /rings/join-requests/mine` ([[BI-17 Ring Invitations & Join Backend Integration]]); `business` is now filled for every Ring of a company |
| [[Screen Index#s73|s73]] Company detail | opens a company | `GET /businesses/:id` |
| s73 | taps the header | `GET /views/ring/:cardRingId` ([[BI-09 View As & Pin Views Backend Integration]]); hidden when `cardRingId` is null |
| s73 → [[Screen Index#s14|s14]] | taps a Ring | `GET /views/ring/:ringId` |
| s73 → [[Screen Index#s15|s15]] | taps YOUR COLLEAGUES | per Ring: `GET /rings/:ringId/members` or `GET /rings/:ringId/colleagues` (see *Flow* 3) |
| s73 | taps *Leave company* and confirms | `POST /businesses/:id/leave` |
| s73 | the owner taps *Organize events* | `POST /businesses/:id/organizer-request` |

Joining a company Ring has no call here: it is the Ring join flow of [[BI-17 Ring Invitations & Join Backend Integration]]. My title and the *company & role* switches are [[BI-04 Profiles & Pin Name Backend Integration]] and [[BI-07 Ring Projection Backend Integration]].

## Flow

1. **s72.** `GET /businesses/mine` returns the companies I am part of, A to Z. The server decides which: never group Rings into companies on the phone. Read `meta.ownedBusinessStatus`, `meta.ownedBusinessId` and `meta.ownedBusinessName` for the *Business account* row; they hold whatever page the owned business is on, and also when it is on no page because it is not `ACTIVE`. A business that is not `ACTIVE` is never in `data` or `total`. Its id is for the setup, not for s73: for a `DRAFT`, `GET /businesses/:id` answers its owner with `setup` ([[BI-27 Exhibitor Backend Integration|BI-27]]); for `PENDING_REVIEW`, `REJECTED` or `SUSPENDED` it answers 404, the owner included.
2. **s73.** One call, `GET /businesses/:id`. A 404 `E_BUSINESS_01` means I am not part of it any more: show "You're no longer part of this company", go back to s72 and refetch it.
3. **Colleagues, per Ring, from `rings[]` alone.** A Ring whose `peopleCount` is null: nothing. Otherwise the roster `GET /rings/:ringId/members` when `myBadge` is `OWNER` or that Ring's `myAdminLevel` is `MEMBER_MANAGER`; the colleagues list `GET /rings/:ringId/colleagues` when `myAdminLevel` is null. A `CONTENT_MANAGER` may **not** read the roster (403 `E_RING_05`): show the count; the colleagues list answers them only while the Ring lets members see each other, which `rings[]` does not say, and a 404 `E_RING_ACCESS_01` there means "names not shown", not an error. Never call the roster to find out.
4. **Leave.** `POST /businesses/:id/leave` → 201 with no body. Then drop the businesses list, that business, Shared with me and the views of its Rings, and go back to s72. A 404 `E_BUSINESS_01` is treated as left.
5. **Organize events** (the owner). `POST /businesses/:id/organizer-request` → 201 with no body, then refetch s73: `organizerStatus` reads `PENDING`. On 409 `E_BUSINESS_04` or `E_BUSINESS_06`, refetch and show no error.

## Shapes that matter

`GET /businesses/mine?limit=20&skip=0` (`limit` default 20, at most 50):

```json
{
  "data": [
    {
      "id": "uuid",
      "name": "Acme Studio",
      "logoFileId": "uuid | null",
      "myBadge": "OWNER | ADMIN | MEMBER",
      "peopleCount": 22,
      "joinedAt": "2026-02-12T09:00:00.000Z"
    }
  ],
  "meta": {
    "total": 2,
    "ownsBusiness": true,
    "ownedBusinessId": "uuid | null",
    "ownedBusinessStatus": "DRAFT | PENDING_REVIEW | ACTIVE | REJECTED | SUSPENDED | null",
    "ownedBusinessName": "Acme Studio | null"
  }
}
```

`GET /businesses/:id` is the row above plus:

```json
{
  "domain": "acme.co",
  "cardRingId": "uuid | null",
  "rings": [
    {
      "ringId": "uuid",
      "name": "Acme Team",
      "myExpiresAt": "2026-11-12T00:00:00.000Z",
      "peopleCount": 22,
      "myAdminLevel": "MEMBER_MANAGER | CONTENT_MANAGER | null"
    }
  ],
  "adminRights": { "level": "MEMBER_MANAGER", "ringName": "Acme Team" },
  "colleagues": { "count": 22, "alreadyInMyRings": 14 },
  "organizerStatus": "NONE | PENDING | APPROVED | DECLINED | null",
  "setup": "{ status, setupStep, website, industry, activity, about, tags, address, phone, email, poBox, socialLinks, videoUrl, fileIds, missing } | null"
}
```

- `setup` is the owner's alone, `null` for anyone else; its shape and use are [[BI-27 Exhibitor Backend Integration|BI-27]]'s. For an owner's `DRAFT` the rest of the detail is as for the owner: `myBadge` `OWNER`, `rings` the card Ring, `cardRingId`, `organizerStatus`.

- `peopleCount` (row and Ring) and `colleagues` are **null** when I may not see the people: show nothing. Where I may and there is nobody, the count is **0**, not null. One case reads null for the owner: a business with no Ring at all has no people to count, so its row's `peopleCount` is null.
- `meta.ownsBusiness` is true only when the business I own is `ACTIVE`. For an unfinished one it is false while `ownedBusinessId`, `ownedBusinessStatus` and `ownedBusinessName` are set: read the status, not the boolean, to tell "none" from "not finished". All three are null when I own none.
- `meta.ownedBusinessStatus` is the stored status. `DRAFT` is the unfinished setup. `PENDING_REVIEW`, `REJECTED` and `SUSPENDED` are sent too and are just as unlisted; what the row reads for them is not decided yet.
- One business per person since `490c16c` (the setup's 409 `E_BUSINESS_07` and a unique index); if older data holds several, `meta` names an `ACTIVE` one first, then the one created first.
- `rings[].name` is null for a Ring I was placed in or moved into: show "{Company} card". `adminRights.ringName` is null the same way.
- `rings` is `[]` for a team member in no Ring: hide RINGS IT SHARES WITH YOU.
- `adminRights` is null for a member and for the owner. `myAdminLevel` is null for a plain member and for the owner (`myBadge` says `OWNER`).
- `myAdminLevel` and `adminRights.level` are `CONTENT_MANAGER` or `MEMBER_MANAGER`; `FULL` is never sent ([[D-50 FULL stays unused until a later part adds levels|D-50]]). In words, as [[FR-16 Delegated Admins Frontend Requirements|FR-16]] has them: "Can edit what the Ring shows" and "Can also manage who's in it". `adminRights.level` is the highest I hold across the company's Rings: `MEMBER_MANAGER` over `CONTENT_MANAGER`.
- `organizerStatus` is null for admins and members; only the owner gets a value.
- `domain` is null when the business has no usable website: hide "Verified · {domain}".
- `joinedAt` is always a date: for the owner, when the business was created.
- `logoFileId` is an id, not a link: show the initial ([[D-16 Files load from signed links that expire in 15 minutes|D-16]]).

## State to keep on the client

- Businesses by viewer; a business by (viewer, id). Refetch s72 on open, on pull, after leave and when coming back from s73 or s74; s73 on open and after every write. No polling.
- On leave: drop the businesses, that business, Shared with me and its Ring views. On sign-out: everything.
- The Rings of a company arrive in order (the card Ring first): never re-sort them.

## Errors to handle

On backend `main` `5260b55` a domain error's body carries its code as **`errorCode`** (`{ statusCode, errorCode, message, error, path, timestamp }`), as [[QB-20 Companies QA Backend]] saw on every row below. Read `errorCode` when it is there and fall back to the status and the endpoint when it is not: a validation 400 and a 401 carry none. [[Frontend API Guide#Error shape]] still describes the body without the code; that section is [[S-87 Error Contract Story|Error Contract]]'s to bring up to date.

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 404 | `E_BUSINESS_01` | Not part of this company (no such company, left, removed, placed only, a block with its owner, its Rings ended: one body) | detail: "You're no longer part of this company", back to s72; leave: treat as left; organize events: the same as detail |
| 409 | `E_BUSINESS_02` | The owner cannot leave | "The owner can't leave their company" (the button is hidden for the owner) |
| 409 | `E_BUSINESS_04` | A request to organize events is already open | refetch s73, no error |
| 409 | `E_BUSINESS_06` | The company can already organize events | refetch s73, no error |
| 403 | `E_BUSINESS_05` | Part of the company, but not its owner | hide the section |
| 400 | validation | `:id` is not a uuid; `limit` over 50 | not reachable from the screens |
| 403 | `E_RING_05` | The roster (`GET /rings/:ringId/members`) asked by a `CONTENT_MANAGER`, or by an admin whose level changed since s73 loaded | not reachable when the call follows *Flow* 3; otherwise refetch s73 |
| 404 | `E_RING_ACCESS_01`, `E_RING_ACCESS_02` | A Ring's card or the company's card is not shared with me, or has ended | as in [[BI-09 View As & Pin Views Backend Integration]]; s73 refetches |

The two 409s on organize events share a status: both are answered by a refetch, so the app does not need to tell them apart.

## Rules the UI must respect

- A `null` from the server means hide: never call a roster or a colleagues list to learn a count or a role.
- Never show a Ring's colour, type, hierarchy or "who it's for" to a member: the shape has no field for them ([[D-36 Who it's for stays the owner's alone|D-36]]).
- Never infer a company from `GET /rings/shared-with-me`.
- No optimistic leave and no optimistic organizer request: wait for the 201.
- Every way out reads the same: removed, ended, blocked and deleted are one 404, or the company simply is not listed.

## Not available yet

- **Team members:** nothing puts someone on a company's team yet → [[S-59 Exhibitor Story|Exhibitor · S2]].
- **`APPROVED` and `DECLINED`** on `organizerStatus`: no route answers a request yet → [[F-44 Organizers & Events Oversight]]. Today it reads `NONE` or `PENDING`.
- **The company's card for every company member** (P9): `GET /views/ring/:cardRingId` answers only members of that Ring; anyone else gets 404 `E_RING_ACCESS_01` → [[S-15 Ring Access Engine Story]].
- **Logos as signed links** (D-16): `logoFileId` only.
- **The required work email domain** and joining by work email: not in this version ([[D-33 Work email joining waits for real emails and Companies|D-33]]).

## Checklist

- [ ] s72 lists from `GET /businesses/mine` only, and hides the count where `peopleCount` is null
- [ ] *Business account* reads `meta.ownedBusinessStatus`: the setup for `null`, s73 for `ACTIVE`, "Finish setting up {name}" for `DRAFT`
- [ ] s73 handles `rings: []`, `name: null`, `colleagues: null`, `domain: null`, `cardRingId: null`
- [ ] The roster or the colleagues list is chosen from `rings[]`, never by trying: the roster for the owner and a `MEMBER_MANAGER` only, never for a `CONTENT_MANAGER`
- [ ] Leave waits for the 201, then drops the caches listed above
- [ ] The organize-events section shows only when `organizerStatus` is not null
