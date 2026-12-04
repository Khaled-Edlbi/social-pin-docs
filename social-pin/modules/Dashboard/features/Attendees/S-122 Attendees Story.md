---
id: S-122
type: story
module: dashboard
feature: attendees
status: draft
scope: feature
screens: []
approvedBy: ""
approvedAt: ""
owner: "khaled"
depends: []
affects: ["F-50 Check-in", "F-51 Event Analytics & Reports"]
related: ["D-43 An organizer sees only what the attendee gave at registration", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-52 Each stand team member gets their own Event Ring and pass", "D-45 Each attendee owns their own Event Ring", "F-27 Payments & Orders", "ND-54 Refund rules for paid tickets", "S-121 Tickets & Registration Story"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [story, story/draft, module/dashboard, layer/business]
---

# Attendees · User Story

**Feature:** [[F-48 Attendees]] · **Status:** Draft (awaiting product sign-off) · **Frontend Requirements:** [[Attendees Frontend Requirements]] · **Backend Integration:** [[Attendees Backend Integration]] · **Verified by:** [[Attendees QA Backend]], [[Attendees QA Frontend]]

The organizer's list of the people coming to an event. Each attendee shows only what they gave at registration, their payment and their check-in, never their Social Pin profile, Rings or connections ([[D-43 An organizer sees only what the attendee gave at registration]]). From here the team gives free tickets, invites people by Pin name and exports the list; refunds wait on the refund rules. The screens are Organizer · Attendees and the People dialogs on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout). No backend route exists for any of it yet.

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
- [ ] The count line: "Showing {n} of {total} · the CSV holds the same columns and nothing more · refunds wait on the refund rules, not decided yet".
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
- [ ] Not available yet: what can be refunded, by whom, until when and with what fee waits on [[ND-54 Refund rules for paid tickets]]. Until it is decided the list shows the Refunded state only for a team seat released under [[D-53 A freed team seat is reassigned or released and refunded]].
- [ ] A refund made while the checkout is simulated is simulated too, and marked so ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

### S7 · Nobody yet ([Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates))

**As an** organizer **I want** an empty list to tell me why **so that** I know whether to wait or to publish.

Acceptance criteria:
- [ ] "Nobody has registered yet" · "People show here as they register in the app. A draft can't take registrations: publish it first." · **Go to setup** ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S6]]).

## States and motion the design asks for

- State: the dialogs open over the list, which dims behind them; the side panel opens beside it.
- State: loading and couldn't-load as on every Organizer Workspace screen ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing]], states).
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce: [[D-43 An organizer sees only what the attendee gave at registration]] (the list, the panel and the CSV carry nothing else), and a free ticket's seat comes out of its level's capacity.

## Open questions

- [[ND-54 Refund rules for paid tickets]]: blocks this story (S6) and decides what happens to paid orders when staff take an event down ([[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S4]]).

## Log

- 2026-12-04 · written from Organizer · Attendees, People dialogs and the empty state of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`; it stays blocked by [[ND-54 Refund rules for paid tickets]] alone · `/pm`
