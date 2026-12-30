---
id: BD-46
type: backend-delivery
module: dashboard
feature: event-setup
status: done
scope: feature
deployedTo: []
screens: []
depends: ["FR-46 Event Setup & Publishing Frontend Requirements"]
affects: ["backend-integration"]
related: ["BD-45 Organizer Account & Team Backend Delivery", "S-120 Event Setup & Publishing Story", "FR-46 Event Setup & Publishing Frontend Requirements", "F-22 Events Before", "BD-22 Events Before Backend Delivery", "BD-44 Organizers & Events Oversight Backend Delivery", "BI-31 Event Setup & Publishing Backend Integration", "BD-52 Licences Backend Delivery", "BD-53 Event Settings & Templates Backend Delivery", "BD-55 Messages Backend Delivery", "D-68 An event may have no end date", "D-70 Speakers without a Pin get a private invitation", "D-78 Licences in the first release"]
pending: ["[[BD-55 Messages Backend Delivery]]: S5, S6 email the private invitation's link and code, and tell everyone registered that an event was cancelled", "[[FR-46 Event Setup & Publishing Frontend Requirements]]: S5 a speaker accepts by Pin name or uses the private invitation, in the app", "[[FR-46 Event Setup & Publishing Frontend Requirements]]: S4, S5 the speakers on the event page and the preview, a session's speaker, a speaker's talk title", "[[FR-46 Event Setup & Publishing Frontend Requirements]]: S16 the live figures of an event with no end date, and the people still in it for the close confirm"]
created: 2026-12-04
updated: 2026-12-30
tags: [backend-delivery, backend-delivery/done, module/dashboard, layer/backend]
---

# ✅ Event Setup & Publishing · Backend Delivery

> ⚠ Affected by [[QB-29 Event Setup & Publishing QA Backend]] (2026-12-30): QA on main dd01990, failing: S5 the invitation email, accepting, using an invitation and the event's speakers (B27, B28, B29, B39), S6 the cancellation email (B45), S16 the live figures (B49). B-38 fixed (e864d89). For /backend

**Feature:** [[F-46 Event Setup & Publishing]] · **Status:** Done · **Integration guide:** [[BI-31 Event Setup & Publishing Backend Integration]] · **Requirements:** [[FR-46 Event Setup & Publishing Frontend Requirements]] · **QA:** [[QB-29 Event Setup & Publishing QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-04, when [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] was approved. It stands on the workspaces and team roles of [[BD-45 Organizer Account & Team Backend Delivery|BD-45]] and the licence of [[BD-52 Licences Backend Delivery|BD-52]].

[[S-120 Event Setup & Publishing Story|S-120]] S1–S8 and S16 is on the backend's `main` (`929242b`, pushed 2026-12-28; the checklist follows the modules since `997fe14`), but for the gaps listed below.

## Endpoints, tables and code

All under `/api/v1`, bearer auth. Every route is for the **owner** of the company and the **`STAFF`** of its events team; a door scanner is refused. The routes that name the company answer 403 `E_ORGANIZER_01` to another member of it and 404 `E_BUSINESS_01` to anyone outside it. The routes that name the event answer 403 `E_EVENT_MANAGE_01` to anyone not on its team and 404 `E_EVENT_01` for no such event.

"Read-only" is 409 `E_EVENT_MANAGE_02` (ended, closed or cancelled) and 409 `E_EVENT_SETUP_03` (taken down by staff). "Paused" is 409 `E_EVENT_SETUP_08`.

| Method · path | What | Refusals of its own | Story part |
|---|---|---|---|
| `GET /organizer/workspaces/:businessId/events` | the company's events, by start date, newest first, with `counts` per state; `state`, `limit` (20, at most 50), `skip` | — | [[S-120 Event Setup & Publishing Story\|S-120]] S1 |
| `POST /organizer/workspaces/:businessId/events` | a draft of the company: name, start, an end or `noEndDate`, venue, city, cover, timezone; answers the event | 400 `E_EVENT_SETUP_01`, `E_EVENT_SETUP_02`, `E_FILE_04`, `E_FILE_02` | S2 |
| `GET /organizer/events/:eventId` | one event for its setup, with its state, staff state and reason, `readOnly` and `registrations` | — | S3, S7, S8 |
| `PATCH /organizer/events/:eventId` | saves any part of the details, dates, venue and cover; answers the event | read-only; 400 `E_EVENT_SETUP_01`, `E_EVENT_SETUP_02`, `E_EVENT_SETUP_09`, `E_FILE_04`, `E_FILE_02` | S3 |
| `GET /organizer/events/:eventId/sessions` | the agenda by day and time, lounges left out. Unpaged | — | S4 |
| `POST /organizer/events/:eventId/sessions` | adds a session: title, day, from, room, `levelIds`, optional `to` | read-only; 400 `E_EVENT_SETUP_09`, `E_EVENT_SETUP_10` (`levelIds`) | S4 |
| `GET /organizer/events/:eventId/speakers` | the speakers in the order added, with `counts`. Unpaged | — | S5 |
| `GET /organizer/events/:eventId/speakers/lookup` | the person a whole Pin name finds: name and Pin name only | 404 `E_EVENT_SETUP_11` | S5 |
| `POST /organizer/events/:eventId/speakers` | invites by `pinName`; listed `INVITED` | read-only; 404 `E_EVENT_SETUP_11`; 409 `E_EVENT_SETUP_12` | S5 |
| `POST /organizer/events/:eventId/speakers/by-hand` | adds a speaker by hand and makes their private invitation | read-only; 400 `E_FILE_04`, `E_FILE_02`; 409 `E_EVENT_SETUP_12` | S5 |
| `GET /organizer/events/:eventId/speakers/:speakerId` | one speaker, with their invitation | 404 `E_EVENT_SETUP_15` | S5 |
| `POST /organizer/events/:eventId/speakers/:speakerId/invitation/send-again` | a new link and code for 30 days; the earlier ones stop working | read-only; 404 `E_EVENT_SETUP_15`; 409 `E_EVENT_SETUP_16` (`state`) | S5 |
| `POST /organizer/events/:eventId/speakers/:speakerId/invitation/cancel` | the link and code stop working; the speaker stays listed | the same | S5 |
| `POST /organizer/events/:eventId/speakers/:speakerId/invitation/link` | "Yes, link it", for an invitation used with another email | the same; 409 `E_EVENT_SETUP_12` | S5 |
| `POST /organizer/events/:eventId/speakers/:speakerId/invitation/decline` | "No, cancel the invitation" | the same as send-again | S5 |
| `GET /organizer/events/:eventId/checklist` | *Ready to publish*: a line for each module that is on, `ready`, and the licence's figures with `blockedBy` | — | S6 |
| `POST /organizer/events/:eventId/publish` | puts a draft on the app's Events tab | read-only; paused; 409 `E_EVENT_SETUP_05`, `E_EVENT_SETUP_04` (`missing`), `E_LICENCE_05`; 403 `E_LICENCE_08`, `E_LICENCE_09`, `E_LICENCE_10`, `E_LICENCE_11` (`reason`) | S6, S7 |
| `POST /organizer/events/:eventId/unpublish` | makes a published event a draft again, only with nobody registered | read-only; paused; 409 `E_EVENT_SETUP_06`, `E_EVENT_SETUP_07` (`registrations`) | S6, S7 |
| `POST /organizer/events/:eventId/cancel` | cancels a published event for good and refunds every paid order; answers `{ event, refunds }` | read-only; paused; 409 `E_EVENT_SETUP_06`, `E_ORDER_04` (`reason`) | S6, S7 |
| `POST /organizer/events/:eventId/close` | ends an event that has no end date; answers the event | read-only; paused; 409 `E_EVENT_SETUP_06`, `E_EVENT_SETUP_14` | S16 |
| `GET /organizer/events/:eventId/preview` | the event page as `GET /events/:id` answers it, a draft included | — | S6 |

**Error codes added:** `E_ORGANIZER_01` (403), `E_EVENT_SETUP_01` to `E_EVENT_SETUP_12` and `E_EVENT_SETUP_14` to `E_EVENT_SETUP_16`. `E_EVENT_SETUP_13` was retired before it shipped: each licence refusal has its own `E_LICENCE_…` code.

**Tables / models:** migration `20261222140000_event_setup`: `events.ends_at` may be null (no end date); `events.published_at`, `closed_at`, `cancelled_at`; the tables `event_speakers` (by Pin name or by hand; one per event and person, one per event and email whatever its case) and `event_speaker_invitations` (the email, the SHA-256 of the link's token and of the code, sent, expires, cancelled, used; at most one open per speaker); the enums `EVENT_SPEAKER_STATUS` and `EVENT_SPEAKER_SOURCE`. `events.business_id` is [[BD-45 Organizer Account & Team Backend Delivery|BD-45]]'s, the staff state [[BD-44 Organizers & Events Oversight Backend Delivery|BD-44]]'s. A session is a `MiniEvent`; who may attend is `PackageEntitlement`.

**Code:** `src/modules/event-setup/` in the backend repository (`organizer-event.controller.ts`, `organizer-event-programme.controller.ts`, `event-setup.service.ts`, `event-publish.service.ts`, `event-publish.gate.ts`, `event-agenda.service.ts`, `event-speaker.service.ts`, `event-setup.state.ts`, `event-setup.ports.ts`). The app's own event routes stay in `src/modules/event/` ([[BD-22 Events Before Backend Delivery|BD-22]]).

## How it works

**Whose event.** The event belongs to the company (`events.business_id`, written on create), not to the person who made it. A draft can be made and worked on whatever the licence's state ([[D-78 Licences in the first release]]).

**State.** It is read, not stored twice: taken down, then cancelled, then ended, then paused, then draft or published. A published event whose end has passed is ended with no write. An event with no end date is never ended by the clock ([[D-68 An event may have no end date]]). A draft whose dates passed stays a draft. Paused events can still be edited.

**Dates.** Exactly one of an end date and no end date. New dates must keep every session inside. When the end changes, the attendees' Event Rings get the new end. Each event has its own timezone, `UTC` when none is sent; the agenda's days and times are read in it.

**The checklist** has a line for each module that is on ([[BD-53 Event Settings & Templates Backend Delivery|BD-53]]); Details and Licence are always there. Details, Tickets and Licence must be done to publish, so a Free RSVP event, whose Tickets is off, is published with no level. Details wants a name, a venue, a city and an end that has not passed; Tickets wants one level on sale or sold out. Registration form is always done; Exhibitors and Door scanners are for information; Messages has no line until it is built. The story does not say which lines block; this is the code's choice.

**The licence at Publish.** The first that applies refuses: no licence, suspended, ended, business not verified, event limit reached. The limit compares the events already published in the licence year, cancelled ones included. The Licence line's "2 of 3 events" counts drafts too, as the licence screen does, so the two numbers can differ. The licence is locked during the publish: two events cannot both take the last place.

**Unpublish, Cancel, Close.** Each locks the event, so nobody registers meanwhile.

- Unpublish counts everyone who holds a registration, exhibitors' stand teams included, and refuses above 0.
- Cancel, all or nothing: the event is cancelled, its report is kept as it stands, every paid order is refunded in full whatever the date, and the Event Rings end. A refund also cancels the registrations it paid for; free registrations stay as they are. Refunds are simulated until Stripe is connected. Cancel does not ask that someone be registered.
- Close writes the end now, ends the Event Rings, and keeps the final report. It refunds nothing and cannot be undone.

**Speakers.** By Pin name, the lookup follows the find-me rules of the access engine, with one answer for unknown, hidden and blocked. By hand, the email is for the team only, and the private invitation lasts 30 days ([[D-70 Speakers without a Pin get a private invitation]]). Until someone invited by Pin name accepts, the team reads only their name and Pin name. Accepted or linked, the person's own profile replaces what was typed. A speaker whose account is gone, or with a block between them and the caller, is not listed.

### What exists

- Everything in the table above, on `main`.
- What is saved here is what the app's `GET /events` and `GET /events/:id` show once the event is published, speakers left out (see *Gaps*). A paused, cancelled or taken-down event leaves the app.

### Gaps

What [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] and [[S-120 Event Setup & Publishing Story|S-120]] ask and the code does not do:

- S5, S6 · **no email is sent**: no email service exists. A private invitation is made and reads sent, but its link and code reach nobody; nobody is told that an event was cancelled ([[BD-55 Messages Backend Delivery|BD-55]]).
- S5 · **a speaker cannot answer**: no route accepts an invitation by Pin name or uses a private one, and the person is not told in the app. Accepted, waiting for approval and linked are never reached, so `link` and `decline` always refuse today.
- S5 · **speakers are not on the event**: `GET /events/:id` and the preview do not read `event_speakers`, so a speaker added by hand is listed for the team only.
- S4, S5 · **a session's speaker and a speaker's talk title**: a session returns `speakers`, but no route of the Dashboard sets them, and `event_speakers` has no talk title to keep once linked.
- S6 · the checklist has no Messages line, and so no count of reminders, until Messages is built ([[BD-55 Messages Backend Delivery|BD-55]]).
- S16 · **an open event's live figures**: in the event now, joined since opening and how many left are not served. Leaving an event is not built. The number for the close confirm is `registrations`, everyone who holds one.

## Log

- 2026-12-04 · `in-progress`: [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] approved by khaled; gaps listed against S-120 · `/backend`
- 2026-12-22 · [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] approved again by khaled, on the licence model; still nothing on `main`. New since the first build: no end date, speakers by hand with a private invitation, the Licence line and its refusals at Publish, Cancel event, Close event, the open event's figures. The first build, stopped on 2026-12-05 and never committed, is taken up again on `BD-46/event-setup/organizer-event-setup` · `/backend`
- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: S4 and S5: the agenda shows a session's speaker and a linked speaker keeps their talk title, but no screen sets either; the backend will take optional speakers on a session, its title being the talk title, unless the story says otherwise. For /pm
- 2026-12-28 · merged to the backend's `main` (`929242b`, pushed) · S-120 S1–S8 and S16, the gaps above left out · BI-31 written · `/backend`
- 2026-12-28 · merged to the backend's `main` (`997fe14`, with [[BD-53 Event Settings & Templates Backend Delivery|BD-53]]) · S6 the checklist follows the modules that are on; the agenda and the speakers answer 404 `E_EVENT_MODULE_01` while their module is off, as they are on a new event. Written up 2026-12-30 · `/backend`
- 2026-12-30 · flagged [[S-120 Event Setup & Publishing Story]]: S6 the publish checklist lists only the modules that are on (main ca2d955): a Free RSVP event is published with no ticket level, and there is no Messages line until Messages is built. For /pm
