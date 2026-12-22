---
id: FR-48
type: frontend-requirements
module: dashboard
feature: attendees
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-122 Attendees Story", "D-43 An organizer sees only what the attendee gave at registration", "D-45 Each attendee owns their own Event Ring", "D-52 Each stand team member gets their own Event Ring and pass", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "FR-27 Payments & Orders Frontend Requirements", "FR-47 Tickets & Registration Frontend Requirements", "FR-50 Check-in Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Attendees · Frontend Requirements

> ⚠ Affected by [[S-122 Attendees Story]] (2026-12-22): 22 Dec decisions: S11 and S12 later; the answers shown are the fixed form's (D-69). For /frontend

> ⚠ Affected by [[D-69 One registration form for every event]] (2026-12-22): one registration form: full name and email required; company and role, industry, goal optional; Smart Match uses industry and goal; organizer questions later; the Damascus event is free to join

> ⚠ Affected by [[S-122 Attendees Story]] (2026-12-09): S8-S13 added (approval queue, waitlist, invite-only guest list with plus-ones, unlock codes, cancel or transfer, an open event's count); the story is back to draft. For /frontend

> Blocked by default until [[S-122 Attendees Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-48 Attendees]] · **Status:** Approved 2026-12-04 by khaled · **Story:** [[S-122 Attendees Story]] · **Backend Integration:** [[Attendees Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's attendee list, its panel, free tickets, invitations, the CSV and the refund need, and whether each need is met today. The screens are Organizer · Attendees, People dialogs and the empty state on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); they have no ids in [[Screen Index]], so each section links its artboard. Every row carries only what the attendee gave at registration, their payment and their check-in ([[D-43 An organizer sees only what the attendee gave at registration]]). Nothing here exists yet.

## Per screen

### [Organizer · Attendees](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgAttendees) (S1, S5)

- Needs: the event's attendees searched by name or email and filtered by payment and check-in: attendee id, the name and email they gave, ticket (level; "Exhibitor · {company}" for a stand team member), payment (paid simulated or real, free, refunded), check-in (not yet, or when), and the answer to each of the event's questions as a column; the tiles (registered, paid, free tickets, checked in); the total for the count line. Export the list as filtered to a CSV with the same columns and nothing more.
- Source today: not yet ([[S-122 Attendees Story|S-122]] S1, S5).

### [Organizer · People dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgPeopleDialogs): one attendee (S2)

- Needs: one attendee: name, email, registered on, ticket, payment, check-in, every question with its answer. No link to their profile, Rings or Event Ring.
- Source today: not yet (S2).

### Give a free ticket (S3)

- Needs: the event's free levels (from [[FR-47 Tickets & Registration Frontend Requirements|FR-47]]); send a free ticket to a Pin name on a level; the person appears once they accept and answer in the app.
- Source today: not yet (S3); the app has no screen to accept one.

### Invite by Pin name (S4)

- Needs: send an event invitation to several Pin names at once; how many were sent. Who opened it is never returned.
- Source today: not yet (S4).

### Refund a ticket (S6)

- Needs: on a paid attendee, until the event starts, **Refund** in full; after it the payment reads Refunded and the seat goes back on sale. Whether the order may still be refunded (event not started, order paid, not already refunded), so the action shows only when it applies. A released team seat reads Refunded the same way ([[D-53 A freed team seat is reassigned or released and refunded]]).
- Source today: not yet (S6, [[D-54 The organizer refunds in full until the event starts]]); the refund itself is [[FR-27 Payments & Orders Frontend Requirements|FR-27]]'s.

### [Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates): nobody yet (S7)

- Needs: an empty list, and whether the event is a draft, to show "Go to setup".
- Source today: not yet (S7).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The event's attendees, searched and filtered, with question answers and tiles | — | ❌ | [[S-122 Attendees Story\|S-122]] S1 |
| One attendee with every answer | — | ❌ | S2 |
| The same list as a CSV, as filtered | — | ❌ | S5 |
| Send a free ticket to a Pin name on a free level | — | ❌ | S3 |
| Send event invitations to several Pin names | — | ❌ | S4 |
| Refund a paid order in full until the event starts, and whether it may be | — | ❌ | S6, [[D-54 The organizer refunds in full until the event starts]], [[FR-27 Payments & Orders Frontend Requirements\|FR-27]] |

## Behaviour expectations

- Refetch / realtime: none; the list on open and after a free ticket, an invitation or a refund; the check-in column is as of the last read (live counts are [[FR-50 Check-in Frontend Requirements|FR-50]]'s).
- Caching keys: `event:{id}:attendees:{filters}`, `event:{id}:attendee:{attendeeId}`, `event:{id}:levels:free`.
- Pagination / ordering: by registration date, newest first; paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`), `meta.total` for "Showing {n} of {total}". The CSV is generated by the server for the whole filtered list, not stitched from pages.
- Refund: one request in flight; the confirmation names the amount and "Simulated · no money moved" until Stripe; on success the row reads Refunded.
- Privacy: nothing beyond what the attendee gave at registration, in the list, the panel or the CSV ([[D-43 An organizer sees only what the attendee gave at registration]]).

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not on the event's team | to be defined by [[S-122 Attendees Story\|S-122]] S1 | Back to the workspace chooser |
| 404 Pin name not found | to be defined by S3, S4 | "No one with that Pin name" (one body for not found and not findable: [[Frontend Contract]]) |
| 409 free level full | to be defined by S3 | "This level is full"; refetch the levels |
| 409 refund not allowed (event started, already refunded, not paid) | to be defined by S6 | Refetch the row; the action goes |
| 409 a draft event (no registrations) | to be defined by S7 | The S7 empty state |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card ([[ND-54 Refund rules for paid tickets]] is fulfilled by [[D-54 The organizer refunds in full until the event starts]]). The refund row waits on the refund in [[FR-27 Payments & Orders Frontend Requirements|FR-27]]. What a refund does to the person's registration, pass and Event Ring is still open on D-54.

## Sign-off

- Approved by: khaled · on: 2026-12-04
