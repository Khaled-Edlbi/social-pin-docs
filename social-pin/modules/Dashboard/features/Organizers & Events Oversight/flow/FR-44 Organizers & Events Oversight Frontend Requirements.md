---
id: FR-44
type: frontend-requirements
module: dashboard
feature: organizers-oversight
status: ready
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-118 Organizers & Events Oversight Story", "FR-43 Operator Panel Frontend Requirements", "FR-45 Organizer Account & Team Frontend Requirements", "FR-46 Event Setup & Publishing Frontend Requirements", "FR-27 Payments & Orders Frontend Requirements", "D-42 An organizer is an approved company", "D-54 The organizer refunds in full until the event starts", "D-68 An event may have no end date", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [frontend-requirements, frontend-requirements/ready, module/dashboard, layer/frontend]
---

# Organizers & Events Oversight · Frontend Requirements

> ⚠ Affected by [[S-118 Organizers & Events Oversight Story]] (2026-12-22): S1-S2 follow the licence model (D-78): staff grant, verify, ask for more details or decline licence requests, and grant a licence without a request, in place of Approve, Decline and Make a company an organizer; the licence screens are S-129. For /frontend

> Blocked by default until [[S-118 Organizers & Events Oversight Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-44 Organizers & Events Oversight]] · **Status:** 📨 Ready 2026-12-22 for the backend to approve (approved 2026-12-04 by khaled; S4's event with no end date added 2026-12-22) · **Story:** [[S-118 Organizers & Events Oversight Story]] · **Backend Integration:** [[Organizers & Events Oversight Backend Integration]]

Written by the **frontend** team, read by the backend: what the Admin Console's Organizers and Events screens need, and whether each need is met today. The screens are on the Admin Console page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-admin); they have no ids in [[Screen Index]], so each section links its artboard. The console frame, the roles and the audit trail are [[FR-43 Operator Panel Frontend Requirements|FR-43]]. Nothing here exists yet.

## Per screen

### [Admin · Organizers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminOrganizers), Requests tab (S1)

- Needs: the open organizer requests, each with the company (id, initial, name, website domain, members count, created month), its owner's Pin name, the company's optional note and the date asked; the counts for the Requests, Organizers and Declined tabs. Actions, super admin only: approve, decline with a reason kept for staff, and undo either until the screen is left.
- Source today: not yet ([[S-118 Organizers & Events Oversight Story|S-118]] S1).

### Organizers tab (S3)

- Needs: the approved organizers: company, approved on and by whom, events count. **Stop organizing** waits on its open question and is not shown until it is decided.
- Source today: not yet (S3).

### Declined tab (S1)

- Needs: the declined requests: company, declined on and by whom, the reason staff kept.
- Source today: not yet (S1).

### [Admin · Dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminDialogs), Make a company an organizer (S2)

- Needs: search Social Pin companies by name or website (id, initial, name, a line, and "already an organizer since {date}" when it is one); make a company an organizer without a request (super admin only).
- Source today: not yet (S2). Company data lives with [[F-15 Companies]]; the search here is staff-wide, not the owner's own company.

### [Admin · Events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminEvents) (S4)

- Needs: every non-draft event: name, place, organizer, dates (the start, and the end or none: an event with no end date reads "Since {date} · no end date" and stays listed as open until its organizer closes it; once closed, its start and the day it closed, [[D-68 An event may have no end date]]), registrations count, state (published, paused by staff, taken down), and since when; the tiles Published, Paused, Taken down, Ended this year. Actions for staff: pause, resume, take down, each with a reason sent to the organizer and kept in the audit trail. A take-down refunds every paid order in full, automatically, simulated until Stripe ([[D-54 The organizer refunds in full until the event starts]]): the response says how many orders were refunded, so the dialog can confirm it.
- Source today: not yet (S4); the refund itself is [[FR-27 Payments & Orders Frontend Requirements|FR-27]]'s.

### Overview counts (S5) and Waiting on staff (S1, S4)

- Needs: the organizers and published events counts among the totals of `GET /admin/stats`, and the open requests and paused events for Waiting on staff ([[FR-43 Operator Panel Frontend Requirements|FR-43]], Overview).
- Source today: not yet (S5).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Organizer requests, by state (open, approved, declined), with the counts per tab | — | ❌ | [[S-118 Organizers & Events Oversight Story\|S-118]] S1, S3 |
| Approve a request (super admin) | — | ❌ | S1 |
| Decline a request with a staff-only reason (super admin) | — | ❌ | S1 |
| Undo an approval or a decline just made | — | ❌ | S1 |
| Search companies staff-wide by name or website, with "already an organizer" | — | ❌ | S2 |
| Make a company an organizer without a request (super admin) | — | ❌ | S2 |
| Stop organizing | — | ❌ | S3, open question |
| Every non-draft event with organizer, dates (an end date that may be empty, and the day an open event closed), registrations, staff state | — | ❌ | S4, [[D-68 An event may have no end date]] |
| Pause, resume, take down with a reason; take-down refunds every paid order | — | ❌ | S4, [[D-54 The organizer refunds in full until the event starts]] |
| Organizers and published events counts in the totals | `GET /admin/stats` | ❌ (not counted today) | S5 |
| `organizer.*` and `event.*` actions written to the audit trail | — | ❌ | S1, S4 |

## Behaviour expectations

- Refetch / realtime: none. After approve, decline, undo, make, pause, resume or take down, refetch the tab or the events list and the tab counts; `admin:stats` refetches on the next Overview open.
- Undo: the card keeps its result and **Undo** until the screen is left; undo is a server call, not a local revert, so the company never sees a state that was undone.
- Caching keys: `admin:organizer-requests:{state}`, `admin:organizers`, `admin:companies:search:{q}`, `admin:events:{filters}`.
- Pagination / ordering: requests oldest first (the longest waiting at the top), organizers by approval date, events by start date; paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`) with `meta.total`.
- Role-aware UI: an operator reads the requests without Approve, Decline, Undo or Make an organizer; the server refuses any other role whatever the screen shows.
- Confirmations: pause and take down need a non-empty reason before the confirm button is enabled.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not a super admin (approve, decline, make, undo) or not staff | to be defined by [[S-118 Organizers & Events Oversight Story\|S-118]] S1 | Hide the action; on a refusal, "Only the super admin can do this." |
| 409 request already decided, or company already an organizer | to be defined by S1, S2 | Refetch, show the current state on the card |
| 409 event already paused, resumed or taken down | to be defined by S4 | Refetch the row, show its current state |
| 400 reason missing | to be defined by S4 | Keep the dialog open, "Give a reason: the organizer sees it." |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card. Open questions on [[S-118 Organizers & Events Oversight Story|S-118]]: what **Stop organizing** does to a company's events (the S3 row); what a request asks for beyond the note, still open on [[D-42 An organizer is an approved company]] (the request fields).
- The take-down's refunds wait on the refund in [[FR-27 Payments & Orders Frontend Requirements|FR-27]] (S7).

## Sign-off

- Approved by: khaled · on: 2026-12-04 (as written then)
- 2026-12-22 · set 📨 ready again by the frontend: S4's event with no end date ("Since {date} · no end date", open until closed, D-68) in the events list; waiting on the backend's review
