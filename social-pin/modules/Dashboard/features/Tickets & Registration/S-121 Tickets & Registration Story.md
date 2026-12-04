---
id: S-121
type: story
module: dashboard
feature: tickets-registration
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-04
owner: "khaled"
depends: []
affects: ["F-48 Attendees", "F-22 Events Before"]
related: ["D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-53 A freed team seat is reassigned or released and refunded", "D-43 An organizer sees only what the attendee gave at registration", "S-69 Payments & Orders Story", "S-49 Events Before Story", "S-120 Event Setup & Publishing Story", "F-27 Payments & Orders", "D-54 The organizer refunds in full until the event starts"]
pending: []
created: 2026-12-04
updated: 2026-12-04
tags: [story, story/approved, module/dashboard, layer/business]
---

# Tickets & Registration · User Story

**Feature:** [[F-47 Tickets & Registration]] · **Status:** Approved 2026-12-04 by khaled · **Frontend Requirements:** [[FR-47 Tickets & Registration Frontend Requirements]] · **Backend Integration:** [[Tickets & Registration Backend Integration]] · **Verified by:** [[Tickets & Registration QA Backend]], [[Tickets & Registration QA Frontend]]

The organizer decides how people get into an event: free levels (an RSVP) and paid ones, their prices, early-bird prices, capacity and what each includes, and the questions every attendee answers when they register. The app's tickets and payment screens ([[F-22 Events Before]], s50, s51) show and sell what is set here; the checkout is [[F-27 Payments & Orders]]. Paid levels sell through a simulated checkout on development and staging and are not on sale in production until Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]). The organizer also follows every paid order, team bookings included ([[D-53 A freed team seat is reassigned or released and refunded]]). The screens are Organizer · Tickets & registration, Orders and Ticket dialogs on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data throughout). No backend route exists for any of it yet, and the checkout itself is not built ([[BD-27 Payments & Orders Backend Delivery]] is to do).

## Persona

The **owner** or a **staff** member of an approved organizer's events team, setting up an event's tickets before it is published, then following its orders as they come in (TechSummit '26: Community pass, Visitor, Delegate, VIP, Exhibitor, Staff).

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

### S3 · Registration questions ([Organizer · Tickets & registration](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTickets), [Organizer · Ticket dialogs](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgTicketDialogs))

**As an** organizer **I want** to ask each attendee what I need for the event **so that** I get it without seeing anything else of their profile.

Acceptance criteria:
- [ ] **Registration questions** · "What you'll see of each attendee: these answers and nothing else of their Social Pin profile." ([[D-43 An organizer sees only what the attendee gave at registration]].)
- [ ] Always asked: **Full name** ("Filled in from their profile; they can change it for this event") and **Email** ("Filled in from their account").
- [ ] The event's own questions, each with its answer type and Required or Optional: for example Company and role ("Filled in from their profile, optional"), Dietary needs (one choice: none, vegetarian, vegan, halal, other; required), "What do you want to get out of TechSummit?" (short text), T-shirt size (one choice).
- [ ] **+ Add a question** opens "Add a question": **Question**, **Answer** (Short text, One choice, Several choices), **Choices, one per line**, **Required**. "You see each answer on Attendees and in the CSV; other attendees never do. A question about interests always starts empty: the app never fills it in from someone's interests." Cancel, **Add question**.
- [ ] Not available yet: no route.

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
