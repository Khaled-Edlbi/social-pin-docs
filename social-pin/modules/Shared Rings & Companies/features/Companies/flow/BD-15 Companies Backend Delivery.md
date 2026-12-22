---
id: BD-15
type: backend-delivery
module: shared-rings
feature: companies
status: done
scope: feature
deployedTo: []
screens: [s68, s72, s73]
depends: ["FR-15 Companies Frontend Requirements", "S-29 Companies Story"]
affects: ["BI-21 Companies Backend Integration", "BD-17 Ring Invitations & Join Backend Delivery", "BD-08 Ring Access Engine Backend Delivery", "BD-11 Rings Backend Delivery"]
related: ["D-04 Ring settings at launch and their defaults", "D-14 Shared with me lists people, never the Ring", "D-16 Files load from signed links that expire in 15 minutes", "D-18 Ring names shown when joined knowingly", "D-33 Work email joining waits for real emails and Companies", "D-36 Who it's for stays the owner's alone", "D-39 The company domain and the title switch show in the MVP", "D-42 An organizer is an approved company", "D-50 FULL stays unused until a later part adds levels", "F-16 Delegated Admins", "BD-16 Delegated Admins Backend Delivery", "F-24 Exhibitor", "F-44 Organizers & Events Oversight", "F-45 Organizer Account & Team", "Ring Access Model", "GET /businesses/mine", "GET /businesses/:id", "POST /businesses/:id/leave", "POST /businesses/:id/organizer-request", "E_BUSINESS_01", "E_BUSINESS_02", "E_BUSINESS_04", "E_BUSINESS_05", "E_BUSINESS_06"]
pending: ["[[FR-15 Companies Frontend Requirements]]: logos as signed links on the business routes (D-16): only logoFileId is sent today", "@khaled: the migration 20261130120000_companies has run only on QB-20's disposable database: apply it to the real ones (pnpm prisma:deploy), where its backfill has rows to move; pnpm test:e2e was not run"]
created: 2026-10-18
updated: 2026-12-03
tags: [backend-delivery, backend-delivery/done, module/shared-rings, layer/backend]
---

# ✅ Companies · Backend Delivery

> ⚠ Affected by [[S-29 Companies Story]] (2026-12-22): S15 and backend item 10: the built organizer request (POST /businesses/:id/organizer-request, organizerStatus) is the old model, replaced by the licence request of D-78 that F-62 specifies. For /backend

> ⚠ Affected by [[QB-20 Companies QA Backend]] (2026-12-01): QB-20 re-run on backend main ea0648f: B1-B88 passing in one run, no bug, nothing unmet. B35 reads adminRights { level: MEMBER_MANAGER, ringName: Acme Team } and each Ring's level; B88 a stored FULL reads as MEMBER_MANAGER and is never sent. Not covered here: the roster for a CONTENT_MANAGER and suspended admin rights (BI-23's QA). Backend local main is now 01de38d, not run. For /backend

> ⚠ Affected by [[QB-20 Companies QA Backend]] (2026-12-01): QB-20 re-run on backend commit 20c596c: B1-B87 passing in one run (B8, B9, B14, B21 with the new meta fields, B81-B87 new), no bug, nothing unmet; the owner's unfinished business reads as BI-21 says. The run exported 20c596c because the backend's main had moved to a186503 (events read API), which was not run. Not covered: GET /businesses/:id for an owner whose business is PENDING_REVIEW, REJECTED or SUSPENDED. For /backend

**Feature:** [[F-15 Companies]] · **Status:** Done · **Integration guide:** [[BI-21 Companies Backend Integration]] · **Requirements:** [[FR-15 Companies Frontend Requirements]] · **QA:** [[QB-20 Companies QA Backend]]

What the backend shipped for [[S-29 Companies Story]] S1, S2, S5–S11 and S15 and how it works, as on backend `main` `20c596c` (pushed to both remotes on 2026-12-01, with `main` at `ea0648f`): `5260b55` (the merge of `shared-rings/F-15/companies-api`: `63a8935` the business ↔ Ring link and the migration, `a095576` the API), then `20c596c` (the merge of `shared-rings/F-15/owned-business-status` @ `c6b111a`: the owner's unfinished business on the list's `meta`, S-29 P13). The admin levels on `GET /businesses/:id` and who reads a Ring's roster are as on `ea0648f`, where the merge of [[F-16 Delegated Admins]] ([[BD-16 Delegated Admins Backend Delivery|BD-16]]) changed them. What S-29 asks that is not there is in *Gaps* and in `pending`. Since backend `main` `490c16c` (2026-12-03) [[F-24 Exhibitor]]'s setup creates businesses ([[BD-24 Exhibitor Backend Delivery|BD-24]]) and `GET /businesses/:id` answers the owner their own `DRAFT` with `setup`: below where it touches this note's routes.

## Endpoints, tables and code

**Endpoints** (all signed in, `/api/v1`, open to any authenticated user; `mine` is declared before `:id`)

| Endpoint | Who | Answers | Story |
|---|---|---|---|
| `GET /businesses/mine?limit=&skip=` | anyone | 200 `{ data, meta: { total, ownsBusiness, ownedBusinessId, ownedBusinessStatus, ownedBusinessName } }`; the companies I am part of, A to Z; `limit` default 20, at most 50 | S1, S2 |
| `GET /businesses/:id` | someone who is part of the company; the owner of a `DRAFT` (since `490c16c`) | 200, the detail, with `setup` for the owner; 404 `E_BUSINESS_01` | S5–S8, S11, S15; S-59 S1 |
| `POST /businesses/:id/leave` | a member, an admin, a team member | 201, no body; 404 `E_BUSINESS_01`; 409 `E_BUSINESS_02` for the owner | S9 |
| `POST /businesses/:id/organizer-request` | the owner | 201, no body; 404 `E_BUSINESS_01`; 403 `E_BUSINESS_05`; 409 `E_BUSINESS_04`; 409 `E_BUSINESS_06` | S15 |

**Error codes** (`src/common/enums/error-code.enum.ts`)

| Code | Status | Meaning |
|---|---|---|
| `E_BUSINESS_01` | 404 | Not part of this company: one body for no such company, one I left or was removed from, one whose Rings I was only placed in, a block either way with its owner, and a company whose Rings have all ended |
| `E_BUSINESS_02` | 409 | The owner cannot leave their company |
| `E_BUSINESS_04` | 409 | A request to organize events is already open (also when two arrive at once) |
| `E_BUSINESS_05` | 403 | Part of the company, but not its owner |
| `E_BUSINESS_06` | 409 | The company can already organize events: nothing to ask for |

`E_BUSINESS_01`, `_02`, `_04` and `_05` are the names FR-15 proposed, kept. `E_BUSINESS_06` is new. `E_BUSINESS_03` is held by a comment for "not the company's domain" (S12, [[D-33 Work email joining waits for real emails and Companies|D-33]]) and is not defined.

**Tables / models:** `Business`, `BusinessMember`, `BusinessTag`, `BusinessFile` (as before), and from migration `20261130120000_companies` (additive only):

- `rings.business_id` (`Ring.businessId`, nullable, indexed): every company Ring carries its business (P2). `businesses.ring_id` still names the company's **card Ring**. Backfilled from each card Ring down `parent_ring_id`.
- `business_members.joined_at` (when a team member accepted; backfilled from `created_at` for `ACTIVE` rows) and the value `LEFT` on `BUSINESS_MEMBER_STATUS`.
- `business_organizer_requests` (`BusinessOrganizerRequest`): `business_id`, `requested_by`, `status` (`BUSINESS_ORGANIZER_REQUEST_STATUS`: `PENDING`, `APPROVED`, `DECLINED`), `decided_by`, `decided_at`; a partial unique index allows one `PENDING` row per business.

**Code:** `src/modules/business/` (controller, service, `MyBusinessEntity`, `BusinessDetailEntity`), the company decisions in `src/modules/ring-access/ring-access.service.ts`, `RingService` (copies `businessId`), `RingMemberService.leaveCompanyRings`, `RingJoinRequestService.cancelMineForBusiness`, `src/prisma/validators/business.validator.ts`.

## How it works

**Every decision is `RingAccessService`'s** ([[Ring Access Model]]): who is part of a company (`companyMemberFilter`), which of its Rings a viewer sees and whether by name (`resolveCompanyStandings`), and whether a count of people may leave the server (`resolveCompanyColleagues`). `BusinessService` pages, shapes and writes; the list, the detail and leave share the one filter, so they cannot disagree.

**Who is part of a company** (P1, P12). A person is part of a company when they own it; or they have a live membership, made knowingly (any `RingMember.origin` but `PLACED`), in a live Ring that carries the business; or they have an `ACTIVE` `BusinessMember` row (the team), even in none of its Rings. An `INVITED` team row is not yet a place. A Ring the owner placed someone in never makes a company theirs. A block with the company's owner, either way, removes the company, the team included. Administering one of its Rings does not by itself make someone part of it.

**The business ↔ Ring link** (P2). `RingService` copies `businessId` from the parent when a Ring is made or moved under a company Ring. The link is internal: it is not on `GET /rings`. Because every company Ring now resolves to its business, `business` on `GET /rings/invitations/mine`, `GET /rings/join-requests/mine` and the join-code review ([[BI-17 Ring Invitations & Join Backend Integration]]) is filled for every Ring of a company, not only its card Ring.

**`GET /businesses/mine`.** Each row: `id`, `name`, `logoFileId`, `myBadge` (`OWNER`; `ADMIN` when I administer one of its Rings I am in; else `MEMBER`), `peopleCount` and `joinedAt`. `meta.total` counts the same filter as the list. The business I own is asked on its own (`RingAccessService.resolveOwnedBusiness`), so `meta` holds whatever page it is on, and also when it is on no page because it is not `ACTIVE` (P13):

- `ownedBusinessId`: the business I own, whatever its status; null when I own none that is not deleted.
- `ownedBusinessStatus`: its stored status (`DRAFT`, `PENDING_REVIEW`, `ACTIVE`, `REJECTED`, `SUSPENDED`), or null.
- `ownedBusinessName`: its name, or null.
- `ownsBusiness`: true only when it is `ACTIVE`, as before, so a client that reads nothing else still opens the setup for an unfinished one.
- With several owned businesses (only in data older than `490c16c`, which added one per person, P14): an `ACTIVE` one first, then the one created first.

A business that is not `ACTIVE` stays out of `data` and `total`. Leave and the organizer request answer 404 `E_BUSINESS_01` for it, its owner included; the detail answers the owner of a `DRAFT` (since `490c16c`, [[BD-24 Exhibitor Backend Delivery|BD-24]]) and 404 for `PENDING_REVIEW`, `REJECTED` and `SUSPENDED`, its owner included.

**`GET /businesses/:id`.** The row above, plus `domain`, `cardRingId`, `rings[]`, `adminRights`, `colleagues`, `organizerStatus` and, since `490c16c`, `setup` (the owner's, `null` for anyone else; [[BD-24 Exhibitor Backend Delivery|BD-24]]):

- `rings[]`: for the owner, every live Ring of the company; for anyone else, the company Rings they are a live member of and nothing about the others. `[]` for a team member in no Ring. Each: `ringId`, `name` (null unless I own the company or joined that Ring knowingly, D-18, P7), `myExpiresAt` (the earlier of the Ring's end and my membership's; for the owner, the Ring's own end), `peopleCount`, `myAdminLevel` (`CONTENT_MANAGER` or `MEMBER_MANAGER`, or null for a plain member and for the owner; a stored `FULL` reads as `MEMBER_MANAGER` and is never sent, [[D-50 FULL stays unused until a later part adds levels|D-50]], since `ea0648f`). No colour, type, parent or "who it's for" exists on the shape (D-36).
- Order: the card Ring first; then the Rings I can name, A to Z; then the unnamed ones in the order I was put in them.
- `adminRights`: the highest level I hold (`MEMBER_MANAGER` over `CONTENT_MANAGER`, the order of [[S-31 Delegated Admins Story|S-31]] A3 since `ea0648f`; before it the engine ranked them the other way round) and that Ring's name where it is named to me; null for a member and for the owner. `level` is `CONTENT_MANAGER` or `MEMBER_MANAGER`, never `FULL`.
- **Who reads a Ring's names** (since `ea0648f`, [[BD-16 Delegated Admins Backend Delivery]]): the roster, `GET /rings/:ringId/members`, answers the owner and a `MEMBER_MANAGER` only; a `CONTENT_MANAGER` gets 403 `E_RING_05` there and reads the count (`peopleCount`), not the names. The colleagues list, `GET /rings/:ringId/colleagues`, answers any member while the Ring lets members see each other.
- `colleagues`: `{ count, alreadyInMyRings }`, each person once across the Rings whose people I may see; null when I may see none.
- `domain`: the host of the business's website, lower case, without a leading `www.`; null when the website is empty or not a dotted host (P6).
- `cardRingId`: the card Ring while it is live, else null. It names a Ring to open and grants nothing.
- `organizerStatus`: for the owner, the newest request's status, `NONE` when there is none; null for admins and members.
- `joinedAt`: for the owner, when the business was created; otherwise the earliest of my live memberships in its Rings (placed ones included) and the day I joined the team.

**Counts** (D-04, S7). A Ring's people may be counted by the owner, by an admin of that Ring at any level, or by any member while the Ring lets members see each other. A count is the other live members with active accounts: never the viewer, the owner, or anyone in a block with the viewer. Where allowed and empty it is 0; where not allowed it is null.

**Leave** (P5). One transaction: every `ACTIVE` or `PENDING` membership of mine in the company's Rings whatever its origin or window, my admin rows on them, my pending join requests to it, and an `ACTIVE` team row set to `LEFT`. All or nothing. Pending invitations to me and an `INVITED` team row are left alone. My connections and my own Rings are not touched; nobody is notified.

**The request to organize events** (S15, [[D-42 An organizer is an approved company|D-42]]). The owner only; someone not part of the company gets the 404, a member or admin the 403. A `PENDING` request answers 409 `E_BUSINESS_04`; an `APPROVED` one 409 `E_BUSINESS_06`; never asked or `DECLINED` writes a new `PENDING` row. No body is read.

### What exists

- The four routes above, their five error codes, the business ↔ Ring link and its backfill.
- The owner's own business on the list's `meta`, whatever its status (`ownedBusinessId`, `ownedBusinessStatus`, `ownedBusinessName`), since `20c596c`; 1,283 unit tests passing there.
- Unit tests for every route and rule (`business.service.spec.ts`, `ring-access.companies.spec.ts`, and additions to the Ring, Ring member and join-request specs): 56 suites, 1,268 tests passing on `main`; typecheck and build clean.

### Readings the code took

Where S-29 or FR-15 left a rule open, the code took the narrowest reading. Omar Fostok decided them on 2026-12-01 ([[S-29 Companies Story#Decided in this story|S-29 P13–P17]]):

- **Listed businesses:** only `ACTIVE` and not deleted, for everyone including the owner. **Confirmed (P13), with one change:** the owner of an unfinished business must be told about it, though it stays listed for nobody. Built on `20c596c`: its owner reads `ownedBusinessId`, `ownedBusinessStatus` and `ownedBusinessName` in `meta`, with `ownsBusiness: false`.
- **Several owned businesses:** not prevented; `ownedBusinessId` is an `ACTIVE` one first, then the one created first. **Changed (P14):** one company per person, the setup refuses a second: built on `490c16c` (409 `E_BUSINESS_07`, [[BD-24 Exhibitor Backend Delivery|BD-24]]).
- **Who counts a Ring's people:** any admin level, not only the member level FR-15 names. **Confirmed (P15).** The count only: since `ea0648f` the roster with names is the owner's and a `MEMBER_MANAGER`'s (*How it works*).
- **An allowed count that is empty:** 0, not null. **Confirmed (P15).** An owner whose business has no Ring at all reads `peopleCount: null` on the list: there is no Ring whose people could be counted ([[QB-20 Companies QA Backend]]).
- **A block with the owner** removes the company for a team member too. **Confirmed (P16).**
- **`BusinessMember.role`** is not read: the badge comes from owning the business or administering one of its Rings. **Confirmed (P17).**

### Gaps

- **The team invitation:** nothing writes an `ACTIVE` team row or `joinedAt`; the routes only read them ([[S-59 Exhibitor Story|Exhibitor · S2]]).
- **Approve, decline, or make a company an organizer directly:** [[F-44 Organizers & Events Oversight]]. Until then `organizerStatus` reads only `NONE` or `PENDING`.
- **The company's card for every company member** (P9): `GET /views/ring/:cardRingId` still answers only members of that Ring ([[S-15 Ring Access Engine Story]], [[BD-08 Ring Access Engine Backend Delivery]]).
- **Logos:** `logoFileId` only, no signed link (D-16); in `pending`.
- **Removal from a company:** nothing lets the owner remove a team member, and nothing ends a business; only leaving exists. When built, it must end the person's memberships in the company's Rings and their admin rights there (`endAdminRights({ userId, businessId })`) in the same transaction ([[BD-16 Delegated Admins Backend Delivery]]).
- **The required work email domain** and joining by work email (S12): not in this version (D-33).
- **Not run:** `pnpm test:e2e`, and the migration on the real databases. It applied cleanly on QB-20's empty disposable database (2026-11-30), where its backfill had no rows to move; in `pending`.
- **What the *Business account* row reads for `PENDING_REVIEW`, `REJECTED` and `SUSPENDED`:** the status is sent as stored, but neither S-29 nor FR-15 says what the app shows for those three. Flagged S-59 for the PM (2026-12-01).

### Decided by the backend

- **The owned business's id on `GET /businesses/mine`** (2026-11-30, on khaled's word when FR-15 was approved): FR-15 asks for `meta.ownsBusiness` only, and s72's *Business account* row has to open the business I own, which may not be on the page the app holds. Shipped as `meta.ownedBusinessId` (uuid, or null when I own none), beside `ownsBusiness`.

## Log

- 2026-10-18 · split out of [[F-15 Companies]] when the vault moved to layers
- 2026-11-30 · `tickets/backend/M-03-shared-rings/F-15-companies/FR-15-accepted` · [[FR-15 Companies Frontend Requirements]] approved by the backend, so this note is picked up: `todo` → `in-progress`. Nothing shipped yet (backend `main` `198d76f` has no business route). Recorded the backend's choice to answer the owned business's id in `meta` of `GET /businesses/mine`
- 2026-11-30 · flagged [[FD-20 Companies Frontend Delivery]]: FR-15 is approved by the backend. GET /businesses/mine will answer the owned business's id in meta (null when I own none) beside ownsBusiness, so s72's Business account row can open my business; not built yet, the field's name comes with the Backend Integration. For /frontend
- 2026-11-30 · `shared-rings/F-15/companies-api` merged to backend `main` `5260b55` (pushed) · S-29 S1, S2, S5–S11, S15 · shipped `GET /businesses/mine`, `GET /businesses/:id`, `POST /businesses/:id/leave`, `POST /businesses/:id/organizer-request`; `E_BUSINESS_01`, `_02`, `_04`, `_05`, `_06`; migration `20261130120000_companies` (`rings.business_id`, `business_members.joined_at`, `LEFT`, `business_organizer_requests`). `in-progress` → `done`, with three `pending` entries (logos, the migration and e2e not run, the readings for the PM). [[BI-21 Companies Backend Integration]] written and `current`. Cleared the six flags of 2026-11-05 to 2026-11-30 (FR-15, S-29, D-39): their asks are built or listed under *Gaps*
- 2026-11-30 · flagged [[FD-20 Companies Frontend Delivery]]: The Companies API is on backend main 5260b55 and BI-21 Companies Backend Integration is current: GET /businesses/mine (meta.ownedBusinessId beside ownsBusiness), GET /businesses/:id, POST /businesses/:id/leave, POST /businesses/:id/organizer-request; codes E_BUSINESS_01, 02, 04, 05 as proposed and a new 409 E_BUSINESS_06 (already approved). Differs from FR-15's text: any admin level reads the roster, an allowed empty count is 0, only ACTIVE businesses are listed. Nothing creates a business yet, so the list is empty until F-24's setup. For /frontend
- 2026-11-30 · flagged [[S-29 Companies Story]]: The Companies API shipped on backend main 5260b55. Where the story was open the code took these readings, for /pm to confirm or change: only ACTIVE businesses are listed, so a draft business is listed for nobody and its owner reads ownsBusiness false; one person may own several businesses and Business account opens the one created first; any admin level of a Ring sees and counts its people, not only the member level; a count that is allowed and empty is 0; a block with the owner removes the company for a team member too; the badge Admin comes from administering one of its Rings, BusinessMember.role is not read. The Not available yet lines for S2, S5, S7 and S9 are answered
- 2026-11-30 · flagged [[Frontend Contract]]: Four new endpoints on backend main 5260b55 (F-15 Companies): GET /businesses/mine, GET /businesses/:id, POST /businesses/:id/leave, POST /businesses/:id/organizer-request; codes E_BUSINESS_01 (404), E_BUSINESS_02 (409), E_BUSINESS_04 (409), E_BUSINESS_05 (403), E_BUSINESS_06 (409). The endpoint table and its count need updating; the Frontend API Guide has a Companies section (/frontend)
- 2026-11-30 · flagged [[FR-24 Exhibitor Frontend Requirements]]: The Companies API (backend main 5260b55) reads what the setup has to write: the setup must set Ring.businessId on the card Ring in the same transaction as Business.ringId, and leave the business ACTIVE, or it is listed for nobody and its owner reads ownsBusiness false. A team member counts once their BusinessMember row is ACTIVE with joinedAt; an INVITED row is not yet a place. For /frontend when the list is finished, and the backend when it is built
- 2026-11-30 · flagged [[FR-16 Delegated Admins Frontend Requirements]]: GET /businesses/:id (backend main 5260b55) sends the stored admin level as it is: myAdminLevel and adminRights.level are MEMBER_MANAGER, CONTENT_MANAGER or FULL, three levels where S-31 names two in words. Which words each level reads as on s73 is this list's to say
- 2026-12-01 · `tickets/backend/M-03-shared-rings/F-15-companies/FR-15-accepted-p13-p14` · [[FR-15 Companies Frontend Requirements]] approved again by the backend with its two new rows (S-29 P13, P14). This note stays `done` and takes one `pending` entry per ask: the owner's unfinished business on `GET /businesses/mine` (`ownedBusinessStatus`, `ownedBusinessName`), and the refusal of a second business (409 `E_BUSINESS_07`, with the setup route). The `@pm` entry is removed: Omar Fostok decided the readings (P13–P17), four confirmed as built and two changed; *Readings the code took* and *Gaps* say which. The migration entry reworded after QB-20's run. Nothing new shipped: backend `main` is still `5260b55`. Cleared the flags of FR-15 and S-29 (2026-12-01) and QB-20 (2026-11-30)
- 2026-12-01 · flagged [[FR-24 Exhibitor Frontend Requirements]]: FR-15 is approved with S-29 P13 and P14. Two things for this list: (1) P13 has the owner of an unfinished business read DRAFT on GET /businesses/mine and reopen the setup where they stopped, but the setup here is one POST /businesses that creates the business ACTIVE at once, with no way to save or reopen an unfinished one, so nothing can produce that state: say how a setup is saved part-way, or that it is not; (2) POST /businesses is this feature's route (BD-24), not BD-15's as Blocked by says; its 409 E_BUSINESS_07 for a second business is kept as named. For /frontend
- 2026-12-01 · flagged [[S-59 Exhibitor Story]]: S-29 P13 (2026-12-01) has an owner whose setup is not finished see Finish setting up {name} and reopen the setup where they stopped. This story and FR-24 describe the setup as one step that creates the company active at once, with nothing saved before that, so there is no unfinished setup to reopen. For /pm: say whether the setup can be left part-way and saved, and what the row reads if a company is later under review, rejected or suspended (the stored status has those too)
- 2026-12-01 · flagged [[QB-20 Companies QA Backend]]: FR-15 is approved with two new asks, not built yet (backend main is still 5260b55): meta.ownedBusinessStatus and meta.ownedBusinessName on GET /businesses/mine for the owner of an unfinished business (S-29 P13), and the setup refusing a second business with 409 E_BUSINESS_07 (P14, with BD-24). Rows for them when they ship. The PM confirmed the readings B14, B47, B30 and B35 pin (P13, P15); B23 (several owned businesses) changes once the setup refuses a second. BI-21 now says the error body carries errorCode and names the no-Ring null count: your flag there is answered. For /qa
- 2026-12-01 · flagged [[FD-20 Companies Frontend Delivery]]: FR-15 is approved again (2026-12-01). Not built yet, so not to rely on: meta.ownedBusinessStatus and meta.ownedBusinessName for Finish setting up {name}, and the setup's 409 E_BUSINESS_07. When built, ownedBusinessStatus sends the stored status (DRAFT, PENDING_REVIEW, ACTIVE, REJECTED, SUSPENDED or null) and ownsBusiness stays true only for ACTIVE. Available today: the error body carries errorCode (BI-21). For /frontend
- 2026-12-01 · `shared-rings/F-15/owned-business-status` @ `c6b111a` merged to backend `main` `20c596c` (local, not pushed yet) · S-29 S1, P13 · shipped on `GET /businesses/mine`: `meta.ownedBusinessStatus` and `meta.ownedBusinessName`, and `meta.ownedBusinessId` filled for a business that is not `ACTIVE`; `ownsBusiness` unchanged (true only for `ACTIVE`); with several owned businesses an `ACTIVE` one first, then the one created first. No migration, no new code. The P13 `pending` entry is removed; an entry asks for the push. Still `done` and Partial: logos, the migration on the real databases, the push, and P14 with the setup route. [[BI-21 Companies Backend Integration]] and FR-15's rows follow in the same commit; flagged QB-20 and FD-20
- 2026-12-01 · flagged [[QB-20 Companies QA Backend]]: Shipped on backend main 20c596c (local, not pushed yet): GET /businesses/mine sends meta.ownedBusinessStatus and meta.ownedBusinessName, and meta.ownedBusinessId for a business that is not ACTIVE; ownsBusiness stays true only for ACTIVE; with several owned businesses an ACTIVE one first, then the one created first. B8, B9, B14, B21 and B23 read meta and need the new fields; rows for a DRAFT owner are new. The other routes still answer 404 for a business that is not ACTIVE. For /qa: re-run on 20c596c
- 2026-12-01 · flagged [[FD-20 Companies Frontend Delivery]]: Now available on backend main 20c596c (local, not pushed yet): meta.ownedBusinessStatus (the stored status, or null), meta.ownedBusinessName and meta.ownedBusinessId for a business that is not ACTIVE, on GET /businesses/mine; BI-21 has the shape and the Business account row's three cases. Still not available: a setup that can be left unfinished, and the 409 E_BUSINESS_07. For /frontend
- 2026-12-01 · backend `main` pushed to `origin` (GitLab) and `github`, a fast-forward from `5260b55` to `ea0648f`. It carries `20c596c` (this note's last change) and, merged after it by other sessions, the events read API (`a186503`) and the delegated admin routes (`ring/F-16/admin-routes`). The push entry is removed from `pending`; three remain (logos, the migration on the real databases, P14 with the setup route)
- 2026-12-01 · `docs/backend/M-03-shared-rings/F-16-delegated-admins/BD-16-merged` · brought to backend `main` @ `ea0648f`, where `ring/F-16/admin-routes` was merged ([[BD-16 Delegated Admins Backend Delivery]]): on `GET /businesses/:id`, `rings[].myAdminLevel` and `adminRights.level` are `CONTENT_MANAGER` or `MEMBER_MANAGER`, a stored `FULL` reads as `MEMBER_MANAGER` ([[D-50 FULL stays unused until a later part adds levels|D-50]]); the highest level is `MEMBER_MANAGER` over `CONTENT_MANAGER`; the roster answers the owner and a `MEMBER_MANAGER` only (403 `E_RING_05` for a `CONTENT_MANAGER`); leaving the company ends the admin rights through the engine (`endAdminRights`), same behaviour. The *Gaps* line on three levels removed (answered by D-50); removal from a company added to *Gaps*; P15 reworded to the count. Still `done`, same three `pending` entries. [[BI-21 Companies Backend Integration]] follows in the same branch
- 2026-12-03 · `docs/backend/M-03-shared-rings/F-15-companies/BD-15-setup-landed` · backend `main` `490c16c` (the merge of `BD-24/business/business-setup`, [[BD-24 Exhibitor Backend Delivery]]) touches this note's routes: `GET /businesses/:id` answers the owner their own `DRAFT`, with the new `setup` (the owner's, `null` for anyone else); one business per person (409 `E_BUSINESS_07` on the setup, a unique index). The P14 `pending` entry removed (built); *Gaps* lose "nothing creates a business", "one company per person" and "nothing produces a `DRAFT`". Cleared the flags of FR-24 and S-59 (2026-12-01): both built. Still `done`, two `pending` entries. [[BI-21 Companies Backend Integration]] follows in the same branch
- 2026-12-03 · flagged [[QB-20 Companies QA Backend]]: Backend main 490c16c (BD-24's setup) changes GET /businesses/:id: its owner now reads their own DRAFT (200, with the new setup field, null for anyone else); PENDING_REVIEW, REJECTED, SUSPENDED stay 404 for the owner. One business per person: a second POST /businesses is 409 E_BUSINESS_07. Rows that expected 404 for an owner's DRAFT, or several owned businesses (B23), need re-reading; BI-21 updated. For /qa
- 2026-12-03 · flagged [[FD-20 Companies Frontend Delivery]]: Now available on backend main 490c16c: businesses can be created (BI-27), so My companies is no longer empty; Finish setting up {name} opens GET /businesses/:id for meta.ownedBusinessId, which answers the owner their DRAFT with setup (BI-21, BI-27). One business per person (409 E_BUSINESS_07). For /frontend
- 2026-12-03 · flagged [[Frontend Contract]]: Three new endpoints on backend main 490c16c (F-24's setup, BI-27): POST /businesses, PATCH /businesses/:id, POST /businesses/:id/finish; GET /businesses/:id adds setup and answers the owner their DRAFT; codes E_BUSINESS_07 (409), E_BUSINESS_08 (400, with missing). The Frontend API Guide's Companies section is updated. For /frontend
