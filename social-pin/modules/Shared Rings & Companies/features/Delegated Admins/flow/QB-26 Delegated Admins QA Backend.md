---
id: QB-26
type: qa-backend
module: shared-rings
feature: delegated-admins
status: passing
scope: feature
screens: [s15, s16, s22, s73]
depends: ["BD-16 Delegated Admins Backend Delivery", "BI-23 Delegated Admins Backend Integration", "S-31 Delegated Admins Story"]
affects: ["S-31 Delegated Admins Story"]
related: ["FR-16 Delegated Admins Frontend Requirements", "QF-11 Delegated Admins QA Frontend", "BI-06 Ring Members Backend Integration", "BI-07 Ring Projection Backend Integration", "BI-08 Rings Backend Integration", "BI-17 Ring Invitations & Join Backend Integration", "BI-21 Companies Backend Integration", "QB-20 Companies QA Backend", "D-14 Shared with me lists people, never the Ring", "D-46 Parent Ring, profile and temporary stay the owner's", "D-47 Every admin reads the joining settings, the owner the rest", "D-48 Every admin of a Ring sees its member count", "D-49 A lapsed membership suspends admin rights until it is renewed", "D-50 FULL stays unused until a later part adds levels", "S-96 Notifications Story", "Ring Access Model", "GET /rings/:ringId/admins", "POST /rings/:ringId/admins", "PATCH /rings/:ringId/admins/:userId", "DELETE /rings/:ringId/admins/:userId", "GET /rings/managed", "GET /rings/:id", "PATCH /rings/:id", "GET /rings/:ringId/members", "POST /businesses/:id/leave", "E_RING_02", "E_RING_05"]
pending: []
unmet: []
created: 2026-12-04
updated: 2026-12-04
tags: [qa-backend, qa-backend/passing, module/shared-rings, layer/qa]
---

# 🧪 Delegated Admins · QA Backend

**Feature:** [[F-16 Delegated Admins]] · **Verifies:** [[BD-16 Delegated Admins Backend Delivery]] against [[S-31 Delegated Admins Story]] and [[FR-16 Delegated Admins Frontend Requirements]], with the shapes, errors and rules of [[BI-23 Delegated Admins Backend Integration]] · **Verdict:** Passing on backend `main` `ea0648f`, 2026-12-04: B1–B79, all as expected

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against the Backend Integration and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** the backend side of S-31 S1–S8, as BD-16 and BI-23 describe it on backend `main` `ea0648f`:
- the four admin routes (list, add, change, remove): who may call them, the order of the checks, `E_RING_ADMIN_01`–`04`, validation (A1, A2, A3, A8);
- *Rings you manage*, `GET /rings/managed`, and that a managed Ring never shows on Shared with me (A5, D-14);
- the admin read of `GET /rings/:id`: `myLevel`, the three owner-only keys absent, `memberCount` for every admin ([[D-47 Every admin reads the joining settings, the owner the rest|D-47]], [[D-48 Every admin of a Ring sees its member count|D-48]]);
- `PATCH /rings/:id` by level, the whole request refused when one field is above the caller's level, the parent Ring, profile and temporary switch owner-only (A4, [[D-46 Parent Ring, profile and temporary stay the owner's|D-46]]); delete, default, copy and disposition owner-only;
- the level order of A3 on the other features' routes that ask for a level: the roster and member writes ([[BI-06 Ring Members Backend Integration|BI-06]]), join codes, invitations and join requests ([[BI-17 Ring Invitations & Join Backend Integration|BI-17]]), the projection ([[BI-07 Ring Projection Backend Integration|BI-07]]);
- rights per Ring (A9), and an admin editing a Ring past its end date (S6);
- live rights: suspended while a membership has lapsed and back at the same level on renewal ([[D-49 A lapsed membership suspends admin rights until it is renewed|D-49]]); ended, the row deleted, on every way out BD-16 lists (A6, S8);
- `FULL` stored, never given, read as `MEMBER_MANAGER` ([[D-50 FULL stays unused until a later part adds levels|D-50]]);
- signed out.

**Not covered:**
- **S9, the notification on appointment** (A7): not built, no notifications module ([[S-96 Notifications Story]]); in BD-16's `pending`. "Nothing is sent" when a level changes or rights end (A6, A7) cannot be observed over HTTP either while nothing can send.
- **Removal from a company by its owner** (S8): no route ([[BI-21 Companies Backend Integration|BI-21]]). Leaving the company is covered (B71).
- **A10, the Dashboard's organizer roles** ([[F-45 Organizer Account & Team]]): the rows check that admin rights reach no Ring beyond their own (B55); the Dashboard side is F-45's.
- **`GET /businesses/:id`'s `adminRights` and `myAdminLevel`**, `FULL` included: [[QB-20 Companies QA Backend]] (B34, B35, B88).
- **The projection's own rules** beyond what an admin's level opens: [[BI-07 Ring Projection Backend Integration|BI-07]]'s QA note. B53 and B54 check the level and the one admin limit BI-07 names.
- **The e2e suite:** BD-16's `pending` (`pnpm test:e2e` on `ea0648f`), the backend's own.
- **The screens:** BI-23's *Checklist* is the client's, in [[QF-11 Delegated Admins QA Frontend]].

**How the run was made:** over HTTP against backend `main` `ea0648f` (BD-16's merge of `ring/F-16/admin-routes`), 2026-12-04.
- **The build:** the backend's local `main` has moved on to `7b1af11`, so `ea0648f` was exported alone with `git archive`, installed from the lockfile, `prisma generate`d, built and started from that copy on `localhost:3116`. Before the run `pnpm typecheck` was clean and `pnpm test` gave 63 suites, 1,516 tests passing. `7b1af11` was not run.
- **The database:** `social_pin_qa_f16` on the local PostgreSQL 17, created fresh, 15 migrations applied with `prisma migrate deploy` (none new for F-16), not seeded, dropped after the run.
- **The people:** the fixture below, signed up through the OTP flow (sign-up, `devCode`, verify, complete registration); Rings, invitations, codes, the connection, blocks, leaving and account deletion through their own routes.
- **Writes to the database** (5): the business *Acme Studio* `ACTIVE` with *Acme* as its card Ring, and *Acme*'s `business_id` (no route makes a business `ACTIVE` on `ea0648f`; *Acme Team* and *Acme Leads* took the business from their parent through the API); B64's second lapse; B78's `FULL`, and its restore. Every other window and end date went through the API: it takes a past `expiresAt` on a membership (B60) and on a Ring (B48, B74).
- **Reads from the database:** the migrations table (B1), the admin rows, levels, memberships and Ring fields named in the rows.
- **The calls:** 388 HTTP calls in all, the sign-ups and the fixture included. The rows were driven by a curl and jq script outside the vault; no test code is kept.
- **Rows re-checked after a mistake of the run, not of the build** (each re-run once, with the same data): B27's and B43's database reads (a sort order and a type cast in the run's query; the API answers were already as expected); B36 (the first comparison took Kim, whose membership B56 had made `PLACED`; Bo is the like-for-like plain member); B54 (the first calls used the id `POST …/projection/links` returns, the library's; the projection's own link id is the one the routes take, `E_RING_PROFILE_03` otherwise, as BI-07 says); B68 (Fay's block of Ola by `userId` was refused 404 `E_BLOCK_02`, Blocks' rule for someone not known to her, so nothing ended; by her Pin name it went through), and B18's Fay half after it.

**The fixture.**

| Who | Is |
|---|---|
| Ola | owns the business **Acme Studio** (`ACTIVE`) and its Rings; owns the personal Ring *Ola Friends* |
| Noor | member of *Acme Team*; made `CONTENT_MANAGER` there (B10) |
| Sam | member of *Acme Team* and *Acme Leads*; made `MEMBER_MANAGER` on both (B11) |
| Kim | plain member of *Acme Team* |
| Hal | member of *Acme Team* with a membership window; made `CONTENT_MANAGER` (B59) |
| Bo, Cy, Lu, Fay, Gil, Max, Ivy, Jo | members of *Acme Team*, each made `CONTENT_MANAGER` there to end their rights one way each (B65–B72); Ivy also `CONTENT_MANAGER` on *Acme Leads*; all joined by invitation but Max, who asked Ola to connect and was accepted into *Acme Team* |
| Una, Vic | ask to join *Acme Team* with Ola's code (B53) |
| Wes | invited to *Acme Team*, the invitation withdrawn (B53) |
| Pat | member of *Acme Old*, its `CONTENT_MANAGER` |
| Ray | member of *Acme Pop-up*, its `CONTENT_MANAGER` |
| Ali | member of *Ola Friends* |
| Zed | owns *Zed Co*, a `CORPORATE` Ring; Noor is a member and its `CONTENT_MANAGER` (B75) |
| Eli | part of nothing |

| Ring of Ola's | Is |
|---|---|
| *Acme Team* | `CORPORATE`, under the card Ring of Acme Studio; joining by code with approval; the Ring of most rows |
| *Acme Leads* | `CORPORATE`, under the card Ring; Sam, Ivy |
| *Acme Old* | `CORPORATE`; deleted in B73 |
| *Acme Pop-up* | `CORPORATE`; merged into *Acme Team* in B74 |
| *Acme Empty* | `CORPORATE`, nobody in it |
| *Ola Friends* | `PERSONAL`; Ali |

## Expected behaviour

Rows run in order: later rows build on earlier ones, except those that need a state made later: B17 runs with B61 and B62, B16 after B66, B18 after B69, B19 after B72, B9 after B73. "The three owner-only keys" are `purpose`, `membersCanSeeEachOther`, `membersCanSaveAttachments`. A domain error carries its code as `errorCode`; a validation 400 and a 401 carry none.

### The build

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | an empty database | `prisma migrate deploy`; start the app | every migration applies (15), none new for F-16; the app maps `GET` / `POST /rings/:ringId/admins`, `PATCH` / `DELETE /rings/:ringId/admins/:userId`, `GET /rings/managed` | ✅ |

### The admins of a Ring (S1, S2, A8)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B2 | *Acme Team* has no admin | Ola `GET /rings/:ringId/admins` | 200 `{ data: [], meta: { total: 0 } }`; the owner is never a row | ✅ |
| B3 | after B10, B11 | Ola `GET /rings/:ringId/admins` | Noor and Sam, A to Z by `displayName`; each row exactly `userId`, `displayName`, `pinName`, `avatarUrl`, `level`, `createdAt`; levels `CONTENT_MANAGER`, `MEMBER_MANAGER`; `total: 2` | ✅ |
| B4 | after B10, B11 | Ola `?limit=1`, then `?limit=1&skip=1` | one row each, Noor then Sam; `total: 2` both times | ✅ |
| B5 | anyone | Ola `?limit=51` | 400, validation | ✅ |
| B6 | *Ola Friends*, a personal Ring | Ola `GET /rings/:ringId/admins` | 200 `{ data: [], meta: { total: 0 } }` | ✅ |
| B7 | after B10 | Noor (an admin) `GET /rings/:ringId/admins` on *Acme Team* | 403 `E_RING_05` | ✅ |
| B8 | baseline | Kim (a member), then Eli (a stranger) `GET /rings/:ringId/admins` | 403 `E_RING_05` both | ✅ |
| B9 | a uuid that is no Ring; *Acme Old* after B73 | Ola `GET /rings/:ringId/admins` | 404 `E_RING_02` both | ✅ |

### Add an admin (S2, A1, A2, A3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B10 | Noor, a current member of *Acme Team* | Ola `POST /rings/:ringId/admins { userId: Noor, level: CONTENT_MANAGER }` | 201, one admin object as B3, `level: CONTENT_MANAGER` | ✅ |
| B11 | Sam, a member of both | Ola `POST` Sam `MEMBER_MANAGER` on *Acme Team*, then on *Acme Leads* | 201 each | ✅ |
| B12 | after B10 | Ola `POST` Noor again, any level | 409 `E_RING_ADMIN_04`; Noor's level unchanged | ✅ |
| B13 | *Ola Friends*, personal | Ola `POST { userId: Ali, level: CONTENT_MANAGER }` | 400 `E_RING_ADMIN_01` | ✅ |
| B14 | Eli, not a member | Ola `POST` Eli on *Acme Team* | 400 `E_RING_ADMIN_02` | ✅ |
| B15 | Ola herself | Ola `POST` Ola | 400 `E_RING_ADMIN_02`, the body of B14 but for path and time | ✅ |
| B16 | a member who left; a member Ola removed (Bo after B65, Cy after B66) | Ola `POST` each | 400 `E_RING_ADMIN_02`, the same body | ✅ |
| B17 | a member whose window has ended, one whose window has not started (Hal, B60, B62) | Ola `POST` each | 400 `E_RING_ADMIN_02`, the same body | ✅ |
| B18 | a member with a block with Ola, either way (Fay, Gil after B68, B69) | Ola `POST` each | 400 `E_RING_ADMIN_02`, the same body | ✅ |
| B19 | a deleted user (Jo after B72); a uuid that is no user | Ola `POST` each | 400 `E_RING_ADMIN_02`, the same body | ✅ |
| B20 | Kim, a member | Ola `POST` with `level: FULL`; `level: OWNER`; `userId: "x"`; an unknown field | 400 each, validation, no `errorCode`; no row written | ✅ |
| B21 | the order owner → company Ring → member → already an admin | Noor `POST` Kim on *Acme Team*; Ola `POST` Eli on *Ola Friends*; Ola `POST` Noor on *Acme Team* | 403 `E_RING_05` (not the owner first); 400 `E_RING_ADMIN_01` (not a company Ring before not a member); 409 `E_RING_ADMIN_04` | ✅ |
| B22 | right after B10 | Noor `GET /rings/:id` on *Acme Team* | 200, `myLevel: CONTENT_MANAGER` | ✅ |

### Change a level (S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B23 | Noor `CONTENT_MANAGER` | Ola `PATCH /rings/:ringId/admins/:Noor { level: MEMBER_MANAGER }`; Noor `GET /rings/:id`, `GET /rings/:ringId/members` | 200, the admin with `level: MEMBER_MANAGER`; Noor's next read `myLevel: MEMBER_MANAGER`; the roster 200 | ✅ |
| B24 | after B23 | Ola sets Noor back to `CONTENT_MANAGER`; Noor `GET /rings/:ringId/members` | 200; the roster now 403 `E_RING_05` | ✅ |
| B25 | Kim is no admin | Ola `PATCH` Kim | 404 `E_RING_ADMIN_03` | ✅ |
| B26 | Noor an admin | Ola `PATCH` Noor `{ level: FULL }` | 400, validation; level unchanged | ✅ |
| B27 | Sam `MEMBER_MANAGER` | Sam `PATCH` Noor; Sam `PATCH` himself `{ level: CONTENT_MANAGER }` | 403 `E_RING_05` both; nothing changed | ✅ |

### Remove an admin (S4)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B28 | Kim made `CONTENT_MANAGER` for this row | Ola `DELETE /rings/:ringId/admins/:Kim` | 204, no body | ✅ |
| B29 | after B28 | Ola reads the roster and the admins; Kim `GET /rings/:id`, `PATCH /rings/:id { name }`, `GET /rings/managed` | Kim still an `ACTIVE` member, not in the admins; 404 `E_RING_02`; 403 `E_RING_05`; not listed | ✅ |
| B30 | after B28 | Ola `DELETE` Kim again | 404 `E_RING_ADMIN_03` | ✅ |
| B31 | Noor an admin | Sam `DELETE` Noor | 403 `E_RING_05`; Noor still an admin | ✅ |

### Rings you manage (S5, A5, D-14)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B32 | Eli | `GET /rings/managed` | 200 `{ data: [], meta: { total: 0 } }` | ✅ |
| B33 | Ola, who owns Rings and administers none | `GET /rings/managed` | `data: []`, `total: 0`: her own Rings are not listed | ✅ |
| B34 | Noor after B10 | `GET /rings/managed` | one row, *Acme Team*: exactly `id`, `name`, `colorHex`, `style`, `ownerDisplayName` ("Ola …"), `myLevel: CONTENT_MANAGER` | ✅ |
| B35 | Sam, admin of two | `GET /rings/managed`; `?limit=1`; `?limit=1&skip=1`; `?limit=51` | *Acme Leads* then *Acme Team*, `total: 2`, `myLevel: MEMBER_MANAGER`; one row each, in that order, `total: 2`; 400, validation | ✅ |
| B36 | Noor, admin and member of *Acme Team*; Bo, a plain member who also joined by invitation | each `GET /rings/shared-with-me` | no row is the Ring: Ola is a person row ([[D-14 Shared with me lists people, never the Ring|D-14]]), with the Ring she is shared in as its `ringId` and `ringName` (D-18); Noor's row equals Bo's but for each one's own card Ring: nothing says she manages it | ✅ |

### Reading a Ring as its admin (S6, D-47, D-48)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B37 | Ola | `GET /rings/:id` on *Acme Team* | 200, every field of BI-23's owner shape, the three owner-only keys included; `memberCount` the live count; `myLevel: OWNER` | ✅ |
| B38 | Noor, `CONTENT_MANAGER` | `GET /rings/:id` | 200; **no key** for the three owner-only settings (absent, not `null`); `joinPolicy`, `requireApproval`, `membersCanInvite`, `parentRingId`, `profileId`, `isTemporary` present; `memberCount` equals B37's; `myLevel: CONTENT_MANAGER` | ✅ |
| B39 | Sam, `MEMBER_MANAGER` | `GET /rings/:id` | as B38, `myLevel: MEMBER_MANAGER` | ✅ |
| B40 | Ola, *Acme Empty* | `GET /rings/:id` | `memberCount: 0`, not `null` | ✅ |
| B41 | Kim (a member), Eli, a uuid that is no Ring | `GET /rings/:id` | 404 `E_RING_02`, one body for the three but for path and time | ✅ |

### Saving a Ring by level (S6, S7, A4, D-46)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B42 | Noor, `CONTENT_MANAGER` | `PATCH /rings/:id { name, colorHex, style, startsAt, expiresAt }` | 200, saved; the answer has no `memberCount`, no `myLevel`, no owner-only key | ✅ |
| B43 | Noor | `PATCH` `{ joinPolicy }`, then `{ requireApproval }`, then `{ membersCanInvite }`, each alone | 403 `E_RING_05` each; nothing saved | ✅ |
| B44 | Sam, `MEMBER_MANAGER` | `PATCH { joinPolicy, requireApproval, membersCanInvite }` | 200, saved; the answer cut as B42 | ✅ |
| B45 | Sam | `PATCH` each alone: `purpose`, `membersCanSeeEachOther`, `membersCanSaveAttachments`, `parentRingId`, `profileId`, `isTemporary` | 403 `E_RING_05` each; nothing saved | ✅ |
| B46 | the whole request is refused, whatever the value | Noor `PATCH { name: "New", joinPolicy: <its current value> }`; Sam `PATCH { name: "New", purpose: null }`; Sam `PATCH { isTemporary: false }` on a Ring that is not temporary | 403 `E_RING_05` each; the name unchanged | ✅ |
| B47 | Ola | `PATCH` all of B42–B45's fields | 200; the answer carries the three owner-only keys | ✅ |
| B48 | *Acme Team*'s `expiresAt` set in the past by Ola (`PATCH /rings/:id`, 200), restored after | Noor `PATCH { name }` | 200, saved: the Ring's end date is not read | ✅ |
| B49 | Noor, then Sam | `DELETE /rings/:id`; `POST /rings/:id/default`; `POST /rings/:id/copy`; `POST /rings/:id/disposition` | 404 `E_RING_02` each; the Ring unchanged | ✅ |

### The level on the other features' routes (S6, A3, A4, A9)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B50 | Noor, `CONTENT_MANAGER` | `GET /rings/:ringId/members`; `POST /rings/:ringId/members`; `PATCH` and `DELETE /rings/:ringId/members/:Kim`; `POST …/members/:Kim/reassign` | 403 `E_RING_05` each; nothing changed | ✅ |
| B51 | Sam, `MEMBER_MANAGER` | `GET /rings/:ringId/members`; `PATCH /rings/:ringId/members/:Kim` with a new window, then back | 200 each, as for the owner (BI-06) | ✅ |
| B52 | Noor | join codes: `GET`, `POST /rings/:ringId/join-codes`, `POST …/join-codes/:codeId/turn-off`; invitations: `GET`, `POST …/invitations/:id/withdraw`; join requests: `GET`, `POST …/join-requests/:id/approve`, `…/decline` | 403 `E_RING_05` each | ✅ |
| B53 | Sam | the same calls as B52, on a code, an invitation and two join requests made for the row | each answers as for the owner (BI-17): a code made and turned off, the invitation withdrawn, one request approved, one declined | ✅ |
| B54 | Ola's website link, shown on *Acme Team*; Noor, then Sam | `GET /rings/:ringId/projection`; `PATCH …/projection/links/:linkId { isVisible }` (the projection's link id), and back; the same with `{ label }`; Noor `PATCH /rings/:ringId/projection { showRole }` | 200; 200; 403 `E_RING_05`, the label unchanged (an admin can't edit the owner's library, BI-07); 200 | ✅ |
| B55 | Noor, admin of *Acme Team* only | `GET /rings/:id` on *Acme Leads*; `PATCH /rings/:id { name }` on it; `GET /rings/:ringId/admins` on it | 404 `E_RING_02`; 403 `E_RING_05`; 403 `E_RING_05`: rights are per Ring (A9) | ✅ |
| B56 | Sam, `MEMBER_MANAGER` on both | `POST /rings/:Acme Team/members/:Kim/reassign { toRingId: Acme Leads }`; then back | 201 each, as for the owner (BI-06) | ✅ |
| B57 | Sam, no admin of *Ola Friends* | reassign Kim from *Acme Team* to *Ola Friends* | refused, Kim not moved; the run records the status and code (BD-16: both Rings administrable by the caller) | ✅ |
| B58 | Noor, `CONTENT_MANAGER` | `GET /rings/:id` | `memberCount` present though the roster is closed to her (B50, D-48) | ✅ |

### A lapsed membership suspends the rights (A6, D-49)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B59 | Hal, a live member with a window | Ola `POST` Hal `CONTENT_MANAGER` | 201 | ✅ |
| B60 | Ola ends Hal's window an hour ago (`PATCH /rings/:ringId/members/:Hal { expiresAt }`, 200) | Hal `GET /rings/:id`, `PATCH /rings/:id { name }`, `GET /rings/managed`; Ola `GET /rings/:ringId/admins`; the database | 404 `E_RING_02`; 403 `E_RING_05`; not listed; Hal not a row; his `ring_admins` row is kept, level `CONTENT_MANAGER` | ✅ |
| B61 | Hal lapsed | Ola `POST` Hal; Ola `PATCH` Hal | 400 `E_RING_ADMIN_02`; 404 `E_RING_ADMIN_03` | ✅ |
| B62 | Ola moves Hal's window to start tomorrow and end in 30 days (the same route, 200) | the calls of B60 | the same answers: a window not started suspends too | ✅ |
| B63 | Ola renews Hal's window, live from now (`startsAt: null`, the same route, 200) | Hal `GET /rings/:id`, `GET /rings/managed`; Ola `GET /rings/:ringId/admins` | 200 `myLevel: CONTENT_MANAGER` (the same level); listed; Hal a row again | ✅ |
| B64 | Hal lapsed again (written directly) | Ola `DELETE` Hal; then renews his window; Hal `GET /rings/:id` | 204; the row gone; 404 `E_RING_02`: he is a member, no admin | ✅ |

### Rights ended: the row deleted in the same step (A6, S8)

Each row: the person was a `CONTENT_MANAGER` of the Ring before. "Ended" means: their `ring_admins` row is gone (database), the Ring is not on their `GET /rings/managed`, they are not on Ola's `GET /rings/:ringId/admins`, and their `PATCH /rings/:id` answers 403 `E_RING_05` (or 404 `E_RING_02` when the Ring is gone).

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B65 | Bo | Bo `POST /rings/:ringId/leave` | ended | ✅ |
| B66 | Cy | Ola `DELETE /rings/:ringId/members/:Cy` | ended | ✅ |
| B67 | Lu | Ola reassigns Lu from *Acme Team* to *Acme Leads* | ended on *Acme Team*; no admin row on *Acme Leads* | ✅ |
| B68 | Fay | Fay blocks Ola (`POST /blocks` with her Pin name) | ended; her membership `REMOVED` | ✅ |
| B69 | Gil | Ola blocks Gil (`POST /blocks` with his `userId`) | ended | ✅ |
| B70 | Max | Ola removes Max from her contacts (`DELETE /connections/:userId`) | ended | ✅ |
| B71 | Ivy, admin of *Acme Team* and *Acme Leads* | Ivy `POST /businesses/:id/leave` for Acme Studio | ended on both Rings, in the same request | ✅ |
| B72 | Jo | Jo `DELETE /users/me` | ended; Jo is not on Ola's admins list | ✅ |
| B73 | Pat, admin of *Acme Old* | Ola `DELETE /rings/:id` on *Acme Old* | Pat's row gone; *Acme Old* not on his `GET /rings/managed` | ✅ |
| B74 | Ray, admin of *Acme Pop-up*, a temporary Ring Ola ends a minute ago (`PATCH /rings/:id`) | Ola merges it into *Acme Team* (`POST /rings/:id/disposition { MERGE }`) | Ray's row on *Acme Pop-up* gone; Ray a member of *Acme Team*, no admin row there | ✅ |
| B75 | Noor, admin of Zed's *Zed Co* | Zed `DELETE /users/me` | *Zed Co* not on Noor's `GET /rings/managed`; her `GET /rings/:id` on it 404 `E_RING_02` | ✅ |
| B76 | Bo after B65 | Bo joins *Acme Team* again with a code (approved by Ola) | a member, no admin: `GET /rings/:id` 404 `E_RING_02`, not on `GET /rings/managed` | ✅ |

### `FULL`, stored and never given (D-50)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B77 | no route gives `FULL` | B20, B26 | 400, validation (already rows) | ✅ |
| B78 | Sam's row on *Acme Leads* set to `FULL` (written directly), restored after | Sam `GET /rings/:id`, `GET /rings/managed`; Ola `GET /rings/:ringId/admins`; Sam `PATCH { joinPolicy }`, `GET /rings/:ringId/members`, `PATCH { purpose }` | `myLevel: MEMBER_MANAGER`; `myLevel: MEMBER_MANAGER`; `level: MEMBER_MANAGER`; 200; 200; 403 `E_RING_05`: `FULL` acts and reads as `MEMBER_MANAGER`, never above it | ✅ |

### Signed out

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B79 | no token | each of the five new routes | 401, no `errorCode` | ✅ |

## State diagram

The admin rights of one person on one Ring:

```mermaid
stateDiagram-v2
  [*] --> Member
  Member --> Active: the owner adds them (POST, company Ring, live member)
  Active --> Active: the owner changes the level (PATCH), next request
  Active --> Suspended: the membership window ends or has not started
  Suspended --> Active: the window is live again, same level
  Active --> Member: the owner removes them (DELETE), membership stays
  Suspended --> Member: the owner removes them (DELETE)
  Active --> [*]: leaves, removed, reassigned out, a block either way, out of the owner's contacts, leaves the company, Ring deleted or merged, either account deleted
  Suspended --> [*]: the same
```

The checks on `POST /rings/:ringId/admins`, in order:

```mermaid
flowchart LR
  A[caller] -->|not the owner| E5[403 E_RING_05]
  A -->|owner| B{CORPORATE?}
  B -->|no| E1[400 E_RING_ADMIN_01]
  B -->|yes| C{live member, not the owner?}
  C -->|no| E2[400 E_RING_ADMIN_02]
  C -->|yes| D{already an admin?}
  D -->|yes| E4[409 E_RING_ADMIN_04]
  D -->|no| OK[201]
```

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| the admin routes, anyone but the owner (an admin, a member, a stranger) | 403 | `E_RING_05` | each other |
| `PATCH /rings/:id`, one field above my level, whatever its value; a member write, join code, invitation or join request below `MEMBER_MANAGER`; my rights ended or suspended | 403 | `E_RING_05` | each other |
| `GET /rings/:id` for a plain member, a suspended admin, a stranger, a uuid that is no Ring; delete, default, copy, disposition by an admin; the Ring gone | 404 | `E_RING_02` | each other |
| add on a Ring that is not `CORPORATE` | 400 | `E_RING_ADMIN_01` | — |
| add someone who is not a live member (left, removed, window ended or not started, a block, deleted or unknown user) or the owner | 400 | `E_RING_ADMIN_02` | each other |
| change or remove someone who is not an admin (any more), or is suspended (change only) | 404 | `E_RING_ADMIN_03` | each other |
| add someone already an admin | 409 | `E_RING_ADMIN_04` | — |
| `userId` not a uuid, `level` not one of the two (`FULL`, `OWNER`), an unknown field, `limit` over 50 | 400 | validation | — |
| no token | 401 | — | every route |

## Privacy and access checks

- A plain member, a suspended admin, a stranger and a uuid that is no Ring read the same 404 `E_RING_02` on `GET /rings/:id` (B41, B60): nothing tells a lapsed admin the Ring still holds their row.
- An admin never receives the three owner-only keys, on `GET /rings/:id` or in `PATCH`'s answer (B38, B42, B44); the keys are absent, not `null`.
- `E_RING_ADMIN_02` is one body for every reason (B14–B19): the owner is not told whether the person left, was blocked or deleted their account.
- A `CONTENT_MANAGER` reads the member count, never the names (B50, B58).
- A Ring I manage never shows on Shared with me (B36), and admin rights on one Ring open nothing on another (B55).
- As delivered: the admin routes answer 403 `E_RING_05` to a stranger holding a Ring's id, where a uuid that is no Ring answers 404 `E_RING_02` (B8, B9). BD-16 says so; the run records it, not as a failure.

## Verdict

- **Run on:** 2026-12-04 · **build:** backend `main` `ea0648f` (exported alone; `typecheck` clean, `pnpm test` 63 suites, 1,516/1,516, `nest build` clean) on a fresh scratch PostgreSQL 17 database (15 migrations, not seeded, dropped after) · **result:** **passing**, B1–B79 as expected, in one run (five rows re-checked after a mistake of the run, *How the run was made*).
- **Failing rows:** none · **story parts unmet:** none · **bugs:** none.
- **Error bodies:** every domain error carried its code as `errorCode`: `E_RING_ADMIN_01`–`04`, `E_RING_05` ("You are not permitted to administer this ring"), `E_RING_02` ("Ring not found", one body for a member, a stranger, a suspended admin and a uuid that is no Ring, B41, B60). `E_RING_ADMIN_02` read "This person cannot be made an admin of this ring" for every reason (B14–B19). The 400s and 401s carry no code.
- **Delivery:** matches [[BD-16 Delegated Admins Backend Delivery]] and [[BI-23 Delegated Admins Backend Integration]] on everything run. Seen on the way, as delivered, no row of this note's failing:
  - the admin routes tell a stranger holding a Ring's id that it exists (403 `E_RING_05`, against 404 `E_RING_02` for a uuid that is no Ring, B8, B9), as BD-16 says;
  - `displayName` is `null` on the admins list for a member who is not the owner's connection, the same as on the roster (BI-23 allows `null`); the Pin name is always there;
  - `PATCH /rings/:id` takes `type` and drops it: an admin's `{ type: PERSONAL }` answers 200 and the Ring stays `CORPORATE`. Nothing an admin can change; it is BI-08's field, not a row here.
- **Not the newest `main`:** the backend's local `main` is `7b1af11`; it was not run.
- **Waiting:** BD-16's `pending` (S9's notification, [[S-96 Notifications Story]]; the e2e suite). S-31 also needs [[QF-11 Delegated Admins QA Frontend]] (draft) passing before it can be fulfilled.

## Log

- 2026-12-04 · `docs/qa/M-03-shared-rings/F-16-delegated-admins/BD-16-qb-draft` · written from S-31 S1–S8, [[BD-16 Delegated Admins Backend Delivery]] and [[BI-23 Delegated Admins Backend Integration]] on `ea0648f`: B1–B79, every row ⬜, `draft`; not run
- 2026-12-04 · `docs/qa/M-03-shared-rings/F-16-delegated-admins/QB-26-qb-draft` · run on backend `main` `ea0648f` (exported alone, a fresh scratch database, `pnpm test` 63 suites / 1,516 tests): B1–B79 **passing**, no bug, nothing unmet; `draft` → `passing`. Rows B36, B48, B54, B60, B62–B64, B68, B74 sharpened to how the run made their state
