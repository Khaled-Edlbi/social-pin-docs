---
id: FR-46
type: frontend-requirements
module: dashboard
feature: event-setup
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-120 Event Setup & Publishing Story", "D-67 One standard event, templates later", "D-68 An event may have no end date", "D-70 Speakers without a Pin get a private invitation", "D-71 Event messages go by email only", "F-22 Events Before", "F-25 Post-Event", "D-45 Each attendee owns their own Event Ring", "FR-44 Organizers & Events Oversight Frontend Requirements", "FR-45 Organizer Account & Team Frontend Requirements", "FR-47 Tickets & Registration Frontend Requirements", "FR-49 Exhibitors & Booths Frontend Requirements", "FR-51 Event Analytics & Reports Frontend Requirements", "FR-52 Event Settings & Templates Frontend Requirements", "FR-53 Event Page & Sharing Frontend Requirements", "FR-54 Messages Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-28
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Event Setup & Publishing · Frontend Requirements

> Blocked by default until [[S-120 Event Setup & Publishing Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-46 Event Setup & Publishing]] · **Status:** Approved 2026-12-22 by khaled, brought to the approved S-120 (the licence, Unpublish or Cancel event, a paused event, a closed one; approved 2026-12-22 by Omar Fostok; S1–S8 first approved 2026-12-04 by khaled; the 22 Dec changes to S2, S3, S5, S6, S8 and the new S16 added) · **Story:** [[S-120 Event Setup & Publishing Story]] · **Backend Integration:** [[BI-31 Event Setup & Publishing Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's events list and event setup need, and whether each need is met today. The screens are Organizer · Events, Event setup, Event dialogs, Speakers, Event with no end date and Event states on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer). They have no ids in [[Screen Index]], so each section links its artboard. What is saved here is what the app's events list and event page read ([[F-22 Events Before]]). Nothing here exists yet for the organizer.

**Since 2026-12-22** (the story approved by Omar Fostok): every event is the one standard event, and its settings and modules are [[FR-52 Event Settings & Templates Frontend Requirements]]'s ([[D-67 One standard event, templates later]]). An event may have **no end date** ([[D-68 An event may have no end date]]), and a speaker may be **added by hand** with a private invitation ([[D-70 Speakers without a Pin get a private invitation]]). S9 to S15 (call for speakers, review, accept and decline, speaker portal, session sign-up, join links, recordings) are **later**: this list asks nothing for them.

## Per screen

### [Organizer · Events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEvents) (S1, S2)

- Needs: the company's events: id, name, dates (or the opening date and "no end date"), venue, state (draft, published, published and open with no end date, ended or closed; and paused or taken down by staff), registrations and capacity (none for a draft); the count per state for the chips. The empty state for a company with no events ("{company} can create events now"), with the licence's state for the line under it while the licence is not granted or the business not verified (the state is [[FR-55 Licences Frontend Requirements|FR-55]]'s `company:{id}:licence`).
- Source today: not yet ([[S-120 Event Setup & Publishing Story|S-120]] S1).

### [Organizer · Event dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventDialogs): Create an event (S2)

- Needs: create a draft from name, start, end **or no end date**, venue, city and an optional cover image; the new event's id, to open its setup. No template to pick. A draft can be created **whatever the licence's state** ([[D-78 Licences in the first release]]); the event belongs to the **company** (set on create, `events.business_id` on [[BD-45 Organizer Account & Team Backend Delivery|BD-45]]'s branch), not to the team member, and counts on its licence.
- Source today: not yet (S2). The cover upload goes through the existing file upload if the backend wants it so ([[F-04 Files Upload]]); the backend says which.

### [Organizer · Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup) (S3, S6)

- Needs: one event with everything the setup shows: cover, name, about, start, end, **no end date** (a flag; with it on, there is no end), venue, city, state. Save each section, including switching no end date on or off. A preview link, or the data to render the app's event page.
- Publish checklist: one line per module that is on, each with whether it is done and its short line: details, dates and venue; tickets ("{n} levels, {n} free"); **registration form** ("The same for every event"); **messages** ("Confirmation and {n} reminders, by email"); exhibitors and booths ("{n} of {n} booths assigned", optional); door scanners ("{n} team members can scan"). A module that is off has no line, so the checklist follows the event's modules. A **Licence** line, always there: the plan, the events used of the limit ("Starter · 2 of 3 events") and whether the business is verified; when Publish can't go, which of these stops it: no granted licence, business not verified, event limit reached, licence suspended or ended ([[D-78 Licences in the first release]], [[FR-55 Licences Frontend Requirements|FR-55]] S2, S3, S6, S11).
- Publish. **Unpublish** only while **nobody is registered** (the event becomes a draft again); once someone has registered, **Cancel event** in its place: the registrations count to choose which, and for the confirm ("every paid order is refunded in full, and everyone registered is emailed"); the refunds and the email are the server's ([[FR-47 Tickets & Registration Frontend Requirements|FR-47]] S16, [[FR-54 Messages Frontend Requirements|FR-54]]). A cancelled event can't be published again; its reports stay ([[D-67 One standard event, templates later]]).
- Source today: not yet (S3, S6). The lines read from [[FR-47 Tickets & Registration Frontend Requirements|FR-47]], [[FR-54 Messages Frontend Requirements]], [[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]], [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] and the modules in [[FR-52 Event Settings & Templates Frontend Requirements]]. One call that returns the checklist is preferred to six.

### Agenda (S4)

- Needs: the sessions: id, title, day, start time, room, speaker (when one is set), the ticket levels that may attend; add a session (title, day, from, room, levels).
- Source today: not yet (S4); the levels from [[FR-47 Tickets & Registration Frontend Requirements|FR-47]].

### Speakers ([Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup), [Event dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventDialogs), [Organizer · Speakers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSpeakers)) (S5)

- Needs, by Pin name: the speakers with initials, name, Pin name, state (invited and waiting, accepted); find a person by Pin name (name and Pin name only); invite them.
- Needs, by hand: add a speaker from full name, title and company, email (seen only by the team), short bio and an optional photo. They are listed on the event at once, and the server emails them a one-use private invitation with a link and a code, **valid for 30 days** from when it was sent ([[D-70 Speakers without a Pin get a private invitation]], [[D-71 Event messages go by email only]]).
- Per hand-added speaker: the invitation state (sent on {date} and not used; sent again, with the earlier link no longer working; expired after 30 days; cancelled; linked to a Pin; used with another email and waiting for the organizer), the email it went to, when it was sent and when it expires. Actions: **Send again** (the server makes a **new link and code**, valid for 30 days, and cancels the old ones; also offered on an expired invitation), **Cancel the invitation** (the speaker stays listed with what was written).
- Used with another email: the email it was used with, and **Yes, link it** or **No, cancel the invitation**. Once linked, the listing opens the person's own profile and shows what they chose to share.
- A linked speaker's entry: the server returns the person's own Social Pin profile, what they share, in place of the name, title and company, bio and photo the organizer typed, both in this list and on the event; the **talk title stays** as the organizer set it ([[D-70 Speakers without a Pin get a private invitation]]). The client never merges the two: it draws what the server returns, and the hand-typed fields are no longer editable once linked.
- The counts for the screen's line: accepted, waiting, added by hand.
- Source today: not yet (S5). The person lookup returns only what the Pin-name rules allow ([[F-07 Profiles & Pin Name]]). The app's side of accepting and of joining from an invitation is not built. A speaker is never matched to a Pin by name: linking happens only through the invitation.

### [Organizer · Event with no end date](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOpenEvent) (S16)

- Needs: the open event's state ("open since {date}"), **in the event now** (joined and not left), **joined since opening** with how many have left, and the live figures of its modules that are on (for a city programme: places taking part, visits, vouchers used and saved; counts only). The modules on and off, and the five settings, for the "Made from the standard event" panel, from [[FR-52 Event Settings & Templates Frontend Requirements]]. The busiest places (five of {n}, counts only) from [[F-61 Vouchers]].
- Close the event: one action that ends it for everyone in it. The server stops event mode and every visitor's code, asks each person in the app what to do with their Event Ring, and starts the final report. After it, the state is closed, with when, and in the event now is 0. The number of people in it, for the confirm text.
- Source today: not yet (S16, [[D-68 An event may have no end date]]). Nothing counts who is still in an event, and leaving an event in the app is not built ([[F-22 Events Before]], [[F-25 Post-Event]]).

### [Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates) (S7, S8, states)

- Needs: on every screen of the event, its staff state (paused since, taken down on) and the reason staff gave; whether it is ended or closed (read-only). While **paused**, the event stays editable but Publish, Unpublish and Cancel event are not offered (S7); a **closed** event can't be reopened (S16). Loading and couldn't-load on any list.
- Source today: not yet (S7, S8); the staff actions are [[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]].

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The company's events with state, dates or no end date, venue, registrations, capacity, counts per state | `GET /organizer/workspaces/:businessId/events` | ✅ | [[S-120 Event Setup & Publishing Story\|S-120]] S1 |
| Create a draft (name, dates or no end date, venue, city, optional cover) | `POST /organizer/workspaces/:businessId/events` | ✅ | S2, [[D-68 An event may have no end date\|D-68]] |
| One event for setup, with no end date, its staff state and reason | `GET /organizer/events/:eventId` | ✅ | S3, S7 |
| Save details, dates and venue, no end date; change the cover | `PATCH /organizer/events/:eventId` | ✅ | S3, D-68 |
| Sessions: list, add (title, day, from, room, levels) | `GET` / `POST /organizer/events/:eventId/sessions` | ✅ | S4 |
| Speakers: list with state and counts; find by Pin name; invite | `GET` / `POST /organizer/events/:eventId/speakers`, `GET /organizer/events/:eventId/speakers/lookup` | ✅ | S5 |
| Add a speaker by hand (name, title and company, email, bio, photo); listed at once; the private invitation emailed | `POST /organizer/events/:eventId/speakers/by-hand` | ✅ | S5, [[D-70 Speakers without a Pin get a private invitation\|D-70]] |
| A hand-added speaker's invitation: state (expired after 30 days included) and expiry date; send again (a new link and code, the old ones cancelled); cancel | `GET /organizer/events/:eventId/speakers/:speakerId`, `POST …/invitation/send-again`, `POST …/invitation/cancel` | ✅ | S5, D-70 |
| An invitation used with another email: the email; link or cancel | `GET /organizer/events/:eventId/speakers/:speakerId`, `POST …/invitation/link`, `POST …/invitation/decline` | ✅ | S5, D-70 |
| A linked speaker returned with their own shared profile, the talk title kept | — | ❌ | S5, D-70 |
| The publish checklist, one line per module that is on, and the Licence line (plan, events used of the limit, verified) | `GET /organizer/events/:eventId/checklist` | ✅ | S6, [[D-78 Licences in the first release\|D-78]] |
| Publish (refused without a granted licence or a verified business, at the event limit, while the licence is suspended or ended, or while paused) | `POST /organizer/events/:eventId/publish` | ✅ | S6, S7, D-78 |
| Unpublish, only while nobody is registered (refused otherwise, and while paused) | `POST /organizer/events/:eventId/unpublish` | ✅ | S6, S7, [[D-67 One standard event, templates later\|D-67]] |
| Cancel event: refunds every paid order in full, emails everyone registered; can't be published again | `POST /organizer/events/:eventId/cancel` | ✅ | S6, [[FR-47 Tickets & Registration Frontend Requirements\|FR-47]] S16 |
| Preview: the event as the app shows it | `GET /organizer/events/:eventId/preview` | ✅ | S6, [[FR-53 Event Page & Sharing Frontend Requirements]] |
| Ended or closed events are read-only (refused on save) | `readOnly` on `GET /organizer/events/:eventId` | ✅ | S8 |
| An open event's live figures: in the event now, joined since opening, left | — | ❌ | S16, D-68 |
| Close an event with no end date; its people count for the confirm | `POST /organizer/events/:eventId/close` | ✅ | S16, D-68 |

## Behaviour expectations

- Refetch / realtime: none. After a save, refetch the event and the checklist. After publish, unpublish or close, refetch the events list and its counts too. An open event's figures are refetched on open and on return to the tab, with "as of {time}" from the server.
- No end date: with the flag on, the end fields are hidden and the event reads "Open since {date}". Switching it off asks for an end. The server, not the client, decides when an event with an end date is ended.
- Read-only: an ended, closed or taken-down event shows its setup without save controls; a paused one stays editable but shows no Publish, Unpublish or Cancel event (S7). A closed event has no reopen (S16). The server refuses a change to an ended, closed or taken-down event whatever the screen shows.
- Close: one request in flight, after the confirm; on success the screen shows the Closed state and stays on it.
- Speakers by hand: the email is shown only to the team and never on the event page; after Send again the screen shows the new sent date.
- Caching keys: `org:{companyId}:events:{state}`, `event:{id}:setup`, `event:{id}:checklist`, `event:{id}:sessions`, `event:{id}:speakers`, `event:{id}:speaker:{speakerId}:invitation`, `event:{id}:live`, `pin:search:{q}`.
- Pagination / ordering: events by start date, newest first; sessions by day and time; speakers by the order added. Lists short enough to be unpaged except events (`limit` 20, `TABLE_MAX_LIMIT = 50`).
- Dates: start and end in the venue's time zone; the backend says whether it stores one per event.
- Unsaved changes: leaving a section with changes asks first.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not on the company's events team | to be defined by [[S-120 Event Setup & Publishing Story\|S-120]] S1 | Back to the workspace chooser |
| 400 invalid dates (end before start), an end with no end date on, or a missing required field | to be defined by S2, S3 | The field's error under it |
| 409 publish with the checklist not done | to be defined by S6 | Show the checklist with what is missing |
| 409 publish without a granted licence or a verified business, at the event limit, or with the licence suspended or ended | to be defined by S6 ([[FR-55 Licences Frontend Requirements\|FR-55]]) | Refetch the licence; the Licence line says which |
| 409 unpublish with people registered; publish, unpublish or cancel while paused | to be defined by S6, S7 | Refetch the event; offer Cancel event, or nothing while paused |
| 409 change to an ended, closed or taken-down event | to be defined by S7, S8 | Refetch, show it read-only with its banner |
| 409 close an event that has an end date, or is already closed | to be defined by S16 | Refetch the event |
| 404 Pin name not found | to be defined by S5 | "No one with that Pin name" (the same body for not found and not findable: [[Frontend Contract]]) |
| 400 a hand-added speaker with no name or a bad email | to be defined by S5 | The field's error under it |
| 409 send again or cancel an invitation already used, linked or cancelled | to be defined by S5 | Refetch the speaker |
| network or 5xx | — | "This didn't load" · "Check your connection and try again. Nothing you saved was lost." · Try again |

## Blocked by

- No decision card and no open question: Unpublish, Cancel event, the paused event and reopening are answered on [[S-120 Event Setup & Publishing Story|S-120]] ([[D-67 One standard event, templates later]], [[D-68 An event may have no end date]]); the licence on [[D-78 Licences in the first release]].
- S16's live counts wait on the app recording who joined and who left an event ([[F-22 Events Before]], [[F-25 Post-Event]]).

## Sign-off

- Approved by: khaled · on: 2026-12-04 (S1–S8 as written then)
- 2026-12-22 · set 📨 ready again by the frontend for the 22 Dec changes (S2, S3, S5, S6, S8, S16); waiting on the backend's review
- 2026-12-22 · still 📨 ready: S5's linked speaker shows their own shared profile, the talk title stays (D-70); the D-70 flag cleared
- 2026-12-22 · still 📨 ready: S5's invitation valid for 30 days, an expired state and its expiry date; Send again makes a new link and code and cancels the old ones (D-70); the open question removed; the D-70 flag cleared
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-120: S2 drafts whatever the licence, the event the company's; S6 the Licence line and what stops Publish, Unpublish only with nobody registered, otherwise Cancel event (refunds and the email, FR-47 S16); S7 a paused event editable, not published or unpublished; S16 no reopen; the open questions answered; the S-120 and D-67 flags cleared; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-120 · the event limit is built at Publish (S-120 S2 and S6, D-78); S-129 S3 also refuses to create an event at the limit, a conflict between the two stories flagged for `/pm`. Neither the story nor this list says how a session gets its speaker or a speaker their talk title: flagged on S-120 · `/backend`
