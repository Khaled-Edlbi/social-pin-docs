---
id: D-44
type: decision
status: decided
features: [tickets-registration, payments, events-before]
decision: ND-44
decidedBy: "Omar Fostok"
decidedAt: 2026-11-30
owner: "Omar Fostok"
affects: ["F-47 Tickets & Registration", "F-27 Payments & Orders", "F-22 Events Before", "S-69 Payments & Orders Story", "S-49 Events Before Story", "F-21 Event Ring Auto-creation"]
related: ["ND-44 Payments until a Stripe account exists", "D-07 Stripe for all four flows"]
created: 2026-11-30
updated: 2026-11-30
tags: [decision, decision/decided]
---

# ✅ D-44 · Paid tickets use a simulated checkout until Stripe is connected

**Answers:** [[ND-44 Payments until a Stripe account exists]] · **Decided by:** Omar Fostok · **On:** 2026-11-30 · **Feature:** [[F-47 Tickets & Registration]], [[F-27 Payments & Orders]], [[F-22 Events Before]]

> This card is the answer to [[ND-44 Payments until a Stripe account exists]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-44 Payments until a Stripe account exists]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: a simulated checkout until the Stripe account exists.**

- **Free events (RSVP) are real.**
- **Paid events use a simulated checkout**, "Test payment: no money moves", with **Pay** (succeeds) and **Fail** (to test the failure state).
- A simulated payment creates a **real order**, with its items and price frozen, **marked simulated**, and grants the registration and the Event Ring as a real payment would.
- **Development and staging builds only.** A production build shows paid events as not on sale until Stripe is connected.
- Every simulated order is marked simulated in the app, the Dashboard and reports. No payout screen yet.
- When the Stripe account exists, only the checkout step changes to Stripe's; [[D-07 Stripe for all four flows]] stands.

## Why

- On Omar Fostok's word, 2026-11-30.
- Tickets, orders, registration and the Event Ring can be built and tested end to end now, and only one step changes later.
- No real money can move, and a simulated sale can never pass for a real one.
- **Ruled out:** waiting for Stripe and building free events only.

## What it changes

- [[F-47 Tickets & Registration]]: paid levels sell through the simulated checkout on development and staging, and are not on sale in production yet (`/owner`, done: its *Decisions* line).
- [[F-27 Payments & Orders]]: orders are real and carry a simulated mark; the checkout is simulated until Stripe (`/pm`, its *Decisions* list).
- [[S-69 Payments & Orders Story]]: the simulated checkout, Pay and Fail, and the mark on every simulated order (`/pm`).
- [[F-22 Events Before]] and [[S-49 Events Before Story]]: s51 shows the test payment on development and staging; paid events read as not on sale in production (`/pm`).
- [[F-21 Event Ring Auto-creation]]: a simulated payment grants the Event Ring like a real one (`/pm`).

## Still open

- Social Pin's fee on paid tickets, and the refund rules: each on its own card when its feature needs it.

## Log

- 2026-11-30 · decided by Omar Fostok; flagged [[F-27 Payments & Orders]], [[S-69 Payments & Orders Story]], [[F-22 Events Before]], [[S-49 Events Before Story]], [[F-21 Event Ring Auto-creation]]
