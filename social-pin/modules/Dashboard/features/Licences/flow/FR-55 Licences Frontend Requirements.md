---
id: FR-55
type: frontend-requirements
module: dashboard
feature: licences
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-129 Licences Story", "D-78 Licences in the first release", "D-42 An organizer is an approved company", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-75 Three team roles across all company events", "FR-43 Operator Panel Frontend Requirements", "FR-44 Organizers & Events Oversight Frontend Requirements", "FR-45 Organizer Account & Team Frontend Requirements", "FR-46 Event Setup & Publishing Frontend Requirements", "FR-47 Tickets & Registration Frontend Requirements", "FR-49 Exhibitors & Booths Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-22
updated: 2026-12-28
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Licences · Frontend Requirements

> Blocked by default until [[S-129 Licences Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-62 Licences]] · **Status:** Approved 2026-12-22 by khaled, brought to the approved S-129 and D-78 (the price shown as [PRICE], no third plan, the outside payment on the grant, the attendee limit per licence year, S11 suspend and restore; approved 2026-12-22 by Omar Fostok) · **Story:** [[S-129 Licences Story]] · **Backend Integration:** [[BI-34 Licences Backend Integration]]

Written by the **frontend** team, read by the backend: what the Events manager licence needs on the company's side (asking for one, the licence and its usage, limits, renew or upgrade, business verification, the end) and on the staff side (the list, verify or ask for more, grant, change limits), and whether each need is met today. The screens are Start · Buy a licence and Organizer · Licence on the Organizer Workspace page, and Admin Console · Licences, in the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6); they have no ids in [[Screen Index]], so each section links its artboard. **First release** ([[D-78 Licences in the first release]]): the company **sends a request**, nothing is charged in the app, and the super admin **grants the licence by hand**; the design's "Pay and start" and "Renew for a year" checkout is S12, later with Stripe, and this list asks nothing for it. Nothing here exists yet.

One licence per company, owned by the company. **Drafts at once; publishing and payouts wait for verification.** The limits (events, attendees, exhibitors) and what is counted are the server's: the client shows counts and states, never computes them.

## Per screen

### [Start · Buy a licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicenceBuy): ask for a licence (S1)

- Needs: the signed-in person's company (id, name) if they own one, and its licence state: none, request waiting, active (with the verification state), not granted, suspended, ended. The plans the server offers: **Starter** and **Standard** (id, name, limits: events, attendees, exhibitors, and the price a year), and "limits made for you" (no fixed limits, set by staff). **No third plan** ([[D-78 Licences in the first release]]). Each plan's price shows as **[PRICE]** a year until the owner sets the amounts: the server sends the price, or none, and the client shows [PRICE] for none; nothing is charged in the app.
- Send a request: plan id, legal name, registration number, country, website (all required). The server answers with the request (state waiting, date) and opens the company's Organizer Workspace at once, for drafts.
- After sending: "Your request is with Social Pin" with **Create the first event** and **See the request**; a second request while one is waiting is refused.
- Only the company owner; one company per person in the MVP ([[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] S5 is the way in from the chooser).
- Source today: not yet ([[S-129 Licences Story|S-129]] S1). The old `POST /businesses/:id/organizer-request { note }` ([[FR-45 Organizer Account & Team Frontend Requirements|FR-45]]) is replaced by this request.

### [Organizer · Licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicence): the licence and its usage (S2, S3)

- Needs: the company's licence: state (waiting for Social Pin, active, ends in {n} days, ended, **suspended** with staff's reason), verification state (pending, more details asked with staff's message, verified, with dates), plan name, started, ends, days left, how it was got ("Granted by Social Pin"). For each limit (events, attendees, exhibitors): used, max, and whether it is at or past 80% and at 100%.
- Where it is used: one row per event of the company, its state (draft, published, ended, open), attendees and exhibitors counted toward the licence, and the totals. A draft counts as an event from the day it is created; attendees count when they register, exhibitors when they accept. **The attendee limit counts registrations across the licence year on all the company's events**, and a **cancellation frees the place** (a refund or a cancelled event lowers the count) ([[D-78 Licences in the first release]]).
- Near and at a limit: the warning banner names the limit and the counts; the server tells the owner in the app at 80% and at 100% (in-app notice, its shape the backend's).
- Every member of the events team reads this screen; the renew, upgrade and business-details actions show to the owner only ([[D-75 Three team roles across all company events]]).
- Source today: not yet (S2, S3).

### What stops at 100% (S3), on other screens

- Attendees at 100%: new registrations on every event of the company are refused; the registration form shows the event full ([[FR-47 Tickets & Registration Frontend Requirements|FR-47]] S10).
- Exhibitors at 100%: inviting an exhibitor is refused with "Your licence's exhibitor limit is reached. Upgrade to invite more.", and **an invitation already sent can't be accepted**: the company is told, the invitation stays open, and the organizer gets a notice ([[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]] S2, [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S3).
- Events at 100%: creating an event is refused ([[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]]).
- People already registered and exhibitors already accepted keep their place. Each refusal needs a distinct error so the screen can say which limit.
- Source today: not yet (S3).

### [Organizer · Licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicence): renew or upgrade (S4)

- Needs: the choices the server offers for this licence: renew with the same limits (one more year from the end date), upgrade to the next plan (Starter to Standard; no third plan), limits made for you. Send a request for one: it goes to staff as in S1; nothing is charged. The open request and its state show on the screen.
- Once granted: a renewal adds a year from the current end date; an upgrade changes the limits at once and **keeps the end date**. The server applies both; the client refetches.
- Source today: not yet (S4).

### [Organizer · Licence](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgLicence): business verification (S5)

- Needs: the two steps with their dates (details submitted, with which fields; verified by Social Pin), or "more details asked" with staff's message. **Update business details** (owner): legal name, registration number, country, website; changing the legal name or the registration number sends the business for a new check, and published events stay up meanwhile.
- Until verified, publishing is refused ([[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] S6) with "Social Pin is checking your business. You can publish once it is verified." and no payout is made.
- Source today: not yet (S5).

### When a licence ends (S6)

- Needs: the licence reads "Ends in {n} days" from 30 days before the end; the server tells the owner in the app then. After the end: state ended with **Renew**; live events and events with no end date keep running; publishing anything new is refused; drafts stay editable. A **suspended** licence works the same way (S11).
- Source today: not yet (S6).

### [Admin Console · Licences](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminLicences): all licences (S7)

- Needs: every licence and open request: business (id, name), how it was got ("Granted by {staff name}", or Requested with the date), events, attendees, exhibitors (used and max), ends, status (requested, active, near a limit, ends in {n} days, to verify, suspended). The tile counts: licences, ending within 30 days, near a limit, waiting for verification, suspended; the same counts on the filters All, Ending soon, Near a limit, To verify, Suspended.
- The selected licence beside the list: name, status, "{how} · {n} events · ends {date}", its limits and end date, and the outside payment recorded on the grant (amount with currency, reference), if any (S9).
- "Licences" in the Admin Console sidebar ([[FR-43 Operator Panel Frontend Requirements|FR-43]], the console frame).
- Source today: not yet (S7).

### Admin Console · Licences: verify, ask for more details (S8)

- Needs: for a licence or request waiting for verification: the line "{company} asked for a licence on {date} and has {n} draft(s). Owner {Pin name} · {website} · {n} members." and the business details sent (legal name, registration number, country, website).
- **Verify** (super admin): the company can publish and be paid out. **Ask for more details** (super admin): a message sent to the owner, shown on their verification steps; the licence stays waiting. Each one is an audit entry with the staff member's name.
- Source today: not yet (S8).

### Admin Console · Licences: grant a licence (S9)

- Needs: **Grant a licence** (super admin): business by Pin name (filled in when granting a request; a search of companies by Pin name otherwise), a plan or limits set by hand (events, attendees, exhibitors), ends (one year by default), reason (required, kept in the audit trail), **Business already verified** (on or off), and **Payment received outside the app**: **Amount** with its currency and **Reference** (an invoice or transfer number), both optional (empty for a partner granted free), kept on the grant ([[D-78 Licences in the first release]]). The same two fields on granting a renewal or an upgrade. Granting a renewal or an upgrade request applies it as S4 says. **Decline** a request with a reason kept for staff.
- The owner is told in the app. A company that already holds a licence cannot be granted a second one.
- Source today: not yet (S9).

### Admin Console · Licences: change limits and the end date (S10)

- Needs: **Save limits and end date** (super admin): events, attendees, exhibitors, ends on, reason (required). The audit entry keeps the old and new values and the reason; the owner is told.
- Source today: not yet (S10).

### Admin Console · Licences: suspend or restore (S11)

- Needs: **Suspend the licence** (super admin) with a **reason**, required, kept in the audit trail and sent to the owner; **Restore the licence** on a suspended one. The line: "Suspending stops the business from publishing events until the licence is restored. Live events run to their end; pause or take one down on Events."
- A suspended licence works like an ended one (S6): drafts stay editable, live events run to their end, nothing new is published until it is restored. It replaces **Stop organizing** ([[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]] S3). The company's licence screen and its workspace card read **Suspended** with the reason ([[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] S3).
- The Suspended tile and filter of S7 are shown. An operator reads; audit entries `licence.suspend`, `licence.restore` ([[FR-43 Operator Panel Frontend Requirements|FR-43]]).
- Source today: not yet (S11).

### Not asked for in this list

- **S12** buying or renewing online: later, with Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The plans offered: Starter and Standard with id, name, limits and the price a year (none until set: shown [PRICE]); no third plan | `GET /licences/plans` | ✅ | [[S-129 Licences Story\|S-129]] S1, [[D-78 Licences in the first release\|D-78]] |
| My company's licence state (none, waiting, active, not granted, suspended, ended) | `GET /businesses/:id/licence` | ✅ | S1, S2, S11 |
| Send a licence request: plan, legal name, registration number, country, website | `POST /businesses/:id/licence/requests` | ✅ (replaces `POST /businesses/:id/organizer-request`) | S1, D-78 |
| The company's licence: state, verification, plan, dates, how got | `GET /businesses/:id/licence` | ✅ | S2, S5, S6 |
| Usage per limit (used, max, 80% and 100%) and per event; attendees across the licence year on all events, a cancellation freeing the place | `GET /businesses/:id/licence`, `GET /businesses/:id/licence/usage` | ✅ | S2, S3, D-78 |
| Refusals at 100% (register, invite an exhibitor, accept an invitation, create an event), each its own error | `POST /events/:id/registrations`, `POST /businesses/:id/event-invitations/:eventId/accept` | ✅ register, accept; ❌ invite, create an event | S3 |
| In-app notices to the owner: 80%, 100%, 30 days before the end, granted, verified, more details asked, declined, suspended, restored | — | ❌ (written, no route reads them) | S3, S5, S6, S8, S9, S11 |
| Renew or upgrade choices; send a renewal or upgrade request | `GET /businesses/:id/licence`, `POST /businesses/:id/licence/renewals` | ✅ | S4 |
| Update business details (a new check on legal name or registration number) | `PATCH /businesses/:id/licence/business-details` | ✅ | S5 |
| Publishing refused until verified; nothing new published after the end or while suspended | `POST /organizer/events/:eventId/publish` | ✅ | S5, S6, [[FR-46 Event Setup & Publishing Frontend Requirements\|FR-46]] |
| All licences and requests, filtered, with tile counts (staff) | `GET /admin/licences`, `GET /admin/licences/counts` | ✅ | S7 |
| One licence or request with the business details (staff) | `GET /admin/licences/:businessId` | ✅ | S7, S8 |
| Verify a business (super admin) | `POST /admin/licences/:businessId/verify` | ✅ | S8 |
| Ask for more details, with a message (super admin) | `POST /admin/licences/:businessId/ask` | ✅ | S8 |
| Grant a licence, on a request or directly, with reason, the verified switch and the outside payment (amount with currency, reference; optional) (super admin) | `POST /admin/licences/:businessId/grant` | ✅ | S9, D-78 |
| Decline a request with a staff-only reason (super admin) | `POST /admin/licences/:businessId/decline` | ✅ | S9 |
| Search companies by Pin name for a grant | `GET /admin/companies` | ✅ | S9 |
| Change limits and end date with a reason (super admin) | `PATCH /admin/licences/:businessId` | ✅ | S10 |
| Suspend with a reason, restore (super admin) | `POST /admin/licences/:businessId/suspend`, `POST /admin/licences/:businessId/restore` | ✅ | S11, D-78 |
| `licence.*` actions in the audit trail (grant, verify, ask, decline, change, suspend, restore) | `GET /admin/audit-logs` | ✅ | S8–S11, [[FR-43 Operator Panel Frontend Requirements\|FR-43]] |

## Behaviour expectations

- The client never computes a limit, a percentage or a count: used, max and the 80% / 100% flags come from the server.
- Refetch / realtime: none. The licence on opening the screen and after any action; the staff list and tile counts after verify, ask, grant, decline, change, suspend or restore.
- Mutations: one request in flight per action; grant, decline, change and suspend need a non-empty reason before the button is enabled.
- Role-aware UI: on the organizer side, the owner sees request, renew, upgrade and business-details actions; staff and door scanners do not (the server refuses on its own). In the Admin Console, a super admin acts; an operator reads the list and the details without Verify, Ask for more details, Grant, Decline, Save, Suspend or Restore.
- Dates: shown in the company's local format; the days left are the server's.
- Caching keys: `licence:plans`, `company:{id}:licence`, `company:{id}:licence:usage`, `company:{id}:licence:request`, `admin:licences:{filter}`, `admin:licences:{id}`, `admin:licences:counts`.
- Pagination / ordering: the staff list by status (to verify first, then ending soon, then near a limit), then by end date; paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`) with `meta.total`.
- Privacy: the business details are shown only to the company owner and to staff.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not the company owner (request, renew, upgrade, business details) | to be defined by [[S-129 Licences Story\|S-129]] S1 | Hide the action; on a refusal, "Only the company owner can do this." |
| 403 not a super admin (verify, ask, grant, decline, change, suspend, restore) | to be defined by S8–S11 | Hide the action; on a refusal, "Only the super admin can do this." |
| 409 a request already waiting, or the company already holds a licence | to be defined by S1, S9 | Refetch; show the current request or licence |
| 400 a missing business detail, a missing reason, limits below what is used | to be defined by S1, S9, S10 | The field's error under it |
| 403 publishing before verification | to be defined by S5 | "Social Pin is checking your business. You can publish once it is verified." |
| 403 publishing after the licence ended | to be defined by S6 | "Your licence has ended. Renew it to publish." |
| 403 publishing while the licence is suspended | to be defined by S11 | "Social Pin has suspended your licence: {reason}. Live events run to their end." |
| 400 an amount without a currency, or not a number | to be defined by S9 | The field's error under it |
| 409 a limit reached (events, attendees, exhibitors) | to be defined by S3 | The line for that limit, with Renew or upgrade for the owner |
| network or 5xx | — | "This didn't load" · Try again; nothing is sent on a failed call |

## Blocked by

- No decision card. Answered on [[D-78 Licences in the first release|D-78]]: suspend and restore in the first release; no third plan; the outside payment recorded on the grant; the attendee limit across the licence year on all events, a cancellation freeing the place. Open on [[S-129 Licences Story|S-129]]: each plan's price amount (shown [PRICE] until set; no row changes).

## Sign-off

- Approved by: — · on: —
- 2026-12-22 · written and set 📨 ready by the frontend from the approved [[S-129 Licences Story|S-129]] (S1–S10; S11 waiting on the owner, S12 later), to D-78; waiting on the backend's review
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-129 and D-78: S1 Starter and Standard only, the price shown [PRICE] until set; S2 the attendee limit across the licence year, a cancellation freeing the place; S3 an accept refused at the exhibitor limit; S9 the outside payment's amount and reference on the grant; S11 suspend and restore added, like expiry; the open questions answered but the price; the S-129 and D-78 flags cleared; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-129 · one rule is held: refusing to create an event at the event limit (S3), since S-120 S2 always allows a draft and D-78 puts the limit on publishing; flagged on S-129 · `/backend`
