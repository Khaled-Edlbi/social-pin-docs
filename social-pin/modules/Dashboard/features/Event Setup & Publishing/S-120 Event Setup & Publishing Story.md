---
id: S-120
type: story
module: dashboard
feature: event-setup
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
owner: "khaled"
depends: []
affects: ["F-47 Tickets & Registration", "F-49 Exhibitors & Booths", "F-22 Events Before"]
related: ["D-45 Each attendee owns their own Event Ring", "S-118 Organizers & Events Oversight Story", "F-21 Event Ring Auto-creation", "F-51 Event Analytics & Reports", "S-119 Organizer Account & Team Story"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [story, story/approved, module/dashboard, layer/business]
---

# Event Setup & Publishing · User Story

> ⚠ Affected by [[BD-45 Organizer Account & Team Backend Delivery]] (2026-12-05): F-45 added a nullable events.business_id (on the backend branch, not on main) so an organizer company can count its events; events belong to a person today (organizer_id). Event Setup should confirm that an event belongs to its organizer company this way and set it on create. For /pm

**Feature:** [[F-46 Event Setup & Publishing]] · **Status:** Approved 2026-12-04 by khaled · **Frontend Requirements:** [[FR-46 Event Setup & Publishing Frontend Requirements]] · **Backend Integration:** [[Event Setup & Publishing Backend Integration]] · **Verified by:** [[Event Setup & Publishing QA Backend]], [[Event Setup & Publishing QA Frontend]]

An approved organizer's team creates an event and makes it ready: its details and cover, dates and venue, agenda and speakers. An event is a **draft** only the team sees, **published** on the app's Events tab ([[F-22 Events Before]]), or **ended**, when it can be read but no longer changed. Staff may pause it or take it down ([[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S4]]), and every screen of the event says so. The screens are Organizer · Events, Event setup, Event dialogs and Event states on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout). No backend route exists for any of it yet.

## Persona

The **owner** or a **staff** member of an approved organizer's events team ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S6]]), at a desk, weeks before the event (TechSummit Ltd setting up TechSummit '26), or on the first day after approval with nothing yet (Acme Studio).

## Stories

### S1 · Events ([Organizer · Events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEvents))

**As an** organizer **I want** all my company's events on one page **so that** I can continue the one I am working on.

Acceptance criteria:
- [ ] "Events" · "A draft is seen only by your team. Publish it and it appears on the app's Events tab." · **Create event**.
- [ ] Filter chips by state, each with its count.
- [ ] One card per event: its state (Published, Draft, Ended), name, "{dates} · {venue}", registrations against capacity (or "Not open yet" for a draft), and the next step: **Open** a published event, **Continue setup** of a draft, **See report** of an ended one ([[F-51 Event Analytics & Reports]]).
- [ ] Not available yet: no route lists an organizer's events.

### S2 · Create an event ([Organizer · Event dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventDialogs))

**As an** organizer **I want** to start an event with only its essentials **so that** I can fill in the rest as I learn it.

Acceptance criteria:
- [ ] **Create event** opens "Create an event" · "It starts as a draft only your team sees. Tickets, agenda and exhibitors come next."
- [ ] Event name, Starts, Ends, Venue, City; **Cover image**, optional: "Until there is one, the app shows the event's initials." · Cancel, **Create draft**, which opens its setup (S3).
- [ ] **No events yet** (a newly approved company): "{company} can organize events now. Create your first one; it stays a draft until you publish it." · **Create event** · "Or give your team their roles first" (to Team).
- [ ] Not available yet: no route creates an event.

### S3 · Details, dates and venue ([Organizer · Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup))

**As an** organizer **I want** to describe the event as people will see it in the app **so that** they know what it is and where to go.

Acceptance criteria:
- [ ] The header: "← All events", the event's name, its state with a line ("On the app" when published; "Only your team can see it. Publish when the checklist is done." for a draft), **Preview in the app**, and **Publish** or **Unpublish** (S6).
- [ ] **Details**: the cover (Change cover), Event name, About the event.
- [ ] **When and where**: Starts, Ends, Venue, City.
- [ ] The line under them: "Everyone who registers gets their own Event Ring in the app, which only they can see into. It opens event mode on the day and ends with the event, when the post-event summary takes over." ([[D-45 Each attendee owns their own Event Ring]]; the organizer never reads it.)
- [ ] What is set here is what the app's events list and event page show ([[F-22 Events Before]], s48, s49).
- [ ] Not available yet: no route saves an event's details.

### S4 · Agenda ([Organizer · Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup), [Organizer · Event dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventDialogs))

**As an** organizer **I want** to set the sessions and who may attend each **so that** the app shows every attendee their own programme.

Acceptance criteria:
- [ ] **Agenda**: one row per session with its time, title and a line (room and speaker, for example "Main hall · Nour Saleh"; or "Rooms 1–3 · Delegate and VIP"). **+ Add a session**.
- [ ] "Add a session": Title, **Day** (one of the event's days), From, Room, **Who can attend** (the event's ticket levels, to tick). "The app shows it as on the pass, can buy (an upgrade) or locked, by ticket level only." · Cancel, **Add session**.
- [ ] The levels come from [[F-47 Tickets & Registration]].
- [ ] Not available yet: no route.

### S5 · Speakers ([Organizer · Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup), [Organizer · Event dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventDialogs))

**As an** organizer **I want** to add speakers by their Pin name **so that** the event shows them as they choose to appear.

Acceptance criteria:
- [ ] **Speakers**: initials, name and Pin name of each; **+ Add by Pin name**; "A speaker is added by their Pin name and accepts in the app; the event shows only what they share."
- [ ] "Add a speaker" · "They get an invitation in the app. The event shows only what they choose to share." **Pin name** finds the person (name and Pin name only).
- [ ] **Send invitation** → "Invitation sent"; the speaker reads **Invited · waiting**: "Shown under Speakers as "waiting" until {name} accepts in the app." Close.
- [ ] Not available yet: no route invites a speaker, and the app has no screen to accept.

### S6 · Publish and unpublish ([Organizer · Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup))

**As an** organizer **I want** a checklist before I publish **so that** nothing half-done reaches the app.

Acceptance criteria:
- [ ] **Ready to publish**: Details, dates and venue (S3); Tickets and Registration questions ([[F-47 Tickets & Registration]]); Exhibitors and booths ([[F-49 Exhibitors & Booths]]); Door scanners (Team, [[F-45 Organizer Account & Team]]); each with a line on where it stands and a link to its screen.
- [ ] **Publish** puts the event on the app's Events tab; **Unpublish** takes it off and makes it a draft again.
- [ ] A draft cannot take registrations ([[F-48 Attendees]], the empty list: "A draft can't take registrations: publish it first.").
- [ ] **Preview in the app** shows the event page as people will see it.
- [ ] Not available yet: no route publishes or unpublishes.

### S7 · Paused or taken down by staff ([Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates))

**As an** organizer **I want** to see at once when staff have stepped in, and why **so that** I can fix it or tell my attendees.

Acceptance criteria:
- [ ] **Paused**, on every screen of the event: "{event} is paused by Social Pin staff" · "Since {date} it's off the app's Events tab and its page. People who registered keep their tickets. You can still edit it; it comes back when staff resume it." · "Reason given: “{reason}”".
- [ ] **Taken down**, on every screen of the event: "This event was taken down by Social Pin staff" · "On {date} it left the app for good, and registered people were told it was cancelled. It can't be edited or published again. Its reports stay here." · "Reason given: “{reason}”".
- [ ] The reason is the one staff typed ([[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S4]]).
- [ ] Not available yet.

### S8 · An ended event ([Organizer · Report of an ended event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgReport))

**As an** organizer **I want** an ended event kept as it was **so that** its record does not change after the fact.

Acceptance criteria:
- [ ] Once its end has passed, an event is **Ended**: "This event is over. Its setup, tickets and attendee list can be read but no longer changed."
- [ ] The events list opens it on its report ([[F-51 Event Analytics & Reports]]).
- [ ] Attendees' Event Rings end with the event and the post-event summary takes over in the app ([[D-45 Each attendee owns their own Event Ring]], [[F-25 Post-Event]]).
- [ ] Not available yet.

## States and motion the design asks for

- State: **loading**, on any list (Organizer · Event states).
- State: **couldn't load**, any screen: "This didn't load" · "Check your connection and try again. Nothing you saved was lost." · Try again.
- State: paused and taken down banners on every screen of the event (S7).
- State: the dialogs open over their screen, which dims behind them.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-46 Event Setup & Publishing]] (draft, published, ended; a draft seen only by the team; staff may pause or take down any event) and [[D-45 Each attendee owns their own Event Ring]].

## Open questions

- What **Unpublish** does to the people already registered (S6).
- Whether a paused event can be unpublished or published by its organizer while paused (S7: the design says only that it can be edited).

## Log

- 2026-12-04 · written from Organizer · Events, Event setup, Event dialogs, Event states and the ended report of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
