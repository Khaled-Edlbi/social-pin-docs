---
id: FR-48
type: frontend-requirements
module: dashboard
feature: attendees
status: draft
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-122 Attendees Story", "D-69 One registration form for every event", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-52 Each stand team member gets their own Event Ring and pass", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "FR-27 Payments & Orders Frontend Requirements", "FR-47 Tickets & Registration Frontend Requirements", "FR-50 Check-in Frontend Requirements", "FR-52 Event Settings & Templates Frontend Requirements", "FR-54 Messages Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [frontend-requirements, frontend-requirements/draft, module/dashboard, layer/frontend]
---

# Attendees · Frontend Requirements

> Blocked by default until [[S-122 Attendees Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-48 Attendees]] · **Status:** Draft, sent back 2026-12-22 by the backend (what is missing: *Sign-off*); brought to the approved S-122 and D-54 (what a refund does, Free RSVP, the Event Ring at check-in; approved 2026-12-22 by Omar Fostok; S1–S7 first approved 2026-12-04 by khaled; S8, S9, S10 and S13 and the fixed form's answers added) · **Story:** [[S-122 Attendees Story]] · **Backend Integration:** [[Attendees Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's attendee list, its panel, free tickets, invitations, the CSV, the refund and the guest-list states need, and whether each need is met today. The screens are Organizer · Attendees, People dialogs and the empty state on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer). They have no ids in [[Screen Index]], so each section links its artboard; S8, S9, S10 and S13 have no screen drawn yet, so their sections follow the story. Every row carries only what the attendee gave at registration, their payment and their check-in ([[D-43 An organizer sees only what the attendee gave at registration]]). Nothing here exists yet.

**Since 2026-12-22** (the story approved by Omar Fostok): the answers are those of **the one fixed form**: full name, email, company and role, industry and goal ([[D-69 One registration form for every event]]). Which list states exist follows the event's **Access** setting ([[FR-52 Event Settings & Templates Frontend Requirements]]): requests with Approval required, an invited list with Invite-only, a count only with Open. S11 (unlock codes) and S12 (cancel or transfer) are **later**: this list asks nothing for them.

## Per screen

### [Organizer · Attendees](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgAttendees) (S1, S5)

- Needs: the event's attendees, searched by name or email and filtered by payment and check-in. Per row: attendee id, the name and email they gave, ticket (level; "Exhibitor · {company}" for a stand team member), payment (paid simulated or real, free, refunded), check-in (not yet, or when), and the fixed form's answers as columns (company and role, industry, goal). The tiles: registered, paid, free tickets, checked in. The total for the count line.
- Export the list as filtered to a CSV with the same columns and nothing more.
- Source today: not yet ([[S-122 Attendees Story|S-122]] S1, S5).

### [Organizer · People dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgPeopleDialogs): one attendee (S2)

- Needs: one attendee: name, email, registered on, ticket, payment, check-in, and each of the five questions with its answer (industry and goal by their labels). No link to their profile, Rings or Event Ring.
- **Correct the answers**: the team can change any of the five answers at any time ([[S-121 Tickets & Registration Story|Tickets & Registration · S12]]); save them.
- Source today: not yet (S2).

### Give a free ticket (S3)

- Needs: the event's free levels (from [[FR-47 Tickets & Registration Frontend Requirements|FR-47]]); send a free ticket to a Pin name on a level; the person appears once they accept and fill in the form in the app.
- Source today: not yet (S3); the app has no screen to accept one.

### Invite by Pin name (S4)

- Needs: send an event invitation to several Pin names at once; how many were sent. Who opened it is never returned.
- Source today: not yet (S4).

### Refund a ticket (S6)

- Needs: on a paid attendee, until the event starts, **Refund** in full. After it, the payment reads Refunded, the seat goes back on sale, and the server also **cancels the registration and the pass**, **removes the person from the Event Ring**, tells them **by email and in the app**, and frees their place on the licence's attendee limit ([[D-54 The organizer refunds in full until the event starts]]); the row then reads Refunded · Cancelled, and the confirm says so ("Their ticket is cancelled and they leave the Event Ring"). Whether the order may still be refunded (event not started, order paid, not already refunded), so the action shows only when it applies. A released team seat reads Refunded the same way ([[D-53 A freed team seat is reassigned or released and refunded]]).
- Source today: not yet (S6, [[D-54 The organizer refunds in full until the event starts]]); the refund itself is [[FR-27 Payments & Orders Frontend Requirements|FR-27]]'s.

### [Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates): nobody yet (S7)

- Needs: an empty list, and whether the event is a draft, to show "Go to setup".
- Source today: not yet (S7).

### Approval queue (S8), no screen drawn

- Needs, when Access is Approval required: a **Requests** filter on the list, with each request's answers and when it was made. **Approve** or **Decline**, one by one or for several ticked at once; the person is told by email ([[FR-54 Messages Frontend Requirements]]: pending approval, declined). On a paid level, the payment is taken only on approval (simulated until Stripe).
- If the organizer switches Access to **Free RSVP**, the server confirms everyone waiting and emails them ([[D-67 One standard event, templates later]], [[FR-52 Event Settings & Templates Frontend Requirements|FR-52]]); the list refetches and the Requests filter goes.
- Source today: not yet (S8, [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

### Waitlist (S9), no screen drawn

- Needs, when the waitlist option is on: a **Waitlist** filter, in order, with when each person joined. The place a freed seat is offered to, and until when (24 hours by default). **Move from the waitlist** by hand.
- Source today: not yet (S9). The offer itself goes by email ([[FR-54 Messages Frontend Requirements]]: on the waitlist).

### Invite-only guest list (S10), no screen drawn

- Needs, when Access is Invite-only: add guests by Pin name (as S4) or upload a list of names and emails. The plus-ones allowed per guest. Each guest's state (invited, registered, declined) with their plus-ones under them.
- Source today: not yet (S10).

### An open event (S13), no screen drawn

- Needs, when Access is Open: no attendee list. Instead, how many tapped **I'm interested** in the app, and how many arrived if a headcount is kept ([[FR-50 Check-in Frontend Requirements|FR-50]], S8). Never who tapped. A person gets their Event Ring **at check-in**, when their app code is scanned at the door ([[FR-50 Check-in Frontend Requirements|FR-50]] S2); the list shows nothing of it.
- Source today: not yet (S13).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The event's attendees, searched and filtered, with the fixed form's answers and tiles | — | ❌ | [[S-122 Attendees Story\|S-122]] S1, [[D-69 One registration form for every event\|D-69]] |
| One attendee with every answer | — | ❌ | S2 |
| Correct one attendee's answers | — | ❌ | S2, [[S-121 Tickets & Registration Story\|S-121]] S12 |
| The same list as a CSV, as filtered | — | ❌ | S5 |
| Send a free ticket to a Pin name on a free level | — | ❌ | S3 |
| Send event invitations to several Pin names | — | ❌ | S4 |
| Refund a paid order in full until the event starts, and whether it may be; the refund cancels the registration and pass, removes the person from the Event Ring and tells them by email and in the app | — | ❌ | S6, [[D-54 The organizer refunds in full until the event starts]], [[FR-27 Payments & Orders Frontend Requirements\|FR-27]] |
| Requests: list; approve or decline, one or several; all confirmed and emailed when Access switches to Free RSVP | — | ❌ | S8, D-67 |
| Waitlist: list in order, with the current offer; move someone off it | — | ❌ | S9 |
| Guest list: add by Pin name or upload names and emails; plus-ones per guest; each guest's state | — | ❌ | S10 |
| An open event's count of "I'm interested" | — | ❌ | S13 |

## Behaviour expectations

- Refetch / realtime: none. The list on open and after a free ticket, an invitation, a refund, an approval or a waitlist move. The check-in column is as of the last read (live counts are [[FR-50 Check-in Frontend Requirements|FR-50]]'s).
- Which filters and sections show follows the event's Access setting, read with the event ([[FR-52 Event Settings & Templates Frontend Requirements]]); the server refuses an action the setting does not allow.
- Caching keys: `event:{id}:attendees:{filters}`, `event:{id}:attendee:{attendeeId}`, `event:{id}:levels:free`, `event:{id}:requests`, `event:{id}:waitlist`, `event:{id}:guests`, `event:{id}:interested`.
- Pagination / ordering: by registration date, newest first; requests by when they were made; the waitlist in its order; paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`), `meta.total` for "Showing {n} of {total}". The CSV is generated by the server for the whole filtered list, not stitched from pages. A guest list upload is sent as one file and the server returns how many were added and which lines it refused.
- Bulk approve or decline: one request for the ticked rows; the result says how many went through.
- Refund: one request in flight; the confirmation names the amount and "Simulated · no money moved" until Stripe; on success the row reads Refunded.
- Privacy: nothing beyond what the attendee gave at registration, in the list, the panel, the requests or the CSV ([[D-43 An organizer sees only what the attendee gave at registration]]). An open event's count names nobody.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not on the event's team | to be defined by [[S-122 Attendees Story\|S-122]] S1 | Back to the workspace chooser |
| 404 Pin name not found | to be defined by S3, S4, S10 | "No one with that Pin name" (one body for not found and not findable: [[Frontend Contract]]) |
| 409 free level full | to be defined by S3 | "This level is full"; refetch the levels |
| 409 refund not allowed (event started, already refunded, not paid) | to be defined by S6 | Refetch the row; the action goes |
| 409 a draft event (no registrations) | to be defined by S7 | The S7 empty state |
| 400 a correction that empties full name or email, or a bad email | to be defined by S2 | The field's error under it |
| 409 approve when the level is full; a request already answered | to be defined by S8 | Refetch the requests; say which were not approved |
| 409 an action the event's access does not allow (requests on a paid event, guests on an open one) | to be defined by S8, S10, S13 | Refetch the event and its sections |
| 400 a guest list file with no valid line | to be defined by S10 | "Nothing in this file could be added" with the refused lines |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card ([[ND-54 Refund rules for paid tickets]] is fulfilled by [[D-54 The organizer refunds in full until the event starts]]). The refund row waits on the refund in [[FR-27 Payments & Orders Frontend Requirements|FR-27]]; what a refund does to the registration, pass and Event Ring is answered on D-54.
- S8–S10 and S13 wait on the event's Access setting ([[FR-52 Event Settings & Templates Frontend Requirements]]); for an open event, the Event Ring is given at check-in (answered on [[S-122 Attendees Story|S-122]] S13).

## Sign-off

- Approved by: khaled · on: 2026-12-04 (S1–S7 as written then)
- 2026-12-22 · set 📨 ready again by the frontend: the fixed form's answers (D-69), correcting answers, S8 approval queue, S9 waitlist, S10 invite-only guest list, S13 an open event's count; waiting on the backend's review
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-122 and D-54: S6 a refund cancels the registration and pass, removes the person from the Event Ring, tells them by email and in the app, frees the licence place; S8 Free RSVP confirms and emails the people waiting; S13 the Event Ring at check-in; the open questions answered; the S-122 and D-54 flags cleared; waiting on the backend's review
- 2026-12-22 · sent back to `draft` by the backend. For `/frontend`, against S-122: **(1) S8** says a person approved or declined "is told in the app"; this list says "by email" only: ask for both, as S6 does, or have `/pm` change the story. **(2) S10** "Only someone on the list can register; anyone else who opens the event is told it is by invitation" is missing: add the refusal and its error. **(3)** name the list that owns the attendee's side: asking to join (S8), joining the waitlist and taking an offered seat (S9), registering as a guest or plus-one or declining (S10), tapping I'm interested (S13); neither this list nor FR-22 asks for them · `/backend`
