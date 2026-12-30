---
id: BI-31
type: backend-integration
module: dashboard
feature: event-setup
status: current
scope: feature
screens: []
depends: ["BD-46 Event Setup & Publishing Backend Delivery"]
affects: ["frontend-delivery"]
related: ["FR-46 Event Setup & Publishing Frontend Requirements", "S-120 Event Setup & Publishing Story", "D-54 The organizer refunds in full until the event starts", "D-67 One standard event, templates later", "D-68 An event may have no end date", "D-70 Speakers without a Pin get a private invitation", "D-71 Event messages go by email only", "D-78 Licences in the first release", "BI-18 Error Contract Backend Integration", "BI-22 Events Before Backend Integration", "BI-29 Organizer Account & Team Backend Integration", "BI-32 Tickets & Registration Backend Integration", "BI-34 Licences Backend Integration", "Frontend Contract", "Frontend API Guide"]
pending: []
created: 2026-12-28
updated: 2026-12-30
tags: [backend-integration, backend-integration/current, module/dashboard, layer/backend]
---

# 🔌 Event Setup & Publishing · Backend Integration

**Feature:** [[F-46 Event Setup & Publishing]] · **Backend:** [[BD-46 Event Setup & Publishing Backend Delivery]] · **Requirements:** [[FR-46 Event Setup & Publishing Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how the Dashboard calls what was delivered for [[S-120 Event Setup & Publishing Story|S-120]] S1–S8 and S16. It matches the backend's `main` at `ca2d955` (pushed 2026-12-30). The screens are on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); they have no ids in [[Screen Index]]. Every path is under `/api/v1` with the bearer token.

Every route is for the **owner** of the company and the **`STAFF`** of its events team. A door scanner is refused on all of them.

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| Organizer · Events (S1) | opens Events, picks a chip, loads more | `GET /organizer/workspaces/:businessId/events?state=&limit=&skip=` |
| Create an event (S2) | picks a cover (optional), then **Create draft** | `POST /files`, then `POST /organizer/workspaces/:businessId/events` |
| Event setup (S3, S7, S8) | opens an event | `GET /organizer/events/:eventId` |
| Event setup, details, dates and venue (S3) | saves a section | `PATCH /organizer/events/:eventId` |
| Agenda (S4) | opens the agenda; **Add session** | `GET /organizer/events/:eventId/sessions`; `POST /organizer/events/:eventId/sessions` |
| Speakers (S5) | opens the list | `GET /organizer/events/:eventId/speakers` |
| Add a speaker by Pin name (S5) | types a Pin name; **Send invitation** | `GET /organizer/events/:eventId/speakers/lookup?pinName=`; `POST /organizer/events/:eventId/speakers` `{ pinName }` |
| Add a speaker by hand (S5) | fills the form; **Add and invite** | `POST /files` for the photo (optional), then `POST /organizer/events/:eventId/speakers/by-hand` |
| One speaker and their invitation (S5) | opens a speaker | `GET /organizer/events/:eventId/speakers/:speakerId` |
| The same | **Send again**; **Cancel the invitation** | `POST …/speakers/:speakerId/invitation/send-again`; `POST …/speakers/:speakerId/invitation/cancel` |
| The same, used with another email | **Yes, link it**; **No, cancel the invitation** | `POST …/speakers/:speakerId/invitation/link`; `POST …/speakers/:speakerId/invitation/decline` |
| Ready to publish (S6) | reads the checklist | `GET /organizer/events/:eventId/checklist` |
| Event setup header (S6) | **Publish**; **Unpublish**; **Cancel the event** | `POST /organizer/events/:eventId/publish`; `…/unpublish`; `…/cancel` |
| Preview in the app (S6) | opens the preview | `GET /organizer/events/:eventId/preview` |
| Event with no end date (S16) | **Close the event** | `POST /organizer/events/:eventId/close` |

`publish`, `unpublish`, `cancel`, `close` and the four `invitation/…` calls take no body. Every `POST` answers 201, every `GET` and `PATCH` 200.

## Flow

1. The workspace gives the `businessId` ([[BI-29 Organizer Account & Team Backend Integration|BI-29]]). `GET …/workspaces/:businessId/events` fills the cards and the chips in one call. `counts.all` 0 is "No events yet".
2. **Create draft** answers the event as its setup reads it: open the setup with its `id`, with no second read. It works whatever the licence's state.
3. In the setup, read the event's modules first ([[BI-35 Event Settings & Templates Backend Integration|BI-35]]): on a new event the agenda and the speakers are switched off, and their routes answer 404 `E_EVENT_MODULE_01` until they are switched on. Then read the event, the checklist, and the sessions and speakers whose module is on. After a `PATCH`, replace the event with the answer and refetch the checklist.
4. **Publish** when `ready` is true. The answer is the event: replace it, then refetch the events list and its counts. On a refusal, refetch the checklist: its Licence line says which.
5. Once published, `registrations` chooses the button: 0 offers **Unpublish**, more offers **Cancel event**. The server counts again when you call.
6. **Cancel the event** answers `{ event, refunds }`: show how many orders were refunded and how much, then refetch the list.
7. An event with `noEndDate` true offers **Close the event…**. The answer is the event, now `ENDED` with `closedAt`: show the Closed state from it.

## Shapes that matter

```json
// GET /organizer/workspaces/:businessId/events
{
  "data": [
    { "id": "uuid", "name": "TechSummit '26", "coverUrl": null,
      "startsAt": "2027-03-12T06:00:00.000Z", "endsAt": "2027-03-14T15:00:00.000Z",
      "timezone": "Asia/Beirut", "venueName": "Seaside Arena", "city": "Beirut",
      "registrations": 412, "capacity": 600,
      "state": "PUBLISHED", "noEndDate": false, "publishedAt": "2027-01-10T09:00:00.000Z",
      "closedAt": null, "cancelledAt": null,
      "staffState": null, "staffStateAt": null, "staffReason": null,
      "isEnded": false, "readOnly": false }
  ],
  "meta": { "total": 1 },
  "counts": { "all": 6, "draft": 2, "published": 1, "ended": 3, "cancelled": 0, "paused": 0, "takenDown": 0 }
}

// POST /organizer/workspaces/:businessId/events
{ "name": "TechSummit '26", "startsAt": "2027-03-12T06:00:00.000Z", "endsAt": "2027-03-14T15:00:00.000Z",
  "venue": "Seaside Arena", "city": "Beirut", "timezone": "Asia/Beirut", "coverFileId": "uuid" }

// The event: GET and PATCH /organizer/events/:eventId, and the answer of create, publish, unpublish and close
{ "id": "uuid", "businessId": "uuid", "name": "TechSummit '26", "description": null,
  "coverFileId": null, "coverUrl": null,
  "startsAt": "2027-03-12T06:00:00.000Z", "endsAt": null, "timezone": "Asia/Beirut",
  "venueName": "Seaside Arena", "city": "Beirut", "registrations": null,
  "state": "DRAFT", "noEndDate": true, "publishedAt": null, "closedAt": null, "cancelledAt": null,
  "staffState": null, "staffStateAt": null, "staffReason": null, "isEnded": false, "readOnly": false }

// GET /organizer/events/:eventId/checklist
{ "eventId": "uuid", "ready": false,
  "items": [
    { "key": "DETAILS", "done": true, "required": true, "line": "Done" },
    { "key": "TICKETS", "done": true, "required": true, "line": "3 levels, 1 free" },
    { "key": "REGISTRATION_FORM", "done": true, "required": false, "line": "The same for every event" },
    { "key": "EXHIBITORS", "done": true, "required": false, "line": "4 of 12 booths assigned (optional)" },
    { "key": "DOOR_SCANNERS", "done": true, "required": false, "line": "3 team members can scan" },
    { "key": "LICENCE", "done": false, "required": true, "line": "Starter · 2 of 3 events" }
  ],
  "licence": { "plan": "Starter", "eventsUsed": 2, "eventsLimit": 3, "verified": false, "blockedBy": "NOT_VERIFIED" } }

// POST /organizer/events/:eventId/cancel ("event" is the whole event above, cut short here)
{ "event": { "id": "uuid", "state": "CANCELLED", "cancelledAt": "2027-02-01T09:00:00.000Z", "readOnly": true },
  "refunds": { "ordersRefunded": 41, "totals": [ { "currency": "USD", "amount": "4920.00" } ], "simulated": true } }

// POST /organizer/events/:eventId/sessions
{ "title": "Opening keynote", "day": "2027-03-12", "from": "09:00", "to": "10:00", "room": "Main hall", "levelIds": ["uuid"] }

// One session, as the POST answers it; GET …/sessions is { "data": [ … ], "meta": { "total": 1 } }
{ "id": "uuid", "title": "Opening keynote", "day": "2027-03-12",
  "startsAt": "2027-03-12T07:00:00.000Z", "endsAt": "2027-03-12T08:00:00.000Z", "room": "Main hall",
  "speakers": [], "levels": [ { "id": "uuid", "name": "Delegate" } ], "onEveryPass": false }

// GET /organizer/events/:eventId/speakers
{ "data": [
    { "id": "uuid", "source": "PIN_NAME", "linked": false, "pinName": "nour.saleh", "displayName": "Nour Saleh",
      "titleCompany": null, "bio": null, "photoUrl": null, "email": null, "status": "INVITED",
      "invitedAt": "2026-12-28T09:00:00.000Z", "answeredAt": null, "invitation": null },
    { "id": "uuid", "source": "BY_HAND", "linked": false, "pinName": null, "displayName": "Rana Aziz",
      "titleCompany": "CTO, Acme", "bio": null, "photoUrl": null, "email": "rana@acme.example", "status": null,
      "invitedAt": "2026-12-28T09:05:00.000Z", "answeredAt": null,
      "invitation": { "state": "SENT", "email": "rana@acme.example", "sentAt": "2026-12-28T09:05:00.000Z",
        "expiresAt": "2027-01-27T09:05:00.000Z", "sentAgain": false, "usedWithEmail": null } }
  ],
  "meta": { "total": 2 },
  "counts": { "accepted": 0, "waiting": 1, "addedByHand": 1 } }

// POST /organizer/events/:eventId/speakers/by-hand
{ "fullName": "Rana Aziz", "titleCompany": "CTO, Acme", "email": "rana@acme.example", "bio": "…", "photoFileId": "uuid" }

// GET /organizer/events/:eventId/speakers/lookup?pinName=nour.saleh
{ "pinName": "nour.saleh", "displayName": "Nour Saleh", "speakerStatus": null }
```

Every speaker write answers the one speaker, in the list's shape.

**The event**

| Field | Values |
|---|---|
| `state` | `DRAFT`, `PUBLISHED`, `ENDED`, `CANCELLED`, `PAUSED`, `TAKEN_DOWN`. `PAUSED` is an event staff paused that is not over. A draft whose dates have passed is still `DRAFT` |
| `noEndDate`, `endsAt` | `endsAt` is null exactly when `noEndDate` is true. Closing writes `endsAt`, so `noEndDate` is then false |
| `publishedAt` | null for a draft; null again after Unpublish |
| `closedAt` | set only on an event closed by its team. `ENDED` with `closedAt` null ended by its date |
| `staffState` | `PAUSED`, `TAKEN_DOWN` or null, with `staffStateAt` and `staffReason` for the banner |
| `readOnly` | true when `state` is `ENDED`, `CANCELLED` or `TAKEN_DOWN` |
| `timezone` | the event's own IANA zone, one per event; `UTC` when none was sent |
| `description`, `coverFileId`, `coverUrl`, `venueName`, `city` | may be null. `coverUrl` is a signed link, valid 15 minutes ([[D-16 Files load from signed links that expire in 15 minutes\|D-16]]) |
| `registrations` on a card | registrations on a ticket level; null for a draft |
| `registrations` in the setup | everyone who holds a registration, exhibitors' stand teams included, so it can be higher than the card's; null for a draft |
| `capacity` | on the card only: the places of the levels on sale or sold out, added up. Null for a draft, with no level, or when one level has no limit. While Tickets is off it is the event's total capacity |

**The checklist**

| Field | Values |
|---|---|
| `key` | `DETAILS`, `TICKETS`, `REGISTRATION_FORM`, `MESSAGES`, `EXHIBITORS`, `DOOR_SCANNERS`, `LICENCE`, in this order. `DETAILS` and `LICENCE` are always there; the others only while their module is on (`DOOR_SCANNERS` with Check-in). `MESSAGES` is never sent today |
| `required` | true for `DETAILS`, `TICKETS` and `LICENCE`: Publish is refused while one of them is listed and not done. A Free RSVP event has no `TICKETS` line and needs no level |
| `ready` | every required line is done. It says nothing of the event's state: a published event can read `ready` too |
| `licence.blockedBy` | `NO_LICENCE`, `NOT_VERIFIED`, `EVENT_LIMIT`, `SUSPENDED`, `ENDED`, or null when the licence stops nothing |
| `licence.plan`, `eventsUsed`, `eventsLimit` | null until a licence is granted. `plan` is a display name (`Starter`, `Standard`, `Limits made for you`), not a code |
| `licence.verified` | true or false; null while there is nothing to verify |

**A speaker**

| Field | Values |
|---|---|
| `id` | the listing's id, not the person's; no user id is sent |
| `source` | `PIN_NAME`, `BY_HAND` |
| `status` | by Pin name: `INVITED`, `ACCEPTED`. By hand: null |
| `invitation` | by hand only; null for a speaker invited by Pin name |
| `invitation.state` | `NOT_INVITED`, `SENT`, `EXPIRED`, `CANCELLED`, `WAITING_APPROVAL`, `LINKED` |
| `invitation.usedWithEmail` | set only while `WAITING_APPROVAL` |
| `invitation.sentAgain` | true once more than one was made: "The earlier link no longer works." |
| `titleCompany`, `bio`, `photoUrl` | by hand: what the team wrote. Accepted or linked: the person's own headline, bio and photo. Invited and not accepted: null |
| `email` | by hand and not linked only; null otherwise |
| `speakerStatus` (lookup) | null when they are not a speaker of the event; `INVITED` or `ACCEPTED` when they are |

**What you send**

| Body | Rules |
|---|---|
| create | `name` (up to 120), `startsAt`, `venue` (120) and `city` (80) are required; exactly one of `endsAt` and `noEndDate: true`; `coverFileId` and `timezone` optional |
| `PATCH` | the same fields, all optional, and `description` (up to 5000). A field left out is not changed. `description: null` and `coverFileId: null` clear them. `endsAt` alone also switches no end date off |
| session | `title` (160), `day` `YYYY-MM-DD`, `from` `HH:mm` and `room` (80) required; `to` `HH:mm` and `levelIds` (up to 50, no repeats) optional |
| speaker by hand | `fullName` (120) and `email` (254) required; `titleCompany` (160), `bio` (1000) and `photoFileId` optional |
| by Pin name | `pinName` (up to 64), the whole Pin name; its case does not matter |

`startsAt` and `endsAt` are instants (ISO 8601). A field the server does not know is refused with 400. The preview's shape is the app's event page, `GET /events/:id` ([[BI-22 Events Before Backend Integration|BI-22]]).

## State to keep on the client

- Caching keys: `org:{companyId}:events:{state}`, `event:{id}:setup`, `event:{id}:checklist`, `event:{id}:sessions`, `event:{id}:speakers`, `event:{id}:speaker:{speakerId}:invitation`.
- After create, publish, unpublish, cancel or close: refetch `org:{companyId}:events:*`; the counts come with the list.
- After a save, or a change to tickets, booths or the team: refetch the checklist.
- After any speaker write: put the answer in the list and refetch the list for its `counts`.
- Do not keep `coverUrl` or `photoUrl` past 15 minutes; refetch the event or the speakers.
- An event with an end date becomes `ENDED` on the server with no write: refetch it when its end passes or on a 409.

## Errors to handle

`errorCode` is on the error body ([[BI-18 Error Contract Backend Integration|BI-18]]); a validation failure has none. The extra fields named below sit beside it on the same body.

| Status | ErrorCode | Meaning | Show |
|---|---|---|---|
| 403 | `E_ORGANIZER_01` | in the company, but not its owner or `STAFF` on its events team (list, create) | back to the workspace chooser |
| 404 | `E_BUSINESS_01` | not in the company, or no such company (list, create) | back to the workspace chooser |
| 403 | `E_EVENT_MANAGE_01` | not on the team of the event's company | back to the workspace chooser |
| 404 | `E_EVENT_01` | no such event | back to Events |
| 409 | `E_EVENT_MANAGE_02` | the event is over: ended, closed or cancelled | refetch the event, show it read-only |
| 404 | `E_EVENT_MODULE_01` | the sessions or the speakers: that module is switched off; `module` is `AGENDA` or `SPEAKERS` | refetch the modules, back to Setup |
| 409 | `E_EVENT_SETUP_03` | staff took the event down | refetch the event, show it read-only with its banner |
| 409 | `E_EVENT_SETUP_08` | staff paused the event: no publish, unpublish, cancel or close | refetch the event, hide the four actions |
| 400 | `E_EVENT_SETUP_01` | the end is not after the start | the error under Ends |
| 400 | `E_EVENT_SETUP_02` | an end date and no end date together, or neither | the error under Ends |
| 400 | `E_EVENT_SETUP_09` | a session outside the event: the day or time of a new session, or new event dates that leave a session out | the error under Day and From, or under the dates |
| 400 | `E_EVENT_SETUP_10` | not ticket levels of this event; `levelIds` names them | refetch the levels |
| 400 | `E_FILE_04` | the cover or photo is not a file you uploaded | ask for the file again |
| 400 | `E_FILE_02` | the cover or photo is not an image | "Choose an image." |
| 409 | `E_EVENT_SETUP_05` | Publish on an event already published | refetch the event |
| 409 | `E_EVENT_SETUP_04` | the checklist is not done; `missing` lists the keys (`DETAILS`, `TICKETS`) | the checklist, with those lines marked |
| 403 | `E_LICENCE_08` | no licence granted yet | refetch the checklist; the Licence line |
| 403 | `E_LICENCE_09` | the business is not verified yet | the same |
| 403 | `E_LICENCE_10` | the licence has ended | the same |
| 403 | `E_LICENCE_11` | staff suspended the licence; `reason` is what they typed | the same, with the reason |
| 409 | `E_LICENCE_05` | the event limit of the licence year is reached | the same |
| 409 | `E_EVENT_SETUP_06` | Unpublish, Cancel or Close on a draft | refetch the event |
| 409 | `E_EVENT_SETUP_07` | Unpublish with people registered; `registrations` counts them | offer Cancel event |
| 409 | `E_EVENT_SETUP_14` | Close on an event that has an end date | refetch the event |
| 409 | `E_ORDER_04` | Cancel: an order could not be refunded, so nothing was cancelled; `reason` says why | "The event wasn't cancelled. Try again." |
| 404 | `E_EVENT_SETUP_11` | no one with that Pin name: unknown, not findable or blocked, never which | "No one with that Pin name" |
| 409 | `E_EVENT_SETUP_12` | already a speaker of the event: that person, or that email | refetch the speakers |
| 404 | `E_EVENT_SETUP_15` | no such speaker of this event | refetch the speakers |
| 409 | `E_EVENT_SETUP_16` | the invitation is not in a state this applies to; `state` says where it stands | refetch the speaker |
| 400 | — | validation: a missing or too long field, a bad date, time, email, timezone or id, `limit` over 50, `to` not after `from` | the field's error |
| 401 | `E_AUTH_03`, or none | account suspended; or the access token is missing or expired | as [[Frontend Contract]]: refresh, else sign in again |
| 404 | `E_USER_01` | the signed-in account was deleted | sign out |

**By route.** Every route can answer 400 (validation), 401 and 404 `E_USER_01`. Every route under `/organizer/events/:eventId` can also answer 403 `E_EVENT_MANAGE_01` and 404 `E_EVENT_01`; "read-only" below is 409 `E_EVENT_MANAGE_02` and `E_EVENT_SETUP_03`. Every sessions and speakers route can also answer 404 `E_EVENT_MODULE_01`.

| Route | Its other codes |
|---|---|
| `GET /organizer/workspaces/:businessId/events` | `E_ORGANIZER_01`, `E_BUSINESS_01` |
| `POST /organizer/workspaces/:businessId/events` | `E_ORGANIZER_01`, `E_BUSINESS_01`, `E_EVENT_SETUP_01`, `E_EVENT_SETUP_02`, `E_FILE_04`, `E_FILE_02` |
| `GET /organizer/events/:eventId`, `…/checklist`, `…/preview`, `…/sessions`, `…/speakers` | none |
| `PATCH /organizer/events/:eventId` | read-only, `E_EVENT_SETUP_01`, `E_EVENT_SETUP_02`, `E_EVENT_SETUP_09`, `E_FILE_04`, `E_FILE_02` |
| `POST …/publish` | read-only, `E_EVENT_SETUP_08`, `E_EVENT_SETUP_05`, then `E_LICENCE_08`, `E_LICENCE_11`, `E_LICENCE_10`, `E_LICENCE_09`, `E_LICENCE_05`, then `E_EVENT_SETUP_04`; the first that applies |
| `POST …/unpublish` | read-only, `E_EVENT_SETUP_08`, `E_EVENT_SETUP_06`, `E_EVENT_SETUP_07` |
| `POST …/cancel` | read-only, `E_EVENT_SETUP_08`, `E_EVENT_SETUP_06`, `E_ORDER_04` |
| `POST …/close` | read-only, `E_EVENT_SETUP_08`, `E_EVENT_SETUP_06`, `E_EVENT_SETUP_14` |
| `POST …/sessions` | read-only, `E_EVENT_SETUP_09`, `E_EVENT_SETUP_10` |
| `GET …/speakers/lookup` | `E_EVENT_SETUP_11` |
| `POST …/speakers` | read-only, `E_EVENT_SETUP_11`, `E_EVENT_SETUP_12` |
| `POST …/speakers/by-hand` | read-only, `E_FILE_04`, `E_FILE_02`, `E_EVENT_SETUP_12` |
| `GET …/speakers/:speakerId` | `E_EVENT_SETUP_15` |
| `POST …/invitation/send-again`, `…/cancel`, `…/decline` | read-only, `E_EVENT_SETUP_15`, `E_EVENT_SETUP_16` |
| `POST …/invitation/link` | read-only, `E_EVENT_SETUP_15`, `E_EVENT_SETUP_16`, `E_EVENT_SETUP_12` |

## Rules the UI must respect

- **Always send `timezone`** with the venue, on create. The design has no field for it. Without it the event is in `UTC`, and the agenda's days and times are read in `UTC` too. Show every date of the event in its `timezone`, never the browser's.
- **No end date**: send `noEndDate: true` and leave `endsAt` out. To set an end again, send `endsAt`.
- A **paused** event can still be saved, and takes sessions and speakers. Offer no Publish, Unpublish, Cancel event or Close while `staffState` is `PAUSED`.
- `readOnly` hides every save control. The server refuses the change whatever the screen shows.
- A **cancelled** or **closed** event never comes back: offer no Publish and no reopen.
- The server lets a published event with nobody registered be cancelled too. Showing Unpublish instead is the screen's choice, from `registrations`.
- Do not work out from `eventsUsed` and `eventsLimit` whether Publish can go: read `blockedBy`. `eventsUsed` counts drafts; the limit at Publish counts only events already published. "3 of 2 events" with `blockedBy` null is possible, and Publish works.
- A session's `day`, `from` and `to` are the venue's clock. Without `to` it lasts one hour, or until the event's end if that is sooner. A session with no `levelIds` is open to no level yet, unless a level includes every session.
- Lounges are not on the agenda list.
- The ticket levels for **Who can attend** come from [[BI-32 Tickets & Registration Backend Integration|BI-32]]. A retired level is refused.
- The lookup takes the **whole** Pin name; it is not a search as you type.
- Send again and Cancel the invitation apply while the invitation is `SENT` or `EXPIRED`; Yes, link it and No, cancel the invitation only while it is `WAITING_APPROVAL`. After Cancel, Send again is refused.
- Draw a speaker from the answer as it is; never merge what was typed with a profile. The initials are the client's, from `displayName`.
- `refunds.simulated` is always true for now: no money moves until Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- Only the events list is paged (`limit` 20 by default, 50 at most, with `skip`). Do not send `limit` to the others.

## Not available yet

- **No email is sent.** A hand-added speaker's invitation is made and reads `SENT` with its `sentAt`, but nothing leaves the server, and the link and code are on no route. Nobody is emailed when an event is cancelled. Do not tell the user that an email went out → [[BD-55 Messages Backend Delivery|BD-55]], [[S-120 Event Setup & Publishing Story|S-120]] S5, S6.
- **A speaker cannot answer.** The app has no route to accept an invitation by Pin name, or to use a private invitation; nothing tells the person they were invited. So `ACCEPTED`, `WAITING_APPROVAL` and `LINKED` are never reached today, and `link` and `decline` always answer `E_EVENT_SETUP_16` → S5.
- **Speakers are not on the event page.** The speakers of S5 are read only by these Dashboard routes. `GET /events/:id` and the preview show only the names written on sessions → S5.
- **A session's speaker and a speaker's talk title**: `speakers` on a session is returned, but no Dashboard route sets it, and a speaker has no talk title → S4, S5.
- Editing or removing a session or a speaker, and deleting a draft: no route.
- **An open event's live figures** (in the event now, joined since opening, how many left): no route. For the close confirm use `registrations`, everyone who holds a registration → S16.
- The checklist's Messages line: none is sent until Messages is built → S6.

## Checklist

- [ ] The chips read `counts`, the cards read `state`; `registrations` null reads "Not open yet" on a draft.
- [ ] Create and Save send `timezone`, and exactly one of `endsAt` and `noEndDate: true`.
- [ ] The paused and taken-down banners show on every screen of the event, from `staffState`, `staffStateAt` and `staffReason`.
- [ ] `readOnly` hides every save control; `PAUSED` hides only Publish, Unpublish, Cancel event and Close.
- [ ] Publish follows `ready`; each licence refusal brings the user back to the Licence line.
- [ ] Unpublish or Cancel event follows `registrations`, and `E_EVENT_SETUP_07` switches to Cancel event.
- [ ] Cancel shows `refunds`; no text says that an email was sent.
- [ ] Close shows only with `noEndDate`, says it cannot be undone, and shows the Closed state from the answer.
- [ ] Every error above maps to its screen.

## Log

- 2026-12-28 · flagged [[S-120 Event Setup & Publishing Story]]: S1-S8 and S16 are on main. The code chose what the story leaves open: Details, Tickets and Licence block Publish; drafts count on the Licence line but not in the limit at Publish; each event stores a timezone the design has no field for. A session takes no speaker, though the flag of 2026-12-22 said it would. For /pm
