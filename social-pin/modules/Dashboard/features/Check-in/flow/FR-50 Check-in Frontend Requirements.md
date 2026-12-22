---
id: FR-50
type: frontend-requirements
module: dashboard
feature: check-in
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-124 Check-in Story", "F-23 Events During", "D-43 An organizer sees only what the attendee gave at registration", "D-52 Each stand team member gets their own Event Ring and pass", "FR-45 Organizer Account & Team Frontend Requirements", "FR-48 Attendees Frontend Requirements", "FR-51 Event Analytics & Reports Frontend Requirements", "FR-43 Operator Panel Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Check-in · Frontend Requirements

> ⚠ Affected by [[S-124 Check-in Story]] (2026-12-22): 22 Dec decisions: S10 is now the downloadable event badge (fixed ticket code, door only, Already checked in on a second scan, Ticket no longer valid when cancelled); S6, S9, S12 later. For /frontend

> ⚠ Affected by [[D-73 One downloadable event badge per registration]] (2026-12-22): a downloadable event badge with a fixed ticket code, one per registration, door only; a second scan shows Already checked in; separate from the Pin badge (D-59)

> ⚠ Affected by [[S-124 Check-in Story]] (2026-12-09): S5-S12 added (guest-list tick-off, self check-in, walk-ins, headcount, session check-in, badges, undo, online join tracking); the story is back to draft. For /frontend

> Blocked by default until [[S-124 Check-in Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-50 Check-in]] · **Status:** Approved 2026-12-04 by khaled · **Story:** [[S-124 Check-in Story]] · **Backend Integration:** [[Check-in Backend Integration]]

Written by the **frontend** team, read by the backend: what the door needs (scan a pass, the result, live counts), on a laptop and on a door scanner's phone, and whether each need is met today. The screens are Organizer · Check-in, Door scanner · phone and the camera-blocked state on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); they have no ids in [[Screen Index]], so each section links its artboard. The pass and its 60-second code are [[F-23 Events During]]'s; checking it is not built.

## Per screen

### [Organizer · Check-in](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgCheckin) (S1, S2)

- Needs: the counts checked in, still to come, in the last 15 minutes, doors open and scanners working; the latest scans (newest first: the name when let in, what happened, the time); send the code read from a pass and get the result: let in (name, level, what it includes), code expired, already checked in (name, time, door), not for this event (nothing about the person). The counts and the latest scans move as scans come in at every door.
- Source today: not yet ([[S-124 Check-in Story|S-124]] S1, S2).

### [Door scanner · phone](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgScanner) (S3)

- Needs: the scanner's event on today and their door; checked in and still to come; the same scan and result as S2; sign out. Only the events on today, and no other screen.
- Source today: not yet (S3). The door scanner role and the scanner's door are [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]]'s, and where the door is set is an open question.

### [Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates): camera blocked (S4)

- Needs: nothing from the server; the browser's camera permission, and Try again.
- Source today: the browser.

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Check in a pass from the code it shows; the result and only the name and ticket | — | ❌ | [[S-124 Check-in Story\|S-124]] S2 |
| The event's check-in counts (in, to come, last 15 minutes, doors and scanners) | — | ❌ | S1 |
| The latest scans at every door | — | ❌ | S1 |
| A way to hear new scans and counts without reloading (push, or a poll interval the backend sets) | — | ❌ | S1 |
| The scanner's event on today and their door | — | ❌ | S3, [[FR-45 Organizer Account & Team Frontend Requirements\|FR-45]] |

## Behaviour expectations

- Scanning: the camera reads the pass's QR in the browser; the client sends the code it read and never decodes, stores or shows anything else of it. One scan in flight; the same code read twice within a second is ignored on the client.
- Result: shown at once and kept until the next scan; a sound or a colour per outcome is the client's choice.
- Realtime: the counts and the latest scans update as scans happen at every door, by push if the backend offers it, otherwise polled every few seconds while the screen is open and paused when the tab is hidden.
- Caching keys: `event:{id}:checkin:counts`, `event:{id}:checkin:latest`, `me:scanner`.
- Phone: the door scanner's screen fits a phone width; the camera is the rear one by default.
- Privacy: a scan shows the name, the level and what it includes, nothing of the profile, Rings or connections ([[D-43 An organizer sees only what the attendee gave at registration]]); a stand team member's pass reads "Exhibitor · {company}" ([[D-52 Each stand team member gets their own Event Ring and pass]]).

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not a scanner or staff of the event, or the event is not on today | to be defined by [[S-124 Check-in Story\|S-124]] S3 | "You can't check people in for this event" |
| code more than 60 seconds old | to be defined by S2 | **Code expired** · "Ask them to open their pass in the app." Nobody is checked in |
| already checked in | to be defined by S2 | **Already checked in** · "{name} came in at {time} through door {n}." |
| pass of another event, or no valid pass | to be defined by S2 | **Not for this event** · nothing about the person |
| camera permission denied | — (browser) | "The camera is blocked" · Try again |
| network or 5xx while scanning | — | "Couldn't check this pass" · scan again; nobody is let in on a failed call |

## Blocked by

- No decision card. Open questions on [[S-124 Check-in Story|S-124]]: where a scanner's door number is set; whether the door scanner role is the `EVENT_SCANNER` grant ([[FR-43 Operator Panel Frontend Requirements|FR-43]]) or a team role ([[FR-45 Organizer Account & Team Frontend Requirements|FR-45]]).
- The scan waits on the pass and its rotating code in [[F-23 Events During]].

## Sign-off

- Approved by: khaled · on: 2026-12-04
