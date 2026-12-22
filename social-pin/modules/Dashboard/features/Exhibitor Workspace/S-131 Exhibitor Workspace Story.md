---
id: S-131
type: story
module: dashboard
feature: exhibitor-workspace
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "Omar Fostok"
depends: []
affects: ["F-49 Exhibitors & Booths", "F-24 Exhibitor", "F-45 Organizer Account & Team"]
related: ["D-75 Three team roles across all company events", "D-78 Licences in the first release", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-74 Exhibitors publish vouchers, staff scan them", "S-119 Organizer Account & Team Story", "S-123 Exhibitors & Booths Story", "S-129 Licences Story", "S-132 Vouchers Story", "F-15 Companies", "F-23 Events During"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Exhibitor Workspace · User Story

> ⚠ Affected by [[D-51 A lead is someone who connected or met]] (2026-12-22): S11: the leads CSV is in the first release, with only what each person shows on the default Ring; S13 enquiries later; S6, S9 products at company level; the booth report's average shows from 5 exhibitors. For /pm

> ⚠ Affected by [[D-75 Three team roles across all company events]] (2026-12-22): S7, S11: stand roles map onto Owner (Stand owner) and Staff (Catalogue editor, Stand staff); no per-booth roles. For /pm

> ⚠ Affected by [[D-78 Licences in the first release]] (2026-12-22): S3: an invitation can't be accepted once the organizer's exhibitor limit is reached; the organizer is told. For /pm

**Feature:** [[F-60 Exhibitor Workspace]] · **Status:** Approved 2026-12-22 by Omar Fostok (written 2026-12-22 from the Dashboard design) · **Frontend Requirements:** [[FR-57 Exhibitor Workspace Frontend Requirements]] · **Backend Integration:** [[Exhibitor Workspace Backend Integration]] · **Verified by:** [[Exhibitor Workspace QA Backend]], [[Exhibitor Workspace QA Frontend]]

A company that exhibits at events does its heavy setup in the Dashboard. It picks itself under **Exhibitor workspaces** in the same chooser as organizers ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S3]]); the same company can organize one event and exhibit at another. Its workspace lists **every event where it has a booth, an invitation or an application**, with what is still to do. It keeps its **company profile and catalogue once** and reuses them at every event; for each event it answers the invitation and pays the booth, picks which products to show and sends them for review, uploads the files the organizer asked for, names its stand team, picks a free booth, and on the day scans visitors. After the event it reads its leads and a booth report. An exhibitor sees **only its own booth, tasks and figures**, never the rest of the event's setup. Its people work under the three team roles of [[D-75 Three team roles across all company events]]. Every exhibitor that accepts counts on the **organizer's licence** ([[D-78 Licences in the first release]]): the exhibitor needs no licence of its own. The screens are Choose a workspace (exhibitor), Exhibiting, Set up for the event, Booth and vouchers, Profile and catalogue, On the day and Leads and reports in the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6) (sample data: Loop at TechSummit '26). No backend route exists for any of it yet.

**In the MVP:** S1 to S11. **Later:** S12 meetings (availability on the setup screen and incoming meetings on the day), and the CSV download of leads (S10). **Waiting on the owner:** S13 product enquiries (an option on the design), and the open questions below. Vouchers are [[S-132 Vouchers Story]]. Sponsors, promotion and feedback are not part of this workspace.

## Persona

- The **owner** of an exhibiting company (Omar Taleb, Loop), who answers invitations, pays the booth and decides what the company shows.
- A **staff** member of the same company, who edits the catalogue and uploads files before the event and scans visitors at the stand on the day ([[D-75 Three team roles across all company events]]).

## Stories

### S1 · An exhibitor workspace in the chooser ([Choose a workspace](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-WorkspaceExhibitor))

**As a** member of an exhibiting company **I want** my company's exhibitor workspace in the chooser **so that** I reach its booths from the same sign-in as everything else.

Acceptance criteria:
- [ ] The chooser shows **Organizer workspaces** and **Exhibitor workspaces** as two groups. An exhibitor entry: initial, company name, "Booth {id} at {event} · {n} invitation(s) to answer · you're the {role}", and a badge with what is still to do ("2 things to do").
- [ ] "A company shows here as soon as it has a booth, an invitation or an application at an event. The same company can be an organizer and an exhibitor." An exhibiting company needs no licence ([[D-78 Licences in the first release]]).
- [ ] Who sees it: the company's people with a team role (S11). A company member with no role does not.
- [ ] Not available yet: the workspaces route lists organizer workspaces only ([[S-119 Organizer Account & Team Story|S-119]] S3).

### S2 · Exhibiting: every event and what is left ([Exhibiting](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhHome))

**As an** exhibitor **I want** every event I exhibit at, with what is still to do for each **so that** nothing is missed before the doors open.

Acceptance criteria:
- [ ] "Exhibiting" · "Every event where {company} has a booth, and what is still to do for each. Your company profile and catalogue are entered once and reused at every event."
- [ ] One card per event with a booth: the booth and hall, "{n} things still to do", dates, venue, organizer, package and whether it is paid; **Open setup**. The checklist: company profile, products for this event, requested files, stand team, guest passes, package and invoice, each done or to do with a line ("2 approved, 1 in review, 1 sent back with a note"; "2 of 3 uploaded · insurance certificate due 8 Dec").
- [ ] An **invitation** card (S3) and an **application** card: "Application sent · waiting" · "You applied for a booth on {date}. The organizer answers here and in the app. Nothing is charged until they approve and you accept." ([[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S7]]).
- [ ] **Exhibit somewhere else**: "Some events take applications. Open the event on Social Pin and choose Apply for a booth; the application then shows here. Other events are by invitation only." · **Find events taking applications**.
- [ ] Not available yet.

### S3 · Answer an invitation ([Exhibiting](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhHome))

**As an** exhibitor's owner **I want** to accept or decline an organizer's invitation and pay the booth **so that** my company gets its place.

Acceptance criteria:
- [ ] "Invitation · answer by {date}" · "You are invited to take a {package} booth ({size}) for {price} incl. tax. Accepting pays the booth through the same checkout as tickets; then the organizer assigns it." · **Accept and pay {price}** · **Decline**. A free booth reads **Accept**.
- [ ] Payment is simulated until Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]). Once accepted: "Accepted · booth to be assigned" · "The organizer assigns your booth next; setup opens here once they do."
- [ ] **The licence:** accepting counts one exhibitor on the organizer's licence. When the organizer's exhibitor limit is reached, a new invitation cannot be sent ([[S-129 Licences Story|Licences · S3]]); an invitation already sent can still be accepted (open questions).
- [ ] Only the owner accepts, declines or pays (S11).
- [ ] Not available yet.

### S4 · Set up for the event ([Set up for the event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhEvent))

**As an** exhibitor **I want** one page with everything the event needs from us **so that** we are ready on time.

Acceptance criteria:
- [ ] "← Exhibiting" · the event, "Booth {id} · {hall}", dates, venue, organizer · **See the booth on the floor map**.
- [ ] **Products for this event** (S6), **Requested files** (S5), **Stand team** (S7), **Guest passes** (S8), **Package and invoice**: the package, size and price, staff passes, guest passes of which ticket level, how many products, "Paid {date}", **Download the invoice (PDF)**, "Simulated checkout: no money moved, no receipt issued."
- [ ] The design's **Meeting availability** section is later (S12).
- [ ] Not available yet.

### S5 · Requested files ([Set up for the event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhEvent))

**As an** exhibitor **I want** to upload the files the organizer asked for **so that** our booth is approved in time.

Acceptance criteria:
- [ ] "What {organizer} asked every exhibitor for. Only the organizer sees these files." Each file: name, format, due date, the uploaded file's name; **Upload** or **Uploaded · replace**; a late file reads "was due {date} · not uploaded yet".
- [ ] The organizer's side is [[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S6]].
- [ ] Not available yet.

### S6 · Products for this event ([Set up for the event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhEvent))

**As an** exhibitor **I want** to pick which catalogue products to show at this event and send them for review **so that** visitors find them in the app.

Acceptance criteria:
- [ ] "Pick from your company catalogue and send for review. Only what the organizer approves shows in the app. Your package allows up to {n} products."
- [ ] Each product with its line and state: **Not shown**, **Ready to send**, **In review**, **Approved**, **Sent back** with the organizer's note. **Send {n} for review** sends the ready and sent-back ones; "Nothing new to send" otherwise.
- [ ] The package's product limit is enforced; the organizer reviews in [[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S4]].
- [ ] "Edit products in the company catalogue →" (S9).
- [ ] Not available yet.

### S7 · Stand team ([Set up for the event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhEvent))

**As an** exhibitor's owner **I want** to name who works on our stand **so that** each gets a staff pass.

Acceptance criteria:
- [ ] "People from {company} on the stand. Each gets a staff pass and signs in with their own Social Pin account. {n} of {max} staff passes used." · **+ Add from the company** · each person with their Pin name.
- [ ] Adding someone registers them as an exhibitor of the event, with their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]); the passes come from the package ([[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S10]]).
- [ ] The design gives each person a **role on the stand** (Stand owner, Catalogue editor, Stand staff) and **Takes meetings**. In the MVP the company's team roles decide what each person may do (S11); per-booth roles are not built (open questions), and Takes meetings comes with S12.
- [ ] Not available yet.

### S8 · Guest passes ([Set up for the event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhEvent))

**As an** exhibitor **I want** to give the guest passes in our package to people we invite **so that** our clients come to the event.

Acceptance criteria:
- [ ] "{n} of {max} given to your visitors" · **Pin name** · **Send pass**; each pass with its Pin name and state (**Sent just now**, **Waiting for an answer**, **Accepted**).
- [ ] A guest pass is a registration at the ticket level the package names; it counts toward the organizer's attendee limit like any registration ([[S-129 Licences Story|Licences · S3]]).
- [ ] Not available yet.

### S9 · Company profile and catalogue ([Profile and catalogue](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhCatalogue))

**As an** exhibitor **I want** to keep our profile and products once **so that** I never retype them for each event.

Acceptance criteria:
- [ ] "Entered once for {company} and reused at every event. For each event you only pick which products to show and send them for review."
- [ ] **Company profile** (Complete or not): logo (**Change logo**), description, contact email, contact phone, website, country, sectors (**+ Add a sector**). "Each event has its own list of sectors. Yours are matched to it when you join, and you confirm the match." The profile is the company's ([[F-15 Companies]]).
- [ ] **Company catalogue · {n} products**: "Nothing here is public by itself. A product shows in the app only at an event where you picked it and the organizer approved it." Columns: product, sector, price, photos, shown at (with the review state), updated, **Edit** and **Remove**; **+ Add a product**.
- [ ] **Import from a spreadsheet**: 1 · download the template (name, description, sector, price, photo links); 2 · upload ("One product per row. A row whose name already exists updates that product."); 3 · the result ("{n} rows imported: {n} new, {n} updated", "{n} rows need fixing" with the row, product and what to fix); **Upload a corrected file**.
- [ ] "Edit changes a product everywhere it is shown; a change to an approved product goes back to that event's organizer for review. Remove takes it out of the catalogue and out of every event."
- [ ] Not available yet.

### S10 · Pick a booth ([Booth and vouchers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhBooth))

**As an** exhibitor **I want** to choose a free booth of my package on the floor map **so that** we stand where we want.

Acceptance criteria:
- [ ] "Pick a booth" · "{package} booth, {size}. The organizer lets {package} exhibitors choose any free {package} booth in {hall}." The hall's map with Yours, Free in your package, Taken or another package.
- [ ] **Move to {id}** · "Booth {id} is freed for others as soon as you move." · "You can change until {date}; after that the organizer assigns." The organizer can still move it ([[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S3, S8]]).
- [ ] When the organizer assigns booths, the map is read-only.
- [ ] Not available yet.

### S11 · On the day: scan visitors, and leads after ([On the day](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhDay), [Leads and reports](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhAfter))

**As an** exhibitor **I want** to scan visitors at the stand and read who we met and how the booth did **so that** the event turns into follow-ups.

Acceptance criteria:
- [ ] **On the day** · "What the stand team does at booth {id} during the event. The same actions are in the app on their phones." Tiles: **Visitors scanned** (day so far), **Vouchers used** ([[S-132 Vouchers Story|Vouchers]]).
- [ ] **Scan**, **Add a lead**: "Scan a visitor's code to add a lead". The result: "Lead added · {n} today" · "{name}, {company}. You see what they make public on their default Ring." A webcam or a hand scanner works on the web; the app does the same ([[F-24 Exhibitor]]).
- [ ] **Leads and reports**: tiles **Leads** (different people), **Scanned**; **Leads**: person, role and company, how you met (Scan), "Contact they make public" or "Nothing public". "You see only what each person shows on their default Ring. Someone who shows no contact can still be reached by a message in the app." A lead is someone who connected or met ([[D-51 A lead is someone who connected or met]]).
- [ ] **Booth report**: the company next to the average of all exhibitors (visitors scanned, connections): "You are never compared with a named competitor, and no one sees your figures but you and the organizer." **Download the booth report (PDF)**.
- [ ] **Roles** ([[D-75 Three team roles across all company events]]): the **Owner** does everything for the company's booths (S3 accept and pay, S7 stand team, S10 booth, vouchers). **Staff** edits the catalogue and products (S6, S9), uploads files (S5), gives guest passes (S8), scans and reads leads. A **Door scanner** scans only.
- [ ] The design's **Download the list (CSV)** is later: leads stay in the app ([[D-51 A lead is someone who connected or met]]); whether a CSV comes in the first release is open.
- [ ] Not available yet.

### S12 · Meetings · later

**As an** exhibitor **I want** to open meeting slots and answer requests **so that** visitors book time with the stand.

Acceptance criteria:
- [ ] **Meeting availability** on the setup screen and **Incoming meetings** on the day (accept, or decline with a reason the visitor sees), the **Meetings** tiles and the Meeting leads.
- [ ] Not available yet: later, with meetings ([[F-58 Meeting Settings]]).

### S13 · Product enquiries · waiting on the owner

**As an** exhibitor **I want** to answer questions visitors send about a product **so that** interest turns into a conversation.

Acceptance criteria:
- [ ] **Product enquiries** (an option on the design): the visitor, the product, the time, the question, **Answer**; "Answered · {reply}". After the event, **Enquiries by product** (views, enquiries, answered) and the Enquiry leads.
- [ ] Not available yet. The organizer's side is [[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S14]], still waiting for approval; whether enquiries are in the first release is open.

## States and motion the design asks for

- State: invitation open, accepted and waiting for a booth; application waiting (S2, S3).
- State: each product's review state; a file late; staff passes all used (S4–S8).
- State: the spreadsheet import with rows to fix (S9).
- State: a booth picked but not yet moved; the map read-only after the date (S10).
- State: the scan result, a lead added (S11).
- State: loading and couldn't-load as on every workspace screen.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-60 Exhibitor Workspace]]: an exhibitor sees only its own booth, tasks and figures; a lead is only someone who connected or met (D-51); each stand team member is registered with their own Event Ring and pass (D-52); exhibitors count on the organizer's licence (D-78); the package's limits (products, staff passes, guest passes).

## Open questions

- **Roles on the stand:** the design gives per-booth roles (Stand owner, Catalogue editor, Stand staff). D-75 gives one company-wide role per person. This story maps them onto Owner, Staff and Door scanner (S11); confirm, or keep per-booth roles for later with roles built from modules.
- **Lead export:** whether the CSV download of leads comes in the first release, and what it may contain (only what each person makes public on their default Ring, as the screen shows).
- **Product enquiries (S13):** in the first release or later.
- **The licence at accept time:** whether an invitation already sent can be accepted once the organizer's exhibitor limit is reached, or the accept is refused.
- Whether an exhibitor's products live at company level and are reused across events (the design's reading, this story) — open on [[F-60 Exhibitor Workspace]] since the research.
- Whether the booth report's averages need a minimum number of exhibitors before they show.

## Log

- 2026-12-22 · `tickets/pm/M-10-dashboard/F-60-exhibitor-workspace/S-131-written` · written on Omar Fostok's word from Choose a workspace, Exhibiting, Set up for the event, Booth and vouchers, Profile and catalogue, On the day and Leads and reports of the Social Pin Dashboard design, within D-75 and D-78: S1 to S11 MVP; S12 meetings later; S13 enquiries waiting on the owner; vouchers in S-132 · `/pm`
