---
id: FR-57
type: frontend-requirements
module: dashboard
feature: exhibitor-workspace
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-28
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-131 Exhibitor Workspace Story", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "BI-27 Exhibitor Backend Integration", "FR-24 Exhibitor Frontend Requirements", "FR-45 Organizer Account & Team Frontend Requirements", "FR-49 Exhibitors & Booths Frontend Requirements", "FR-55 Licences Frontend Requirements", "FR-58 Vouchers Frontend Requirements", "F-51 Event Analytics & Reports", "F-24 Exhibitor", "Frontend Contract", "FR-26 Meetings Frontend Requirements", "FR-59 Meeting Settings Frontend Requirements", "S-64 Meetings Story"]
pending: []
created: 2026-12-22
updated: 2026-12-28
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Exhibitor Workspace · Frontend Requirements

> Blocked by default until [[S-131 Exhibitor Workspace Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-60 Exhibitor Workspace]] · **Status:** Approved 2026-12-28 by khaled after the backend's review; 📨 ready 2026-12-27, brought to the approved S-131 of 2026-12-27 (meetings in the MVP, a scan counted, not a lead); before that, 2026-12-22, to the approved S-131, D-51 and D-78 (the accept refused at the limit, the stand roles, the leads CSV, the average from 5 exhibitors, S13 later; approved 2026-12-22 by Omar Fostok) · **Story:** [[S-131 Exhibitor Workspace Story]] · **Backend Integration:** [[Exhibitor Workspace Backend Integration]]

Written by the **frontend** team, read by the backend: what the exhibiting company's workspace in the Dashboard needs (the chooser entry, Exhibiting, answering an invitation, the event setup, requested files, products for the event, stand team, guest passes, profile and catalogue, picking a booth, scanning visitors, leads and the booth report) and whether each need is met today. The screens are in the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6); they have no ids in [[Screen Index]], so each section links its artboard. **Part of it exists for the app** ([[BI-27 Exhibitor Backend Integration|BI-27]], `/businesses/:id/...`): the invitations with accept and decline, the file requests, the stand team, the leads and the analytics. The web uses the same routes where they fit; the rows say which. Everything else is new.

An exhibitor sees **only its own booth, tasks and figures**. The company's people act under the three team roles of [[D-75 Three team roles across all company events]]: **Owner** everything; **Staff** catalogue, products, files, guest passes, scans and leads; **Door scanner** scans only. Exhibitors count on the **organizer's licence** ([[D-78 Licences in the first release]]); the exhibitor needs none. Vouchers are [[FR-58 Vouchers Frontend Requirements|FR-58]]. **Meetings are in the MVP** (S4's availability, S7's Takes meetings, S12; decided by Omar Fostok 2026-12-27), at an event whose organizer switched Meetings on ([[FR-59 Meeting Settings Frontend Requirements|FR-59]]); the meetings themselves are [[FR-26 Meetings Frontend Requirements|FR-26]]'s, and this list asks for the workspace's side. **A scan is a count for the booth, not a lead** (S11, [[D-51 A lead is someone who connected or met]]). **Not asked for here:** product enquiries (S13, later).

## Per screen

### [Choose a workspace](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-WorkspaceExhibitor): exhibitor workspaces (S1)

- Needs: on the same workspaces answer as [[FR-45 Organizer Account & Team Frontend Requirements|FR-45]] S3, a second list: one entry per company the person has a team role in that has a booth, an invitation or an application at an event. Per entry: company id, initial, name, the person's role, the first booth and event (code, event name), the number of invitations to answer and the number of things still to do across its events.
- A company can be in both lists. An exhibiting company needs no licence.
- Source today: not yet (S1). `GET /organizer/workspaces` returns organizer workspaces only; `GET /businesses/mine` gives the companies, not this summary.

### [Exhibiting](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhHome): the events and what is left (S2)

- Needs: the company's events as exhibitor, each with its state (invited, accepted waiting for a booth, booth assigned, applied waiting, declined), event name, dates and time zone, venue, organizer name, booth (code, hall), package (name, size, price, paid or free, paid on), the answer-by date of an invitation, the date an application was sent.
- The checklist per event, from the server: company profile complete or not; products (approved, in review, sent back counts); files (uploaded of requested, the next due); stand team (people, passes used of given); guest passes (given of included); package and invoice (paid or not). And the total still to do.
- **Find events taking applications**: the app's discovery; the web opens the public list (a link only; the apply flow is the organizer's [[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]] S7).
- Source today: `GET /businesses/:id/event-invitations` gives events, status, price, payment, booth and file requests ([[BI-27 Exhibitor Backend Integration|BI-27]]); ❌ the venue, organizer, package, answer-by date, applications and the checklist counts.

### Exhibiting: answer an invitation (S3)

- Needs: **Accept** (free) or **Accept and pay {price}** (paid, through the same simulated checkout as tickets, [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]); **Decline**. The answer is the new row.
- Accepting counts one exhibitor on the organizer's licence. **At the organizer's exhibitor limit, Accept is refused** with "{event} can't take more exhibitors right now. The organizer has been told."; the server tells the organizer ([[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]] S2) and **the invitation stays open**, to accept if the limit is raised ([[D-78 Licences in the first release]]). The client needs a distinct error for it.
- Owner only.
- Source today: `POST /businesses/:id/event-invitations/:eventId/accept` and `…/decline` ✅ for a free booth; ❌ a paid booth answers 403 `E_EVENT_04` today ([[BI-27 Exhibitor Backend Integration|BI-27]]): the simulated checkout for a booth is new.

### [Set up for the event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhEvent) (S4–S8)

- **Header and package (S4):** event, booth and hall, dates, venue, organizer; the package's size, price, staff passes, guest passes and their ticket level, product limit; paid on; **Download the invoice (PDF)** (simulated, "no money moved"). Source: ❌ the package and the invoice. The **Meeting availability** section is S12's (below), shown only while Meetings is on at the event.
- **Requested files (S5):** each request's label, format, due date and the uploaded file's name; upload or replace. Source: `POST /files` then `PUT /businesses/:id/event-invitations/:eventId/file-requests/:requestId { fileId }` ✅ ([[BI-27 Exhibitor Backend Integration|BI-27]]); ❌ the expected format on a request.
- **Products for this event (S6):** the company's catalogue products with their state at this event (not shown, ready to send, in review, approved, sent back with the organizer's note) and the package's product limit; pick or unpick; **Send for review** (the ready and sent-back ones). The server refuses past the limit. Source: ❌.
- **Stand team (S7):** the people with name, Pin name and **their team role, read-only** (Owner or Staff: the design's Stand owner is the Owner, Catalogue editor and Stand staff are Staff; no per-booth role, [[D-75 Three team roles across all company events]]); **Takes meetings** per person, on or off, shown while Meetings is on (S12, in the MVP since 2026-12-27; what it changes is open, below); passes used of given; add from the company's members, remove. Adding registers them as exhibitors with their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]). Source: `GET` / `PUT /businesses/:id/events/:eventId/team { userIds }` ✅ ([[BI-27 Exhibitor Backend Integration|BI-27]]); ❌ passes given and used from the package; ❌ Takes meetings per person. No per-booth role.
- **Guest passes (S8):** given of included; send one by Pin name; each with its state (sent, waiting, accepted). A guest pass is a registration at the package's ticket level and counts toward the organizer's attendee limit ([[FR-55 Licences Frontend Requirements|FR-55]] S3). Source: ❌.

### [Profile and catalogue](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhCatalogue) (S9)

- **Company profile:** logo, description, contact email, contact phone, website, country, sectors; whether it is complete. Saved on the company ([[F-15 Companies]]). Source: `GET` / `PATCH /businesses/:id` ✅ for the fields the company has; ❌ contact email and phone, sectors and the complete flag, to confirm.
- **Catalogue:** products with name, description, sector, price (a number, or "from"), photos and a PDF, where each is shown and its review state, updated; add, edit, remove. Editing an approved product sends it back for review at each event that shows it; removing takes it out of every event. **Products live at company level** and are reused across events; the review is per event ([[D-51 A lead is someone who connected or met]]).
- **Import:** a template to download (name, description, sector, price, photo links); upload a spreadsheet; the result (new, updated, rows to fix with the row number, the product and what to fix). A row with an existing name updates that product.
- Sectors: the event's own list is matched to the company's when it joins, and the company confirms the match (the organizer's sectors are [[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]] S13).
- Source: ❌ the catalogue and the import.

### [Booth and vouchers](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhBooth): pick a booth (S10)

- Needs: the hall's floor map with each booth's code, whether it is free, the company's own, or taken or another package; whether the organizer lets this package pick and until when; move to a free booth of the package. When the organizer assigns, the map is read-only.
- Owner only. The server refuses a booth that is taken or of another package, and after the date.
- Source today: `GET /events/:id/floor-map` gives the map for visitors ([[BI-26 Events During Backend Integration|BI-26]]); ❌ free and package per booth, and the move.

### [On the day](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhDay) and [Leads and reports](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhAfter) (S11)

- **Scan a visitor: a count, not a lead** (decided by Omar Fostok 2026-12-27, [[D-51 A lead is someone who connected or met]]): the stand team scans the visitor's code (webcam or hand scanner on the web) and the server **adds one to the booth's Visitors scanned** and answers with the count today; it adds no lead and returns no name. The design's **Add a lead**, "Scan a visitor's code to add a lead" and "Lead added · {n} today · {name}, {company}" are not built: the result reads as a count (the copy is not drawn yet). Source: ❌ (today the visitor scans the exhibitor's QR; the reverse scan is new).
- **Tiles:** visitors scanned (day so far), vouchers used ([[FR-58 Vouchers Frontend Requirements|FR-58]]), and the meetings tiles while Meetings is on (S12).
- **Leads:** only people who **accepted the connection** or **had a meeting** with the stand ([[D-51 A lead is someone who connected or met]]): person, role and company, **how they became a lead (connected or met) and when**, the contact they make public, or nothing public; the count of different people. A scan never adds one; an enquiry is **never** a lead. Source: `GET /businesses/:id/events/:eventId/leads` ✅ ([[BI-27 Exhibitor Backend Integration|BI-27]]: `via`, `fields` only as the person shows them); the backend confirms `via` carries connected or met only, and adds `met` once meetings exist ([[FR-26 Meetings Frontend Requirements|FR-26]]). **Download the list (CSV)** is in the first release, for Owner and Staff: one row per lead with only what that person shows on their default Ring, and how they became a lead (connected or met); someone who shows nothing has their name and "Nothing public". Source: `GET …/leads.csv` ✅ ([[BI-27 Exhibitor Backend Integration|BI-27]]); the backend confirms its columns follow the default Ring.
- **Booth report:** the company's figures (visitors scanned, connections) next to the average of all the event's exhibitors; **Download the booth report (PDF)**. **The average shows only from 5 exhibitors** at the event: below that the server sends none and the report reads "The average shows once 5 exhibitors take part." ([[D-51 A lead is someone who connected or met]]). Source: `GET /businesses/:id/events/:eventId/analytics` gives the company's counts ✅; ❌ the average across exhibitors and the PDF.

### Meetings (S12), on [Set up for the event](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhEvent) and [On the day](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-ExhDay)

In the MVP (decided by Omar Fostok 2026-12-27), only while the organizer has Meetings on for the event ([[FR-59 Meeting Settings Frontend Requirements|FR-59]]); otherwise none of this shows. The calls are [[FR-26 Meetings Frontend Requirements|FR-26]]'s; the web uses them as the app does.

- **Meeting availability** (setup screen): the booth's free slots for the event, day by day in the event's time zone; add and remove. The slots **belong to the booth, not to one person**: any stand team member sees and edits the same list; a booked slot shows as booked. Source: ❌ ([[FR-26 Meetings Frontend Requirements|FR-26]], the booth's slots).
- **Incoming meetings** (on the day): the requests made to the booth, grouped Need action, Accepted, Declined, with the requester as the meeting Ring shows them and the slot. **Accept** (the requested time, or up to three other times, none held) or **Decline** with a required reason the visitor sees; nothing else. **Any stand team member** answers; a request a teammate answered first refetches. Source: ❌ (FR-26).
- **Meetings tiles**: requested, confirmed, declined and held for the booth (held: confirmed and not cancelled once its time passed, as [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]] S6). Source: ❌.
- **Meeting leads**: someone who had a meeting with the stand appears in Leads with **met** (S11). Source: ❌ the `met` value.

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Exhibitor workspaces in the chooser, with role and to-do count | — | ❌ | [[S-131 Exhibitor Workspace Story\|S-131]] S1 |
| The company's events as exhibitor, with status, price, payment, booth, files | `GET /businesses/:id/event-invitations` | ✅ ([[BI-27 Exhibitor Backend Integration\|BI-27]]) | S2 |
| Venue, organizer, package, answer-by, applications, the checklist counts | — | ❌ | S2 |
| Accept or decline an invitation | `POST /businesses/:id/event-invitations/:eventId/accept`, `…/decline` | ✅ free booth; ❌ paid booth (403 `E_EVENT_04` today) | S3, [[D-44 Paid tickets use a simulated checkout until Stripe is connected\|D-44]] |
| Pay a booth through the simulated checkout; the invoice PDF | — | ❌ | S3, S4 |
| The accept refused at the organizer's exhibitor limit, its own error | — | ❌ | S3, [[D-78 Licences in the first release\|D-78]] |
| Upload a requested file | `POST /files`, `PUT /businesses/:id/event-invitations/:eventId/file-requests/:requestId` | ✅ | S5 |
| The company's products at an event with their review state; pick; send for review within the package limit | — | ❌ | S6 |
| Stand team: read and save | `GET` / `PUT /businesses/:id/events/:eventId/team` | ✅ | S7, [[D-52 Each stand team member gets their own Event Ring and pass\|D-52]] |
| Staff passes given and used | — | ❌ | S7 |
| Guest passes: list, send by Pin name, state | — | ❌ | S8 |
| Company profile: contact email and phone, sectors, complete | `PATCH /businesses/:id` | ✅ the existing fields; ❌ the new ones | S9 |
| Catalogue: list, add, edit, remove; import from a spreadsheet with row errors | — | ❌ | S9 |
| Floor map with free and package per booth; move to a booth | `GET /events/:id/floor-map` | ❌ (the route is not on `main`: [[BD-23 Events During Backend Delivery\|BD-23]] waits on F-49) | S10 |
| Stand team: Takes meetings per person | — | ❌ | S7, S12 |
| Scan a visitor's code: one more Visitors scanned for the booth, no lead, no name | — | ❌ | S11, [[D-51 A lead is someone who connected or met\|D-51]] |
| Leads: only connected or met, with how and when | `GET /businesses/:id/events/:eventId/leads` | ✅; ❌ `met` (with meetings) | S11, D-51 |
| The leads CSV, default-Ring fields only (Owner and Staff) | `GET /businesses/:id/events/:eventId/leads.csv` | ✅ for the owner; ❌ Staff, and the columns follow the card the owner sees, not the default Ring | S11, D-51 |
| Booth analytics; the average across exhibitors (none below 5 exhibitors); the report PDF | `GET /businesses/:id/events/:eventId/analytics` | ✅ the company's counts; ❌ the average and the PDF | S11, D-51 |
| Whether Meetings is on at the event | — | ❌ | S12, [[FR-59 Meeting Settings Frontend Requirements\|FR-59]] |
| The booth's meeting slots: list, add, remove (any stand team member) | — | ❌ | S4, S12 ([[FR-26 Meetings Frontend Requirements\|FR-26]]) |
| Requests to the booth; accept (up to three other times, none held), decline with a required reason | — | ❌ | S12 (FR-26) |
| The booth's meeting counts: requested, confirmed, declined, held | — | ❌ | S12 |

## Behaviour expectations

- Counts, limits and the checklist come from the server; the client never adds them up.
- Refetch / realtime: none. Exhibiting on open and on focus (the organizer may assign a booth, request a file or review a product at any time, as the app does in [[BI-27 Exhibitor Backend Integration|BI-27]]); a screen after its own change; the scan tile after each scan.
- Mutations: one in flight per action; the answer replaces the row.
- Unsaved edits: leaving an edited product or the profile asks first.
- Role-aware UI ([[D-75 Three team roles across all company events]]): the Owner sees accept, pay, decline, stand team, booth and every edit; Staff sees catalogue, products, files, guest passes, scan and leads; a Door scanner sees only the scan. The server refuses on its own.
- Times: each event's in its time zone.
- Caching keys: `me:workspaces` (shared with FR-45), `business:{id}:eventInvitations` (shared with the app), `business:{id}:events:{eventId}:setup`, `…:products`, `…:team`, `…:guest-passes`, `…:leads`, `…:analytics`, `business:{id}:catalogue`, `business:{id}:profile`, `event:{id}:floor-map:booths`, `event:{id}:modules` (shared with FR-52), and FR-26's `slots:booth:{boothId}:{eventId}` and `meetingRequests:incoming:{status}`.
- Meetings: Incoming meetings refetch on focus and every 30 s on the day, as FR-26.
- Pagination / ordering: events by start date; the catalogue by name; leads newest first, paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`) with `meta.total`.
- Privacy: a lead shows only what the person makes public on their default Ring; the booth report never names another exhibitor.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not in the company's team, or the role does not allow it | to be defined by [[S-131 Exhibitor Workspace Story\|S-131]] S11 | Hide the action; on a refusal, "Your role can't do this." |
| 403 a paid booth before the checkout exists | `E_EVENT_04` | "Not on sale yet"; keep the row |
| 409 the organizer's exhibitor limit reached on accept | to be defined by S3 | "This event can't take more exhibitors right now." |
| 409 an invitation already answered | to be defined by S3 | Refetch; show the current state |
| 409 the package's product limit, staff passes or guest passes used up | to be defined by S6–S8 | The line for that limit |
| 409 a booth taken, of another package, or after the pick date | to be defined by S10 | Refetch the map; "That booth is no longer free." |
| 400 an import file with rows to fix | to be defined by S9 | The rows to fix, as the design shows |
| 404 a scanned code that is not a visitor of this event | to be defined by S11 | "This code isn't for {event}." |
| 403 Meetings is off at this event | to be defined by [[S-133 Meeting Settings Story\|S-133]] S1 | Hide Meeting availability, Incoming meetings and the meetings tiles |
| 409 a meeting time just taken, or a request a teammate already answered | as [[FR-26 Meetings Frontend Requirements\|FR-26]] | Refetch; "That time was just taken." or the current state |
| 400 a decline without a reason | as FR-26 | Field error; the client validates first |
| network or 5xx | — | "This didn't load" · Try again; nothing is saved on a failed call |

## Blocked by

- No decision card and no open question on [[S-131 Exhibitor Workspace Story|S-131]]: the stand roles, the leads CSV, products at company level, the 5-exhibitor average ([[D-51 A lead is someone who connected or met]], [[D-75 Three team roles across all company events]]) and the accept at the limit ([[D-78 Licences in the first release]]) are answered; S13 product enquiries are later (no rows).
- **Takes meetings** (S7): [[S-131 Exhibitor Workspace Story|S-131]] puts it in the MVP but does not say what it changes, while any stand team member can answer a request ([[S-64 Meetings Story|S-64]] S3). The row asks for the per-person flag only; what it changes (for example, who gets the request notification) is a question for the PM, and the list does not wait on it.
- The organizer's side of packages, booth picking, product review, applications and sectors is [[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]] S7–S16; which of those parts are in the first release is open on [[S-123 Exhibitors & Booths Story|S-123]].

## Sign-off

- Approved by: — · on: —
- 2026-12-22 · written and set 📨 ready by the frontend from the approved [[S-131 Exhibitor Workspace Story|S-131]] (S1–S11; S12 meetings later; S13 enquiries waiting on the owner); waiting on the backend's review
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-131, D-51 and D-78: S3 Accept refused at the organizer's exhibitor limit, the organizer told, the invitation open; S7 each person's team role read-only; S9 company-level products; S11 the leads CSV in the first release (default-Ring fields only), the average from 5 exhibitors, an enquiry never a lead; S13 later; the open questions answered; the S-131, D-51 and D-78 flags cleared; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-131 · the leads CSV is in the first release, as S11 and its row say. The rows were checked against `main`: the floor map does not exist yet, and the invitation, file, leads and analytics routes answer the owner only. The company's side of an application waits on FR-49, sent back · `/backend`
- 2026-12-27 · set 📨 ready again by the frontend, to the approved S-131 of 2026-12-27 (decided by Omar Fostok): S4 Meeting availability, S7 Takes meetings and S12 meetings in the MVP, on FR-26's calls, only while Meetings is on; S11 a scan adds one to Visitors scanned and no lead, the design's Add a lead not built, leads only connected or met with how and when; rows and errors added; Takes meetings' effect left as a question for the PM; the S-131 flag cleared; waiting on the backend's review
- 2026-12-28 · approved by khaled after the backend's review against S-131 of 2026-12-27 · Takes meetings (S7) is held until S-131 says what it changes (flagged on S-131). The S12 rows follow FR-26's calls and are built with them, once FR-26 is reviewed. Visitors scanned counts a visitor once per day: a second scan the same day answers the same count. The rows that need packages still wait on FR-49, sent back · `/backend`
