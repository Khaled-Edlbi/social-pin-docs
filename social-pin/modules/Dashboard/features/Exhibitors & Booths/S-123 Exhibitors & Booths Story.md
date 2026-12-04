---
id: S-123
type: story
module: dashboard
feature: exhibitors-booths
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
owner: "khaled"
depends: []
affects: ["F-51 Event Analytics & Reports", "F-23 Events During"]
related: ["D-52 Each stand team member gets their own Event Ring and pass", "D-51 A lead is someone who connected or met", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "F-15 Companies", "S-121 Tickets & Registration Story", "S-120 Event Setup & Publishing Story", "F-24 Exhibitor"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [story, story/approved, module/dashboard, layer/business]
---

# Exhibitors & Booths · User Story

**Feature:** [[F-49 Exhibitors & Booths]] · **Status:** Approved 2026-12-04 by khaled · **Frontend Requirements:** [[FR-49 Exhibitors & Booths Frontend Requirements]] · **Backend Integration:** [[Exhibitors & Booths Backend Integration]] · **Verified by:** [[Exhibitors & Booths QA Backend]], [[Exhibitors & Booths QA Frontend]]

The organizer brings exhibitors to an event: invites Social Pin companies with a paid or free booth, assigns their booths on the floor map, approves what each puts in the catalogue, sees who gets into each lounge, and asks every exhibitor for the files the event needs. The exhibitor's own tools stay in [[F-24 Exhibitor]], and what visitors see during the event (exhibitors list, floor map, catalogue, lounges) in [[F-23 Events During]] (s54, s55, s57, s58); this is the organizer's side of both. Each stand team member is registered as an exhibitor of the event, with their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]). The screens are Organizer · Exhibitors & booths and Exhibitor dialogs on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout). No backend route exists for any of it yet.

## Persona

The **owner** or a **staff** member of an organizer's events team, weeks before the event, filling Hall B with exhibitors (Alma Group, Northstar, Acme Studio, Bayt Robotics in the design) and checking that each is ready.

## Stories

### S1 · Exhibitors ([Organizer · Exhibitors & booths](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitors))

**As an** organizer **I want** every exhibitor of my event and where each stands **so that** I know who is ready and who I am waiting on.

Acceptance criteria:
- [ ] "Exhibitors and booths" · "Exhibitors are Social Pin companies. What they put in the catalogue shows in the app only after you approve it." · **Invite an exhibitor**.
- [ ] Tabs **Exhibitors**, **Floor map**, **Catalogue** (with "· {n} to review"), **Lounges**, **File requests** (with "· {n} missing"); count tiles above them.
- [ ] The table: Company (initial and name), Booth (for example "A1 · A2", or Not assigned), Stand team (a count), Booth payment (Paid · simulated, Free booth, Not paid yet), State (Invited, Setting up, Declined, and ready once set up).
- [ ] The stand team is the exhibitor's to manage in the app ([[F-24 Exhibitor]]); here it is a count.
- [ ] Not available yet: no route lists an event's exhibitors.

### S2 · Invite an exhibitor ([Organizer · Exhibitor dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitorDialogs))

**As an** organizer **I want** to invite a company to exhibit, with its booth terms **so that** it can accept and pay in the app.

Acceptance criteria:
- [ ] "Invite an exhibitor" · "The company's owner accepts in the app and pays the booth there. Then you assign the booth."
- [ ] **Company**: Social Pin companies, each with its website and owner ("cedarcloud.io · owner !nadim.h"); "Only Social Pin companies are listed. One without a business account sets one up in the app first." ([[F-15 Companies]].)
- [ ] **Paid booth** with **Booth price, incl. tax** ("Paid through the same checkout as tickets: simulated until Stripe is connected.", [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]), or **Free booth** ("A free booth skips payment: accepting is enough.").
- [ ] **Files to ask for**: the event's file requests to tick (S6).
- [ ] Cancel, **Send invitation**. The company shows as Invited until its owner accepts, then Setting up.
- [ ] The Exhibitor ticket level sends a company here rather than to a checkout ([[S-121 Tickets & Registration Story|Tickets & Registration · S1]]).
- [ ] Not available yet: no route invites an exhibitor; the exhibitor's side of the invitation is [[F-24 Exhibitor]]'s.

### S3 · Floor map and booths ([Organizer · Exhibitors & booths](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitors), [Organizer · Exhibitor dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitorDialogs))

**As an** organizer **I want** to draw each hall's booths and assign them **so that** visitors find every exhibitor on the app's map.

Acceptance criteria:
- [ ] The Floor map tab: the hall ("Hall B · {n} booths") with each booth marked Assigned (with its exhibitor) or Free; a booth is assigned to an exhibitor that has accepted, or freed again.
- [ ] **Edit halls and booths**: one tab per hall ("Hall A · 0 booths"), **+ Add a hall**; the hall's floor plan image ("Hall A has no plan yet. Drop the floor plan image here, then add its booths." / "Hall B · floor plan uploaded (hall-b.png). Drop a new image to replace it."); booths with **Booth** (its name) and **Size** (Single, Double); **+ Add booth**.
- [ ] The line under it: "Visitors search by booth, brand or hall on the app's map. It never shows where they are or how far a booth is."
- [ ] What is set here is what the app's floor map shows ([[F-23 Events During]], s57).
- [ ] Not available yet.

### S4 · Catalogue review ([Organizer · Exhibitors & booths](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitors), [Organizer · Exhibitor dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitorDialogs))

**As an** organizer **I want** to approve what each exhibitor puts in the catalogue **so that** only what I have checked reaches visitors.

Acceptance criteria:
- [ ] The Catalogue tab lists each item waiting for review: its title and a line (exhibitor, kind: product, talk or offer, and what it holds, for example "Loop · product · photo, price $249, 1 PDF").
- [ ] **Approve** → "Approved · shows in the app".
- [ ] **Send back** opens "Send back "{item}"?" with **What to change** · "{exhibitor} sees this in the app. It stays out of the catalogue until you approve it." Cancel, Send back → "Sent back to the exhibitor".
- [ ] An item shows in the app's catalogue ([[F-23 Events During]], s58) only once approved ([[F-49 Exhibitors & Booths]], product rules).
- [ ] Not available yet.

### S5 · Lounges ([Organizer · Exhibitors & booths](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitors))

**As an** organizer **I want** to see each lounge and who gets in **so that** the door and the app agree on it.

Acceptance criteria:
- [ ] The Lounges tab: each lounge with its name, when and where ("Both days · Level 2"), "Who gets in: {levels}" and how it is bought ("Not sold separately", or "Upgrade in the app: $100 from Visitor").
- [ ] Who gets in follows what each ticket level includes ([[S-121 Tickets & Registration Story|Tickets & Registration · S2]]).
- [ ] Not available yet.

### S6 · File requests ([Organizer · Exhibitors & booths](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitors))

**As an** organizer **I want** to ask every exhibitor for the same files and see who has sent them **so that** I can chase the missing ones before the event.

Acceptance criteria:
- [ ] The File requests tab: "What you ask every exhibitor for. Each one uploads its files in the app, from its booth screen, and they show here once uploaded." · **+ Ask for a file**.
- [ ] Each request: its name, kind and due date (for example "Logo for the floor map · PNG or SVG"), how many have sent it.
- [ ] A grid of exhibitors against requests: the file once uploaded, or Missing.
- [ ] "An exhibitor still at Invited is asked once it accepts."
- [ ] Not available yet: no route, and the exhibitor's upload in the app is [[F-24 Exhibitor]]'s.

## States and motion the design asks for

- State: the dialogs open over their screen, which dims behind it.
- State: a catalogue item just approved or sent back keeps its row with the result.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce: an exhibitor's catalogue item shows in the app only once approved ([[F-49 Exhibitors & Booths]]); each stand team member gets their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]); a lead is only someone who connected or met ([[D-51 A lead is someone who connected or met]], counted in [[F-51 Event Analytics & Reports]]).

## Open questions

- Who may add or change a lounge: the design shows the list only (S5).

## Log

- 2026-12-04 · written from Organizer · Exhibitors & booths and Exhibitor dialogs of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
