---
id: S-59
type: story
module: events
feature: exhibitor
status: approved
scope: feature
screens: [s63, s64, s65, s72, s73]
approvedBy: "Omar Fostok"
approvedAt: 2026-11-30
owner: "Omar Fostok"
depends: ["D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "D-42 An organizer is an approved company"]
related: ["S-29 Companies Story", "S-33 Ring Invitations & Join Story", "S-47 Event Ring Auto-creation Story", "S-49 Events Before Story", "S-53 Events During Story", "S-64 Meetings Story", "S-69 Payments & Orders Story", "S-89 Gemma AI Story", "F-49 Exhibitors & Booths", "F-51 Event Analytics & Reports", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "D-43 An organizer sees only what the attendee gave at registration", "Ring Access Model"]
created: 2026-10-18
updated: 2026-12-01
tags: [story, story/approved, module/events, layer/business]
---

# Exhibitor · User Story

> ⚠ Affected by [[D-74 Exhibitors publish vouchers, staff scan them]] (2026-12-22): exhibitor vouchers (new feature): exhibitors publish, shown at once, organizer can hide, staff scan the visitor's code, one use per person by default, exhibitor pays, counts only

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): S3, S5 and S6 shipped (backend main 056bbe7, 86a4826, 3f453a7, the B-34 fix 6dfabe5). Not built: a paid booth's checkout (refused until F-27) and deck and video views (always 0). Readings for the PM: accepting a free booth approves the stand at once, with no organizer review; one answer only; the booth price is set per invitation; Discoverable is settable in any status, and an undiscoverable company's owner is still matched as a person; a lead who connected only with a colleague shows the owner just their Pin name (the card they show the owner), a product decision. For /pm

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): S2 shipped on backend main 5ba81b1. Readings the code took that S-59 does not settle: only an invitation to the card Ring of an ACTIVE company puts someone on the team (not a join code or join request); the stand is for the team (owner and ACTIVE team rows); the team can be set only once the exhibitor is APPROVED; a held visitor RSVP is taken over by the stand, and taking someone off cancels it; the exhibitor level's staff passes are not a cap (50 per save); a person taken off keeps their Event Ring but event mode and the pass close; leaving the company ends their stand places at events not over. For /pm

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): S1 shipped on backend main 490c16c. Two readings the code took on S-59's open questions, until they are decided: (1) a draft's Ring is listed in its owner's GET /rings before Finish, with no members; (2) a company PENDING_REVIEW, REJECTED or SUSPENDED is 404 E_BUSINESS_01 on GET, PATCH and Finish, its owner included, and still counts for one per person; only GET /businesses/mine tells the owner it exists. Also taken: going back to an earlier step never lowers setupStep. For /pm

**Feature:** [[F-24 Exhibitor]] · **Status:** Approved 2026-11-30 by Omar Fostok, rewritten that day against the app as built and his decisions (first approved 2026-10-25 by khaled); how the setup saves added 2026-12-01 on his decision · **Frontend Requirements:** [[FR-24 Exhibitor Frontend Requirements]] · **API Integration:** not yet (backend not built)

An exhibitor is a **company** ([[D-42 An organizer is an approved company|D-42]]): the same company may exhibit at one event and organize another. Its owner sets up a business account once, which creates the company and its first company Ring; the team joins it; an organizer invites the company to an event, the owner accepts and pays for the booth, and at the event the stand team handles meetings and sees how the booth did. This story is the exhibitor's side in the app; the organizer's side is in the Dashboard ([[F-49 Exhibitors & Booths]]).

**What the app shows today** (`social_pin` `main`, demo data): s63, s64, s65 and the exhibitor tools are built on **demo data only** (booth A07, demo requests and figures); no exhibitor, booth, business or analytics endpoint exists. Each part says what the app shows today.

## Persona

The company's **owner** (User B), who sets up the business account and accepts the organizer's invitation; the **stand team**, colleagues who work the booth. The organizer works in the Dashboard and is not on these screens.

## Stories

### S1 · Business account setup ([[Screen Index#s63|s63]])

**As a** person setting up my company, **I want** one setup that creates the company and its Ring **so that** my business lives beside my personal Rings.

Acceptance criteria:
- [ ] Reached from **YOUR BUSINESS ACCOUNT** on My companies ([[Screen Index#s72|s72]], [[S-29 Companies Story|S-29 S1]]) and from "Exhibiting?" → *Set up* on the tickets screen ([[S-49 Events Before Story|S-49 S3]]); "Set up once, use at every event".
- [ ] The setup asks for the company: name, industry and activity, address, phone and email, website (its domain is what s73 shows, [[S-29 Companies Story|S-29 P6]]), social links, about, logo, a video and files (PDF, PPT or links).
- [ ] **The setup saves as it goes** (decided by Omar Fostok 2026-12-01):
  - **Step 1 saves** and creates **the company, as a draft, together with its first company Ring** ([[S-29 Companies Story|S-29 P2]]): the person becomes the company's owner and the Ring's owner. Both or neither.
  - **Each later step saves** when it's done.
  - **The last step, *Finish*, makes the company active**: listed, and open to its team. The Ring forms in the hub with the Ring-creation motion; the company appears on s72 as *Owner* ([[S-29 Companies Story|S-29 S13]]).
- [ ] **Stopping halfway** keeps the draft, listed for nobody. My companies' *Business account* row reads **"Finish setting up {name}"** and reopens the setup **at the step where I stopped** ([[S-29 Companies Story|S-29 P13]]).
- [ ] **One business per person** ([[S-29 Companies Story|S-29 P14]]): once I have one, draft or active, the setup doesn't start a second, and the server refuses a second creation.
- [ ] The app never creates the Ring on its own: only the setup's step 1 makes it, with the company.

**Today:** built as a demo: the name and several rows come from my own Pin, every row and the uploads say "Coming soon", there's no logo upload, and *Create business Ring* only shows "Business Ring created" and opens the meeting requests; no company and no Ring are created.

### S2 · The team on the stand ([[Screen Index#s63|s63]])

**As a** company owner, **I want** my colleagues on our team and on the stand **so that** they appear on our card, can be met and can get in.

Acceptance criteria:
- [ ] Colleagues **join through S-33's invitations** ([[S-33 Ring Invitations & Join Story]]); one who accepts is part of the company, listed on their s72 even before any Ring ([[S-29 Companies Story|S-29 P12]]).
- [ ] **At an event, each stand team member is registered as an exhibitor of that event** ([[D-52 Each stand team member gets their own Event Ring and pass|D-52]]): they get **their own Event Ring and pass**, like any attendee ([[D-45 Each attendee owns their own Event Ring|D-45]], [[S-47 Event Ring Auto-creation Story]]), their level reading **"Exhibitor · {company}"**, and **buy no ticket**.
- [ ] A team member sees the company Ring as a member does, never a membership row ([[Ring Access Model]]).

**Today:** "Team on the stand" shows only me ("Owner · can accept meetings"); *Invite a colleague* says "Coming soon". No passes or Event Rings for colleagues.

### S3 · The booth: invitation, payment, assignment, files ([[Screen Index#s64|s64]], [[Screen Index#s65|s65]])

**As a** company owner, **I want** the organizer's invitation, my booth, my payment and the files they ask for in the app **so that** I don't need the Dashboard at the venue.

Acceptance criteria:
- [ ] **The organizer invites the company** to an event in the Dashboard ([[F-49 Exhibitors & Booths]]); the owner sees the invitation in the app and **accepts** it.
- [ ] Accepting **pays the booth price through the same checkout as tickets** ([[S-69 Payments & Orders Story|S-69]]): the simulated checkout on development and staging until Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]); **a free booth skips payment**. The booth is never bought as a ticket on s50 ([[S-49 Events Before Story|S-49 S3]]).
- [ ] **Then the organizer assigns the booth**; the app shows it ("Booth A07").
- [ ] The app shows the booth, **the payment status**, and **the organizer's file requests**, with **an upload per item**; a fulfilled request shows the uploaded file's name.
- [ ] **No "Message the organizer" in v1** (decided by Omar Fostok 2026-11-30).

**Today:** none of it: the booth is a fixed "A07"; there is no invitation, payment status or file request; s65 shows a "Message the organizer" row (Coming soon), against the last criterion.

### S4 · Incoming meetings ([[Screen Index#s64|s64]])

**As an** exhibitor, **I want** my meeting requests in one list **so that** I never miss one.

Acceptance criteria:
- [ ] "Meeting requests", "{company} · Booth {booth}"; *Need action · N*, *Accepted · N*, *Declined*. Each request: who (or the company, for another exhibitor), when they asked for, their note.
- [ ] Accepting, offering slots and declining with a reason are the Meetings story's ([[S-64 Meetings Story]]); this screen links it.
- [ ] *See booth analytics* → s65.
- [ ] Empty states: "Nothing is waiting on you. New requests land here." / "Nothing declined yet."

**Today:** built on two demo requests; *Accept — offer slots* and *Decline* (with reasons "Fully booked", "Not a fit", "Suggest another day") change only the screen; nothing is sent.

### S5 · Discoverable via Gemma ([[Screen Index#s64|s64]])

**As an** exhibitor, **I want** to let the assistant suggest us to attendees **so that** the right people find our stand.

Acceptance criteria:
- [ ] "Discoverable via Gemma" / "Let the assistant suggest us to visitors": when on, **Smart Match may suggest the exhibitor** to attendees ([[S-53 Events During Story|S-53 S6]]).
- [ ] **It never sends meeting requests by itself** (decided by Omar Fostok 2026-11-30); every request comes from a person (S4).
- [ ] Default off; a change takes effect for future suggestions.

**Today:** the switch is on s64, **on by default**, kept on the screen only.

### S6 · Booth analytics and leads ([[Screen Index#s65|s65]])

**As an** exhibitor, **I want** to see how my booth did and export my leads **so that** I can follow up after the event.

Acceptance criteria:
- [ ] **Counts, never names** ([[D-51 A lead is someone who connected or met|D-51]]): QR scans, Rings opened, deck and video views, per day and by hour, worked out by the server. **Nobody is listed for opening the Ring.**
- [ ] **Leads are only attendees who connected with the exhibitor or met them.**
- [ ] **The leads CSV** holds, per lead: the name, the Pin name, **only the fields that person's card shows the exhibitor**, how they became a lead (**connected** or **met**) and **when**. **No email unless their card shows it.** "Export leads" makes the file once and shares it through the phone's share sheet.
- [ ] The organizer sees the same leads only as counts ([[F-51 Event Analytics & Reports]]).

**Today:** built on demo figures (QR scans, Rings opened, video clicks; scans by hour), but a **"Who opened your Ring"** list names visitors ("opened your deck", "watched the video"), against the first criterion; "Leads export · CSV · {rings opened} rows" counts everyone who opened the Ring; *Export leads*, *Share report* and the CSV say "Coming soon"; no columns are defined.

### The exhibitor tools on the event (s49)

- [ ] On the event landing, an exhibitor of that event sees "You exhibit · Booth {booth}" with *Incoming meetings* (S4) and *Booth analytics* (S6) ([[S-49 Events Before Story|S-49 S2]]).

**Today:** the panel is built, shown only to an exhibitor (`4912ec8`); the same rows also sit on s63.

## States and motion the design asks for

- Motion: finishing the business account **forms the company Ring** with the Ring-creation motion (brief §9.1). **Today:** a snackbar only.
- States: the setup new, saved part-way (a draft, "Finish setting up {name}"), finished (active).
- States: requests need action, accepted, declined, none (brief §9.2); invitation received, booth paid or free, booth assigned, files requested and uploaded (brief §9.3); analytics with and without leads.

## Rules the backend already enforces

- `POST /rings` allows `type = CORPORATE`, but the company Ring is made by the setup with the company, so neither exists without the other ([[S-29 Companies Story|S-29 P2]]); the app doesn't create it on its own.
- Membership is private: a team member never reads their own membership row; viewers see the company Ring's view, not its members ([[Ring Access Model]]).
- `EventParticipant.role` tells an exhibitor from a visitor inside one registration ([[D-52 Each stand team member gets their own Event Ring and pass|D-52]]).
- No service writes `AnalyticsEvent` yet; S6's counts are zero until one does.

## Open questions

- **Decided 2026-11-30:** leads and counts ([[D-51 A lead is someone who connected or met|D-51]]); the stand team's Event Rings and passes ([[D-52 Each stand team member gets their own Event Ring and pass|D-52]]); exhibitors are companies ([[D-42 An organizer is an approved company|D-42]]); the booth's invitation, payment and assignment (S3); no "Message the organizer" in v1; "Discoverable via Gemma" only lets Smart Match suggest.
- **Decided 2026-12-01:** the setup saves after step 1 (a draft company with its first Ring), then step by step; *Finish* makes it active (S1, [[S-29 Companies Story|S-29 P13, P14]]).
- What *Business account* reads if a company is later **under review, rejected or suspended** (the stored status has those too), and whether a draft's Ring shows in My Rings before *Finish*: not decided (asked by [[BD-15 Companies Backend Delivery]], 2026-12-01).
- Booth prices and Social Pin's fee on them: with the fee and refund cards ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]], *Still open*).

## Log

- 2026-11-30 · `tickets/pm/M-05-events/F-24-exhibitor/S-59-rewrite-draft` · rewritten as one set of parts (S1–S6, plus the exhibitor tools) against the app as built (`social_pin` `main`, demo data) and Omar Fostok's decisions of 2026-11-30: the old task blocks S7 (setup → company and Ring) and S8 (analytics and CSV) folded into S1 and S6; D-51 (leads only who connected or met; counts; the CSV with what each lead's card shows), D-52 (the stand team with their own Event Ring and pass), D-42 (exhibitors are companies), S-29 P2 (the setup creates the company and its Ring), S-33 invitations for the team; S3 the booth: invited in the Dashboard (F-49), accepted and paid in the app through the simulated checkout (D-44; free skips payment), then assigned; file requests with an upload per item; no "Message the organizer" in v1; S5 "Discoverable via Gemma" never sends requests by itself; S4 links the Meetings story. What the app shows today per part. Cleared the D-51, D-52 and two S-29 flags. Back to `draft` for Omar Fostok's review.
- 2026-11-30 · F-24's *Decisions* list written (D-42, D-43, D-51, D-52), its four flags cleared; flagged [[FR-24 Exhibitor Frontend Requirements]] (its own three flags are `/frontend`'s).
- 2026-11-30 · [[S-29 Companies Story]]'s two links to the old S7 repointed to S1; flagged [[FR-25 Post-Event Frontend Requirements]] for its S7 / S8 links; for `/frontend`.
- 2026-12-01 · `tickets/pm/M-05-events/F-24-exhibitor/S-59-setup-saves` · decided by Omar Fostok: how the business account setup saves (S1). Step 1 saves and creates the company as a draft with its first company Ring; each later step saves; *Finish* makes it active, listed and open to its team. An owner who stops halfway keeps the draft, listed for nobody, and *Business account* reads "Finish setting up {name}", reopening the setup at the step where they stopped (S-29 P13); one business per person, a second creation refused (S-29 P14). The BD-15 flag cleared; its other question (the row for a company under review, rejected or suspended) is under *Open questions*, with whether a draft's Ring shows in My Rings. The story stays approved (it records Omar Fostok's decision). Flagged [[FR-24 Exhibitor Frontend Requirements]] and [[BD-15 Companies Backend Delivery]].
