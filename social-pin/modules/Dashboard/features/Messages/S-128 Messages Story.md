---
id: S-128
type: story
module: dashboard
feature: messages
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "Omar Fostok"
depends: []
affects: ["F-48 Attendees"]
related: ["D-71 Event messages go by email only", "D-68 An event may have no end date", "D-75 Three team roles across all company events", "D-73 One downloadable event badge per registration", "S-120 Event Setup & Publishing Story", "S-126 Event Settings & Templates Story", "S-122 Attendees Story", "F-39 Notifications", "F-59 Feedback & Certificates", "S-121 Tickets & Registration Story"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Messages · User Story

**Feature:** [[F-55 Messages]] · **Status:** Approved 2026-12-22 by Omar Fostok (written 2026-12-22 from the Dashboard design; S1 and S2 brought to the owner's answers 2026-12-22) · **Frontend Requirements:** [[FR-54 Messages Frontend Requirements]] · **Backend Integration:** [[Messages Backend Integration]] · **Verified by:** [[Messages QA Backend]], [[Messages QA Frontend]]

Everything an event sends to people goes **by email only**: no push, no text message ([[D-71 Event messages go by email only]]). The event sends its own **automatic emails** (the confirmation, a change notice and the ones its access needs). It also sends **reminders** one day and one hour before it starts, which the organizer can change. The organizer can write to everyone or to one group, within a daily limit, and turn on a thank-you after the event. Reminders, the thank-you and the organizer's emails carry an unsubscribe line that cannot be removed. The organizer sees delivered counts, never who opened an email or who unsubscribed. The screen is Organizer · Messages on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data: TechSummit '26, 1,248 registered). No route sends an event email yet, and the backend has no email sending for events.

**In the MVP:** S1 to S6. The thank-you's survey link comes with [[F-59 Feedback & Certificates]], later.

## Persona

The **owner** or a **staff** member of an organizer's events team ([[D-75 Three team roles across all company events]]). Before the event they make sure people get the right reminders. On the day they tell a group about a room change.

## Stories

### S1 · Automatic emails ([Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages))

**As an** organizer **I want** the emails people need to go out on their own, in words I can adjust **so that** nobody misses their confirmation or a change.

Acceptance criteria:
- [ ] "Messages" · "The emails {event} sends to people: the wording, the timing and who receives them. Everything here goes out by email." Messages is on in every event ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S6]]).
- [ ] **Automatic emails** · "Sent by the event itself when something happens. Pick one to edit its wording on the right. People need these, so they always arrive and have no unsubscribe line." One row each, with when it goes and its state (**On**, **Always on** or **Not used**):
  - **Confirmation**: "When someone registers or their payment goes through." · subject "You are in: {event}" · "Hi {first name}, Your {ticket level} ticket for {event} is confirmed. Your pass is in the Social Pin app, under Events. You can also download your badge there. {date and venue}" ([[D-73 One downloadable event badge per registration]]).
  - **Change notice**: "When the date, time or venue changes. Always sent; it cannot be switched off." · subject "A change to {event}" · "…Something changed for {event}. Here are the new details: {date and venue} Your ticket stays valid."
  - **On the waitlist**: "When a ticket level is full and someone joins its waitlist." · subject "You are on the waitlist for {event}" · "…If a place frees up we will hold it for you for 24 hours and email you." ([[S-122 Attendees Story|Attendees · S9]]).
  - **Pending approval**: "Only when Access is Approval required." · subject "We got your request for {event}" · "…Nothing is charged until you are approved." ([[S-122 Attendees Story|Attendees · S8]]).
  - **Declined**: "Only when Access is Approval required." · subject "About your request for {event}".
- [ ] An email the event's settings do not use reads **Not used** and why ("This event uses Paid tickets.").
- [ ] Three more go out on their own, with Social Pin's wording, from the owner's answers of 2026-12-22: the **refund** email when a ticket is refunded and the registration cancelled ([[S-122 Attendees Story|Attendees · S6]]); the **event cancelled** email to everyone registered ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S6]], [[S-121 Tickets & Registration Story|Tickets & Registration · S16]]); and the **place confirmed** email to the people waiting when access switches to Free RSVP ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S3]]). The design does not draw them: whether they are listed here with editable wording is for the frontend to show and the owner to approve.
- [ ] **Who it is from**: every event email goes **from a no-reply address**, with **the organizer's name** as the sender's name. Which email service sends it is the backend's choice ([[D-71 Event messages go by email only]]).
- [ ] **Language**: each email goes in **the person's app language**, or **English** when the app has none set. The organizer's own wording is sent as written.
- [ ] Not available yet: no event email is sent.

### S2 · Edit an automatic email's wording ([Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages))

**As an** organizer **I want** to write the automatic emails in my own words **so that** they sound like my event.

Acceptance criteria:
- [ ] Picking an automatic email opens it on the right: its name and when it goes, **Subject**, **Message**.
- [ ] **Fill-ins you can use**: {first name}, {event}, {ticket level}, {date and venue}; each is replaced for every person.
- [ ] **Save wording** · **Send me a test** (to **the signed-in team member's own email**, never the company's, [[D-71 Event messages go by email only]]) · **Put back Social Pin's wording**.
- [ ] The change notice is also what goes out when the organizer tightens access on a published event ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S3]]).
- [ ] Not available yet.

### S3 · Reminders ([Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages))

**As an** organizer **I want** reminders that go out on their own before the event **so that** people remember to come.

Acceptance criteria:
- [ ] **Reminders** · "Emails sent before the event starts on {date} at {time}, to everyone registered who has not unsubscribed. One day and one hour before are set for you; change their times, switch them off or add your own."
- [ ] One row per reminder, with its switch and a line: "Set for you · sent {date}, {time} · delivered to {n}" or "Added by you · …"; **Change time**.
- [ ] **+ Add a reminder**: **How long**, **Before the start** (days before, hours before, weeks before) · **Add this reminder**.
- [ ] An event with no end date sends reminders only before its opening ([[D-68 An event may have no end date]], [[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S16]]).
- [ ] Not available yet.

### S4 · Send an email ([Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages))

**As an** organizer **I want** to write to everyone or to one group, now or at a time I pick **so that** I can tell people about a change on the day.

Acceptance criteria:
- [ ] **Send an email** · "Write to everyone or to one group. Send it now or pick a time. You can send one email a day before the event and three a day while it is on. Reminders and automatic emails do not count."
- [ ] **Send to**, one group with its count: **Everyone**, each ticket level (Visitor, Delegate, …), **Checked in**, **Not checked in**.
- [ ] **Subject**, **Message**, **When**: **Now** or **Pick a time** (**Send at**).
- [ ] The button reads "Send to {n} people" or "Schedule for {n} people"; beside it how much of the day's limit is used ("1 of 3 sent today"). When it is used up: "All 3 sent today. Pick a time tomorrow." and the button is disabled.
- [ ] The limit: one a day before the event, three a day while it is on, one a day for an event with no end date ([[D-71 Event messages go by email only]]).
- [ ] **Every email the organizer writes counts once toward the day's limit, whoever it goes to**: an email to one group (a ticket level, Checked in, Not checked in) counts the same as one to Everyone. A scheduled email counts on the day it goes out.
- [ ] "Goes out by email, without the people who unsubscribed. You see how many were delivered, never who opened it."
- [ ] **Sent**: one row per email, with its text, who it went to, **When**, **Delivered** (or "Scheduled").
- [ ] For an event with open access, the email reaches the people who tapped "I'm interested".
- [ ] Not available yet.

### S5 · Follow-up ([Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages))

**As an** organizer **I want** a thank-you to go out after the event **so that** the people who came hear from us once more.

Acceptance criteria:
- [ ] **Follow-up**, with its switch · "A thank-you after the event ends, to everyone who checked in. An event with no end date sends it when you close it." · **Send on**.
- [ ] "The thank-you carries the link to the event survey." · **Edit the survey in Feedback**: the survey and its link come with [[F-59 Feedback & Certificates]], later. Until then the thank-you goes without it.
- [ ] Not available yet.

### S6 · Unsubscribe ([Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages))

**As an** attendee **I want** to stop the event's emails without losing my place **so that** I control my inbox; **and as an** organizer **I want** to know how many did, not who.

Acceptance criteria:
- [ ] **Unsubscribe** · "This line is added at the bottom of reminders, the thank-you and the emails you write. It cannot be removed." The line: "You get this email because you registered for {event}. Unsubscribe from this event's emails".
- [ ] **Unsubscribed** {n} · "They stay registered and keep their ticket. You see the number, never who. Confirmations and change notices still reach them."
- [ ] **Unsubscribing covers this event only**: the person still gets the emails of the organizer's other events they registered for ([[D-71 Event messages go by email only]]).
- [ ] Not available yet.

## States and motion the design asks for

- State: an automatic email selected and open for editing (S1, S2).
- State: the add-a-reminder form open and closed (S3).
- State: Now and Pick a time; the daily limit used up (S4).
- State: loading and couldn't-load as on every Organizer Workspace screen ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing]], states).
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-55 Messages]] and [[D-71 Event messages go by email only]]: email only; the confirmation and change notice always go and have no unsubscribe line; the daily limits; unsubscribed people get no reminders, thank-you or organizer emails; delivered counts only, never opens or names.

## Open questions

- Answered 2026-12-22 by Omar Fostok on [[D-71 Event messages go by email only]]: the email service is the backend's choice, sent from a no-reply address with the organizer's name (S1); the person's app language, English as fallback (S1); the test goes to the signed-in team member (S2). Event emails still never use the app's push notifications ([[F-39 Notifications]]).
- Whether the refund, event cancelled and place confirmed emails (S1) can have their wording edited like the others.

## Log

- 2026-12-22 · `tickets/pm/M-10-dashboard/F-55-messages/S-128-written` · written on Omar Fostok's word from Organizer · Messages of the Social Pin Dashboard design, to D-71 and D-68: S1 automatic emails, S2 edit their wording, S3 reminders, S4 send an email, S5 follow-up, S6 unsubscribe · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-55-messages/S-128-dec-22-answers` · S4: every organizer email counts once toward the daily limit, whoever it goes to; S6: unsubscribing covers that event only, from D-71's answers; the D-71 flag cleared; the status line reads approved. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · the owner's answers on D-71 folded in: S1 every email from a no-reply address with the organizer's name, the service the backend's choice, in the person's app language with English as fallback, and the refund, event cancelled and place confirmed emails the other answers bring; S2 the test goes to the signed-in team member; the D-71 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-54 Messages Frontend Requirements]]: S1: three more automatic emails from the owner's answers (refund, event cancelled, place confirmed when access switches to Free RSVP); whether their wording is editable is open. For /frontend
