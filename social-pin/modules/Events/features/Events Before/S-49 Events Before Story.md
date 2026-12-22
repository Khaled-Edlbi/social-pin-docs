---
id: S-49
type: story
module: events
feature: events-before
status: approved
scope: feature
screens: [s48, s49, s50, s51, s52]
approvedBy: "Omar Fostok"
approvedAt: 2026-11-30
owner: "Omar Fostok"
depends: ["D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-43 An organizer sees only what the attendee gave at registration"]
related: ["F-27 Payments & Orders", "F-21 Event Ring Auto-creation", "S-47 Event Ring Auto-creation Story", "S-69 Payments & Orders Story", "S-53 Events During Story", "S-59 Exhibitor Story", "S-89 Gemma AI Story", "S-23 Connections Story", "F-46 Event Setup & Publishing", "F-47 Tickets & Registration", "D-07 Stripe for all four flows"]
created: 2026-10-18
updated: 2026-12-01
tags: [story, story/approved, module/events, layer/business]
---

# Events Before · User Story

> ⚠ Affected by [[D-72 The app builds the event page]] (2026-12-22): the event's web page hands off to the app to register; web registration comes later. For /pm

> ⚠ Affected by [[D-70 Speakers without a Pin get a private invitation]] (2026-12-22): a speaker without a Pin accepts the event's private invitation (link and code, valid 30 days) in the app; the same verified email links the listing, another email waits for the organizer. For /pm

> ⚠ Affected by [[D-69 One registration form for every event]] (2026-12-22): the one fixed registration form in the app: full name, email, company and role, industry (one of a fixed list), goal (several choices); only Smart Match uses industry and goal. For /pm

> ⚠ Affected by [[D-73 One downloadable event badge per registration]] (2026-12-22): a downloadable event badge with a fixed ticket code, one per registration, door only; a second scan shows Already checked in; separate from the Pin badge (D-59)

> ⚠ Affected by [[D-72 The app builds the event page]] (2026-12-22): the app builds the event page: no page builder, themes or share kit; share link and preview stay; the organizer may link their own landing page

> ⚠ Affected by [[D-55 One level of events only]] (2026-12-22): D-55 wording: an event is always one event; sub-events (s50, lounges, MiniEvent) cover the parts inside it, never child events with their own page, list and reports

> ⚠ Affected by [[D-55 One level of events only]] (2026-12-22): D-55: one level of events only (ND-55 option 1): no parent or child events, no pass across events; repetition is a recurring series, a festival is one event with an agenda

> ⚠ Affected by [[BD-22 Events Before Backend Delivery]] (2026-12-01): S1, S2, S3, S5 and S6 shipped on backend main 01de38d (local, not pushed); S4 and S7 not built, the badge number always null. Readings the code took, for the PM to confirm or change: myRegistration.level is the level's name; a topic matches whole; the compare matrix is the entitlements, so "expo hall" and "days" are only in a level's includes; contacts going is my live, unblocked connections with no switch to hide it; an ended event opens on reads but refuses a registration (404 E_EVENT_01); a paid level on the free route is 400; a new registration is REGISTERED / VISITOR; a cancelled or no-show registration is taken up again with its Ring (the last five kept on the user's word 2026-12-01). For /pm

**Feature:** [[F-22 Events Before]] · **Status:** Approved 2026-11-30 by Omar Fostok, rewritten that day against the app as built and his decisions (first approved 2026-10-25 by khaled) · **Frontend Requirements:** [[FR-22 Events Before Frontend Requirements]] · **API Integration:** not yet (backend not built)

A visitor browses upcoming events, opens one, chooses their access, answers the organizer's questions, registers for free or pays, and ends with an Event Ring in their hub. This story is the visitor's path in the app, from "I heard about this event" to "I am registered".

**What the app shows today** (`social_pin` `main` `4912ec8`, 2026-11-30, local and not pushed yet; `4432a60` before it): every screen below is built, on **sample data only**. There is one event (TechSummit '26, Seaside Arena, Beirut, always 12 days away), no events endpoint exists and nothing is stored; only the person's own profile and account are real (they pre-fill s50a and s51). Each part says what the app shows today.

**The organizer's side is not here.** Creating and publishing an event, its tickets, levels, capacity and registration questions are the organizer's, in the Dashboard ([[M-10 Dashboard Module]]): [[F-46 Event Setup & Publishing]] and [[F-47 Tickets & Registration]]. This story only shows the visitor what the organizer set up.

## Persona

Visitor (User A) before the event: discovering, deciding, registering. An exhibitor (User B) takes the same path and branches at s50 ("Set up" → business account, [[S-59 Exhibitor Story]]). The organizer works in the Dashboard and is not on these screens.

## Stories

### S1 · Events tab ([[Screen Index#s48|s48]])

**As a** visitor, **I want** to browse upcoming events and see the ones I registered for, **so that** I can decide where to go and get back to my own events.

Acceptance criteria:
- [ ] Two views, **Discover** (published upcoming events) and **My events · N** (events I registered for). Each event is a card: cover, a countdown pill ("In 12 days", "Tomorrow", "On now"), dates and venue, and a line: the lowest price and the topics on Discover ("From $120 · AI, cloud and payments"), my level on My events ("You're registered · Standard pass").
- [ ] Search ("Search events, cities, topics") and category chips (All, Conferences, Meetups, Expos, Workshops); filters by city, months and price, each a removable chip.
- [ ] **Contacts going:** a card shows up to three faces of my connections who are going ("Dana, Rami +3 you know are going"), counted only from people I may see ([[S-23 Connections Story|Connections · S8]]), never from an event's member list.
- [ ] Past events leave Discover and move to the bottom of My events, marked "Past".
- [ ] No match: "No events match. Try another search, or take a filter off."; each view has its own empty state.
- [ ] Only published events are listed ([[F-46 Event Setup & Publishing]]); a draft is never seen here.

**Today:** both views, search, category chips, the three filter chips and the contacts line are built, on one sample event; the count on My events is fixed at 1; the city filter does nothing; "Filters" says "Coming soon" (the full filter sheet waits for the events API); past events, loading and error are not shown; "Sort: soonest" is a label only.

### S2 · Event landing ([[Screen Index#s49|s49]])

**As a** visitor, **I want** one page with the event's essentials, **so that** I can decide to register without leaving it.

Acceptance criteria:
- [ ] A cover with the event's name, dates and venue; four tiles: Exhibitors ("N booths", → [[Screen Index#s54|s54]]), Talks & workshops ("N sessions", → [[Screen Index#s58|s58]]), Lounges (→ s50), Floor map (→ [[Screen Index#s57|s57]]). Before the event these open read-only; the scoped in-event versions need the Event Ring ([[S-53 Events During Story]]).
- [ ] **Schedule** by day ("Day 1 · date"): time, room, title, speakers, and which passes include it ("On every pass", "Pro and up").
- [ ] Dates and times in the event's own timezone.
- [ ] One bottom action: "From $120" and **"Get tickets"** (→ s50); **"RSVP"** on a free event; **"Registered · Enter event mode"** once I am registered; **"Sold out"** when no level has room; and, in a production build, paid events read **not on sale yet** until Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- [ ] The "⋯" menu: copy the event link ("Link copied"), add to calendar, and "See what you'll have after it" (the recap, [[Screen Index#s62|s62]]).
- [ ] The event assistant row ("Ask the event assistant about halls, talks and exhibitors") is Gemma's ([[S-89 Gemma AI Story]]).

**Today:** the cover, the four tiles, the schedule with its pass legend, the bottom bar and the ⋯ menu are built on sample data. The action always reads "Get tickets" (no RSVP, registered, sold-out or not-on-sale variant); "Add to calendar" and the assistant say "Coming soon"; times use the phone's locale, not the event's timezone. The "You exhibit · Booth" panel (incoming meetings, booth analytics) shows only to an exhibitor of this event (`4912ec8`, [[S-59 Exhibitor Story]]).

### S3 · Choose access: levels and sessions ([[Screen Index#s50|s50]])

**As a** visitor, **I want** to compare the levels and add the sessions I want, **so that** I pick the right access before I pay.

Acceptance criteria:
- [ ] "Choose access": each level the organizer set up ([[F-47 Tickets & Registration]]) as a card with its name, what it includes, its price "incl. tax" (an earlier price struck through when there is one), and a pill ("Early bird · ends date", "Popular"). **Compare** shows the levels side by side (talks, expo hall, workshops, lounges, meeting requests, booth, leads export, days).
- [ ] A level with no room left shows **"Sold out"**, is dimmed and cannot be picked.
- [ ] **Add sessions:** paid sessions can be added; one the level already includes reads "Included" and is ticked.
- [ ] The button reads **"Continue · {total}"**, or **"Register · Free"** when the whole order is free. The price I see is frozen on the order; the server works out the total again and never trusts the app's.
- [ ] **"Exhibiting?"** → **"Set up"** opens the business account ([[Screen Index#s63|s63]], [[S-59 Exhibitor Story]]); an exhibitor's booth is not bought as a ticket here.

**Today:** built on three sample levels (Standard $120, Pro $260, Exhibitor team $900) and two paid sessions; Card and Compare both work; the sold-out look is built but no sample level is sold out; no sample order is free. The "Exhibitor team" level can't be bought here any more: "Exhibiting?" → *Set up* is the way in, and Compare still shows the level (`4912ec8`).

### S4 · Booking for my team ([[Screen Index#s50|s50]])

**As a** company member, **I want** to book passes for people in one of my Rings and pay once, **so that** my team is registered together.

Acceptance criteria:
- [ ] "Who are you booking for?": **Just me** (one badge, one payment) or **My team** (pick people from a Ring, pay once).
- [ ] My team (in v1, decided by Omar Fostok 2026-11-30): I pick the people from one of my Rings, see the summary, and **pay once for the whole team** (S7's checkout).
- [ ] **Each teammate gets an invitation** to accept; only once they accept are they registered, with their own Event Ring ([[S-47 Event Ring Auto-creation Story]]).
- [ ] **Each teammate answers the organizer's questions themselves** (S5), when they accept; I don't answer for them.
- [ ] **The seats are taken from the level's capacity when the booking is paid** ([[D-53 A freed team seat is reassigned or released and refunded|D-53]], decided by Omar Fostok 2026-12-01).
- [ ] Each teammate can **accept or decline** their invitation. **An unanswered invitation expires 7 days after it was sent, and never later than 3 days before the event.**
- [ ] **A freed seat** (declined or expired) goes back to me, the booker: I'm told, and I may **invite someone else from my Rings** to it, or **release it**: its price is **refunded to me** (simulated until Stripe, [[S-69 Payments & Orders Story|S-69]]) and the seat **goes back on sale**.
- [ ] **Untouched for 3 days**, a freed seat is **released automatically**, and **never later than 1 day before the event**.
- [ ] **On a free level**, a freed seat simply goes back to the event; there is nothing to refund.
- [ ] I see **each invitation's state**: **pending**, **accepted**, **declined**, **expired**.

**Today:** both choices are built; My team goes to a Ring picker and a summary that pays through the simulated checkout (`4912ec8`). The teammates' invitations, their own questions, the freed seat and the invitation states are not built.

### S5 · The organizer's questions ([[Screen Index#s50|s50]], registration questions)

**As a** visitor, **I want** the organizer's questions pre-filled from my Pin where they can be, **so that** registering takes seconds.

Acceptance criteria:
- [ ] "A few questions", "Asked by the organizer · N questions": the questions the organizer set ([[F-47 Tickets & Registration]]).
- [ ] Questions about my work (company, job role, headline) pre-fill from my Pin, marked "From your Pin", or read "Not on your Pin yet"; I can edit any answer for this registration only.
- [ ] **My interests are never pre-filled and never sent** to the organizer ([[S-89 Gemma AI Story|Gemma AI · S4]]): a question about interests starts empty.
- [ ] "The organizer sees these answers. Other attendees never do." The organizer sees only what I give here, with my name, email and ticket ([[D-43 An organizer sees only what the attendee gave at registration]]).
- [ ] "Looks right · Continue" goes on to payment, or straight to s52 when the order is free (S6).

**Today:** built; company, role and headline come from the real profile; the count is fixed at 5; "Edit answers" says "Coming soon"; nothing is sent anywhere. No interest is picked to start with and "What are you hoping to get?" starts empty (`4912ec8`).

### S6 · Register for a free event (RSVP)

**As a** visitor, **I want** to register for a free event in one step, **so that** I am in without paying.

Acceptance criteria:
- [ ] Free events are real in every build ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]): "RSVP" or "Register · Free" registers me after the questions, with no payment step, and goes to s52.
- [ ] A free RSVP makes a **registration and the Event Ring, with no order** (decided by Omar Fostok 2026-11-30): orders exist only when there is money, real or simulated (S7).
- [ ] Submitting twice does not register me twice.

**Today:** the free path exists in the code (no payment, straight to s52), but no sample event is free, so it is never seen.

### S7 · Pay ([[Screen Index#s51|s51]])

**As a** visitor, **I want** to pay for what I chose and see a clear result, **so that** I know whether I am in.

Acceptance criteria:
- [ ] "Register & pay": my details pre-filled from my Pin (name, email, company), the price lines and the total.
- [ ] **One checkout, no codes** (decided by Omar Fostok 2026-11-30): no choice of payment method, no card or invoice choice, and no promo or partner code.
- [ ] **Until Stripe is connected** ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]), on development and staging builds only: a simulated checkout, **"Test payment: no money moves"**, with **Pay** (succeeds) and **Fail** (shows the failure). A simulated payment makes a real order, its items and price frozen, **marked simulated**, and registers me and grants the Event Ring as a real payment would. In production, paid events are not on sale yet (S2).
- [ ] States: paying, failed (try again, on the same order), succeeded (→ s52). Leaving while paying keeps the order; coming back resumes it.
- [ ] Every simulated order reads as simulated wherever it is shown, in the app, the Dashboard and reports.
- [ ] When the Stripe account exists, only the checkout step becomes Stripe's ([[D-07 Stripe for all four flows]]). Orders and payments in detail: [[S-69 Payments & Orders Story]].

**Today:** s51 and the team summary use the simulated checkout (`4912ec8`): "Test payment: no money moves", **Pay** and **Fail**, "Paying…", the failure with a retry, and the order marked simulated; a production build shows paid tickets as not on sale. No payment method choice and no promo code. Nothing is sent to a server.

### S8 · Registered ([[Screen Index#s52|s52]])

**As a** visitor, **I want** success to mean an Event Ring in my hub, **so that** the event is now part of my identity.

Acceptance criteria:
- [ ] "You're registered", the event's Event Ring, my level, my badge number, the dates and the venue, and "Your Event Ring ends after the event." No referral link. The Ring itself is [[S-47 Event Ring Auto-creation Story]]'s (S1, S6): s52 is not shown before the Ring can be read.
- [ ] **"Enter event mode"** ([[Screen Index#s53|s53]]) and **"See it in my Ring hub"** ([[Screen Index#s16|s16]]).
- [ ] Leaving s52 never brings me back to the purchase screens.

**Today:** built; the badge number is fixed; both buttons work and the purchase screens are cleared; "Your Event Ring ends after the event." The referral link was removed in `4432a60`.

## States and motion the design asks for

- Motion: the event card **expands into the landing page**, the cover carried across (brief §7.1). **Today:** the landing has a collapsing cover; the card does not carry into it.
- Motion: a successful registration shows the **Event Ring joining the Ring carousel** (brief §7.3). **Today:** not built; s52 fades in.
- Reduced motion: fades only. **Today:** the entrance animations respect it.
- States: no match, past, sold out, free, not on sale (production), registered, test payment, paying, failed, succeeded, simulated order.

## Rules the backend already enforces

- No events endpoint exists yet; these are schema facts the parts respect.
- One buyer per order; each order item keeps the price the person saw, which is the price charged.
- A payment's provider reference is unique: a repeated confirmation updates, never duplicates; trying again after a failure reuses the order.
- A participant's role carries visitor or exhibitor: one registration flow with branches, not two.
- Events and locations carry their own timezone; dates are stored in UTC and shown in the event's zone.
- The Event Ring is created in the registration, never by the app ([[S-47 Event Ring Auto-creation Story]]).

## Open questions

- **Decided 2026-11-30:** free events are real and paid events use the simulated checkout until Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]); the organizer sees only what was given at registration ([[D-43 An organizer sees only what the attendee gave at registration]]).
- **Decided by Omar Fostok 2026-11-30:** booking for a team stays in v1, one payment, an invitation per teammate who answers the questions themselves (S4); one checkout with no method choice and no codes (S7); a free RSVP makes no order (S6); no referral on s52 (S8).
- Social Pin's fee on paid tickets and the refund rules: on their own cards when needed (D-44, *Still open*).

## Log

- 2026-11-30 · `tickets/pm/M-05-events/F-22-events-before/S-49-rewrite-draft` · rewritten as one set of parts against the app as built (`social_pin` `main` `d790c11`, sample data only) and today's decisions: the old task blocks S7 (list, detail, schedule), S8 (levels, sold out) and S9 (registration, order, payment) folded into S1–S3, S6 and S7; S4 booking for my team and S5 the organizer's questions added from the app; free events as RSVP and the simulated checkout (D-44); the organizer's side linked to [[F-46 Event Setup & Publishing]] and [[F-47 Tickets & Registration]] in the Dashboard; what the app shows today stated per part. Back to `draft` for Omar Fostok's review.
- 2026-11-30 · cleared the flags from [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] (S2, S6, S7), [[S-89 Gemma AI Story]] (2026-11-11, interests never pre-filled or sent, S5) and [[S-23 Connections Story]] (2026-11-04, the part numbers: contacts now Connections · S8).
- 2026-11-30 · flagged [[FR-22 Events Before Frontend Requirements]]: the story rewritten as a draft (S4, S5 new; D-44; S-89; the organizer's side in the Dashboard); for `/frontend` once approved.
- 2026-11-30 · `tickets/pm/M-05-events/F-22-events-before/S-49-decisions-4912ec8` · decided by Omar Fostok: (1) S4 booking for my team stays in v1: one person pays once for the team, each teammate gets an invitation to accept and answers the organizer's questions themselves; (2) S7 one checkout, no codes: no payment method choice, no card or invoice choice, no promo or partner code; (3) S6 a free RSVP makes a registration and the Event Ring with no order, orders only when there is money, real or simulated; (4) the Today lines brought to `social_pin` `main` `4912ec8` (local, not pushed): the simulated checkout on s51 and the team summary, the Exhibitor team level no longer bought on s50, no interests picked and an empty "hoping" answer on the questions, the "You exhibit" panel only for an exhibitor; (5) S8: the referral link removed in `4432a60`, "Your Event Ring ends after the event." The four matching Open questions closed. Still `draft` for Omar Fostok's review; flagged [[FR-22 Events Before Frontend Requirements]] again.
- 2026-12-01 · `tickets/pm/M-05-events/F-22-events-before/S-49-freed-seat` · S4 gains [[D-53 A freed team seat is reassigned or released and refunded]] (decided by Omar Fostok 2026-12-01): the seats taken from capacity when paid; each teammate accepts or declines; an unanswered invitation expires 7 days after it was sent, never later than 3 days before the event; a freed seat goes back to the booker, who is told and may invite someone else from their Rings or release it (refunded, simulated until Stripe, back on sale); untouched for 3 days it is released automatically, never later than 1 day before the event; on a free level it goes back to the event; the booker sees each invitation's state (pending, accepted, declined, expired). The D-53 flag cleared. The story stays approved (it records a decision on a part already approved).
