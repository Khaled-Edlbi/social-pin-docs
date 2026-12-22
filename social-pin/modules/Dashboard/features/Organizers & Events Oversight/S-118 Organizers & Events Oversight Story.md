---
id: S-118
type: story
module: dashboard
feature: organizers-oversight
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "khaled"
depends: []
affects: ["F-45 Organizer Account & Team", "F-46 Event Setup & Publishing"]
related: ["D-42 An organizer is an approved company", "F-42 Operator Panel", "F-15 Companies", "ND-54 Refund rules for paid tickets", "S-117 Operator Panel Story", "D-54 The organizer refunds in full until the event starts", "F-27 Payments & Orders", "D-68 An event may have no end date"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Organizers & Events Oversight · User Story

> ⚠ Affected by [[D-78 Licences in the first release]] (2026-12-22): S1-S2: the licence replaces the approval of a company; staff verify the business and grant a licence (plan, reason in the audit trail) in place of approving a request or making a company an organizer (F-62). For /pm

**Feature:** [[F-44 Organizers & Events Oversight]] · **Status:** Approved 2026-12-22 by Omar Fostok (first approved 2026-12-04 by khaled; S4's event with no end date 2026-12-22) · **Frontend Requirements:** [[FR-44 Organizers & Events Oversight Frontend Requirements]] · **Backend Integration:** [[Organizers & Events Oversight Backend Integration]] · **Verified by:** [[Organizers & Events Oversight QA Backend]], [[Organizers & Events Oversight QA Frontend]]

Social Pin staff decide which companies may organize events and keep watch over the events that run. A company asks to organize from the Dashboard or the app; a super admin approves or declines the request, or makes a company an organizer without one. Staff can pause any published event or take it down for good, with a reason the organizer receives. Nothing in the Organizer Workspace starts before the approval ([[D-42 An organizer is an approved company]]). The screens are Admin · Organizers and Admin · Events on the Admin Console page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-admin) (sample data throughout). No backend route exists for any of it yet.

## Persona

A **super admin** (Sam Khoury) who approves organizers and watches over events, and an **operator** (Rana Itani), who reads the requests and may pause events but may not approve, decline or make an organizer ([[S-117 Operator Panel Story|Operator Panel · S8]]). Both work in the Admin Console beside Accounts, Roles and the Audit trail ([[F-42 Operator Panel]]).

## Stories

### S1 · Organizer requests ([Admin · Organizers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminOrganizers))

**As a** super admin **I want** to review each company that asks to organize events **so that** only real companies run events on Social Pin.

Acceptance criteria:
- [ ] Heading line: "Only a company staff have approved can create events (D-42). A company can never approve itself." Tabs **Requests**, **Organizers**, **Declined**, each with its count.
- [ ] A request shows the company's initial and name; "Owner {Pin name} · company since {month year} · {n} members · website {domain}"; the company's note in quotes, when it gave one; "Asked {date}".
- [ ] **Approve** and **Decline** on each request. After either, the card reads "Approved · they can create events" or "Declined · they may ask again", with **Undo** until the screen is left.
- [ ] Approving lets the company into the Organizer Workspace: it reads Approved on its request ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S5]]) and on its company in the app.
- [ ] Declining keeps a reason for staff; the Declined tab lists it ("Bright Fairs · declined 29 Nov by Sam Khoury: “No website or company details yet.” The company may ask again."). The company sees only that it was not approved and may ask again.
- [ ] Only a super admin sees Approve, Decline and Undo; an operator reads the requests. The server refuses any other role, whatever the screen shows.
- [ ] Each approval and decline is an audit entry (`organizer.approve`, and the same for a decline), written with the change ([[S-117 Operator Panel Story|Operator Panel · S10]]).
- [ ] The requests also appear under **Waiting on staff** on Overview ([[S-117 Operator Panel Story|Operator Panel · S1]]).
- [ ] Not available yet: no route lists, approves or declines requests ([[F-42 Operator Panel]] has none for organizers).

### S2 · Make a company an organizer ([Admin · Dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminDialogs))

**As a** super admin **I want** to make a company an organizer without a request **so that** a partner we already know can start at once.

Acceptance criteria:
- [ ] **Make a company an organizer** on Organizers opens the dialog: "No request needed. The company reads Approved in the app."
- [ ] **Company name or website** finds Social Pin companies by name or website, each with its initial, name and a line; a company that already organizes reads "Already an organizer since {date}" and cannot be picked.
- [ ] "Make {company} an organizer" approves it as S1 would, with an audit entry; Cancel closes the dialog.
- [ ] Super admin only, as S1.
- [ ] Not available yet: no route.

### S3 · Organizers ([Admin · Organizers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminOrganizers))

**As a** super admin **I want** the list of approved organizers **so that** I know who runs events and can stop one.

Acceptance criteria:
- [ ] The Organizers tab: Company, Approved (the date and the staff member who approved), Events (how many), Actions.
- [ ] **Stop organizing** on a row. What it does to the company's draft and published events is not decided yet (Open questions); until then it is not built.
- [ ] Not available yet: no route.

### S4 · Events oversight ([Admin · Events](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminEvents))

**As a** member of staff **I want** to pause or take down any published event **so that** an event that breaks the rules leaves the app at once.

Acceptance criteria:
- [ ] Heading line: "Every published event on Social Pin. Staff can pause one (it leaves the app until resumed) or take it down for good. Drafts stay with their organizer."
- [ ] Tiles: Published, Paused, Taken down, Ended this year.
- [ ] The table: Event (name and place), Organizer, Dates, Registrations (a count), State (Published, Paused by staff, Taken down), Actions. Drafts are never listed.
- [ ] An event with no end date shows in Dates as **"Since {date} · no end date"** and stays in the list as open until its organizer closes it ([[D-68 An event may have no end date]]); once closed, Dates shows its start and the day it closed.
- [ ] **Pause** asks "Pause {event}?": "It leaves the Events tab and its page until you resume it. People who registered keep their tickets." **Pause event**, Cancel.
- [ ] **Resume** on a paused event brings it back to the app.
- [ ] **Take down** asks "Take down {event}?": "It leaves the app for good. Registered people are told it was cancelled. The organizer keeps their reports." **Take it down**, Cancel. A taken-down event offers no action.
- [ ] A take-down refunds **every paid order** of the event **in full, automatically**; the dialog says so in place of the design's "What happens to paid orders waits on the refund rules, not decided yet." Until Stripe is connected the refunds are simulated and marked so ([[D-54 The organizer refunds in full until the event starts]], [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- [ ] Both ask for a **Reason, sent to the organizer and kept in the audit trail**. The organizer sees it on every screen of the event ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S7]]).
- [ ] Each pause, resume and take-down is an audit entry (`event.pause` and its siblings).
- [ ] A paused event appears under **Waiting on staff** on Overview.
- [ ] Not available yet: no route lists every event or pauses, resumes or takes one down. The automatic refund on a take-down is [[F-27 Payments & Orders]]'s, and it is not built ([[BD-27 Payments & Orders Backend Delivery]]).

### S5 · Counts on Overview ([Admin · Overview](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminOverview))

**As a** member of staff **I want** the number of organizers and published events among the platform totals **so that** I see the events side of Social Pin at a glance.

Acceptance criteria:
- [ ] The **Organizers** and **Published events** tiles of [[S-117 Operator Panel Story|Operator Panel · S1]] show the counts of S3 and S4.
- [ ] Counts only, like every other tile.
- [ ] Not available yet: `GET /admin/stats` does not return them.

## States and motion the design asks for

- State: each confirmation opens over its screen, which dims behind it.
- State: a request just approved or declined keeps its card with the result and Undo until the screen is left.
- State: an operator sees the requests without Approve, Decline or Make an organizer.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-44 Organizers & Events Oversight]] (only staff approve; a company cannot make itself an organizer; staff may pause or take down any event).

## Open questions

- [[ND-54 Refund rules for paid tickets]]: decided 2026-12-04 as [[D-54 The organizer refunds in full until the event starts]]: a take-down refunds every paid order in full, automatically (S4).
- What **Stop organizing** does to a company's draft and published events (S3).
- What a company's request asks for, and any proof beyond the website domain: still open on [[D-42 An organizer is an approved company]].

## Log

- 2026-12-04 · written from the Admin · Organizers, Events, Dialogs and Overview screens of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
- 2026-12-04 · S4: a take-down refunds every paid order in full, automatically, from [[D-54 The organizer refunds in full until the event starts]] · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-44-organizers-oversight/S-118-dec-22-answers` · S4: an event with no end date shows "Since {date} · no end date" in Dates, open until its organizer closes it, from [[D-68 An event may have no end date]]; the D-68 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-44 Organizers & Events Oversight Frontend Requirements]]: S4: an event with no end date shows 'Since {date} · no end date' in Dates and stays open in the list until its organizer closes it (D-68). For /frontend
