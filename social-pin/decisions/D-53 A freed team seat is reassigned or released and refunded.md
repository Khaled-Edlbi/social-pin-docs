---
id: D-53
type: decision
status: decided
features: [events-before, payments, tickets-registration]
decision: ND-53
decidedBy: "Omar Fostok"
decidedAt: 2026-12-01
owner: "Omar Fostok"
affects: ["F-22 Events Before", "S-49 Events Before Story", "F-27 Payments & Orders", "S-69 Payments & Orders Story", "F-47 Tickets & Registration", "FR-22 Events Before Frontend Requirements", "FR-27 Payments & Orders Frontend Requirements", "BD-22 Events Before Backend Delivery"]
related: ["ND-53 A team booking's freed seat", "D-44 Paid tickets use a simulated checkout until Stripe is connected"]
created: 2026-12-01
updated: 2026-12-01
tags: [decision, decision/decided]
---

# ✅ D-53 · A freed team seat is reassigned or released and refunded

**Answers:** [[ND-53 A team booking's freed seat]] · **Decided by:** Omar Fostok · **On:** 2026-12-01 · **Feature:** [[F-22 Events Before]], [[F-27 Payments & Orders]], [[F-47 Tickets & Registration]]

> This card is the answer to [[ND-53 A team booking's freed seat]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-53 A team booking's freed seat]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: freed, then reassigned or released.**

- A team booking **takes its seats from the level's capacity when it is paid**.
- **A seat is freed** when the teammate **declines**, or when their invitation **expires unanswered**: **7 days after it was sent**, and **never later than 3 days before the event starts**.
- **The booker is told**, and may:
  - **invite someone else** from their Rings to that seat; or
  - **release it**: the seat's price is **refunded to the booker** (simulated until Stripe, [[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]]) and the seat **goes back on sale**.
- **If the booker does neither**, the seat is **released automatically after 3 days**, and **never later than 1 day before the event**.
- **On a free level**, a freed seat just goes back to the event.

## Why

- On Omar Fostok's word, 2026-12-01.
- A paid seat nobody uses keeps someone else out of a level that can sell out; giving the booker a short window to reassign keeps the team's place.
- **Ruled out:** a seat that stays paid and unused (option 2); releasing at once with no chance to reassign (option 3).

## What it changes

- [[F-22 Events Before]] and [[S-49 Events Before Story]]: S4 gains the freed seat: the booker told, reassign or release, the automatic release and its deadlines (`/pm`).
- [[F-27 Payments & Orders]] and [[S-69 Payments & Orders Story]]: a released seat's price is refunded to the booker, simulated until Stripe; the only refund decided so far (`/pm`).
- [[F-47 Tickets & Registration]]: seats come out of capacity when a team booking is paid and go back when released (`/owner`, done: its *Decisions* line).
- [[FR-22 Events Before Frontend Requirements]], [[FR-27 Payments & Orders Frontend Requirements]]: the booker's freed-seat notice, reassign and release, the refund (`/frontend`).
- [[BD-22 Events Before Backend Delivery]]: capacity at payment, the 7-day and 3-days-before expiry, the 3-day and 1-day-before automatic release, the refund (`/backend`).

## Still open

- Social Pin's fee and the general refund rules ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]], *Still open*): this narrow refund does not settle them.

## Log

- 2026-12-01 · decided by Omar Fostok; flagged [[F-22 Events Before]], [[S-49 Events Before Story]], [[F-27 Payments & Orders]], [[S-69 Payments & Orders Story]], [[FR-22 Events Before Frontend Requirements]], [[FR-27 Payments & Orders Frontend Requirements]], [[BD-22 Events Before Backend Delivery]]
