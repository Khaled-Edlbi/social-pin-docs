---
id: FR-24
type: frontend-requirements
module: events
feature: exhibitor
status: approved
scope: feature
screens: [s63, s64, s65, s72]
approvedBy: "khaled"
approvedAt: 2026-12-03
owner: "Omar Fostok"
depends: ["S-59 Exhibitor Story"]
affects: ["BD-24 Exhibitor Backend Delivery"]
related: ["D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "D-42 An organizer is an approved company", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-16 Files load from signed links that expire in 15 minutes", "FR-15 Companies Frontend Requirements", "FR-17 Ring Invitations & Join Frontend Requirements", "FR-21 Event Ring Auto-creation Frontend Requirements", "FR-22 Events Before Frontend Requirements", "FR-27 Payments & Orders Frontend Requirements", "BD-15 Companies Backend Delivery", "S-64 Meetings Story", "F-49 Exhibitors & Booths"]
created: 2026-10-18
updated: 2026-12-09
tags: [frontend-requirements, frontend-requirements/approved, module/events, layer/frontend]
---

# 📨 Exhibitor · Frontend Requirements

**Feature:** [[F-24 Exhibitor]] · **Status:** Approved by the backend 2026-12-03 (the setup saving step by step added 2026-12-01; one row corrected, see *Log*) · **Story:** [[S-59 Exhibitor Story]] (approved 2026-11-30) · **API Integration:** [[BI-27 Exhibitor Backend Integration]] (S1, S2, S3, S5, S6; a paid booth's checkout not built: [[BD-24 Exhibitor Backend Delivery]]) · **Delivery:** [[FD-28 Exhibitor Frontend Delivery]] (done @ `081ac8d` on the API, S1, S2, S3, S5, S6, 2026-12-09)

What the client needs from the backend to build every part of [[S-59 Exhibitor Story]], S1 to S6 and the exhibitor tools, and whether each need is met today. **Rewritten 2026-11-30** from the approved story and [[D-51 A lead is someone who connected or met|D-51]], [[D-52 Each stand team member gets their own Event Ring and pass|D-52]].

**Four rules that shape every row below:**

1. **An exhibitor is a company** ([[D-42 An organizer is an approved company|D-42]]): the setup's step 1 creates the company, as `DRAFT`, and its first company Ring in one transaction ([[S-29 Companies Story|S-29 P2]]); each later step saves; *Finish* makes it `ACTIVE` ([[S-59 Exhibitor Story|S-59 S1]], [[S-29 Companies Story|S-29 P13]], decided by Omar Fostok 2026-12-01). The app never creates the Ring on its own.
2. **Counts, never names; leads only who connected or met** ([[D-51 A lead is someone who connected or met|D-51]]): the server never sends who scanned, opened the Ring or watched the deck or video; the leads CSV carries only what each lead's card shows the exhibitor.
3. **Money through the shared checkout** (S3): the booth is paid like a ticket order, simulated until Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]); a free booth skips payment.
4. **The organizer is in the Dashboard** ([[F-49 Exhibitors & Booths]]): the app reads the invitation, the booth, the payment status and the file requests; there is **no "Message the organizer"** call.

## Per screen

### [[Screen Index#s63|s63]] Business account setup (S1)

- Reached from YOUR BUSINESS ACCOUNT on s72 ([[FR-15 Companies Frontend Requirements|FR-15]], `meta.ownsBusiness` ✅ on `GET /businesses/mine`) and from *Exhibiting?* → *Set up* on s50 ([[FR-22 Events Before Frontend Requirements|FR-22]]).
The setup **saves as it goes** ([[S-59 Exhibitor Story|S-59 S1]]):

- **Step 1, `POST /businesses`** ✅ with step 1's fields, **`name` and `website` at least** (`industry`, `activity` when step 1 has them) → **the company as `DRAFT` and its first company Ring, in one transaction**: `Business.ringId` and the Ring's `businessId` set together, me its owner and the Ring's owner; answers `{ businessId, ringId }`. Both or neither. **One business per person** ([[S-29 Companies Story|S-29 P14]]): a second `POST`, whether the first is `DRAFT` or `ACTIVE`, is 409 `E_BUSINESS_07`.
- **Each later step, `PATCH /businesses/:id`** ✅ with that step's fields (`tags[]`, `address`, `phone`, `email`, `poBox`, `socialLinks[]`, `about`, `logoFileId`, `videoUrl`, `fileIds[]`), and the step reached (`setupStep`); saved when the step is done. The same route edits the company later, once `ACTIVE`. **The owner only** (403 `E_BUSINESS_05`). Files and the logo upload first (`POST /files` ✅).
- **The last step, *Finish*: `POST /businesses/:id/finish`** ✅ → `ACTIVE`: listed, and open to its team. A required field still empty is **400 `E_BUSINESS_08`** with `missing: [field…]`; the app takes the owner to the step that holds the first one. Which fields *Finish* requires is the backend's to name in [[BD-24 Exhibitor Backend Delivery|BD-24]]; the app shows whatever `missing` lists. *Finish* on a company already `ACTIVE` changes nothing.
- **Reopening a draft:** `GET /businesses/:id` ✅ answers **the owner their own `DRAFT`** (today it is 404 for anything not `ACTIVE`) with `status`, `setupStep` and the fields filled, so the setup reopens at the step after the last one saved. To anyone else a `DRAFT` stays 404 `E_BUSINESS_01`, listed for nobody. The s72 row that reads "Finish setting up {name}" comes from `GET /businesses/mine` ([[FR-15 Companies Frontend Requirements|FR-15]], [[S-29 Companies Story|S-29 P13]]).
- After *Finish*: refetch `GET /businesses/mine` ✅ (the company, `OWNER`, `ownsBusiness: true`) and `GET /rings` ✅; the Ring-forming motion once (a fade with reduced motion).

### [[Screen Index#s63|s63]] The team on the stand (S2)

- Colleagues are invited through **S-33's invitations** on the company Ring ([[FR-17 Ring Invitations & Join Frontend Requirements|FR-17]] ✅); one who accepts is part of the company (`BusinessMember` `ACTIVE` with `joinedAt`, [[BD-15 Companies Backend Delivery|BD-15]]); an `INVITED` row is not yet a member.
- The stand team for an event: `GET` / `PUT /events/:id/exhibitors/:businessId/team { userIds }` ✅ (shipped as `/businesses/:id/events/:eventId/team`: [[BI-27 Exhibitor Backend Integration|BI-27]]) (the owner); each member is **registered as an exhibitor** of the event, with **their own Event Ring and pass** ([[D-52 Each stand team member gets their own Event Ring and pass|D-52]], [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]]), level "Exhibitor · {company}", **no ticket and no order**.

### [[Screen Index#s64|s64]], [[Screen Index#s65|s65]] The booth (S3)

- `GET /businesses/:id/event-invitations` ✅ (paged in the house envelope, with `discoverable` per row: [[BI-27 Exhibitor Backend Integration|BI-27]]) → each event that invited the company ([[F-49 Exhibitors & Booths|F-49]]): `{ eventId, eventName, dates, status: INVITED|ACCEPTED|DECLINED, boothPrice, currency, payment: { status: NONE|PAID|SIMULATED|FAILED } , booth: { code, hall } | null, fileRequests[] }`.
- **Accept:** `POST /businesses/:id/event-invitations/:eventId/accept` 🟡 (a free booth ✅; a paid booth 403 `E_EVENT_04` until [[F-27 Payments & Orders|F-27]], no `order` field: [[BI-27 Exhibitor Backend Integration|BI-27]]) → for a paid booth an order (`{ orderId, total, simulated }`) paid through **the shared checkout** ([[FR-27 Payments & Orders Frontend Requirements|FR-27]]: "Test payment: no money moves", Pay / Fail, development and staging only until Stripe; not on sale in production); **a free booth** answers with no order. Decline: `POST …/decline` ✅.
- **The booth** is shown once the organizer assigns it (`booth` not null); before that, "Your booth is not assigned yet".
- **The payment status** reads from `payment.status`; a simulated payment is marked simulated.
- **File requests:** each `{ id, label, dueAt, file: { name, url } | null }`; **an upload per item**: `POST /files` ✅ then `PUT …/file-requests/:requestId { fileId }` ✅ (answers the one request); a fulfilled one shows the file's name.
- **No "Message the organizer"** anywhere.

### [[Screen Index#s64|s64]] Incoming meetings (S4)

- The requests to the company's booth, accepting (offering slots) and declining with a reason are [[S-64 Meetings Story|S-64]]'s routes; this screen reads the booth's requests through those routes and links there; no exhibitor-specific meeting call.
- Tabs *Need action · N*, *Accepted · N*, *Declined*; *See booth analytics* → s65.

### [[Screen Index#s64|s64]] Discoverable via Gemma (S5)

- `PATCH /businesses/:id/events/:eventId { discoverable: boolean }` ✅ (a JSON boolean only; its state on the invitation row: [[BI-27 Exhibitor Backend Integration|BI-27]]), **off by default**: it only lets Smart Match suggest the exhibitor ([[FR-23 Events During Frontend Requirements|FR-23]] S6). **No route sends a meeting request on the exhibitor's behalf.**

### [[Screen Index#s65|s65]] Booth analytics and leads (S6)

- `GET /businesses/:id/events/:eventId/analytics?day=` ✅ (deck and video views since backend `main` `7b1af11`, reported by the attendee's stand screen with `POST /events/:id/exhibitors/:exhibitorId/views`: [[BI-27 Exhibitor Backend Integration|BI-27]]) → **counts only**: `qrScans`, `ringOpens`, `deckViews`, `videoViews`, `byHour[]`, per day, worked out on the server. **No list of who scanned, opened the Ring or viewed the deck or video.**
- `GET …/leads?limit=&skip=` ✅ (`MET` once meetings exist) → **only attendees who connected or met**: `{ name, pinName, fields: {…only what that person's card shows the exhibitor}, via: CONNECTED|MET, at }`, newest first; "Leads · connected or met you".
- `GET …/leads.csv` ✅ → the same columns, **no email unless the card shows it**; made once and shared through the phone's share sheet.

### The exhibitor tools on s49

- "You exhibit · Booth {booth}" only when `amExhibitor` on `GET /events/:id` ([[FR-22 Events Before Frontend Requirements|FR-22]]); its rows read the counts above and the request count.

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Step 1: create the company `DRAFT` and its first company Ring together; a second refused | `POST /businesses` | ✅ ([[BI-27 Exhibitor Backend Integration\|BI-27]]) | S1 · S-29 P2, P14, D-42 |
| Save each later step while `DRAFT`, edit later when `ACTIVE`, the owner only | `PATCH /businesses/:id` | ✅ ([[BI-27 Exhibitor Backend Integration\|BI-27]]) | S1 · S-29 P13 |
| *Finish*: make it `ACTIVE`, or the missing fields | `POST /businesses/:id/finish` | ✅ (requires `name`, `website`, `industry`, `email`, `about`: [[BI-27 Exhibitor Backend Integration\|BI-27]]) | S1 · S-29 P13 |
| The owner reads their own `DRAFT`, with the step reached and the fields filled | `GET /businesses/:id` | ✅ (`setup`, the owner's: [[BI-27 Exhibitor Backend Integration\|BI-27]]) | S1 · S-29 P13 · [[BD-24 Exhibitor Backend Delivery\|BD-24]] |
| Whether I own a company (the s72 row) | `meta.ownsBusiness` on `GET /businesses/mine` | ✅ | S1 · [[FR-15 Companies Frontend Requirements\|FR-15]] |
| Invite the team | S-33's invitations | ✅ (accepting an invitation to the card Ring of an `ACTIVE` company makes a `BusinessMember` `ACTIVE` with `joinedAt`: [[BI-27 Exhibitor Backend Integration\|BI-27]]) | S2 · [[FR-17 Ring Invitations & Join Frontend Requirements\|FR-17]] |
| The stand team for an event, each with their own Event Ring and pass | `GET` / `PUT /events/:id/exhibitors/:businessId/team` | ✅ (as `GET` / `PUT /businesses/:id/events/:eventId/team`: [[BI-27 Exhibitor Backend Integration\|BI-27]]) | S2 · D-52 · [[FR-21 Event Ring Auto-creation Frontend Requirements\|FR-21]] |
| The organizer's invitations, booth, payment status, file requests | `GET /businesses/:id/event-invitations` | ✅ (invitations from the seed until F-49; `payment.status` always `NONE`: [[BI-27 Exhibitor Backend Integration\|BI-27]]) | S3 · F-49 |
| Accept (an order for a paid booth, none for a free one), decline | `POST …/event-invitations/:eventId/accept` / `decline` | 🟡 (a free booth and decline ✅; a paid booth 403 `E_EVENT_04` until F-27) | S3 · D-44 · [[FR-27 Payments & Orders Frontend Requirements\|FR-27]] |
| Upload a requested file | `POST /files`, `PUT …/file-requests/:requestId` | ✅ ([[BI-27 Exhibitor Backend Integration\|BI-27]]) | S3 |
| Incoming meetings at the booth | [[S-64 Meetings Story\|S-64]]'s routes | — | S4, linked |
| Discoverable via Gemma, a suggestion switch only | `PATCH /businesses/:id/events/:eventId { discoverable }` | ✅ (a JSON boolean only: [[BI-27 Exhibitor Backend Integration\|BI-27]]) | S5 |
| Booth analytics, counts only | `GET …/events/:eventId/analytics` | ✅ (deck and video views from `…/views`, since `7b1af11`) | S6 · D-51 |
| Leads, only connected or met, with what their card shows | `GET …/leads`, `GET …/leads.csv` | ✅ (connected; met once meetings exist: [[BI-27 Exhibitor Backend Integration\|BI-27]]) | S6 · D-51 |

## Behaviour expectations

- **Saving the setup:** each step saves when it's done, never on every keystroke; leaving mid-step keeps what the last save holds. A step that fails to save stays open with "Couldn't save. Try again."
- **Refetch:** s63 when it reopens a draft (`GET /businesses/:id`) and after *Finish*; the booth on focus (the organizer can assign it or request a file at any time); analytics and leads on focus and on pull.
- **Caching keys:** `business:{id}`, `business:{id}:eventInvitations`, `booth:{businessId}:{eventId}:analytics:{day}`, `booth:{businessId}:{eventId}:leads`. Dropped on sign-out.
- **Never:** create a Ring for the company on its own; show a name for a scan, a Ring open or a view; put an email in the CSV the card doesn't show; send a meeting request for the exhibitor; message the organizer.
- **Offline:** nothing queued; each write says it couldn't be sent.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]]); branch on status and endpoint until it is. The new codes are proposed.

| Status | ErrorCode | Where | Show |
|---|---|---|---|
| 404 | `E_BUSINESS_01` | any company read | "You're no longer part of this company" |
| 403 | `E_BUSINESS_05` | setup edits, the stand team, accepting, analytics | the owner's controls hidden |
| 409 | `E_BUSINESS_07` already own a company | setup, step 1 | "You already have a business account", open it (or reopen its draft) |
| 400 | `E_BUSINESS_08` setup not complete, with `missing` | *Finish* | go to the step holding the first missing field, each one marked |
| 409 | `E_EXHIBITOR_01` invitation already answered | accept, decline | refetch, no error |
| 400 | `E_FILE_04` not my file | file request upload | "Choose a file you uploaded" |
| — | simulated payment failed | accept | the failure state, retry on the same order ([[FR-27 Payments & Orders Frontend Requirements\|FR-27]]) |
| 403 | `E_EVENT_04` not on sale (production) | accept a paid booth | "Not on sale yet" |
| 401 | `E_AUTH_04` | all | sign in again |

## Blocked by

- [[BD-24 Exhibitor Backend Delivery|BD-24]]: every exhibitor route above, the setup's included: `POST /businesses` (the `DRAFT` and both links), `PATCH /businesses/:id`, `POST /businesses/:id/finish`. [[BD-15 Companies Backend Delivery|BD-15]]: `GET /businesses/:id` answering the owner their own `DRAFT`.
- [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]]: the stand team's Event Rings; [[FR-27 Payments & Orders Frontend Requirements|FR-27]]: the booth's order and the simulated payment.
- [[F-49 Exhibitors & Booths|F-49]]: the organizer's invitation, booth assignment and file requests in the Dashboard.
- [[S-64 Meetings Story|S-64]]: the meeting routes.
- [[S-87 Error Contract Story|Error Contract · S4–S8]]: the codes above are by status until then.

## Sign-off

- Approved by: khaled · on: 2026-12-03

## Log

- 2026-11-30 · `tickets/frontend/M-05-events/F-24-exhibitor/FR-24-rewrite-ready` · rewritten from [[S-59 Exhibitor Story]] (approved 2026-11-30), [[D-51 A lead is someone who connected or met|D-51]] and [[D-52 Each stand team member gets their own Event Ring and pass|D-52]]: the setup creating the company and its first Ring together (S-29 P2, as BD-15 asks: `Business.ringId` and `Ring.businessId` in one transaction, `ACTIVE`); the team through S-33 invitations; the stand team registered as exhibitors with their own Event Ring and pass; the booth invited, accepted and paid through the shared checkout (simulated until Stripe, free skips), its booth, payment status and file requests with an upload per item; incoming meetings linked to S-64; "Discoverable via Gemma" a suggestion switch only; analytics as counts, leads only who connected or met, the CSV with what each lead's card shows; no "Message the organizer". The old lines dropped; its four flags cleared (S-59, BD-15, S-53, S-29). Set `ready` (📨) on Omar Fostok's word for the backend's review; flagged [[BD-24 Exhibitor Backend Delivery]]
- 2026-12-01 · `tickets/frontend/M-05-events/F-24-exhibitor/FR-24-setup-saves` · S-59's decision of 2026-12-01 applied (the setup saves as it goes): step 1's `POST /businesses` (`name`, `website` at least) creates the company `DRAFT` with its first company Ring in one transaction, `{ businessId, ringId }`, a second 409 `E_BUSINESS_07`; `PATCH /businesses/:id` saves each later step with `setupStep` while `DRAFT` and edits later, owner only; `POST /businesses/:id/finish` makes it `ACTIVE`, or 400 `E_BUSINESS_08` (proposed) with `missing`; `GET /businesses/:id` answers the owner their own `DRAFT` with `setupStep` and the fields filled. Blocked by fixed: `POST /businesses` is BD-24's, not BD-15's. The S-59 and BD-15 flags cleared. Stays `ready` (📨) on Omar Fostok's word for the backend's review; flagged [[BD-24 Exhibitor Backend Delivery]] and [[BD-15 Companies Backend Delivery]].
- 2026-12-03 · `tickets/backend/M-05-events/F-24-exhibitor/FR-24-accepted` · backend review of the `ready` list against [[S-59 Exhibitor Story]] (approved 2026-11-30, S1–S6, the setup saving as it goes of 2026-12-01), D-42, D-44, D-51, D-52 and backend `main` `f8b2e2f`: `ready` → `approved` by khaled. Every ask matches the story and the decisions; the ✅ rows exist on `main` (`meta.ownsBusiness` on `GET /businesses/mine`, `POST /files`, S-33's invitations, `amExhibitor` on `GET /events/:id`) and the ❌ rows are still to build; `E_BUSINESS_07`, `E_BUSINESS_08` and `E_EXHIBITOR_01` are free and kept as named. One row corrected: *Invite the team* ✅ → 🟡: no code writes an `ACTIVE` `BusinessMember` with `joinedAt` when a company Ring invitation is accepted; that is BD-24's (S2), not BD-15's as *The team on the stand* says. Left to the backend at delivery, on khaled's word: (1) the stand team route's path: `/events/:id/exhibitors/:x` already takes an exhibitor id (F-23's `GET /events/:id/exhibitors/:exhibitorId`), so the team route will not put a business id there; BD-24 names the path; (2) *Discoverable* is kept per event as asked (today the flag `isAiDiscoverable` is per company); (3) the fields *Finish* requires and the new `setupStep` and `socialLinks` fields (`about` is the stored `description`); (4) the booth's `hall` is the stored `area`. For `/frontend`, outside the rows: the error body already carries `errorCode` (camelCase, on `main` since `70068f3`, as BI-21 says), so *Error states* can branch on it now; and a lapsed access token is a plain 401 with no code, `E_AUTH_04` is the refresh token's. [[BD-24 Exhibitor Backend Delivery]] → `in-progress`.
- 2026-12-03 · `docs/backend/M-05-events/F-24-exhibitor/BD-24-s3-s5-s6` · the S3, S5 and S6 rows marked from backend `main` `6dfabe5` ([[BI-27 Exhibitor Backend Integration]]): the invitations, decline, a file per request, *Discoverable* (a JSON boolean only), leads and the CSV ✅; accept 🟡 (a free booth ✅, a paid booth 403 `E_EVENT_04` until F-27, no `order` field); analytics 🟡 (deck and video views always 0). The *API Integration* segment now names BI-27. Readings that differ from the rows (the list paged in the house envelope; `dates` as `{ startsAt, endsAt, timezone }`; `discoverable` on the invitation row; analytics adds `day`, `timezone`, `days`) are in BI-27; flagged [[FD-28 Exhibitor Frontend Delivery]] for `/frontend`.
