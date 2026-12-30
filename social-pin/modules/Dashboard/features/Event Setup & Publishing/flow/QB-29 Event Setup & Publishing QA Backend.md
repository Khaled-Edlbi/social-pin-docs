---
id: QB-29
type: qa-backend
module: dashboard
feature: event-setup
status: failing
scope: feature
screens: []
depends: ["BD-46 Event Setup & Publishing Backend Delivery", "BI-31 Event Setup & Publishing Backend Integration", "S-120 Event Setup & Publishing Story"]
affects: ["S-120 Event Setup & Publishing Story"]
related: ["FR-46 Event Setup & Publishing Frontend Requirements", "D-67 One standard event, templates later", "D-68 An event may have no end date", "D-70 Speakers without a Pin get a private invitation", "D-71 Event messages go by email only", "D-78 Licences in the first release", "GET /organizer/workspaces/:businessId/events", "POST /organizer/workspaces/:businessId/events", "GET /organizer/events/:eventId", "PATCH /organizer/events/:eventId", "GET /organizer/events/:eventId/sessions", "POST /organizer/events/:eventId/sessions", "GET /organizer/events/:eventId/speakers", "GET /organizer/events/:eventId/speakers/lookup", "POST /organizer/events/:eventId/speakers", "POST /organizer/events/:eventId/speakers/by-hand", "GET /organizer/events/:eventId/speakers/:speakerId", "POST /organizer/events/:eventId/speakers/:speakerId/invitation/send-again", "POST /organizer/events/:eventId/speakers/:speakerId/invitation/cancel", "POST /organizer/events/:eventId/speakers/:speakerId/invitation/link", "POST /organizer/events/:eventId/speakers/:speakerId/invitation/decline", "GET /organizer/events/:eventId/checklist", "POST /organizer/events/:eventId/publish", "POST /organizer/events/:eventId/unpublish", "POST /organizer/events/:eventId/cancel", "POST /organizer/events/:eventId/close", "GET /organizer/events/:eventId/preview", "E_ORGANIZER_01", "E_BUSINESS_01", "E_EVENT_01", "E_FILE_02", "E_FILE_04", "E_LICENCE_05", "E_LICENCE_08", "E_LICENCE_09", "E_LICENCE_10", "E_LICENCE_11"]
pending: []
unmet: ["[[BD-46 Event Setup & Publishing Backend Delivery]]: S5 · a speaker added by hand is emailed a private invitation; nothing is emailed (B27)", "[[BD-46 Event Setup & Publishing Backend Delivery]]: S5 · a speaker invited by Pin name accepts in the app; no route shows or accepts it (B28)", "[[BD-46 Event Setup & Publishing Backend Delivery]]: S5 · a private invitation is used once and links the speaker; no route uses it (B29)", "[[BD-46 Event Setup & Publishing Backend Delivery]]: S5 · a speaker shows on the event before accepting; the event carries no speakers (B39)", "[[BD-46 Event Setup & Publishing Backend Delivery]]: S6 · everyone registered is emailed when the event is cancelled; nobody is (B45)", "[[BD-46 Event Setup & Publishing Backend Delivery]]: S16 · the live figures of an event with no end date; no route gives them (B49)"]
created: 2026-12-30
updated: 2026-12-30
tags: [qa-backend, qa-backend/failing, module/dashboard, layer/qa]
---

# 🧪 Event Setup & Publishing · QA Backend

**Feature:** [[F-46 Event Setup & Publishing]] · **Verifies:** [[BD-46 Event Setup & Publishing Backend Delivery]] against [[S-120 Event Setup & Publishing Story]] and [[FR-46 Event Setup & Publishing Frontend Requirements]], with the shapes and codes of [[BI-31 Event Setup & Publishing Backend Integration]] · **Verdict:** Failing on backend `main` `dd01990` (2026-12-30): 6 story parts unmet; the one bug, B-38, is fixed and B42 passes on `068654e`

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against [[BI-31 Event Setup & Publishing Backend Integration]] and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** [[S-120 Event Setup & Publishing Story|S-120]] S1 to S8 and S16: the events list, creating, details and dates, the agenda, speakers, the checklist, publish, unpublish and cancel, the staff states, an ended event, and closing an event with no end date.

**Recorded only**, because the story is unclear or a question to the PM is open:

- **B18**, a session's speaker and a speaker's talk title (S4, S5): the story shows both, no screen sets either. The question is flagged on S-120.
- **B34**, a draft at the event limit (S2): S-120 always allows it, [[S-129 Licences Story|S-129]] S3 refuses it.
- **B44**, cancelling with nobody registered, or once the event has started (S6): the story offers Cancel only once someone has registered. The question is flagged on [[S-121 Tickets & Registration Story|S-121]].

**Not covered here:**

- **S9 to S15:** later.
- **The checklist's Messages line** (S6): Messages stays listed as not offered, by the user's decision, so it has no line.
- **The words on the screens**, the empty states and the banners' copy: QA Frontend.
- **The staff side of pause and take down** (S7): [[F-44 Organizers & Events Oversight]]. The staff state is written in the database here.
- **The reports** of a cancelled, ended or closed event (S6, S8, S16): [[F-51 Event Analytics & Reports]].
- **Keep, merge or let go** of an Event Ring after a close (S16): [[F-25 Post-Event]].

## How to run

- **The build:** the commit alone, installed from the lockfile, type check and unit tests first, then the built API on a free local port. Routes under `/api/v1`.
- **The database:** a fresh local PostgreSQL with PostGIS, every migration applied, dropped after the run.
- **People:** SA a super admin. Company K, active: owner O, ST staff of the events team, DS a door scanner, M a member outside the events team. X a stranger. A, B and C people of the app, with verified emails. N a person who can be found by Pin name; H one who cannot be found; J one who has blocked O. Company L with its owner OL.
- **K's licence** starts at none; B32 walks it through each state. From B35 on it is active, verified, with a limit of 20 events. **L's licence** is a `STARTER` (2 events), verified.
- **Events of K:** E1 with an end date, three days long, timezone `Asia/Beirut`. E2 with no end date. E3 to E6 are made when a row needs them. Unless a row says otherwise they stay Free RSVP, so they need no level.
- **Switched on for E1** with the routes of [[BI-35 Event Settings & Templates Backend Integration|BI-35]] after B14: access `PAID_TICKETS`, then the modules `AGENDA` and `SPEAKERS`. Its levels are Delegate and VIP (paid) and Community (free), made with [[BI-32 Tickets & Registration Backend Integration|BI-32]].
- **Files:** an image of O's, a PDF of O's, an image of X's.
- **Written in the database,** where no route does it: dates in the past, an invitation's expiry, an invitation used with another email, the staff state and its reason.
- Rows run in order; later rows build on earlier ones.

## Expected behaviour

### The list and creating (S1, S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | K has no event and never asked for a licence | O and ST `GET /organizer/workspaces/K/events` | 200 each, `data` empty, `counts.all` 0 | ✅ |
| B2 | — | signed out, DS, M and X list, then create; O lists an unknown company | 401; DS and M 403 `E_ORGANIZER_01`; X 404 `E_BUSINESS_01`, the same as the unknown company | ✅ |
| B3 | — | O creates with no name, a name over 120, no venue, no city, an unknown timezone, an unknown field | 400 each, no `errorCode`; nothing is written | ✅ |
| B4 | — | O creates with the end before the start; with `endsAt` and `noEndDate: true`; with neither | 400 `E_EVENT_SETUP_01`; 400 `E_EVENT_SETUP_02` twice | ✅ |
| B5 | — | O creates with X's image as the cover, then with O's PDF | 400 `E_FILE_04`; 400 `E_FILE_02` | ✅ |
| B6 | K has no licence | ST creates E1 with a cover and a timezone; O creates E2 with `noEndDate: true` and no timezone | 201 each, `state` `DRAFT`, `businessId` K, `registrations` and `publishedAt` null. E1 has a `coverUrl`; E2 has `endsAt` null and `timezone` `UTC` | ✅ |
| B7 | B6; ST is put back in the database, since K has no licence before B32 and adding is 409 `E_BUSINESS_10` until then | O takes ST off the team, then O and ST read E1 | O 200, ST 403 `E_EVENT_MANAGE_01`: the event is the company's, not its maker's | ✅ |
| B8 | B6 | O lists, lists with `state=DRAFT`, lists with `limit=51` | the two drafts, newest start first, `registrations` and `capacity` null, `counts.draft` 2; the same two; 400 | ✅ |

### Details, dates and venue (S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B9 | E1 | signed out, DS, M and X read it, save it, read its checklist and publish it; O reads an unknown event | 401; 403 `E_EVENT_MANAGE_01` for the three, on each; 404 `E_EVENT_01` | ✅ |
| B10 | E1 | ST `PATCH` with a description, a new venue and a new city; then `description: null` | 200 with the three changed and nothing else; then `description` null | ✅ |
| B11 | E1 | O `PATCH { noEndDate: true }`, then `{ endsAt }` | `endsAt` null and `noEndDate` true; then the new end and `noEndDate` false | ✅ |
| B12 | E1 | O `PATCH` with an end before the start; an end and `noEndDate: true`; X's image as the cover | 400 `E_EVENT_SETUP_01`; 400 `E_EVENT_SETUP_02`; 400 `E_FILE_04`; E1 unchanged | ✅ |
| B13 | E1 a draft | A `GET /events`, `GET /events/E1`, `POST /events/E1/registrations` | not listed; 404 `E_EVENT_01`; 404 `E_EVENT_01`: only the team sees a draft, and it takes no registration | ✅ |

### Agenda (S4)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B14 | E1, its modules as created | O reads the sessions and the speakers | 404 `E_EVENT_MODULE_01` each, `module` `AGENDA` then `SPEAKERS` | ✅ |
| B15 | the modules on, the three levels made | ST adds a session on day 1, 09:00 to 10:00, Main hall, for Delegate and VIP; O adds an earlier one with no `to` and no `levelIds` | 201 each. The first: `levels` the two, `startsAt` read in the event's timezone. The second: one hour long, `levels` empty. The list gives them by day and time | ✅ |
| B16 | — | O adds a session on a day outside the event; after the event's end; with a level of another event; with no title; with `to` before `from` | 400 `E_EVENT_SETUP_09` twice; 400 `E_EVENT_SETUP_10` with that id in `levelIds`; 400 with no code twice | ✅ |
| B17 | B15 | O moves E1's start to the day after the sessions | 400 `E_EVENT_SETUP_09`; the dates are unchanged | ✅ |
| B18 | B15 | O reads the sessions and the speakers' shape, looking for a session's speaker and a talk title | recorded only: which fields exist, and whether any route sets them (see *Scope*) | recorded: a session's `speakers` is always empty, there is no talk title, no route sets either |

### Speakers (S5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B19 | — | O looks up N's Pin name in another letter case; then half of it, H, J, and a Pin name nobody has | 200 with `pinName`, `displayName` and `speakerStatus` null, nothing else; then 404 `E_EVENT_SETUP_11` four times, with the same body | ✅ |
| B20 | — | O and ST invite N by `pinName` at the same moment | one 201, `source` `PIN_NAME`, `status` `INVITED`, with `titleCompany`, `bio`, `photoUrl` and `email` null; the other 409 `E_EVENT_SETUP_12`; N is listed once | ✅ |
| B21 | — | O adds by hand with no name; no email; a bad email; X's image as the photo; O's PDF as the photo | 400 with no code three times; 400 `E_FILE_04`; 400 `E_FILE_02` | ✅ |
| B22 | — | ST adds Rana by hand with a title, a bio and a photo; O adds her email again in capitals | 201, `source` `BY_HAND`, what was written, `invitation.state` `SENT`, `expiresAt` 30 days after `sentAt`; 409 `E_EVENT_SETUP_12`. `counts` reads `waiting` 1, `addedByHand` 1 | ✅ |
| B23 | B22 | O sends the invitation again | 201, `SENT`, `sentAgain` true, a new `sentAt`, `expiresAt` 30 days after it | ✅ |
| B24 | B22, its expiry moved to the past | O reads Rana, then sends again | `EXPIRED`, still listed with what was written; then `SENT` | ✅ |
| B25 | a second speaker by hand, `SENT` | O links and declines; cancels; cancels again; sends again | 409 `E_EVENT_SETUP_16` twice; 201 `CANCELLED`, still listed; 409 `E_EVENT_SETUP_16` twice, with `state` | ✅ |
| B26 | — | O reads an unknown speaker, and a speaker of E1 through E2 with its Speakers module on | 404 `E_EVENT_SETUP_15` each | ✅ |
| B27 | B22 | look for the invitation at Rana's email address | an email with a link and a code (S5, "We email them a private invitation") | ❌ not built: nothing is emailed |
| B28 | B20 | N looks for the invitation in the app and accepts it | N finds it and accepts; O then reads `status` `ACCEPTED`, with N's own headline, bio and photo (S5) | ❌ not built: no route shows or accepts it |
| B29 | B22 | a person whose verified email is Rana's uses the invitation, then uses it a second time | the first links at once, `invitation.state` `LINKED`, their own profile in place of what was written; the second is refused: one use (S5) | ❌ not built: no route uses an invitation |
| B30 | two speakers by hand, each invitation written in the database as used by A with another email | O reads both, links the first, declines the second | `WAITING_APPROVAL` with `usedWithEmail`. The first: `linked` true, `LINKED`, A's own profile, `email` null. The second: `CANCELLED`, still listed with what was written | ✅ |

### Checklist and publish (S6)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B31 | E1; K has no licence | O reads the checklist, switches `EXHIBITORS` on, reads it again | lines `DETAILS`, `TICKETS` ("3 levels, 1 free"), `REGISTRATION_FORM`, `DOOR_SCANNERS` and `LICENCE`; `ready` false, `licence.blockedBy` `NO_LICENCE`, `plan` null. Then an `EXHIBITORS` line too, not `required`: a module that is off has no line | ✅ |
| B32 | K in turn: no licence; granted, not verified; suspended with a reason; its end date past | O publishes E1 and reads the checklist; O creates a draft | 403 `E_LICENCE_08`; `E_LICENCE_09`; `E_LICENCE_11` with `reason`; `E_LICENCE_10`; `blockedBy` says the same each time. The draft is 201 in all four | ✅ |
| B33 | L with one event published and two complete drafts | OL publishes both drafts at the same moment | one 201, one 409 `E_LICENCE_05`; the refused one's checklist reads `blockedBy` `EVENT_LIMIT` | ✅ |
| B34 | B33 | OL creates another draft | recorded only: the status it answers (see *Scope*) | recorded: 201 `DRAFT` |
| B35 | K active and verified; E3 with paid tickets and no level; E4 whose end has passed while a draft | O publishes each | 409 `E_EVENT_SETUP_04`, `missing` `TICKETS`; the same with `DETAILS`; both stay drafts | ✅ |
| B36 | E1 a draft | O and ST `GET …/preview`; DS and A the same | 200 with the shape of `GET /events/:id`; 403 `E_EVENT_MANAGE_01` | ✅ |
| B37 | E1 `ready` | O and ST publish it at the same moment; O publishes E2, which has no level | one 201, `PUBLISHED` with `publishedAt`; the other 409 `E_EVENT_SETUP_05`. E2 is 201 | ✅ |
| B38 | B37 | A `GET /events` and `GET /events/E1`; ST renames E1; A reads again | listed, with the name, dates, venue, city, cover and description saved, and the sessions with their `passLevels`; the new name at once | ✅ |
| B39 | B37, B22 | A `GET /events/E1`, looking for Rana | Rana is on the event with what the organizer wrote, before she accepts (S5) | ❌ not built: the event carries no speakers |

### Unpublish and cancel (S6)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B40 | E1 published, nobody registered | O unpublishes it; A reads it; O unpublishes, cancels and closes the draft | 201, `DRAFT`, `publishedAt` null; 404 `E_EVENT_01`; 409 `E_EVENT_SETUP_06` three times | ✅ |
| B41 | E1 published again; A registers on Community, B buys a Delegate ticket | O reads E1, then unpublishes it | `registrations` 2; 409 `E_EVENT_SETUP_07` with `registrations` 2; still published | ✅ |
| B42 | E5 published, nobody registered | O unpublishes and C registers at the same moment | either the draft and 404 `E_EVENT_01` for C, or C's 201 and 409 `E_EVENT_SETUP_07`; never a draft with someone registered | ✅ on `068654e` (failed on `dd01990`: [[B-38 Someone can register while the event is being closed\|B-38]], fixed) |
| B43 | B41 | ST cancels E1; then O cancels, publishes and saves it; B reads the order | 201, `event.state` `CANCELLED`, `readOnly` true, `refunds.ordersRefunded` 1 with the full amount and `simulated` true; 409 `E_EVENT_MANAGE_02` three times; the order is `REFUNDED`. E1 is off `GET /events` | ✅ |
| B44 | one event published with nobody registered; one with a registration whose start has passed | O cancels each | recorded only: what each answers (see *Scope*) | recorded: 201 `CANCELLED` each, no order refunded |
| B45 | B43 | look for a message at A's and B's email addresses | an email to each saying the event is cancelled (S6, "everyone registered is emailed that it is cancelled") | ❌ not built: nobody is emailed or told |

### Staff states and an ended event (S7, S8)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B46 | E5 published with C registered (done again if B42 left it a draft), `AGENDA` on, then paused in the database with a reason | O reads it, saves a description, adds a session; publishes, unpublishes, cancels and closes it; C `GET /events/E5` | `PAUSED`, `staffStateAt`, `staffReason`, `readOnly` false, `registrations` 1; 200; 201; 409 `E_EVENT_SETUP_08` four times; 404 `E_EVENT_01`. With the pause cleared, C reads it again | ✅ |
| B47 | E5 taken down in the database with a reason | O reads it; saves, adds a session, publishes and cancels it | `TAKEN_DOWN`, `staffReason`, `readOnly` true; 409 `E_EVENT_SETUP_03` four times | ✅ |
| B48 | E6 published, its end moved to the past, `AGENDA` on | O reads it and its sessions; saves, adds a session, publishes and unpublishes it; lists K's events by each state | `ENDED`, `isEnded` and `readOnly` true, `closedAt` null, both readable; 409 `E_EVENT_MANAGE_02` four times; the `meta.total` of each state equals its number in `counts` (S1) | ✅ |

### An event with no end date (S16)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B49 | E2 published, its start a month ago, A and B registered | O looks for how many are in it now, how many joined since opening and how many left | a route gives the three figures, counts only (S16, "In the event now", "Joined since opening") | ❌ not built: only `registrations` and the analytics' `registered`, `checkedIn` |
| B50 | E2 as in B49, A's pass works; another event published with an end date | O closes the other event and reads E2; O and ST close E2 at the same moment; A opens the pass; C registers; O saves `noEndDate: true` and publishes | 409 `E_EVENT_SETUP_14`; `PUBLISHED`, `noEndDate` true. One 201, `ENDED` with `closedAt` and `endsAt`, `noEndDate` false; the other 409 `E_EVENT_MANAGE_02`. The pass is 404 `E_RING_ACCESS_02`, C 404 `E_EVENT_01`, both changes 409 `E_EVENT_MANAGE_02`: it can't be reopened | ✅ |

## State diagram

```mermaid
stateDiagram-v2
  [*] --> DRAFT: create
  DRAFT --> PUBLISHED: publish, checklist and licence ready
  PUBLISHED --> DRAFT: unpublish, nobody registered
  PUBLISHED --> CANCELLED: cancel, orders refunded
  PUBLISHED --> ENDED: end date passed
  PUBLISHED --> ENDED: close, no end date only
  PUBLISHED --> PAUSED: staff pause
  PAUSED --> PUBLISHED: staff resume
  PUBLISHED --> TAKEN_DOWN: staff take down
  PAUSED --> TAKEN_DOWN: staff take down
  CANCELLED --> [*]
  ENDED --> [*]
  TAKEN_DOWN --> [*]
```

A private invitation: `SENT` → `EXPIRED` after 30 days, `CANCELLED`, `LINKED` with the same email, or `WAITING_APPROVAL` with another; from there `LINKED` or `CANCELLED`.

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| not of the company, or no such company (list, create) | 404 | `E_BUSINESS_01` | each other |
| of the company, not owner or `STAFF` (list, create) | 403 | `E_ORGANIZER_01` | each other |
| not on the event's team, a door scanner too | 403 | `E_EVENT_MANAGE_01` | each other |
| no such event; for the app, a draft or paused one too | 404 | `E_EVENT_01` | each other |
| the event is ended, closed or cancelled · taken down · paused | 409 | `E_EVENT_MANAGE_02` · `E_EVENT_SETUP_03` · `E_EVENT_SETUP_08` | — |
| the agenda or the speakers are switched off | 404 | `E_EVENT_MODULE_01` | — |
| the end not after the start · end and no end date · session outside the event | 400 | `E_EVENT_SETUP_01` · `_02` · `_09` | — |
| not a level of this event | 400 | `E_EVENT_SETUP_10` | — |
| a file not uploaded by the caller · not an image | 400 | `E_FILE_04` · `E_FILE_02` | — |
| Pin name unknown, not findable, or blocked | 404 | `E_EVENT_SETUP_11` | each other |
| already a speaker · no such speaker · invitation in another state | 409 · 404 · 409 | `E_EVENT_SETUP_12` · `_15` · `_16` | — |
| publish: checklist not done · already published | 409 | `E_EVENT_SETUP_04` · `_05` | — |
| publish: no licence · not verified · ended · suspended | 403 | `E_LICENCE_08` · `_09` · `_10` · `_11` | — |
| publish at the event limit | 409 | `E_LICENCE_05` | — |
| unpublish, cancel or close a draft | 409 | `E_EVENT_SETUP_06` | — |
| unpublish with people registered | 409 | `E_EVENT_SETUP_07` | — |
| close an event that has an end date | 409 | `E_EVENT_SETUP_14` | — |
| cancel when an order can't be refunded | 409 | `E_ORDER_04` | not in a row: simulated refunds do not fail |

## Privacy and access checks

- A draft is not on the Events tab, and reads to the app like an event that does not exist (B13).
- The lookup gives a name and a Pin name only, and never says why someone is not found (B19).
- Until someone invited by Pin name accepts, the team reads nothing more of their profile (B20).
- A hand-added speaker's email is for the team only: not in `GET /events/:id`, and not in the preview (B36, B39).
- The invitation's link and code are in no answer of the Dashboard's routes (B22, B23).
- No user id of a speaker is sent; `id` is the listing's (B20).
- A stranger cannot tell a company from one that does not exist (B2).
- The figures of an open event are counts, never names (B49).

## Verdict

- Re-run on: 2026-12-30 · build: backend `main` `068654e` (built alone, fresh database) · row: B42 · result: as expected, 60 times of 60 sent together and 20 of 20 with the order forced. The other rows were not run again; their results are those of `dd01990` below.
- Run on: 2026-12-30 · build: backend `main` `dd01990` (cloned alone; type check and build clean, unit tests 3,490/3,490; 46 migrations on an empty database, PostgreSQL 17.4 with PostGIS 3.6.2; the built API on a local port, signed tokens) · result: **failing** · failing rows: B27, B28, B29, B39, B42, B45, B49 · story parts unmet: S5 (four), S6, S16 · bugs: [[B-38 Someone can register while the event is being closed|B-38]], fixed since
- **As expected:** B1–B17, B19–B26, B30–B33, B35–B38, B40, B41, B43, B46–B48, B50.
- **Not built:** no email of an invitation (B27) or a cancellation (B45); a speaker cannot accept (B28) or use a private invitation (B29); the event shows no speakers (B39); no live figures of an open event (B49).
- **Row corrected:** B7 put ST back through the route, which K cannot do without a licence. On a licensed company every step passed, putting back included.
- **Recorded only:** B18, B34, B44; the questions stay with the PM.
- **Approximations:** the "no email" rows were judged from the API's log and the code, not from an inbox; "no route" on likely paths, because no note names one. Dates, the staff state, invitations used with another email and J's block were written in the database.

## Log

- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · written as a draft, not run: B1–B50, from S-120 S1–S8 and S16, BD-46 and BI-31
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · first run on backend `main` `dd01990`: 6 story parts unmet, B42 failing ([[B-38 Someone can register while the event is being closed|B-38]]); B42 re-run on `068654e` with its fix: as expected. B7 and B8 corrected. `draft` → `failing`
- 2026-12-30 · flagged [[BD-46 Event Setup & Publishing Backend Delivery]]: QA on main dd01990, failing: S5 the invitation email, accepting, using an invitation and the event's speakers (B27, B28, B29, B39), S6 the cancellation email (B45), S16 the live figures (B49). B-38 fixed (e864d89). For /backend
