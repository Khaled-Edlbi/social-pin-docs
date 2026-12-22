---
id: FR-46
type: frontend-requirements
module: dashboard
feature: event-setup
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-120 Event Setup & Publishing Story", "F-22 Events Before", "F-25 Post-Event", "D-45 Each attendee owns their own Event Ring", "FR-44 Organizers & Events Oversight Frontend Requirements", "FR-45 Organizer Account & Team Frontend Requirements", "FR-47 Tickets & Registration Frontend Requirements", "FR-49 Exhibitors & Booths Frontend Requirements", "FR-51 Event Analytics & Reports Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Event Setup & Publishing · Frontend Requirements

> ⚠ Affected by [[S-120 Event Setup & Publishing Story]] (2026-12-22): 22 Dec decisions: S2, S3 No end date switch; S5 speaker by hand with a private invitation; S6 checklist adds Registration form and Messages; S8 no-end-date event ends on close; new S16 Close an event with no end date; S9-S15 later. For /frontend

> ⚠ Affected by [[D-70 Speakers without a Pin get a private invitation]] (2026-12-22): speakers without a Pin: added by hand and listed at once; private one-use invitation (link and code); linked on the same verified email, otherwise the organizer approves; cancel and resend; never matched by name

> ⚠ Affected by [[D-68 An event may have no end date]] (2026-12-22): an event may have no end date: open until the organizer closes it; Event Ring, event mode and the visitor's code active until the person leaves or the event closes; reminders only before the opening; final report on close

> ⚠ Affected by [[D-67 One standard event, templates later]] (2026-12-22): one standard event: the organizer switches modules and settings; templates, recurring series and duplicating come later

> ⚠ Affected by [[S-120 Event Setup & Publishing Story]] (2026-12-09): S9-S15 added (call for speakers, review, accept and decline, speaker portal, session sign-up, join links, recordings); the story is back to draft. For /frontend

> Blocked by default until [[S-120 Event Setup & Publishing Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-46 Event Setup & Publishing]] · **Status:** Approved 2026-12-04 by khaled · **Story:** [[S-120 Event Setup & Publishing Story]] · **Backend Integration:** [[Event Setup & Publishing Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's events list and event setup need, and whether each need is met today. The screens are Organizer · Events, Event setup, Event dialogs and Event states on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); they have no ids in [[Screen Index]], so each section links its artboard. What is saved here is what the app's events list and event page read ([[F-22 Events Before]]). Nothing here exists yet for the organizer.

## Per screen

### [Organizer · Events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEvents) (S1, S2)

- Needs: the company's events: id, name, dates, venue, state (draft, published, ended; and paused or taken down by staff), registrations and capacity (none for a draft); the count per state for the chips. The empty state for a company with no events.
- Source today: not yet ([[S-120 Event Setup & Publishing Story|S-120]] S1).

### [Organizer · Event dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventDialogs): Create an event (S2)

- Needs: create a draft from name, start, end, venue, city and an optional cover image; the new event's id, to open its setup.
- Source today: not yet (S2). The cover upload goes through the existing file upload if the backend wants it so ([[F-04 Files Upload]]); the backend says which.

### [Organizer · Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup) (S3, S6)

- Needs: one event with everything the setup shows: cover, name, about, start, end, venue, city, state; save each section; the publish checklist (details, tickets and questions, exhibitors and booths, door scanners), each with whether it is done and a short line; publish and unpublish; a preview link or the data to render the app's event page.
- Source today: not yet (S3, S6). The checklist reads from [[FR-47 Tickets & Registration Frontend Requirements|FR-47]], [[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]] and [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]]; one call that returns the checklist is preferred to four.

### Agenda (S4)

- Needs: the sessions: id, title, day, start time, room, speaker (when one is set), the ticket levels that may attend; add a session (title, day, from, room, levels).
- Source today: not yet (S4); the levels from [[FR-47 Tickets & Registration Frontend Requirements|FR-47]].

### Speakers (S5)

- Needs: the speakers: initials, name, Pin name, state (invited, accepted); find a person by Pin name (name and Pin name only); invite them.
- Source today: not yet (S5). The person lookup returns only what the Pin-name rules allow ([[F-07 Profiles & Pin Name]]); the app's side of accepting is not built.

### [Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates) (S7, S8, states)

- Needs: on every screen of the event, its staff state (paused since, taken down on) and the reason staff gave; whether it is ended (read-only). Loading and couldn't-load on any list.
- Source today: not yet (S7, S8); the staff actions are [[FR-44 Organizers & Events Oversight Frontend Requirements|FR-44]].

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The company's events with state, dates, venue, registrations, capacity, counts per state | — | ❌ | [[S-120 Event Setup & Publishing Story\|S-120]] S1 |
| Create a draft (name, dates, venue, city, optional cover) | — | ❌ | S2 |
| One event for setup, with its staff state and reason | — | ❌ | S3, S7 |
| Save details, dates and venue; change the cover | — | ❌ | S3 |
| Sessions: list, add (title, day, from, room, levels) | — | ❌ | S4 |
| Speakers: list with state; find by Pin name; invite | — | ❌ | S5 |
| The publish checklist | — | ❌ | S6 |
| Publish; unpublish | — | ❌ | S6, open question |
| Preview: the event as the app shows it | — | ❌ | S6 |
| Ended events are read-only (refused on save) | — | ❌ | S8 |

## Behaviour expectations

- Refetch / realtime: none. After a save, refetch the event and the checklist; after publish or unpublish, the events list and its counts too.
- Read-only: an ended or taken-down event shows its setup without save controls; a paused one stays editable (S7). The server refuses a change to an ended or taken-down event whatever the screen shows.
- Caching keys: `org:{companyId}:events:{state}`, `event:{id}:setup`, `event:{id}:checklist`, `event:{id}:sessions`, `event:{id}:speakers`, `pin:search:{q}`.
- Pagination / ordering: events by start date, newest first; sessions by day and time; speakers by the order added. Lists short enough to be unpaged except events (`limit` 20, `TABLE_MAX_LIMIT = 50`).
- Dates: start and end in the venue's time zone; the backend says whether it stores one per event.
- Unsaved changes: leaving a section with changes asks first.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 company not an approved organizer, or not on its team | to be defined by [[S-120 Event Setup & Publishing Story\|S-120]] S1 | Back to the workspace chooser |
| 400 invalid dates (end before start) or a missing required field | to be defined by S2, S3 | The field's error under it |
| 409 publish with the checklist not done | to be defined by S6 | Show the checklist with what is missing |
| 409 change to an ended or taken-down event | to be defined by S7, S8 | Refetch, show it read-only with its banner |
| 404 Pin name not found | to be defined by S5 | "No one with that Pin name" (the same body for not found and not findable: [[Frontend Contract]]) |
| network or 5xx | — | "This didn't load" · "Check your connection and try again. Nothing you saved was lost." · Try again |

## Blocked by

- No decision card. Open questions on [[S-120 Event Setup & Publishing Story|S-120]]: what **Unpublish** does to people already registered (the unpublish row); whether a paused event can be published or unpublished by its organizer.

## Sign-off

- Approved by: khaled · on: 2026-12-04
