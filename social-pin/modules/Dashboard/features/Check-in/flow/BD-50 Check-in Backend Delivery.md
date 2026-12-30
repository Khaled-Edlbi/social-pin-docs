---
id: BD-50
type: backend-delivery
module: dashboard
feature: check-in
status: done
scope: feature
deployedTo: []
screens: []
depends: ["FR-50 Check-in Frontend Requirements"]
affects: ["backend-integration"]
related: ["BD-45 Organizer Account & Team Backend Delivery", "S-124 Check-in Story", "FR-50 Check-in Frontend Requirements", "BI-33 Check-in Backend Integration", "F-23 Events During", "BD-23 Events During Backend Delivery", "BD-48 Attendees Backend Delivery", "D-43 An organizer sees only what the attendee gave at registration", "D-52 Each stand team member gets their own Event Ring and pass", "D-73 One downloadable event badge per registration", "D-75 Three team roles across all company events"]
pending: ["[[FR-50 Check-in Frontend Requirements]]: S13 Exit scan (the mode, coming back in, inside now and the latest to leave, whether it is on)", "[[FR-50 Check-in Frontend Requirements]]: S7 walk-in registration, with payment on a paid level", "[[FR-50 Check-in Frontend Requirements]]: S8 the headcount, and the door kept open for it at Entry None", "[[S-124 Check-in Story]]: S2 the code shown at an open event with no registration, then its check-in and Event Ring"]
created: 2026-12-04
updated: 2026-12-30
tags: [backend-delivery, backend-delivery/done, module/dashboard, layer/backend]
---

# ✅ Check-in · Backend Delivery

> ⚠ Affected by [[QB-32 Check-in QA Backend]] (2026-12-30): QA on main dd01990, failing. Other than the story: the door and the badge show the card's name, not the registered one (B16, B24); the check-in time on Attendees is always null (B17). Not built: B3, B40, B41 to B48. For /backend

**Feature:** [[F-50 Check-in]] · **Status:** Done · **Integration guide:** [[BI-33 Check-in Backend Integration]] · **Requirements:** [[FR-50 Check-in Frontend Requirements]] · **QA:** [[QB-32 Check-in QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-50 Check-in Frontend Requirements|FR-50]] was approved; the first part, built to the story of that day, is on `main` since 2026-12-22 (merge `e8bb219`); the door's name, the badge, undo and check-in by name followed (merge `4801101`). This note describes the backend's `main` at `ca2d955`, pushed 2026-12-30.

## Endpoints, tables and code

All under `/api/v1`, bearer auth. **"The door"** means: the owner of the event's organizer company, or someone with a live place on its events team as `STAFF` or `DOOR_SCANNER`, while the event is on today. Everyone and everything else gets one 403 `E_CHECK_IN_01`.

| Method · path | Who | What | Story part |
|---|---|---|---|
| `GET /organizer/check-in/today` | any signed-in user | `events[]`: the events on today whose door I may work, the earliest first, with the company, `myRole`, `entryControl`, `checkedIn` and `stillToCome`; an event with entry None is not listed; `pollIntervalMs`. `door` is always null. Empty for someone on no team. Unpaged | [[S-124 Check-in Story\|S-124]] S3 |
| `GET /events/:id/check-in/counts` | the door | `checkedIn`, `stillToCome`, `lastFifteenMinutes`, `doorsOpen`, `scannersWorking`, `asOf`, `pollIntervalMs` | S1 |
| `GET /events/:id/check-in/scans` | the door | every scan at every door, newest first, undone check-ins included; `limit` up to 50 (20 by default), `skip`; `{ data, meta: { total } }` | S1 |
| `POST /events/:id/check-in/scans` | the door | `{ code, door? }`; 201 with an `outcome`: `LET_IN`, `CODE_EXPIRED`, `ALREADY_CHECKED_IN`, `TICKET_NOT_VALID`, `NOT_FOR_THIS_EVENT`; 409 `E_CHECK_IN_05` at a guest-list event | S2, S3, S5, S10 |
| `POST /events/:id/check-in/scans/:scanId/undo` | the door | takes back that check-in, answers the undone scan; 404 `E_CHECK_IN_03`, 409 `E_CHECK_IN_02` | S11 |
| `GET /events/:id/check-in/attendees` | the door | the event's attendees by name, `q` required: `{ id, name, level, checkedIn }`, the latest registered first; paged as the scans | S11, S5 |
| `POST /events/:id/check-in/attendees/:attendeeId` | the door | `{ door? }`; checks the person in by name, answers a scan with `method: NAME`; 404 `E_ATTENDEE_02` | S11, S5 |
| `POST /events/:id/check-in/attendees/:attendeeId/undo` | the door | takes back the check-in that counts, answers the attendee; 404 `E_ATTENDEE_02`, 409 `E_CHECK_IN_02` | S11 |
| `POST /events/:id/badge` | the attendee, for their own registration | `{ code, name, level, event }`: the fixed ticket code, the same on every call; 404 `E_EVENT_01`, `E_CHECK_IN_04`, and `E_EVENT_MODULE_01` when Check-in or its Badge option is off | S10 |

**Used beside them:** the attendee's pass, `POST /rings/:eventRingId/pass` ([[BD-23 Events During Backend Delivery|BD-23]]).

**Error codes added:** `E_CHECK_IN_01` (403, not at this door), `E_CHECK_IN_02` (409, nothing to undo), `E_CHECK_IN_03` (404, no such check-in at this event), `E_CHECK_IN_04` (404, no registration, so no badge), `E_CHECK_IN_05` (409, no scanning at a guest-list event). `E_ATTENDEE_02` (404) is shared with the attendee list.

**Tables / models:**

| Migration | What it adds |
|---|---|
| `20261205150000_check_in` | `event_check_in_scans` (`EventCheckInScan`): one row per scan, whatever it answered; the enum `CHECK_IN_OUTCOME` |
| `20261222130000_door_scanner_role` | `DOOR_SCANNER` in `EVENTS_TEAM_ROLE`; `events_team_members.last_door` |
| `20261222160000_check_in_door_badge_undo` | on the scans: `door_name`, `method` (the enum `CHECK_IN_METHOD`: `PASS`, `BADGE`, `NAME`), `status_before`, `undone_at`, `undone_by`; `TICKET_NOT_VALID` in `CHECK_IN_OUTCOME`; `event_ticket_codes` (`EventTicketCode`): the hash of a badge's code, one per registration. The old number column `door` stays and nothing reads it |

A partial unique index keeps one standing check-in per registration. A check-in also moves `EventParticipant.status` to `CHECKED_IN`.

**Code:** `src/modules/check-in/` in the backend repository (`check-in.controller.ts`, `check-in-today.controller.ts`, `event-badge.controller.ts`, `check-in.service.ts`, `event-badge.service.ts`, `event-ticket-code.service.ts`); who is on the team comes from `RingAccessService.eventsTeamCompaniesFilter`, the pass is read by `BadgeService.readPass`, and what counts as checked in is in `src/prisma/validators/check-in.validator.ts`.

## How it works

A scan sends the code of a pass or a badge, with the door's name; the server answers let in, code expired (a pass over 60 seconds old), already checked in, ticket no longer valid (a badge of a cancelled registration), or not for this event, and returns only the name, the level and what it includes ([[D-43 An organizer sees only what the attendee gave at registration]]).

- **When the door is open.** The event is published, on or ended, never a draft or a cancelled one, and today, in the event's own timezone, is one of its days. The whole first and last day count. An event with no end date is on every day from its opening until it is closed.
- **The event's entry control** ([[BD-53 Event Settings & Templates Backend Delivery|BD-53]]). QR scan: scan, or find a name. Guest list: find a name only, a scan is refused. None: there is no door at all, every route answers 403 `E_CHECK_IN_01`.
- **What decides it, in order.** A pass or a badge of another event is "not for this event" before anything else, so an old pass of another event tells nothing. A pass of a cancelled registration reads the same; only a badge says "ticket no longer valid".
- **One person, once.** The registration's own status is the gate, moved by a conditional update: two doors reading one code at the same moment let the person in once. A check-in is once per event, not per day.
- **What is kept.** Every scan is recorded with its outcome, the door, the time and who scanned. A scan that names nobody keeps nothing about the person.
- **The badge.** One code per registration, 192 bits, stored only as a hash and given to the attendee alone. Nothing is revoked on a cancellation: the door reads the registration as it is now. Registering again gives a new code, and the old one stays dead. It can be downloaded before the event starts, unlike the pass.
- **Undo.** The registration goes back to the status it had. The scan stays on the list with `undoneAt` and stops counting. Undoing a scan takes back that check-in only: if the person was let in again since, it answers 409.
- **Last here.** Every scan, check-in by name and undo by a team member writes `last_here_at` and `last_door` on their events-team place, whatever the scan answered. The two are written together, so an undo, or a scan with no door, empties `last_door`. The owner has no place, so nothing is written for them. `GET /businesses/:id/events-team` returns both ([[BD-45 Organizer Account & Team Backend Delivery|BD-45]]).
- **What the door does not look at.** The company's licence, and a hold by Social Pin staff: at a paused or taken-down event the door still scans, while the attendee can no longer get a pass or a badge (404 `E_EVENT_01`).
- **Live counts.** There is no push. The counts and the scanner's events carry `pollIntervalMs` (5000). A door or a scanner is counted as open or working after a scan in the last 15 minutes.

### What exists

- The pass and its code, as the app shows it.
- S1, S2 · checking a pass in from its code with its result, the counts, the latest scans, and a poll interval.
- S3 · the scanner's events on today, the door's typed name taken with each scan and returned, and the Door scanner role ([[D-75 Three team roles across all company events]]).
- S10 · the badge with its fixed ticket code ([[D-73 One downloadable event badge per registration]]).
- S11 · undo, on a scan or on the attendee, and check-in by name.
- S5, in part · the search by name with arrived or not, and marking a person arrived, are the routes of S11.
- The [[BI-33 Check-in Backend Integration]] note.

### Gaps

Against [[FR-50 Check-in Frontend Requirements|FR-50]] as approved 2026-12-28:

- S13 · **Exit scan**: a scan with a mode (entry or exit), someone scanned out let back in with the same pass or badge, inside now and the latest to leave, whether Exit scan is on for the event, the two refusals (not inside; Exit scan off). A check-in is once per event today → [[S-124 Check-in Story|S-124]].
- S8 · at **Entry · None** the whole door is refused, while the story keeps Check-in open for the headcount.
- S5 · the guest list itself: the search needs a name, so the list cannot be shown without one. A person ticked off is listed as checked in by name.
- S8 · the headcount with Entry · None: +1, −1 and the total inside.
- S7 · walk-in registration, with the payment on a paid level.
- S2 · the scan at an open event with no registration, and the Event Ring it gives: held until S-124 names the code the person shows.
- S2, S10 · the name shown at the door, searched and printed on the badge is the one on the person's default card, not the one they gave on the registration form. The Attendees list shows the form's name, so the two can differ.
- S2 · the Attendees list does not show when a person was checked in: its `checkedInAt` is always null, though the time is on the scan ([[BD-48 Attendees Backend Delivery|BD-48]]).

## Log

- 2026-12-04 · `in-progress`: [[FR-50 Check-in Frontend Requirements|FR-50]] approved by khaled; gaps listed against S-124 · `/backend`
- 2026-12-22 · the first part merged to the backend's `main` (`e8bb219`, branch `BD-50/check-in/door-scan`); [[FR-50 Check-in Frontend Requirements|FR-50]] approved again by khaled with the badge, the typed door, tick-off, walk-ins, headcount and undo; the note stays `in-progress` for them · `/backend`
- 2026-12-22 · flagged [[S-124 Check-in Story]]: S2: which code does a person show at an open event with no registration? The pass needs a registration and the Pin badge is never used at the door. Held until answered. For /pm
- 2026-12-28 · [[FR-50 Check-in Frontend Requirements|FR-50]] approved again by khaled with S13 Exit scan and the headcount kept at Entry · None; the gaps rewritten, and what the merge `4801101` built moved to What exists · `/backend`
- 2026-12-28 · flagged [[S-124 Check-in Story]]: S2: which code does a person show at an open event with no registration? The pass needs a registration and the Pin badge is never used at the door. Held until answered. For /pm
- 2026-12-28 · the backend's `main` pushed (`929242b`) · S1, S2, S3 without the Entry control, S10, S11, and S5's search and arrived by name · BI-33 written · `/backend`
- 2026-12-28 · merged to the backend's `main` (`997fe14`, with [[BD-53 Event Settings & Templates Backend Delivery|BD-53]]) · S3, S5 the entry control on the scanner's events, no scan at a guest-list event; S10 the badge can be switched off. Written up 2026-12-30 · `/backend`
- 2026-12-30 · flagged [[S-124 Check-in Story]]: S3, S5 the entry control is on main (ca2d955): the scanner's events carry it and a guest-list event refuses a scan. S8 an event with entry None has no door at all yet, so no headcount. For /pm
