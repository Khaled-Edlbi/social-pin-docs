---
id: S-126
type: story
module: dashboard
feature: event-settings
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-27
owner: "Omar Fostok"
depends: []
affects: ["F-46 Event Setup & Publishing", "F-47 Tickets & Registration", "F-48 Attendees", "F-50 Check-in", "F-51 Event Analytics & Reports", "F-53 Event Page & Sharing", "F-55 Messages", "F-61 Vouchers"]
related: ["D-67 One standard event, templates later", "D-77 Sub-events come later", "D-79 Sub-events in the first release", "F-63 Sub-events", "S-130 Sub-events Story", "D-74 Exhibitors publish vouchers, staff scan them", "S-132 Vouchers Story", "S-122 Attendees Story", "S-124 Check-in Story", "D-68 An event may have no end date", "D-55 One level of events only", "D-69 One registration form for every event", "D-73 One downloadable event badge per registration", "D-75 Three team roles across all company events", "S-120 Event Setup & Publishing Story", "S-119 Organizer Account & Team Story", "F-22 Events Before", "S-133 Meeting Settings Story", "F-58 Meeting Settings"]
pending: []
created: 2026-12-22
updated: 2026-12-27
tags: [story, story/approved, module/dashboard, layer/business]
---

# Event Settings & Templates · User Story

> ⚠ Affected by [[BD-53 Event Settings & Templates Backend Delivery]] (2026-12-30): S1-S6 are on main (ca2d955). Not as the story says: Meetings, Messages, Sub-events, Products and Vouchers are not offered; there is no Exit scan; Entry None switches Check-in off, headcount included; Approval required takes no new registration, since nobody can approve; no notice is emailed. For /pm

> ⚠ Affected by [[BD-53 Event Settings & Templates Backend Delivery]] (2026-12-28): S1 and S4 start a new event as Free RSVP with Tickets on, while S2 says Free RSVP switches Tickets off: is Tickets on or off on a new event? Built as off until answered. For /pm

**Feature:** [[F-52 Event Settings & Templates]] · **Status:** Approved 2026-12-27 by Omar Fostok (S1, S2, S4, S5: Meetings and Exit scan modules, the headcount when Entry is None; earlier approved 2026-12-22, written that day from the Dashboard design) · **Frontend Requirements:** [[FR-52 Event Settings & Templates Frontend Requirements]] · **Backend Integration:** [[BI-35 Event Settings & Templates Backend Integration]] · **Verified by:** [[QB-30 Event Settings & Templates QA Backend]], [[Event Settings & Templates QA Frontend]]

Every event starts as the same **standard event** ([[D-67 One standard event, templates later]]). The organizer makes it the kind of event they need by answering **five settings**, each with one answer (access, format, visibility, schedule, entry control), and by switching **modules** on or off. A module that is off disappears from the event: no sidebar entry, no line on the publish checklist, no empty screen. Switching one off archives its data and never deletes it. An event is always one event ([[D-55 One level of events only]]); since [[D-79 Sub-events in the first release]] it may hold sub-events, one level deep, through the Sub-events module ([[F-63 Sub-events]]). The screens are Organizer · Event settings and Organizer · Modules on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data: TechSummit '26, paid tickets, 1,248 registered). No backend route exists for any of it yet: an event has no settings and no modules today.

**In the MVP:** S1 to S6. **Later** ([[D-67 One standard event, templates later]]): S7 templates and S8 copy, repeat and reuse.

## Persona

The **owner** or a **staff** member of an organizer's events team ([[D-75 Three team roles across all company events]]). They have just created an event ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S2]]) and are deciding what kind it is: a paid conference like TechSummit '26, a free meetup, or a city programme with no end date like the Damascus City Programme. Or the event is already published and they want to change how people get in.

## Stories

### S1 · The five settings ([Organizer · Event settings](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSettings))

**As an** organizer **I want** to answer five questions about my event **so that** it becomes the kind of event I need without building it from parts.

Acceptance criteria:
- [ ] "Event settings" · "Five questions every event answers, each with one answer. Every event starts from the same standard event; change any answer to make it the kind you need." It is in the event's sidebar after Setup.
- [ ] **Access** · "Who can come, and what they must do first. Decides whether Registration form, Tickets and orders and Guest list exist, and whether Meetings can be used." The answers:
  - **Open**: "Anyone can turn up. No registration, no ticket, no list. You see only how many tapped "I'm interested"."
  - **Free RSVP**: "One tap to reserve a place, up to a capacity. You get names and answers. No money, no orders."
  - **Paid tickets**: "People choose a ticket level and pay. Orders and refunds exist."
  - **Approval required**: "People ask to join and wait. You approve or decline. A paid ticket is charged only after approval."
  - **Invite-only**: "Only people on your guest list can register. Each guest can be allowed plus-ones."
- [ ] **Format** · "Where the event happens. Decides whether it has a venue and floor map, join links and recordings, or both." The answers:
  - **In person**: "A venue with an address. Floor map, booths and door entry are available."
  - **Online**: "A join link replaces the venue. There is no door, so joining counts as attending."
  - **Hybrid**: "Both at once. Each attendee is at the venue or online, with numbers side by side."
  - **Online** and **Hybrid** are **hidden in the first release**: the parts they rely on, join links, recordings and online join tracking, come later ([[D-67 One standard event, templates later]]). Only In person is offered.
- [ ] **Visibility** · "Who can find the event. Separate from Access: an event can be public to see and still need approval to join." The answers:
  - **Public in the app**: "Listed on the Events tab and reachable by link. Anyone can find it."
  - **Unlisted link**: "Not on the Events tab. Anyone with the link can open it."
  - **Private**: "Only people with the link can open it." **Private means by link only, with no password** ([[D-67 One standard event, templates later]]); the design's "A password can be added to the page" is not built.
- [ ] **Schedule** · "How the event sits in time. Decides how the agenda, capacity and guest lists are organized." The answers:
  - **One day**: "A single date with a start and an end time."
  - **Several days**: "One event across consecutive days. The agenda is split by day; a ticket covers one day or all."
  - **Open, no end date**: "Stays open until you close it. Right for a city programme with restaurants and shops." ([[D-68 An event may have no end date]]; the same as the No end date switch on Setup, [[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S3]].)
- [ ] **Entry control** · "What happens at the door. Decides whether Check-in and the Door scanner role exist for this event." The answers:
  - **None**: "Nobody is checked. People walk in. Right for open events, markets and public talks." Check-in keeps the open-event headcount ([[S-124 Check-in Story|Check-in · S8]]; decided by Omar Fostok, 2026-12-27).
  - With **QR scan**, the organizer may also switch on **Exit scan** (S4, [[S-124 Check-in Story|Check-in · S13]]); it needs QR scan (decided by Omar Fostok, 2026-12-27).
  - **Guest-list tick-off**: "Staff search a name and mark it arrived. No pass, no camera. Up to a few hundred people."
  - **QR scan**: "Each attendee has a pass in the app and staff scan it. Right for paid and large events." (The pass or the downloadable badge, [[D-73 One downloadable event badge per registration]].)
  - **Self check-in**: "One QR code at the door. Attendees scan it with the app. No staff needed." **Hidden in the first release**, with [[S-124 Check-in Story|Check-in · S6]] ([[D-67 One standard event, templates later]]).
- [ ] **A new event starts as the standard event: Free RSVP, In person, Public in the app, One day, QR scan** ([[D-67 One standard event, templates later]]). The organizer changes any of them and only the ones that differ.
- [ ] Not available yet: no route stores an event's settings.

### S2 · See what a change does before saving it ([Organizer · Event settings](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSettings))

**As an** organizer **I want** to see what a different answer switches on or off before I save it **so that** I never lose a screen, or the data in it, by surprise.

Acceptance criteria:
- [ ] **What your changes do**, beside the settings. With nothing changed: "Nothing changed yet. These are the saved answers. Pick another answer on the left to see what it switches on or off before you save."
- [ ] Picking another answer lists its effects, each headed by the setting and the answer. Effects that remove something are marked as a warning; the others as information. The effects drawn:
  - **Access · Open**: "Registration form, Tickets and orders, Guest list and Meetings switch off. The {n} registrations and {n} orders are archived."
  - **Access · Free RSVP**: "Tickets and orders switches off and leaves the sidebar. The {n} orders are archived. New people reserve with one tap." From Approval required or with a waitlist, also: "The {n} people waiting are confirmed and emailed." ([[D-67 One standard event, templates later]], [[S-122 Attendees Story|Attendees · S8–S9]].)
  - **Access · Approval required**: "An approval queue appears on Guest list. New requests wait for you; payment is taken only when you approve."
  - **Access · Invite-only**: "Guest list gains an invited list with plus-ones. Only invited people can register from now on."
  - **Format · Online** and **Format · Hybrid**: not shown in the first release (S1).
  - **Visibility · Unlisted**: "The event leaves the app's Events tab. Its link keeps working for anyone who has it."
  - **Visibility · Private**: "The event leaves the app's Events tab. Only people with the link can open it." (How Private then differs from Unlisted is open, [[S-127 Event Page & Sharing Story|Event Page & Sharing]].)
  - **Schedule · One day**: "The agenda is no longer split by day, and tickets stop offering a single day."
  - **Schedule · No end date**: "The Event Ring, event mode and each visitor's code stay active until the person leaves or you close the event. Reminders go out only before the opening. The final report is prepared when you close it."
  - **Entry · None**: **Check-in stays, as the open-event headcount** ([[S-124 Check-in Story|Check-in · S8]]): when Entry is None, Check-in keeps the headcount (decided by Omar Fostok, 2026-12-27), in place of the design's "Check-in leaves the sidebar". The effect says Check-in becomes the headcount and that the {n} door scanners keep their role with no passes to scan (in place of the design's "the Door scanner role is removed": the role stays, [[D-75 Three team roles across all company events]]). The copy is not drawn yet.
  - **Entry · Tick-off**: "Check-in becomes a name search. Passes are no longer scanned."
  - **Entry · None** or **Tick-off** with Exit scan on: the effect also says Exit scan switches off, since it needs QR scan (S4).
  - **Entry · Self check-in**: not shown in the first release (S1).
- [ ] **Save changes** applies them; **Discard** puts back the saved answers.
- [ ] Under the buttons: "A module that a setting switches off keeps its data. It is archived, never deleted, and comes back if you change the answer again." · **See the modules for this event →** (S4).
- [ ] Not available yet.

### S3 · Changing access or entry on a published event ([Organizer · Event settings](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSettings))

**As an** organizer of a published event **I want** to know when a change affects the people already registered **so that** they are never caught out at the door.

Acceptance criteria:
- [ ] On a published event, a banner above the settings, headed **Standard event**: "{event} is published and {n} people have registered. Access and Entry control can be loosened freely. Tightening either one sends a notice to everyone registered."
- [ ] Tightening access (moving down the list: Open, Free RSVP, Paid tickets, Approval required, Invite-only) adds the warning **Notice**: "This tightens access on a published event. A notice goes to the {n} people already registered."
- [ ] The notice goes by email, as a change notice ([[S-128 Messages Story|Messages · S2]], [[D-71 Event messages go by email only]]).
- [ ] People already registered keep their registration.
- [ ] **Loosening access to Free RSVP confirms everyone waiting** (for approval or on the waitlist) **and emails them** that their place is confirmed ([[D-67 One standard event, templates later]]).
- [ ] Not available yet.

### S4 · Modules ([Organizer · Modules](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgModules))

**As an** organizer **I want** to switch on only what this event needs **so that** a free meetup has no tickets screen and a city programme has no agenda.

Acceptance criteria:
- [ ] "Modules" · "Every event starts as the same standard event. Switch on only what this one needs, and it becomes the kind of event you want. A module that is off has no sidebar entry, no line on the publish checklist and no empty screen." It is in the event's sidebar after Event settings.
- [ ] Modules are grouped as the sidebar is. Each row shows the module's name and a short line. Each module is one of three kinds:
  - **Always on**, with no switch: Details, Event page ([[F-53 Event Page & Sharing]]), Analytics and report ([[F-51 Event Analytics & Reports]]).
  - **Follows a setting**, locked, with the setting it follows: Registration form, Tickets and orders, Guest list and invites ("Follows Access", [[F-47 Tickets & Registration]], [[F-48 Attendees]]); Check-in and badges ("Follows Entry control", [[F-50 Check-in]]).
  - **A switch**: Promotion, Messages ([[F-55 Messages]]), Agenda, Sub-events ([[F-63 Sub-events]]), Speakers, Exhibitors and booths ([[F-49 Exhibitors & Booths]]), Products, Sponsors, Vouchers ([[F-61 Vouchers]]), Meetings ([[F-58 Meeting Settings]]), **Exit scan** ([[S-124 Check-in Story|Check-in · S13]]), Feedback and certificates. **Meetings and Exit scan are modules the organizer switches on or off** (decided by Omar Fostok, 2026-12-27).
- [ ] A module that needs another one which is off cannot be switched on and reads "Needs {module}, which is off": Speakers needs Agenda; Products and Vouchers need Exhibitors and booths; **Meetings needs Exhibitors and booths and registration** (Access is not Open; [[S-133 Meeting Settings Story|Meeting Settings · S1]]); **Exit scan needs Entry control set to QR scan** (decided by Omar Fostok, 2026-12-27).
- [ ] **A new event starts with Details, Event page, Analytics, Registration form, Tickets and Messages switched on**; the organizer switches on the rest ([[D-67 One standard event, templates later]]). Agenda, Speakers, Exhibitors and booths, Products, Vouchers, **Meetings** (off by default, decided by Omar Fostok, 2026-12-27) and **Exit scan** start off.
- [ ] **The sidebar for this event** shows the result: only the modules that are on, in their groups.
- [ ] A module whose feature comes later is not offered yet (Promotion, Sponsors, Feedback and certificates: [[F-54 Promotion]], [[F-57 Sponsors]], [[F-59 Feedback & Certificates]]). **Meetings is offered** in the first release, as a switch with no settings of its own; the organizer's meeting settings come later ([[S-133 Meeting Settings Story|Meeting Settings · S3]]). **Sub-events is offered** in the first release ([[D-79 Sub-events in the first release]], [[S-130 Sub-events Story]]), off on a new event.
- [ ] Not available yet: no route stores which modules an event has on.

### S5 · Switching a module off ([Organizer · Modules](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgModules))

**As an** organizer **I want** to be asked before a module that holds data is switched off **so that** nothing I set up is lost.

Acceptance criteria:
- [ ] Switching off a module that holds data asks first: "Switch off {module}?" · "{what it holds, e.g. It holds 4 sessions.} Everything in it is archived, not deleted, and comes back if you switch it on again. {modules that need it} switch off with it." · **Switch off and archive** · **Keep it on**.
- [ ] The modules that need it switch off with it (switching off Agenda switches off Speakers; Exhibitors and booths takes Products, Vouchers and Meetings, S4).
- [ ] Switching it on again brings back what was archived.
- [ ] Switching **Vouchers** off hides every voucher from the app and the stands at once; their saved and used counts stay in the reports ([[D-74 Exhibitors publish vouchers, staff scan them]], [[S-132 Vouchers Story|Vouchers]]).
- [ ] A module that holds nothing switches off without asking.
- [ ] A module that follows a setting cannot be switched here: **Change it in Event settings →** (S1).
- [ ] Not available yet.

### S6 · What a module does ([Organizer · Modules](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgModules))

**As an** organizer **I want** to read what a module does and what it needs before I switch it on **so that** I choose with confidence.

Acceptance criteria:
- [ ] Selecting a module opens its panel: its name, **On** or **Off**, what it does, and three sections:
  - **OPTIONS INSIDE IT**: the options of the module, each with its own switch, shown once the module is on. When it is off: "{n} options appear here once the module is on: {names}." With none: "None. Everything in this module is on when the module is on."
  - **SWITCHED ON WHEN**: when an event needs it (for Agenda: "The event has more than one thing happening. Off for a dinner or a club night."; for Messages: "On in every event. For an event with open access it reaches people who tapped "I'm interested".").
  - **NEEDS**: the module it depends on, or "Nothing."
- [ ] The descriptions are the design's, for example Event page "The app builds it from your details, agenda, speakers and exhibitors, so there is nothing to lay out."; Registration form "One short form, the same for every event: full name and email, with company and role, industry and goal optional. Smart Match uses industry and goal." ([[D-69 One registration form for every event]]); Vouchers "Offers that exhibitors publish for this event. A voucher appears as soon as it is published, and you can hide one at any time. The exhibitor's staff scan the visitor's code and the voucher is marked as used. The exhibitor pays for the discount; no money goes through Social Pin." ([[D-74 Exhibitors publish vouchers, staff scan them]]).
- [ ] An option whose part is later is not offered yet: for example Session sign-up, Add-ons, Donation, Timed entry, Unlock codes, Cancel or transfer, Session check-in ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S13]], [[S-121 Tickets & Registration Story|Tickets & Registration · S13–S15]], [[S-122 Attendees Story|Attendees · S11–S12]], [[S-124 Check-in Story|Check-in · S9]]). The Badge option of Check-in and badges is in the MVP ([[S-124 Check-in Story|Check-in · S10]]).
- [ ] Not available yet.

### S7 · Pick a template · later

> **Later**, not the MVP ([[D-67 One standard event, templates later]]). The board is Later · Pick a template ([OrgTemplate](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTemplate)) on the Later page of the design.

**As an** organizer **I want** to start from a template for my kind of event **so that** the settings and modules are filled in for me.

Acceptance criteria:
- [ ] Ten templates (meetup, workshop, conference, trade show, concert, private event, online, hackathon, fundraiser, open community event), each filling in the five settings and the modules.
- [ ] A template is only a preset: nothing in it is locked, and every answer can be changed afterwards (S1, S4).
- [ ] Not available yet.

### S8 · Copy, repeat and reuse · later

> **Later**, not the MVP ([[D-67 One standard event, templates later]]). The board is Later · Copy, repeat and reuse ([OrgSeries](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgSeries)) on the Later page of the design.

**As an** organizer who runs the same event again **I want** to duplicate it, repeat it as a series or save it as a company template **so that** I do not set it up from scratch.

Acceptance criteria:
- [ ] **Duplicate** copies the page, form, tickets and messages, never the attendees.
- [ ] A **recurring series** gives each date its own capacity and attendee list and shares the page, form and messages. Each date is still one event ([[D-55 One level of events only]]).
- [ ] **Save as a company template**: the settings and modules of an event, to start another from.
- [ ] Not available yet.

## States and motion the design asks for

- State: settings unchanged ("Nothing changed yet…") and changed (the effects list, Save changes enabled).
- State: the published-event banner (S3).
- State: the switch-off confirm opens over the Modules screen (S5).
- State: a module that cannot be switched on because what it needs is off (S4).
- State: loading and couldn't-load as on every Organizer Workspace screen ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing]], states).
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-52 Event Settings & Templates]]: a module that is off is invisible; dependencies hold; switching off archives, never deletes; tightening access or entry on a published event sends a notice; an event with no end date stays open until it is closed ([[D-68 An event may have no end date]]).

## Open questions

- Answered 2026-12-22 by Omar Fostok on [[D-67 One standard event, templates later]]: Online, Hybrid and Self check-in are hidden in the first release (S1, S2); switching to Free RSVP confirms the people waiting and emails them (S2, S3); no password, Private means by link only (S1, S2). Sub-events is offered ([[D-79 Sub-events in the first release]], S4).

## Log

- 2026-12-22 · `tickets/pm/M-10-dashboard/F-52-event-settings/S-126-written` · written on Omar Fostok's word from Organizer · Event settings and Organizer · Modules of the Social Pin Dashboard design, to D-67, D-68, D-55 and D-69: S1 the five settings, S2 what a change does, S3 changes on a published event, S4 modules, S5 switching off and archiving, S6 a module's panel; S7 templates and S8 copy, repeat and reuse marked later · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-52-event-settings/S-126-dec-22-answers` · S4: a new event starts with Details, Event page, Analytics, Registration form, Tickets and Messages on (D-67's answer); Sub-events not offered, later (D-77); the intro no longer calls an event's parts sub-events; the D-67 and D-77 flags cleared; the status line reads approved. The story stays approved: the change records the owner's decisions · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-52-event-settings/S-126-open-answers` · S1: a new event starts as Free RSVP, In person, Public in the app, One day, QR scan, from D-67's answer; that open question removed; the D-67 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · the owner's answers folded in: Online, Hybrid and Self check-in hidden in the first release (S1, S2); Private by link only, no password (S1, S2); switching to Free RSVP confirms and emails the people waiting (S2, S3); Entry · None keeps the door scanners' role (D-75); Sub-events offered again (D-79, S4, intro); switching Vouchers off hides them, counts stay in reports (D-74, S5); the D-67 and D-79 flags cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-52 Event Settings & Templates Frontend Requirements]]: S2 Entry · None keeps the door scanners' role; Format Online and Hybrid and Self check-in not shown; Private by link only; S5 switching Vouchers off hides them, counts stay in reports; Sub-events offered. For /frontend
- 2026-12-27 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-mvp` · decided by Omar Fostok, 2026-12-27: S4 Meetings and Exit scan are modules the organizer switches on or off, both off on a new event; Meetings offered (needs Exhibitors and booths and registration), its settings later; Exit scan needs Entry set to QR scan; S2 when Entry is None, Check-in keeps the open-event headcount (the conflict with S-124 S8 fixed); S5 Exhibitors and booths takes Meetings with it. Approved by Omar Fostok on his word · `/pm`
- 2026-12-27 · flagged [[FR-52 Event Settings & Templates Frontend Requirements]]: decided by Omar Fostok 2026-12-27: S4 Meetings and Exit scan are switch modules, off on a new event; Meetings offered (needs Exhibitors and booths and registration); Exit scan needs Entry set to QR scan; S2 Entry · None keeps Check-in as the open-event headcount (no longer leaves the sidebar); None or Tick-off switches Exit scan off; S5 Exhibitors and booths takes Meetings with it