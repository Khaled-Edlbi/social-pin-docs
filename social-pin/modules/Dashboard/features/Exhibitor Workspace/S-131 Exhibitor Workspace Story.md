---
id: S-131
type: story
module: dashboard
feature: exhibitor-workspace
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-27
owner: "Omar Fostok"
depends: []
affects: ["F-49 Exhibitors & Booths", "F-24 Exhibitor", "F-45 Organizer Account & Team"]
related: ["D-75 Three team roles across all company events", "D-78 Licences in the first release", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-74 Exhibitors publish vouchers, staff scan them", "S-119 Organizer Account & Team Story", "S-123 Exhibitors & Booths Story", "S-129 Licences Story", "S-132 Vouchers Story", "F-15 Companies", "F-23 Events During", "S-64 Meetings Story", "S-133 Meeting Settings Story", "F-26 Meetings", "F-58 Meeting Settings"]
pending: []
created: 2026-12-22
updated: 2026-12-27
tags: [story, story/approved, module/dashboard, layer/business]
---

# Exhibitor Workspace · User Story

> ⚠ Affected by [[BD-56 Exhibitor Workspace Backend Delivery]] (2026-12-28): S7: what does Takes meetings change for a person, while any stand team member can answer a request (S-64 S3)? Held until answered. For /pm

**Feature:** [[F-60 Exhibitor Workspace]] · **Status:** Approved 2026-12-27 by Omar Fostok (S4, S7 and S12 meetings in the MVP, S11 a scan is a count, not a lead; earlier approved 2026-12-22, written 2026-12-22 from the Dashboard design; S3, S6, S7, S9, S11 and S13 brought to the owner's answers 2026-12-22) · **Frontend Requirements:** [[FR-57 Exhibitor Workspace Frontend Requirements]] · **Backend Integration:** [[Exhibitor Workspace Backend Integration]] · **Verified by:** [[Exhibitor Workspace QA Backend]], [[Exhibitor Workspace QA Frontend]]

A company that exhibits at events does its heavy setup in the Dashboard. It picks itself under **Exhibitor workspaces** in the same chooser as organizers ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S3]]); the same company can organize one event and exhibit at another. Its workspace lists **every event where it has a booth, an invitation or an application**, with what is still to do. It keeps its **company profile and catalogue once** and reuses them at every event; for each event it answers the invitation and pays the booth, picks which products to show and sends them for review, uploads the files the organizer asked for, names its stand team, picks a free booth, and on the day scans visitors. After the event it reads its leads and a booth report. An exhibitor sees **only its own booth, tasks and figures**, never the rest of the event's setup. Its people work under the three team roles of [[D-75 Three team roles across all company events]]. Every exhibitor that accepts counts on the **organizer's licence** ([[D-78 Licences in the first release]]): the exhibitor needs no licence of its own. The screens are Choose a workspace (exhibitor), Exhibiting, Set up for the event, Booth and vouchers, Profile and catalogue, On the day and Leads and reports in the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6) (sample data: Loop at TechSummit '26). No backend route exists for any of it yet.

**In the MVP:** S1 to S12, with the CSV download of leads (S11); **the meetings parts (S4's availability, S7's Takes meetings, S12) are in the MVP** (decided by Omar Fostok, 2026-12-27, after [[F-26 Meetings]] and [[F-58 Meeting Settings]] moved to release mvp). **Later:** S13 product enquiries (Omar Fostok, 2026-12-22). Vouchers are [[S-132 Vouchers Story]]. Sponsors, promotion and feedback are not part of this workspace.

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
- [ ] **The licence:** accepting counts one exhibitor on the organizer's licence. When the organizer's exhibitor limit is reached, a new invitation cannot be sent ([[S-129 Licences Story|Licences · S3]]), and **an invitation already sent can't be accepted**: Accept is refused with "{event} can't take more exhibitors right now. The organizer has been told." and **the organizer is told** ([[D-78 Licences in the first release]], [[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S2]]). The invitation stays open, to accept if the organizer's limit is raised.
- [ ] Only the owner accepts, declines or pays (S11).
- [ ] Not available yet.

### S4 · Set up for the event ([Set up for the event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhEvent))

**As an** exhibitor **I want** one page with everything the event needs from us **so that** we are ready on time.

Acceptance criteria:
- [ ] "← Exhibiting" · the event, "Booth {id} · {hall}", dates, venue, organizer · **See the booth on the floor map**.
- [ ] **Products for this event** (S6), **Requested files** (S5), **Stand team** (S7), **Guest passes** (S8), **Package and invoice**: the package, size and price, staff passes, guest passes of which ticket level, how many products, "Paid {date}", **Download the invoice (PDF)**, "Simulated checkout: no money moved, no receipt issued."
- [ ] The design's **Meeting availability** section (S12), in the MVP (decided by Omar Fostok, 2026-12-27), shown when the organizer has switched Meetings on for the event ([[S-133 Meeting Settings Story|Meeting Settings · S1]]).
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
- [ ] "Edit products in the company catalogue →" (S9). **Products live at company level** and are reused at every event; only the choice and the review are per event ([[D-51 A lead is someone who connected or met]], *Answered since*).
- [ ] Not available yet.

### S7 · Stand team ([Set up for the event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhEvent))

**As an** exhibitor's owner **I want** to name who works on our stand **so that** each gets a staff pass.

Acceptance criteria:
- [ ] "People from {company} on the stand. Each gets a staff pass and signs in with their own Social Pin account. {n} of {max} staff passes used." · **+ Add from the company** · each person with their Pin name.
- [ ] Adding someone registers them as an exhibitor of the event, with their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]); the passes come from the package ([[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S10]]).
- [ ] The design gives each person a **role on the stand** (Stand owner, Catalogue editor, Stand staff) and **Takes meetings**. These **map onto the company's team roles**: Stand owner is the **Owner**; Catalogue editor and Stand staff are **Staff** ([[D-75 Three team roles across all company events]]). The list shows each person's team role, read-only; per-booth roles are not built. **Takes meetings** is in the MVP with S12 (decided by Omar Fostok, 2026-12-27); any stand team member can answer a meeting request made to the booth ([[S-64 Meetings Story|Meetings · S3]]).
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
- [ ] **Scan**: scanning a visitor's code is **a count for the booth, not a lead** (decided by Omar Fostok, 2026-12-27, following [[D-51 A lead is someone who connected or met]]). The design's "Add a lead", "Scan a visitor's code to add a lead" and "Lead added · {n} today" are not built: the scan adds one to **Visitors scanned**, and **the visitor becomes a lead only when they accept the connection or have a meeting** with the stand. A webcam or a hand scanner works on the web; the app does the same ([[F-24 Exhibitor]]).
- [ ] **Leads and reports**: tiles **Leads** (different people), **Scanned**; **Leads**: person, role and company, how they became a lead (**connected** or **met**) and when, "Contact they make public" or "Nothing public". "You see only what each person shows on their default Ring. Someone who shows no contact can still be reached by a message in the app." A lead is someone who connected or met ([[D-51 A lead is someone who connected or met]]).
- [ ] **Booth report**: the company next to the average of all exhibitors (visitors scanned, connections): "You are never compared with a named competitor, and no one sees your figures but you and the organizer." **Download the booth report (PDF)**.
- [ ] **The average shows only from 5 exhibitors** at the event; below that the report shows the company's own figures with "The average shows once 5 exhibitors take part." ([[D-51 A lead is someone who connected or met]], *Answered since*).
- [ ] **Roles** ([[D-75 Three team roles across all company events]]): the **Owner** does everything for the company's booths (S3 accept and pay, S7 stand team, S10 booth, vouchers). **Staff** edits the catalogue and products (S6, S9), uploads files (S5), gives guest passes (S8), scans and reads leads. A **Door scanner** scans only. The design's stand roles map onto these (S7).
- [ ] **Download the list (CSV)** is in the first release: one row per lead with **only what that person shows on their default Ring**, and how they became a lead (connected or met); a person who shows nothing appears with their name and "Nothing public" ([[D-51 A lead is someone who connected or met]], *Answered since*). Owner and Staff download it.
- [ ] Not available yet.

### S12 · Meetings

> **In the MVP** (decided by Omar Fostok, 2026-12-27), at an event whose organizer has switched Meetings on ([[S-133 Meeting Settings Story|Meeting Settings · S1]]).

**As an** exhibitor **I want** to open meeting slots and answer requests **so that** visitors book time with the stand.

Acceptance criteria:
- [ ] **Meeting availability** on the setup screen: the exhibitor sets its own free slots, which **belong to the booth, not to one person** ([[S-64 Meetings Story|Meetings · S1, S8]]).
- [ ] **Incoming meetings** on the day: **any stand team member** can answer; **accept or decline are the only actions**, and a decline needs a reason the visitor sees ([[S-64 Meetings Story|Meetings · S3–S5]]).
- [ ] The **Meetings** tiles and the **Meeting leads**: someone who had a meeting with the stand is a lead (S11, [[D-51 A lead is someone who connected or met]]).
- [ ] Not available yet: no meetings route exists ([[S-64 Meetings Story]]).

### S13 · Product enquiries · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). An enquiry is not a lead ([[D-51 A lead is someone who connected or met]]). The criteria are kept for when it comes.

**As an** exhibitor **I want** to answer questions visitors send about a product **so that** interest turns into a conversation.

Acceptance criteria:
- [ ] **Product enquiries** (an option on the design): the visitor, the product, the time, the question, **Answer**; "Answered · {reply}". After the event, **Enquiries by product** (views, enquiries, answered). The design's "Enquiry leads" are not built: an enquiry never adds a lead.
- [ ] Not available yet. The organizer's side is [[S-123 Exhibitors & Booths Story|Exhibitors & Booths · S14]], also later.

## States and motion the design asks for

- State: invitation open, accepted and waiting for a booth; application waiting (S2, S3).
- State: each product's review state; a file late; staff passes all used (S4–S8).
- State: the spreadsheet import with rows to fix (S9).
- State: a booth picked but not yet moved; the map read-only after the date (S10).
- State: the scan result, a visitor counted (S11).
- State: loading and couldn't-load as on every workspace screen.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-60 Exhibitor Workspace]]: an exhibitor sees only its own booth, tasks and figures; a lead is only someone who connected or met (D-51); each stand team member is registered with their own Event Ring and pass (D-52); exhibitors count on the organizer's licence (D-78); the package's limits (products, staff passes, guest passes).

## Open questions

- Answered 2026-12-22 by Omar Fostok: stand roles map onto Owner and Staff (S7, S11, [[D-75 Three team roles across all company events]]); the leads CSV is in the first release with only what each person shows on their default Ring (S11); product enquiries later (S13); products at company level, reused (S6, S9); the booth report's average from 5 exhibitors (S11) ([[D-51 A lead is someone who connected or met]]); an invitation can't be accepted at the organizer's exhibitor limit, and the organizer is told (S3, [[D-78 Licences in the first release]]).

## Log

- 2026-12-22 · `tickets/pm/M-10-dashboard/F-60-exhibitor-workspace/S-131-written` · written on Omar Fostok's word from Choose a workspace, Exhibiting, Set up for the event, Booth and vouchers, Profile and catalogue, On the day and Leads and reports of the Social Pin Dashboard design, within D-75 and D-78: S1 to S11 MVP; S12 meetings later; S13 enquiries waiting on the owner; vouchers in S-132 · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · the owner's answers folded in: S3 an invitation can't be accepted at the organizer's exhibitor limit, the organizer told (D-78); S7 and S11 the stand roles map onto Owner and Staff (D-75); S6 products at company level; S11 the leads CSV in the first release with default-Ring fields only, the average from 5 exhibitors; S13 enquiries later, never a lead (D-51); the D-51, D-75 and D-78 flags cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-57 Exhibitor Workspace Frontend Requirements]]: S3 the accept refused at the organizer's limit, the invitation stays open; S7 each person's team role shown read-only; S11 the leads CSV with default-Ring fields only, the average from 5 exhibitors; S13 later. For /frontend
- 2026-12-27 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-mvp` · decided by Omar Fostok, 2026-12-27: the meetings parts (S4 availability, S7 Takes meetings, S12) in the MVP; S11 a scan is a count for the booth, not a lead; the visitor becomes a lead only by accepting the connection or having a meeting (D-51); the design's "Add a lead" not built. Approved by Omar Fostok on his word · `/pm`
- 2026-12-27 · flagged [[FR-57 Exhibitor Workspace Frontend Requirements]]: S4 Meeting availability, S7 Takes meetings and S12 meetings now in the MVP (decided by Omar Fostok 2026-12-27); S11 a scan is a count for the booth, not a lead: the design's Add a lead and Lead added are not built; a visitor becomes a lead only by accepting the connection or having a meeting (D-51); leads show how they became a lead (connected or met)