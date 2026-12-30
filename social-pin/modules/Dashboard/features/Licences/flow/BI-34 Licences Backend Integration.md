---
id: BI-34
type: backend-integration
module: dashboard
feature: licences
status: current
scope: feature
screens: []
depends: ["BD-52 Licences Backend Delivery"]
affects: ["frontend-delivery"]
related: ["FR-55 Licences Frontend Requirements", "S-129 Licences Story", "D-78 Licences in the first release", "D-75 Three team roles across all company events", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "BI-29 Organizer Account & Team Backend Integration", "BI-31 Event Setup & Publishing Backend Integration", "BI-18 Error Contract Backend Integration", "F-39 Notifications", "Frontend Contract", "Frontend API Guide"]
pending: []
created: 2026-12-28
updated: 2026-12-30
tags: [backend-integration, backend-integration/current, module/dashboard, layer/backend]
---

# 🔌 Licences · Backend Integration

**Feature:** [[F-62 Licences]] · **Backend:** [[BD-52 Licences Backend Delivery]] · **Requirements:** [[FR-55 Licences Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how the Dashboard calls what was delivered for [[S-129 Licences Story|S-129]] S1–S11. It matches the backend's `main` at `ca2d955` (pushed 2026-12-30). The screens are Start · Buy a licence, Organizer · Licence and Admin Console · Licences of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6); they have no ids in [[Screen Index]]. Every path is under `/api/v1` with the bearer token. Every `POST` answers 201.

## Screens → calls

### The company's side

`:id` is the company's `businessId`.

| Screen | The user does | Calls |
|---|---|---|
| Start · Buy a licence (S1) | opens it | `GET /licences/plans`; the company and its licence state come from `ownedCompany` on `GET /organizer/workspaces` ([[BI-29 Organizer Account & Team Backend Integration\|BI-29]]) |
| Start · Buy a licence (S1) | sends the request | `POST /businesses/:id/licence/requests` `{ plan, legalName, registrationNumber, country, website }` |
| Organizer · Licence (S2, S3, S5, S6) | opens it | `GET /businesses/:id/licence` |
| Organizer · Licence, *Where it is used* (S2) | reads the rows per event | `GET /businesses/:id/licence/usage`, only once a licence was granted |
| Organizer · Licence, *Renew or upgrade* (S4) | picks a choice and sends it | `POST /businesses/:id/licence/renewals` `{ choice }`, an `id` of `choices` |
| Organizer · Licence, *Update business details* (S5) | saves the form | `PATCH /businesses/:id/licence/business-details`, any of `{ legalName, registrationNumber, country, website }` |

### The staff's side

A licence is addressed by its company: there is one per company, and a first request has no licence yet.

| Screen | The user does | Calls |
|---|---|---|
| Admin Console · Licences (S7) | opens the list, picks a filter | `GET /admin/licences?filter=&limit=&skip=`, `GET /admin/licences/counts` |
| Admin Console · Licences (S7, S8) | selects a row | `GET /admin/licences/:businessId` |
| Verify (S8) | verifies the business | `POST /admin/licences/:businessId/verify`, no body |
| Ask for more details (S8) | sends a message | `POST /admin/licences/:businessId/ask` `{ message }` |
| Grant a licence (S9) | looks for the business | `GET /admin/companies?search=&limit=&skip=` |
| Grant a licence (S9) | grants a first licence, a renewal or an upgrade | `POST /admin/licences/:businessId/grant` (the body is below) |
| Decline (S9) | declines the open request | `POST /admin/licences/:businessId/decline` `{ requestId, reason }` |
| Save limits and end date (S10) | changes them | `PATCH /admin/licences/:businessId` `{ reason, events?, attendees?, exhibitors?, endsAt? }` |
| Suspend, restore (S11) | stops or gives back publishing | `POST /admin/licences/:businessId/suspend` `{ reason }`, `POST /admin/licences/:businessId/restore`, no body |
| Audit trail (S8–S11) | reads what staff did | `GET /admin/audit-logs?resourceType=licence&resourceId={businessId}`; one entry with its values, super admin only, `GET /admin/audit-logs/:id` |

## Flow

1. **Ask.** With `state` `NONE` or `NOT_GRANTED`, show the plans and send the request. The answer is the whole licence in `WAITING`: draw the screen from it. Drafts can be made from then on.
2. **Read.** `GET …/licence` draws the whole Organizer · Licence screen but the rows per event. Ask for `…/usage` only when `state` is `ACTIVE`, `SUSPENDED` or `ENDED`; before that it is 409 `E_LICENCE_03`.
3. **Staff answer.** Verifying and granting are two actions, in either order; `verified: true` on the grant does both. The company can publish once it holds a live licence **and** its business is `VERIFIED`.
4. **More details.** After *Ask*, `verification.status` is `MORE_DETAILS_ASKED` and the owner reads `askedMessage`. Any `PATCH …/business-details` answers it: the status is `PENDING` again and the message is cleared.
5. **Renew or upgrade.** Draw the cards from `choices` and send one `id`. `openRequest` is then set and `choices` is empty until staff answer. Nothing else changes until the grant.
6. **Every write answers the new state**, except *Decline*, which answers an empty body. After a staff action refetch the list and the counts.

## Shapes that matter

```json
// GET /licences/plans
[
  { "id": "STARTER", "name": "Starter",
    "limits": { "events": 2, "attendees": 2000, "exhibitors": 10 }, "price": null, "currency": null },
  { "id": "STANDARD", "name": "Standard",
    "limits": { "events": 5, "attendees": 5000, "exhibitors": 20 }, "price": null, "currency": null },
  { "id": "CUSTOM", "name": "Limits made for you", "limits": null, "price": null, "currency": null }
]

// GET /businesses/:id/licence (every company write answers the same)
{ "businessId": "uuid", "businessName": "TechSummit Ltd",
  "state": "ACTIVE", "plan": "STARTER",
  "limits": { "events": 2, "attendees": 2000, "exhibitors": 10 },
  "startsAt": "2026-12-22T09:00:00.000Z", "endsAt": "2027-12-22T09:00:00.000Z",
  "daysLeft": 359, "endingSoon": false, "suspendedReason": null,
  "verification": { "status": "VERIFIED", "submittedAt": "2026-12-22T08:00:00.000Z",
    "askedAt": null, "verifiedAt": "2026-12-22T09:00:00.000Z", "askedMessage": null,
    "details": { "legalName": "TechSummit Ltd", "registrationNumber": "CR-204518",
      "country": "Lebanon", "website": "https://techsummit.example" } },
  "openRequest": null,
  "usage": {
    "events": { "used": 1, "max": 2, "nearLimit": false, "limitReached": false },
    "attendees": { "used": 1700, "max": 2000, "nearLimit": true, "limitReached": false },
    "exhibitors": { "used": 10, "max": 10, "nearLimit": true, "limitReached": true } },
  "choices": [
    { "id": "RENEW", "limits": { "events": 2, "attendees": 2000, "exhibitors": 10 }, "endsAt": "2028-12-22T09:00:00.000Z" },
    { "id": "STANDARD", "limits": { "events": 5, "attendees": 5000, "exhibitors": 20 }, "endsAt": "2027-12-22T09:00:00.000Z" },
    { "id": "CUSTOM", "limits": null, "endsAt": "2027-12-22T09:00:00.000Z" } ] }

// openRequest, when there is one
{ "id": "uuid", "kind": "UPGRADE", "plan": "STANDARD", "requestedAt": "2026-12-28T09:00:00.000Z" }

// GET /businesses/:id/licence/usage
{ "businessId": "uuid", "yearStartsAt": "2026-12-22T09:00:00.000Z",
  "usage": { "events": {}, "attendees": {}, "exhibitors": {} },
  "events": [ { "eventId": "uuid", "name": "TechSummit '26", "state": "PUBLISHED",
    "attendees": 1700, "exhibitors": 10 } ] }
```

In the last shape the three meters of `usage` are those of `GET …/licence`; they are left empty here for room.

| Field | Values |
|---|---|
| `state` | `NONE` ask for one · `WAITING` the first request is with staff · `NOT_GRANTED` declined, ask again · `ACTIVE`, `SUSPENDED`, `ENDED` granted. A suspended licence reads `SUSPENDED` even after its end date |
| `plan` | `STARTER`, `STANDARD`, `CUSTOM`; the plan asked for while `WAITING`; null on `NONE` and `NOT_GRANTED` |
| `limits`, `startsAt`, `endsAt`, `daysLeft`, `usage` | null until a licence is granted; `daysLeft` is 0 once ended |
| `endingSoon` | true only while `ACTIVE` with 30 days or less to go: "Ends in {daysLeft} days" |
| `suspendedReason` | staff's reason, only while `SUSPENDED` |
| `verification` | null on `NONE` and `NOT_GRANTED` |
| `verification.status` | `PENDING`, `MORE_DETAILS_ASKED`, `VERIFIED` |
| `verification.submittedAt`, `askedAt`, `verifiedAt` | each null until it happened |
| `verification.askedMessage`, `verification.details` | sent to the owner only, null for staff of the team; `details` is null too when none were ever sent |
| `openRequest` | null when none waits; `kind` is `NEW`, `RENEWAL` or `UPGRADE`. Any member of the events team reads it |
| `choices` | `RENEW`, `STANDARD`, `CUSTOM`. Empty for anyone but the owner, without a licence and while a request is open. `STANDARD` only on a Starter licence; only `RENEW` once the end date passed. `endsAt` is the end date it would give |
| `nearLimit`, `limitReached` | from 80%, and at or past 100%. At 100% both are true |
| `usage.events[].state` | `DRAFT`, `PUBLISHED`, `OPEN` (published with no end date), `ENDED`, `CANCELLED` |

`GET /admin/licences` answers `{ data, meta: { total } }`, `limit` 20 by default and 50 at most:

```json
// one row of data
{ "businessId": "uuid", "businessName": "TechSummit Ltd", "logoFileId": null,
  "status": "NEAR_LIMIT", "verification": "VERIFIED", "plan": "STARTER",
  "limits": { "events": 2, "attendees": 2000, "exhibitors": 10 },
  "grantedBy": { "userId": "uuid", "pinName": "LayalH" },
  "startsAt": "2026-12-22T09:00:00.000Z", "endsAt": "2027-12-22T09:00:00.000Z", "daysLeft": 359,
  "suspendedReason": null, "usage": { "events": {}, "attendees": {}, "exhibitors": {} },
  "openRequest": { "id": "uuid", "kind": "UPGRADE", "plan": "STANDARD",
    "requestedAt": "2026-12-28T09:00:00.000Z", "note": null } }

// GET /admin/licences/:businessId: the row, and
{ "ownerPinName": "ZiadM", "website": "https://techsummit.example", "membersCount": 4, "draftsCount": 1,
  "askedAt": "2026-12-22T08:00:00.000Z",
  "verificationSteps": { "status": "VERIFIED", "submittedAt": "…", "askedAt": null, "verifiedAt": "…",
    "askedMessage": null, "details": { "legalName": "…", "registrationNumber": "…", "country": "…", "website": "…" } },
  "grants": [ { "id": "uuid", "kind": "NEW", "plan": "STARTER",
    "limits": { "events": 2, "attendees": 2000, "exhibitors": 10 }, "endsAt": "2027-12-22T09:00:00.000Z",
    "reason": "Paid by transfer",
    "payment": { "amount": "1200.00", "currency": "USD", "reference": "INV-2041" },
    "grantedBy": { "userId": "uuid", "pinName": "LayalH" }, "grantedAt": "2026-12-22T09:00:00.000Z" } ] }

// GET /admin/licences/counts
{ "all": 14, "licences": 12, "endingSoon": 1, "nearLimit": 2, "toVerify": 3, "suspended": 1 }

// POST /admin/licences/:businessId/grant
{ "requestId": "uuid", "plan": "CUSTOM", "events": 8, "attendees": 8000, "exhibitors": 30,
  "endsAt": "2027-12-28T00:00:00.000Z", "reason": "Paid by transfer", "verified": true,
  "paymentAmount": "1200.00", "paymentCurrency": "USD", "paymentReference": "INV-2041" }

// one row of data of GET /admin/companies
{ "id": "uuid", "initial": "T", "name": "TechSummit Ltd", "logoFileId": null, "domain": "techsummit.example",
  "industry": null, "city": "Beirut", "country": "Lebanon", "ownerPinName": "ZiadM", "licenceState": "NONE" }
```

| Field | Values |
|---|---|
| `filter` | `ALL` (the default), `ENDING_SOON`, `NEAR_LIMIT`, `TO_VERIFY`, `SUSPENDED` |
| `status` | the row's one tag, the first that applies: `REQUESTED` (a first request, no licence yet), `SUSPENDED`, `ENDED`, `TO_VERIFY`, `ENDING_SOON`, `NEAR_LIMIT`, `ACTIVE` |
| the staff row's `openRequest` | a renewal or an upgrade asked for shows here, beside the licence's own `status`; `note` is only on a request made before licences existed |
| `grantedBy` | the newest grant's staff member; null on a request, or once that account is gone; `pinName` may be null |
| `limits`, `startsAt`, `endsAt`, `daysLeft`, `usage` | null on `REQUESTED` |
| `website` | the company's own page; the one sent for the check is `verificationSteps.details.website` |
| `askedAt` | when the company first asked, or last asked again; null when staff granted it unasked |
| `payment` | null when neither an amount nor a reference was recorded |
| `all`, `licences` | `all` counts licences and open first requests, `licences` granted ones only; the other counts are the `meta.total` of their filter |
| `licenceState` | as `state` above |

**The grant's body, by case.** `reason` is always required.

| Granting | Send | The server does |
|---|---|---|
| a first licence | `requestId` when there is one; `plan` (left out, the request's); `events`, `attendees`, `exhibitors` with `CUSTOM`, and only then; `endsAt` for another end than one year | the licence starts now |
| a renewal | `requestId`; `endsAt` only for another end date; no `plan` and no limits | the same limits, one year more from the current end date |
| an upgrade | `requestId`; `plan` and limits as for a first licence; no `endsAt` | the new limits at once, the same end date |

## State to keep on the client

- Nothing of the licence is kept between sessions: the server says every state, count and flag.
- Caching keys: `licence:plans`, `company:{id}:licence`, `company:{id}:licence:usage`, `admin:licences:{filter}`, `admin:licences:{id}`, `admin:licences:counts`. There is no route for the request alone: it is `openRequest` on the licence.
- Replace `company:{id}:licence` with the answer of each company write, and refetch the workspaces ([[BI-29 Organizer Account & Team Backend Integration|BI-29]]) after a first request.
- Replace `admin:licences:{id}` with the answer of each staff write; refetch the list and the counts. After *Decline* refetch the row too: a company with no licence is 404 then.

## Errors to handle

`errorCode` is on the error body ([[BI-18 Error Contract Backend Integration|BI-18]]); a validation failure and the staff role's refusal have none. Extra fields sit beside the code in the body.

### The company's routes

| Status | ErrorCode | Where | Meaning | Show |
|---|---|---|---|---|
| 404 | `E_BUSINESS_01` | every `/businesses/:id/licence…` route | not part of the company, no such company, or a company that is not active | back to the chooser |
| 403 | `E_EVENTS_TEAM_05` | the two `GET`s | in the company, but neither its owner nor staff of its events team; a door scanner too | no Licence screen for them |
| 403 | `E_BUSINESS_05` | request, renewal, business details | not the owner | hide the action; on a refusal, "Only the company owner can do this." |
| 409 | `E_LICENCE_01` | request, renewal | a request is already waiting | refetch; show the open request |
| 409 | `E_LICENCE_02` | request | the company already holds a licence, an ended one included | refetch; show the licence and its choices |
| 409 | `E_LICENCE_03` | usage, renewal, business details | no licence was granted; for the business details, no open request either | refetch; show *Get a licence* or the waiting state |
| 409 | `E_LICENCE_04` | renewal | the choice is not offered any more | refetch; draw `choices` again |
| 400 | — | the three writes | a missing or empty detail, one over its length (200, 100, 100, 2048), a website that is not a URL, an unknown plan or choice | the field's error; `message` is a list |

### The staff's routes

| Status | ErrorCode | Where | Meaning | Show |
|---|---|---|---|---|
| 403 | — | every action | not a super admin; on the reads, not staff at all | hide the action; on a refusal, "Only the super admin can do this." |
| 404 | `E_ADMIN_LICENCE_01` | grant | no such company, or it is not active | "This company can't be granted a licence." |
| 404 | `E_ADMIN_LICENCE_02` | detail, verify, ask; change, suspend, restore | neither a licence nor an open request; for the last three, no licence | refetch the list |
| 409 | `E_ADMIN_LICENCE_03` | grant with `requestId`, decline | the request is not open; `requestStatus` is `GRANTED`, `DECLINED`, or null when it is not this company's | refetch the row; someone answered it |
| 409 | `E_ADMIN_LICENCE_04` | verify, ask, suspend, restore | already so; `state` (`WAITING`, `ACTIVE`, `SUSPENDED`, `ENDED`) and `verification` say how it stands. *Ask* on a verified business is refused this way too | refetch the row |
| 409 | `E_LICENCE_02` | grant without `requestId` | the company already holds a licence | open its row; change it there |
| 400 | `E_ADMIN_LICENCE_05` | grant (not a renewal), change | a limit below what is used; `field` is `events`, `attendees` or `exhibitors`, `used` the count | under that field: "{used} are already used." |
| 400 | `E_ADMIN_LICENCE_06` | grant, change | the licence would end in the past; `field` is `endsAt` | under the date |
| 400 | — | the writes with a body | no reason or message, or one over 1000 characters; an amount without its currency; no plan; limits on a plan other than `CUSTOM`, or missing on `CUSTOM`; a plan or limits on a renewal; `endsAt` on an upgrade; nothing to change | the field's error |

### Refusals other routes send

| Status | ErrorCode | Route | Meaning | Show |
|---|---|---|---|---|
| 403 | `E_LICENCE_08` | `POST /organizer/events/:eventId/publish` | no licence granted yet | "You can publish once Social Pin grants your licence." |
| 403 | `E_LICENCE_11` | same | suspended; `reason` is staff's | "Social Pin has suspended your licence: {reason}. Live events run to their end." |
| 403 | `E_LICENCE_10` | same | ended | "Your licence has ended. Renew it to publish." |
| 403 | `E_LICENCE_09` | same | the business is not verified yet | "Social Pin is checking your business. You can publish once it is verified." |
| 409 | `E_LICENCE_05` | same | the event limit of the licence year is reached | the event limit's line, with Renew or upgrade for the owner |
| 409 | `E_LICENCE_06` | `POST /events/:id/registrations`, `POST /orders`, `POST /orders/:id/simulated-payment`, `POST /organizer/events/:eventId/free-tickets` | the organizer's attendee limit is reached; nothing was written | to a visitor, the event is full; to the organizer, the attendee limit's line |
| 409 | `E_LICENCE_07` | `POST /businesses/:id/event-invitations/:eventId/accept` | the organizer's exhibitor limit is reached; the invitation stays open | "The organizer can't take more exhibitors right now." |
| 409 | `E_BUSINESS_10` | `POST /businesses/:id/events-team` | no licence was ever granted | the licence state ([[BI-29 Organizer Account & Team Backend Integration\|BI-29]]) |

Publish checks in the order of the table and answers the first that applies. `GET /organizer/events/:eventId/checklist` says it before the button is pressed: `licence.blockedBy` is `NO_LICENCE`, `SUSPENDED`, `ENDED`, `NOT_VERIFIED`, `EVENT_LIMIT` or null ([[BI-31 Event Setup & Publishing Backend Integration|BI-31]]).

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 401 | — | the access token is missing or expired | refresh once, then retry |
| 401 | `E_AUTH_04`, `E_AUTH_03` | session over, account suspended | sign in again |
| network or 5xx | — | nothing is known to be written | "This didn't load" · Try again |

## Rules the UI must respect

- Never compute a limit, a percentage, a count or the days left. Show **[PRICE]** when `price` is null.
- The owner alone asks, renews, upgrades and changes the business details. Staff of the events team read the licence; a door scanner does not.
- A request needs an active company: finish the company's setup first when `businessStatus` is not `ACTIVE`.
- After a decline the details sent before are not returned (`verification` is null): the form starts empty. The reason is never sent to the company.
- **A changed legal name or registration number stops publishing** until staff verify again; published events stay up. Ask before saving when `verification.status` is `VERIFIED`. The same happens the first time a company with `details` null sends them, all four then required: a company carried over from the older organizer request, or granted a licence unasked.
- Send `PATCH …/business-details` only when something changed: any save answers what staff asked for and clears their message.
- **What counts.** An event counts from the day it is created, a draft and a cancelled one included. An attendee counts when registered in the licence year, on any event of the company; a cancellation or a refund frees the place, and a cancelled event counts none. An exhibitor counts once it accepted.
- **The event limit stops publishing, not drafts.** Publish compares the events already published in the year; the meter counts drafts too. So `usage.events` can read "3 of 2" and an event can still be published. Trust `licence.blockedBy`, not the meter.
- **Attendees can be refused a little before the meter reads 100%:** paid team seats nobody is on yet are held against the limit but not counted in `usage`, and free tickets still waiting count when another one is sent.
- The attendee limit is not told in advance on the event's own reads: the app learns it when the registration or the order is refused.
- A licence that ended, or is suspended, still lets drafts be made and edited, and live events run and take registrations up to the limit.
- An ended licence offers only `RENEW`, and its year runs from the old end date, not from the grant.
- Staff: only a super admin acts; an operator (`ADMIN`) reads. A reason or a message is trimmed, required, and at most 1000 characters. The suspension's reason and the message of *Ask* **are sent to the owner**; the reasons of a grant, a decline and a change are not.
- Staff: when a request is open, send its `requestId`. A renewal or an upgrade can be granted only that way.
- Staff: drafts count when granting. A company with three drafts cannot be given two events: 400 `E_ADMIN_LICENCE_05`.
- Staff: changing any limit makes the plan read `CUSTOM`.
- Send `verified` as a JSON boolean and the limits as JSON numbers, and leave out a field that is empty. `verified` also takes the words `"true"` and `"false"`; anything else, `null` included, is a 400. An empty string in a limit is read as 0.
- `paymentAmount` is a string with up to two decimals, `paymentCurrency` three capital letters; they come together. `paymentReference` can be sent alone.
- `search` matches part of the owner's Pin name, the company's name or its website. A company whose `licenceState` is `ACTIVE`, `SUSPENDED` or `ENDED` cannot be picked.

## Not available yet

- **Reading the notices.** The server writes the owner's notices (80%, 100%, 30 days before the end, granted, declined, changed, verified, more details asked, suspended, restored, an exhibitor refused), but no route lists them and nothing is pushed or emailed: [[F-39 Notifications]]. Until then the licence screen is the only place the owner learns any of it.
- **Inviting an exhibitor.** The organizer has no invite route yet, so its refusal at the exhibitor limit is not reachable: [[F-49 Exhibitors & Booths]] ([[S-129 Licences Story|S-129]] S3).
- **Refusing to create an event at the event limit** (S3): held, the question is on [[S-129 Licences Story|S-129]]. `POST /organizer/workspaces/:businessId/events` always makes the draft.
- **Payouts** (S5, S8): there are none in the backend, so verification holds back publishing only.
- **The plans' prices** (S1): null until the owner sets them ([[D-78 Licences in the first release|D-78]]).
- **Buying or renewing online** (S12): later, with Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]).

## Checklist

- [ ] *Get a licence* shows on `NONE` and `NOT_GRANTED`, to the owner only.
- [ ] The licence screen is drawn from `state`, `endingSoon`, `verification.status` and `openRequest`; each has its look.
- [ ] `…/usage` is asked for only once a licence was granted.
- [ ] The renew and upgrade cards come from `choices`, never from the plan's name.
- [ ] Saving a new legal name or registration number warns that publishing stops until the check.
- [ ] Publish shows its own line for each of `E_LICENCE_05`, `E_LICENCE_08`, `E_LICENCE_09`, `E_LICENCE_10` and `E_LICENCE_11`.
- [ ] The staff list shows a renewal or an upgrade from `openRequest`, whatever the row's `status`.
- [ ] The grant form sends the body of its case, `verified` as a boolean, and no empty field.
- [ ] An operator sees no action; a super admin's list and counts refetch after each one.
- [ ] Each error above maps to its screen.

## Log

- 2026-12-28 · flagged [[S-129 Licences Story]]: S1-S11 are on main. Open: S3 creating an event at the limit; S7 a renewal or an upgrade asked for is not tagged Requested; drafts count against a grant; companies approved before licences got Standard for one year, verified, a rule no decision sets. For /pm
