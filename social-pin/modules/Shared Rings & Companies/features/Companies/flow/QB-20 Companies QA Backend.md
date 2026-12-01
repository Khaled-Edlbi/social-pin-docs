---
id: QB-20
type: qa-backend
module: shared-rings
feature: companies
status: passing
scope: feature
screens: [s68, s72, s73]
depends: ["BD-15 Companies Backend Delivery", "BI-21 Companies Backend Integration", "S-29 Companies Story"]
affects: ["S-29 Companies Story"]
related: ["FR-15 Companies Frontend Requirements", "BI-17 Ring Invitations & Join Backend Integration", "D-04 Ring settings at launch and their defaults", "D-14 Shared with me lists people, never the Ring", "D-18 Ring names shown when joined knowingly", "D-36 Who it's for stays the owner's alone", "D-42 An organizer is an approved company", "Ring Access Model", "GET /businesses/mine", "GET /businesses/:id", "POST /businesses/:id/leave", "POST /businesses/:id/organizer-request", "GET /rings/invitations/mine", "GET /rings/join-requests/mine", "E_BUSINESS_01", "E_BUSINESS_02", "E_BUSINESS_04", "E_BUSINESS_05", "E_BUSINESS_06"]
pending: []
unmet: []
created: 2026-11-30
updated: 2026-11-30
tags: [qa-backend, qa-backend/passing, module/shared-rings, layer/qa]
---

# 🧪 Companies · QA Backend

> ⚠ Affected by [[BD-15 Companies Backend Delivery]] (2026-12-01): Shipped on backend main 20c596c (local, not pushed yet): GET /businesses/mine sends meta.ownedBusinessStatus and meta.ownedBusinessName, and meta.ownedBusinessId for a business that is not ACTIVE; ownsBusiness stays true only for ACTIVE; with several owned businesses an ACTIVE one first, then the one created first. B8, B9, B14, B21 and B23 read meta and need the new fields; rows for a DRAFT owner are new. The other routes still answer 404 for a business that is not ACTIVE. For /qa: re-run on 20c596c

> ⚠ Affected by [[BD-15 Companies Backend Delivery]] (2026-12-01): FR-15 is approved with two new asks, not built yet (backend main is still 5260b55): meta.ownedBusinessStatus and meta.ownedBusinessName on GET /businesses/mine for the owner of an unfinished business (S-29 P13), and the setup refusing a second business with 409 E_BUSINESS_07 (P14, with BD-24). Rows for them when they ship. The PM confirmed the readings B14, B47, B30 and B35 pin (P13, P15); B23 (several owned businesses) changes once the setup refuses a second. BI-21 now says the error body carries errorCode and names the no-Ring null count: your flag there is answered. For /qa

**Feature:** [[F-15 Companies]] · **Verifies:** [[BD-15 Companies Backend Delivery]] against [[S-29 Companies Story]] and [[FR-15 Companies Frontend Requirements]], with the shapes, errors and rules of [[BI-21 Companies Backend Integration]] · **Verdict:** Passing on backend `main` `5260b55`, 2026-11-30: B1–B80, all as expected

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against the Backend Integration and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** the four `/businesses` routes of BI-21 and what BD-15 says they decide, across S-29 S1, S2, S5–S11, S14 and S15:
- who is part of a company and who is not (P1, P12), on the list, the detail and leave alike;
- the list, its paging and its `meta` (`total`, `ownsBusiness`, `ownedBusinessId`);
- the detail: Rings named or not and in order, counts only where the viewer may see the people, admin rights, colleagues, the domain, the card Ring, `joinedAt`;
- leave, for a member, an admin, a team member and the owner;
- the owner's request to organize events and its four states;
- the business ↔ Ring link (P2) and what it changes on the invitation and join-request rows of [[BI-17 Ring Invitations & Join Backend Integration]].

**Not covered:**
- **The business setup and the team invitation** ([[F-24 Exhibitor]]): not built. No route creates a business, makes it `ACTIVE` or puts someone on its team, so the run writes those rows directly (*How the run is made*). S13 is not checked.
- **A super admin's answer to an organizer request** ([[F-44 Organizers & Events Oversight]]): not built. `APPROVED` and `DECLINED` are written directly to check what the owner then reads (B67–B69).
- **The company's card for every company member** (P9): not built ([[S-15 Ring Access Engine Story]]). B36 checks only that `cardRingId` is sent.
- **Logos as signed links** (D-16): BD-15's `pending`. The rows check `logoFileId` is there, not a link.
- **S3's waiting section, S4 and S8's title, P11:** the invitations and join requests are QB-17's; the title is the profile's ([[BI-04 Profiles & Pin Name Backend Integration]]) and which row shows it is the client's.
- **S12** (the work email domain): not in this version (D-33).
- **"All or nothing" on leave** (P5): a failure in the middle of the transaction cannot be caused over HTTP. B52–B57 check that everything ended together when it succeeds.
- **The migration's backfill:** the run migrates an empty database, so the backfill of `rings.business_id` and `joined_at` has no rows to move. B1 checks only that the migration applies.
- **`ErrorCode` beyond these routes:** on this build the error body carries the code, as `errorCode`, so each error row checked the status, the message and the code. BI-21 still says the code is not on the body ([[S-87 Error Contract Story|Error Contract]]): flagged, see *Verdict*.
- **The readings waiting on the PM** (BD-15's `pending`): B14 and B47, B23, B35 and B30 check what was built (only `ACTIVE` businesses, the first owned business, any admin level sees the people, an allowed empty count is 0). If the PM decides otherwise, those rows change.
- **The screens:** BI-21's *Checklist* is the client's. That belongs to [[Companies QA Frontend]].

**How the run was made:** over HTTP against backend `main` `5260b55` (the merge of `shared-rings/F-15/companies-api`), 2026-11-30.
- **The build:** checked out alone, built and started on `localhost:3115`. Before the run, `pnpm typecheck` was clean and `pnpm test` gave 56 suites, 1,268 tests passing.
- **The database:** `social_pin_qa_f15` on a local PostgreSQL 17, migrated with `prisma migrate deploy` (14 migrations, `20261130120000_companies` among them, its first run on a database), not seeded, dropped after the run.
- **The people:** the fourteen of the fixture below, signed up through the OTP flow.
- **Writes to the database** (28): everything went through the API except what no route does yet, each named in its row: the businesses with `ring_id` and their card Rings' `business_id`; Cem's and Gus's team rows (and Cem's back to `ACTIVE` for B76); Dia's admin row and Jon's two for B35; *Acme Pop-up*'s and *Acme*'s end dates (B79); the website values of B40; the request states of B67–B69; the block rows of B71, B72 and B74.
- **Reads from the database** (26): the migrations table (B1), `business_id` (B2, B3), dates (B12, B17, B23), membership, admin, team and join-request rows after a leave (B51–B58, B61), and the organizer request rows (B62–B70).
- **One run:** B1–B80 ran once, in order; no row was re-run.
- **Choices where a row left it open:** B3 moved *Acme Leads* itself (made with no parent, then put under *Acme*); *Acme Leads* takes a join with a code at once; B23's second business has no card Ring; B71 wrote the block both ways.

**The fixture.** People sign up through the OTP flow. Rings are made with `POST /rings`, invitations, codes and adds with their own routes.

| Who | Is |
|---|---|
| Ola | owns **Acme Studio** (`ACTIVE`, website `https://www.Acme.co/about`) and its Rings |
| Nia | owns **Northstar** (`ACTIVE`); joined *Acme Team* by invitation |
| Lou | owns **Loop**, a `DRAFT` business |
| Ali | joined *Acme Team* by invitation, and Northstar's card Ring by invitation |
| Bea | **placed** in *Acme Team* by Ola (owner add) |
| Jon | joined *Acme Team* by invitation; **placed** in *Acme Leads* |
| Kim, Fay | joined *Acme Team* by invitation |
| Dia | joined *Acme Leads* with a code; admin `MEMBER_MANAGER` on it |
| Hal | joined *Acme Leads* by invitation, with a membership end date |
| Ivy | joined *Acme Pop-up* by invitation, before it ended |
| Cem | on Acme Studio's team (`ACTIVE`), in no Ring |
| Gus | invited to Acme Studio's team (`INVITED`), in no Ring |
| Eli | part of nothing |

| Ring of Acme Studio | Is |
|---|---|
| *Acme* | the card Ring (`Business.ringId`); members can't see each other; nobody in it |
| *Acme Team* | under *Acme*; **members can see each other**; a join with a code waits for approval; Ali, Bea, Jon, Kim, Fay, Nia |
| *Acme Leads* | under *Acme*; members can't see each other; Dia, Hal, Jon |
| *Acme Pop-up* | under *Acme*; its end date set in the past after Ivy joined |

Written directly, because no route does it: the two `ACTIVE` businesses and the `DRAFT` one, each with `ring_id` and its card Ring's `business_id`; Cem's and Gus's team rows; Dia's admin row; *Acme Pop-up*'s end date. The Rings under *Acme* are made through the API after the link exists.

## Expected behaviour

Rows run in order: later rows build on earlier ones. "Baseline" is the fixture above before any block or leave.

### The build and the link (P2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | an empty database | `prisma migrate deploy` | every migration applies, `20261130120000_companies` included; the app starts and maps the four `/businesses` routes | ✅ |
| B2 | *Acme* carries Acme Studio | Ola `POST /rings` *Acme Team* with `parentRingId` = *Acme* | 201; in the database the new Ring's `business_id` is Acme Studio | ✅ |
| B3 | a `CORPORATE` Ring of Ola's with no parent | Ola moves it under *Acme* (`PATCH /rings/:id` with `parentRingId`) | in the database its `business_id` is Acme Studio | ✅ |
| B4 | Ola's Rings | Ola `GET /rings` | no row carries `businessId` | ✅ |
| B5 | Ali invited to *Acme Team*, not yet accepted | Ali `GET /rings/invitations/mine` | the row's `business` is `{ id, name: "Acme Studio", logoFileId }`, though *Acme Team* is not the card Ring | ✅ |
| B6 | *Acme Team* has a code | Eli `POST /rings/join-codes/resolve` with it | `business` is Acme Studio | ✅ |
| B7 | *Acme Team* approves each one; Hal asked to join with a code | Hal `GET /rings/join-requests/mine` | the row's `business` is Acme Studio | ✅ |

### My companies: who is listed (S2, P1, P12)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B8 | Eli | `GET /businesses/mine` | 200 `{ data: [], meta: { total: 0, ownsBusiness: false, ownedBusinessId: null } }` | ✅ |
| B9 | Ola | `GET /businesses/mine` | one row, Acme Studio, `myBadge: OWNER`; `meta.ownsBusiness: true`, `meta.ownedBusinessId` = its id | ✅ |
| B10 | Kim | `GET /businesses/mine` | Acme Studio, `myBadge: MEMBER`; `id`, `name`, `logoFileId`, `myBadge`, `peopleCount`, `joinedAt` and nothing else on the row | ✅ |
| B11 | Bea, placed only | `GET /businesses/mine` | `data: []`, `total: 0` | ✅ |
| B12 | Cem, on the team in no Ring | `GET /businesses/mine` | Acme Studio, `MEMBER`, `peopleCount: null`; `joinedAt` is his team `joined_at` | ✅ |
| B13 | Gus, invited to the team only | `GET /businesses/mine` | `data: []` | ✅ |
| B14 | Lou, owner of a `DRAFT` business | `GET /businesses/mine` | `data: []`, `ownsBusiness: false`, `ownedBusinessId: null` | ✅ |
| B15 | Ivy, whose only Ring *Acme Pop-up* has ended | `GET /businesses/mine` | `data: []` | ✅ |
| B16 | Dia, admin of *Acme Leads* | `GET /businesses/mine` | Acme Studio, `myBadge: ADMIN` | ✅ |
| B17 | Ola's `joinedAt` | read on B9 | equals the business's `created_at` | ✅ |

### My companies: paging and meta (S1, S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B18 | Ali, in Acme Studio and Northstar | `GET /businesses/mine` | two rows, Acme Studio then Northstar; `total: 2`; `ownsBusiness: false` | ✅ |
| B19 | Ali | `GET /businesses/mine?limit=1` | one row, Acme Studio; `total: 2` | ✅ |
| B20 | Ali | `GET /businesses/mine?limit=1&skip=1` | one row, Northstar; `total: 2` | ✅ |
| B21 | Nia, owner of Northstar and a member of Acme Studio | `GET /businesses/mine?limit=1` | the one row is Acme Studio, and `meta.ownedBusinessId` is Northstar's id | ✅ |
| B22 | anyone | `GET /businesses/mine?limit=51` | 400, validation | ✅ |
| B23 | Ola also owns a second `ACTIVE` business, created later (written directly) | `GET /businesses/mine` | both listed; `ownedBusinessId` is Acme Studio, the one created first | ✅ |

### Counts: only where I may see the people (S2, S7, D-04)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B24 | baseline; Kim, a plain member of *Acme Team* | `GET /businesses/mine` | `peopleCount: 5` (Ali, Bea, Jon, Fay, Nia: not Kim, not Ola) | ✅ |
| B25 | baseline; Hal, a plain member of *Acme Leads* | `GET /businesses/mine` | `peopleCount: null` | ✅ |
| B26 | baseline; Dia, `MEMBER_MANAGER` on *Acme Leads* | `GET /businesses/mine` | `peopleCount: 2` (Hal, Jon) | ✅ |
| B27 | baseline; Ola | `GET /businesses/mine` | `peopleCount: 8`: each person once across her Rings (Jon is in two); Cem and Gus not counted | ✅ |
| B28 | baseline; Jon, in *Acme Team* and placed in *Acme Leads* | `GET /businesses/:id` | `colleagues.count: 5`; *Acme Team* `peopleCount: 5`, *Acme Leads* `peopleCount: null` | ✅ |
| B29 | Ali added Bea and Jon to a Ring of his own | Ali `GET /businesses/:id` | `colleagues: { count: 5, alreadyInMyRings: 2 }` | ✅ |
| B30 | Ola; nobody is in *Acme* | `GET /businesses/:id` | the *Acme* row has `peopleCount: 0`, not null | ✅ |

### Company detail (S5, S6, S8, S11)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B31 | Kim | `GET /businesses/:id` for Acme Studio | 200; `rings` is one row, *Acme Team*, `name: "Acme Team"`, `myAdminLevel: null`, `myExpiresAt: null`; `adminRights: null`; `organizerStatus: null`; nothing about *Acme*, *Acme Leads* or *Acme Pop-up* | ✅ |
| B32 | Jon | `GET /businesses/:id` | `rings` in order: *Acme Team* (named), then the Ring he was placed in with `name: null` | ✅ |
| B33 | Ola | `GET /businesses/:id` | `rings`: *Acme* first, then *Acme Leads*, *Acme Team*, all named; *Acme Pop-up* (ended) not listed; `myAdminLevel: null` on each; `adminRights: null`; `myBadge: OWNER` | ✅ |
| B34 | Dia | `GET /businesses/:id` | *Acme Leads* with `myAdminLevel: MEMBER_MANAGER`; `adminRights: { level: MEMBER_MANAGER, ringName: "Acme Leads" }` | ✅ |
| B35 | Jon is made `CONTENT_MANAGER` on *Acme Leads* and `MEMBER_MANAGER` on *Acme Team* (written directly) | Jon `GET /businesses/:id` | `adminRights: { level: CONTENT_MANAGER, ringName: null }` (the highest, on a Ring not named to him); *Acme Leads* `peopleCount: 2`; `myBadge: ADMIN`. The two admin rows are removed after this row | ✅ |
| B36 | Kim | `GET /businesses/:id` | `cardRingId` is *Acme*'s id | ✅ |
| B37 | Hal's invitation carried an end date | Hal `GET /businesses/:id` | the *Acme Leads* row's `myExpiresAt` is that date | ✅ |
| B38 | Cem | `GET /businesses/:id` | `rings: []`, `adminRights: null`, `colleagues: null`, `peopleCount: null`, `cardRingId` set | ✅ |
| B39 | Acme Studio's website is `https://www.Acme.co/about` | Kim `GET /businesses/:id` | `domain: "acme.co"` | ✅ |
| B40 | the website set to `acme.co/about`, then `acme`, then empty (written directly) | Kim `GET /businesses/:id` each time | `"acme.co"`, then `null`, then `null`; restored after | ✅ |
| B41 | any detail response | read its keys | no owner, status, address, contacts, files; no Ring colour, type, parent or purpose | ✅ |

### Not part of it: one 404 (S5, S10, P1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B42 | Eli | `GET /businesses/:id` for Acme Studio | 404, message as B43–B47 | ✅ |
| B43 | anyone | `GET /businesses/<a uuid that is no business>` | 404, the same body as B42 but for path and time | ✅ |
| B44 | Bea, placed only | `GET /businesses/:id` | the same 404 | ✅ |
| B45 | Gus, invited to the team only | `GET /businesses/:id` | the same 404 | ✅ |
| B46 | Ivy, whose Ring ended | `GET /businesses/:id` | the same 404 | ✅ |
| B47 | Lou | `GET /businesses/:id` for Loop, his own `DRAFT` business | the same 404 | ✅ |
| B48 | anyone | `GET /businesses/not-a-uuid` | 400, validation | ✅ |

### Leave (S9, P5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B49 | Ola | `POST /businesses/:id/leave` | 409, "The owner cannot leave their company"; she is still listed as `OWNER` | ✅ |
| B50 | Eli | `POST /businesses/:id/leave` | 404, the body of B42 | ✅ |
| B51 | Bea, placed only | `POST /businesses/:id/leave` | 404, the same; her membership of *Acme Team* is untouched | ✅ |
| B52 | Hal: a member of *Acme Leads*, a pending join request to *Acme Team* (B7), connected to Dia, and Dia in a Ring of his own | Hal `POST /businesses/:id/leave` | 201, no body | ✅ |
| B53 | after B52 | Hal `GET /businesses/mine`, `GET /businesses/:id` | not listed; 404 | ✅ |
| B54 | after B52 | Hal `GET /rings/join-requests/mine`; the database | his request to *Acme Team* is gone from his list and no longer pending; his membership of *Acme Leads* is not active | ✅ |
| B55 | after B52 | Hal `GET /connections`; Hal reads his own Ring's members | still connected to Dia; Dia still in his Ring | ✅ |
| B56 | Dia, admin of *Acme Leads* | Dia `POST /businesses/:id/leave` | 201; her membership ended and her admin row on *Acme Leads* is gone (database) | ✅ |
| B57 | Jon, in *Acme Team* knowingly and placed in *Acme Leads* | Jon `POST /businesses/:id/leave` | 201; both memberships ended, the placed one too | ✅ |
| B58 | Cem, on the team, with a pending invitation to *Acme Team* | Cem `POST /businesses/:id/leave` | 201; his team row reads `LEFT`; not listed; the invitation is still in `GET /rings/invitations/mine` | ✅ |
| B59 | after B58 | Cem accepts that invitation | he is listed again, with *Acme Team* in `rings` | ✅ |
| B60 | Hal, already gone | Hal `POST /businesses/:id/leave` again | 404, the body of B42 | ✅ |
| B61 | Gus, invited to the team only | Gus `POST /businesses/:id/leave` | 404; his team row still reads `INVITED` | ✅ |

### Organize events (S15, D-42)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B62 | no request for Acme Studio | Ola `GET /businesses/:id` | `organizerStatus: "NONE"` | ✅ |
| B63 | Kim, a member | `POST /businesses/:id/organizer-request` | 403, "Only the company’s owner may do this"; no request is written | ✅ |
| B64 | Eli | `POST /businesses/:id/organizer-request` | 404, the body of B42 | ✅ |
| B65 | Ola | `POST /businesses/:id/organizer-request` | 201, no body; then `GET /businesses/:id` reads `PENDING`; Kim's detail still reads `organizerStatus: null` | ✅ |
| B66 | a request is `PENDING` | Ola posts again | 409, "A request to organize events is already open"; still one `PENDING` row | ✅ |
| B67 | the request set to `DECLINED` (written directly) | Ola `GET /businesses/:id`, then posts again | reads `DECLINED`; the post is 201 and it reads `PENDING` again | ✅ |
| B68 | the request set to `APPROVED` (written directly) | Ola `GET /businesses/:id`, then posts again | reads `APPROVED`; the post is 409, "This company can already organize events" | ✅ |
| B69 | Northstar has an `APPROVED` row with no requester (written directly: a super admin made it an organizer) | Nia `GET /businesses/:id` for Northstar | `organizerStatus: "APPROVED"` | ✅ |
| B70 | Ola's second business (B23), with no request | Ola sends two requests for it at once | exactly one 201 and one 409 (the message of B66); one `PENDING` row | ✅ |

### When a company leaves my list without me (S10), and the account (S14)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B71 | Kim and Ali block each other (written directly) | Ali, then Kim, `GET /businesses/:id` | each is still part of Acme Studio; each one's count is one lower than before the block | ✅ |
| B72 | Fay and Ola block each other (written directly), Fay being the one who blocked | Fay `GET /businesses/mine`, `GET /businesses/:id` | not listed; the 404 of B42 | ✅ |
| B73 | after B72 | Ali `GET /businesses/:id` | Fay is no longer counted | ✅ |
| B74 | the block of B72 removed, then written the other way (Ola blocked Fay) | Fay `GET /businesses/mine` | not listed | ✅ |
| B75 | Ola removes Nia from *Acme Team*, her only Ring there | Nia `GET /businesses/mine`, `GET /businesses/:id` for Acme Studio | Acme Studio not listed; the 404 of B42; Northstar still hers | ✅ |
| B76 | Cem, on the team again (his row set back to `ACTIVE` directly) and in *Acme Team* since B59, is removed from *Acme Team* by Ola | Cem `GET /businesses/mine`, `GET /businesses/:id` | still listed; `rings: []` | ✅ |
| B77 | Ali changes his Pin name | Ali `GET /businesses/mine` | the same companies | ✅ |
| B78 | Kim deletes her account (`DELETE /users/me`) | Ola `GET /businesses/:id` | Kim is no longer counted | ✅ |
| B79 | *Acme*'s end date set in the past (written directly) | Ola `GET /businesses/:id` | `cardRingId: null`; *Acme* is not in `rings`; the company is still listed | ✅ |

### Signed out

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B80 | no token | each of the four routes | 401 | ✅ |

## State diagram

```mermaid
stateDiagram-v2
  [*] --> NotPart
  NotPart --> Part: joins one of its Rings knowingly
  NotPart --> Part: team row becomes ACTIVE
  NotPart --> NotPart: placed in a Ring by the owner
  Part --> NotPart: leaves (one step)
  Part --> NotPart: removed from the last Ring, off the team
  Part --> NotPart: its Rings ended
  Part --> NotPart: a block with the owner
  Part --> Part: loses the last Ring, still on the team
  Owner --> Owner: leave is refused (409)
```

```mermaid
stateDiagram-v2
  [*] --> NONE
  NONE --> PENDING: the owner asks (201)
  PENDING --> PENDING: asks again (409 E_BUSINESS_04)
  PENDING --> APPROVED: a super admin approves (F-44)
  PENDING --> DECLINED: a super admin declines (F-44)
  DECLINED --> PENDING: the owner asks again (201)
  APPROVED --> APPROVED: asks again (409 E_BUSINESS_06)
  NONE --> APPROVED: made an organizer directly (F-44)
```

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| no such company; never part of it; placed only; invited to the team only; its Rings ended; left; a block with its owner; a business that is not `ACTIVE` | 404 | `E_BUSINESS_01` | each other, on the detail, leave and the organizer request |
| the owner leaves | 409 | `E_BUSINESS_02` | — |
| part of the company, not its owner, asks to organize events | 403 | `E_BUSINESS_05` | — |
| a request is already open, or two arrive at once | 409 | `E_BUSINESS_04` | each other |
| the company is already approved | 409 | `E_BUSINESS_06` | — |
| `:id` is not a uuid; `limit` over 50 | 400 | validation | — |
| no token | 401 | — | every route |

## Privacy and access checks

- A person the owner placed in a company Ring reads the same 404 as someone who never heard of the company (B44, B51): nothing tells them the company exists.
- A plain member of a Ring that does not let members see each other gets `null`, never a number (B25, B28), and the response carries nothing about the Rings they are not in, not even how many there are (B31).
- A Ring is named only to the owner and to someone who joined it knowingly (B32, B35).
- A block with the owner, either way, reads as "not part of it" (B72, B74); a blocked colleague is not counted (B71).
- `organizerStatus` is `null` for everyone but the owner, whatever the request's state (B65).

## Verdict

- **Run on:** 2026-11-30 · **build:** backend `main` `5260b55` (`typecheck` clean, `pnpm test` 1,268/1,268) · **result:** **passing**, B1–B80 as expected, in one run.
- **Failing rows:** none · **story parts unmet:** none · **bugs:** none.
- **Error bodies:** every domain error carried its code as `errorCode` and the message of the row: `E_BUSINESS_01` "You are not part of this company" (one body on every 404 row but for path and time), `E_BUSINESS_02`, `E_BUSINESS_04`, `E_BUSINESS_05`, `E_BUSINESS_06`. The 400s and 401s carry no code.
- **Delivery:** matches [[BD-15 Companies Backend Delivery]] and [[BI-21 Companies Backend Integration]] on everything run, with two notes:
  - BI-21 says the code is not on the body until Error Contract ships; on this build it is, as `errorCode`. Flagged on BI-21 for `/backend`.
  - An owner whose business has **no Ring** reads `peopleCount: null` on the list (seen on B23's second business), where a Ring that is allowed and empty reads 0 (B30). BD-15 says null "when I may see none", so it is as delivered; BI-21's line on 0 does not mention the case. No row covers it; named in the same flag.
- **Not proven by the run:** B70 got one 201 and one 409 from two requests sent together, but the run cannot tell whether the 409 came from the status read or from the unique index.
- **Waiting:**
  - BD-15's `pending`: the PM's word on the readings (B14, B47, B23, B30 and B35 change if it differs), logos as signed links, and the migration on the real databases.
  - Rows for S13, the team invitation, a super admin's answer and the company's card for every member come when those are built (*Not covered*).
  - S-29 also needs [[Companies QA Frontend]] before it can be fulfilled.

## Log

- 2026-11-30 · `docs/qa/M-03-shared-rings/F-15-companies/BI-21-qb-first-run` · written (B1–B80) and run on backend `main` `5260b55`: passing, no bug, nothing unmet
- 2026-11-30 · flagged [[BI-21 Companies Backend Integration]]: QB-20 ran on backend main 5260b55 (B1-B80 passing). Two things differ from this note: the error body carries the code, as errorCode (E_BUSINESS_01, 02, 04, 05, 06 seen), where Errors to handle says it is not on the body until Error Contract ships; and an owner whose business has no Ring reads peopleCount null on the list, a case the line on 0 for an allowed empty count does not mention. For /backend
- 2026-11-30 · flagged [[BD-15 Companies Backend Delivery]]: QB-20 Companies QA Backend written and passing on backend main 5260b55 (B1-B80, one run, no bug, nothing unmet). The migration 20261130120000_companies applied cleanly on an empty database with prisma migrate deploy (its first run on a database; the backfill had no rows to move). B14, B47, B23, B30 and B35 pin the readings still waiting on the PM. For /backend
