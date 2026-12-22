---
id: FR-56
type: frontend-requirements
module: dashboard
feature: sub-events
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-130 Sub-events Story", "D-79 Sub-events in the first release", "D-55 One level of events only", "D-45 Each attendee owns their own Event Ring", "D-75 Three team roles across all company events", "FR-46 Event Setup & Publishing Frontend Requirements", "FR-48 Attendees Frontend Requirements", "FR-50 Check-in Frontend Requirements", "FR-52 Event Settings & Templates Frontend Requirements", "FR-53 Event Page & Sharing Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Sub-events · Frontend Requirements

> Blocked by default until [[S-130 Sub-events Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-63 Sub-events]] · **Status:** Approved 2026-12-22 by khaled, brought to the approved S-130 and D-79 (no Attended, Full with no waiting list, any day of an open-ended event; approved 2026-12-22 by Omar Fostok) · **Story:** [[S-130 Sub-events Story]] · **Backend Integration:** [[Sub-events Backend Integration]]

Written by the **frontend** team, read by the backend: what an event's sub-events need (the list with sign-ups, add or edit one with its speakers, its own sign-up with a capacity, what stays the main event's, the page and the app) and whether each need is met today. The screen is Organizer · Sub-events on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSubEvents); it has no id in [[Screen Index]]. A sub-event is a panel, a show or a forum **inside one event**: **no ticket, no payment and no Event Ring of its own** ([[D-79 Sub-events in the first release]], [[D-55 One level of events only]], [[D-45 Each attendee owns their own Event Ring]]). It is a module the organizer switches on ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] S4). Nothing here exists yet.

## Per screen

### [Organizer · Sub-events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSubEvents): the list (S1)

- Needs: whether the Sub-events module is on for the event (the sidebar entry under The programme shows only then). The event's sub-events: id, name, kind (panel, show, forum), day and time (from, to), place, whether it has its own sign-up, sign-ups and capacity, and whether it is **full**. No attended count: a sub-event has no check-in of its own.
- The tiles: sub-events (with how many today and tomorrow, in the event's time zone), sign-ups (across the ones with their own sign-up), speakers (distinct, across all sub-events). The design's **Attended** tile and column are not built ([[D-79 Sub-events in the first release]]).
- Per row, Sign-ups reads "{n} of {capacity}", **Full**, or "Open to all" without its own sign-up.
- Source today: not yet ([[S-130 Sub-events Story|S-130]] S1).

### [Organizer · Sub-events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSubEvents): add or edit (S2)

- Needs: create, update, remove a sub-event: name, description, kind, day, from, to, place, speakers. The time must fall within the event's dates; for an event with **no end date**, on **any day the event is open** ([[D-68 An event may have no end date]], [[D-79 Sub-events in the first release]]). The server refuses one outside them.
- Speakers are picked from the event's speakers (id, name) ([[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] S5); a speaker's profile in the app lists every talk and sub-event they are part of (the server's).
- Remove: when people have signed up, the server returns the count so the client asks first; removing tells them it was cancelled (in-app notice, its shape the backend's).
- Source today: not yet (S2).

### Own sign-up (S3)

- Needs: own sign-up on or off and its capacity (a whole number above zero); sign-ups so far. The capacity cannot go below the sign-ups already taken.
- **No waiting list** ([[D-79 Sub-events in the first release|D-79]]): the design's "When full · Waiting list" is not built. A full sub-event takes no more sign-ups and shows **Full** on the list, the event page and in the app; a place freed by a cancellation opens it again.
- Source today: not yet (S3).

### What stays the main event's (S4)

- No ticket, price or Ring field on a sub-event; the server refuses one.
- People get in through the main event's check-in ([[FR-50 Check-in Frontend Requirements|FR-50]]). **A sub-event has no check-in of its own** ([[D-79 Sub-events in the first release|D-79]]): nothing counts who attended it, and this list asks for no check-in route.
- Who signed up for a sub-event, among the event's attendees ([[FR-48 Attendees Frontend Requirements|FR-48]]): the sub-events a person signed up for, with what they gave at registration only.
- Source today: not yet (S4).

### On the event page and in the app (S5)

- The event page lists the sub-events with the agenda: name, kind, time, place, speakers ([[FR-53 Event Page & Sharing Frontend Requirements|FR-53]]). The page hands off to the app for signing up.
- In the app (Events Before, [[F-22 Events Before]]): a person registered for the event reserves a place in a sub-event with its own sign-up and cancels it; the server refuses anyone not registered for the main event, and a full sub-event. The app's screens are the app's requirements; this list names the routes they share.
- Source today: not yet (S5).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The event's sub-events with sign-ups, capacity, full or not | — | ❌ | [[S-130 Sub-events Story\|S-130]] S1 |
| The tile counts (today and tomorrow, sign-ups, speakers) | — | ❌ | S1 |
| Create, update, remove a sub-event (within the event's dates; any open day of an event with no end date) | — | ❌ | S2, D-68 |
| The event's speakers to pick from | as [[FR-46 Event Setup & Publishing Frontend Requirements\|FR-46]] S5 | ❌ | S2 |
| Own sign-up on or off, capacity (not below the sign-ups taken) | — | ❌ | S3, [[D-79 Sub-events in the first release\|D-79]] |
| Sign up for a sub-event and cancel, only when registered for the main event, within capacity | — | ❌ | S3, S5, D-79 |
| The sub-events a person signed up for, among the event's attendees | — | ❌ | S4, [[FR-48 Attendees Frontend Requirements\|FR-48]] |
| Sub-events on the public event page | — | ❌ | S5, [[FR-53 Event Page & Sharing Frontend Requirements\|FR-53]] |
| A cancelled sub-event's notice to who signed up | — | ❌ | S2 |

## Behaviour expectations

- Counts (sign-ups, speakers, today and tomorrow) and whether a sub-event is full come from the server; the client never adds them up.
- Refetch / realtime: none. The list on open and after save or remove; sign-ups as of the last read.
- Unsaved edits: leaving an edited sub-event asks first.
- Times: in the event's time zone, as the server returns them.
- Role-aware UI: the owner and staff edit; a door scanner does not see Sub-events ([[D-75 Three team roles across all company events]]).
- Caching keys: `event:{id}:sub-events`, `event:{id}:sub-events:{subId}`, `event:{id}:sub-events:counts`, `event:{id}:speakers`.
- Ordering: by day and start time; unpaged (an event has few).
- Module off: the entry and the screen are hidden; the server keeps the sub-events archived ([[F-63 Sub-events]]).

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not the owner or staff of the event's team | to be defined by [[S-130 Sub-events Story\|S-130]] S1 | Back to the workspace chooser |
| 404 the Sub-events module is off | to be defined by S1 | Back to the event's Setup |
| 400 a time outside the event's dates (or a day an open-ended event is not open), an empty name, a capacity below the sign-ups | to be defined by S2, S3 | The field's error under it |
| 409 the sub-event is full (sign-up) | to be defined by S3, S5 | "This sub-event is full." |
| 403 not registered for the main event (sign-up) | to be defined by S5 | "Register for {event} first." |
| network or 5xx | — | "This didn't load" · Try again; nothing is saved on a failed call |

## Blocked by

- No decision card and no open question: no waiting list, no check-in of its own and any day of an open-ended event are answered on [[D-79 Sub-events in the first release|D-79]].

## Sign-off

- Approved by: — · on: —
- 2026-12-22 · written and set 📨 ready by the frontend from the approved [[S-130 Sub-events Story|S-130]] (S1–S5), to D-79; waiting on the backend's review
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-130 and D-79: S1 the Attended tile and column dropped, Full shown; S2 any day an open-ended event is open; S3 no waiting list; S4 no check-in of its own; the open questions answered; the S-130 and D-79 flags cleared; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-130 · `/backend`
