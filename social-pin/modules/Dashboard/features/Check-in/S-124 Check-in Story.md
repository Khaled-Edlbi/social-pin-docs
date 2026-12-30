---
id: S-124
type: story
module: dashboard
feature: check-in
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-27
owner: "Omar Fostok"
depends: []
affects: ["F-51 Event Analytics & Reports"]
related: ["D-73 One downloadable event badge per registration", "D-75 Three team roles across all company events", "D-59 The badge code changes every 60 seconds", "D-43 An organizer sees only what the attendee gave at registration", "D-52 Each stand team member gets their own Event Ring and pass", "S-117 Operator Panel Story", "S-122 Attendees Story", "F-23 Events During", "S-119 Organizer Account & Team Story", "D-45 Each attendee owns their own Event Ring", "S-126 Event Settings & Templates Story", "S-125 Event Analytics & Reports Story"]
pending: []
created: 2026-12-04
updated: 2026-12-27
tags: [story, story/approved, module/dashboard, layer/business]
---

# Check-in · User Story

> ⚠ Affected by [[BD-50 Check-in Backend Delivery]] (2026-12-30): S3, S5 the entry control is on main (ca2d955): the scanner's events carry it and a guest-list event refuses a scan. S8 an event with entry None has no door at all yet, so no headcount. For /pm

> ⚠ Affected by [[BI-33 Check-in Backend Integration]] (2026-12-28): the door is on main. Open: S2, S10 it shows the name on the person's card, not the one they registered with (D-43); it still scans while staff have paused or taken down the event. For /pm

> ⚠ Affected by [[BD-50 Check-in Backend Delivery]] (2026-12-28): S2: which code does a person show at an open event with no registration? The pass needs a registration and the Pin badge is never used at the door. Held until answered. For /pm

**Feature:** [[F-50 Check-in]] · **Status:** Approved 2026-12-27 by Omar Fostok (S13 Exit scan added, S8's headcount kept when Entry is None; earlier approved 2026-12-22 by Omar Fostok; S1–S4 first approved 2026-12-04 by khaled; S5, S7, S8, S10 as the downloadable event badge, and S11 in; S2 and S3 brought to the owner's answers 2026-12-22; S6, S9, S12 later) · **Frontend Requirements:** [[FR-50 Check-in Frontend Requirements]] · **Backend Integration:** [[BI-33 Check-in Backend Integration]] · **Verified by:** [[QB-32 Check-in QA Backend]], [[Check-in QA Frontend]]

At the door, the organizer's door scanners point a laptop or phone camera at each attendee's event pass, the code the app shows that changes every 60 seconds ([[F-23 Events During]], s56), and let them in. The scan shows only the person's name and ticket; the organizer watches live counts of who has arrived. A door scanner's Dashboard is this screen and nothing else ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S6]]). The screens are Organizer · Check-in, Door scanner · phone and the camera-blocked state on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout). No check-in route exists yet.

**In the MVP:** S1 to S5, S7, S8, S10 (the downloadable event badge, [[D-73 One downloadable event badge per registration]]), S11 and S13 (Exit scan, at the client's request, 2026-12-23, decided by Omar Fostok). A door scanner has that one role on every event of the company and sees the check-in of today's events only ([[D-75 Three team roles across all company events]]). **Later** (Omar Fostok, 2026-12-22): S6 self check-in, S9 session check-in, S12 online join tracking.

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
- [ ] A second scan: **Already checked in** · "{name} came in at {time} through door {n}." The same result shows when a badge code was **used by someone else first**: the person at the door is told "Already checked in at {time}", and staff follow S11 ([[D-73 One downloadable event badge per registration]]).
- [ ] A pass of another event, or no pass: **Not for this event** · "This pass is for another event. Nothing about the person is shown."
- [ ] A stand team member's pass reads "Exhibitor · {company}" like a ticket level ([[D-52 Each stand team member gets their own Event Ring and pass]]).
- [ ] At an **open event with no registration**, scanning the person's code in the app checks them in and **gives them their Event Ring** there and then ([[D-45 Each attendee owns their own Event Ring]], [[S-122 Attendees Story|Attendees · S13]]).
- [ ] Nothing of the person's profile, Rings or connections is ever shown ([[D-43 An organizer sees only what the attendee gave at registration]]).
- [ ] The pass and its 60-second code are [[F-23 Events During]]'s; checking it at the door is not available yet.

### S3 · The door scanner's phone ([Door scanner · phone](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgScanner))

**As a** door scanner **I want** only the scanner on my phone **so that** I can work the door with one hand and see nothing I don't need.

Acceptance criteria:
- [ ] One screen, at phone width: "Door scanner", "Today · {door}", the event's name, **Sign out**.
- [ ] **The scanner types the door's name** on the scan screen ("Door 1", "VIP entrance") before scanning, and can change it; it is kept for that device and shows on each scan ("through {door}", S2) and on Latest at the door (S1). Nothing else sets it ([[D-75 Three team roles across all company events]]).
- [ ] **Checked in** and **Still to come**, the camera and the result (S2).
- [ ] The foot: "{name} · door scanner for {company}. You see the check-in of today's events only, and of each person only their name and ticket."
- [ ] A door scanner reaches no other screen of the Organizer Workspace, and only the events on today.
- [ ] **The role stays when an event's entry control is None or tick-off**: the person keeps the Door scanner role and, at that event, has nothing to scan; the screen says "No scanning at {event}: entry is {None | by guest list}." ([[D-75 Three team roles across all company events]]).
- [ ] Not available yet.

### S4 · When the camera is blocked ([Organizer · Event states](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgStates))

**As a** door scanner **I want** to know how to get the camera back **so that** the queue does not wait on me.

Acceptance criteria:
- [ ] "The camera is blocked" · "Allow this site to use the camera in your browser's settings, then try again." · **Try again**.

S5 to S12 come from the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#five-settings) research (2026-12-07): entry control becomes a setting of the event (None, guest-list tick-off, QR scan, self check-in), held by [[F-52 Event Settings & Templates]]. The QR scan of S1 to S4 is one of the four. A scan or a tick still shows only the name and ticket ([[D-43 An organizer sees only what the attendee gave at registration]]). No screens are designed for them yet.

### S5 · Guest-list tick-off

**As a** door person at a small event **I want** to find a name and mark it arrived **so that** I need no pass and no camera.

Acceptance criteria:
- [ ] When entry control is guest-list tick-off, Check-in shows the list with a search by name; **Arrived** marks the person checked in.
- [ ] The row shows the name and ticket only, as a scan does (S2).
- [ ] The counts of S1 move as people are ticked off.
- [ ] Not available yet.

### S6 · Self check-in · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer with no door staff **I want** attendees to check themselves in **so that** a meetup runs without anyone at the door.

Acceptance criteria:
- [ ] When entry control is self check-in, the organizer downloads one QR code for the door to print.
- [ ] An attendee scans it with the app and is checked in; someone not registered is told so and is not.
- [ ] The QR code works only during the event's hours.
- [ ] Not available yet.

### S7 · Walk-in registration

**As a** door person **I want** to register someone at the door, and charge them if needed **so that** people who turn up are not turned away.

Acceptance criteria:
- [ ] **Register a walk-in**: name, email, ticket level and the required questions; on a paid level, the payment at the door (simulated until Stripe, [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- [ ] The person is registered and checked in at once, and appears on Attendees ([[F-48 Attendees]]).
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S8 · Headcount for open events

**As an** organizer of an open event **I want** to count people in and out **so that** I know how many are inside without registering anyone.

Acceptance criteria:
- [ ] When entry control is None, Check-in shows a counter: **+1** in and **−1** out, and how many are inside now. **Check-in stays in the sidebar for this**: when Entry is None, Check-in keeps the open-event headcount (decided by Omar Fostok, 2026-12-27; [[S-126 Event Settings & Templates Story|Event Settings & Templates · S2]]).
- [ ] Several staff can count at once, at several doors; the total adds them up.
- [ ] It counts people, never names them.
- [ ] Not available yet.

### S9 · Session check-in · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** to record who attended which session **so that** certificates and reports reflect real attendance.

Acceptance criteria:
- [ ] At a room, a door scanner scans passes for a session, or the room shows a QR code attendees scan with the app (as S6).
- [ ] Session attendance shows per session in reports ([[F-51 Event Analytics & Reports]]).
- [ ] An option, off unless the organizer turns it on; it needs the agenda ([[F-46 Event Setup & Publishing]]).
- [ ] Not available yet.

### S10 · The downloadable event badge ([Organizer · Check-in](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgCheckin))

**As an** attendee **I want** a badge I can download, with a ticket code that does not change **so that** I get in at the door even from a screenshot or a printout; **and as a** door scanner **I want** the badge to let each person in once **so that** a copied badge does not get a second person in ([[D-73 One downloadable event badge per registration]]).

Acceptance criteria:
- [ ] **One badge per registration**, downloaded by the attendee in the app with their event pass ([[F-22 Events Before]]; the confirmation email says "You can also download your badge there.", [[F-55 Messages]]). It carries a **fixed ticket code** and only what the attendee gave at registration.
- [ ] The badge **downloads as an image** in the first release, to keep on the phone or print. **A wallet pass comes later** ([[D-73 One downloadable event badge per registration]]).
- [ ] It is used **only at the door**, for check-in; it is never the Pin badge, whose code changes every 60 seconds and is for connecting ([[D-59 The badge code changes every 60 seconds]]).
- [ ] Check-in reads both: "Door scanners point a laptop or phone camera at the attendee's pass in the app or at their downloaded badge. The code on the pass changes every 60 seconds; the ticket code on a badge stays the same. Either one lets a person in once." · "Point the camera at the pass or the badge".
- [ ] A valid badge: **Let in · {name}** ("{level} · let in with a badge"), as S2.
- [ ] A **second scan** of the same badge: **Already checked in** · "{name} came in at {time} through door {n}. A copied badge ends here too."
- [ ] A badge of a cancelled registration: **Ticket no longer valid** · "This registration was cancelled, so its badge stopped working."
- [ ] On in the Check-in and badges module when entry control is QR scan ([[F-52 Event Settings & Templates]]).
- [ ] Not available yet: no badge or ticket code is issued, and nothing checks one at the door.

### S11 · Undo a check-in

**As a** door scanner **I want** to reverse a mistaken check-in **so that** the counts and the list stay right.

Acceptance criteria:
- [ ] **Undo** on a row of Latest at the door (S1), or on the attendee, takes the person back to Not yet.
- [ ] **A badge code someone else used first** (S2, S10): staff **check the person's ID**, **undo the wrong check-in**, and **check the person in by name**: a search by name on Check-in, then **Check in** on the attendee, whatever the entry control ([[D-73 One downloadable event badge per registration]], answered 2026-12-22). The check-in by name shows on Latest at the door as "{level} · checked in by name".
- [ ] Each undo is recorded in the event's activity log once that log exists; it is later ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S12]]).
- [ ] Not available yet.

### S12 · Join tracking for online and hybrid events · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer of an online or hybrid event **I want** to see how many joined online next to how many came in **so that** I know the real attendance.

Acceptance criteria:
- [ ] Opening a session's join link from the app ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S14]]) counts as attending it; the event's first join counts as check-in.
- [ ] Check-in shows **Joined online** beside **Checked in at the venue**.
- [ ] Not available yet.

### S13 · Exit scan

> **In the MVP**, at the client's request (2026-12-23, decided by Omar Fostok). An option: the **Exit scan** module, which the organizer switches on, and which needs Entry control set to QR scan ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S4]]; decided by Omar Fostok, 2026-12-27). No screen is designed for it yet.

**As an** organizer of an event with QR entry **I want** people scanned out as they leave **so that** I know how many are inside now.

Acceptance criteria:
- [ ] **The door scanner switches the device between Entry and Exit** on the scan screen (S3); on Exit, a scan of the pass or the badge records the person as having left.
- [ ] **Someone scanned out can come back in** with the same pass or badge: their next Entry scan lets them in, not "Already checked in" (S2, S10).
- [ ] **Leaving does not end the Event Ring or event mode** for the person ([[D-45 Each attendee owns their own Event Ring]]).
- [ ] **The check-in screen shows how many are inside now and the latest to leave** (S1).
- [ ] An exit scan shows only the name and ticket, as an entry scan does ([[D-43 An organizer sees only what the attendee gave at registration]]).
- [ ] Not available yet.

## States and motion the design asks for

- State: the result panel changes with each scan (S2); the design's "Try a scan (prototype)" buttons stand in for real passes and are not part of the product.
- State: camera blocked (S4).
- Motion: none asked for.

## Rules the backend already enforces

None yet: no check-in work exists. The rules it must enforce: the door scanner role is what lets a team member scan ([[F-45 Organizer Account & Team]]); a pass older than 60 seconds lets nobody in; a scan returns only the name and ticket ([[F-50 Check-in]], product rules).

## Open questions

- Answered 2026-12-22 by Omar Fostok on [[D-75 Three team roles across all company events]]: the scanner types the door name on the scan screen (S3); the door scanner is a team role of its own, not the `EVENT_SCANNER` grant ([[S-117 Operator Panel Story|Operator Panel · S9]]); the role stays when entry control is None or tick-off (S3). For an open event the Event Ring is given at check-in (S2, [[D-45 Each attendee owns their own Event Ring]]).

## Log

- 2026-12-04 · written from Organizer · Check-in, Door scanner · phone and the camera-blocked state of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
- 2026-12-09 · S5 to S12 added from the Dynamic Event Model research: guest-list tick-off, self check-in, walk-ins, headcount, session check-in, badges, undo, online join tracking; new scope, so the story is back to draft for approval on khaled's word · `/pm`
- 2026-12-09 · flagged [[FR-50 Check-in Frontend Requirements]]: S5-S12 added (guest-list tick-off, self check-in, walk-ins, headcount, session check-in, badges, undo, online join tracking); the story is back to draft. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-50-check-in/S-124-dec-22-decisions` · updated to the 22 Dec decisions on Omar Fostok's word, from Organizer · Check-in: **S10 rewritten as the downloadable event badge** (D-73: fixed ticket code, one per registration, door only, "Already checked in" on a second scan, separate from the Pin badge); S6, S9, S12 marked later; S11's activity log noted as later; the D-73 and D-75 flags handled and cleared. New scope, waiting for approval · `/pm`
- 2026-12-22 · flagged [[FR-50 Check-in Frontend Requirements]]: 22 Dec decisions: S10 is now the downloadable event badge (fixed ticket code, door only, Already checked in on a second scan, Ticket no longer valid when cancelled); S6, S9, S12 later. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-50-check-in/S-124-dec-22-answers` · S10: the badge downloads as an image, a wallet pass later, from D-73's answer; the D-73 flag cleared; the status line reads approved. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-50-check-in/S-124-open-answers` · S2 and S11: a badge code someone else used first shows Already checked in; staff check ID, undo the wrong check-in and check the person in by name, whatever the entry control, from D-73's answer; the D-73 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · the owner's answers on D-75 folded in: S3 the scanner types the door's name on the scan screen, and the Door scanner role stays when entry control is None or tick-off; S2 at an open event the scan gives the person their Event Ring (D-45); the open questions answered; the D-75 flag cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-50 Check-in Frontend Requirements]]: S2 at an open event with no registration, the scan gives the person their Event Ring; S3 the door name typed on the scan screen, kept per device; the No scanning at {event} line when entry control is None or tick-off. For /frontend
- 2026-12-27 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-mvp` · S13 Exit scan added at the client's request (2026-12-23), decided by Omar Fostok: the door scanner switches the device between Entry and Exit; someone scanned out comes back in with the same pass or badge; leaving doesn't end the Event Ring or event mode; Check-in shows how many are inside now and the latest to leave; the Exit scan module needs QR scan (2026-12-27). S8: when Entry is None, Check-in keeps the open-event headcount (2026-12-27, the conflict with S-126 S2 fixed). Approved by Omar Fostok on his word · `/pm`
- 2026-12-27 · flagged [[FR-50 Check-in Frontend Requirements]]: S13 Exit scan added (client request 2026-12-23, decided by Omar Fostok): the scanner switches the device between Entry and Exit; someone scanned out comes back in with the same pass or badge; leaving doesn't end the Event Ring or event mode; Check-in shows inside now and the latest to leave; needs QR scan. S8: when Entry is None Check-in keeps the headcount (2026-12-27)