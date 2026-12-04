---
id: S-124
type: story
module: dashboard
feature: check-in
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
owner: "khaled"
depends: []
affects: ["F-51 Event Analytics & Reports"]
related: ["D-43 An organizer sees only what the attendee gave at registration", "D-52 Each stand team member gets their own Event Ring and pass", "S-117 Operator Panel Story", "S-122 Attendees Story", "F-23 Events During", "S-119 Organizer Account & Team Story"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [story, story/approved, module/dashboard, layer/business]
---

# Check-in · User Story

**Feature:** [[F-50 Check-in]] · **Status:** Approved 2026-12-04 by khaled · **Frontend Requirements:** [[FR-50 Check-in Frontend Requirements]] · **Backend Integration:** [[Check-in Backend Integration]] · **Verified by:** [[Check-in QA Backend]], [[Check-in QA Frontend]]

At the door, the organizer's door scanners point a laptop or phone camera at each attendee's event pass, the code the app shows that changes every 60 seconds ([[F-23 Events During]], s56), and let them in. The scan shows only the person's name and ticket; the organizer watches live counts of who has arrived. A door scanner's Dashboard is this screen and nothing else ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S6]]). The screens are Organizer · Check-in, Door scanner · phone and the camera-blocked state on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout). No check-in route exists yet.

## Persona

A **door scanner** (Maya Fares, on her phone at door 1) or a **staff** member at a laptop, on the day of the event, with a queue in front of them; and the **owner** watching arrivals from the desk.

## Stories

### S1 · The check-in screen ([Organizer · Check-in](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgCheckin))

**As an** organizer **I want** live counts of who has arrived and the latest people through the door **so that** I can staff the doors and spot a problem as it happens.

Acceptance criteria:
- [ ] "Check-in" · "Door scanners point a laptop or phone camera at the attendee's event pass. The code on the pass changes every 60 seconds, so a screenshot never gets anyone in."
- [ ] Tiles: **Checked in**, **Still to come**, **Last 15 minutes**, **Doors open** (with how many scanners are working, "2 scanners").
- [ ] The camera ("Point the camera at the pass") and the result of the last scan (S2).
- [ ] **Latest at the door**: one row per scan, newest first, with the name (when shown), what happened ("Community pass · let in", "Expired code · Asked them to reopen the pass", "Already checked in at 09:12") and the time.
- [ ] The counts move as scans come in, at every door.
- [ ] Not available yet: no route records a check-in or returns the counts.

### S2 · What a scan shows ([Organizer · Check-in](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgCheckin), [Door scanner · phone](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgScanner))

**As a** door scanner **I want** a clear answer on each pass **so that** I let in the right people quickly.

Acceptance criteria:
- [ ] Before a scan: **Ready to scan** · "The result shows here: their name, ticket and level, nothing else."
- [ ] A valid pass: **Let in · {name}**, with the level and what it includes ("VIP · both days, VIP lounge, workshops"). The attendee is checked in, and Attendees shows when ([[S-122 Attendees Story|Attendees · S1]]).
- [ ] An old code: **Code expired** · "This pass code is more than 60 seconds old. Ask them to open their pass in the app." Nobody is checked in.
- [ ] A second scan: **Already checked in** · "{name} came in at {time} through door {n}."
- [ ] A pass of another event, or no pass: **Not for this event** · "This pass is for another event. Nothing about the person is shown."
- [ ] A stand team member's pass reads "Exhibitor · {company}" like a ticket level ([[D-52 Each stand team member gets their own Event Ring and pass]]).
- [ ] Nothing of the person's profile, Rings or connections is ever shown ([[D-43 An organizer sees only what the attendee gave at registration]]).
- [ ] The pass and its 60-second code are [[F-23 Events During]]'s; checking it at the door is not available yet.

### S3 · The door scanner's phone ([Door scanner · phone](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgScanner))

**As a** door scanner **I want** only the scanner on my phone **so that** I can work the door with one hand and see nothing I don't need.

Acceptance criteria:
- [ ] One screen, at phone width: "Door scanner", "Today · door {n}", the event's name, **Sign out**.
- [ ] **Checked in** and **Still to come**, the camera and the result (S2).
- [ ] The foot: "{name} · door scanner for {company}. You see the check-in of today's events only, and of each person only their name and ticket."
- [ ] A door scanner reaches no other screen of the Organizer Workspace, and only the events on today.
- [ ] Not available yet.

### S4 · When the camera is blocked ([Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates))

**As a** door scanner **I want** to know how to get the camera back **so that** the queue does not wait on me.

Acceptance criteria:
- [ ] "The camera is blocked" · "Allow this site to use the camera in your browser's settings, then try again." · **Try again**.

## States and motion the design asks for

- State: the result panel changes with each scan (S2); the design's "Try a scan (prototype)" buttons stand in for real passes and are not part of the product.
- State: camera blocked (S4).
- Motion: none asked for.

## Rules the backend already enforces

None yet: no check-in work exists. The rules it must enforce: the door scanner role is what lets a team member scan ([[F-45 Organizer Account & Team]]); a pass older than 60 seconds lets nobody in; a scan returns only the name and ticket ([[F-50 Check-in]], product rules).

## Open questions

- Where a scanner's door number ("door 1") is set: the design shows it, nothing sets it.
- Whether the door scanner role is the `EVENT_SCANNER` scoped grant ([[S-117 Operator Panel Story|Operator Panel · S9]]): open with [[S-119 Organizer Account & Team Story]].

## Log

- 2026-12-04 · written from Organizer · Check-in, Door scanner · phone and the camera-blocked state of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
