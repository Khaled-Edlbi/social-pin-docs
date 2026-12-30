---
id: S-122
type: story
module: dashboard
feature: attendees
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "Omar Fostok"
depends: []
affects: ["F-50 Check-in", "F-51 Event Analytics & Reports"]
related: ["D-69 One registration form for every event", "D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-52 Each stand team member gets their own Event Ring and pass", "D-45 Each attendee owns their own Event Ring", "F-27 Payments & Orders", "ND-54 Refund rules for paid tickets", "S-121 Tickets & Registration Story", "D-54 The organizer refunds in full until the event starts", "D-71 Event messages go by email only", "D-78 Licences in the first release", "D-67 One standard event, templates later", "S-124 Check-in Story", "S-126 Event Settings & Templates Story"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Attendees · User Story

> ⚠ Affected by [[QB-32 Check-in QA Backend]] (2026-12-30): S3, S4: since backend main 666ae57 a free ticket and an invitation are refused while staff have paused or taken down the event. The story does not say; is that right? For /pm

**Feature:** [[F-48 Attendees]] · **Status:** Approved 2026-12-22 by Omar Fostok (S1–S7 first approved 2026-12-04 by khaled; S8–S10 and S13 added; S6, S8 and S13 brought to the owner's answers 2026-12-22; S11 and S12 later) · **Frontend Requirements:** [[FR-48 Attendees Frontend Requirements]] · **Backend Integration:** [[Attendees Backend Integration]] · **Verified by:** [[Attendees QA Backend]], [[Attendees QA Frontend]]

The organizer's list of the people coming to an event. Each attendee shows only what they gave at registration, their payment and their check-in, never their Social Pin profile, Rings or connections ([[D-43 An organizer sees only what the attendee gave at registration]]). From here the team gives free tickets, invites people by Pin name, exports the list and refunds a paid ticket in full until the event starts ([[D-54 The organizer refunds in full until the event starts]]). The screens are Organizer · Attendees and the People dialogs on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout). No backend route exists for any of it yet.

**In the MVP:** S1 to S10 and S13. The answers on the list, the panel and the CSV are the ones of the one fixed form: full name, email, company and role, industry and goal ([[D-69 One registration form for every event]]). An event is always one event, with one list ([[D-55 One level of events only]]). **Later** (Omar Fostok, 2026-12-22): S11 unlock codes and S12 cancel or transfer.

## Persona

The **owner** or a **staff** member of an organizer's events team, before the event (who is coming, who still has to answer) and on the day (who has arrived), for TechSummit '26 with 1,248 registered.

## Stories

### S1 · The attendee list ([Organizer · Attendees](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgAttendees))

**As an** organizer **I want** everyone registered for my event in one list **so that** I know who is coming and what they need.

Acceptance criteria:
- [ ] "Attendees" · "Only what each person gave you when they registered, their payment and their check-in. Their Social Pin profile and Rings stay theirs." **Export CSV**, **Invite by Pin name**, **Give a free ticket**.
- [ ] Tiles: Registered, Paid (simulated), Free tickets, and the check-ins.
- [ ] **Search attendees** by name or email; filter chips, starting with Everyone, by payment and check-in.
- [ ] The table: Name (with the email they gave), Ticket (the level; a stand team member reads "Exhibitor · {company}", [[D-52 Each stand team member gets their own Event Ring and pass]]), Payment (Simulated, Free, Refunded), Check-in (Not yet, or when), and the event's own questions as columns (Dietary needs in the design).
- [ ] The count line: "Showing {n} of {total} · the CSV holds the same columns and nothing more". The design's "refunds wait on the refund rules, not decided yet" goes, now that [[D-54 The organizer refunds in full until the event starts]] decides them.
- [ ] Not available yet: no route lists an event's attendees.

### S2 · One attendee ([Organizer · People dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgPeopleDialogs))

**As an** organizer **I want** to open one attendee **so that** I can read their answers without leaving the list.

Acceptance criteria:
- [ ] A row opens a side panel: the name, "{email} · registered {date}", **Ticket**, **Payment**, **Check-in**.
- [ ] **Their answers**: every registration question and what they answered ([[S-121 Tickets & Registration Story|Tickets & Registration · S3]]).
- [ ] The line at its foot: "This is everything {name} gave you. Their Social Pin profile, Rings and connections stay theirs."
- [ ] No link from here to their profile, their Rings or their Event Ring ([[D-45 Each attendee owns their own Event Ring]]).
- [ ] Not available yet.

### S3 · Give a free ticket ([Organizer · People dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgPeopleDialogs))

**As an** organizer **I want** to give someone a free ticket **so that** staff, speakers and guests are registered like anyone else.

Acceptance criteria:
- [ ] "Give a free ticket" · "They accept in the app and answer your questions themselves; then they're registered and get their Event Ring."
- [ ] **Pin name**; **Level**, free levels only (Staff, Community pass in the design): "Free levels only. The seat comes out of the level's capacity; no order is made."
- [ ] Cancel, **Send ticket**. The person appears on the list once they have accepted and answered.
- [ ] Not available yet: no route sends a free ticket, and the app has no screen to accept one.

### S4 · Invite by Pin name ([Organizer · People dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgPeopleDialogs))

**As an** organizer **I want** to invite people I know to my event **so that** they find it in the app and register themselves.

Acceptance criteria:
- [ ] "Invite to {event}" · "They see the event in the app and choose a level and pay themselves, like anyone."
- [ ] **Pin names, separated by commas**; "You won't see who opened the invitation, only who registers."
- [ ] Cancel, "Send {n} invitations".
- [ ] Not available yet: no route sends an event invitation.

### S5 · Export the list ([Organizer · Attendees](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgAttendees))

**As an** organizer **I want** the list as a CSV **so that** I can print badges or share it with the venue.

Acceptance criteria:
- [ ] **Export CSV** downloads the list as filtered, with the same columns as the table and nothing more: name, email, ticket, payment, check-in and the answers to the event's questions.
- [ ] Not available yet.

### S6 · Refund a ticket

**As an** organizer **I want** to refund an attendee's ticket **so that** I can handle a cancellation myself.

Acceptance criteria:
- [ ] The owner or a staff member refunds a paid order **in full**, from the attendee's row or panel, **until the event starts**; after it starts there is no Refund ([[D-54 The organizer refunds in full until the event starts]]).
- [ ] No partial refund and no per-event refund policy.
- [ ] A refunded order shows **Refunded** in Payment, and its seat goes back on sale ([[S-121 Tickets & Registration Story|Tickets & Registration · S5]]).
- [ ] A team seat released under [[D-53 A freed team seat is reassigned or released and refunded]] shows Refunded the same way.
- [ ] A refund **cancels the registration and the pass**, **removes the person from the event's Event Ring** they own ([[D-45 Each attendee owns their own Event Ring]]), and **tells them by email and in the app** ([[D-54 The organizer refunds in full until the event starts]], [[D-71 Event messages go by email only]]). The row then reads Refunded and the person no longer counts as registered; the place goes back to the licence's attendee limit ([[D-78 Licences in the first release]]).
- [ ] Until Stripe is connected the refund is made on the simulated checkout and marked simulated, with no money moved; once Stripe is connected it is a real refund, with the same rule ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- [ ] Not available yet: the refund is [[F-27 Payments & Orders]]'s, and it is not built ([[BD-27 Payments & Orders Backend Delivery]]).

### S7 · Nobody yet ([Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates))

**As an** organizer **I want** an empty list to tell me why **so that** I know whether to wait or to publish.

Acceptance criteria:
- [ ] "Nobody has registered yet" · "People show here as they register in the app. A draft can't take registrations: publish it first." · **Go to setup** ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S6]]).

S8 to S13 come from the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#five-settings) research (2026-12-07): the list becomes a guest list with more states than registered, following the event's access setting (open, free RSVP, paid, approval required, invite-only), which [[F-52 Event Settings & Templates]] holds. The organizer still sees only what each person gave at registration ([[D-43 An organizer sees only what the attendee gave at registration]]). No screens are designed for them yet.

### S8 · Approval queue

**As an** organizer of an event that needs approval **I want** to review each request with its answers **so that** only the people I accept come.

Acceptance criteria:
- [ ] A **Requests** filter on the list: people who asked to join, with their answers (S2) and when they asked.
- [ ] **Approve** or **Decline**, one by one or for several ticked at once; the person is told in the app.
- [ ] On a paid level, the payment is taken only on approval (simulated until Stripe, [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- [ ] Approving decides on the answers alone; nothing else of the person's profile is shown.
- [ ] If the organizer switches the event's access to **Free RSVP**, everyone waiting for approval is **confirmed and emailed** ([[D-67 One standard event, templates later]], [[S-126 Event Settings & Templates Story|Event Settings & Templates · S1]]).
- [ ] Not available yet.

### S9 · Waitlist

**As an** organizer **I want** people to join a waitlist when a level is full **so that** a freed seat goes to someone who still wants it.

Acceptance criteria:
- [ ] When a level or the event is full, the app offers **Join the waitlist**; the list shows them under a **Waitlist** filter, in order.
- [ ] A freed seat (a refund, a cancellation) is offered to the next person for a set time (24 hours by default); if they do not take it, it goes to the one after.
- [ ] The organizer can also move someone from the waitlist by hand.
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S10 · Invite-only guest list

**As an** organizer of a private event **I want** only the people on my guest list to register **so that** the event stays private.

Acceptance criteria:
- [ ] The organizer picks guests by Pin name (as S4) or uploads a list of names and emails.
- [ ] Only someone on the list can register; anyone else who opens the event is told it is by invitation.
- [ ] Each guest can be allowed a number of **plus-ones**, who register under the guest.
- [ ] The list shows each guest as Invited, Registered or Declined, with their plus-ones.
- [ ] Not available yet.

### S11 · Unlock codes · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** to hide a ticket level behind a code **so that** members, press or partners get a level the public does not see.

Acceptance criteria:
- [ ] A level ([[S-121 Tickets & Registration Story|Tickets & Registration · S1]]) can be hidden; it shows in the app only after a code is typed.
- [ ] A code can be limited in uses and dates.
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S12 · Cancel or transfer · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** attendee **I want** to give up my place or pass my ticket to a colleague **so that** the seat is not wasted.

Acceptance criteria:
- [ ] Until a cut-off the organizer sets, an attendee can **cancel** a free registration in the app; the seat goes back to the level (or to the waitlist, S9).
- [ ] Until the same cut-off, an attendee can **transfer** a ticket, free or paid, to another person by Pin name; the new holder answers the questions themselves, and the old one loses the pass and the Event Ring ([[D-45 Each attendee owns their own Event Ring]]).
- [ ] A paid ticket is refunded only by the organizer (S6); the attendee cannot refund it themselves.
- [ ] The list shows a transferred ticket under its new holder.
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S13 · An open event

**As an** organizer of an open event **I want** to know how many people are interested **so that** I can plan for them without a registration.

Acceptance criteria:
- [ ] When the event's access is Open, there is no attendee list: the screen shows how many tapped **I'm interested** in the app, and how many arrived if a headcount is kept ([[F-50 Check-in]]).
- [ ] The organizer never sees who tapped I'm interested.
- [ ] With no registration, a person gets their **Event Ring at check-in**: the scan at the door gives it to them ([[D-45 Each attendee owns their own Event Ring]], [[S-124 Check-in Story|Check-in]]). Tapping I'm interested gives none.
- [ ] Not available yet.

## States and motion the design asks for

- State: the dialogs open over the list, which dims behind them; the side panel opens beside it.
- State: loading and couldn't-load as on every Organizer Workspace screen ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing]], states).
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce: [[D-43 An organizer sees only what the attendee gave at registration]] (the list, the panel and the CSV carry nothing else); a free ticket's seat comes out of its level's capacity; a refund is in full and only until the event starts ([[D-54 The organizer refunds in full until the event starts]]).

## Open questions

- [[ND-54 Refund rules for paid tickets]]: decided 2026-12-04 as [[D-54 The organizer refunds in full until the event starts]] (S6, and the take-down in [[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S4]]).
- Answered 2026-12-22 by Omar Fostok: a refund cancels the registration and pass, removes the person from the Event Ring and tells them by email and in the app (S6, [[D-54 The organizer refunds in full until the event starts]]); for an open event the Event Ring is given at check-in (S13, [[D-45 Each attendee owns their own Event Ring]]).

## Log

- 2026-12-04 · written from Organizer · Attendees, People dialogs and the empty state of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`; it stays blocked by [[ND-54 Refund rules for paid tickets]] alone · `/pm`
- 2026-12-04 · S6 written from [[D-54 The organizer refunds in full until the event starts]]: full refund until the event starts, simulated until Stripe; no longer blocked · `/pm`
- 2026-12-09 · S8 to S13 added from the Dynamic Event Model research: approval queue, waitlist, invite-only guest list with plus-ones, unlock codes, cancel or transfer, an open event's count; new scope, so the story is back to draft for approval on khaled's word · `/pm`
- 2026-12-09 · flagged [[FR-48 Attendees Frontend Requirements]]: S8-S13 added (approval queue, waitlist, invite-only guest list with plus-ones, unlock codes, cancel or transfer, an open event's count); the story is back to draft. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-48-attendees/S-122-dec-22-decisions` · updated to the 22 Dec decisions on Omar Fostok's word: S8–S10 and S13 kept in the MVP; S11 and S12 marked later; the answers shown are the fixed form's (D-69); the D-55 and D-69 flags handled and cleared · `/pm`
- 2026-12-22 · flagged [[FR-48 Attendees Frontend Requirements]]: 22 Dec decisions: S11 and S12 later; the answers shown are the fixed form's (D-69). For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-48-attendees/S-122-dec-22-answers` · the status line reads approved (approved 2026-12-22 by Omar Fostok) · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · the owner's answers folded in: S6 a refund cancels the registration and pass, removes the person from the Event Ring and tells them by email and in the app (D-54), the place goes back to the licence's limit; S8 switching to Free RSVP confirms and emails the people waiting (D-67); S13 the Event Ring is given at check-in for an open event (D-45); the D-45 and D-54 flags cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-48 Attendees Frontend Requirements]]: S6 a refund also cancels the registration and pass, removes the person from the Event Ring, emails and tells them in the app; S8 switching to Free RSVP confirms and emails the people waiting; S13 the Event Ring given at check-in. For /frontend
