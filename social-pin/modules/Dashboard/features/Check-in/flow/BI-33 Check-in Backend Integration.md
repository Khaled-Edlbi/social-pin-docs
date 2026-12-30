---
id: BI-33
type: backend-integration
module: dashboard
feature: check-in
status: current
scope: feature
screens: []
depends: ["BD-50 Check-in Backend Delivery"]
affects: ["frontend-delivery"]
related: ["S-124 Check-in Story", "FR-50 Check-in Frontend Requirements", "D-73 One downloadable event badge per registration", "D-75 Three team roles across all company events", "D-43 An organizer sees only what the attendee gave at registration", "D-52 Each stand team member gets their own Event Ring and pass", "D-59 The badge code changes every 60 seconds", "D-68 An event may have no end date", "BI-26 Events During Backend Integration", "BI-29 Organizer Account & Team Backend Integration", "Frontend Contract", "Frontend API Guide"]
pending: []
created: 2026-12-28
updated: 2026-12-30
tags: [backend-integration, backend-integration/current, module/dashboard, layer/backend]
---

# 🔌 Check-in · Backend Integration

**Feature:** [[F-50 Check-in]] · **Backend:** [[BD-50 Check-in Backend Delivery]] · **Requirements:** [[FR-50 Check-in Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how the Dashboard and the app call what was delivered for [[S-124 Check-in Story|S-124]] S1, S2, S3, S10 and S11. It matches the backend's `main` at `ca2d955` (pushed 2026-12-30). The screens are Organizer · Check-in and Door scanner · phone of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); they have no ids in [[Screen Index]]. Every path is under `/api/v1` with the bearer token.

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| Door scanner · phone (S3) | opens the Dashboard as a door scanner | `GET /organizer/check-in/today` |
| Organizer · Check-in (S1) | watches the tiles | `GET /events/:id/check-in/counts`, every `pollIntervalMs` |
| Organizer · Check-in, Latest at the door (S1) | watches the list, loads more | `GET /events/:id/check-in/scans?limit=&skip=`, polled with the counts |
| Organizer · Check-in, Door scanner · phone (S2, S10) | points the camera at a pass or a badge | `POST /events/:id/check-in/scans` `{ code, door? }` |
| Latest at the door (S11) | **Undo** on a row | `POST /events/:id/check-in/scans/:scanId/undo`, no body, with the row's `undoScanId` |
| Find a person by name (S11, S5), no screen drawn | types a name | `GET /events/:id/check-in/attendees?q=&limit=&skip=` |
| Find a person by name (S11, S5) | **Check in** or **Arrived** | `POST /events/:id/check-in/attendees/:attendeeId` `{ door? }` |
| Find a person by name, the attendee (S11) | **Undo** | `POST /events/:id/check-in/attendees/:attendeeId/undo`, no body |
| The app: the attendee's event badge (S10), no screen drawn | downloads the badge | `POST /events/:id/badge`, no body |
| The app: the event pass (s56) | opens the pass | `POST /rings/:eventRingId/pass` ([[BI-26 Events During Backend Integration\|BI-26]]) |

## Flow

1. **Pick the event.** A door scanner lands on `GET /organizer/check-in/today`: the events on today whose door they may work, the earliest first. An empty `events` is an answer, not an error: nothing to scan today. The owner and Staff may use the same list, or open Check-in from an event.
   Each event carries `entryControl`: `QR_SCAN` opens the camera and the search; `GUEST_LIST` opens the search only, "No scanning at {event}". An event with entry `NONE` is not listed, and its door routes answer 403.
2. **Ask for the door's name** and keep it on the device. Send it as `door` with every scan and every check-in by name. The server never sends it back as a setting.
3. **Scan.** Send the string the camera read, as it is, in `code`. The answer is **201 whatever the scan was worth**: read `outcome`. One scan in flight.
4. **After a scan**, show the result from the response and refetch the counts and the latest scans.
5. **Poll** the counts and the latest scans every `pollIntervalMs` (5000 today) while the screen is open. Stop while the tab is hidden. There is no push channel.
6. **A badge someone else used first:** the scan answers `ALREADY_CHECKED_IN`. Check the person's ID, undo with that answer's `undoScanId`, find the person by name, then check them in by name ([[D-73 One downloadable event badge per registration|D-73]]).
7. **The badge, in the app:** `POST /events/:id/badge` answers the same code each time. Draw it as a QR and save the badge as an image. It can be asked for before the event starts.

## Shapes that matter

```json
// GET /organizer/check-in/today
{
  "events": [
    { "eventId": "uuid", "name": "TechSummit '26",
      "startsAt": "2026-12-28T07:00:00.000Z", "endsAt": "2026-12-29T16:00:00.000Z", "timezone": "Asia/Beirut",
      "company": { "businessId": "uuid", "name": "Acme Events" },
      "myRole": "DOOR_SCANNER", "entryControl": "QR_SCAN", "door": null, "checkedIn": 212, "stillToCome": 88 }
  ],
  "pollIntervalMs": 5000
}

// GET /events/:id/check-in/counts
{ "eventId": "uuid", "checkedIn": 212, "stillToCome": 88, "lastFifteenMinutes": 31,
  "doorsOpen": 2, "scannersWorking": 3, "asOf": "2026-12-28T07:41:05.000Z", "pollIntervalMs": 5000 }

// POST /events/:id/check-in/scans, the request
{ "code": "the string the camera read", "door": "Door 1" }

// its answer, 201: one scan. The same shape comes from the check-in by name and
// from the undo of a scan, and is one row of the latest scans
{ "id": "uuid", "outcome": "LET_IN", "method": "PASS",
  "name": "Maya Fares", "level": "VIP", "includes": ["Both days", "VIP lounge", "Workshops"],
  "checkedInAt": "2026-12-28T07:41:00.000Z", "checkedInDoor": "Door 1",
  "door": "Door 1", "scannedAt": "2026-12-28T07:41:00.000Z",
  "undoneAt": null, "undoScanId": "uuid" }

// GET /events/:id/check-in/scans?limit=20&skip=0
{ "data": [ /* scans, newest first */ ], "meta": { "total": 342 } }

// GET /events/:id/check-in/attendees?q=maya&limit=20&skip=0
{ "data": [ { "id": "uuid", "name": "Maya Fares", "level": "VIP", "checkedIn": false } ], "meta": { "total": 1 } }

// POST /events/:id/check-in/attendees/:attendeeId/undo, 201: the attendee
{ "id": "uuid", "name": "Maya Fares", "level": "VIP", "checkedIn": false }

// POST /events/:id/badge, 201
{ "code": "32 base64url characters", "name": "Maya Fares", "level": "VIP",
  "event": { "id": "uuid", "name": "TechSummit '26", "startsAt": "2026-12-28T07:00:00.000Z",
    "endsAt": "2026-12-29T16:00:00.000Z", "timezone": "Asia/Beirut" } }
```

**The scan results, in full.** All five are 201 answers, never errors, and each is recorded and listed under Latest at the door.

| `outcome` | When | Checked in by this scan | What it carries | Show |
|---|---|---|---|---|
| `LET_IN` | a live pass, a badge, or a check-in by name | yes | `method`, `name`, `level`, `includes`, `checkedInAt`, `checkedInDoor`, `undoScanId` | **Let in · {name}**, the level and what it includes; with a badge, "{level} · let in with a badge"; by name, "{level} · checked in by name" |
| `ALREADY_CHECKED_IN` | the person is already in, a copied badge included | no | `method`, `name`, `checkedInAt`, `checkedInDoor`, `undoScanId`; `level` null, `includes` empty | **Already checked in** · "{name} came in at {checkedInAt} through {checkedInDoor}." |
| `CODE_EXPIRED` | a pass of this event whose 60 seconds are over | no | `method: "PASS"`; nothing about the person | **Code expired** · ask them to open their pass again |
| `TICKET_NOT_VALID` | a badge of this event whose registration was cancelled or refunded, or made again since | no | `method: "BADGE"`; nothing about the person | **Ticket no longer valid** |
| `NOT_FOR_THIS_EVENT` | a pass or a badge of another event, a pass whose registration was cancelled, a Pin badge, any other QR | no | `method` null; nothing about the person | **Not for this event** |

| Field | Values |
|---|---|
| `method` | `PASS` (the pass in the app), `BADGE` (the downloaded badge), `NAME` (found by name); null for `NOT_FOR_THIS_EVENT` |
| `name` | null on the three results that name nobody, and when the person's card has no name |
| `level` | the level's name, or "Exhibitor · {company}" for a stand team member ([[D-52 Each stand team member gets their own Event Ring and pass\|D-52]]); null when the registration has no level. Show it as it is |
| `includes` | always an array; filled for `LET_IN` only |
| `checkedInAt`, `checkedInDoor` | this scan's for `LET_IN`, the earlier check-in's for `ALREADY_CHECKED_IN`, null otherwise. Either can be null on `ALREADY_CHECKED_IN`; `checkedInDoor` is null when no door was typed |
| `door` | the door this scan was made at; null when none was sent |
| `undoneAt` | set on a `LET_IN` row once it was undone; the row stays on the list and stops counting |
| `undoScanId` | the `:scanId` to send to undo; null: offer no Undo on this row |
| `myRole` | `OWNER`, `STAFF`, `DOOR_SCANNER` |
| `door` on `check-in/today` | always null: the name is kept on the device |
| `endsAt` | null: the event has no end date ([[D-68 An event may have no end date\|D-68]]) |
| `lastFifteenMinutes` | the people let in during the last 15 minutes; undone check-ins are left out |
| `doorsOpen`, `scannersWorking` | the doors and the people with a scan in the last 15 minutes. A door counts only when its name was sent; "Door 1" and "door 1" are one door |

**What you send.** `code`: required, trimmed, up to 2048 characters. `door`: optional, trimmed, 1 to 80 characters; leave it out rather than send it empty or null. `q`: required, 1 to 80 characters, part of the name, any case. `limit`: 1 to 50, 20 by default. `skip`: from 0. A field the server does not know is refused with a 400.

## State to keep on the client

- The door's name, on the device. Never on the server.
- The last scan's result, until the next scan.
- Caching keys, as in [[FR-50 Check-in Frontend Requirements|FR-50]]: `me:scanner` (`check-in/today`), `event:{id}:checkin:counts`, `event:{id}:checkin:latest`, `event:{id}:checkin:search:{q}`. Refetch the counts, the latest scans and the search after a scan, a check-in by name or an undo.
- Never store, log or show the `code` read by the camera. In the app, the badge's `code` is a secret that lets its holder in once: show it to its owner only.

## Errors to handle

The body is `{ statusCode, errorCode, message, error, path, timestamp }` ([[BI-18 Error Contract Backend Integration|BI-18]]). `errorCode` is on the wire; a validation failure has none. Only `E_EVENT_MODULE_01` carries an extra field, `module`.

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 403 | `E_CHECK_IN_01` | on every `/events/:id/check-in/…` route, one body for: not the owner or on the events team of the event's company, no such event, a draft or cancelled one, not on today, entry control `NONE` | "You can't check people in for this event"; refetch `check-in/today` |
| 409 | `E_CHECK_IN_02` | both undo routes: the person is not checked in, or that check-in was undone already | refetch the row and the counts |
| 404 | `E_CHECK_IN_03` | undo of a scan: no such check-in at this event, or a scan that let nobody in | refetch the latest scans |
| 404 | `E_ATTENDEE_02` | check-in by name and undo on the attendee: not an attendee of this event, or their registration was cancelled | refetch the search |
| 409 | `E_CHECK_IN_05` | a scan at an event that ticks names off a list (`GUEST_LIST`) | hide the camera, find the person by name; refetch `check-in/today` |
| 404 | `E_EVENT_MODULE_01` | the badge: the organizer switched the badge or the whole of check-in off; `module` is `CHECK_IN` | no badge to download at this event |
| 404 | `E_CHECK_IN_04` | the badge: I have no registration that holds its place at this event | offer registration, not a badge |
| 404 | `E_EVENT_01` | the badge: no such event, or no longer available (cancelled, or held by Social Pin staff) | "This event isn't available" |
| 400 | — | an id that is not a UUID; `code` or `q` missing, blank or too long; `door` blank or over 80 characters; `limit` over 50; an unknown field | the field's error; for a scan, scan again |
| 401 | none, or `E_AUTH_04`, `E_AUTH_03` | the token is missing or expired (no code), the wrong kind of token, the account is suspended | refresh the session, then sign in again |
| 404 | `E_USER_01` | the signed-in account was deleted | sign out |
| network, 5xx | — | nobody is let in on a failed call | "Couldn't check this pass" · scan again |

| Route | Codes it throws, beside the 401s, `E_USER_01` and the 400 |
|---|---|
| `GET /organizer/check-in/today` | none: an empty list for someone on no team |
| `GET /events/:id/check-in/counts` | `E_CHECK_IN_01` |
| `GET /events/:id/check-in/scans` | `E_CHECK_IN_01` |
| `POST /events/:id/check-in/scans` | `E_CHECK_IN_01`, `E_CHECK_IN_05`; a code that lets nobody in is a 201 `outcome` |
| `POST /events/:id/check-in/scans/:scanId/undo` | `E_CHECK_IN_01`, `E_CHECK_IN_02`, `E_CHECK_IN_03` |
| `GET /events/:id/check-in/attendees` | `E_CHECK_IN_01` |
| `POST /events/:id/check-in/attendees/:attendeeId` | `E_CHECK_IN_01`, `E_ATTENDEE_02`; someone already in is a 201 `ALREADY_CHECKED_IN` |
| `POST /events/:id/check-in/attendees/:attendeeId/undo` | `E_CHECK_IN_01`, `E_CHECK_IN_02`, `E_ATTENDEE_02` |
| `POST /events/:id/badge` | `E_EVENT_01`, `E_EVENT_MODULE_01`, `E_CHECK_IN_04` |

## Rules the UI must respect

- **Branch on `outcome`, not on the status.** Let someone in on `LET_IN` only.
- The client never tells a pass from a badge, and never decodes the code. `method` says which it was.
- **The door is open on the event's days only**, in the event's own timezone: the whole first day to the whole last day. An event with no end date is on every day from its opening until it is closed. Outside them, every door route answers 403.
- The owner, Staff and Door scanners may all scan, search, check in by name and undo. A door scanner reaches no other organizer route ([[D-75 Three team roles across all company events|D-75]]).
- **Undo sends `undoScanId`**, not the row's `id`: on an `ALREADY_CHECKED_IN` row it is the earlier check-in. Undo takes back that one check-in; if the person was let in again since, it answers 409.
- A person is let in once per event, not once per day, by the pass, the badge or the name. After an undo, the same pass or badge lets them in again.
- If a call failed on the network, the check-in may still have been saved. Scan again: `ALREADY_CHECKED_IN` with a `checkedInAt` of a moment ago means it was.
- The door shows a name and a ticket, nothing else ([[D-43 An organizer sees only what the attendee gave at registration|D-43]]). There is no email, photo, Pin name or Ring in any answer.
- The search looks at the name only and needs `q`. Its `id` is the same attendee id as on the Attendees list.
- The badge is never the Pin badge ([[D-59 The badge code changes every 60 seconds|D-59]]). A badge from before a cancellation stays dead; registering again gives a new code, so the app downloads it again.

## Not available yet

- Exit scan: the Entry / Exit switch, coming back in, inside now, the latest to leave → [[S-124 Check-in Story|S-124]] S13. Do not send a mode: an unknown field is a 400.
- Check-in at an event with entry `NONE`: the story keeps it open for the headcount, and today its door routes refuse → S-124 S8.
- The guest list without a search: `q` is required → S-124 S5. Ticking a name off works through the check-in by name, and is listed as `NAME`.
- Walk-in registration → S-124 S7.
- The headcount → S-124 S8.
- Checking in a person with no registration at an open event, and giving them their Event Ring → S-124 S2. Held until the story names the code they show.
- The name given on the registration form: the door, the search and the badge read the name on the person's default card → S-124 S2, S10.
- The check-in time on the Attendees list: its `checkedInAt` is always null; only the scans carry the time → S-124 S2.

## Checklist

- [ ] The scanner's phone opens on `check-in/today`; an empty list says there is nothing to scan today.
- [ ] The door's name is asked for, kept on the device and sent with every scan and check-in by name.
- [ ] Each of the five outcomes has its own result; only `LET_IN` reads as let in.
- [ ] The counts and the latest scans poll every `pollIntervalMs` and stop while the tab is hidden.
- [ ] Undo uses `undoScanId` and is hidden when it is null.
- [ ] A badge used by someone else first: undo, find by name, check in by name.
- [ ] A failed call lets nobody in and offers to scan again.
- [ ] The app draws the badge's code as a QR, saves it as an image, and never logs it.
- [ ] Each error above maps to its screen.

## Log

- 2026-12-28 · flagged [[S-124 Check-in Story]]: the door is on main. Open: S2, S10 it shows the name on the person's card, not the one they registered with (D-43); it still scans while staff have paused or taken down the event. For /pm
