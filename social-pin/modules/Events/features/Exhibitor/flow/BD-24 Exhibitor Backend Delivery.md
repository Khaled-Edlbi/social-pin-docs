---
id: BD-24
type: backend-delivery
module: events
feature: exhibitor
status: done
scope: feature
deployedTo: []
screens: [s63, s64, s65]
depends: ["FR-24 Exhibitor Frontend Requirements", "S-59 Exhibitor Story"]
affects: ["BI-27 Exhibitor Backend Integration", "BD-15 Companies Backend Delivery", "BI-21 Companies Backend Integration", "BI-26 Events During Backend Integration"]
related: ["D-42 An organizer is an approved company", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "F-15 Companies", "F-23 Events During", "F-49 Exhibitors & Booths", "Ring Access Model", "POST /businesses", "PATCH /businesses/:id", "POST /businesses/:id/finish", "GET /businesses/:id", "GET /businesses/:id/events/:eventId/team", "PUT /businesses/:id/events/:eventId/team", "E_BUSINESS_01", "E_BUSINESS_05", "E_BUSINESS_07", "E_BUSINESS_08", "E_BUSINESS_09", "E_EXHIBITOR_02", "E_EXHIBITOR_03", "E_EXHIBITOR_04", "E_EVENT_01", "E_FILE_04"]
pending: ["[[FR-24 Exhibitor Frontend Requirements]]: S3: the organizer's invitations with booth, payment status and file requests; accept (an order through the shared checkout, none for a free booth) and decline, 409 E_EXHIBITOR_01; a file per request", "[[FR-24 Exhibitor Frontend Requirements]]: S5: Discoverable per event, a suggestion switch only", "[[FR-24 Exhibitor Frontend Requirements]]: S6: booth analytics as counts, leads only who connected or met, the leads CSV (D-51)", "@khaled: the migrations 20261203120000_business_setup and 20261203150000_stand_team have run only on scratch databases: apply them to the real ones (pnpm prisma:deploy); pnpm test:e2e was not run, and the S2 routes were not called against a running server"]
created: 2026-10-18
updated: 2026-12-03
tags: [backend-delivery, backend-delivery/done, module/events, layer/backend]
---

# ✅ Exhibitor · Backend Delivery

**Feature:** [[F-24 Exhibitor]] · **Status:** Done · **Integration guide:** [[BI-27 Exhibitor Backend Integration]] · **Requirements:** [[FR-24 Exhibitor Frontend Requirements]] · **QA:** [[QB-24 Exhibitor QA Backend]]

What the backend shipped for [[S-59 Exhibitor Story]] and how it works, as on backend `main` `5ba81b1` (pushed 2026-12-03): `490c16c`, the merge of `BD-24/business/business-setup` @ `21effdb`, **S1, the business account setup**; then `5ba81b1`, the merge of `BD-24/exhibitor/stand-team` @ `e35bb9c`, **S2, the team on the stand**. S3, S5 and S6 are not built: they are in *Gaps* and in `pending` (S4 has no exhibitor route: it is [[S-64 Meetings Story|S-64]]'s).

## Endpoints, tables and code

**Endpoints** (all signed in, `/api/v1`, open to any authenticated user; the owner checks are in the service)

| Endpoint | Who | Answers | Story |
|---|---|---|---|
| `POST /businesses` | anyone who owns no business | 201 `{ businessId, ringId, status: "DRAFT" }`; 409 `E_BUSINESS_07`; 400 validation | S1, step 1 |
| `PATCH /businesses/:id` | the owner, while `DRAFT` or `ACTIVE` | 200, the owner's `GET /businesses/:id` body; 400 `E_FILE_04`; 403 `E_BUSINESS_05`; 404 `E_BUSINESS_01` | S1, each later step |
| `POST /businesses/:id/finish` | the owner | 201 `{ businessId, ringId, status: "ACTIVE" }`; 400 `E_BUSINESS_08` with `missing`; 403 `E_BUSINESS_05`; 404 `E_BUSINESS_01` | S1, *Finish* |
| `GET /businesses/:id` (changed, [[BD-15 Companies Backend Delivery\|BD-15]]'s route) | someone who is part of the company; now also the owner of a `DRAFT` | 200, the detail with the new `setup` (the owner's, `null` for anyone else); 404 `E_BUSINESS_01` | S1, reopening a draft |
| `GET /businesses/:id/events/:eventId/team` | the owner | 200 the stand team (`members`, `available`, `editable`, `levelLabel`); 403 `E_BUSINESS_05`; 404 `E_BUSINESS_01`, `E_EVENT_01`, `E_EXHIBITOR_02` | S2 |
| `PUT /businesses/:id/events/:eventId/team` | the owner | 200, the same body after the write; 403 `E_BUSINESS_05`; 404 `E_BUSINESS_01`, `E_EVENT_01`, `E_EXHIBITOR_02`; 409 `E_EXHIBITOR_03`, `E_EXHIBITOR_04`; 400 `E_BUSINESS_09`, validation | S2 |
| `POST /rings/invitations/:id/accept` (changed, [[F-17 Ring Invitations & Join\|F-17]]'s route; same answer) | the invitee | now also writes the team row for a company's card Ring | S2 |
| `POST /rings/:eventRingId/pass`, `GET /events/:id/mode` (changed, [[F-23 Events During\|F-23]]'s routes) | as before | new `levelLabel` ("Exhibitor · {company}" on the stand) | S2 |

**Error codes** (`src/common/enums/error-code.enum.ts`)

| Code | Status | Meaning |
|---|---|---|
| `E_BUSINESS_07` | 409 | I already own a business, whatever its status: one per person ([[S-29 Companies Story\|S-29 P14]]). New, the name FR-24 proposed |
| `E_BUSINESS_08` | 400 | The setup is not complete: the body's `missing` lists the empty required fields. New, the name FR-24 proposed |
| `E_BUSINESS_05` | 403 | Part of an `ACTIVE` company, but not its owner (reused) |
| `E_BUSINESS_01` | 404 | Anyone else: no such business, someone else's draft, one I'm not part of (reused) |
| `E_FILE_04` | 400 | The logo or a file is not one of mine (reused) |
| `E_BUSINESS_09` | 400 | Only the company's owner and its team can be put on its stand; `userIds` names the others. New |
| `E_EXHIBITOR_02` | 404 | The company does not exhibit at this event: no exhibitor record (a company not `ACTIVE` exhibits nowhere). New |
| `E_EXHIBITOR_03` | 409 | Not an approved exhibitor of this event: the stand team waits for the organizer's approval. New |
| `E_EXHIBITOR_04` | 409 | Already registered for this event in a way the stand cannot take over (another company's stand, or a role other than visitor); `userIds` names them. New |
| `E_EVENT_01` | 404 | No such event, or not one the team can be set for: not published or live, or already over (reused) |

`E_EXHIBITOR_01` is held for S3 ("the invitation is already answered", the name FR-24 proposed) and not defined yet.

**Tables / models:** `Business`, `Ring` (as before), and from migration `20261203120000_business_setup` (additive only):

- `businesses.setup_step` (`INT NOT NULL DEFAULT 1`, a check `≥ 1`): the setup's step reached.
- `businesses.social_links` (`TEXT[]`, default empty).
- a partial unique index `businesses_one_per_owner` on `owner_user_id WHERE deleted_at IS NULL`: one business per person, races included.

`about` is stored in the existing `description` column; `tags[]` in `BusinessTag`, `fileIds[]` in `BusinessFile`.

From migration `20261203150000_stand_team` (additive only): `event_participants.exhibitor_id` (nullable, → `exhibitors(id)` `ON DELETE SET NULL`, indexed): the stand a registration is on; a check `event_participants_exhibitor_role` keeps it null unless `role = EXHIBITOR`.

**Code:** `src/modules/business/` (setup; `BusinessTeamService`, the team rows), `src/modules/exhibitor/` (`StandTeamController`, `StandTeamService`), `RingAccessService.assertCompanyOwner` and `companyTeamFilter`, `RingService.createCompanyRing`, `src/prisma/validators/business.validator.ts`.

### How it works

- **Step 1, `POST /businesses`.** Body: `name` (required, ≤ 120), `website` (required, a URL, scheme optional), `industry` and `activity` (optional). One transaction: the `Business` as `DRAFT` with `setupStep` 1 and the caller its owner; then its card Ring, `type CORPORATE`, owned by the caller, `businessId` set to the business, named after the company (" (2)" on a clash with one of the caller's Rings), private default settings, no members; then `Business.ringId` set to that Ring. Both or neither ([[S-29 Companies Story|S-29 P2]]). `RingService.createCompanyRing` is the only code that makes a card Ring. A caller who owns any business not deleted, **whatever its status**, gets 409 `E_BUSINESS_07`; two at once are caught by the unique index and answered the same.
- **Each later step, `PATCH /businesses/:id`.** Any subset of `name`, `website`, `industry`, `activity`, `tags[]` (≤ 20, deduped ignoring case), `address`, `phone` (international), `email`, `poBox`, `socialLinks[]` (URLs, ≤ 10), `about` (≤ 2000), `logoFileId`, `videoUrl`, `fileIds[]` (≤ 20), `setupStep` (1–20). A field left out is untouched; a list sent replaces the stored one (`[]` empties it); `null` clears `industry`, `activity`, `address`, `phone`, `email`, `poBox`, `about`, `logoFileId` and `videoUrl`, and is a 400 on the others. **`setupStep` is stored only when it is higher than the stored one**: going back to an earlier step never moves a draft back (the code's reading; FR-24 does not say). The logo and the files must be the caller's own (`FileService.assertOwnFiles`, 400 `E_FILE_04`). The same route edits the company once `ACTIVE`.
- **Finish, `POST /businesses/:id/finish`.** `DRAFT` → `ACTIVE`, the write guarded on `status = DRAFT` so two at once activate once. **Required, in the setup's order: `name`, `website`, `industry`, `email`, `about`** (`FINISH_REQUIRED_FIELDS` in `src/prisma/validators/business.validator.ts`); one still empty or blank is 400 `E_BUSINESS_08` with `missing` in that order, so `missing[0]` is the earliest step, and nothing changes. Finish on an `ACTIVE` business reads and writes nothing and answers the same 201.
- **Reopening a draft, `GET /businesses/:id`.** The owner now reads their own `DRAFT` (the access engine's `ownDraft` option); anyone else still gets 404 `E_BUSINESS_01`. The new `setup` is the owner's alone (`null` for anyone else): `{ status, setupStep, website, industry, activity, about, tags[], address, phone, email, poBox, socialLinks[], videoUrl, fileIds[], missing[] }`, `missing` being what *Finish* would still refuse for (always `[]` once `ACTIVE`); the name and the logo are the detail's existing `name` and `logoFileId`. `GET /businesses/mine` is unchanged: its `meta.ownedBusinessId`, `ownedBusinessStatus` and `ownedBusinessName` still describe a draft.
- **Access** ([[Ring Access Model]]): `RingAccessService.assertCompanyOwner` answers the owner's `DRAFT` or `ACTIVE` business; someone part of the company who is not its owner gets 403, anyone else 404.
- **S2, joining the team through an invitation.** `POST /rings/invitations/:id/accept` keeps its route and answer (`{ ringId, ringName }`); in its one transaction, after the Ring membership, `BusinessTeamService.joinByInvitation` writes the team row, **only when the Ring is the card Ring** (`Business.ringId`) **of an `ACTIVE` business**: no row → a `BusinessMember` `ACTIVE`, role `MEMBER`, `joinedAt` now; a row `INVITED`, `LEFT` or `REMOVED` → `ACTIVE`, `joinedAt` now, role kept; already `ACTIVE` → untouched. A draft's Ring or any other company Ring writes nothing. `GET /businesses/mine` and `GET /businesses/:id` needed no change: the engine already counts an `ACTIVE` team row, which keeps the person part of the company when they are in none of its Rings ([[S-29 Companies Story|S-29 P12]]).
- **S2, the stand team, `GET` / `PUT /businesses/:id/events/:eventId/team`.** The owner only (`assertCompanyOwner`). Not FR-24's `/events/:id/exhibitors/:businessId/team`: that segment is an exhibitor id on F-23's routes. `GET` answers `{ businessId, eventId, exhibitorStatus, editable, levelLabel, members[], available[] }`: `members` the people on the stand, oldest first, each `{ userId, isOwner, onStandSince, person }` (`person` is the default card: `pinName`, `displayName`, `headline`, `avatarUrl`; never an Event Ring or registration id); `available` the rest of the team, the owner first, then A to Z; `editable` is true while the exhibitor is `APPROVED` and the event is published or live and not over. `GET` answers for any exhibitor status and after the event. `PUT { userIds }` (≤ 50, duplicates counted once) sends **the whole list** and replaces the stored one (`[]` empties the stand), in one transaction with the `exhibitors` row locked. For each person listed: **no registration** → an `EventParticipant` `EXHIBITOR`, `REGISTERED`, on the stand (`exhibitorId`), its level the exhibitor's (`Exhibitor.packageId`, null until the organizer sets one), **no ticket, no order, no answers**, then their own Event Ring (`EventRingService.ensureForRegistration`, as the free RSVP; [[D-52 Each stand team member gets their own Event Ring and pass|D-52]], D-45); **a visitor RSVP** on no stand → taken over as the stand's, their Event Ring and answers kept; **a cancelled or no-show registration** → taken up again as the stand's, with its Event Ring if they still have it; **already on this stand** → nothing. A registration racing the insert is retried once.
- **Who may be on the stand** (`RingAccessService.companyTeamFilter`): the owner, or someone with an `ACTIVE` team row of that company; an active account; never across a block with the owner. Someone only in one of the company's Rings (by code or join request) is not eligible. Every id is checked on every `PUT`.
- **Refusals**, in this order, nothing written: 403 `E_BUSINESS_05`; 404 `E_BUSINESS_01`; 404 `E_EVENT_01` (also an event over, or not published or live); 404 `E_EXHIBITOR_02` (no exhibitor record for the company at this event, or the company not `ACTIVE`); 409 `E_EXHIBITOR_03` (the exhibitor is not `APPROVED`: `PUT` only); 400 `E_BUSINESS_09` with `userIds` (not the owner nor on the team); 409 `E_EXHIBITOR_04` with `userIds` (on another company's stand at this event, or registered in a role other than visitor).
- **Taken off the stand** (left out of a `PUT`): the registration becomes `CANCELLED`, `leftAt` now, off the stand. **Their Event Ring is not deleted or ended** (it is theirs, D-45): it stays in their Rings, but event mode, the pass and Smart Match no longer open on it, since each needs a registration that holds its place. Put back later, the same registration and the same Ring come back; meanwhile they may RSVP as a visitor. **Leaving the company** (`POST /businesses/:id/leave`) now also ends their stand registrations at events not over yet, in the leave's transaction; those at events already over stay as the record.
- **The level's words.** "Exhibitor · {company}" as the new `levelLabel` on `POST /rings/:eventRingId/pass` (top level; for a stand member `ticket.type` reads the same and `ticket.price` and `ticket.currency` are null) and on `GET /events/:id/mode` (`pass.levelLabel`). For everyone else `levelLabel` is the level's name, null with no level ([[BI-26 Events During Backend Integration|BI-26]]).

### Readings the code took (not decided in S-59)

S2, where S-59 and FR-24 don't say (flagged S-59 for the PM, 2026-12-03):

- **Only an invitation to the card Ring of an `ACTIVE` company** puts someone on the team. A join code or an approved join request makes a member of the Ring, and so part of the company as before, not of the team; an invitation to another company Ring does not either. Any inviter the Ring allows may invite. A `REMOVED` row comes back like `LEFT` (nothing writes `REMOVED` yet).
- **The stand is for the team** (the owner and `ACTIVE` team rows), narrower than "part of the company".
- **The team waits for an `APPROVED` exhibitor**, the status F-23 already shows on the floor.
- **A visitor RSVP is taken over** by the stand, not refused; taken off the stand later, it is cancelled, not turned back into a visitor RSVP. Taking over a paid ticket needs a decision once paid tickets exist.
- **The exhibitor level's staff passes are not a cap**: the only limit is 50 per `PUT`; whether the owner counts against them is not decided.
- **Removal keeps the Event Ring**; leaving the company ends the stand registrations at events not over.
- `available` on `GET` (the team not on the stand, for a picker) was added; FR-24 did not ask for it.

S1, on S-59's *Open questions*; the code does this until they are decided:

- **A draft's Ring shows in My Rings before *Finish*.** `GET /rings` lists every Ring the caller owns that is not deleted. It has no members, so no viewer sees it; the owner can use it like any of their Rings (invite to it). Someone who joins it before *Finish* is not part of the company yet: that needs an `ACTIVE` business.
- **A company `PENDING_REVIEW`, `REJECTED` or `SUSPENDED`** answers 404 `E_BUSINESS_01` on `GET /businesses/:id`, `PATCH` and *Finish*, **its owner included**, as before; *Finish* never moves it. It still counts for one business per person (409 `E_BUSINESS_07`), and `GET /businesses/mine` still tells the owner its id, name and status.

### What exists

- S1: the setup saving as it goes, from step 1 to *Finish*, and the owner reopening a draft.
- S2: the team joined by invitation; the stand team per event, each member registered as an exhibitor with their own Event Ring and pass, "Exhibitor · {company}" on the pass.
- Schema from before: `Exhibitor`, `ExhibitorDocument`, `Booth`, `AnalyticsEvent`.
- Tests: S1, `pnpm test` 72 suites, 1,750 tests; S2, 74 suites, 1,800 tests, on its branch (new specs for the stand team, the team rows, the invitation accept, `companyTeamFilter`, the pass's and the hub's `levelLabel`, the leave); `pnpm typecheck` clean each time. `pnpm test:e2e` not run, and the S2 routes were not called against a running server.

### Gaps

S1:

- The logo is checked to be the caller's file, not that it is an image.
- The owner can still delete the card Ring with `DELETE /rings/:id` (as before); `Business.ringId` then names a deleted Ring and *Finish* does not check for it.
- Renaming the company does not rename its card Ring.

S2:

- **Nothing writes an exhibitor record yet** ([[F-49 Exhibitors & Booths|F-49]] and S3 not built), so a stand team can be set only on records made by hand or by the seed.
- No owner route removes someone from the **team** (only from a stand); nothing writes `REMOVED`.
- A block between the owner and a stand member, or a deleted account, does not end the stand registration by itself: the next `PUT` does (a deleted account is left out of `GET`).
- Nobody is notified when put on or taken off a stand.

Not built, in `pending`:

- S3, the booth: the organizer's invitations, accept (an order through the shared checkout, none for a free booth) and decline (409 `E_EXHIBITOR_01`), file requests with an upload each. `ExhibitorDocument.fileId` is required today, so a request with no file yet needs a schema change.
- S5: *Discoverable* per event (today `Business.isAiDiscoverable` is per company).
- S6: analytics as counts only, leads only who connected or met, the leads CSV (D-51). No service writes `AnalyticsEvent` yet.

## Log

- 2026-10-18 · split out of [[F-24 Exhibitor]] when the vault moved to layers
- 2026-12-03 · `tickets/backend/M-05-events/F-24-exhibitor/FR-24-accepted` · [[FR-24 Exhibitor Frontend Requirements]] approved by khaled after the backend review against S-59 and backend `main` `f8b2e2f`: `todo` → `in-progress`. *Gaps* rewritten from the approved list. Cleared FR-24's two flags (2026-11-30, 2026-12-01): both answered by the review. Nothing shipped yet
- 2026-12-03 · `BD-24/business/business-setup` @ `21effdb` merged to backend `main` `490c16c` (pushed) · S-59 S1 · shipped `POST /businesses`, `PATCH /businesses/:id`, `POST /businesses/:id/finish`, and the owner's `DRAFT` with `setup` on `GET /businesses/:id`; `E_BUSINESS_07`, `E_BUSINESS_08`; migration `20261203120000_business_setup`. *Finish* requires `name`, `website`, `industry`, `email`, `about`. `in-progress` → `done`, with one `pending` entry per part still to build (S2, S3, S5, S6) and one for the migration. The Backend Integration note written and `current`. The backend repo names the branch card code first, not `events/F-24/…`
- 2026-12-03 · flagged [[FD-28 Exhibitor Frontend Delivery]]: S1 the business setup is on backend main 490c16c, BI-27 Exhibitor Backend Integration current: POST /businesses (step 1, name and website, gives the DRAFT and its Ring), PATCH /businesses/:id (each step with setupStep), POST /businesses/:id/finish (400 E_BUSINESS_08 with missing; required name, website, industry, email, about), GET /businesses/:id gives the owner their DRAFT with setup. Codes E_BUSINESS_07, E_BUSINESS_08. FR-24's first line still reads API Integration: not yet. S2, S3, S5, S6 not built. For /frontend
- 2026-12-03 · flagged [[S-59 Exhibitor Story]]: S1 shipped on backend main 490c16c. Two readings the code took on S-59's open questions, until they are decided: (1) a draft's Ring is listed in its owner's GET /rings before Finish, with no members; (2) a company PENDING_REVIEW, REJECTED or SUSPENDED is 404 E_BUSINESS_01 on GET, PATCH and Finish, its owner included, and still counts for one per person; only GET /businesses/mine tells the owner it exists. Also taken: going back to an earlier step never lowers setupStep. For /pm
- 2026-12-03 · `BD-24/exhibitor/stand-team` @ `e35bb9c` merged to backend `main` `5ba81b1` (pushed) · S-59 S2 · shipped `GET` / `PUT /businesses/:id/events/:eventId/team`; the invitation accept writing the team row for a company's card Ring; `levelLabel` on the pass and the event-mode hub; leaving the company ends stand registrations at events not over; `E_BUSINESS_09`, `E_EXHIBITOR_02`, `E_EXHIBITOR_03`, `E_EXHIBITOR_04`; migration `20261203150000_stand_team`. Still `done`: the S2 `pending` entry removed, the migration entry now names both migrations. [[BI-27 Exhibitor Backend Integration]] and [[BI-26 Events During Backend Integration]] (`levelLabel`) updated; FR-24's two S2 rows ✅
- 2026-12-03 · flagged [[FD-28 Exhibitor Frontend Delivery]]: S2 the team on the stand is on backend main 5ba81b1 (BI-27): GET and PUT /businesses/:id/events/:eventId/team, not FR-24's /events/:id/exhibitors/:businessId/team; PUT sends the whole list { userIds }; colleagues join the team by accepting an invitation to the card Ring; each stand member gets their own Event Ring and pass, levelLabel Exhibitor · {company}, no price. Codes E_BUSINESS_09, E_EXHIBITOR_02, E_EXHIBITOR_03, E_EXHIBITOR_04. Nothing makes an exhibitor record yet (F-49, S3). For /frontend
- 2026-12-03 · flagged [[S-59 Exhibitor Story]]: S2 shipped on backend main 5ba81b1. Readings the code took that S-59 does not settle: only an invitation to the card Ring of an ACTIVE company puts someone on the team (not a join code or join request); the stand is for the team (owner and ACTIVE team rows); the team can be set only once the exhibitor is APPROVED; a held visitor RSVP is taken over by the stand, and taking someone off cancels it; the exhibitor level's staff passes are not a cap (50 per save); a person taken off keeps their Event Ring but event mode and the pass close; leaving the company ends their stand places at events not over. For /pm
- 2026-12-03 · flagged [[Frontend Contract]]: New on backend main 5ba81b1 (F-24 S2, BI-27): GET and PUT /businesses/:id/events/:eventId/team; codes E_BUSINESS_09 (400), E_EXHIBITOR_02 (404), E_EXHIBITOR_03 (409), E_EXHIBITOR_04 (409); levelLabel on the pass and event mode. The Frontend API Guide's Companies section is updated. For /frontend
- 2026-12-03 · flagged [[FD-27 Events During Frontend Delivery]]: levelLabel is new on POST /rings/:eventRingId/pass and on GET /events/:id/mode (pass.levelLabel), backend main 5ba81b1: the level's words, Exhibitor · {company} for a stand team member, whose ticket.type reads the same and ticket.price and currency are null. BI-26 updated. For /frontend
- 2026-12-03 · flagged [[QB-21 Events During QA Backend]]: Backend main 5ba81b1 (F-24 S2) adds levelLabel to POST /rings/:eventRingId/pass and GET /events/:id/mode; for a stand team member (role EXHIBITOR, on a stand) ticket.type reads Exhibitor · {company} and ticket.price and currency are null. Pass and hub rows may need the new field; QB-21 was run before it. For /qa
