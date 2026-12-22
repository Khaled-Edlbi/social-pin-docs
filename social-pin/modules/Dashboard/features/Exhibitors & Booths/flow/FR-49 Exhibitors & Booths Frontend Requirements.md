---
id: FR-49
type: frontend-requirements
module: dashboard
feature: exhibitors-booths
status: draft
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-123 Exhibitors & Booths Story", "F-24 Exhibitor", "F-23 Events During", "F-15 Companies", "F-60 Exhibitor Workspace", "F-61 Vouchers", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "D-74 Exhibitors publish vouchers, staff scan them", "D-75 Three team roles across all company events", "D-78 Licences in the first release", "FR-47 Tickets & Registration Frontend Requirements", "FR-51 Event Analytics & Reports Frontend Requirements", "FR-27 Payments & Orders Frontend Requirements", "FR-55 Licences Frontend Requirements", "FR-57 Exhibitor Workspace Frontend Requirements", "FR-58 Vouchers Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [frontend-requirements, frontend-requirements/draft, module/dashboard, layer/frontend]
---

# Exhibitors & Booths · Frontend Requirements

> Blocked by default until [[S-123 Exhibitors & Booths Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-49 Exhibitors & Booths]] · **Status:** Draft, sent back 2026-12-22 by the backend (what is missing: *Sign-off*); brought to the approved S-123 (S1–S6 to the licence, vouchers and the owner's answers; S7–S17 added, S14's enquiries and S15 later; S1–S6 first approved 2026-12-04 by khaled) · **Story:** [[S-123 Exhibitors & Booths Story]] · **Backend Integration:** [[Exhibitors & Booths Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's side of exhibitors needs (invitations, halls and booths, catalogue review, lounges, file requests; then applications, booth packages, tasks, staff passes, pavilions, zones, sectors, product browsing, profile completeness and the downloadable floor plan), and whether each need is met today. The screens of S1–S6 are Organizer · Exhibitors & booths and Exhibitor dialogs on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); they have no ids in [[Screen Index]], so each section links its artboard. **S7–S17 have no organizer screen drawn**: their sections name what the screen needs, on the tabs of S1–S6. The exhibitor's own side is [[F-24 Exhibitor]] in the app and [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] on the web, what visitors see [[F-23 Events During]]; all read what is set here. Exhibitors' vouchers, and the organizer's view that hides one, are [[FR-58 Vouchers Frontend Requirements|FR-58]] ([[D-74 Exhibitors publish vouchers, staff scan them]]). Nothing here exists yet.

**Since 2026-12-22** (the story approved by Omar Fostok): exhibitors count on the organizer's **licence**, which sets how many the company may have across its events ([[D-78 Licences in the first release]], [[FR-55 Licences Frontend Requirements|FR-55]] S2–S3). **S14's enquiries and S15 (featured products and banners) are later**: this list asks nothing for them. Which of S7–S13, S16 and S17 are in the first release is open on the story; this list asks for all of them, so the backend can plan, and marks them below.

## Per screen

### [Organizer · Exhibitors & booths](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitors), Exhibitors tab (S1)

- Needs: the event's exhibitors: company (id, initial, name), booths assigned (names, or none), stand team count, booth payment (paid simulated or real, free, not paid yet), state (invited, setting up, declined, ready); the count tiles; the counts for the Catalogue ("to review") and File requests ("missing") tabs.
- The vouchers are not on this screen: they are Organizer · Vouchers ([[FR-58 Vouchers Frontend Requirements|FR-58]] S4).
- Source today: not yet ([[S-123 Exhibitors & Booths Story|S-123]] S1).

### [Organizer · Exhibitor dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgExhibitorDialogs): Invite an exhibitor (S2)

- Needs: search Social Pin companies (name, website, owner's Pin name); invite one with a paid booth (price incl. tax) or a free booth, and the file requests to ask for.
- The licence's **exhibitor limit**: an exhibitor counts once it accepts; at the limit an invitation **can't be accepted**. The organizer is told in the Dashboard: a notice per refused accept ("{company} couldn't accept: your licence's exhibitor limit is reached.") with a link to the licence, and the exhibitors used of the limit for it. The invitation stays open ([[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S3). The 80% and 100% warnings are [[FR-55 Licences Frontend Requirements|FR-55]] S3's.
- Source today: not yet (S2). Companies are [[F-15 Companies]]'s; the booth payment goes through the checkout of [[FR-27 Payments & Orders Frontend Requirements|FR-27]], simulated until Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

### Floor map and Edit halls and booths (S3)

- Needs: the event's halls (id, name, floor plan image or none, booth count) and their booths (id, name, size: single or double, the exhibitor assigned or free); add a hall; upload or replace a hall's floor plan; add a booth; assign a booth to an exhibitor that accepted, or free it.
- Source today: not yet (S3). The plan upload uses the file upload if the backend wants it so ([[F-04 Files Upload]]).

### Catalogue review (S4)

- Needs: the catalogue items waiting for review **at this event**: id, exhibitor, kind (product, talk, offer), title and what it holds (photos, price, files); approve; send back with what to change. A product lives **at company level** and is reused across events; approving it here shows it at this event only, and an exhibitor's edit to an approved product brings it back here for review ([[D-51 A lead is someone who connected or met]], [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S6, S9). Whether the item is new or an edit of one approved before, for the row's line.
- Source today: not yet (S4).

### Lounges (S5)

- Needs: the event's lounges: name, when (days), where, the levels that get in, how it is bought (not sold separately, or an upgrade price from a level). **+ Add a lounge**, **Edit** and **Remove** on each: name, days, place, the ticket levels that get in.
- The organizer's **Owner** and **Staff** add and change lounges; a Door scanner does not ([[D-75 Three team roles across all company events]]). The server refuses on its own.
- Source today: not yet (S5); who gets in follows the levels of [[FR-47 Tickets & Registration Frontend Requirements|FR-47]].

### File requests (S6)

- Needs: the event's file requests (id, name, kind, due date, how many sent); add one; the grid of exhibitors against requests with each uploaded file (name, link) or missing.
- Source today: not yet (S6); the exhibitor's upload is [[F-24 Exhibitor]]'s and [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S5's.

### Applications (S7), no screen drawn

- Needs: the setting that takes applications (off by default) and the event's share link for it; the questions the organizer sets (add, edit, remove, reorder; text); the booth packages offered (S8). On Exhibitors, an **Applications** filter: each application with the company, its answers, the package it wants and when it applied; **Approve** (the company becomes Invited, as S2, with that package) or **Decline** with a reason the company sees.
- Source today: not yet (S7). The company's side (apply, the state of its application) is [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S2.

### Booth packages (S8), no screen drawn

- Needs: the event's packages: name, price incl. tax or free, booth size, staff passes included (S10), guest passes and their ticket level, product limit, meeting slots; add, edit, remove (refused once a company holds it). Whether exhibitors pick their own booth, and until when. An invitation (S2) and an approval (S7) name a package; the organizer can still move a booth an exhibitor picked (S3).
- Source today: not yet (S8). Payment as S2; the exhibitor's pick is [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S10.

### Exhibitor tasks (S9), no screen drawn

- Needs: the event's tasks: name, deadline, and what done means (a file uploaded, a form answered, a box ticked); add, edit, remove. A grid of exhibitors against tasks, as S6, each cell done, open or **overdue**. File requests (S6) are one kind of task, so the File requests tab becomes Tasks once this is built. Reminders before and after a deadline are sent by the server; the screen shows when the next goes.
- Source today: not yet (S9).

### Booth staff passes (S10), no screen drawn

- Needs: per exhibitor, staff passes given (from its package, or set by hand) and used; set by hand. On Exhibitors (S1), "{used} of {given} passes" per row.
- Source today: not yet (S10). The exhibitor assigns them to its stand team ([[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S7, [[D-52 Each stand team member gets their own Event Ring and pass]]).

### Pavilions (S11), no screen drawn

- Needs: the setting (off by default); pavilions with name and flag or logo; add, edit, remove; put exhibitors (and so their booths) in a pavilion. The floor map (S3) shows each pavilion's booths together.
- Source today: not yet (S11). What the app's map and search show is [[F-23 Events During]]'s.

### Floor map zones (S12), no screen drawn

- Needs: on a hall (S3), its zones: name, kind (lounge, stage, meeting tables, activity area, other) and where on the plan; **+ Add a zone**, edit, remove.
- Source today: not yet (S12). Meetings and activities using a zone as their place wait on their own features.

### Sectors (S13), no screen drawn

- Needs: the event's sectors (a list the organizer sets: add, rename, remove, reorder); each exhibitor's and each catalogue item's sectors, shown on Exhibitors and on Catalogue review. Whether the list is offered as a registration question waits on the fixed form ([[D-69 One registration form for every event]]): the form's questions are fixed in the first release, so this list asks nothing for the form.
- Source today: not yet (S13). The company matching its sectors to the event's is [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S9.

### Product browsing (S14), no screen drawn

- Needs: the setting that switches product browsing on for the event. What visitors search (name, company, country, sector) is the app's ([[F-23 Events During]]).
- **Make Enquiry is later** (Omar Fostok, 2026-12-22): no enquiry counts here. An enquiry is never a lead ([[D-51 A lead is someone who connected or met]]).
- Source today: not yet (S14).

### Featured products and home banners (S15) · later

- Later: sponsors and promotion come later (Omar Fostok, 2026-12-22). Nothing asked.

### Profile completeness (S16), no screen drawn

- Needs: per exhibitor on Exhibitors (S1), complete or what it lacks (logo, description, contact details, sectors, at least one approved item); **Remind**, which sends the exhibitor an app message listing what is missing, and when it was last reminded.
- Source today: not yet (S16). The exhibitor's side of the same check is [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S2.

### Downloadable floor plan (S17), no screen drawn

- Needs: the setting (off by default). The file itself (each hall with booths and zones) is made by the server for the app; the Dashboard only switches it and shows whether one is ready.
- Source today: not yet (S17).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The event's exhibitors with booths, team count, payment, state, tab counts | — | ❌ | [[S-123 Exhibitors & Booths Story\|S-123]] S1 |
| Search Social Pin companies for an invitation | — | ❌ | S2 |
| Invite a company (paid or free booth, package, file requests) | — | ❌ | S2, S8 |
| The licence's exhibitor limit: used of the limit; an accept refused at the limit, and a notice to the organizer | — | ❌ | S2, [[D-78 Licences in the first release\|D-78]], [[FR-55 Licences Frontend Requirements\|FR-55]] |
| Halls: list, add, upload or replace the floor plan | — | ❌ | S3 |
| Booths: list per hall, add, assign, free, move | — | ❌ | S3, S8 |
| Catalogue items to review at this event (company-level products, new or edited); approve; send back with a note | — | ❌ | S4, [[D-51 A lead is someone who connected or met\|D-51]] |
| Lounges: list with who gets in and how bought; add, edit, remove (Owner and Staff) | — | ❌ | S5, [[D-75 Three team roles across all company events\|D-75]] |
| File requests: list, add; the exhibitors-by-requests grid | — | ❌ | S6 |
| Applications: the setting and share link, the questions, the list; approve with a package, decline with a reason | — | ❌ | S7 |
| Booth packages: list, add, edit, remove; whether exhibitors pick their booth and until when | — | ❌ | S8 |
| Tasks: list, add, edit, remove; the exhibitors-by-tasks grid with overdue; the next reminder | — | ❌ | S9 |
| Staff passes per exhibitor: given, used; set by hand | — | ❌ | S10 |
| Pavilions: the setting; list, add, edit, remove; assign exhibitors | — | ❌ | S11 |
| Zones per hall: list, add, edit, remove | — | ❌ | S12 |
| Sectors: the event's list; the sectors of each exhibitor and item | — | ❌ | S13 |
| The product browsing setting | — | ❌ | S14 |
| Profile completeness per exhibitor; Remind (an app message), last reminded | — | ❌ | S16 |
| The downloadable floor plan setting, and whether the file is ready | — | ❌ | S17 |

## Behaviour expectations

- Refetch / realtime: none; each tab on open and after a change; the tab counts refetch with the Exhibitors tab; the licence's exhibitors used refetch with the Exhibitors tab and after an invitation.
- Caching keys: `event:{id}:exhibitors`, `event:{id}:halls`, `hall:{id}:booths`, `hall:{id}:zones`, `event:{id}:catalogue:to-review`, `event:{id}:lounges`, `event:{id}:file-requests`, `event:{id}:tasks`, `event:{id}:applications`, `event:{id}:packages`, `event:{id}:pavilions`, `event:{id}:sectors`, `companies:search:{q}`, `company:{id}:licence` (shared with FR-55).
- Pagination / ordering: exhibitors by name; applications oldest first; booths by name within a hall; catalogue items oldest first; short lists unpaged unless the backend says otherwise.
- A catalogue item just approved or sent back keeps its row with the result until the tab is left.
- Role-aware UI ([[D-75 Three team roles across all company events]]): the organizer's Owner and Staff see and change everything here; a Door scanner never reaches this screen. The server refuses on its own.
- Options off by default (S7, S11, S17, product browsing in S14): the screen hides what an option drives while it is off.
- Amounts: booth and package prices shown as the server returns them, marked simulated until Stripe.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not on the company's events team, or a Door scanner | to be defined by [[S-123 Exhibitors & Booths Story\|S-123]] S1, S5 | Back to the workspace chooser |
| 409 company already invited or exhibiting | to be defined by S2 | Show its current state |
| 409 the licence's exhibitor limit reached | to be defined by S2 ([[FR-55 Licences Frontend Requirements\|FR-55]]) | The notice with a link to the licence |
| 409 booth already assigned, of another size, or exhibitor has not accepted | to be defined by S3, S8 | Refetch the floor map |
| 409 catalogue item already reviewed | to be defined by S4 | Refetch, show its result |
| 409 remove a package a company holds; an application already answered | to be defined by S7, S8 | Refetch the list |
| 400 invalid floor plan file (type, size); a lounge with no level; a missing name or deadline | to be defined by S3, S5, S9 | The field's error under it |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card. Open question on [[S-123 Exhibitors & Booths Story|S-123]]: which of S7 to S13, S16 and S17 are in the first release ([[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] already counts on S7, S8, S10, S13 and S16). Answered: who adds and changes lounges ([[D-75 Three team roles across all company events]]), enquiries later and never a lead, products at company level ([[D-51 A lead is someone who connected or met]]), the exhibitor limit ([[D-78 Licences in the first release]]).
- The paid booth and the packages wait on the checkout in [[FR-27 Payments & Orders Frontend Requirements|FR-27]].

## Sign-off

- Approved by: khaled · on: 2026-12-04 (S1–S6 as written then)
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-123: S1 vouchers on FR-58; S2 the licence's exhibitor limit, the accept refused and the organizer told; S4 company-level products reviewed per event; S5 lounges added, edited and removed by Owner and Staff; S7–S14, S16 and S17 added (no screen drawn), S14's enquiries and S15 later; the S-123, D-51, D-74, D-75 flags cleared and the 2026-12-09 S-123 flag answered; waiting on the backend's review
- 2026-12-22 · sent back to `draft` by the backend. For `/frontend`, missing against S-123: **(1) S3, where a booth sits on the hall's plan** (set it, move it): "What is set here is what the app's floor map shows", and FR-23 reads `x`, `y` per booth and an `entrance` from here; only the zones (S12) have a place on the plan. **(2) S3, editing a booth's name and size.** **(3) S7, the company's side of an application** (open the share link, read the questions and packages, send it): this list gives it to FR-57 S2 and FR-57 gives it back; one of the two has to ask for it. **(4) S6**, an exhibitor still at Invited is asked for its files only once it accepts. S9, S11, S12 and S17 wait on the open question of the first release · `/backend`
