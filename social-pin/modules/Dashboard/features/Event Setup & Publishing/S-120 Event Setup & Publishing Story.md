---
id: S-120
type: story
module: dashboard
feature: event-setup
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "Omar Fostok"
depends: []
affects: ["F-47 Tickets & Registration", "F-49 Exhibitors & Booths", "F-22 Events Before"]
related: ["D-45 Each attendee owns their own Event Ring", "D-67 One standard event, templates later", "D-68 An event may have no end date", "D-70 Speakers without a Pin get a private invitation", "S-118 Organizers & Events Oversight Story", "F-21 Event Ring Auto-creation", "F-51 Event Analytics & Reports", "S-119 Organizer Account & Team Story", "F-55 Messages", "D-78 Licences in the first release", "F-62 Licences", "S-129 Licences Story", "D-54 The organizer refunds in full until the event starts", "BD-45 Organizer Account & Team Backend Delivery", "S-121 Tickets & Registration Story"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Event Setup & Publishing · User Story

> ⚠ Affected by [[B-39 A session added on the agenda is not counted as a talk]] (2026-12-30): S4: every session added on the agenda now counts as a talk of its day in the ticket levels (S-121 S2), a dinner or a break too, because the agenda does not ask what kind it is. Is that right? For /pm

> ⚠ Affected by [[BD-46 Event Setup & Publishing Backend Delivery]] (2026-12-30): S6 the publish checklist lists only the modules that are on (main ca2d955): a Free RSVP event is published with no ticket level, and there is no Messages line until Messages is built. For /pm

> ⚠ Affected by [[BI-31 Event Setup & Publishing Backend Integration]] (2026-12-28): S1-S8 and S16 are on main. The code chose what the story leaves open: Details, Tickets and Licence block Publish; drafts count on the Licence line but not in the limit at Publish; each event stores a timezone the design has no field for. A session takes no speaker, though the flag of 2026-12-22 said it would. For /pm

> ⚠ Affected by [[BD-46 Event Setup & Publishing Backend Delivery]] (2026-12-22): S4 and S5: the agenda shows a session's speaker and a linked speaker keeps their talk title, but no screen sets either; the backend will take optional speakers on a session, its title being the talk title, unless the story says otherwise. For /pm

**Feature:** [[F-46 Event Setup & Publishing]] · **Status:** Approved 2026-12-22 by Omar Fostok (S1–S8 first approved 2026-12-04 by khaled; S2, S3, S5, S6, S8 and S16 for the 22 Dec decisions; S2, S6, S7 and S16 brought to the licence model and the owner's answers 2026-12-22; S9–S15 later) · **Frontend Requirements:** [[FR-46 Event Setup & Publishing Frontend Requirements]] · **Backend Integration:** [[BI-31 Event Setup & Publishing Backend Integration]] · **Verified by:** [[QB-29 Event Setup & Publishing QA Backend]], [[Event Setup & Publishing QA Frontend]]

The events team of a company that holds an Events manager licence, or has asked for one, creates an event and makes it ready ([[D-78 Licences in the first release]], [[S-129 Licences Story|Licences]]): its details and cover, dates and venue, agenda and speakers. Every event starts as the same standard event ([[D-67 One standard event, templates later]]); its settings and modules are [[F-52 Event Settings & Templates]]'s. An event is a **draft** only the team sees, **published** on the app's Events tab ([[F-22 Events Before]]), or **ended**, when it can be read but no longer changed. An event may have **no end date**: it then stays open until the organizer closes it ([[D-68 An event may have no end date]]). Staff may pause it or take it down ([[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S4]]), and every screen of the event says so. The screens are Organizer · Events, Event setup, Event dialogs, Speakers, Event with no end date and Event states on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout). No backend route exists for any of it yet.

**In the MVP:** S1 to S8 and S16. **Later** (Omar Fostok, 2026-12-22): S9 to S15, the call for speakers, review, the speaker portal, session sign-up, join links and recordings.

## Persona

The **owner** or a **staff** member of a licensed company's events team ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S6]]), at a desk, weeks before the event (TechSummit Ltd setting up TechSummit '26), on the first day after asking for a licence with nothing yet (Acme Studio), or running a programme with no end date (City Programme Co and its Damascus City Programme).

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
- [ ] **Create event** opens "Create an event" · "It starts as a draft only your team sees. Tickets, agenda and exhibitors come next." No template to pick: every event starts as the standard event ([[D-67 One standard event, templates later]]).
- [ ] Event name, Starts, Ends, Venue, City; **Cover image**, optional: "Until there is one, the app shows the event's initials." · Cancel, **Create draft**, which opens its setup (S3).
- [ ] A **No end date** switch beside Ends: "Stays open until you close it. Switch off to set an end date." With it on, Ends is not asked ([[D-68 An event may have no end date]]).
- [ ] **No events yet** (a company that has just asked for a licence, or just been granted one): "{company} can create events now. Create your first one; it stays a draft until you publish it." · **Create event** · "Or give your team their roles first" (to Team). While the licence is not granted or the business not verified, the line under it says so: "You can publish once Social Pin grants your licence and verifies your business." ([[S-129 Licences Story|Licences · S5]]). This replaces the design's "a newly approved company".
- [ ] A draft can always be created, whatever the licence's state ([[D-78 Licences in the first release]]).
- [ ] The event **belongs to the company**, not to the team member who created it, and counts on the company's licence. The backend built so far adds a company to the event for this ([[BD-45 Organizer Account & Team Backend Delivery]], `events.business_id`, on a backend branch, not on main); it is set on create.
- [ ] Not available yet: no route creates an event.

### S3 · Details, dates and venue ([Organizer · Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup), [Organizer · Event with no end date](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOpenEvent))

**As an** organizer **I want** to describe the event as people will see it in the app **so that** they know what it is and where to go.

Acceptance criteria:
- [ ] The header: "← All events", the event's name, its state with a line ("On the app's Events tab since {date}. Changes you save show at once." when published; "Only your team can see it. Publish when the checklist is done." for a draft), **Preview in the app**, and **Publish** or **Unpublish** (S6).
- [ ] **Details**: the cover (Change cover), Event name, About the event.
- [ ] **When and where**: Starts, Ends, Venue, City, and the **No end date** switch: "Stays open until you close it. Switch off to set an end date." With it on, Ends gives way to "Dates are when the programme opens. It has no closing date to fill in."
- [ ] The line under them: "Everyone who registers gets their own Event Ring in the app, which only they can see into. It opens event mode on the day and ends with the event, when the post-event summary takes over." With no end date: "… With no end date, the Ring and event mode stay active until the person leaves the event or you close it." ([[D-45 Each attendee owns their own Event Ring]], [[D-68 An event may have no end date]]; the organizer never reads it.)
- [ ] What is set here is what the app's events list and event page show ([[F-22 Events Before]], s48, s49; [[F-53 Event Page & Sharing]]).
- [ ] Not available yet: no route saves an event's details, and the event has no "no end date" field.

### S4 · Agenda ([Organizer · Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup), [Organizer · Event dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventDialogs))

**As an** organizer **I want** to set the sessions and who may attend each **so that** the app shows every attendee their own programme.

Acceptance criteria:
- [ ] **Agenda**: one row per session with its time, title and a line (room and speaker, for example "Main hall · Nour Saleh"; or "Rooms 1–3 · Delegate and VIP"). **+ Add a session**.
- [ ] "Add a session": Title, **Day** (one of the event's days), From, Room, **Who can attend** (the event's ticket levels, to tick). "The app shows it as on the pass, can buy (an upgrade) or locked, by ticket level only." · Cancel, **Add session**.
- [ ] The levels come from [[F-47 Tickets & Registration]].
- [ ] Not available yet: no route.

### S5 · Speakers ([Organizer · Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup), [Organizer · Event dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventDialogs), [Organizer · Speakers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSpeakers))

**As an** organizer **I want** to add a speaker by their Pin name, or by hand when they are not on Social Pin yet **so that** the programme is complete the day I announce it ([[D-70 Speakers without a Pin get a private invitation]]).

Acceptance criteria:
- [ ] **Speakers**: initials, name and Pin name of each, or "Added by hand"; "Add a speaker by Pin name, or by hand if they are not on Social Pin yet." · **Invitations and details →** (Speakers).
- [ ] **By Pin name**: "Add a speaker" · "They get an invitation in the app. The event shows only what they choose to share." **Pin name** finds the person (name and Pin name only); **Send invitation** → "Invitation sent"; the speaker reads **Invited · waiting** until they accept in the app.
- [ ] **By hand**: "Add a speaker by hand" · "They show on the event at once, with what you write here." · **Full name**, **Title and company**, **Email, seen only by your team**, **Short bio**, a photo ("Drop a photo or choose one") · "We email them a private invitation with a link and a code, for one use. When they join Social Pin with this email, the listing links to their account. With another email, you approve it first." · Cancel, **Add and invite**.
- [ ] A speaker added by hand is **listed on the event at once**, with the details the organizer wrote, before they accept.
- [ ] The invitation is one-use and **valid for 30 days** from when it was sent; after that its link and code no longer work, and the speaker stays listed with the details the organizer wrote ([[D-70 Speakers without a Pin get a private invitation]]). If it is used with **the same verified email**, the listing links to that person's Pin at once ("The listing now opens {name}'s own profile, and {name} keeps the details up to date.").
- [ ] Used with **another email**, the organizer is asked first: "Someone used {name}'s invitation while signed in with {email}, not the email you wrote. Is this {name}?" · **Yes, link it** · **No, cancel the invitation** ("The invitation was cancelled. {name} stays listed with the details you wrote.").
- [ ] On each invitation: **Send again** makes a **new link and code**, valid for 30 days, and cancels the old ones ("Emailed again just now. The earlier link no longer works.") and **Cancel the invitation** ("The link and code no longer work. {name} stays listed with the details you wrote."). The state reads Invitation sent, or Not invited.
- [ ] **A linked speaker's entry**: once the speaker links their account, **their own Social Pin profile, what they choose to share, replaces what the organizer typed** (name, title and company, bio, photo) on the event and in this list; the **talk title stays** as the organizer set it ([[D-70 Speakers without a Pin get a private invitation]]).
- [ ] A speaker is never matched to a Pin by their name.
- [ ] The invitation goes by email ([[D-71 Event messages go by email only]]).
- [ ] Not available yet: no route invites a speaker by Pin name or by hand, and the app has no screen to accept.

### S6 · Publish and unpublish ([Organizer · Event setup](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSetup))

**As an** organizer **I want** a checklist before I publish **so that** nothing half-done reaches the app.

Acceptance criteria:
- [ ] **Ready to publish**, one line per module that is on, each with where it stands and a link to its screen: **Details, dates and venue** (S3, "Done"); **Tickets** ("{n} levels, {n} free", [[F-47 Tickets & Registration]]); **Registration form** ("The same for every event", [[D-69 One registration form for every event]]); **Messages** ("Confirmation and {n} reminders, by email", [[F-55 Messages]]); **Exhibitors and booths** ("{n} of {n} booths assigned (optional)", [[F-49 Exhibitors & Booths]]); **Door scanners** ("{n} team members can scan", Team, [[F-45 Organizer Account & Team]]).
- [ ] A module that is off has no line ([[F-52 Event Settings & Templates]]).
- [ ] A **Licence** line: the plan and the events used of the limit ("Starter · 2 of 3 events"), and whether the business is verified ([[S-129 Licences Story|Licences · S2]]).
- [ ] **Publish** puts the event on the app's Events tab. It waits for a **granted licence** and a **verified business**, stops at the plan's **event limit**, and is refused while the licence is **suspended or ended**; the line then says which ([[D-78 Licences in the first release]], [[S-129 Licences Story|Licences · S3, S6, S11]]).
- [ ] **Unpublish** is offered only while **nobody is registered**: it takes the event off the app and makes it a draft again.
- [ ] Once someone has registered, **Cancel event** takes its place: "Cancel {event}?" · "It leaves the app, every paid order is refunded in full, and everyone registered is emailed that it is cancelled." · **Cancel the event**, **Keep it**. A cancelled event can't be published again; its reports stay. The refunds are [[S-121 Tickets & Registration Story|Tickets & Registration · S16]]'s ([[D-67 One standard event, templates later]], [[D-71 Event messages go by email only]], [[D-54 The organizer refunds in full until the event starts]]).
- [ ] A draft cannot take registrations ([[F-48 Attendees]], the empty list: "A draft can't take registrations: publish it first.").
- [ ] **Preview in the app** shows the event page as people will see it ([[F-53 Event Page & Sharing]]).
- [ ] Not available yet: no route publishes or unpublishes.

### S7 · Paused or taken down by staff ([Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates))

**As an** organizer **I want** to see at once when staff have stepped in, and why **so that** I can fix it or tell my attendees.

Acceptance criteria:
- [ ] **Paused**, on every screen of the event: "{event} is paused by Social Pin staff" · "Since {date} it's off the app's Events tab and its page. People who registered keep their tickets. You can still edit it; it comes back when staff resume it." · "Reason given: “{reason}”".
- [ ] **Taken down**, on every screen of the event: "This event was taken down by Social Pin staff" · "On {date} it left the app for good, and registered people were told it was cancelled. It can't be edited or published again. Its reports stay here." · "Reason given: “{reason}”".
- [ ] The reason is the one staff typed ([[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S4]]).
- [ ] While paused, the organizer **can edit** the event but **cannot publish or unpublish** it; Publish, Unpublish and Cancel event are not offered ([[D-67 One standard event, templates later]]).
- [ ] Not available yet.

### S8 · An ended event ([Organizer · Report of an ended event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgReport))

**As an** organizer **I want** an ended event kept as it was **so that** its record does not change after the fact.

Acceptance criteria:
- [ ] Once its end has passed, an event is **Ended**: "This event is over. Its setup, tickets and attendee list can be read but no longer changed." An event with no end date ends only when the organizer closes it (S16).
- [ ] The events list opens it on its report ([[F-51 Event Analytics & Reports]]).
- [ ] Attendees' Event Rings end with the event and the post-event summary takes over in the app ([[D-45 Each attendee owns their own Event Ring]], [[F-25 Post-Event]]).
- [ ] Not available yet.

### S16 · Close an event with no end date ([Organizer · Event with no end date](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOpenEvent))

**As an** organizer **I want** to run an event with no end date and close it when I decide **so that** a programme that is a place more than a date stays open as long as it should ([[D-68 An event may have no end date]]).

Acceptance criteria:
- [ ] The event's state reads **Published · open** · "Open since {date}. It has no end date: it stays open until you close it."
- [ ] While it is open: **In the event now** ("Joined and not left"), **Joined since opening** ("{n} have left"), and the figures of the modules that are on, live (for the Damascus City Programme: places taking part, visits, vouchers used; counts only, never who visited where).
- [ ] **While it is open** explains what differs: **Event Ring and event mode** "Stay active for each person until they leave or you close the event."; **Leaving** "People can choose Leave this event in the app at any time. They then keep, merge or let go of their Event Ring."; **Reminders** "One day and one hour before the opening only. After that, you can send one email a day." (Messages →, [[D-71 Event messages go by email only]]); **Numbers** "Live for as long as it is open. The final report is prepared when you close it." (Analytics →).
- [ ] **Close the event…** asks "Close {event}?" · "It ends for the {n} people in it, and nobody new can join." · "Event mode and every visitor's code stop working." · "The app asks each person what to do with their Event Ring: keep it, merge it or let it go." · "Your final report is prepared from everything counted since {opening date}." · **Close the event** · **Keep it open**.
- [ ] Once closed, the state reads **Closed** · "You closed it just now. Its final report is being prepared and stays here."; In the event now reads 0, "Event mode has ended"; the event is then an ended event (S8) and its report is [[F-51 Event Analytics & Reports]]'s.
- [ ] **A closed event can't be reopened**; the dialog says so: "Once closed, it can't be opened again." ([[D-68 An event may have no end date]]).
- [ ] Not available yet: no route closes an event, and nothing counts who is still in an event.

S9 to S15 come from the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#flows) research (2026-12-07): speakers found through an open call and a portal of their own, a session with its own capacity, and events held online or in both places. They are **later**, not the MVP (Omar Fostok, 2026-12-22); the criteria are kept for when they come.

### S9 · Call for speakers · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** to open a call for talks **so that** speakers come to me instead of my inviting each one.

Acceptance criteria:
- [ ] A submission form for the event, with the fields the organizer chooses (title, abstract, format, level, the speaker's bio) and a share link.
- [ ] The call opens and closes on its own on the dates set; after closing, the link says the call is closed.
- [ ] A person submits with their Social Pin account, as the speakers of S5 accept with theirs.
- [ ] Not available yet.

### S10 · Review submissions · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** my reviewers to score each talk **so that** we pick the best ones fairly.

Acceptance criteria:
- [ ] Reviewers (team members with the Content role, [[S-119 Organizer Account & Team Story|Organizer Account & Team · S8]]) score each submission by stars or yes / no, as the organizer chooses.
- [ ] A ranking of the submissions by score, with how many reviewers scored each.
- [ ] A reviewer sees the others' scores only after giving their own.
- [ ] Not available yet.

### S11 · Accept and decline talks · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** to decide on many talks at once **so that** the agenda is ready the day the call closes.

Acceptance criteria:
- [ ] Accept or decline submissions one by one or in bulk; each speaker is told in the app.
- [ ] An accepted talk becomes an agenda session (S4) with its speaker added (S5), to be given a day, time and room.
- [ ] Not available yet.

### S12 · Speaker portal · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As a** speaker **I want** one place to give the organizer what they ask for **so that** nothing is chased by email.

Acceptance criteria:
- [ ] Each accepted or invited speaker fills in their bio, photo, slides and AV needs against deadlines the organizer sets.
- [ ] The organizer sees, per speaker, what is in and what is missing, and can send a reminder.
- [ ] A speaker sees only their own tasks, never the rest of the event's setup.
- [ ] Not available yet.

### S13 · Session sign-up · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** a session to have its own capacity **so that** a workshop room of 30 is not overbooked by a 500-person event.

Acceptance criteria:
- [ ] A session can be given a capacity; attendees then reserve a seat in it, until it is full.
- [ ] A session with no capacity stays open to every level that may attend it (S4).
- [ ] A reserved session cannot overlap another session, activity or meeting the person has booked.
- [ ] Not available yet.

### S14 · Join links for online and hybrid events · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** to add a stream or meeting link to the event or to each session **so that** people can attend an online or hybrid event from the app.

Acceptance criteria:
- [ ] When the event's format is Online or Hybrid, the venue (S3) gives way to, or sits beside, a join link for the event; each session (S4) can carry its own.
- [ ] A link is shown only to registered people, and only from shortly before the session starts.
- [ ] A pasted link is enough; whether a Zoom or YouTube integration is needed is open (see *Open questions*).
- [ ] Not available yet.

### S15 · Recordings · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** to attach a recording to a session **so that** people who missed it, or paid for it, can watch it later.

Acceptance criteria:
- [ ] A recording link can be added to a session after it ends.
- [ ] The organizer chooses which ticket levels can watch it.
- [ ] Not available yet.

## States and motion the design asks for

- State: **loading**, on any list (Organizer · Event states).
- State: **couldn't load**, any screen: "This didn't load" · "Check your connection and try again. Nothing you saved was lost." · Try again.
- State: paused and taken down banners on every screen of the event (S7).
- State: an event with no end date, open and closed (S16).
- State: the dialogs open over their screen, which dims behind them.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-46 Event Setup & Publishing]] (draft, published, ended; a draft seen only by the team; staff may pause or take down any event), [[D-45 Each attendee owns their own Event Ring]], [[D-68 An event may have no end date]] and [[D-70 Speakers without a Pin get a private invitation]].

## Open questions

- Answered 2026-12-22 by Omar Fostok: Unpublish only while nobody is registered, otherwise Cancel event with an email to everyone (S6, [[D-67 One standard event, templates later]]); a paused event can be edited, not published or unpublished (S7); a closed event can't be reopened (S16, [[D-68 An event may have no end date]]).- Later parts: for online events, whether a pasted link is enough or a Zoom or YouTube integration is needed (S14); whether someone without a Social Pin account can submit a talk (S9).

## Log

- 2026-12-04 · written from Organizer · Events, Event setup, Event dialogs, Event states and the ended report of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
- 2026-12-09 · S9 to S15 added from the Dynamic Event Model research: call for speakers, review, accept and decline, speaker portal, session sign-up, join links, recordings; new scope, so the story is back to draft for approval on khaled's word · `/pm`
- 2026-12-09 · flagged [[FR-46 Event Setup & Publishing Frontend Requirements]]: S9-S15 added (call for speakers, review, accept and decline, speaker portal, session sign-up, join links, recordings); the story is back to draft. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-46-event-setup/S-120-dec-22-decisions` · updated to the 22 Dec decisions on Omar Fostok's word, from Organizer · Event setup, Event dialogs, Speakers and Event with no end date: S2 and S3 the No end date switch (D-68); S5 a speaker by hand with the private invitation (D-70); S6 the checklist with Registration form and Messages; S8 an event with no end date ends on close; **S16 Close an event with no end date** added; S9–S15 marked later; the D-55, D-67, D-68 and D-70 flags handled and cleared. New scope, waiting for approval · `/pm`
- 2026-12-22 · flagged [[FR-46 Event Setup & Publishing Frontend Requirements]]: 22 Dec decisions: S2, S3 No end date switch; S5 speaker by hand with a private invitation; S6 checklist adds Registration form and Messages; S8 no-end-date event ends on close; new S16 Close an event with no end date; S9-S15 later. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-46-event-setup/S-120-dec-22-answers` · S5: the invitation is valid for 30 days and Send again makes a new link and code, from D-70's answer; the open question removed; the D-70 flag cleared; the status line reads approved. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-46-event-setup/S-120-open-answers` · S5: a linked speaker's own profile replaces what the organizer typed, the talk title stays, from D-70's answer; the D-70 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · the licence model and the owner's answers folded in: the intro, persona and S2 speak of a licensed company in place of "a newly approved company"; drafts always allowed, the event belongs to the company (BD-45's `events.business_id`); S6 a Licence line, publishing waits for a granted licence and a verified business within the event limit, Unpublish only with nobody registered, otherwise Cancel event with an email to everyone (D-67); S7 a paused event can be edited, not published or unpublished; S16 a closed event can't be reopened (D-68); the D-67, D-68, D-78 and BD-45 flags cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-46 Event Setup & Publishing Frontend Requirements]]: S2 a licensed company, drafts always allowed, the event belongs to the company (events.business_id); S6 a Licence line on the checklist, Publish refused without a granted licence and verified business, at the event limit, or while suspended or ended. For /frontend
