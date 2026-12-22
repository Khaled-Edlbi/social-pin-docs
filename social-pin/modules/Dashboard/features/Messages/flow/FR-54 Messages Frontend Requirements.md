---
id: FR-54
type: frontend-requirements
module: dashboard
feature: messages
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-128 Messages Story", "D-71 Event messages go by email only", "D-68 An event may have no end date", "D-75 Three team roles across all company events", "D-73 One downloadable event badge per registration", "F-39 Notifications", "F-59 Feedback & Certificates", "FR-46 Event Setup & Publishing Frontend Requirements", "FR-47 Tickets & Registration Frontend Requirements", "FR-48 Attendees Frontend Requirements", "FR-52 Event Settings & Templates Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Messages · Frontend Requirements

> Blocked by default until [[S-128 Messages Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-55 Messages]] · **Status:** Approved 2026-12-22 by khaled, brought to the approved S-128 and D-71 (three more automatic emails, the sender, the language, the test; approved 2026-12-22 by Omar Fostok) · **Story:** [[S-128 Messages Story]] · **Backend Integration:** [[Messages Backend Integration]]

Written by the **frontend** team, read by the backend: what the event's emails need (the automatic emails and their wording, reminders, emails the organizer writes, the thank-you, unsubscribing) and whether each need is met today. The screen is Organizer · Messages on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); it has no id in [[Screen Index]]. **Everything goes by email** ([[D-71 Event messages go by email only]]): nothing here uses the app's push notifications ([[F-39 Notifications]]). The server sends every email; the client only sets them up and reads counts. Nothing here exists yet, and the backend sends no event email.

## Per screen

### [Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages): automatic emails and their wording (S1, S2)

- Needs: the event's automatic emails: id (confirmation, change notice, on the waitlist, pending approval, declined, and the three the owner's answers add: **refund**, **event cancelled**, **place confirmed**), state (on; always on for the change notice; not used, with the reason, when the event's access does not need it), subject and message as the event has them, and whether they are Social Pin's wording or the organizer's.
- **Save wording** (subject, message), **Put back Social Pin's wording**, and **Send me a test** (to **the signed-in team member's own email**, never the company's, with the fill-ins filled from sample data; the client sends no address, [[D-71 Event messages go by email only]]).
- The refund, event cancelled and place confirmed emails are listed with Social Pin's wording; whether their wording can be edited is open on the story, so the server says per email whether it is editable and the client offers Save wording only where it is.
- The fill-ins the server replaces: {first name}, {event}, {ticket level}, {date and venue}. The client inserts them as text; the server rejects an unknown one.
- The confirmation's default wording names the pass in the app and the downloadable badge ([[D-73 One downloadable event badge per registration]]).
- The server sends them on its own when their moment comes: a registration or payment, a change of date, time or venue ([[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] S3), joining a waitlist, a request, a decline ([[FR-48 Attendees Frontend Requirements|FR-48]] S8, S9). Tightening access on a published event sends the change notice ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] S3). The **refund** email when a ticket is refunded and the registration cancelled ([[FR-48 Attendees Frontend Requirements|FR-48]] S6); the **event cancelled** email to everyone registered ([[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] S6, [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] S16); the **place confirmed** email to the people waiting when access switches to Free RSVP ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] S2).
- **Who it is from** and **the language** are the server's, nothing on screen: every email from a no-reply address with the organizer's name as the sender's name, the service the backend's choice; in the person's app language, English when none is set; the organizer's own wording sent as written ([[D-71 Event messages go by email only]]).
- Source today: not yet ([[S-128 Messages Story|S-128]] S1, S2).

### [Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages): reminders (S3)

- Needs: the event's start (date and time) for the line; the reminders: id, how long before (a number and days, hours or weeks), on or off, set for you or added by you, when it was or will be sent, and how many it was delivered to once sent. Switch one on or off; change its time; add one (how long, before the start).
- With no end date, reminders go only before the opening ([[D-68 An event may have no end date]]); the server refuses a reminder after it.
- Source today: not yet (S3).

### [Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages): send an email (S4)

- Needs: the groups to send to, each with its count of people who would receive it (unsubscribed people left out): everyone, each ticket level, checked in, not checked in. For an open event, the group is the people who tapped "I'm interested".
- Send: group, subject, message, now or at a time. The server enforces the daily limit (one a day before the event, three a day while it is on, one a day with no end date). **Every organizer email counts once, whoever it goes to**: one group counts the same as everyone; a scheduled email counts on the day it goes out ([[D-71 Event messages go by email only]]). It returns how much of today's limit is used ("{n} of 3 sent today") and when the next one can go.
- The sent and scheduled emails: text, group, when, delivered count (or scheduled). Never who opened, never who received.
- Source today: not yet (S4).

### [Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages): follow-up (S5)

- Needs: the thank-you on or off and when it goes (send on, after the end; for an event with no end date, when it is closed). It goes to everyone who checked in. The survey link it carries comes with [[F-59 Feedback & Certificates]], later; until then the thank-you goes without it, and "Edit the survey in Feedback" is not shown.
- Source today: not yet (S5).

### [Organizer · Messages](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgMessages): unsubscribe (S6)

- Needs: the number who unsubscribed from this event's emails. The line at the bottom of reminders, the thank-you and the organizer's emails is the server's and cannot be removed; the client shows it as text.
- The attendee's side: the unsubscribe link in the email, which stops this event's reminders, thank-you and organizer emails only, never the confirmation or a change notice, and keeps the registration. **It covers that event only**: the person still gets the emails of the organizer's other events (D-71). A page or an app screen that confirms it: the backend says which.
- Source today: not yet (S6).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The event's automatic emails (refund, event cancelled and place confirmed included): state, subject, message, whose wording, editable or not | — | ❌ | [[S-128 Messages Story\|S-128]] S1 |
| Save an automatic email's wording; put back the default | — | ❌ | S2 |
| Send me a test of an email, to the signed-in team member's own email | — | ❌ | S2, D-71 |
| The automatic emails sent by the server at their moment, from a no-reply address with the organizer's name, in the person's app language (English as fallback) | — | ❌ | S1, [[D-71 Event messages go by email only\|D-71]] |
| Reminders: list with delivered counts; add; change the time; switch on or off | — | ❌ | S3, [[D-68 An event may have no end date\|D-68]] |
| The groups with their counts (unsubscribed left out) | — | ❌ | S4 |
| Send or schedule an email to a group, within the daily limit; the limit used today | — | ❌ | S4, D-71 |
| The sent and scheduled emails with delivered counts | — | ❌ | S4 |
| The follow-up: on or off, send on | — | ❌ | S5 |
| The unsubscribed count; the unsubscribe link and its confirmation | — | ❌ | S6, D-71 |

## Behaviour expectations

- The client never sends an email and never counts recipients: every count and the daily limit come from the server.
- Refetch / realtime: none. The screen on open; the sent list and the limit after a send; delivered counts as of the last read.
- Send: one request in flight; the button reads "Send to {n} people" or "Schedule for {n} people" with the server's count, and is disabled when today's limit is used ("All 3 sent today. Pick a time tomorrow.").
- Unsaved wording: leaving an edited email asks first.
- Times: in the event's time zone, as the server returns them.
- Caching keys: `event:{id}:messages:automatic`, `event:{id}:messages:automatic:{emailId}`, `event:{id}:messages:reminders`, `event:{id}:messages:groups`, `event:{id}:messages:sent`, `event:{id}:messages:limit`, `event:{id}:messages:follow-up`, `event:{id}:messages:unsubscribed`.
- Privacy: delivered counts only; never opens, never names of who received or unsubscribed.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not the owner or staff of the event's team | to be defined by [[S-128 Messages Story\|S-128]] S1 | Back to the workspace chooser |
| 400 an empty subject or message, an unknown fill-in | to be defined by S2, S4 | The field's error under it |
| 429 today's limit reached | to be defined by S4 | "All 3 sent today. Pick a time tomorrow." and the next time it can go |
| 400 a scheduled time in the past, or after the opening for a reminder with no end date | to be defined by S3, S4 | The field's error under it |
| 409 switch off the change notice | to be defined by S1 | Refetch; it stays always on |
| network or 5xx | — | "This didn't load" · Try again; nothing is sent on a failed call |

## Blocked by

- No decision card. Answered on [[D-71 Event messages go by email only]]: the service and the no-reply sender, the language, the test's address. Open on [[S-128 Messages Story|S-128]]: whether the refund, event cancelled and place confirmed emails can have their wording edited (the editable flag above).
- The follow-up's survey link waits on [[F-59 Feedback & Certificates]] (later).

## Sign-off

- Approved by: — · on: —
- 2026-12-22 · still 📨 ready: S4 every organizer email counts once toward the limit, whoever it goes to; S6 unsubscribing covers that event only (D-71); the D-71 flag cleared
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-128 and D-71: S1 the refund, event cancelled and place confirmed emails, editable or not as the server says; the no-reply sender with the organizer's name and the app language with English fallback, the server's; S2 the test to the signed-in team member; the S-128 and D-71 flags cleared; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-128 · `/backend`
