---
id: D-42
type: decision
status: decided
features: [organizer-account, organizers-oversight]
decision: ND-42
decidedBy: "Omar Fostok"
decidedAt: 2026-11-30
owner: "Omar Fostok"
affects: ["F-44 Organizers & Events Oversight", "F-45 Organizer Account & Team", "F-15 Companies", "F-24 Exhibitor", "S-29 Companies Story"]
related: ["ND-42 Who may organize events", "D-39 The company domain and the title switch show in the MVP", "D-78 Licences in the first release", "F-62 Licences"]
created: 2026-11-30
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-42 · An organizer is an approved company

**Answers:** [[ND-42 Who may organize events]] · **Decided by:** Omar Fostok · **On:** 2026-11-30 · **Feature:** [[F-45 Organizer Account & Team]], [[F-44 Organizers & Events Oversight]]

> This card is the answer to [[ND-42 Who may organize events]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-42 Who may organize events]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: an organizer is a company ([[F-15 Companies]]) that a super admin has approved.**

- It is not a new kind of account.
- Exhibitors are companies too, so one company may organize one event and exhibit at another.
- **Since 2026-12-22, the approval is a licence** ([[D-78 Licences in the first release]], [[F-62 Licences]]):
  - The company's owner **asks for an Events manager licence** with a plan (Starter, Standard, or limits made by staff) and the business details (legal name, registration number, country, website). This replaces asking to organize events.
  - The company **makes drafts at once**; **publishing and payouts wait** until staff verify the business.
  - A super admin **verifies the business and grants the licence by hand**, with a reason kept in the audit trail, or asks for more details; payment happens outside the app in the first release.
  - A super admin can also grant a licence directly, without a request; this replaces making a company an organizer.
- *Before 2026-12-22:* the owner asked to organize events and a super admin approved the request, or made a company an organizer directly.

## Why

- On Omar Fostok's word, 2026-11-30, with the Dashboard's features.
- Companies already have an owner and a team, and the Dashboard signs in with the same Social Pin account: a second kind of account would split one company in two.
- **Ruled out:** a separate organizer account type.

## What it changes

- [[F-44 Organizers & Events Oversight]]: the approval is a super admin's, of a company's request or directly (`/owner`, done: its *Decisions* line).
- [[F-45 Organizer Account & Team]]: "Organize events" is turned on for an existing company and waits on that approval (`/owner`, done: its *Decisions* line).
- [[F-15 Companies]]: a company may become an organizer (`/pm`, its *Decisions* list).
- [[F-24 Exhibitor]]: an exhibitor is a company that may also organize other events (`/pm`, its *Decisions* list).
- [[S-29 Companies Story]]: a company's owner can ask to organize events, when a part covers it (`/pm`).
- Since [[D-78 Licences in the first release]]: [[S-118 Organizers & Events Oversight Story|S-118 S1–S2]] (staff verify and grant in place of approving) and [[S-119 Organizer Account & Team Story|S-119 S5]] (the owner asks for a licence) follow the licence model (`/pm`, done 2026-12-22); the licence screens are [[S-129 Licences Story]].

## Still open

- ~~What the request asks for, and any proof beyond the website domain~~: answered by [[D-78 Licences in the first release]]: a plan and the legal name, registration number, country and website, checked once by staff.

## Log

- 2026-11-30 · decided by Omar Fostok; flagged [[F-15 Companies]], [[F-24 Exhibitor]], [[S-29 Companies Story]]
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-written` · updated to the licence model of [[D-78 Licences in the first release]] on Omar Fostok's word: a company asks for a licence and staff verify and grant it, in place of approving a request; what the request asks for is answered; the D-78 flag cleared · `/pm`
