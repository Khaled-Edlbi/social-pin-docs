---
id: BD-55
type: backend-delivery
module: dashboard
feature: messages
status: in-progress
scope: feature
deployedTo: []
screens: []
depends: ["FR-54 Messages Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-128 Messages Story", "FR-54 Messages Frontend Requirements", "D-71 Event messages go by email only", "D-68 An event may have no end date", "D-54 The organizer refunds in full until the event starts", "D-70 Speakers without a Pin get a private invitation", "D-73 One downloadable event badge per registration", "BD-46 Event Setup & Publishing Backend Delivery", "BD-47 Tickets & Registration Backend Delivery", "BD-53 Event Settings & Templates Backend Delivery"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [backend-delivery, backend-delivery/in-progress, module/dashboard, layer/backend]
---

# 🟡 Messages · Backend Delivery

**Feature:** [[F-55 Messages]] · **Status:** In progress · **Integration guide:** [[Messages Backend Integration]] · **Requirements:** [[FR-54 Messages Frontend Requirements]] · **QA:** [[Messages QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. Work started 2026-12-22, after [[FR-54 Messages Frontend Requirements|FR-54]] was approved; nothing of this feature is on `main` yet, and the backend sends no email.

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** none yet.

**Code:** `EventSetupMailer` in `src/modules/event-setup/` is the place the speaker invitation and the event cancelled email are handed over; what stands behind it on `main` sends nothing.

## How it works

Not built. Every event message goes by email ([[D-71 Event messages go by email only]]).

### What exists

- No email service, no scheduler for messages, and nothing that sends: a refund, a cancelled event and a speaker's invitation tell nobody by email today.

### Gaps

Every row of [[FR-54 Messages Frontend Requirements|FR-54]]:

- S1, S2 · the automatic emails, their wording, putting it back, a test to the signed-in member → [[S-128 Messages Story|S-128]].
- S3 · the reminders. S4 · the organizer's emails, their groups, scheduling and the daily limit. S5 · the thank-you. S6 · unsubscribing and its count.
- **Waits on other work:** the waitlist, pending approval and declined emails have no moment to go until [[F-48 Attendees]] builds the waitlist and the approval queue; the survey link is [[F-59 Feedback & Certificates]]'s, later.
- **Open on S-128:** whether the refund, event cancelled and place confirmed emails can be edited.
- **For the owner:** a mail service to send through, with its sender address, has to be set up before any email leaves the server.
- The [[Messages Backend Integration]] note.

## Log

- 2026-12-22 · `in-progress`: work started on branch `dashboard/F-55/event-emails`; gaps listed against S-128 · `/backend`
