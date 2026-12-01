---
id: FR-24
type: frontend-requirements
module: events
feature: exhibitor
status: ready
scope: feature
screens: [s63, s64, s65, s72]
owner: "Omar Fostok"
depends: ["S-59 Exhibitor Story"]
affects: ["BD-24 Exhibitor Backend Delivery"]
related: ["D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "D-42 An organizer is an approved company", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-16 Files load from signed links that expire in 15 minutes", "FR-15 Companies Frontend Requirements", "FR-17 Ring Invitations & Join Frontend Requirements", "FR-21 Event Ring Auto-creation Frontend Requirements", "FR-22 Events Before Frontend Requirements", "FR-27 Payments & Orders Frontend Requirements", "BD-15 Companies Backend Delivery", "S-64 Meetings Story", "F-49 Exhibitors & Booths"]
created: 2026-10-18
updated: 2026-11-30
tags: [frontend-requirements, frontend-requirements/ready, module/events, layer/frontend]
---

# 📨 Exhibitor · Frontend Requirements

> ⚠ Affected by [[S-59 Exhibitor Story]] (2026-12-01): S1 now says how the setup saves (decided by Omar Fostok): step 1 saves and creates the company as a draft with its first company Ring; each later step saves; Finish makes it active, listed and open to its team, and the Ring forms then. Stopping halfway keeps the draft, listed for nobody; My companies' Business account row reads "Finish setting up {name}" and reopens the setup at the step where the owner stopped (S-29 P13). One business per person: a second creation is refused (S-29 P14). Open: the row for a company under review, rejected or suspended, and whether a draft's Ring shows in My Rings.

> ⚠ Affected by [[BD-15 Companies Backend Delivery]] (2026-12-01): FR-15 is approved with S-29 P13 and P14. Two things for this list: (1) P13 has the owner of an unfinished business read DRAFT on GET /businesses/mine and reopen the setup where they stopped, but the setup here is one POST /businesses that creates the business ACTIVE at once, with no way to save or reopen an unfinished one, so nothing can produce that state: say how a setup is saved part-way, or that it is not; (2) POST /businesses is this feature's route (BD-24), not BD-15's as Blocked by says; its 409 E_BUSINESS_07 for a second business is kept as named. For /frontend

**Feature:** [[F-24 Exhibitor]] · **Status:** Ready, 2026-11-30 (waiting on the backend's review) · **Story:** [[S-59 Exhibitor Story]] (approved 2026-11-30) · **API Integration:** not yet (no exhibitor routes: [[BD-24 Exhibitor Backend Delivery]]) · **Delivery:** [[FD-28 Exhibitor Frontend Delivery]] (demo only)

What the client needs from the backend to build every part of [[S-59 Exhibitor Story]], S1 to S6 and the exhibitor tools, and whether each need is met today. **Rewritten 2026-11-30** from the approved story and [[D-51 A lead is someone who connected or met|D-51]], [[D-52 Each stand team member gets their own Event Ring and pass|D-52]].

**Four rules that shape every row below:**

1. **An exhibitor is a company** ([[D-42 An organizer is an approved company|D-42]]): the setup creates the company and its first company Ring in one step ([[S-29 Companies Story|S-29 P2]]); the app never creates the Ring on its own.
2. **Counts, never names; leads only who connected or met** ([[D-51 A lead is someone who connected or met|D-51]]): the server never sends who scanned, opened the Ring or watched the deck or video; the leads CSV carries only what each lead's card shows the exhibitor.
3. **Money through the shared checkout** (S3): the booth is paid like a ticket order, simulated until Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]); a free booth skips payment.
4. **The organizer is in the Dashboard** ([[F-49 Exhibitors & Booths]]): the app reads the invitation, the booth, the payment status and the file requests; there is **no "Message the organizer"** call.

## Per screen

### [[Screen Index#s63|s63]] Business account setup (S1)

- Reached from YOUR BUSINESS ACCOUNT on s72 ([[FR-15 Companies Frontend Requirements|FR-15]], `meta.ownsBusiness` ✅ on `GET /businesses/mine`) and from *Exhibiting?* → *Set up* on s50 ([[FR-22 Events Before Frontend Requirements|FR-22]]).
- `POST /businesses` ❌ `{ name, industry, activity, tags[], address, phone, email, website, poBox, socialLinks[], about, logoFileId, videoUrl, fileIds[] }` → **the company and its first company Ring, in one transaction**: `Business.ringId` and the Ring's `businessId` set together, the business `ACTIVE`, me its owner and the Ring's owner (as [[BD-15 Companies Backend Delivery|BD-15]] asks); answers `{ businessId, ringId }`. Files and the logo upload first (`POST /files` ✅).
- After it: refetch `GET /businesses/mine` ✅ (the company, `OWNER`, `ownsBusiness: true`) and `GET /rings` ✅; the Ring-forming motion once (a fade with reduced motion).
- Editing later: `PATCH /businesses/:id` ❌ (the owner only).

### [[Screen Index#s63|s63]] The team on the stand (S2)

- Colleagues are invited through **S-33's invitations** on the company Ring ([[FR-17 Ring Invitations & Join Frontend Requirements|FR-17]] ✅); one who accepts is part of the company (`BusinessMember` `ACTIVE` with `joinedAt`, [[BD-15 Companies Backend Delivery|BD-15]]); an `INVITED` row is not yet a member.
- The stand team for an event: `GET` / `PUT /events/:id/exhibitors/:businessId/team { userIds }` ❌ (the owner); each member is **registered as an exhibitor** of the event, with **their own Event Ring and pass** ([[D-52 Each stand team member gets their own Event Ring and pass|D-52]], [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]]), level "Exhibitor · {company}", **no ticket and no order**.

### [[Screen Index#s64|s64]], [[Screen Index#s65|s65]] The booth (S3)

- `GET /businesses/:id/event-invitations` ❌ → each event that invited the company ([[F-49 Exhibitors & Booths|F-49]]): `{ eventId, eventName, dates, status: INVITED|ACCEPTED|DECLINED, boothPrice, currency, payment: { status: NONE|PAID|SIMULATED|FAILED } , booth: { code, hall } | null, fileRequests[] }`.
- **Accept:** `POST /businesses/:id/event-invitations/:eventId/accept` ❌ → for a paid booth an order (`{ orderId, total, simulated }`) paid through **the shared checkout** ([[FR-27 Payments & Orders Frontend Requirements|FR-27]]: "Test payment: no money moves", Pay / Fail, development and staging only until Stripe; not on sale in production); **a free booth** answers with no order. Decline: `POST …/decline` ❌.
- **The booth** is shown once the organizer assigns it (`booth` not null); before that, "Your booth is not assigned yet".
- **The payment status** reads from `payment.status`; a simulated payment is marked simulated.
- **File requests:** each `{ id, label, dueAt, file: { name, url } | null }`; **an upload per item**: `POST /files` ✅ then `PUT …/file-requests/:requestId { fileId }` ❌; a fulfilled one shows the file's name.
- **No "Message the organizer"** anywhere.

### [[Screen Index#s64|s64]] Incoming meetings (S4)

- The requests to the company's booth, accepting (offering slots) and declining with a reason are [[S-64 Meetings Story|S-64]]'s routes; this screen reads the booth's requests through those routes and links there; no exhibitor-specific meeting call.
- Tabs *Need action · N*, *Accepted · N*, *Declined*; *See booth analytics* → s65.

### [[Screen Index#s64|s64]] Discoverable via Gemma (S5)

- `PATCH /businesses/:id/events/:eventId { discoverable: boolean }` ❌, **off by default**: it only lets Smart Match suggest the exhibitor ([[FR-23 Events During Frontend Requirements|FR-23]] S6). **No route sends a meeting request on the exhibitor's behalf.**

### [[Screen Index#s65|s65]] Booth analytics and leads (S6)

- `GET /businesses/:id/events/:eventId/analytics?day=` ❌ → **counts only**: `qrScans`, `ringOpens`, `deckViews`, `videoViews`, `byHour[]`, per day, worked out on the server. **No list of who scanned, opened the Ring or viewed the deck or video.**
- `GET …/leads?limit=&skip=` ❌ → **only attendees who connected or met**: `{ name, pinName, fields: {…only what that person's card shows the exhibitor}, via: CONNECTED|MET, at }`, newest first; "Leads · connected or met you".
- `GET …/leads.csv` ❌ → the same columns, **no email unless the card shows it**; made once and shared through the phone's share sheet.

### The exhibitor tools on s49

- "You exhibit · Booth {booth}" only when `amExhibitor` on `GET /events/:id` ([[FR-22 Events Before Frontend Requirements|FR-22]]); its rows read the counts above and the request count.

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Create the company and its first company Ring together, `ACTIVE` | `POST /businesses` | ❌ | S1 · S-29 P2, D-42 · [[BD-15 Companies Backend Delivery\|BD-15]] |
| Edit the company | `PATCH /businesses/:id` | ❌ | S1 |
| Whether I own a company (the s72 row) | `meta.ownsBusiness` on `GET /businesses/mine` | ✅ | S1 · [[FR-15 Companies Frontend Requirements\|FR-15]] |
| Invite the team | S-33's invitations | ✅ | S2 · [[FR-17 Ring Invitations & Join Frontend Requirements\|FR-17]] |
| The stand team for an event, each with their own Event Ring and pass | `GET` / `PUT /events/:id/exhibitors/:businessId/team` | ❌ | S2 · D-52 · [[FR-21 Event Ring Auto-creation Frontend Requirements\|FR-21]] |
| The organizer's invitations, booth, payment status, file requests | `GET /businesses/:id/event-invitations` | ❌ | S3 · F-49 |
| Accept (an order for a paid booth, none for a free one), decline | `POST …/event-invitations/:eventId/accept` / `decline` | ❌ | S3 · D-44 · [[FR-27 Payments & Orders Frontend Requirements\|FR-27]] |
| Upload a requested file | `POST /files`, `PUT …/file-requests/:requestId` | 🟡 (`POST /files` ✅) | S3 |
| Incoming meetings at the booth | [[S-64 Meetings Story\|S-64]]'s routes | — | S4, linked |
| Discoverable via Gemma, a suggestion switch only | `PATCH /businesses/:id/events/:eventId { discoverable }` | ❌ | S5 |
| Booth analytics, counts only | `GET …/events/:eventId/analytics` | ❌ | S6 · D-51 |
| Leads, only connected or met, with what their card shows | `GET …/leads`, `GET …/leads.csv` | ❌ | S6 · D-51 |

## Behaviour expectations

- **Refetch:** s63 after the setup; the booth on focus (the organizer can assign it or request a file at any time); analytics and leads on focus and on pull.
- **Caching keys:** `business:{id}`, `business:{id}:eventInvitations`, `booth:{businessId}:{eventId}:analytics:{day}`, `booth:{businessId}:{eventId}:leads`. Dropped on sign-out.
- **Never:** create a Ring for the company on its own; show a name for a scan, a Ring open or a view; put an email in the CSV the card doesn't show; send a meeting request for the exhibitor; message the organizer.
- **Offline:** nothing queued; each write says it couldn't be sent.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]]); branch on status and endpoint until it is. The new codes are proposed.

| Status | ErrorCode | Where | Show |
|---|---|---|---|
| 404 | `E_BUSINESS_01` | any company read | "You're no longer part of this company" |
| 403 | `E_BUSINESS_05` | setup edits, the stand team, accepting, analytics | the owner's controls hidden |
| 409 | `E_BUSINESS_07` already own a company | setup | "You already have a business account", open it |
| 409 | `E_EXHIBITOR_01` invitation already answered | accept, decline | refetch, no error |
| 400 | `E_FILE_04` not my file | file request upload | "Choose a file you uploaded" |
| — | simulated payment failed | accept | the failure state, retry on the same order ([[FR-27 Payments & Orders Frontend Requirements\|FR-27]]) |
| 403 | `E_EVENT_04` not on sale (production) | accept a paid booth | "Not on sale yet" |
| 401 | `E_AUTH_04` | all | sign in again |

## Blocked by

- [[BD-24 Exhibitor Backend Delivery|BD-24]]: every exhibitor route above; [[BD-15 Companies Backend Delivery|BD-15]]: `POST /businesses` writing both links and `ACTIVE`.
- [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]]: the stand team's Event Rings; [[FR-27 Payments & Orders Frontend Requirements|FR-27]]: the booth's order and the simulated payment.
- [[F-49 Exhibitors & Booths|F-49]]: the organizer's invitation, booth assignment and file requests in the Dashboard.
- [[S-64 Meetings Story|S-64]]: the meeting routes.
- [[S-87 Error Contract Story|Error Contract · S4–S8]]: the codes above are by status until then.

## Sign-off

- Approved by: — · on: —

## Log

- 2026-11-30 · `tickets/frontend/M-05-events/F-24-exhibitor/FR-24-rewrite-ready` · rewritten from [[S-59 Exhibitor Story]] (approved 2026-11-30), [[D-51 A lead is someone who connected or met|D-51]] and [[D-52 Each stand team member gets their own Event Ring and pass|D-52]]: the setup creating the company and its first Ring together (S-29 P2, as BD-15 asks: `Business.ringId` and `Ring.businessId` in one transaction, `ACTIVE`); the team through S-33 invitations; the stand team registered as exhibitors with their own Event Ring and pass; the booth invited, accepted and paid through the shared checkout (simulated until Stripe, free skips), its booth, payment status and file requests with an upload per item; incoming meetings linked to S-64; "Discoverable via Gemma" a suggestion switch only; analytics as counts, leads only who connected or met, the CSV with what each lead's card shows; no "Message the organizer". The old lines dropped; its four flags cleared (S-59, BD-15, S-53, S-29). Set `ready` (📨) on Omar Fostok's word for the backend's review; flagged [[BD-24 Exhibitor Backend Delivery]]
