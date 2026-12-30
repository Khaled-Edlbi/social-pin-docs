---
id: FR-50
type: frontend-requirements
module: dashboard
feature: check-in
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-28
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-124 Check-in Story", "D-73 One downloadable event badge per registration", "D-75 Three team roles across all company events", "D-59 The badge code changes every 60 seconds", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "F-23 Events During", "F-22 Events Before", "D-43 An organizer sees only what the attendee gave at registration", "D-52 Each stand team member gets their own Event Ring and pass", "FR-45 Organizer Account & Team Frontend Requirements", "FR-48 Attendees Frontend Requirements", "FR-51 Event Analytics & Reports Frontend Requirements", "FR-43 Operator Panel Frontend Requirements", "FR-52 Event Settings & Templates Frontend Requirements", "Frontend Contract", "D-45 Each attendee owns their own Event Ring"]
pending: []
created: 2026-12-04
updated: 2026-12-30
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Check-in · Frontend Requirements

> Blocked by default until [[S-124 Check-in Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-50 Check-in]] · **Status:** Approved 2026-12-28 by khaled after the backend's review; 📨 ready 2026-12-27, brought to the approved S-124 of 2026-12-27 (S13 Exit scan, inside now, the headcount kept when Entry is None); before that, 2026-12-22, to the approved S-124 and D-75 (the door typed on the scan screen, the role kept when entry control is off, the Event Ring at an open event; approved 2026-12-22 by Omar Fostok; S1–S4 first approved 2026-12-04 by khaled; S5, S7, S8, S10 and S11 added) · **Story:** [[S-124 Check-in Story]] · **Backend Integration:** [[BI-33 Check-in Backend Integration]]

Written by the **frontend** team, read by the backend: what the door needs (scan a pass or a badge, tick off a name, register a walk-in, count heads, the result, live counts), on a laptop and on a door scanner's phone, and whether each need is met today. The screens are Organizer · Check-in, Door scanner · phone and the camera-blocked state on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer). They have no ids in [[Screen Index]], so each section links its artboard; S5, S7, S8 and S11 have no screen drawn yet, so their sections follow the story. The pass and its 60-second code are [[F-23 Events During]]'s; checking it is not built.

**Since 2026-12-22** (the story approved by Omar Fostok): the door reads **the pass in the app or the downloadable event badge**, one badge per registration with a fixed ticket code ([[D-73 One downloadable event badge per registration]]). What the screen does follows the event's **Entry control** setting ([[FR-52 Event Settings & Templates Frontend Requirements]]): QR scan (S1–S3, S10), guest-list tick-off (S5), none with a headcount (S8; Check-in stays in the sidebar for it, decided by Omar Fostok 2026-12-27). **Exit scan** (S13, at the client's request 2026-12-23, decided by Omar Fostok) is a module the organizer switches on, only with QR scan ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] S4). A door scanner is a team role on every event of the company ([[D-75 Three team roles across all company events]]). S6 self check-in, S9 session check-in and S12 online join tracking are **later**: this list asks nothing for them.

## Per screen

### [Organizer · Check-in](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgCheckin) (S1, S2, S10)

- Needs: the counts checked in, still to come, in the last 15 minutes, doors open and scanners working; the latest scans (newest first: the name when let in, what happened, the time).
- Send the code read from **a pass or a badge** and get the result: let in (name, level, what it includes, and whether it came in with a badge: "{level} · let in with a badge"); code expired (a pass code more than 60 seconds old); already checked in (name, time, door; the same for a copied badge); **ticket no longer valid** (a badge of a cancelled registration); not for this event (nothing about the person). At an **open event with no registration**, the person's code from the app checks them in and **gives them their Event Ring** there and then; the result says so ("{name} · checked in · Event Ring given") ([[D-45 Each attendee owns their own Event Ring]], [[FR-48 Attendees Frontend Requirements|FR-48]] S13). Each scan is sent with the door's name (S3).
- The counts and the latest scans move as scans come in at every door.
- Source today: not yet ([[S-124 Check-in Story|S-124]] S1, S2, S10).

### The downloadable event badge (S10)

- Needs, for the door: one fixed ticket code per registration that the check-in call accepts alongside the 60-second pass code, each letting a person in once ([[D-73 One downloadable event badge per registration]]). It is never the Pin badge's code, which changes every 60 seconds and is for connecting ([[D-59 The badge code changes every 60 seconds]]). A cancelled registration's ticket code stops working.
- Needs, for the attendee (the app's side, [[F-22 Events Before]]): the badge to download with the pass, carrying the ticket code and only what the attendee gave at registration. It downloads **as an image** in the first release, so the ticket code's QR must read from a phone screen or a printout; a wallet pass comes later (answered on D-73, 2026-12-22).
- Source today: not yet (S10). No ticket code is issued.

### [Door scanner · phone](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgScanner) (S3)

- Needs: the scanner's events on today; checked in and still to come; the same scan and result as S2; sign out. Only the events on today, and no other screen.
- **The door's name is typed by the scanner** on the scan screen ("Door 1", "VIP entrance") before scanning, and can be changed; the client keeps it for that device and sends it with every scan, so it shows on each result ("through {door}") and on the latest scans (S1). Nothing else sets it ([[D-75 Three team roles across all company events]]).
- With Exit scan on, the **Entry / Exit** switch (S13) is on this screen too, and **Inside now** beside the counts.
- **The role stays when an event's entry control is None or tick-off**: at that event there is nothing to scan, and the screen reads "No scanning at {event}: entry is {None | by guest list}." The event's Entry control comes with the scanner's events.
- Source today: not yet (S3). The door scanner role is [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]]'s, a team role of its own, not the `EVENT_SCANNER` grant.

### [Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates): camera blocked (S4)

- Needs: nothing from the server; the browser's camera permission, and Try again.
- Source today: the browser.

### Guest-list tick-off (S5), no screen drawn

- Needs, when Entry control is guest-list tick-off: the attendees searched by name, each row with the name and ticket only, and whether they arrived. **Arrived** checks the person in. The counts of S1 move as people are ticked off.
- Source today: not yet (S5).

### Walk-in registration (S7), no screen drawn

- Needs, when the walk-in option is on: **Register a walk-in** with name, email, ticket level and the fixed form's required fields (full name, email); on a paid level, the payment at the door (simulated until Stripe). The person is registered and checked in at once and appears on Attendees ([[FR-48 Attendees Frontend Requirements|FR-48]]).
- Source today: not yet (S7, [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

### Headcount for open events (S8), no screen drawn

- Needs, when Entry control is None: **+1** in and **−1** out, and how many are inside now, added up across every door and every person counting at once. Counts only, never names. **Check-in stays in the sidebar with Entry · None** to show it (decided by Omar Fostok 2026-12-27; [[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] S1, S2).
- Source today: not yet (S8). The same count feeds an open event's arrivals on Attendees ([[FR-48 Attendees Frontend Requirements|FR-48]], S13).

### Undo a check-in (S11), no screen drawn

- Needs: **Undo** on a row of the latest scans, or on the attendee, takes the person back to not checked in; the counts move back.
- **A badge code someone else used first** (S2, S10, S11): the scan returns already checked in with the time. Staff check the person's ID, undo the wrong check-in, then **check the person in by name**: a search of the event's attendees by name (name and ticket only) and **Check in** on the attendee, offered **whatever the Entry control** ([[D-73 One downloadable event badge per registration]]). It shows in the latest scans as "{level} · checked in by name".
- Source today: not yet (S11). Recording it in the event's activity log comes with that log, later ([[S-119 Organizer Account & Team Story|S-119]] S12): no row asks for it.

### Exit scan (S13), no screen drawn

In the MVP, at the client's request (2026-12-23, decided by Omar Fostok), only while the **Exit scan** module is on, which needs Entry control set to QR scan ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] S4). With it off, none of this shows.

- **Entry / Exit switch:** the door scanner switches the device between Entry and Exit on the scan screen (S1 and the phone, S3). The client keeps the mode for that device, as the door's name, and sends it with every scan; the screen shows which mode it is in, plainly, so a door never scans the wrong way by accident.
- **An exit scan** of the pass or the badge records the person as having left; the result shows the name and ticket only, as an entry scan does ([[D-43 An organizer sees only what the attendee gave at registration]]), with the time and the door.
- **Coming back in:** someone scanned out is let in again by their next **Entry** scan with the same pass or badge, not "Already checked in" (S2, S10). A badge's one-use rule ends at the next exit scan, and the server decides it.
- **Leaving ends nothing:** the person's Event Ring and event mode stay ([[D-45 Each attendee owns their own Event Ring]]); the client neither asks nor changes anything in the app for it.
- **Inside now** and **Latest to leave** on the check-in screen (S1): how many are inside now (in minus out, the server's count) and the latest exit scans, newest first, with the name when shown, the door and the time.
- Source today: not yet (S13).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Check in from the code a pass or a badge shows; the result and only the name and ticket | `POST /events/:id/check-in/scans` | ✅ | [[S-124 Check-in Story\|S-124]] S2, S10 |
| A fixed ticket code per registration, accepted at the door once, refused when the registration is cancelled | `POST /events/:id/badge`, `POST /events/:id/check-in/scans` | ✅ | S10, [[D-73 One downloadable event badge per registration\|D-73]] |
| The event's check-in counts (in, to come, last 15 minutes, doors and scanners) | `GET /events/:id/check-in/counts` | ✅ | S1 |
| The latest scans at every door | `GET /events/:id/check-in/scans` | ✅ | S1 |
| A way to hear new scans and counts without reloading (push, or a poll interval the backend sets) | `GET /events/:id/check-in/counts` (`pollIntervalMs`) | ✅ | S1, S8 |
| The scanner's events on today, each with its Entry control | `GET /organizer/check-in/today` | ✅ | S3, [[FR-45 Organizer Account & Team Frontend Requirements\|FR-45]] |
| The door's name taken with each scan, returned on the result and the latest scans | `POST /events/:id/check-in/scans`, `GET /events/:id/check-in/scans` | ✅ | S1, S3, [[D-75 Three team roles across all company events\|D-75]] |
| At an open event with no registration, a scan checks the person in and gives their Event Ring | — | ❌ | S2, [[D-45 Each attendee owns their own Event Ring\|D-45]] |
| Tick-off: attendees searched by name with arrived or not; mark arrived | `GET /events/:id/check-in/attendees`, `POST /events/:id/check-in/attendees/:attendeeId` | ✅ | S5 |
| Register a walk-in and check them in, with payment on a paid level | — | ❌ | S7 |
| Headcount: +1, −1, and the total inside, across doors | — | ❌ | S8 |
| Undo a check-in | `POST /events/:id/check-in/scans/:scanId/undo`, `POST /events/:id/check-in/attendees/:attendeeId/undo` | ✅ | S11 |
| Check a person in by name: search attendees by name, check in, under any Entry control | `GET /events/:id/check-in/attendees`, `POST /events/:id/check-in/attendees/:attendeeId` | ✅ | S11, [[D-73 One downloadable event badge per registration\|D-73]] |
| Whether Exit scan is on for the event, with the event | — | ❌ | S13, [[FR-52 Event Settings & Templates Frontend Requirements\|FR-52]] S4 |
| Scan with a mode (entry or exit) and the door; an exit records the person as left, name and ticket only | — | ❌ | S13 |
| Let a person scanned out back in with the same pass or badge | — | ❌ | S13 |
| Inside now and the latest to leave, in the counts and the latest scans | — | ❌ | S1, S13 |

## Behaviour expectations

- Scanning: the camera reads the pass's or the badge's QR in the browser; the client sends the code it read and never decodes, stores or shows anything else of it. One scan in flight; the same code read twice within a second is ignored on the client. Which code it is (pass or badge) is the server's to tell.
- Result: shown at once and kept until the next scan; a sound or a colour per outcome is the client's choice. Nobody is let in on a failed call.
- Mode: the screen shows the scan, the tick-off list or the counter from the event's Entry control, read with the event; the server refuses the other actions, except undo and check-in by name, which every mode offers (S11).
- Realtime: the counts, the latest scans and the headcount update as they happen at every door, by push if the backend offers it, otherwise polled every few seconds while the screen is open and paused when the tab is hidden.
- Headcount: each tap is one request; the client shows the server's total, not its own sum.
- Caching keys: `event:{id}:checkin:counts`, `event:{id}:checkin:latest`, `event:{id}:checkin:exits`, `event:{id}:checkin:search:{q}`, `event:{id}:headcount`, `event:{id}:modules` (shared with FR-52), `me:scanner`. The door's name and the Entry / Exit mode are kept on the device, not on the server; the mode resets to Entry when Exit scan is switched off.
- Inside now: the server's count, refreshed with the other counts; the client never subtracts on its own.
- Phone: the door scanner's screen fits a phone width; the camera is the rear one by default.
- Privacy: a scan or a tick shows the name, the level and what it includes, nothing of the profile, Rings or connections ([[D-43 An organizer sees only what the attendee gave at registration]]); a stand team member's pass reads "Exhibitor · {company}" ([[D-52 Each stand team member gets their own Event Ring and pass]]).

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not a scanner or staff of the event, or the event is not on today | to be defined by [[S-124 Check-in Story\|S-124]] S3 | "You can't check people in for this event" |
| pass code more than 60 seconds old | to be defined by S2 | **Code expired** · "Ask them to open their pass again." Nobody is checked in |
| already checked in (a pass, or a badge used before, a copy included) | to be defined by S2, S10 | **Already checked in** · "{name} came in at {time} through door {n}. A copied badge ends here too." |
| badge of a cancelled registration | to be defined by S10 | **Ticket no longer valid** · "This registration was cancelled, so its badge stopped working." |
| pass or badge of another event, or no valid code | to be defined by S2 | **Not for this event** · nothing about the person |
| 409 an action the event's entry control does not allow | to be defined by S5, S8 | Refetch the event; show its mode |
| 400 a walk-in with no name, a bad email, or a full level | to be defined by S7 | The field's error under it; "This level is full" |
| 409 undo a person who is not checked in | to be defined by S11 | Refetch the row |
| 409 exit scan of someone not inside (never let in, or already out) | to be defined by S13 | **Not inside** · "{name} isn't checked in right now." Nothing changes |
| 409 exit scan while Exit scan is off (switched off meanwhile) | to be defined by S13 | Refetch the event; the switch goes back to Entry |
| camera permission denied | — (browser) | "The camera is blocked" · Try again |
| network or 5xx while scanning | — | "Couldn't check this pass" · scan again; nobody is let in on a failed call |

## Blocked by

- No decision card and no open question: the door's name and the role under None or tick-off are answered on [[D-75 Three team roles across all company events]], the open event's Event Ring on [[S-124 Check-in Story|S-124]] S2. The door scanner is a team role ([[D-75 Three team roles across all company events]], [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]]).
- Open on [[D-73 One downloadable event badge per registration|D-73]]: what happens when a shared code gets someone else in first. The download format is answered: an image.
- The scan waits on the pass and its rotating code in [[F-23 Events During]]; the badge on its download in the app ([[F-22 Events Before]]).

## Sign-off

- Approved by: khaled · on: 2026-12-04 (S1–S4 as written then)
- 2026-12-22 · set 📨 ready again by the frontend: S10 the downloadable event badge (D-73), S5 tick-off, S7 walk-ins, S8 headcount, S11 undo; waiting on the backend's review
- 2026-12-22 · still 📨 ready: S11 check-in by name under any Entry control after undoing a badge code someone else used first (D-73); the D-73 flag cleared
- 2026-12-22 · still 📨 ready: S10's badge downloads as an image, a wallet pass later (D-73); the D-73 flag cleared
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-124 and D-75: S3 the door's name typed on the scan screen, kept per device, sent with each scan; the No scanning line when entry control is None or tick-off; S2 the Event Ring given at an open event's scan; the open questions answered; the S-124 and D-75 flags cleared; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-124 · one row is held, not built yet: the scan at an open event with no registration, since the story does not name the code the person shows (the pass needs a registration, the Pin badge is never used at the door); flagged on S-124 · `/backend`
- 2026-12-27 · set 📨 ready again by the frontend, to the approved S-124 of 2026-12-27 (decided by Omar Fostok): S13 Exit scan, only while the module is on with QR scan: the Entry / Exit switch kept per device and sent with each scan, an exit recorded with name and ticket only, back in with the same pass or badge, the Event Ring and event mode untouched, Inside now and Latest to leave; S8 Check-in kept with Entry · None; rows and errors added; the S-124 flag cleared; waiting on the backend's review
- 2026-12-28 · approved by khaled after the backend's review against S-124 of 2026-12-27 · the scan at an open event with no registration stays held: S-124 S2 still does not name the code the person shows (flagged on S-124). The headcount is read as the Owner's and Staff's: a Door scanner has nothing to do at an event with Entry · None (S3) · `/backend`
