---
id: S-123
type: story
module: dashboard
feature: exhibitors-booths
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "khaled"
depends: []
affects: ["F-51 Event Analytics & Reports", "F-23 Events During"]
related: ["D-52 Each stand team member gets their own Event Ring and pass", "D-51 A lead is someone who connected or met", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "F-15 Companies", "S-121 Tickets & Registration Story", "S-120 Event Setup & Publishing Story", "F-24 Exhibitor", "D-74 Exhibitors publish vouchers, staff scan them", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "F-60 Exhibitor Workspace", "S-131 Exhibitor Workspace Story", "F-61 Vouchers", "S-132 Vouchers Story", "S-129 Licences Story"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Exhibitors & Booths · User Story

**Feature:** [[F-49 Exhibitors & Booths]] · **Status:** Approved 2026-12-22 by Omar Fostok (S1–S6 first approved 2026-12-04 by khaled, brought to the licence limits, vouchers and the owner's answers 2026-12-22; S7–S17 added 2026-12-09; S14's enquiries and S15 later) · **Frontend Requirements:** [[FR-49 Exhibitors & Booths Frontend Requirements]] · **Backend Integration:** [[Exhibitors & Booths Backend Integration]] · **Verified by:** [[Exhibitors & Booths QA Backend]], [[Exhibitors & Booths QA Frontend]]

The organizer brings exhibitors to an event: invites Social Pin companies with a paid or free booth, assigns their booths on the floor map, approves what each puts in the catalogue, sees who gets into each lounge, and asks every exhibitor for the files the event needs. The exhibitor's own tools stay in [[F-24 Exhibitor]] in the app and in its web workspace, [[F-60 Exhibitor Workspace]] ([[S-131 Exhibitor Workspace Story]]); exhibitors' vouchers, and the organizer's view that hides one, are [[F-61 Vouchers]] ([[S-132 Vouchers Story]], [[D-74 Exhibitors publish vouchers, staff scan them]]); what visitors see during the event (exhibitors list, floor map, catalogue, lounges) in [[F-23 Events During]] (s54, s55, s57, s58); this is the organizer's side of both. Each stand team member is registered as an exhibitor of the event, with their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]). Exhibitors count on the organizer's licence: it sets how many the company may have across its events ([[D-78 Licences in the first release]], [[S-129 Licences Story|Licences · S2–S3]]). The screens are Organizer · Exhibitors & booths and Exhibitor dialogs on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout). No backend route exists for any of it yet.

## Persona

The **owner** or a **staff** member of an organizer's events team, weeks before the event, filling Hall B with exhibitors (Alma Group, Northstar, Acme Studio, Bayt Robotics in the design) and checking that each is ready.

## Stories

### S1 · Exhibitors ([Organizer · Exhibitors & booths](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitors))

**As an** organizer **I want** every exhibitor of my event and where each stands **so that** I know who is ready and who I am waiting on.

Acceptance criteria:
- [ ] "Exhibitors and booths" · "Exhibitors are Social Pin companies. What they put in the catalogue shows in the app only after you approve it." · **Invite an exhibitor**.
- [ ] Tabs **Exhibitors**, **Floor map**, **Catalogue** (with "· {n} to review"), **Lounges**, **File requests** (with "· {n} missing"); count tiles above them.
- [ ] The table: Company (initial and name), Booth (for example "A1 · A2", or Not assigned), Stand team (a count), Booth payment (Paid · simulated, Free booth, Not paid yet), State (Invited, Setting up, Declined, and ready once set up).
- [ ] The stand team is the exhibitor's to manage, in the app ([[F-24 Exhibitor]]) or its workspace ([[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S7]]); here it is a count.
- [ ] The exhibitors' vouchers are on their own screen, Organizer · Vouchers ([[S-132 Vouchers Story|Vouchers · S4]]), not on this one.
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
- [ ] **The licence's exhibitor limit** ([[D-78 Licences in the first release]]): an exhibitor counts once it accepts. Once the limit is reached, **an invitation can't be accepted**: the company is told the event can't take more exhibitors now, and **the organizer is told** in the Dashboard ("{company} couldn't accept: your licence's exhibitor limit is reached.") with a link to the licence ([[S-129 Licences Story|Licences · S3–S4]]). The owner is warned at 80% and 100%.
- [ ] Not available yet: no route invites an exhibitor; the exhibitor's side of the invitation is [[F-24 Exhibitor]]'s and [[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S3]]'s.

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
- [ ] **Products live at company level** and are reused across the company's events; the review is per event: approving one here shows it at this event only, and an exhibitor who edits an approved product sends it back for review at each event that shows it ([[D-51 A lead is someone who connected or met]], *Answered since*; [[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S6, S9]]).
- [ ] Not available yet.

### S5 · Lounges ([Organizer · Exhibitors & booths](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitors))

**As an** organizer **I want** to set up each lounge and see who gets in **so that** the door and the app agree on it.

Acceptance criteria:
- [ ] The Lounges tab: each lounge with its name, when and where ("Both days · Level 2"), "Who gets in: {levels}" and how it is bought ("Not sold separately", or "Upgrade in the app: $100 from Visitor").
- [ ] **+ Add a lounge**, and **Edit** or **Remove** on each: name, days, place, the ticket levels that get in. The organizer's **Owner** and **Staff** add and change lounges; a Door scanner does not ([[D-75 Three team roles across all company events]]).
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

S7 to S17 come from the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#flows) research (2026-12-07): trade-show tools that Swapcard, Cvent and the SGI Mena show app offer, and a product catalogue visitors can browse. The exhibitor's own web area (profile, catalogue, stand team, tasks) is [[F-60 Exhibitor Workspace]] ([[S-131 Exhibitor Workspace Story]]), which already counts on applications (S7), booth packages and picking a booth (S8), staff passes (S10), sectors (S13) and profile completeness (S16); this is the organizer's side. No organizer screens are designed for them yet. **S14's enquiries and S15 are later** (Omar Fostok, 2026-12-22).

### S7 · Exhibitor applications

**As an** organizer **I want** companies to apply for a booth **so that** I am not limited to the ones I invite.

Acceptance criteria:
- [ ] A share link where a Social Pin company asks to exhibit, with the questions the organizer sets and the booth package it wants (S8).
- [ ] An **Applications** filter on Exhibitors (S1): **Approve** (the company becomes Invited, as S2) or **Decline**, with a reason the company sees.
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S8 · Booth packages

**As an** organizer **I want** to define booth types and prices **so that** exhibitors choose a package and a free booth themselves.

Acceptance criteria:
- [ ] A package has a name, a price (or free), a booth size, the number of stand team passes it includes (S10) and what else it includes (featured products, S15; meeting slots).
- [ ] An invitation (S2) or an approved application (S7) names the package.
- [ ] The exhibitor picks a free booth of the package's size on the floor map (S3); the organizer can still move it.
- [ ] Paid through the same checkout as tickets, simulated until Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- [ ] Not available yet.

### S9 · Exhibitor task list

**As an** organizer **I want** to set tasks with deadlines for every exhibitor **so that** I see who is ready without chasing each one.

Acceptance criteria:
- [ ] A task has a name, a deadline and what done means: a file uploaded (as S6), a form answered, or a box ticked by the exhibitor.
- [ ] A grid of exhibitors against tasks, as S6, with overdue ones marked.
- [ ] Reminders go out on their own before and after a deadline.
- [ ] File requests (S6) become one kind of task.
- [ ] Not available yet.

### S10 · Booth staff passes

**As an** organizer **I want** to give each exhibitor a number of stand team passes **so that** a booth does not bring fifty people on one package.

Acceptance criteria:
- [ ] Each exhibitor has a number of passes, from its package (S8) or set by hand.
- [ ] The exhibitor assigns them to its stand team in the app ([[F-24 Exhibitor]]); each member is registered as an exhibitor with their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]).
- [ ] Exhibitors (S1) shows passes used against passes given.
- [ ] Not available yet.

### S11 · Pavilions

**As an** organizer of an international show **I want** to group exhibitors under one banner, usually a country **so that** visitors find a country's companies together.

Acceptance criteria:
- [ ] A pavilion has a name and a flag or logo, and holds exhibitors and their booths.
- [ ] The pavilion shows on the floor map and in the app's search.
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S12 · Floor map zones

**As an** organizer **I want** to mark areas that are not booths **so that** the map shows the lounge, the stage, the meeting tables and the activity area.

Acceptance criteria:
- [ ] On a hall (S3), **+ Add a zone**: a name and a kind (lounge, stage, meeting tables, activity area, other).
- [ ] Meetings and activities can use a zone as their place (the owner's Meeting Settings and Activities features, not created yet).
- [ ] The app's floor map shows zones with booths ([[F-23 Events During]], s57).
- [ ] Not available yet.

### S13 · Sectors

**As an** organizer **I want** one list of sectors for the whole event **so that** products, exhibitors and attendees use the same words.

Acceptance criteria:
- [ ] The organizer defines the event's sectors (six in the SGI Mena app, for example).
- [ ] Each exhibitor and each catalogue item is tagged with one or more sectors.
- [ ] The list can be offered as a registration question ([[S-121 Tickets & Registration Story|Tickets & Registration · S3]]).
- [ ] Not available yet.

### S14 · Product browsing and enquiries

**As an** organizer **I want** visitors to browse the approved catalogue and ask about a product **so that** exhibitors get questions about what they show.

Acceptance criteria:
- [ ] **Product browsing**, switched on per event: visitors search approved items (S4) by product name, company, country and sector (S13) in the app ([[F-23 Events During]], s58).
- [ ] **Later** (Omar Fostok, 2026-12-22; [[D-51 A lead is someone who connected or met]]): **Make Enquiry**, an option: a button on each product; the exhibitor's stand team receives the enquiry with the product named ([[F-24 Exhibitor]]). The organizer sees enquiries per exhibitor and per product as counts, never who asked. **An enquiry is not a lead**: it never adds the visitor to the exhibitor's leads.
- [ ] Not available yet.

### S15 · Featured products and home banners · later

> **Later**, not the MVP: sponsors and promotion come later (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** to feature some products and show sponsor and premium exhibitor banners **so that** I can sell visibility.

Acceptance criteria:
- [ ] The organizer picks products to show at the top of the catalogue, or a package (S8) includes a number of featured places.
- [ ] Banners at the top of the event's home screen in the app, each with an image and the exhibitor it opens.
- [ ] Both are options, off unless the organizer turns them on.
- [ ] Not available yet.

### S16 · Profile completeness

**As an** organizer **I want** to see which exhibitors are missing a logo, contacts or products **so that** the catalogue is full on opening day.

Acceptance criteria:
- [ ] Exhibitors (S1) shows each exhibitor's profile as complete or what it lacks: logo, description, contact details, sectors, at least one approved item.
- [ ] **Remind** sends the exhibitor a message in the app listing what is missing.
- [ ] Not available yet.

### S17 · Downloadable floor plan

**As an** organizer **I want** visitors to save the floor plan **so that** they find their way when the venue has no signal.

Acceptance criteria:
- [ ] The floor plan of each hall, with booths and zones, offered as a file visitors save in the app.
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

## States and motion the design asks for

- State: the dialogs open over their screen, which dims behind it.
- State: a catalogue item just approved or sent back keeps its row with the result.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce: an exhibitor's catalogue item shows in the app only once approved ([[F-49 Exhibitors & Booths]]); each stand team member gets their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]); a lead is only someone who connected or met, never an enquiry ([[D-51 A lead is someone who connected or met]], counted in [[F-51 Event Analytics & Reports]]); exhibitors stop at the licence's exhibitor limit ([[D-78 Licences in the first release]]); vouchers follow [[D-74 Exhibitors publish vouchers, staff scan them]].

## Open questions

- Answered 2026-12-22 by Omar Fostok: the organizer's Owner and Staff add and change lounges (S5, [[D-75 Three team roles across all company events]]); a product enquiry is not a lead, and enquiries come later (S14); products live at company level and are reused (S4, [[D-51 A lead is someone who connected or met]]); an invitation can't be accepted at the exhibitor limit and the organizer is told (S2, [[D-78 Licences in the first release]]).
- Which of S7 to S13, S16 and S17 are in the first release. [[S-131 Exhibitor Workspace Story|Exhibitor Workspace]], approved, already counts on S7, S8, S10, S13 and S16; S9 task list, S11 pavilions, S12 zones and S17 the downloadable floor plan have no answer yet.

## Log

- 2026-12-04 · written from Organizer · Exhibitors & booths and Exhibitor dialogs of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
- 2026-12-09 · S7 to S17 added from the Dynamic Event Model research: applications, booth packages, task list, staff passes, pavilions, zones, sectors, product browsing and enquiries, featured products and banners, profile completeness, downloadable floor plan; new scope, so the story is back to draft for approval on khaled's word · `/pm`
- 2026-12-09 · flagged [[FR-49 Exhibitors & Booths Frontend Requirements]]: S7-S17 added (applications, booth packages, task list, staff passes, pavilions, zones, sectors, product browsing and enquiries, featured products and banners, profile completeness, downloadable floor plan); the story is back to draft. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · brought to D-74, D-78 and the owner's answers: the intro links the exhibitor's workspace (F-60) and vouchers (F-61, D-74), and exhibitors count on the organizer's licence; S1 points to Organizer · Vouchers; S2 an invitation can't be accepted at the exhibitor limit and the organizer is told; S4 products at company level, reviewed per event; S5 Owner and Staff add and change lounges (D-75); S14's enquiries later and not a lead (D-51); S15 later (sponsors and promotion); the D-51, D-74, D-75 and both D-78 flags cleared. S7–S17 still wait for approval, with which of them are in the first release asked of the owner · `/pm`
- 2026-12-22 · flagged [[FR-49 Exhibitors & Booths Frontend Requirements]]: S2 an invitation can't be accepted at the exhibitor limit and the organizer is told in the Dashboard; S4 products at company level, reviewed per event; S5 + Add a lounge, Edit, Remove; S14 enquiries and S15 later. For /frontend
