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
related: ["D-42 An organizer is an approved company", "F-42 Operator Panel", "F-15 Companies", "ND-54 Refund rules for paid tickets", "S-117 Operator Panel Story", "D-54 The organizer refunds in full until the event starts", "F-27 Payments & Orders", "D-68 An event may have no end date", "D-78 Licences in the first release", "F-62 Licences", "S-129 Licences Story"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Organizers & Events Oversight · User Story

**Feature:** [[F-44 Organizers & Events Oversight]] · **Status:** Approved 2026-12-22 by Omar Fostok (first approved 2026-12-04 by khaled; S4's event with no end date, S1–S2's licence model and S3's Licences list 2026-12-22) · **Frontend Requirements:** [[FR-44 Organizers & Events Oversight Frontend Requirements]] · **Backend Integration:** [[Organizers & Events Oversight Backend Integration]] · **Verified by:** [[Organizers & Events Oversight QA Backend]], [[Organizers & Events Oversight QA Frontend]]

Social Pin staff decide which companies may organize events and keep watch over the events that run. Since [[D-78 Licences in the first release]], a company organizes under an **Events manager licence**: it asks for one with a plan and its business details, and can make drafts at once; a super admin verifies the business and grants the licence, with a reason kept in the audit trail, or asks for more details. Publishing and payouts wait for that check ([[D-42 An organizer is an approved company]]). The licence screens themselves are [[S-129 Licences Story|Licences]], and their list takes the place of the Organizers tab; this story keeps the events oversight. Staff can pause any published event or take it down for good, with a reason the organizer receives. The screens are Admin · Organizers and Admin · Events on the Admin Console page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-admin) (sample data throughout). No backend route exists for any of it yet.

## Persona

A **super admin** (Sam Khoury) who verifies businesses, grants licences and watches over events, and an **operator** (Rana Itani), who reads the licence requests and may pause events but may not verify, grant or decline ([[S-117 Operator Panel Story|Operator Panel · S8]]). Both work in the Admin Console beside Accounts, Roles and the Audit trail ([[F-42 Operator Panel]]).

## Stories

### S1 · Licence requests and business verification ([Admin · Licences](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminLicences))

**As a** super admin **I want** to check the business behind each company that asks for a licence **so that** only real companies publish events and take payouts on Social Pin.

Acceptance criteria:
- [ ] A company no longer asks to be approved as an organizer: it **asks for a licence** with a plan and its business details (legal name, registration number, country, website), and can make drafts at once ([[S-129 Licences Story|Licences · S1]], [[D-78 Licences in the first release]]). A company can never verify itself or grant itself a licence.
- [ ] Staff see each request with the plan asked for, the business details, "Owner {Pin name} · {website} · {n} members" and how many drafts it has ([[S-129 Licences Story|Licences · S7–S8]]).
- [ ] **Grant** the licence, with the plan or limits made by staff and a reason kept in the audit trail; **Verify** the business, which lets the company publish and be paid out; **Ask for more details**, a message the owner reads on the licence screen; **Decline** the request, with a reason kept for staff. Payment is arranged outside the app in the first release.
- [ ] The owner is told in the app after each; the company's licence screen shows where the request and the check stand ([[S-129 Licences Story|Licences · S5]]).
- [ ] Only a super admin grants, verifies, asks or declines; an operator reads. The server refuses any other role, whatever the screen shows.
- [ ] Each grant, verification, ask and decline is an audit entry with the staff member's name and reason, written with the change ([[S-117 Operator Panel Story|Operator Panel · S10]]).
- [ ] Requests waiting to be granted or verified appear under **Waiting on staff** on Overview ([[S-117 Operator Panel Story|Operator Panel · S1]]).
- [ ] The design's **Requests** and **Declined** tabs on Admin · Organizers, with Approve, Decline and Undo, are replaced by the Licences screen and not built.
- [ ] Not available yet: no route lists, grants or verifies licence requests.

### S2 · Grant a licence without a request ([Admin · Licences](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminLicences))

**As a** super admin **I want** to grant a licence to a company that has not asked in the app **so that** a partner we already know can start at once.

Acceptance criteria:
- [ ] **Grant a licence** finds the company by Pin name and takes the plan or limits, the end date and a reason kept in the audit trail; **Business already verified** lets it publish at once, otherwise it waits for verification ([[S-129 Licences Story|Licences · S9]]).
- [ ] A company that already holds a licence cannot be granted a second one: one licence per company.
- [ ] This replaces **Make a company an organizer** on Admin · Dialogs, which is not built.
- [ ] Super admin only, as S1, with an audit entry.
- [ ] Not available yet: no route.

### S3 · Organizers are the Licences list ([Admin · Licences](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-AdminLicences))

**As a** super admin **I want** the companies that run events in one list, with a way to stop one **so that** I know who organizes and can act on a problem.

Acceptance criteria:
- [ ] The **Licences list** of [[S-129 Licences Story|Licences · S7]] takes the place of the design's **Organizers** tab on Admin · Organizers, which is not built: a company organizes when it holds a licence ([[D-78 Licences in the first release]]).
- [ ] **Stop organizing** becomes **Suspend the licence** ([[S-129 Licences Story|Licences · S11]]), with a reason kept in the audit trail and sent to the owner.
- [ ] A suspended licence works like an ended one: the company's **drafts stay**, its **live events run to their end**, and **nothing new is published** until staff lift the suspension.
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
- [ ] The **Organizers** and **Published events** tiles of [[S-117 Operator Panel Story|Operator Panel · S1]] show the counts of S3 and S4: Organizers counts the companies with a live licence.
- [ ] Counts only, like every other tile.
- [ ] Not available yet: `GET /admin/stats` does not return them.

## States and motion the design asks for

- State: each confirmation opens over its screen, which dims behind it.
- State: an operator sees the licence requests without Grant, Verify, Ask for more details or Decline.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-44 Organizers & Events Oversight]] (only staff grant a licence and verify a business; a company cannot grant itself a licence; staff may pause or take down any event) and [[F-62 Licences]].

## Open questions

- [[ND-54 Refund rules for paid tickets]]: decided 2026-12-04 as [[D-54 The organizer refunds in full until the event starts]]: a take-down refunds every paid order in full, automatically (S4).
- What a company's request asks for: answered by [[D-78 Licences in the first release]] (a plan and the legal name, registration number, country and website).
- S3: answered 2026-12-22 on [[D-78 Licences in the first release]]: the Licences list replaces the Organizers tab; Stop organizing becomes suspending the licence, which works like expiry (drafts stay, live events run to their end, nothing new is published).

## Log

- 2026-12-04 · written from the Admin · Organizers, Events, Dialogs and Overview screens of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
- 2026-12-04 · S4: a take-down refunds every paid order in full, automatically, from [[D-54 The organizer refunds in full until the event starts]] · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-44-organizers-oversight/S-118-dec-22-answers` · S4: an event with no end date shows "Since {date} · no end date" in Dates, open until its organizer closes it, from [[D-68 An event may have no end date]]; the D-68 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-44 Organizers & Events Oversight Frontend Requirements]]: S4: an event with no end date shows 'Since {date} · no end date' in Dates and stays open in the list until its organizer closes it (D-68). For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-written` · S1–S2 to the licence model of [[D-78 Licences in the first release]]: S1 is licence requests and business verification (grant, verify, ask for more details, decline) in place of approving organizer requests; S2 grants a licence without a request in place of making a company an organizer; the licence screens are [[S-129 Licences Story]]; the D-78 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-44 Organizers & Events Oversight Frontend Requirements]]: S1-S2 follow the licence model (D-78): staff grant, verify, ask for more details or decline licence requests, and grant a licence without a request, in place of Approve, Decline and Make a company an organizer; the licence screens are S-129. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · S3 from the owner's answers on [[D-78 Licences in the first release]]: the Licences list replaces the Organizers tab, Stop organizing becomes suspending the licence, which works like expiry; S5's Organizers tile counts companies with a live licence; the D-78 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
