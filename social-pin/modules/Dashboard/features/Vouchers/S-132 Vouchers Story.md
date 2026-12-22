---
id: S-132
type: story
module: dashboard
feature: vouchers
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "Omar Fostok"
depends: []
affects: ["F-24 Exhibitor", "F-51 Event Analytics & Reports", "F-23 Events During"]
related: ["D-74 Exhibitors publish vouchers, staff scan them", "D-75 Three team roles across all company events", "S-131 Exhibitor Workspace Story", "S-123 Exhibitors & Booths Story", "S-126 Event Settings & Templates Story", "S-125 Event Analytics & Reports Story", "F-60 Exhibitor Workspace", "F-49 Exhibitors & Booths", "F-52 Event Settings & Templates"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Vouchers · User Story

> ⚠ Affected by [[D-74 Exhibitors publish vouchers, staff scan them]] (2026-12-22): A voucher ends no later than the event; a live voucher can't be edited, only ended and replaced; seen by registered people only; turning the module off hides them, counts stay in reports. For /pm

**Feature:** [[F-61 Vouchers]] · **Status:** Approved 2026-12-22 by Omar Fostok (written 2026-12-22 from the Dashboard design) · **Frontend Requirements:** [[FR-58 Vouchers Frontend Requirements]] · **Backend Integration:** [[Vouchers Backend Integration]] · **Verified by:** [[Vouchers QA Backend]], [[Vouchers QA Frontend]]

An exhibitor offers visitors something at its stand, a discount or a gift, as a **voucher** ([[D-74 Exhibitors publish vouchers, staff scan them]]). The exhibitor **publishes** it from its workspace and it **shows to visitors at once**, with no approval step; the **organizer can hide** any voucher. A visitor finds it when browsing exhibitors and can save it; to use it, **the exhibitor's staff scan the visitor's code**. The exhibitor sets **how many times each person can use it (once by default)** and may set a **total limit**. The **exhibitor pays** for what it gives; no money passes through Social Pin. Exhibitor and organizer see **counts only**, never who used a voucher. Vouchers are a module of the event ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S4]]). The screens are Booth and vouchers and On the day in the exhibitor's workspace, and Organizer · Vouchers, in the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6) (sample data: Loop, Orbit Pay, Kite AI, Acme Studio at TechSummit '26). No backend route exists for any of it yet.

**In the MVP:** S1 to S5. Leads and reports carry no voucher part on the design; the counts after the event are S4. Points built on visits and used vouchers are later (the design's note).

## Persona

- The **owner** of an exhibiting company, who decides the offer (Omar Taleb, Loop) ([[D-75 Three team roles across all company events]]).
- The exhibitor's **stand team**, who scan visitors' codes on the day.
- The **owner** or **staff** of the organizer's events team, who watches the vouchers at their event.

## Stories

### S1 · Publish a voucher ([Booth and vouchers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhBooth))

**As an** exhibitor **I want** to publish an offer for an event **so that** visitors come to our stand.

Acceptance criteria:
- [ ] **Publish a voucher** · "An offer for this event. It appears as soon as you publish it, and visitors find it when they browse exhibitors. {company} pays for the discount; no money goes through Social Pin."
- [ ] **Offer** (required), **Terms**, **Ends**, **Limit** (a total number of uses, optional: empty means no total), **Each person can use it**: **Once** (the default), **Up to {n} times**, **As often as they like**.
- [ ] **Publish the voucher**: it is live at once, with no approval step ([[D-74 Exhibitors publish vouchers, staff scan them]]).
- [ ] "Your stand team scans the visitor's code and the voucher is marked as used. The organizer sees counts and can hide a voucher; it then shows here as hidden."
- [ ] Only the company's owner publishes, edits or ends a voucher ([[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S11]]).
- [ ] Not available yet.

### S2 · The exhibitor's vouchers ([Booth and vouchers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhBooth))

**As an** exhibitor **I want** my vouchers with how they are doing **so that** I know which offer works.

Acceptance criteria:
- [ ] **Your vouchers**: each with its offer, "Ends {date} · {once per person | up to {n} times | as often as they like} · {n} saved · {n} used" and its state: **Live**, **Hidden by the organizer**, **Ended**, **Used up** (the total reached).
- [ ] **End now** stops a live voucher; it can no longer be used. A voucher is not deleted once it has been used: its counts stay.
- [ ] Counts only: never who saved or used it.
- [ ] Not available yet.

### S3 · Use a voucher at the stand ([On the day](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhDay))

**As a** member of the stand team **I want** to scan a visitor's code to mark their voucher used **so that** they get the offer once, as the voucher says.

Acceptance criteria:
- [ ] **Scan** · **Use a voucher**: "Scan a visitor's code … to mark their voucher as used." The code is the visitor's code in event mode ([[F-23 Events During]]); the app does the same ([[F-24 Exhibitor]]).
- [ ] The result: "Voucher used · {n} so far" with the offer; when the person has used it as often as allowed, "Already used" and nothing is counted; a hidden, ended or used-up voucher is refused with its reason.
- [ ] **No name**: the result never shows who the visitor is. The design's "Lina Haddad · 3 months free…" line is replaced by the offer and the count, as [[D-74 Exhibitors publish vouchers, staff scan them]] keeps the visitor's identity out of vouchers.
- [ ] When the company has more than one live voucher at the event, the scan asks which one.
- [ ] Any member of the company's team may scan (Owner, Staff, Door scanner).
- [ ] The **Vouchers used** tile: "{used} · Of {saved} saved".
- [ ] Not available yet.

### S4 · The organizer's view: hide a voucher ([Organizer · Vouchers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOffers))

**As an** organizer **I want** to see every voucher at my event and hide one that is wrong **so that** nothing misleading reaches visitors.

Acceptance criteria:
- [ ] "Vouchers" in the sidebar under Partners, when the module is on · "Offers that exhibitors publish for {event}. A voucher appears as soon as the exhibitor publishes it; you can hide one at any time."
- [ ] Tiles: **Vouchers showing** ("{n} hidden by you" or "None hidden"), **Used** ("Of {n} saved"), **Exhibitors with a voucher** ("Of {n}").
- [ ] **All vouchers**: voucher and its uses per person, exhibitor and booth, ends, saved, used, **Showing · hide** / **Hidden · show**. "Hide one if it is wrong or misleading. The exhibitor sees that you hid it." "You see counts, never who used what."
- [ ] A hidden voucher leaves the app at once and cannot be used; showing it again puts it back.
- [ ] **How it works** and **Who pays, and how often**, as the design says.
- [ ] The owner and staff of the events team hide and show ([[D-75 Three team roles across all company events]]).
- [ ] The design's **Visits to exhibitors** tile (scans at the booths) is the exhibitor scans of [[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S11]], counted for the event ([[S-125 Event Analytics & Reports Story|Event Analytics & Reports]]).
- [ ] Not available yet.

### S5 · Visitors find and save a voucher

**As a** visitor **I want** to see an exhibitor's vouchers and save the ones I like **so that** I remember to use them at the stand.

Acceptance criteria:
- [ ] In the app, an exhibitor's page and the exhibitors list show its live vouchers: offer, terms, ends, and how many times each person can use it ([[F-24 Exhibitor]], [[F-23 Events During]]).
- [ ] **Save** keeps a voucher in the visitor's event; saved counts are counts only.
- [ ] Using it is only by the stand team's scan (S3): a visitor cannot mark a voucher used themselves.
- [ ] Not available yet.

## States and motion the design asks for

- State: the voucher form before and after publishing; a voucher live, hidden, ended or used up (S1, S2).
- State: the scan result, used or already used (S3).
- State: a voucher hidden by the organizer, in both views (S2, S4).
- State: loading and couldn't-load as on every workspace screen.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-61 Vouchers]] and [[D-74 Exhibitors publish vouchers, staff scan them]]: live at once; hidden by the organizer cannot be used; used only by the stand team's scan; uses per person (once by default) and the optional total; no payment; counts only.

## Open questions

- Whether a voucher's end date may fall after the event (the design shows "Ends 31 Jan 2027" for a December event), and how it is used then, with no stand to scan at.
- Whether the exhibitor may edit a live voucher's offer or terms once people have saved it, or only end it.
- Whether a visitor who has not registered for the event can see an exhibitor's vouchers on the public event page.
- Whether an organizer can turn the Vouchers module off once vouchers have been used (and what happens to them).

## Log

- 2026-12-22 · `tickets/pm/M-10-dashboard/F-60-exhibitor-workspace/S-131-written` · written on Omar Fostok's word from Booth and vouchers and On the day of the exhibitor's workspace and Organizer · Vouchers of the Social Pin Dashboard design, to D-74: S1 publish, S2 the exhibitor's vouchers, S3 use at the stand (no name on the scan), S4 the organizer hides, S5 visitors find and save · `/pm`
