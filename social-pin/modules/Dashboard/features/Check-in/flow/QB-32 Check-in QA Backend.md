---
id: QB-32
type: qa-backend
module: dashboard
feature: check-in
status: failing
scope: feature
screens: []
depends: ["BD-50 Check-in Backend Delivery", "BI-33 Check-in Backend Integration", "S-124 Check-in Story"]
affects: ["S-124 Check-in Story"]
related: ["FR-50 Check-in Frontend Requirements", "D-73 One downloadable event badge per registration", "D-75 Three team roles across all company events", "D-43 An organizer sees only what the attendee gave at registration", "D-45 Each attendee owns their own Event Ring", "D-52 Each stand team member gets their own Event Ring and pass", "D-59 The badge code changes every 60 seconds", "GET /organizer/check-in/today", "GET /events/:id/check-in/counts", "GET /events/:id/check-in/scans", "POST /events/:id/check-in/scans", "POST /events/:id/check-in/scans/:scanId/undo", "GET /events/:id/check-in/attendees", "POST /events/:id/check-in/attendees/:attendeeId", "POST /events/:id/check-in/attendees/:attendeeId/undo", "POST /events/:id/badge", "POST /rings/:eventRingId/pass", "E_ATTENDEE_02", "E_EVENT_01"]
pending: []
unmet: ["[[BD-50 Check-in Backend Delivery]]: S3 · an event with entry None is in the scanner's list, with no scanning; it is left out (B3)", "[[BD-50 Check-in Backend Delivery]]: S2, S10 · the door and the badge show the name given at registration; they show the card's name (B16, B24)", "[[BD-50 Check-in Backend Delivery]]: S2 · Attendees shows the check-in time; it is always null (B17)", "[[BD-50 Check-in Backend Delivery]]: S5 · the whole guest list; it is refused without a name typed (B40)", "[[BD-50 Check-in Backend Delivery]]: S7 · walk-ins registered at the door; no option and no route (B41, B42)", "[[BD-50 Check-in Backend Delivery]]: S8 · the headcount at entry None; no route (B43, B44)", "[[BD-50 Check-in Backend Delivery]]: S13 · the exit scan and how many are inside; not built (B45 to B48)"]
created: 2026-12-30
updated: 2026-12-30
tags: [qa-backend, qa-backend/failing, module/dashboard, layer/qa]
---

# 🧪 Check-in · QA Backend

**Feature:** [[F-50 Check-in]] · **Verifies:** [[BD-50 Check-in Backend Delivery]] against [[S-124 Check-in Story]] and [[FR-50 Check-in Frontend Requirements]], with the shapes and codes of [[BI-33 Check-in Backend Integration]] · **Verdict:** Failing on backend `main` `dd01990` (2026-12-30): 33 of 48 rows as expected, 7 story parts unmet, no bug

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against [[BI-33 Check-in Backend Integration]] and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** [[S-124 Check-in Story|S-124]] S1, S2, S3, S5, S7, S8, S10, S11 and S13: the door and who may work it, the scan and its results, the counts, the badge, undo, check-in by name, the guest list, walk-ins, the headcount and the exit scan.

**Recorded only**, without a verdict on the story, because an answer is still open:

- **The scan at an open event with no registration** (B19): the story does not name the code the person shows. Flagged on S-124 for the PM.
- **The door while staff paused the event or took it down** (B20): the door still scans, and the story does not say. Flagged on S-124 for the PM.

**Not covered here:**

- **S6, S9, S12:** later. The **wallet pass** (S10): later.
- **S4, the blocked camera:** the browser's, nothing on the server.
- **The words on the screens**, the Entry / Exit switch and the door's name kept on the device: QA Frontend.
- **The badge as an image** (S10): the app draws it; the API gives its code and its words.
- **Recording an undo in the event's activity log** (S11): that log comes later.

## How to run

- **The build:** the commit alone, installed from the lockfile, type check and unit tests first, then the built API on a free local port. Routes under `/api/v1`.
- **The database:** a fresh local PostgreSQL with PostGIS, every migration applied, dropped after the run.
- **People:** company K, active, verified, with a live licence: owner O, ST staff of the events team, DS and D2 door scanners, M a member outside the events team. X a stranger. Company E, an exhibitor at T, with SM on its stand (`PUT /businesses/E/events/T/team`).
- **Attendees of T:** A1 to A9, on the level "VIP" with something in its includes. A3 registered under another name than the one on their default card.
- **Events of K, all on today unless said:** T, access `PAID_TICKETS`, entry `QR_SCAN`; T2, a second one with `QR_SCAN` and one attendee, its dates put back to today after B7; G, entry `GUEST_LIST`, with G1 and G2; N, entry `NONE`; U, access `OPEN`, entry `QR_SCAN`, for B19; P, a published one that starts tomorrow, with A1 registered; one draft and one cancelled event with today's date.
- **Written in the database**, where no route sets it: an event's dates once people are registered, a registration cancelled during the event (the organizer's refund stops at the start), and the staff state of B20.
- **A pass** is `POST /rings/:eventRingId/pass` by the attendee; its code lives 60 seconds, so take it just before the scan. B12 waits it out.
- "At the same moment" means two calls sent together, not one after the other.
- Rows run in order; later rows build on earlier ones.

## Expected behaviour

### Who may work the door (S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | — | DS, O and ST `GET /organizer/check-in/today` | 200 with T, T2, G and U, the earliest first, each with the company, `myRole`, `entryControl`, `checkedIn`, `stillToCome` and `door` null; `pollIntervalMs` 5000. Not P, the draft or the cancelled one | ✅ |
| B2 | — | M, X, then nobody signed in, the same call | 200 with `events` empty twice; 401 | ✅ |
| B3 | — | DS reads the same list for N | N is listed with `entryControl` `NONE`, so the screen can say "No scanning at {event}" (S3) | ❌ not built: N is not listed |
| B4 | — | O, ST, DS, M, X `GET /events/T/check-in/counts`; O on P, the draft, the cancelled one and an unknown id | O, ST and DS 200; every other one 403 `E_CHECK_IN_01`, the same body | ✅ |
| B5 | — | X calls the latest scans, a scan, both undos, the search and the check-in by name at T | 403 `E_CHECK_IN_01` each; nothing is recorded | ✅ |
| B6 | — | DS `GET /organizer/events/T`, its levels and its orders | 403 `E_EVENT_MANAGE_01` each | ✅ |
| B7 | T2's dates moved in turn: starts later today; ended earlier today; ended yesterday; no end date and opened last week | DS reads its counts each time, in T2's own timezone | 200, 200, 403 `E_CHECK_IN_01`, 200 | ✅ |

### The scan and its results (S1, S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B8 | nobody scanned yet | DS reads T's counts | `checkedIn` 0, `stillToCome` everyone registered, `lastFifteenMinutes`, `doorsOpen` and `scannersWorking` 0, `asOf`, `pollIntervalMs` | ✅ |
| B9 | — | DS scans with no `code`; a blank one; one over 2048 characters; a blank `door`; a `door` of 81 characters | 400 each, no `errorCode`; the latest scans stay empty | ✅ |
| B10 | A1's live pass | DS `POST /events/T/check-in/scans` with `door` "Door 1"; then reads the counts | 201 `LET_IN`, `method` `PASS`, the name, `level` "VIP", its `includes`, `checkedInAt`, `checkedInDoor` "Door 1", `undoScanId`; the counts read 1 in, one fewer to come, 1 in 15 minutes, 1 door, 1 scanner | ✅ |
| B11 | B10 | D2 scans A1's pass again at "Door 2" | 201 `ALREADY_CHECKED_IN` with the name, the first `checkedInAt` and "Door 1"; `level` null, `includes` empty; `checkedIn` stays 1 | ✅ |
| B12 | A2's pass code, more than 60 seconds old | DS scans it | 201 `CODE_EXPIRED`, no name, no level; A2 is not checked in | ✅ |
| B13 | A2's live pass | DS and D2 scan the same code at the same moment | one `LET_IN`, one `ALREADY_CHECKED_IN`; `checkedIn` up by one | ✅ |
| B14 | — | DS scans at T: a live pass of T2, an old one of T2, a badge of T2, a person's Pin badge, any other text, the pass of a registration just cancelled | 201 `NOT_FOR_THIS_EVENT` each, `method`, `name` and `level` null | ✅ |
| B15 | SM's pass | DS scans it | `LET_IN`, `level` "Exhibitor · {E's name}" | ✅ |
| B16 | A3's pass | DS scans it | `LET_IN` with the name A3 gave at registration, not the one on their card (S2, D-43) | ❌ differs: the card's name |
| B17 | B10 | ST reads A1 on `GET /organizer/events/T/attendees` | A1 reads checked in, with the time of B10 in `checkedInAt` (S2) | ❌ differs: checked in, but `checkedInAt` is always null |
| B18 | the scans so far | ST `GET /events/T/check-in/scans`; with `limit` 2 and `skip` 2; with `limit` 51 | every scan at every door, newest first, with its outcome, door and time, a name only on the results that carry one; the page asked, the same `meta.total`; 400 | ✅ |
| B19 | U, open, no registration | X comes to the door to be scanned | recorded only: no code to scan in this build; the story asks a check-in and an Event Ring (see *Scope*) | recorded: badge 404 `E_CHECK_IN_04`; the Pin badge scans as `NOT_FOR_THIS_EVENT` |
| B20 | T2 paused by staff, then taken down | DS scans a live pass taken before; the attendee asks a badge | recorded only: the door still scans, the badge is 404 `E_EVENT_01` in this build (see *Scope*) | recorded |

### The door's name (S1, S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B21 | B10 to B18 | D2 scans once with no `door`, then as "door 1", then as "VIP entrance" | `door` null, then as typed; `doorsOpen` counts "Door 1" and "door 1" as one and the scan with no door as none; `scannersWorking` 2 | ✅ |

### The event badge (S10)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B22 | — | A4 `POST /events/T/badge` twice; A1 the same at P, which starts tomorrow | 201 with `code`, `name`, `level` and the event, the same `code` both times; 201 | ✅ |
| B23 | — | X, not registered, asks a badge of T; then of an unknown event; then signed out | 404 `E_CHECK_IN_04`; 404 `E_EVENT_01`; 401 | ✅ |
| B24 | — | A3 asks their badge | `name` is the one given at registration (S10) | ❌ differs: the card's name |
| B25 | A4's badge | DS scans it; scans it again; scans A4's live pass | `LET_IN` with `method` `BADGE`; `ALREADY_CHECKED_IN` with the time and the door; `ALREADY_CHECKED_IN` | ✅ |
| B26 | A5's badge and live pass | DS scans one and D2 the other at the same moment | one `LET_IN`, one `ALREADY_CHECKED_IN` | ✅ |
| B27 | A6 has a badge, then their registration is cancelled | DS scans the badge; A6 asks a badge again | `TICKET_NOT_VALID`, `method` `BADGE`, no name; 404 `E_CHECK_IN_04` | ✅ |
| B28 | A6 registers again | A6 asks a badge; DS scans the old one, then the new one | a new `code`; `TICKET_NOT_VALID`; `LET_IN` | ✅ |
| B29 | — | O switches the `BADGE` option of `CHECK_IN` off; A5 asks a badge; O switches it on again; A5 asks again | 404 `E_EVENT_MODULE_01` with `module` `CHECK_IN`; then 201 | ✅ |

### Undo and check-in by name (S11)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B30 | A1 in (B10) | D2 undoes with the `undoScanId` of B11's answer; then DS scans A1's pass | 201 with `undoneAt` set; the counts go back by one and the row stays in the latest scans; then `LET_IN` again | ✅ |
| B31 | B30 | DS undoes the same scan again; undoes the scan of B12; undoes a scan of T from G | 409 `E_CHECK_IN_02`; 404 `E_CHECK_IN_03` twice | ✅ |
| B32 | A2 in | DS and D2 undo A2's check-in at the same moment | one 201, one 409 `E_CHECK_IN_02`; the count goes back by one only | ✅ |
| B33 | — | DS `GET /events/T/check-in/attendees` with part of a name in the other case; with part of an email; with `q` missing, then of 81 characters | the people whose name matches, each `id`, `name`, `level` and `checkedIn` and nothing more; nobody; 400 twice | ✅ |
| B34 | A8 not in | DS and D2 check A8 in by name at the same moment, with a `door` | one 201 `LET_IN` with `method` `NAME`, the name and the level, one `ALREADY_CHECKED_IN`; the counts move by one | ✅ |
| B35 | — | DS checks in by name, at T, an attendee of T2; then someone whose registration is cancelled | 404 `E_ATTENDEE_02` each | ✅ |
| B36 | B34 | DS undoes on the attendee, then again | 201 with `checkedIn` false; 409 `E_CHECK_IN_02` | ✅ |
| B37 | a copy of A7's badge let someone in first | DS scans A7's badge, undoes with `undoScanId`, finds A7 by name, checks them in; the copy is scanned once more | `ALREADY_CHECKED_IN`; 201; A7 with `checkedIn` false; `LET_IN` by `NAME`, on top of the latest scans; `ALREADY_CHECKED_IN` | ✅ |

### The guest list (S5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B38 | G, entry `GUEST_LIST` | DS scans G1's live pass | 409 `E_CHECK_IN_05`; G1 is not checked in | ✅ |
| B39 | G | DS finds G1 by name and marks them arrived; reads the counts; undoes it | `LET_IN` with the name and the ticket only; 1 in, one fewer to come; back to 0 | ✅ |
| B40 | G | DS asks for the list with no name typed | everyone on the list, name and ticket, arrived or not (S5) | ❌ not built: 400 without a name |

### Walk-ins (S7)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B41 | the option is off on a new event | O `PATCH /organizer/events/T/modules/CHECK_IN/options/WALK_IN { on: true }` | 200, the option is on (S7) | ❌ not built: 400 `E_EVENT_MODULE_04` |
| B42 | B41 | DS registers a walk-in with a name, an email and a level, a free one, then a paid one with the payment at the door | the person is registered and checked in at once and is on Attendees; the paid one has a simulated order (S7) | ❌ not built: no walk-in route |

### The headcount (S8)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B43 | N, entry `NONE` | O and ST open Check-in at N | 200 with how many are inside now, 0 (S8) | ❌ not built: 403 `E_CHECK_IN_01` |
| B44 | B43 | O counts +1 three times and ST −1 once, at two doors, two of the calls at the same moment | the total reads 2 for both; no name in any body (S8) | ❌ not built: no headcount route |

### Exit scan (S13)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B45 | T and G | O reads the modules of T and switches Exit scan on; tries the same on G | it is off at first, then on at T; refused at G, whose entry is not QR scan (S13) | ❌ not built: no such module |
| B46 | B45, A1 in | DS scans A1's pass on Exit | A1 is recorded as having left, with the name and the ticket only; A1's Event Ring and event mode stay (S13) | ❌ not built: a scan has no Exit |
| B47 | B46 | DS scans A1's pass on Entry; the same with A4 and their badge, out then in | `LET_IN` each, not "Already checked in" (S13) | ❌ not built: `ALREADY_CHECKED_IN` |
| B48 | B46 | ST reads the counts and the latest scans | how many are inside now, and the latest to leave (S1, S13) | ❌ not built: neither is given |

## State diagram

One registration at the door, as built. Exit and coming back in (S13) are not in the delivery.

```mermaid
stateDiagram-v2
  [*] --> NotYet: registered
  NotYet --> CheckedIn: pass, badge or name (LET_IN)
  CheckedIn --> CheckedIn: any other scan (ALREADY_CHECKED_IN)
  CheckedIn --> NotYet: undo
  NotYet --> Cancelled: registration cancelled
  Cancelled --> Cancelled: old badge (TICKET_NOT_VALID)
  Cancelled --> NotYet: registers again, a new badge code
```

## Error matrix

A code that lets nobody in is a 201 with an `outcome`, never an error.

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| not on the door's team · no such event · a draft or cancelled one · not on today · entry `NONE` | 403 | `E_CHECK_IN_01` | each other |
| undo: not checked in, or undone already | 409 | `E_CHECK_IN_02` | — |
| undo of a scan: not of this event, or it let nobody in | 404 | `E_CHECK_IN_03` | each other |
| by name: not an attendee of this event, or cancelled | 404 | `E_ATTENDEE_02` | each other |
| a scan at a guest-list event | 409 | `E_CHECK_IN_05` | — |
| the badge: no registration that holds its place | 404 | `E_CHECK_IN_04` | — |
| the badge: Check-in or its Badge option is off | 404 | `E_EVENT_MODULE_01` | — |
| the badge: no such event, or not available | 404 | `E_EVENT_01` | each other |
| a door scanner on another organizer route | 403 | `E_EVENT_MANAGE_01` | a stranger |

| Outcome | Checked in by it | Names the person |
|---|---|---|
| `LET_IN` | yes | yes, with the level and its includes |
| `ALREADY_CHECKED_IN` | no | yes, with the earlier time and door |
| `CODE_EXPIRED` | no | no |
| `TICKET_NOT_VALID` | no | no |
| `NOT_FOR_THIS_EVENT` | no | no |

## Privacy and access checks

- No answer of the door carries an email, a photo, a Pin name, a Ring or a connection; the search gives four fields only (B10, B18, B33).
- A pass or a badge of another event tells nothing about the person, old or live (B14).
- The name shown is the one given at registration, not the profile's (B16, B24).
- Someone not on the door's team cannot tell an event that exists from one that does not (B4).
- A badge's code is given to its attendee only, and is in no answer of the door (B18, B22).
- A door scanner reaches the door of today's events and no other organizer route (B1, B4, B6).

## Verdict

- Run on: 2026-12-30 · build: backend `main` `dd01990` (cloned alone; type check and build clean, unit tests 3,490/3,490; 46 migrations on an empty database, PostgreSQL 17.4 with PostGIS 3.6.2; the built API on a local port, signed tokens) · result: **failing** · failing rows: B3, B16, B17, B24, B40–B48 · story parts unmet: S2, S3, S5, S7, S8, S10, S13 · bugs: none
- **As expected:** B1, B2, B4–B15, B18, B21–B23, B25–B39. The scan and its results, who may work the door, the badge, undo, and check-in by name; two scanners on one code never let a person in twice, repeated five times or more.
- **Other than the story:** the door and the badge show the name on the person's card, not the one given at registration (B16, B24); the check-in time is missing on Attendees (B17). The search at the door uses the card's name too, so the name on Attendees may find nobody.
- **Not built:** an event with entry None in the scanner's list (B3), the guest list without typing a name (B40), walk-ins (B41, B42), the headcount (B43, B44), the exit scan (B45–B48).
- **Recorded only:** B19, B20; the questions stay with the PM.
- **Approximations:** B20 used staff's own pause and take-down routes. Cancelled registrations, E's stand and T2's dates were written in the database. "No route" was tried on likely paths, because no note names one.

## Log

- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · written as a draft, not run: B1–B48, from S-124 S1–S3, S5, S7, S8, S10, S11 and S13, BD-50 and BI-33
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · first run on backend `main` `dd01990`: 33 rows as expected, 13 rows of the story unmet, 2 recorded only, no bug. `draft` → `failing`
- 2026-12-30 · flagged [[BD-50 Check-in Backend Delivery]]: QA on main dd01990, failing. Other than the story: the door and the badge show the card's name, not the registered one (B16, B24); the check-in time on Attendees is always null (B17). Not built: B3, B40, B41 to B48. For /backend
- 2026-12-30 · flagged [[BD-48 Attendees Backend Delivery]]: This note says nothing of the feature is on main, but main has the organizer's attendees routes, free tickets and invitations. Since 666ae57 both are refused with 409 E_ATTENDEE_04 on a paused or taken-down event. For /backend
- 2026-12-30 · flagged [[S-122 Attendees Story]]: S3, S4: since backend main 666ae57 a free ticket and an invitation are refused while staff have paused or taken down the event. The story does not say; is that right? For /pm
