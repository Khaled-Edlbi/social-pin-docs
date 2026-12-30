---
id: S-121
type: story
module: dashboard
feature: tickets-registration
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "Omar Fostok"
depends: []
affects: ["F-48 Attendees", "F-22 Events Before"]
related: ["D-69 One registration form for every event", "D-78 Licences in the first release", "S-129 Licences Story", "D-71 Event messages go by email only", "S-120 Event Setup & Publishing Story", "F-36 Gemma AI", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-53 A freed team seat is reassigned or released and refunded", "D-43 An organizer sees only what the attendee gave at registration", "S-69 Payments & Orders Story", "S-49 Events Before Story", "S-120 Event Setup & Publishing Story", "F-27 Payments & Orders", "D-54 The organizer refunds in full until the event starts"]
pending: []
created: 2026-12-04
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Tickets & Registration · User Story

> ⚠ Affected by [[BD-47 Tickets & Registration Backend Delivery]] (2026-12-30): S2 the full price is back, shown and charged, once an early bird ends (main ca2d955), which closes that open point of the 2026-12-28 flag; a new event is Free RSVP, so it has no ticket levels until its access is changed. For /pm

> ⚠ Affected by [[BI-32 Tickets & Registration Backend Integration]] (2026-12-28): S1-S6, S10, S12 and S16 are on main, so Not available yet is out of date. Open: S2 the early-bird price is still charged after it ends; S16 the server accepts a cancel once started or with nobody registered. For /pm

**Feature:** [[F-47 Tickets & Registration]] · **Status:** Approved 2026-12-22 by Omar Fostok (S1–S6 first approved 2026-12-04 by khaled; S3 the fixed form, S10, S12 and S16 in; S10's licence limit and S16's email 2026-12-22; S7–S9, S11, S13–S15, S17, S18 later) · **Frontend Requirements:** [[FR-47 Tickets & Registration Frontend Requirements]] · **Backend Integration:** [[BI-32 Tickets & Registration Backend Integration]] · **Verified by:** [[QB-31 Tickets & Registration QA Backend]], [[Tickets & Registration QA Frontend]]

The organizer decides how people get into an event: free levels (an RSVP) and paid ones, their prices, early-bird prices, capacity and what each includes, and the questions every attendee answers when they register. The app's tickets and payment screens ([[F-22 Events Before]], s50, s51) show and sell what is set here; the checkout is [[F-27 Payments & Orders]]. Paid levels sell through a simulated checkout on development and staging and are not on sale in production until Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]). The organizer also follows every paid order, team bookings included ([[D-53 A freed team seat is reassigned or released and refunded]]). The screens are Organizer · Tickets & registration, Orders and Ticket dialogs on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout), with the form on Organizer · Registration form. No backend route exists for any of it yet, and the checkout itself is not built ([[BD-27 Payments & Orders Backend Delivery]] is to do). An event is always one event; tickets belong to that event ([[D-55 One level of events only]]).

**In the MVP:** S1 to S6 (S3 is the one fixed form, [[D-69 One registration form for every event]]), S10, S12 and S16. **Later** (Omar Fostok, 2026-12-22): S7–S9 and S11 (the organizer's own questions), S13 add-ons, S14 donations, S15 timed entry, S17 payouts and fees, S18 invoices.

## Persona

The **owner** or a **staff** member of a licensed company's events team, setting up an event's tickets before it is published, then following its orders as they come in (TechSummit '26: Community pass, Visitor, Delegate, VIP, Exhibitor, Staff).

## Stories

### S1 · Ticket levels ([Organizer · Tickets & registration](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTickets))

**As an** organizer **I want** to see every level of my event with its price, sales and what it includes **so that** I know what people can buy and how full each level is.

Acceptance criteria:
- [ ] "Tickets and registration" · "What people choose on the app's tickets screen, and what they answer when they register." Tabs **Levels and questions** and **Orders** (S5). **+ Add a level**.
- [ ] The levels table: Level (its name and kind: "Free · RSVP", paid, "Business account and booth", "Given by your team only"), Price, Registered, Includes, On sale ("On sale: {window}", or "Sold out · {n}").
- [ ] Under it: "A full level shows as “Sold out” in the app but stays visible. The Exhibitor level sends the company to set up its business account and booth instead of paying here." ([[F-49 Exhibitors & Booths]].)
- [ ] A level "Given by your team only" is never sold; the team gives it from Attendees ([[F-48 Attendees]]).
- [ ] A level with a capacity is sold out once it is full; a team booking's seats count from when it is paid (S6).
- [ ] Not available yet: no route lists or saves levels.

### S2 · Add a level ([Organizer · Ticket dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTicketDialogs))

**As an** organizer **I want** to define a level once, with everything the app's tickets screen shows **so that** buyers can compare levels side by side.

Acceptance criteria:
- [ ] "Add a level" · "What people choose on the app's tickets screen." **Name**; **Paid** or **Free (RSVP)**.
- [ ] Paid: **Price, incl. tax**, **Capacity**, **Early-bird price** (optional) and **Early bird ends**, with the line "Until 20 Nov the app shows $120 with "Early bird · ends 20 Nov" and $160 struck through."
- [ ] Free: **Capacity**; "A free level is an RSVP: no checkout, no order."
- [ ] **What it includes**: the event's parts to tick (talks day 1, talks day 2, exhibitor floor, workshops, VIP lounge, speakers dinner in the design); "Compare in the app lists these side by side for every level."
- [ ] **Label on the card**: None or Popular.
- [ ] Cancel, **Add level**.
- [ ] Not available yet: no route.

### S3 · The registration form ([Organizer · Registration form](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgForm))

**As an** organizer **I want** one short form, the same for every event, ready as it is **so that** I get what I need for each attendee, and Smart Match gets what it needs, without building a form ([[D-69 One registration form for every event]]).

Acceptance criteria:
- [ ] **Registration form** · "What people fill in to register for {event}, inside the app. You see these answers on Attendees and nothing else of their Social Pin profile." ([[D-43 An organizer sees only what the attendee gave at registration]].)
- [ ] **The form** · "The same short form for every event. It is ready as it is: nothing to set up." Five questions, in this order:
  - **Full name**, always asked · "Filled in from their profile; they can change it for this event".
  - **Email**, always asked · "Filled in from their account. The confirmation and reminders go here".
  - **Company and role**, optional · "Filled in from their profile; they can leave it empty".
  - **Industry**, optional · "One choice from a list. Smart Match uses it". The list is fixed and the same for the whole app: **Technology, Finance, Health, Education, Retail, Food and hospitality, Manufacturing, Media and marketing, Government and nonprofit, Other** ([[D-69 One registration form for every event]]).
  - **"What do you want to get out of this event?"**, optional · "Several choices: meet people, find suppliers, learn, hire, invest. Smart Match uses it". The five choices are fixed: **meet people, find suppliers, learn, hire, invest**.
- [ ] "Your own questions, and questions that depend on an answer or a ticket level, come in a later release." No **+ Add a question** (S7–S9, S11 are later).
- [ ] **What people see**, a preview of the form in the app: "Register for {event}" · "{level} · {dates}", the five questions, **Continue**; "Name, email, company and role are filled in from their Social Pin account. They can change them for this event. Industry and goal are answered here." · "The organizer sees only what you write here. Industry and goal also help Smart Match suggest people to meet."
- [ ] Industry and goal are used **only by Smart Match** at the event ([[F-36 Gemma AI]]); other attendees never see any answer. The organizer sees them on Attendees, as every answer ([[D-43 An organizer sees only what the attendee gave at registration]]).
- [ ] **The Damascus event is free to join**: it registers with this form and a free level, with no checkout ([[D-69 One registration form for every event]]).
- [ ] Not available yet: no route saves registration answers; the fixed fields are not stored.

### S4 · A simulated checkout until Stripe ([Organizer · Tickets & registration](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTickets), [Organizer · Ticket dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTicketDialogs))

**As an** organizer **I want** to know where paid levels really sell **so that** I never think money moved when it did not.

Acceptance criteria:
- [ ] On development and staging, a notice above the levels, tagged with the environment ("Staging"): "Paid levels use a simulated checkout" · "On development and staging, “Test payment: no money moves” takes the payment and registers the person for real. In the production app paid levels show as not on sale until Social Pin connects Stripe. Free levels work everywhere."
- [ ] In production, before Stripe is connected: "Paid levels aren't on sale yet: the app shows them as "Not on sale yet" until Social Pin connects payments. Free levels are open as usual." The table's **In the app** column reads Open for a free level and Not on sale yet for each paid one.
- [ ] Every amount from a simulated payment is marked simulated wherever it shows (orders, attendees, reports).
- [ ] Not available yet: the checkout is [[F-27 Payments & Orders]]'s, and it is not built.

### S5 · Orders ([Organizer · Orders](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOrders))

**As an** organizer **I want** every paid order of my event in one list **so that** I can answer a buyer's question about it.

Acceptance criteria:
- [ ] The Orders tab: "Every paid order for {event}. Free RSVPs aren't orders: find them on Attendees."
- [ ] Tiles: Orders ("Since {date}"), Paid seats ("Out of the levels’ capacity"), the total taken ("Simulated · no money moved"), Team bookings.
- [ ] Chips **Single tickets** and **Team bookings**.
- [ ] The table: Order (when), Booked by (name and email), Level, Seats, Total, Status ("Paid · simulated"; for a team, for example "Team · 1 waiting, 1 freed" or "Team · 1 seat released").
- [ ] The count line: "Showing {n} of {total} orders · every one simulated: no money moved, no receipt issued".
- [ ] An order the organizer refunded, or that a take-down refunded, shows **Refunded** (simulated until Stripe), and its seats go back to the level's capacity ([[D-54 The organizer refunds in full until the event starts]]; the refund itself is made from Attendees, [[S-122 Attendees Story|Attendees · S6]]).
- [ ] A row opens the order: "{id} · {when}", "{level} · {seats}", "Booked by {name} · {total} incl. tax · simulated", then one line per seat (S6); a single ticket's line reads "Registered · answered the questions".
- [ ] Not available yet: no route lists an event's orders.

### S6 · Team bookings ([Organizer · Orders](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgOrders))

**As an** organizer **I want** to see where each seat of a team booking stands **so that** I know who is coming and which seats may come back on sale.

Acceptance criteria:
- [ ] One line per seat: "Seat 1 · {booker}" ("The booker · registered"); a teammate who accepted ("Accepted {date} · registered"); "Invitation waiting" ("Sent {date} · freed on {date} if nobody answers"); a freed seat ("Freed {date}", with what the booker can still do and until when); a released seat ("Released {date}": refunded to the booker and back on sale).
- [ ] The rule under the order, as decided in [[D-53 A freed team seat is reassigned or released and refunded]]: "A team's seats came out of the level's capacity when it was paid. A seat is freed if the teammate declines, or hasn't answered 7 days after the invitation (at the latest 3 days before the event). The booker then has 3 days, at the latest until the day before the event, to invite someone else or release it; after that it's released automatically. Who was invited stays with the booker until they accept."
- [ ] The organizer sees a teammate's name only once they have accepted.
- [ ] A released seat on a paid level is refunded to the booker (simulated until Stripe) and goes back on sale; on a free level it just goes back to the event.
- [ ] Not available yet.

S7 to S18 come from the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#flows) research (2026-12-07): a registration form built from question types, and the ways of selling the competitors offer. Every amount is simulated until Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]), and the organizer still sees only what the attendee gave at registration ([[D-43 An organizer sees only what the attendee gave at registration]]). S10 and S12 are drawn on Organizer · Registration form and are in the MVP; S16 stays as written; S7–S9, S11, S13–S15, S17 and S18 are **later**, not the MVP (Omar Fostok, 2026-12-22), and have no screens yet.

### S7 · More question types · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22; the organizer's own questions, [[D-69 One registration form for every event]]). The criteria are kept for when it comes.

**As an** organizer **I want** more kinds of question than short text and choices **so that** the form asks for exactly what the event needs.

Acceptance criteria:
- [ ] "Add a question" (S3) offers, beside Short text, One choice and Several choices: **Long text**, **Dropdown**, **Number**, **Date**, **File** and **Consent** (a box to tick, with the terms it agrees to).
- [ ] Each question is Required or Optional, as today.
- [ ] A File answer is seen only by the organizer's team, on the attendee (S12, [[F-48 Attendees]]).
- [ ] Not available yet.

### S8 · Conditional questions · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22; [[D-69 One registration form for every event]]). The criteria are kept for when it comes.

**As an** organizer **I want** a question shown only when an earlier answer matches **so that** people are not asked what does not apply to them.

Acceptance criteria:
- [ ] Any question can be set to show only when an earlier choice question has a given answer (for example "Dietary needs: other" shows "Tell us more").
- [ ] A hidden question is never required.
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S9 · Questions per ticket level · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22; [[D-69 One registration form for every event]]). The criteria are kept for when it comes.

**As an** organizer **I want** to ask speakers, students or VIPs different questions on the same form **so that** each level answers only what matters for it.

Acceptance criteria:
- [ ] Each question can be limited to some ticket levels (S1); the others never see it.
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S10 · Registration window and limits ([Organizer · Registration form](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgForm))

**As an** organizer **I want** to set when registration opens and closes and how much one person may take **so that** registration runs on its own.

Acceptance criteria:
- [ ] **Registration window** on the Registration form screen: **Opens**, **Closes**, apart from each level's own sale window (S1).
- [ ] **Total capacity** for the event, on top of each level's capacity: "{n} of {total} registered. Each ticket level also has its own capacity, set on Tickets."
- [ ] **Limit per person**: a limit of tickets per person.
- [ ] Before it opens and after it closes, the app's tickets screen says so.
- [ ] **The licence's attendee limit** comes on top of both: it counts registrations **across the licence year on all the company's events**, and a **cancellation frees the place** ([[D-78 Licences in the first release]]). New registrations stop at the limit, on every event of the company, and the app's tickets screen shows the event as full; the owner is warned at 80% and at 100% ([[S-129 Licences Story|Licences · S3]]).
- [ ] Not available yet.

### S11 · Form library · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22; [[D-69 One registration form for every event]]). The criteria are kept for when it comes.

**As an** organizer **I want** to save a form and reuse it on another event **so that** I do not rebuild the same questions every time.

Acceptance criteria:
- [ ] A form (its questions, types, conditions and levels) can be saved under a name for the company.
- [ ] A new event can start from a saved form; changing it there does not change the saved one.
- [ ] Not available yet.

### S12 · Edit answers ([Organizer · Registration form](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgForm))

**As an** organizer **I want** to correct an attendee's answers, and let them edit their own until a cut-off **so that** a typo in a name does not reach the badge.

Acceptance criteria:
- [ ] **Editing answers**: "Your team can correct anyone's answers from their row on Attendees at any time." ([[S-122 Attendees Story|Attendees · S2]]). Recording the change in the event's activity log comes with that log, later ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S12]]).
- [ ] **Attendees can edit their own answers** · "In the app, until the cut-off below." · **Cut-off**, a date the organizer sets.
- [ ] Not available yet.

### S13 · Add-ons · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** to sell extras with a ticket **so that** a buyer pays once for a workshop seat, parking, a dinner or merchandise.

Acceptance criteria:
- [ ] An add-on has a name, a price, a capacity and the levels it can be added to.
- [ ] The buyer picks add-ons at checkout ([[F-27 Payments & Orders]]); the order shows them (S5).
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S14 · Donation and pay-what-you-want · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer of a fundraiser **I want** the buyer to choose the amount **so that** people give what they can.

Acceptance criteria:
- [ ] A level can be **Pay what you want**, with a minimum, and an optional suggested amount.
- [ ] A donation can be added to any order, with suggested amounts.
- [ ] The order shows the amount chosen (S5).
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S15 · Timed entry · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer **I want** to sell tickets by time slot **so that** a venue that holds 200 at once can sell 1,200 in a day.

Acceptance criteria:
- [ ] A level can be split into time slots, each with its own capacity.
- [ ] The buyer picks a slot; the pass shows it, and check-in ([[F-50 Check-in]]) reads it.
- [ ] An option, off unless the organizer turns it on.
- [ ] Not available yet.

### S16 · Cancel the event and refund everyone

**As an** organizer **I want** to cancel an event and refund every order at once **so that** nobody has to ask.

Acceptance criteria:
- [ ] **Cancel the event** asks to confirm, refunds every paid order in full (simulated until Stripe) and tells everyone registered **by email** and in the app ([[D-71 Event messages go by email only]]).
- [ ] It is offered once someone has registered; before that, the organizer unpublishes instead ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S6]], [[D-67 One standard event, templates later]]).
- [ ] The event then reads Cancelled; it can be read, not changed or published again.
- [ ] It is the full refund of [[D-54 The organizer refunds in full until the event starts]], made to everyone at once.
- [ ] Not available yet.

### S17 · Payouts and fees · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As an** organizer's finance person **I want** to see what was sold, the fees taken and what is paid out and when **so that** our books match.

Acceptance criteria:
- [ ] Per event: gross sales, refunds, fees and the amount paid out, with the payout dates.
- [ ] Social Pin's fee shows once it is decided (still open on [[D-44 Paid tickets use a simulated checkout until Stripe is connected]]); until Stripe is connected every figure is simulated.
- [ ] Only someone granted refunds and payouts sees it ([[S-119 Organizer Account & Team Story|Organizer Account & Team · S10]]).
- [ ] Not available yet.

### S18 · Invoices and receipts · later

> **Later**, not the MVP (Omar Fostok, 2026-12-22). The criteria are kept for when it comes.

**As a** buyer paying on behalf of a company **I want** a proper invoice **so that** my company can pay or reclaim the tax.

Acceptance criteria:
- [ ] The organizer adds its company and tax details once; every paid order then carries an invoice from them.
- [ ] The buyer can add their own company and tax details at checkout.
- [ ] A donation (S14) gets a receipt.
- [ ] Not available yet; a simulated payment issues none (S5).

## States and motion the design asks for

- State: the dialogs open over their screen, which dims behind it.
- State: the production table before Stripe (S4) replaces the staging notice.
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature, and the checkout ([[F-27 Payments & Orders]]) is not built. The rules it must enforce: [[D-44 Paid tickets use a simulated checkout until Stripe is connected]], [[D-53 A freed team seat is reassigned or released and refunded]], [[D-43 An organizer sees only what the attendee gave at registration]], [[D-54 The organizer refunds in full until the event starts]], and a level is sold out once full ([[F-47 Tickets & Registration]]).

## Open questions

- Social Pin's fee on paid tickets: still open on [[D-44 Paid tickets use a simulated checkout until Stripe is connected]], on its own card when it is needed.
- Refunds outside a team booking's released seat: decided 2026-12-04 as [[D-54 The organizer refunds in full until the event starts]] (S5).

## Log

- 2026-12-04 · written from Organizer · Tickets & registration, Orders and Ticket dialogs of the Social Pin Dashboard design · `/pm`
- 2026-12-04 · the cards it builds on moved from `depends` to `related`, so the story is not held until they are done and can be approved now · `/pm`
- 2026-12-04 · S5: a refunded order shows Refunded and its seats go back to capacity, from [[D-54 The organizer refunds in full until the event starts]] · `/pm`
- 2026-12-09 · S7 to S18 added from the Dynamic Event Model research: question types, conditional and per-level questions, registration window, form library, edit answers, add-ons, donations, timed entry, cancel and refund everyone, payouts and fees, invoices; a partial refund is left out because [[D-54 The organizer refunds in full until the event starts]] allows only a full one. New scope, so the story is back to draft for approval on khaled's word · `/pm`
- 2026-12-09 · flagged [[FR-47 Tickets & Registration Frontend Requirements]]: S7-S18 added (question types, conditional and per-level questions, registration window, form library, edit answers, add-ons, donations, timed entry, cancel and refund everyone, payouts and fees, invoices); the story is back to draft. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-47-tickets-registration/S-121-dec-22-decisions` · updated to the 22 Dec decisions on Omar Fostok's word, from Organizer · Registration form: **S3 rewritten as the one fixed form** (D-69; industry one choice from a list, goal several choices, as drawn); S10 and S12 kept and linked to their screen; S7–S9, S11, S13–S15, S17, S18 marked later; the Damascus event free to join noted on S3; the D-55 and D-69 flags handled and cleared. New scope, waiting for approval · `/pm`
- 2026-12-22 · flagged [[FR-47 Tickets & Registration Frontend Requirements]]: 22 Dec decisions: S3 is now the one fixed form (Organizer · Registration form), no Add a question; S10 and S12 drawn on that screen; S7-S9, S11, S13-S15, S17, S18 later. For /frontend
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-47-tickets-registration/S-121-dec-22-answers` · S3: the fixed industry list and the five goal choices, used only by Smart Match, from D-69's answer; the D-69 flag cleared; the status line reads approved. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · S10: the licence's attendee limit counts registrations across the licence year on all the company's events, a cancellation frees the place, new registrations stop at the limit (D-78); S16: Cancel the event emails everyone, and is offered once someone has registered (D-67, D-71); the persona says a licensed company; both D-78 flags cleared. The story stays approved: the change records the owner's decision · `/pm`
