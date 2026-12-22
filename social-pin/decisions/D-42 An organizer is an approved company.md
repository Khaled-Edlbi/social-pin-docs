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
related: ["ND-42 Who may organize events", "D-39 The company domain and the title switch show in the MVP"]
created: 2026-11-30
updated: 2026-11-30
tags: [decision, decision/decided]
---

# ✅ D-42 · An organizer is an approved company

> ⚠ Affected by [[D-78 Licences in the first release]] (2026-12-22): the licence replaces the approval of a company: a company asks for a licence with a plan and business details, makes drafts at once, and publishes and takes payouts once staff verify the business and grant it (F-62)

**Answers:** [[ND-42 Who may organize events]] · **Decided by:** Omar Fostok · **On:** 2026-11-30 · **Feature:** [[F-45 Organizer Account & Team]], [[F-44 Organizers & Events Oversight]]

> This card is the answer to [[ND-42 Who may organize events]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-42 Who may organize events]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: an organizer is a company ([[F-15 Companies]]) that a super admin has approved.**

- The company's owner asks to organize events; a super admin approves it in the Admin Console.
- A super admin can also make a company an organizer directly, without a request.
- It is not a new kind of account.
- Exhibitors are companies too, so one company may organize one event and exhibit at another.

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

## Still open

- What the request asks for, and any proof beyond the website domain ([[D-39 The company domain and the title switch show in the MVP]]).

## Log

- 2026-11-30 · decided by Omar Fostok; flagged [[F-15 Companies]], [[F-24 Exhibitor]], [[S-29 Companies Story]]
