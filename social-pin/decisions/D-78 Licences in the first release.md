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

## Still open

- What a licence costs per plan, and how payment outside the app is recorded.
- Whether an attendee limit counts registrations across all the company's events in the year, or per event.

## Log

- 2026-12-22 · raised and decided in one step on Omar Fostok's word; replaces D-76 · `/owner`
- 2026-12-22 · flagged [[D-42 An organizer is an approved company]]: the licence replaces the approval of a company: a company asks for a licence with a plan and business details, makes drafts at once, and publishes and takes payouts once staff verify the business and grant it (F-62)
- 2026-12-22 · flagged [[S-118 Organizers & Events Oversight Story]]: S1-S2: the licence replaces the approval of a company; staff verify the business and grant a licence (plan, reason in the audit trail) in place of approving a request or making a company an organizer (F-62). For /pm
- 2026-12-22 · flagged [[S-119 Organizer Account & Team Story]]: S5: the licence replaces asking to organize; the company asks for a licence with a plan and business details and can make drafts at once; publishing and payouts wait until staff verify the business (F-62). For /pm
- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: publishing waits for a granted licence, stops at the plan's event limit and after the licence ends; drafts are always allowed (F-62). For /pm
- 2026-12-22 · flagged [[S-121 Tickets & Registration Story]]: new sign-ups stop at the licence's attendee limit, with a warning to the owner at 80% (F-62). For /pm
- 2026-12-22 · flagged [[S-123 Exhibitors & Booths Story]]: exhibitor invitations stop at the licence's exhibitor limit, with a warning to the owner at 80% (F-62). For /pm
