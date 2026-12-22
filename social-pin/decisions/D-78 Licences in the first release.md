---
id: D-78
type: decision
status: decided
features: [event-setup, licences, organizer-account, organizers-oversight]
decision: ND-78
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["F-62 Licences", "F-45 Organizer Account & Team", "F-44 Organizers & Events Oversight", "F-46 Event Setup & Publishing", "F-47 Tickets & Registration", "F-49 Exhibitors & Booths", "D-42 An organizer is an approved company", "D-76 Licences come later", "S-118 Organizers & Events Oversight Story", "S-119 Organizer Account & Team Story"]
related: ["ND-78 Revisit licences in the first release", "ND-76 Licences in the first release", "D-44 Paid tickets use a simulated checkout until Stripe is connected"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-78 · Licences in the first release

**Answers:** [[ND-78 Revisit licences in the first release]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-62 Licences]] · **Replaces:** [[D-76 Licences come later]]

> This card is the answer to [[ND-78 Revisit licences in the first release]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes.

## What was decided

Option 1: **licences are in the first release**, in a new Dashboard feature, [[F-62 Licences]] (release MVP). This replaces [[D-76 Licences come later]].

- **One Events manager licence per company**, yearly, owned by the company.
- **Plans:** **Starter** (2 events, 2,000 attendees, 10 exhibitors), **Standard** (5 events, 5,000 attendees, 20 exhibitors), and **limits made by staff**.
- **The licence replaces "ask to organize"** ([[D-42 An organizer is an approved company]]): a company asks for a licence with a plan and its business details. It **can make drafts at once**; **publishing and payouts wait until staff verify the business**.
- **First release:** the **super admin verifies and grants the licence by hand**, with a **reason kept in the audit trail**; **payment happens outside the app**. **Buying online comes with Stripe** ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).
- **Limits:** a **warning at 80%** of a limit; **at 100%** new sign-ups or exhibitor invitations **stop** and the owner is told. **Renew or upgrade keeps the same end date.**
- **When a licence ends**, live and open-ended events keep running and **nothing new can be published**. The owner is **warned 30 days before the end**.

## Why

The owner's word, 2026-12-22: staff need a way to set what each company may run, and the design already draws the licence screens. Asking for a licence with a plan gives staff the business details they verify today in a separate approval, so one step does both.

## What it changes

- [[F-62 Licences]]: the new feature, release MVP.
- [[D-76 Licences come later]]: replaced by this card.
- [[D-42 An organizer is an approved company]]: the licence replaces the approval of a company; asking for a licence is the request, and staff's grant is the approval.
- [[F-45 Organizer Account & Team]] and [[S-119 Organizer Account & Team Story]] (S5): "ask to organize" becomes asking for a licence with a plan and business details; the company makes drafts at once (`/pm`).
- [[F-44 Organizers & Events Oversight]] and [[S-118 Organizers & Events Oversight Story]] (S1–S2): staff verify the business and grant a licence, with a plan and a reason, in place of approving a company (`/pm`).
- [[F-46 Event Setup & Publishing]]: publishing waits for a granted licence, stops at the event limit and after the licence ends.
- [[F-47 Tickets & Registration]]: new sign-ups stop at the attendee limit.
- [[F-49 Exhibitors & Booths]]: exhibitor invitations stop at the exhibitor limit.

## Answered since (2026-12-22, Omar Fostok)

- **Staff can suspend a licence.** Suspending replaces **Stop organizing**, and the **Licences list replaces the Organizers tab** in the Admin Console ([[S-129 Licences Story]] S11, [[S-118 Organizers & Events Oversight Story]] S3).
- **Suspending or stopping works like expiry:** drafts stay, live events run to their end, nothing new is published.
- **No third plan:** only **Starter**, **Standard** and **limits made by staff**; the design's "Upgrade to higher limits" card is dropped.
- **Price:** stays **[PRICE]** until set. Staff **record an outside payment on the grant**, with its **amount** and a **reference**.
- **The attendee limit counts registrations across the licence year on all the company's events**; a **cancellation frees the place**.
- **An exhibitor invitation can't be accepted once the exhibitor limit is reached**; the organizer is told ([[S-131 Exhibitor Workspace Story]] S3).
- **The workspace chooser shows "Get a licence"** to a company owner whose company has none ([[S-119 Organizer Account & Team Story]] S3–S5).

## Still open

- The amount of each plan's price (shown as [PRICE] until the owner sets it).

## Log

- 2026-12-22 · raised and decided in one step on Omar Fostok's word; replaces D-76 · `/owner`
- 2026-12-22 · flagged [[D-42 An organizer is an approved company]]: the licence replaces the approval of a company: a company asks for a licence with a plan and business details, makes drafts at once, and publishes and takes payouts once staff verify the business and grant it (F-62)
- 2026-12-22 · flagged [[S-118 Organizers & Events Oversight Story]]: S1-S2: the licence replaces the approval of a company; staff verify the business and grant a licence (plan, reason in the audit trail) in place of approving a request or making a company an organizer (F-62). For /pm
- 2026-12-22 · flagged [[S-119 Organizer Account & Team Story]]: S5: the licence replaces asking to organize; the company asks for a licence with a plan and business details and can make drafts at once; publishing and payouts wait until staff verify the business (F-62). For /pm
- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: publishing waits for a granted licence, stops at the plan's event limit and after the licence ends; drafts are always allowed (F-62). For /pm
- 2026-12-22 · flagged [[S-121 Tickets & Registration Story]]: new sign-ups stop at the licence's attendee limit, with a warning to the owner at 80% (F-62). For /pm
- 2026-12-22 · flagged [[S-123 Exhibitors & Booths Story]]: exhibitor invitations stop at the licence's exhibitor limit, with a warning to the owner at 80% (F-62). For /pm
- 2026-12-22 · flagged [[S-129 Licences Story]]: S11: staff can suspend a licence (first release); no third plan (Starter, Standard, limits made by staff); price stays [PRICE], staff record an outside payment with amount and reference on the grant; the attendee limit counts registrations across the licence year on all the company's events, a cancellation frees the place; suspending works like expiry. For /pm
- 2026-12-22 · flagged [[S-118 Organizers & Events Oversight Story]]: S3: the Licences list replaces the Organizers tab; Stop organizing becomes suspending the licence, which works like expiry: drafts stay, live events run to their end, nothing new is published. For /pm
- 2026-12-22 · flagged [[S-119 Organizer Account & Team Story]]: S3–S5: the chooser shows Get a licence to a company owner whose company has none. For /pm
- 2026-12-22 · flagged [[S-131 Exhibitor Workspace Story]]: S3: an invitation can't be accepted once the organizer's exhibitor limit is reached; the organizer is told. For /pm
- 2026-12-22 · flagged [[S-121 Tickets & Registration Story]]: The attendee limit counts registrations across the licence year on all the company's events; a cancellation frees the place. For /pm
- 2026-12-22 · flagged [[S-123 Exhibitors & Booths Story]]: An exhibitor invitation can't be accepted at the exhibitor limit; the organizer is told. For /pm
- 2026-12-22 · flagged [[S-29 Companies Story]]: The app's Organize events request becomes the licence request of D-78 (plan and business details, granted by staff); the old organizer request is replaced. For /pm
- 2026-12-22 · flagged [[F-15 Companies]]: The app's Organize events becomes the licence request of D-78; a company organizes events only with a granted licence (F-62)
- 2026-12-22 · flagged [[F-24 Exhibitor]]: An exhibitor invitation counts on the organizer's licence and can't be accepted once its exhibitor limit is reached; the app's Organize events becomes the licence request of D-78
- 2026-12-22 · flagged [[FR-55 Licences Frontend Requirements]]: Suspend is in the first release; no third plan; staff record an outside payment (amount, reference) on the grant; the attendee limit is per licence year across all events, a cancellation frees the place; suspended or ended licence: drafts stay, live events run, nothing new is published. For /frontend
- 2026-12-22 · flagged [[FR-44 Organizers & Events Oversight Frontend Requirements]]: The Licences list replaces the Organizers tab; Stop organizing becomes suspending the licence. For /frontend
- 2026-12-22 · flagged [[FR-45 Organizer Account & Team Frontend Requirements]]: The chooser shows Get a licence to an owner whose company has none. For /frontend
- 2026-12-22 · flagged [[FR-57 Exhibitor Workspace Frontend Requirements]]: S3: an accept at the organizer's exhibitor limit is refused; the organizer is told. For /frontend
