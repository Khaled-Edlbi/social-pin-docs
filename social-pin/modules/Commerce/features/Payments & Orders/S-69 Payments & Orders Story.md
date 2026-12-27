---
id: S-69
type: story
module: commerce
feature: payments
status: approved
scope: feature
screens: [s50, s51, s53, s68]
approvedBy: "Omar Fostok"
approvedAt: 2026-12-27
owner: "Omar Fostok"
depends: ["D-44 Paid tickets use a simulated checkout until Stripe is connected"]
affects: ["F-22 Events Before", "F-23 Events During", "F-21 Event Ring Auto-creation"]
related: ["D-07 Stripe for all four flows", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-45 Each attendee owns their own Event Ring", "F-22 Events Before", "F-23 Events During", "F-21 Event Ring Auto-creation", "F-28 Subscription (Free vs Pro)", "F-30 Audit Log", "S-49 Events Before Story", "S-47 Event Ring Auto-creation Story", "S-53 Events During Story", "F-47 Tickets & Registration", "D-53 A freed team seat is reassigned or released and refunded", "D-54 The organizer refunds in full until the event starts", "F-48 Attendees", "F-44 Organizers & Events Oversight"]
created: 2026-10-18
updated: 2026-12-27
tags: [story, story/approved, module/commerce, layer/business]
---

# Payments & Orders · User Story

**Feature:** [[F-27 Payments & Orders]] · **Status:** Approved 2026-12-27 by Omar Fostok (the payment provider still to be chosen; earlier approved 2026-12-04 by khaled, with S7 Refunds for D-53 and D-54; the version before it approved 2026-12-03 by khaled, first approved 2026-10-25 by khaled) · **Frontend Requirements:** [[FR-27 Payments & Orders Frontend Requirements]] · **API Integration:** not yet (backend not built)

A visitor has picked a level, a session or an in-event upgrade and now pays for it. An order freezes what they saw and at what price; a payment records how it was settled. **The payment provider is still to be chosen** (decided by Omar Fostok, 2026-12-27): [[D-07 Stripe for all four flows]] chose Stripe, and that choice is open again. **Until a provider is chosen and connected, paid orders go through a simulated checkout** on development and staging builds only ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]); a production build shows paid tickets as not on sale. When the provider is connected, only the checkout step changes. Where the parts below say Stripe, read the provider once it is chosen. The schema is complete and no endpoint exists.

## Persona

Visitor (User A) paying on s51, from s50 or from an in-event upgrade on s53, then reading their orders under Me (s68). A visitor booking for their team pays once for everyone ([[S-49 Events Before Story|S-49 S4]]). An exhibitor (User B) pays for their package the same way ([[S-59 Exhibitor Story]] S5). The organizer sees the orders placed for its event in the Dashboard ([[F-47 Tickets & Registration]]), each marked simulated where it is.

## Stories

### S1 · Order from a selection ([[Screen Index#s50|s50]])

**As a** visitor, **I want** "Continue · $160" to create an order for exactly what I selected, **so that** the price I saw is the price I pay.

Acceptance criteria:
- [ ] One order per attempt with one line per selected item (level, session, upgrade), each line a price snapshot (`OrderItem`); the total shown comes from the server's answer, not from the app's sum.
- [ ] **A team booking is one order, paid once** ([[S-49 Events Before Story|S-49 S4]]): one line per teammate's pass, one buyer; each teammate is registered only when they accept their invitation.
- [ ] Submitting twice reuses the same order (an idempotency key per attempt); a changed selection creates a new order and abandons the previous one.
- [ ] A sold-out item at order time fails the whole order; the app reads the levels again and keeps the rest of the selection.
- [ ] **A free RSVP makes no order** (decided by Omar Fostok 2026-11-30): a registration and the Event Ring only ([[S-49 Events Before Story|S-49 S6]]). Orders exist only when there is money, real or simulated.
- [ ] Not available yet.

### S2 · One checkout ([[Screen Index#s51|s51]])

**As a** visitor, **I want** to pay for my order without leaving the flow, **so that** I am registered in one go.

Acceptance criteria:
- [ ] s51 shows the order's items and total in its currency, and **one checkout** (decided by Omar Fostok 2026-11-30): **no choice of payment method, no card or invoice choice, and no promo or partner code.**
- [ ] **Until a payment provider is connected** (Stripe in D-44; the provider is still to be chosen, decided by Omar Fostok, 2026-12-27), on development and staging builds only ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]): a simulated checkout, **"Test payment: no money moves"**, with **Pay** (succeeds) and **Fail** (to test the failure state). No money moves, and no card details are asked for.
- [ ] **In production**, until a provider is connected, paid tickets are **not on sale**: s51 is never reached for a paid level ([[S-49 Events Before Story|S-49 S2]]).
- [ ] **Once the provider is connected**, only the checkout step becomes its hosted checkout; the card details never touch Social Pin. The order, its states and what it grants stay the same. Which provider: still to be chosen (decided by Omar Fostok, 2026-12-27).

### S3 · Paying, failed, succeeded ([[Screen Index#s51|s51]])

**As a** visitor, **I want** a clear state while the payment is confirmed, **so that** I do not pay twice or give up early.

Acceptance criteria:
- [ ] Paying: "Paying…"; leaving and coming back resumes the same order.
- [ ] Failed (Fail on the simulated checkout, or the provider's refusal): the reason and "Try again" **on the same order**.
- [ ] Succeeded: on to [[Screen Index#s52|s52]] only once the server reports the registration complete and the Event Ring readable ([[S-47 Event Ring Auto-creation Story]] S1, S2).

### S4 · The payment completes the registration ([[Screen Index#s52|s52]])

**As a** visitor, **I want** my registration to complete even if I close the app after paying, **so that** a flaky connection does not lose my ticket.

Acceptance criteria:
- [ ] A succeeded payment, simulated or real, **grants the registration and the Event Ring as a real payment would**; the Ring is the attendee's own ([[D-45 Each attendee owns their own Event Ring]]).
- [ ] **A simulated payment** is completed by the server when Pay is chosen; **a real one** by the provider's webhook, never by the app; a replayed webhook is harmless (`providerReference` unique).
- [ ] If the app was closed, the next open shows the event under My events with the Event Ring in the hub; a "Registration confirmed" notification deep-links to s52 once [[F-39 Notifications]] exist.
- [ ] Every payment action is audited ([[F-30 Audit Log]]).
- [ ] Not available yet.

### S5 · In-event upgrade ([[Screen Index#s53|s53]])

**As a** visitor at the event, **I want** to buy a lounge or an upgrade without leaving event mode, **so that** the door opens now.

Acceptance criteria:
- [ ] Same order and checkout as S1–S3 in a sheet over s53, simulated until a provider is connected; on success the mini-event state flips to owned ([[S-53 Events During Story]] S7).
- [ ] Pro any-lounge access shows no price; it is a subscription, not an order ([[S-71 Subscription (Free vs Pro) Story]]).
- [ ] Not available yet ([[S-53 Events During Story|Events During · S7]]).

### S6 · Receipts and history ([[Screen Index#s68|s68]])

**As a** user, **I want** my orders and receipts under Me, **so that** I can expense a ticket.

Acceptance criteria:
- [ ] Orders listed newest first with status, items and total; the receipt reference the provider gives when there is one.
- [ ] **Every simulated order is marked simulated** here, in the Dashboard and in reports ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]); no receipt is issued for one.
- [ ] A refunded order shows **Refunded** here, with the amount and the day, read-only: the user never refunds from s68 (S7).

### S7 · Refunds (no screen of its own: the order on [[Screen Index#s68|s68]], the Dashboard's Attendees and Orders)

**As a** visitor who paid for a ticket, **I want** my money back in full when the organizer refunds me or the event is taken down, **so that** I never pay for an event I cannot attend.

Acceptance criteria:
- [ ] **The organizer refunds** a paid order **in full**, from the Dashboard's Attendees, **until the event starts**; after it starts, no refund by the organizer. No partial refund, no per-event refund policy ([[D-54 The organizer refunds in full until the event starts]], [[S-122 Attendees Story|Attendees · S6]]).
- [ ] **A take-down** by Social Pin staff refunds **every paid order** of the event **in full, automatically** ([[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S4]]).
- [ ] **A released team seat** is refunded to the booker for that seat's price ([[D-53 A freed team seat is reassigned or released and refunded]], [[S-49 Events Before Story|S-49 S4]]).
- [ ] A refund moves the order (or, for a team seat, the seat) to **Refunded**, and the seats go back to the level's capacity ([[S-121 Tickets & Registration Story|Tickets & Registration · S5]]).
- [ ] **Until a provider is connected** the refund is made on the simulated checkout, on development and staging, and **marked simulated** wherever it shows, with no money moved ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]). **Once the provider is connected**, it is a real refund through it, settled by its webhook as a payment is; the rule, the states and what it takes back stay the same.
- [ ] Every refund is audited ([[F-30 Audit Log]]).
- [ ] Not available yet: no refund route, and the order has no Refunded state yet.

## States and motion the design asks for

- State: test payment (simulated); paying / failed / succeeded; refunded (simulated until a provider is connected); not on sale (production, until a provider is connected); sold out and tier unavailable at order time (brief §7.3); locked / owned / purchasable for upgrades (brief §8.3); simulated order.
- Motion: success flows into the **Event Ring joining the carousel** (brief §7.3); an in-event purchase flips the lounge tile in place.

## Rules the backend already enforces

- One buyer per order (CHECK constraint); `OrderItem` holds a price snapshot so historical totals never derive from mutable prices.
- `Payment.providerReference` is unique: a replayed webhook updates rather than duplicates.
- `PAYMENT_METHOD` (cash, card, bank, wallet) and `Payment.collectedBy` (`ORGANIZER` vs `SOCIAL_PIN`) are modelled; the app offers one checkout with no method choice (2026-11-30).
- `AuditLog` exists for every payment action; no service writes it yet ([[F-30 Audit Log]]).

## Open questions

- **Decided 2026-11-30:** the simulated checkout until Stripe, production not on sale ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]); one checkout, no method choice, no promo or partner codes; a free RSVP makes no order; a team booking is one order paid once.
- **The payment provider is still to be chosen** (decided by Omar Fostok, 2026-12-27): [[D-07 Stripe for all four flows]] is open again, and the simulated checkout stays until a provider is chosen and connected (D-44).
- Whether an unpaid order holds its items against sold-out while it is paid, and for how long: not raised yet; S1's sold-out handling follows the answer.
- Who collects (the organizer or Social Pin), per organizer: not raised yet; no payout screen yet (D-44).
- **Decided 2026-12-04:** the refund rules ([[D-54 The organizer refunds in full until the event starts]], S7); a released team seat's refund ([[D-53 A freed team seat is reassigned or released and refunded]], 2026-12-01).
- Social Pin's fee on paid tickets, and whether a refund returns it: on its own card when its feature needs it (D-44 and D-54, *Still open*).
- What a refund does to the person's registration, pass and own Event Ring, and whether the app tells them: left open on D-54.

## Log

- 2026-11-30 · `tickets/pm/M-07-commerce/F-27-payments/S-69-d44-draft` · updated for [[D-44 Paid tickets use a simulated checkout until Stripe is connected]] and Omar Fostok's decisions of 2026-11-30: the simulated checkout on development and staging until Stripe ("Test payment: no money moves", Pay, Fail), each order frozen and marked simulated, granting the registration and the Event Ring as a real payment would; production not on sale; one checkout with no method choice and no promo or partner codes (S2); a free RSVP makes no order (S1); a team booking is one order paid once (S1, [[S-49 Events Before Story|S-49 S4]]). The old task block S7 ("provider undecided") folded into S2 and S4; the methods and free-RSVP open questions closed. The D-44 flag cleared. Back to `draft` for Omar Fostok's review.
- 2026-11-30 · [[S-71 Subscription (Free vs Pro) Story]]'s link to the old S7 repointed to S2; flagged [[FR-27 Payments & Orders Frontend Requirements]] (the story's changes) and [[FR-28 Subscription (Free vs Pro) Frontend Requirements]] (its S7 link); for `/frontend`.
- 2026-12-04 · `tickets/pm/M-07-commerce/F-27-payments/S-69-refund` · S7 Refunds added from [[D-54 The organizer refunds in full until the event starts]] and [[D-53 A freed team seat is reassigned or released and refunded]]: full refund by the organizer until the event starts, automatic on a take-down, a released team seat; Refunded on the order and back to capacity; built on the simulated checkout now, a real Stripe refund once Stripe is connected. S6 shows Refunded. The D-53 and D-54 flags cleared. Back to `draft` on khaled's word, for sign-off · `/pm`
- 2026-12-27 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-mvp` · decided by Omar Fostok, 2026-12-27: the payment provider is still to be chosen; D-07's Stripe is open again; the intro, S2, S3, S4, S5, S6, S7 and the states say "the provider" until one is chosen; the simulated checkout stays (D-44). D-07 flagged. Approved by Omar Fostok on his word · `/pm`
- 2026-12-27 · flagged [[D-07 Stripe for all four flows]]: the payment provider is still to be chosen (decided by Omar Fostok, 2026-12-27): Stripe is open again; the simulated checkout stays until a provider is chosen and connected (D-44); see S-69
- 2026-12-27 · flagged [[FR-27 Payments & Orders Frontend Requirements]]: the payment provider is still to be chosen (decided by Omar Fostok 2026-12-27): S2, S3, S4, S6, S7 say the provider instead of Stripe; the simulated checkout stays until one is connected
