---
id: QB-27
type: qa-backend
module: dashboard
feature: licences
status: failing
scope: feature
screens: []
depends: ["BD-52 Licences Backend Delivery", "BI-34 Licences Backend Integration", "S-129 Licences Story"]
affects: ["S-129 Licences Story"]
related: ["FR-55 Licences Frontend Requirements", "D-78 Licences in the first release", "D-75 Three team roles across all company events", "GET /licences/plans", "GET /businesses/:id/licence", "GET /businesses/:id/licence/usage", "POST /businesses/:id/licence/requests", "POST /businesses/:id/licence/renewals", "PATCH /businesses/:id/licence/business-details", "GET /admin/licences", "GET /admin/licences/counts", "GET /admin/licences/:businessId", "POST /admin/licences/:businessId/verify", "POST /admin/licences/:businessId/ask", "POST /admin/licences/:businessId/grant", "POST /admin/licences/:businessId/decline", "PATCH /admin/licences/:businessId", "POST /admin/licences/:businessId/suspend", "POST /admin/licences/:businessId/restore", "GET /admin/companies", E_LICENCE_01, E_LICENCE_02, E_LICENCE_03, E_LICENCE_04, E_LICENCE_05, E_LICENCE_06, E_LICENCE_07, E_LICENCE_08, E_LICENCE_09, E_LICENCE_10, E_LICENCE_11]
pending: []
unmet: ["[[BD-52 Licences Backend Delivery]]: S3 · at the attendee limit the registration form shows the event is full; the event still reads open (B29)", "[[BD-52 Licences Backend Delivery]]: S3 · the owner is told in the app near and at a limit; the notices are stored and no route lists them (B30)", "[[BD-52 Licences Backend Delivery]]: S3 · inviting an exhibitor is refused at the exhibitor limit; no invite route exists (B31)", "[[BD-52 Licences Backend Delivery]]: S7 · open renewals and upgrades are listed with Requested; the row keeps the licence's own status (B34)"]
created: 2026-12-30
updated: 2026-12-30
tags: [qa-backend, qa-backend/failing, module/dashboard, layer/qa]
---

# 🧪 Licences · QA Backend

**Feature:** [[F-62 Licences]] · **Verifies:** [[BD-52 Licences Backend Delivery]] against [[S-129 Licences Story]] and [[FR-55 Licences Frontend Requirements]], with the shapes and codes of [[BI-34 Licences Backend Integration]] · **Verdict:** Failing on backend `main` `dd01990` (2026-12-30): 44 of 49 rows as expected, 4 story parts unmet, no bug

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against [[BI-34 Licences Backend Integration]] and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** [[S-129 Licences Story|S-129]] S1 to S11: asking, reading, limits, renewing, verification, the end, and the staff's list, verify, ask, grant, decline, change, suspend and restore.

**Not covered here:**

- **S12, buying online:** later, with Stripe.
- **The words on the screens** and the meters' colours: QA Frontend.
- **Payouts** (S5, S8): the backend has none, so verification is checked on publishing only.
- **Creating an event at the event limit** (S3): S-129 and S-120 disagree and the PM has not answered. B27 records what the build does, without a verdict on the story.

## How to run

- **The build:** the commit alone, installed from the lockfile, type check and unit tests first, then the built API on a free local port. Routes under `/api/v1`.
- **The database:** a fresh local PostgreSQL with PostGIS, every migration applied, dropped after the run.
- **People:** SA a super admin, AD an operator (`ADMIN`). Company K, active: owner O, ST staff of the events team, DS a door scanner, M a member outside the events team. X a stranger. Company E, an exhibitor, with its owner EO.
- **Time** (an end date near or past) is moved in the database where no route sets it.
- Rows run in order; later rows build on earlier ones.

## Expected behaviour

### Asking for a licence (S1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | X, any signed-in user | `GET /licences/plans` | 200, three plans: `STARTER` 2 / 2000 / 10, `STANDARD` 5 / 5000 / 20, `CUSTOM` with `limits` null; `price` and `currency` null on each | ✅ |
| B2 | K never asked | O `GET /businesses/K/licence` | 200, `state` `NONE`, `plan`, `limits`, `usage` and `verification` null | ✅ |
| B3 | — | O asks with one of the four details missing, then empty, then an unknown plan, then a website that is not a URL | 400 each, no `errorCode`; nothing is written | ✅ |
| B4 | — | ST, then M, `POST /businesses/K/licence/requests` | 403 `E_BUSINESS_05` each | ✅ |
| B5 | — | O sends the same valid request twice at the same moment, plan `STARTER` | one 201 with `state` `WAITING`, `verification.status` `PENDING` and `openRequest.kind` `NEW`; the other 409 `E_LICENCE_01` | ✅ |
| B6 | B5 | O creates a draft event, then `POST /organizer/events/:eventId/publish` on a complete one | the draft is 201; publishing is 403 `E_LICENCE_08` | ✅ |

### Reading it (S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B7 | B5 | O, ST, DS, M, X `GET /businesses/K/licence` | O and ST 200; DS and M 403 `E_EVENTS_TEAM_05`; X 404 `E_BUSINESS_01` | ✅ |
| B8 | B5 | ST's body against O's | ST gets `verification.details` and `askedMessage` null and `choices` empty; O gets the details sent | ✅ |
| B9 | B5, nothing granted | O `GET /businesses/K/licence/usage` | 409 `E_LICENCE_03` | ✅ |

### Staff: list, ask, grant, verify (S7, S8, S9)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B10 | B5 | AD `GET /admin/licences?filter=TO_VERIFY`, then O the same | AD 200 with K's row, `status` `REQUESTED`; O 403 | ✅ |
| B11 | — | AD calls verify, ask, grant, decline, change, suspend and restore on K | 403 each; nothing is written | ✅ |
| B12 | B5 | SA `POST …/ask` with a message, then with none | 201, `verificationSteps.status` `MORE_DETAILS_ASKED`; the second is 400. O reads the message, the request still waits | ✅ |
| B13 | B12 | O `PATCH …/business-details { country }` | 200, `verification.status` `PENDING`, `askedMessage` null | ✅ |
| B14 | B5 | SA `POST …/grant { requestId }` with no reason; then an amount with no currency | 400 each | ✅ |
| B15 | B5 | SA grants with `requestId`, a reason, amount, currency and reference | 201: `limits` the Starter's, `endsAt` one year from now, `status` `TO_VERIFY`, `grants[0]` with the reason, the payment and SA as `grantedBy` | ✅ |
| B16 | B15 | O reads the licence; O and ST publish the complete draft | `state` `ACTIVE`, no reason and no payment anywhere in the body; publishing 403 `E_LICENCE_09` | ✅ |
| B17 | B15 | SA `POST …/verify` twice | 201 `VERIFIED`, then 409 `E_ADMIN_LICENCE_04` with `state` and `verification` | ✅ |
| B18 | B17 | O publishes the complete draft | 201, the event is published | ✅ |
| B19 | K holds a licence | SA grants K with no `requestId`; O asks again | 409 `E_LICENCE_02` each | ✅ |
| B20 | a company that never asked | SA grants it directly with `plan` `STANDARD`, `verified` false; a second company with `verified` true; a third with `verified` `"yes"` | 201 `TO_VERIFY`; 201 `ACTIVE`; 400 | ✅ |
| B21 | a company that asked | SA declines with no reason, then with one; then again | 400; 201 with an empty body; 409 `E_ADMIN_LICENCE_03`. The owner reads `NOT_GRANTED`, never the reason, and can ask again | ✅ |

### Usage and limits (S2, S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B22 | K's draft, a published and a cancelled event, two people registered, one of them then cancelled | O `GET …/usage` | `events.used` counts all three; `attendees.used` 1; one row per event with its `state` and counts | ✅ |
| B23 | attendee limit set so that 80% is used | O reads the licence | `nearLimit` true, `limitReached` false | ✅ |
| B24 | one place left | two people `POST /events/:id/registrations` at the same moment | one 201, one 409 `E_LICENCE_06`; `attendees.used` equals `max`, `limitReached` true; the people already registered stay | ✅ |
| B25 | B24 | one registered person cancels, then the refused one registers | 201: the place was freed | ✅ |
| B26 | exhibitor limit reached, E invited (written in the database) | EO accepts twice | 409 `E_LICENCE_07` twice; E is still invited; one notice to O | ✅ |
| B27 | events used at or past the limit | O creates another draft | recorded only: 201 `DRAFT` in this build (see *Scope*) | recorded |
| B28 | as many events published in the year as the limit | O publishes one more complete draft | 409 `E_LICENCE_05`; `licence.blockedBy` on its checklist is `EVENT_LIMIT` | ✅ |
| B29 | the attendee limit reached | a visitor `GET /events/:id` | the event says it is full (S3, "the registration form shows people that the event is full") | ❌ not built: registering is 409 `E_LICENCE_06`, but the event still reads `OPEN` and `allSoldOut` false |
| B30 | 80%, then 100%, reached | O looks for the notice in the app | a route lists the owner's notices (S3, "The owner is told in the app") | ❌ not built: the notices are stored, no route lists them |
| B31 | the exhibitor limit reached | O invites another exhibitor | refused with the exhibitor limit (S3) | ❌ not built: no route invites an exhibitor |

### Renew, upgrade, business details (S4, S5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B32 | K on `STARTER`, active | O reads `choices`; ST reads them | O: `RENEW` ending a year after the current end, `STANDARD` and `CUSTOM` with the same end; ST: empty | ✅ |
| B33 | B32 | O asks `STANDARD`, then `RENEW`; ST asks | 201 `openRequest.kind` `UPGRADE`, limits unchanged; 409 `E_LICENCE_01`; 403 `E_BUSINESS_05` | ✅ |
| B34 | B33 | AD reads K's row in the staff list | the open request is listed with `REQUESTED` (S7) | ❌ differs: the request is there as `openRequest`, the row's `status` is `NEAR_LIMIT` |
| B35 | B33 | SA grants the upgrade with an `endsAt`, then without | 400; 201 with 5 / 5000 / 20 at once and the same `endsAt` | ✅ |
| B36 | — | O asks `RENEW`; SA grants it with a plan, then without | 400; 201 with the same limits and `endsAt` one year later than before | ✅ |
| B37 | K verified, an event published | O changes the legal name | `verification.status` `PENDING`; publishing another is 403 `E_LICENCE_09`; the published event stays up | ✅ |
| B38 | verified again | O changes only the country | stays `VERIFIED` | ✅ |

### The end, changes, suspending (S6, S10, S11)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B39 | — | SA `PATCH …` with no reason; with only a reason; with a limit below what is used; with an end in the past | 400; 400; 400 `E_ADMIN_LICENCE_05` with `field` and `used`; 400 `E_ADMIN_LICENCE_06` | ✅ |
| B40 | — | SA changes the attendees and the end date, with a reason | 200, `plan` `CUSTOM`; the audit entry `licence.change` holds the old and new values and the reason | ✅ |
| B41 | the end date 20 days away | O reads; AD filters `ENDING_SOON` | `endingSoon` true, `daysLeft` 20; K is listed | ✅ |
| B42 | the end date past | O reads, publishes, edits a draft; a person registers at the live event; O reads `choices` | `ENDED`, `daysLeft` 0; 403 `E_LICENCE_10`; the edit 200; the registration 201; only `RENEW` | ✅ |
| B43 | active again | SA suspends with no reason, with one, and again | 400; 201; 409 `E_ADMIN_LICENCE_04` | ✅ |
| B44 | B43 | O and ST read; O publishes and edits a draft; a person registers at the live event | `SUSPENDED` with staff's reason; 403 `E_LICENCE_11` with `reason`; the edit 200; the registration 201 | ✅ |
| B45 | B44 | SA restores, twice | 201 with the same `endsAt`, publishing works; 409 `E_ADMIN_LICENCE_04` | ✅ |

### Counts, search, audit trail (S7, S9)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B46 | the state after B45 | AD `GET /admin/licences/counts` against `meta.total` of each filter | equal for `endingSoon`, `nearLimit`, `toVerify`, `suspended` and `all` | ✅ |
| B47 | — | SA `GET /admin/companies?search=` with part of O's Pin name, K's name, K's website | K each time, with its `licenceState` | ✅ |
| B48 | the run so far | AD `GET /admin/audit-logs?resourceType=licence&resourceId=K` | one entry for each verify, ask, grant, decline, change, suspend and restore on K, with the staff member as `actor`; no business detail in any | ✅ |
| B49 | — | SA on an unknown company: detail, verify, grant | 404 `E_ADMIN_LICENCE_02`, 404 `E_ADMIN_LICENCE_02`, 404 `E_ADMIN_LICENCE_01` | ✅ |

## State diagram

```mermaid
stateDiagram-v2
  [*] --> NONE
  NONE --> WAITING: owner asks
  NONE --> ACTIVE: staff grant unasked
  WAITING --> ACTIVE: staff grant
  WAITING --> NOT_GRANTED: staff decline
  NOT_GRANTED --> WAITING: owner asks again
  ACTIVE --> SUSPENDED: staff suspend
  SUSPENDED --> ACTIVE: staff restore
  ACTIVE --> ENDED: end date passed
  ENDED --> ACTIVE: renewal granted
```

Publishing needs `ACTIVE` **and** a verified business.

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| not of the company, or no such company | 404 | `E_BUSINESS_01` | each other |
| of the company, not of the events team (a door scanner too) | 403 | `E_EVENTS_TEAM_05` | each other |
| not the owner, on a write | 403 | `E_BUSINESS_05` | — |
| a request already waits | 409 | `E_LICENCE_01` | — |
| a licence is already held | 409 | `E_LICENCE_02` | — |
| no licence granted yet | 409 | `E_LICENCE_03` | — |
| publish: none · not verified · ended · suspended | 403 | `E_LICENCE_08` · `_09` · `_10` · `_11` | — |
| publish at the event limit | 409 | `E_LICENCE_05` | — |
| no attendee place · no exhibitor place | 409 | `E_LICENCE_06` · `E_LICENCE_07` | — |
| an operator on a staff action | 403 | — | any role refusal |

## Privacy and access checks

- The legal details and staff's message reach the owner and staff only, never the events team (B8).
- The reason of a grant or a decline, and the payment, never reach the company (B16, B21).
- A stranger cannot tell a company with a licence from one that does not exist (B7).
- The business details are never copied into the audit trail (B48).

## Verdict

- Run on: 2026-12-30 · build: backend `main` `dd01990` (cloned alone; type check and build clean, unit tests 3,490/3,490; 46 migrations on an empty database, PostgreSQL 17.4 with PostGIS 3.6.2; the built API on a local port, signed tokens) · result: **failing** · failing rows: B29, B30, B31, B34 · story parts unmet: S3 (three), S7 · bugs: none
- **As expected:** B1–B26, B28, B32, B33, B35–B49. Asking, granting, verifying, the event and attendee limits, renewing, upgrading, the end, suspending and the audit trail behave as the story says; the last place never goes to two people.
- **Not built:** the event does not read as full at the attendee limit (B29), the owner cannot read their notices (B30), no exhibitor can be invited, so none is refused (B31).
- **Other than the story:** a renewal or an upgrade asked for is not tagged Requested in the staff's list (B34).
- **Recorded only:** B27, a draft past the event limit is made. The PM's question on S-129 stays open.
- **Written directly in the database:** dates near or past the end, E's invitation. "No route" (B30, B31) was tried on likely paths, because no note names one.

## Log

- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · written as a draft, B1–B49, from S-129 S1–S11, BD-52 and BI-34; not run
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · first run on backend `main` `dd01990`: 44 rows as expected, 4 story parts unmet (B29, B30, B31, B34), 1 recorded only. `draft` → `failing`
- 2026-12-30 · flagged [[BD-52 Licences Backend Delivery]]: QA on main dd01990, failing: S3 the event does not read full at the attendee limit, the owner cannot read their notices, no exhibitor invite (B29, B30, B31); S7 an open request is not tagged Requested (B34). For /backend
