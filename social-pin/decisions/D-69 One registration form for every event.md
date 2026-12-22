---
id: D-69
type: decision
status: decided
features: [tickets-registration]
decision: ND-69
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["S-121 Tickets & Registration Story", "F-47 Tickets & Registration", "S-122 Attendees Story", "F-36 Gemma AI"]
related: ["ND-69 The registration form", "D-43 An organizer sees only what the attendee gave at registration", "F-27 Payments & Orders"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-69 · One registration form for every event

**Answers:** [[ND-69 The registration form]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-47 Tickets & Registration]]

> This card is the answer to [[ND-69 The registration form]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-69 The registration form]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- **One registration form**, the same for every event.
- **Required:** full name and email.
- **Optional:** company and role, industry, and the person's goal for the event.
- **Smart Match uses industry and goal** to suggest people to meet at the event.
- **Later:** the organizer's **own questions** (S3's *+ Add a question*, and the more advanced question parts of the story).
- **The Damascus event is free to join** (Omar Fostok, 2026-12-22): it registers with this form and no ticket price, so it needs no checkout or payment ([[F-27 Payments & Orders]]).
- **Ruled out for now:** organizer questions from the start (option 2); name and email only (option 3).

## Why

- On Omar Fostok's word, 2026-12-22 (the event decisions of 22 Dec 2026).
- A fixed form is the same for every attendee and every event, and gives Smart Match two answers it can rely on.

## What it changes

- [[S-121 Tickets & Registration Story|Tickets & Registration · S3]] and [[F-47 Tickets & Registration]]: S3 becomes the fixed form; *+ Add a question* and the organizer's own questions move later (`/pm`).
- [[S-122 Attendees Story]]: the attendee list and its CSV show the fixed fields (`/pm`).
- [[F-36 Gemma AI]]: Smart Match at an event reads the attendee's industry and goal answers.
- [[D-43 An organizer sees only what the attendee gave at registration]] stands: the organizer sees these answers and nothing else.

## Answered since (2026-12-22, Omar Fostok)

- **Industry** is **one choice from a fixed list, the same for the whole app**: Technology, Finance, Health, Education, Retail, Food and hospitality, Manufacturing, Media and marketing, Government and nonprofit, Other.
- **Goal** is **several choices**: meet people, find suppliers, learn, hire, invest.
- **Only Smart Match uses them** ([[F-36 Gemma AI]]); other attendees never see someone's industry or goal. The organizer sees the answers on Attendees, as with every answer on the form ([[D-43 An organizer sees only what the attendee gave at registration]]).

## Still open

- Nothing on this card.

## Log

- 2026-12-22 · flagged [[S-121 Tickets & Registration Story]]: one registration form: full name and email required; company and role, industry, goal optional; Smart Match uses industry and goal; organizer questions later; the Damascus event is free to join
- 2026-12-22 · flagged [[S-122 Attendees Story]]: one registration form: full name and email required; company and role, industry, goal optional; Smart Match uses industry and goal; organizer questions later; the Damascus event is free to join
- 2026-12-22 · flagged [[FR-47 Tickets & Registration Frontend Requirements]]: one registration form: full name and email required; company and role, industry, goal optional; Smart Match uses industry and goal; organizer questions later; the Damascus event is free to join
- 2026-12-22 · flagged [[FR-48 Attendees Frontend Requirements]]: one registration form: full name and email required; company and role, industry, goal optional; Smart Match uses industry and goal; organizer questions later; the Damascus event is free to join
- 2026-12-22 · flagged [[S-121 Tickets & Registration Story]]: industry is one choice from a fixed app-wide list (Technology, Finance, Health, Education, Retail, Food and hospitality, Manufacturing, Media and marketing, Government and nonprofit, Other); goal several choices (meet people, find suppliers, learn, hire, invest); only Smart Match uses them, other attendees never see them. For /pm
- 2026-12-22 · flagged [[FR-47 Tickets & Registration Frontend Requirements]]: industry is one choice from a fixed app-wide list of ten (on D-69); goal several of five choices; only Smart Match uses them. For /frontend
- 2026-12-22 · flagged [[S-49 Events Before Story]]: the one fixed registration form in the app: full name, email, company and role, industry (one of a fixed list), goal (several choices); only Smart Match uses industry and goal. For /pm
- 2026-12-22 · flagged [[F-36 Gemma AI]]: Smart Match uses the registration form's industry (one choice from a fixed app-wide list) and goal (several choices); only Smart Match sees them
