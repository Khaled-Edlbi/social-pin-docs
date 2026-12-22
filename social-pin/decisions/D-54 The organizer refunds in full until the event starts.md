---
id: D-54
type: decision
status: decided
features: [attendees, organizers-oversight, payments, tickets-registration]
decision: ND-54
decidedBy: "khaled"
decidedAt: 2026-12-04
owner: "khaled"
affects: ["F-48 Attendees", "S-122 Attendees Story", "F-44 Organizers & Events Oversight", "S-118 Organizers & Events Oversight Story", "F-27 Payments & Orders", "S-69 Payments & Orders Story", "F-47 Tickets & Registration", "S-121 Tickets & Registration Story", "FR-27 Payments & Orders Frontend Requirements", "BD-27 Payments & Orders Backend Delivery"]
related: ["ND-54 Refund rules for paid tickets", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-53 A freed team seat is reassigned or released and refunded"]
created: 2026-12-04
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-54 · The organizer refunds in full until the event starts

**Answers:** [[ND-54 Refund rules for paid tickets]] · **Decided by:** khaled · **On:** 2026-12-04 · **Feature:** [[F-48 Attendees]], [[F-44 Organizers & Events Oversight]], [[F-27 Payments & Orders]], [[F-47 Tickets & Registration]]

> This card is the answer to [[ND-54 Refund rules for paid tickets]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-54 Refund rules for paid tickets]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: the organizer refunds in full, until the event starts; a take-down refunds every paid order in full, automatically.**

- **The organizer** (owner or staff of its events team) may refund a paid order **in full**, from Attendees, **until the event starts**. No partial refunds and no per-event refund policy.
- **After the event starts** there is no refund by the organizer.
- **When Social Pin staff take an event down**, every paid order of it is **refunded in full, automatically**, and the registered people are told the event was cancelled.
- A refunded order shows **Refunded** on Attendees and Orders, and its seat **goes back on sale**.
- A released team seat keeps its own rule ([[D-53 A freed team seat is reassigned or released and refunded]]).
- **Payments carries refunds now, ahead of Stripe** ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]): the refund is built in [[F-27 Payments & Orders]] on the simulated checkout, on development and staging, and is **marked simulated** wherever it shows, with no money moved. It becomes a real Stripe refund **only once Stripe is connected**; the refund's rules, states and what it takes back stay the same.
- **Ruled out:** a policy set per event (option 2); no organizer refunds in the MVP (option 3).

## Why

- On khaled's word, 2026-12-04.
- One rule is the least to explain and to build for the MVP, and it lets the organizer handle a cancellation without asking Social Pin.
- A take-down never leaves money with an event that will not happen.
- Building the refund on the simulated checkout now means the Dashboard, the app and the reports can show and test it before Stripe; connecting Stripe later changes only the provider step, as it does for the checkout.

## What it changes

- [[F-48 Attendees]] and [[S-122 Attendees Story]]: S6 *Refund a ticket* is no longer waiting: the organizer refunds a paid order in full until the event starts, simulated and marked so until Stripe (`/pm`).
- [[F-44 Organizers & Events Oversight]] and [[S-118 Organizers & Events Oversight Story]]: S4's take-down refunds every paid order in full, automatically (`/pm`).
- [[F-27 Payments & Orders]] and [[S-69 Payments & Orders Story]]: the order gains a Refunded state, built on the simulated checkout now and on Stripe once connected; S6 shows a refunded order (`/pm`).
- [[F-47 Tickets & Registration]] and [[S-121 Tickets & Registration Story]]: a refunded seat goes back to the level's capacity; Orders shows Refunded (`/pm`).
- [[FR-27 Payments & Orders Frontend Requirements]]: the Refunded state on the order and the receipt history (`/frontend`).
- [[BD-27 Payments & Orders Backend Delivery]]: the refund on an order, the organizer's until the event starts and the automatic one on a take-down, simulated until Stripe (`/backend`).

## Still open

- Social Pin's fee on paid tickets ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]], *Still open*): when it is decided, it also says whether a refund returns the fee.
- ~~What a refund does to the person's registration, pass and own Event Ring~~: answered 2026-12-22 by Omar Fostok: **a refund cancels the registration and the pass, removes the person from the Event Ring, and tells them by email and in the app** ([[S-122 Attendees Story]] S6, [[D-45 Each attendee owns their own Event Ring]]).

## Log

- 2026-12-04 · decided by khaled, option 1, refunds built on the simulated checkout ahead of Stripe · `/pm`
- 2026-12-04 · flagged [[BD-27 Payments & Orders Backend Delivery]]: the refund is decided: the organizer refunds a paid order in full until the event starts, and a take-down refunds every paid order in full, automatically; built on the simulated checkout now (marked simulated, no money moved) and a real Stripe refund only once Stripe is connected. For /backend
- 2026-12-04 · flagged [[FR-27 Payments & Orders Frontend Requirements]]: an order can now be Refunded (by the organizer, in full until the event starts, or automatically on a take-down); shown on the order and in the receipt history, marked simulated until Stripe is connected. For /frontend
- 2026-12-04 · flagged [[S-69 Payments & Orders Story]]: the general refund is decided: full refund by the organizer until the event starts, automatic full refund on a take-down; built on the simulated checkout now, a real Stripe refund once Stripe is connected; S6 and the order states gain Refunded. S-69 is approved, so the new part waits on the user's word. For /pm
- 2026-12-04 · flagged [[F-27 Payments & Orders]]: the general refund rules are decided (option 1 of ND-54): full refund until the event starts, automatic on a take-down, simulated until Stripe. For /pm: the Decisions list
- 2026-12-04 · flagged [[F-44 Organizers & Events Oversight]]: a take-down refunds every paid order in full, automatically (simulated until Stripe). For /pm: the Decisions list
- 2026-12-04 · flagged [[F-47 Tickets & Registration]]: a refunded order's seats go back to the level's capacity; Orders shows Refunded. For /pm: the Decisions list
- 2026-12-22 · flagged [[S-122 Attendees Story]]: S6: a refund cancels the registration and pass, removes the person from the Event Ring, and tells them by email and in the app. For /pm
- 2026-12-22 · flagged [[FR-48 Attendees Frontend Requirements]]: A refund cancels the registration and pass, removes the person from the Event Ring, and tells them by email and in the app. For /frontend
