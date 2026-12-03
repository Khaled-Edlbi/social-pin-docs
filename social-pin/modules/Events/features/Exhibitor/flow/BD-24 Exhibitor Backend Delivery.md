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
affects: ["BI-27 Exhibitor Backend Integration", "BD-15 Companies Backend Delivery", "BI-21 Companies Backend Integration"]
related: ["D-42 An organizer is an approved company", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "F-15 Companies", "F-23 Events During", "F-49 Exhibitors & Booths", "Ring Access Model", "POST /businesses", "PATCH /businesses/:id", "POST /businesses/:id/finish", "GET /businesses/:id", "E_BUSINESS_01", "E_BUSINESS_05", "E_BUSINESS_07", "E_BUSINESS_08", "E_FILE_04"]
pending: ["[[FR-24 Exhibitor Frontend Requirements]]: S2: an accepted company Ring invitation makes a BusinessMember ACTIVE with joinedAt; the stand team per event (GET / PUT), each registered as an exhibitor with their own Event Ring and pass (D-52)", "[[FR-24 Exhibitor Frontend Requirements]]: S3: the organizer's invitations with booth, payment status and file requests; accept (an order through the shared checkout, none for a free booth) and decline, 409 E_EXHIBITOR_01; a file per request", "[[FR-24 Exhibitor Frontend Requirements]]: S5: Discoverable per event, a suggestion switch only", "[[FR-24 Exhibitor Frontend Requirements]]: S6: booth analytics as counts, leads only who connected or met, the leads CSV (D-51)", "@khaled: the migration 20261203120000_business_setup has run only on a scratch database: apply it to the real ones (pnpm prisma:deploy); pnpm test:e2e was not run"]
created: 2026-10-18
updated: 2026-12-03
tags: [backend-delivery, backend-delivery/done, module/events, layer/backend]
---

# ✅ Exhibitor · Backend Delivery

**Feature:** [[F-24 Exhibitor]] · **Status:** Done · **Integration guide:** [[BI-27 Exhibitor Backend Integration]] · **Requirements:** [[FR-24 Exhibitor Frontend Requirements]] · **QA:** [[QB-24 Exhibitor QA Backend]]

What the backend shipped for [[S-59 Exhibitor Story]] and how it works, as on backend `main` `490c16c` (pushed 2026-12-03): the merge of `BD-24/business/business-setup` @ `21effdb`, **S1, the business account setup**. S2 to S6 are not built: they are in *Gaps* and in `pending`.

## Endpoints, tables and code

**Endpoints** (all signed in, `/api/v1`, open to any authenticated user; the owner checks are in the service)

| Endpoint | Who | Answers | Story |
|---|---|---|---|
| `POST /businesses` | anyone who owns no business | 201 `{ businessId, ringId, status: "DRAFT" }`; 409 `E_BUSINESS_07`; 400 validation | S1, step 1 |
| `PATCH /businesses/:id` | the owner, while `DRAFT` or `ACTIVE` | 200, the owner's `GET /businesses/:id` body; 400 `E_FILE_04`; 403 `E_BUSINESS_05`; 404 `E_BUSINESS_01` | S1, each later step |
| `POST /businesses/:id/finish` | the owner | 201 `{ businessId, ringId, status: "ACTIVE" }`; 400 `E_BUSINESS_08` with `missing`; 403 `E_BUSINESS_05`; 404 `E_BUSINESS_01` | S1, *Finish* |
| `GET /businesses/:id` (changed, [[BD-15 Companies Backend Delivery\|BD-15]]'s route) | someone who is part of the company; now also the owner of a `DRAFT` | 200, the detail with the new `setup` (the owner's, `null` for anyone else); 404 `E_BUSINESS_01` | S1, reopening a draft |

**Error codes** (`src/common/enums/error-code.enum.ts`)

| Code | Status | Meaning |
|---|---|---|
| `E_BUSINESS_07` | 409 | I already own a business, whatever its status: one per person ([[S-29 Companies Story\|S-29 P14]]). New, the name FR-24 proposed |
| `E_BUSINESS_08` | 400 | The setup is not complete: the body's `missing` lists the empty required fields. New, the name FR-24 proposed |
| `E_BUSINESS_05` | 403 | Part of an `ACTIVE` company, but not its owner (reused) |
| `E_BUSINESS_01` | 404 | Anyone else: no such business, someone else's draft, one I'm not part of (reused) |
| `E_FILE_04` | 400 | The logo or a file is not one of mine (reused) |

**Tables / models:** `Business`, `Ring` (as before), and from migration `20261203120000_business_setup` (additive only):

- `businesses.setup_step` (`INT NOT NULL DEFAULT 1`, a check `≥ 1`): the setup's step reached.
- `businesses.social_links` (`TEXT[]`, default empty).
- a partial unique index `businesses_one_per_owner` on `owner_user_id WHERE deleted_at IS NULL`: one business per person, races included.

`about` is stored in the existing `description` column; `tags[]` in `BusinessTag`, `fileIds[]` in `BusinessFile`.

### How it works

- **Step 1, `POST /businesses`.** Body: `name` (required, ≤ 120), `website` (required, a URL, scheme optional), `industry` and `activity` (optional). One transaction: the `Business` as `DRAFT` with `setupStep` 1 and the caller its owner; then its card Ring, `type CORPORATE`, owned by the caller, `businessId` set to the business, named after the company (" (2)" on a clash with one of the caller's Rings), private default settings, no members; then `Business.ringId` set to that Ring. Both or neither ([[S-29 Companies Story|S-29 P2]]). `RingService.createCompanyRing` is the only code that makes a card Ring. A caller who owns any business not deleted, **whatever its status**, gets 409 `E_BUSINESS_07`; two at once are caught by the unique index and answered the same.
- **Each later step, `PATCH /businesses/:id`.** Any subset of `name`, `website`, `industry`, `activity`, `tags[]` (≤ 20, deduped ignoring case), `address`, `phone` (international), `email`, `poBox`, `socialLinks[]` (URLs, ≤ 10), `about` (≤ 2000), `logoFileId`, `videoUrl`, `fileIds[]` (≤ 20), `setupStep` (1–20). A field left out is untouched; a list sent replaces the stored one (`[]` empties it); `null` clears `industry`, `activity`, `address`, `phone`, `email`, `poBox`, `about`, `logoFileId` and `videoUrl`, and is a 400 on the others. **`setupStep` is stored only when it is higher than the stored one**: going back to an earlier step never moves a draft back (the code's reading; FR-24 does not say). The logo and the files must be the caller's own (`FileService.assertOwnFiles`, 400 `E_FILE_04`). The same route edits the company once `ACTIVE`.
- **Finish, `POST /businesses/:id/finish`.** `DRAFT` → `ACTIVE`, the write guarded on `status = DRAFT` so two at once activate once. **Required, in the setup's order: `name`, `website`, `industry`, `email`, `about`** (`FINISH_REQUIRED_FIELDS` in `src/prisma/validators/business.validator.ts`); one still empty or blank is 400 `E_BUSINESS_08` with `missing` in that order, so `missing[0]` is the earliest step, and nothing changes. Finish on an `ACTIVE` business reads and writes nothing and answers the same 201.
- **Reopening a draft, `GET /businesses/:id`.** The owner now reads their own `DRAFT` (the access engine's `ownDraft` option); anyone else still gets 404 `E_BUSINESS_01`. The new `setup` is the owner's alone (`null` for anyone else): `{ status, setupStep, website, industry, activity, about, tags[], address, phone, email, poBox, socialLinks[], videoUrl, fileIds[], missing[] }`, `missing` being what *Finish* would still refuse for (always `[]` once `ACTIVE`); the name and the logo are the detail's existing `name` and `logoFileId`. `GET /businesses/mine` is unchanged: its `meta.ownedBusinessId`, `ownedBusinessStatus` and `ownedBusinessName` still describe a draft.
- **Access** ([[Ring Access Model]]): `RingAccessService.assertCompanyOwner` answers the owner's `DRAFT` or `ACTIVE` business; someone part of the company who is not its owner gets 403, anyone else 404.

### Readings the code took (not decided in S-59)

S-59's *Open questions* leave two points open; the code does this until they are decided:

- **A draft's Ring shows in My Rings before *Finish*.** `GET /rings` lists every Ring the caller owns that is not deleted. It has no members, so no viewer sees it; the owner can use it like any of their Rings (invite to it). Someone who joins it before *Finish* is not part of the company yet: that needs an `ACTIVE` business.
- **A company `PENDING_REVIEW`, `REJECTED` or `SUSPENDED`** answers 404 `E_BUSINESS_01` on `GET /businesses/:id`, `PATCH` and *Finish*, **its owner included**, as before; *Finish* never moves it. It still counts for one business per person (409 `E_BUSINESS_07`), and `GET /businesses/mine` still tells the owner its id, name and status.

### What exists

- S1: the setup saving as it goes, from step 1 to *Finish*, and the owner reopening a draft.
- Schema from before: `Exhibitor`, `ExhibitorDocument`, `Booth`, `AnalyticsEvent`; `EventParticipant.role` has `EXHIBITOR`.
- Tests: `pnpm typecheck` clean, `pnpm test` 72 suites, 1,750 tests passing on the branch and on `main` after the merge (new specs for the business service, the access engine's `ownDraft` and `assertCompanyOwner`, `FileService.assertOwnFiles`, `RingService.createCompanyRing`). `pnpm test:e2e` not run.

### Gaps

S1:

- The logo is checked to be the caller's file, not that it is an image.
- The owner can still delete the card Ring with `DELETE /rings/:id` (as before); `Business.ringId` then names a deleted Ring and *Finish* does not check for it.
- Renaming the company does not rename its card Ring.

Not built, in `pending`:

- S2, the team: an accepted company Ring invitation does not yet make a `BusinessMember` `ACTIVE` with `joinedAt`; the stand team per event, each registered as an exhibitor with their own Event Ring and pass (D-52). Its path is to be named here: `/events/:id/exhibitors/:exhibitorId` is [[F-23 Events During|F-23]]'s.
- S3, the booth: the organizer's invitations, accept (an order through the shared checkout, none for a free booth) and decline (409 `E_EXHIBITOR_01`), file requests with an upload each. `ExhibitorDocument.fileId` is required today, so a request with no file yet needs a schema change.
- S5: *Discoverable* per event (today `Business.isAiDiscoverable` is per company).
- S6: analytics as counts only, leads only who connected or met, the leads CSV (D-51). No service writes `AnalyticsEvent` yet.

## Log

- 2026-10-18 · split out of [[F-24 Exhibitor]] when the vault moved to layers
- 2026-12-03 · `tickets/backend/M-05-events/F-24-exhibitor/FR-24-accepted` · [[FR-24 Exhibitor Frontend Requirements]] approved by khaled after the backend review against S-59 and backend `main` `f8b2e2f`: `todo` → `in-progress`. *Gaps* rewritten from the approved list. Cleared FR-24's two flags (2026-11-30, 2026-12-01): both answered by the review. Nothing shipped yet
- 2026-12-03 · `BD-24/business/business-setup` @ `21effdb` merged to backend `main` `490c16c` (pushed) · S-59 S1 · shipped `POST /businesses`, `PATCH /businesses/:id`, `POST /businesses/:id/finish`, and the owner's `DRAFT` with `setup` on `GET /businesses/:id`; `E_BUSINESS_07`, `E_BUSINESS_08`; migration `20261203120000_business_setup`. *Finish* requires `name`, `website`, `industry`, `email`, `about`. `in-progress` → `done`, with one `pending` entry per part still to build (S2, S3, S5, S6) and one for the migration. The Backend Integration note written and `current`. The backend repo names the branch card code first, not `events/F-24/…`
- 2026-12-03 · flagged [[FD-28 Exhibitor Frontend Delivery]]: S1 the business setup is on backend main 490c16c, BI-27 Exhibitor Backend Integration current: POST /businesses (step 1, name and website, gives the DRAFT and its Ring), PATCH /businesses/:id (each step with setupStep), POST /businesses/:id/finish (400 E_BUSINESS_08 with missing; required name, website, industry, email, about), GET /businesses/:id gives the owner their DRAFT with setup. Codes E_BUSINESS_07, E_BUSINESS_08. FR-24's first line still reads API Integration: not yet. S2, S3, S5, S6 not built. For /frontend
- 2026-12-03 · flagged [[S-59 Exhibitor Story]]: S1 shipped on backend main 490c16c. Two readings the code took on S-59's open questions, until they are decided: (1) a draft's Ring is listed in its owner's GET /rings before Finish, with no members; (2) a company PENDING_REVIEW, REJECTED or SUSPENDED is 404 E_BUSINESS_01 on GET, PATCH and Finish, its owner included, and still counts for one per person; only GET /businesses/mine tells the owner it exists. Also taken: going back to an earlier step never lowers setupStep. For /pm
