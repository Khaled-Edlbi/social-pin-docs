---
id: FR-44
type: frontend-requirements
module: dashboard
feature: organizers-oversight
status: draft
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-118 Organizers & Events Oversight Story", "FR-43 Operator Panel Frontend Requirements", "FR-45 Organizer Account & Team Frontend Requirements", "FR-46 Event Setup & Publishing Frontend Requirements", "FR-27 Payments & Orders Frontend Requirements", "D-42 An organizer is an approved company", "D-54 The organizer refunds in full until the event starts", "D-68 An event may have no end date", "D-78 Licences in the first release", "FR-55 Licences Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [frontend-requirements, frontend-requirements/draft, module/dashboard, layer/frontend]
---

# Organizers & Events Oversight · Frontend Requirements

> Blocked by default until [[S-118 Organizers & Events Oversight Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-44 Organizers & Events Oversight]] · **Status:** Draft, sent back 2026-12-22 by the backend (what is missing: *Sign-off*); S3 brought to the approved S-118 (the Licences list; approved 2026-12-22 by Omar Fostok with S4's event with no end date and S1–S2's licence model; first approved 2026-12-04 by khaled) · **Story:** [[S-118 Organizers & Events Oversight Story]] · **Backend Integration:** [[Organizers & Events Oversight Backend Integration]]

Written by the **frontend** team, read by the backend: what the Admin Console's Organizers and Events screens need, and whether each need is met today. The screens are on the Admin Console page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-admin); they have no ids in [[Screen Index]], so each section links its artboard. The console frame, the roles and the audit trail are [[FR-43 Operator Panel Frontend Requirements|FR-43]]. Nothing here exists yet.

**Since 2026-12-22** ([[D-78 Licences in the first release]]): a company organizes under an **Events manager licence**. The approval of a company is now granting a licence and verifying the business, on [[FR-55 Licences Frontend Requirements|FR-55]] (Admin Console · Licences). The design's Requests and Declined tabs on Admin · Organizers, with Approve, Decline and Undo, and Make a company an organizer on Admin · Dialogs, are **not built**; this list no longer asks for them.

## Per screen

### Licence requests and business verification (S1)

- Needs: what [[FR-55 Licences Frontend Requirements|FR-55]] S7–S9 lists: the licence requests with the plan and business details; grant (plan or limits, reason), verify, ask for more details, decline with a staff-only reason. Super admin only; an operator reads.
- Source today: not yet ([[S-118 Organizers & Events Oversight Story|S-118]] S1); the rows are FR-55's.

### Grant a licence without a request (S2)

- Needs: **Grant a licence** on Admin Console · Licences, with a company search by Pin name, as [[FR-55 Licences Frontend Requirements|FR-55]] S9; one licence per company.
- Source today: not yet (S2). Company data lives with [[F-15 Companies]]; the search here is staff-wide, not the owner's own company.

### Organizers are the Licences list (S3)

- The design's **Organizers** tab on [Admin · Organizers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminOrganizers) is **not built**: the **Licences list** of [[FR-55 Licences Frontend Requirements|FR-55]] S7 takes its place ([[D-78 Licences in the first release]]); a company organizes while it holds a live licence.
- **Stop organizing** becomes **Suspend the licence** ([[FR-55 Licences Frontend Requirements|FR-55]] S11): a reason kept in the audit trail and sent to the owner; it works like expiry (drafts stay, live events run to their end, nothing new is published).
- No need of its own here: the rows, the suspend and restore actions and their errors are FR-55's.

### [Admin · Events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminEvents) (S4)

- Needs: every non-draft event: name, place, organizer, dates (the start, and the end or none: an event with no end date reads "Since {date} · no end date" and stays listed as open until its organizer closes it; once closed, its start and the day it closed, [[D-68 An event may have no end date]]), registrations count, state (published, paused by staff, taken down), and since when; the tiles Published, Paused, Taken down, Ended this year. Actions for staff: pause, resume, take down, each with a reason sent to the organizer and kept in the audit trail. A take-down refunds every paid order in full, automatically, simulated until Stripe ([[D-54 The organizer refunds in full until the event starts]]): the response says how many orders were refunded, so the dialog can confirm it.
- Source today: not yet (S4); the refund itself is [[FR-27 Payments & Orders Frontend Requirements|FR-27]]'s.

### Overview counts (S5) and Waiting on staff (S1, S4)

- Needs: the organizers (companies holding a licence) and published events counts among the totals of `GET /admin/stats`, and the licence requests waiting to be granted or verified and the paused events for Waiting on staff ([[FR-43 Operator Panel Frontend Requirements|FR-43]], Overview).
- Source today: not yet (S5).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Licence requests; grant, verify, ask for more details, decline (super admin) | see [[FR-55 Licences Frontend Requirements\|FR-55]] | ❌ | [[S-118 Organizers & Events Oversight Story\|S-118]] S1, [[D-78 Licences in the first release\|D-78]] |
| Grant a licence without a request, company search by Pin name (super admin) | see FR-55 | ❌ | S2 |
| The companies holding a licence, and suspending a licence | see [[FR-55 Licences Frontend Requirements\|FR-55]] | ❌ | S3, [[D-78 Licences in the first release\|D-78]] |
| Every non-draft event with organizer, dates (an end date that may be empty, and the day an open event closed), registrations, staff state | — | ❌ | S4, [[D-68 An event may have no end date]] |
| Pause, resume, take down with a reason; take-down refunds every paid order | — | ❌ | S4, [[D-54 The organizer refunds in full until the event starts]] |
| Organizers and published events counts in the totals | `GET /admin/stats` | ❌ (not counted today) | S5 |
| `licence.*` (FR-55) and `event.*` actions written to the audit trail | — | ❌ | S1, S4 |

## Behaviour expectations

- Refetch / realtime: none. After pause, resume or take down, refetch the events list; `admin:stats` refetches on the next Overview open. The licence actions refetch as [[FR-55 Licences Frontend Requirements|FR-55]] says.
- Caching keys: `admin:events:{filters}` (the licence keys are FR-55's).
- Pagination / ordering: events by start date; paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`) with `meta.total`.
- Role-aware UI: an operator reads without Grant, Verify, Ask for more details or Decline (FR-55) and may pause events; the server refuses any other role whatever the screen shows.
- Confirmations: pause and take down need a non-empty reason before the confirm button is enabled.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not staff | to be defined by [[S-118 Organizers & Events Oversight Story\|S-118]] S4 | Back to the workspace chooser |
| licence actions (not a super admin, a request already decided, a company already holding a licence) | as [[FR-55 Licences Frontend Requirements\|FR-55]] | as FR-55 |
| 409 event already paused, resumed or taken down | to be defined by S4 | Refetch the row, show its current state |
| 400 reason missing | to be defined by S4 | Keep the dialog open, "Give a reason: the organizer sees it." |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card and no open question: what a request asks for, the Organizers tab and Stop organizing are answered by [[D-78 Licences in the first release]] (FR-55).
- The take-down's refunds wait on the refund in [[FR-27 Payments & Orders Frontend Requirements|FR-27]] (S7).

## Sign-off

- Approved by: khaled · on: 2026-12-04 (as written then)
- 2026-12-22 · set 📨 ready again by the frontend: S4's event with no end date ("Since {date} · no end date", open until closed, D-68) in the events list; waiting on the backend's review
- 2026-12-22 · still 📨 ready: S1–S2 to the licence model of D-78: the organizer requests, Declined tab, Undo and Make a company an organizer are replaced by granting and verifying licences on FR-55; the S-118 flag cleared
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-118 S3: the Organizers tab is the Licences list of FR-55, Stop organizing is suspending the licence (FR-55 S11), the Stop organizing row and the organizers keys dropped; the D-78 flag cleared; waiting on the backend's review
- 2026-12-22 · sent back to `draft` by the backend. For `/frontend`, missing against S-118: **S4, a take-down tells the registered people the event was cancelled** ("Registered people are told it was cancelled", also D-54). The Events need and the "Pause, resume, take down" row ask only for the reason to the organizer and the refunds; add the notice and how it reaches them (Cancel event, FR-47 S16, uses email and the app). In the same pass: the reason is required on pause and take down, not on resume (S4, "Both") · `/backend`
