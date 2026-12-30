---
id: BD-52
type: backend-delivery
module: dashboard
feature: licences
status: done
scope: feature
deployedTo: []
screens: []
depends: ["FR-55 Licences Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-129 Licences Story", "FR-55 Licences Frontend Requirements", "D-78 Licences in the first release", "D-42 An organizer is an approved company", "BD-45 Organizer Account & Team Backend Delivery", "BD-43 Operator Panel Backend Delivery", "BD-46 Event Setup & Publishing Backend Delivery"]
pending: ["[[F-39 Notifications]]: S3, S5, S6, S8, S9, S11 a route to read the owner's notices; they are written, nothing lists or sends them", "[[BD-49 Exhibitors & Booths Backend Delivery]]: S3 the invite asks the exhibitor limit; the check is written, no invite route exists", "[[S-129 Licences Story]]: S7 a renewal or an upgrade asked for reads Requested in the staff's list", "@pm: S3 refuse creating an event at the event limit, or not; S-129 and S-120 disagree"]
created: 2026-12-22
updated: 2026-12-30
tags: [backend-delivery, backend-delivery/done, module/dashboard, layer/backend]
---

# ✅ Licences · Backend Delivery

> ⚠ Affected by [[QB-27 Licences QA Backend]] (2026-12-30): QA on main dd01990, failing: S3 the event does not read full at the attendee limit, the owner cannot read their notices, no exhibitor invite (B29, B30, B31); S7 an open request is not tagged Requested (B34). For /backend

**Feature:** [[F-62 Licences]] · **Status:** Done · **Integration guide:** [[BI-34 Licences Backend Integration]] · **Requirements:** [[FR-55 Licences Frontend Requirements]] · **QA:** [[QB-27 Licences QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-22, when [[FR-55 Licences Frontend Requirements|FR-55]] was approved.

[[S-129 Licences Story|S-129]] S1–S11 is on the backend's `main` (`929242b`, pushed 2026-12-28; the grant's `verified` corrected at `997fe14`), but for the gaps below.

## Endpoints, tables and code

All under `/api/v1`, bearer auth. On the company's routes, anyone outside the company gets 404 `E_BUSINESS_01`. "Owner only" answers 403 `E_BUSINESS_05` to another member; "events team" is the owner and `STAFF`, and answers 403 `E_EVENTS_TEAM_05` to anyone else of the company, a door scanner included. On the staff's routes, "staff" is `SUPER_ADMIN` and `ADMIN`; a refused role is 403 with no code.

**The company's side**

| Method · path | Who | What | Story part |
|---|---|---|---|
| `GET /licences/plans` | any signed-in user | `[{ id: STARTER \| STANDARD \| CUSTOM, name, limits, price, currency }]`; `limits` null on `CUSTOM`; `price` and `currency` null on all | [[S-129 Licences Story\|S-129]] S1 |
| `GET /businesses/:id/licence` | events team | `state`, `plan`, `limits`, `startsAt`, `endsAt`, `daysLeft`, `endingSoon`, `suspendedReason`, `verification`, `openRequest`, `usage`, `choices`; the business details, staff's message and `choices` to the owner only | S1–S6, S11 |
| `GET /businesses/:id/licence/usage` | events team | `{ businessId, yearStartsAt, usage, events[]: { eventId, name, state, attendees, exhibitors } }`, newest first, unpaged; 409 `E_LICENCE_03` with no licence | S2 |
| `POST /businesses/:id/licence/requests` | owner only | `{ plan, legalName, registrationNumber, country, website }`, all required; answers the licence, `WAITING`; 409 `E_LICENCE_01` one waits, 409 `E_LICENCE_02` one is held | S1 |
| `POST /businesses/:id/licence/renewals` | owner only | `{ choice: RENEW \| STANDARD \| CUSTOM }`; answers the licence with its `openRequest`; 409 `E_LICENCE_01`, `E_LICENCE_03`, `E_LICENCE_04` | S4 |
| `PATCH /businesses/:id/licence/business-details` | owner only | any of the four details; answers the licence; 409 `E_LICENCE_03` with no licence and no open request | S5 |

**The staff's side**

| Method · path | Who | What | Story part |
|---|---|---|---|
| `GET /admin/licences` | staff | `filter`: `ALL`, `ENDING_SOON`, `NEAR_LIMIT`, `TO_VERIFY`, `SUSPENDED`; `limit` 20, at most 50, `skip`; one row per licence or open first request, to verify and requested first, then ending soon, then near a limit, by end date within each | S7 |
| `GET /admin/licences/counts` | staff | `{ all, licences, endingSoon, nearLimit, toVerify, suspended }` | S7 |
| `GET /admin/licences/:businessId` | staff | the row with the owner's Pin name, members, drafts, the business details and every grant with its reason and payment; 404 `E_ADMIN_LICENCE_02` | S7, S8 |
| `POST /admin/licences/:businessId/verify` | super admin | no body; 404 `E_ADMIN_LICENCE_02`, 409 `E_ADMIN_LICENCE_04` | S8 |
| `POST /admin/licences/:businessId/ask` | super admin | `{ message }`, sent to the owner; same errors; asking again replaces the message | S8 |
| `POST /admin/licences/:businessId/grant` | super admin | `{ requestId?, plan?, events?, attendees?, exhibitors?, endsAt?, reason, verified?, paymentAmount?, paymentCurrency?, paymentReference? }`; 404 `E_ADMIN_LICENCE_01`, 409 `E_ADMIN_LICENCE_03`, 409 `E_LICENCE_02`, 400 `E_ADMIN_LICENCE_05`, `E_ADMIN_LICENCE_06` | S9 |
| `POST /admin/licences/:businessId/decline` | super admin | `{ requestId, reason }`; answers nothing; 409 `E_ADMIN_LICENCE_03` | S9 |
| `PATCH /admin/licences/:businessId` | super admin | `{ reason, events?, attendees?, exhibitors?, endsAt? }`; 404 `E_ADMIN_LICENCE_02`, 400 `E_ADMIN_LICENCE_05`, `E_ADMIN_LICENCE_06` | S10 |
| `POST /admin/licences/:businessId/suspend` | super admin | `{ reason }`, sent to the owner; 404 `E_ADMIN_LICENCE_02`, 409 `E_ADMIN_LICENCE_04` | S11 |
| `POST /admin/licences/:businessId/restore` | super admin | no body; same errors | S11 |
| `GET /admin/companies` | staff | the company search of a grant: `search` on the owner's Pin name, the company's name or its website; active companies only, A to Z, each with its `licenceState` | S9 |

**Other routes that ask the licence**

| Method · path | What it asks | Refusal |
|---|---|---|
| `POST /organizer/events/:eventId/publish` | may the company publish now | 403 `E_LICENCE_08` none granted, 403 `E_LICENCE_11` suspended (`reason`), 403 `E_LICENCE_10` ended, 403 `E_LICENCE_09` not verified, 409 `E_LICENCE_05` event limit; the first that applies |
| `GET /organizer/events/:eventId/checklist` | the same, before Publish | none; `licence.blockedBy` names it |
| `POST /events/:id/registrations`, `POST /orders`, `POST /orders/:id/simulated-payment`, `POST /organizer/events/:eventId/free-tickets` | is there room for the attendees | 409 `E_LICENCE_06` |
| `POST /businesses/:id/event-invitations/:eventId/accept` | is there room for an exhibitor | 409 `E_LICENCE_07`; the invitation stays open and the organizer's owner gets a notice, once a day per company and event |
| `POST /businesses/:id/events-team` | was a licence ever granted | 409 `E_BUSINESS_10` |

`GET /organizer/workspaces`, `GET /businesses/:id` (`licenceState`, the owner only) and `GET /admin/stats` (`organizers`, `openLicenceRequests`, `businessesToVerify`) read the same state.

**Error codes added:** `E_LICENCE_01`–`E_LICENCE_11`, `E_ADMIN_LICENCE_01`–`E_ADMIN_LICENCE_06`. Beside the code, `E_LICENCE_11` carries `reason`; `E_ADMIN_LICENCE_03` `requestStatus`; `E_ADMIN_LICENCE_04` `state` and `verification`; `E_ADMIN_LICENCE_05` `field` and `used`; `E_ADMIN_LICENCE_06` `field`.

**Removed:** `GET` and `POST /businesses/:id/organizer-request` ([[BD-45 Organizer Account & Team Backend Delivery|BD-45]]) and the staff's `/admin/organizer-requests` routes ([[BD-44 Organizers & Events Oversight Backend Delivery|BD-44]]). `E_BUSINESS_04`, `E_BUSINESS_06` and the `E_ADMIN_ORGANIZER_…` codes are retired.

**Tables / models:** migration `20261222131000_licences`: `Licence` (`licences`: one per company, plan, three limits, start, end, suspension with its reason), `LicenceGrant` (`licence_grants`: every grant with its reason, the payment made outside the app and who granted it), `LicenceRequest` (`licence_requests`: `NEW`, `RENEWAL` or `UPGRADE`; `WAITING`, `GRANTED` or `DECLINED`; one waiting per company by a unique index), `BusinessVerification` (`business_verifications`: the four details, `PENDING`, `MORE_DETAILS_ASKED` or `VERIFIED`, staff's message). `BusinessOrganizerRequest` is kept but nothing reads it; a later migration drops it.

**Code:** `src/modules/licence/` (the two controllers, the rules in `licence-rules.ts`, what counts in `licence-usage.service.ts`, the publish check, the limits, the notices and the hourly warnings, each its own service); `src/modules/admin/admin-licence.controller.ts` and `admin-licence.service.ts`; `admin-company.controller.ts` for the search; `src/modules/event/event-places.service.ts`, `src/modules/event-setup/event-publish.gate.ts` and `src/modules/exhibitor/exhibitor-invitation.service.ts` where other features ask it. Tests: unit specs beside the services and `test/licence.e2e-spec.ts`.

## How it works

**Standing.** A company's state is read in one place: its licence if it holds one (`SUSPENDED`, else `ENDED` past its end date, else `ACTIVE`), otherwise its newest request (`WAITING`, `NOT_GRANTED`), otherwise `NONE`. No company route grants or verifies anything: a request goes to staff.

**Publishing** needs a live licence and a verified business. Drafts never ask. A suspended or an ended licence stops new publishing only: drafts are edited, live events run on and take registrations up to the limit.

**What counts.** Everything reads one query, over the licence year, which is counted from `startsAt`: a renewal opens a new year when the current one is over, an upgrade does not. An event counts from the day it is created, a draft and a cancelled one included, until it is deleted; in a later year only a draft, a new event, or one that was not over when the year began. An attendee is a registration made in the year and not cancelled, on an event that is not cancelled; an exhibitor's stand team is not counted. An exhibitor counts once it accepted.

**At a limit.** The place that would pass the limit is refused, under a lock on the licence, so two people never take the last one. Paid team seats nobody is on yet are held against the attendee limit. The event limit is compared at Publish with the events already published in the year, not with the drafts.

**Verification.** A changed legal name or registration number takes a verified business back to `PENDING`, and publishing waits; published events stay up. Any save clears what staff asked for.

**Grants.** A first licence runs a year from the grant unless an end date is set. A renewal keeps the limits and adds a year to the current end date. An upgrade changes the limits at once and keeps the end date. A limit cannot be set below what is used, drafts included. A changed limit makes the plan `CUSTOM`.

**Every staff action** writes its audit entry (`licence.verify`, `licence.ask`, `licence.grant`, `licence.decline`, `licence.change`, `licence.suspend`, `licence.restore`; resource `licence`, the company's id) and the owner's notice in the same transaction. `licence.change` keeps the old and new values. The business details are never copied into the audit trail.

**Notices** are rows of `notifications` for the company's owner, each told once: at 80% and at 100% of a limit, once per limit and licence year (again when the limit changes); 30 days before the end; and after each staff action. The two warnings also come from a pass the module runs every hour. A decline tells the owner only that the request was not granted.

**Carried over.** The migration copies every older organizer request into `licence_requests` with its id, as `NEW` and `CUSTOM` (approved as `GRANTED`, declined as `DECLINED`, pending as `WAITING`). A company whose newest request was approved got a `STANDARD` licence for one year from the day the migration ran, with a grant whose reason says so, and is `VERIFIED` with no business details stored. A company still waiting stays waiting, its check `PENDING`.

### What exists

- Everything in the tables above, on `main`.

### Gaps

- **S3, S5, S6, S8, S9, S11 · the notices can't be read.** They are written, but no route lists them and nothing is pushed or emailed: [[F-39 Notifications]].
- **S3 · inviting an exhibitor.** The check at the exhibitor limit is written (409 `E_LICENCE_07`), but no route invites an exhibitor yet, so nothing calls it: [[BD-49 Exhibitors & Booths Backend Delivery|BD-49]].
- **S3 · the registration form does not know the attendee limit in advance.** The event's reads do not say it; the refusal comes when the registration is sent (409 `E_LICENCE_06`).
- **S5, S8 · payouts.** The backend has none, so there is nothing for verification to hold back but publishing: [[F-27 Payments & Orders]].
- **S7 · a renewal or an upgrade asked for is not tagged Requested.** It is `openRequest` on a row that keeps the licence's own status and place in the order; no filter lists the open ones.
- **S1 · the plans' prices** are null until the owner sets them ([[D-78 Licences in the first release|D-78]]).
- **Held:** refusing to create an event at the event limit (S3). S-120 S2 always allows a draft and D-78 puts the limit on publishing; the code follows them. The PM settles it on [[S-129 Licences Story|S-129]].
- The deploy of `ca2d955` to a server is not confirmed, so `deployedTo` stays empty.

## Log

- 2026-12-22 · `in-progress`: [[FR-55 Licences Frontend Requirements|FR-55]] approved by khaled; gaps listed against S-129 · `/backend`
- 2026-12-22 · flagged [[S-129 Licences Story]]: S3 refuses to create an event at the event limit, while S-120 S2 always allows a draft and D-78 puts the limit on publishing: which one? Held until answered. For /pm
- 2026-12-28 · merged to the backend's `main` (`929242b`, pushed) · S-129 S1–S11, but for the gaps above · BI-34 written · `/backend`
- 2026-12-28 · merged to the backend's `main` (`997fe14`; `d9e8c2c`, no migration) · S9 `verified` on a grant is true or false, as a boolean or as that word; anything else is a 400, and `"false"` no longer verifies the business. Written up 2026-12-30 · `/backend`
