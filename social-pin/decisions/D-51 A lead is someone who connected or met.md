---
id: D-51
type: decision
status: decided
features: [exhibitor, event-analytics]
decision: ND-51
decidedBy: "Omar Fostok"
decidedAt: 2026-11-30
owner: "Omar Fostok"
affects: ["F-24 Exhibitor", "F-60 Exhibitor Workspace", "S-59 Exhibitor Story", "F-51 Event Analytics & Reports", "F-49 Exhibitors & Booths", "D-43 An organizer sees only what the attendee gave at registration", "S-53 Events During Story", "Ring Access Model"]
related: ["ND-51 What an exhibitor sees of the people at their booth", "D-43 An organizer sees only what the attendee gave at registration"]
created: 2026-11-30
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-51 · A lead is someone who connected or met

**Answers:** [[ND-51 What an exhibitor sees of the people at their booth]] · **Decided by:** Omar Fostok · **On:** 2026-11-30 · **Feature:** [[F-24 Exhibitor]], [[F-51 Event Analytics & Reports]]

> This card is the answer to [[ND-51 What an exhibitor sees of the people at their booth]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-51 What an exhibitor sees of the people at their booth]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: a lead is only an attendee who connected with the exhibitor or had a meeting with them.**

- **Everything else is a count, never a name:** badge scans, Ring opens, deck and video views. Nobody is listed for opening the exhibitor's Ring.
- **The leads CSV** holds, per lead: the name, the Pin name, and **only the fields that person's card shows the exhibitor**, plus how they became a lead (**connected** or **met**) and **when**. **No email** unless their card shows it.
- This closes what [[D-43 An organizer sees only what the attendee gave at registration|D-43]] left open (exhibitor leads).

## Why

- On Omar Fostok's word, 2026-11-30.
- Connecting or meeting is a choice the attendee made; opening a Ring, a deck or a video is not, and must not put their name on a list.
- The CSV can only carry what the person already shows the exhibitor, Ring by Ring ([[Ring Access Model]]).
- **Ruled out:** listing everyone who opened the Ring, deck or video; name and email for every lead.

## What it changes

- [[F-24 Exhibitor]] and [[S-59 Exhibitor Story]]: booth analytics are counts; the leads list and its CSV only the connected or met, with the fields their card shows (`/pm`).
- [[F-51 Event Analytics & Reports]]: leads per exhibitor are counted the same way; the organizer sees counts only (`/owner`, done: its *Decisions* line).
- [[S-53 Events During Story]]: what an exhibitor learns about who opened their stand is settled: a count, never a name (`/pm`).
- [[Ring Access Model]]: opening an exhibitor's Ring records a count, never who (`/backend`).

## Answered since (2026-12-22, Omar Fostok)

- **A product enquiry is not a lead**; it stays a count for the organizer and a conversation for the exhibitor ([[S-123 Exhibitors & Booths Story]] S14).
- **The leads CSV is in the first release**, with **only what each person shows on their default Ring** ([[S-131 Exhibitor Workspace Story]] S11).
- **Product enquiries come later** ([[S-131 Exhibitor Workspace Story]] S13, [[S-123 Exhibitors & Booths Story]] S14).
- **An exhibitor's products live at company level** and are reused across its events ([[S-131 Exhibitor Workspace Story]] S6, S9; [[S-123 Exhibitors & Booths Story]] S4).
- **The booth report's average across exhibitors shows only from 5 exhibitors at the event**, so no single company's figures can be read from it ([[S-131 Exhibitor Workspace Story]] S11).

## Still open

- Nothing on this question.

## Log

- 2026-11-30 · decided by Omar Fostok; flagged [[F-24 Exhibitor]], [[S-59 Exhibitor Story]], [[S-53 Events During Story]], [[Ring Access Model]]
- 2026-12-22 · flagged [[S-123 Exhibitors & Booths Story]]: S14: a product enquiry is not a lead, and enquiries come later; S4: products live at company level and are reused. For /pm
- 2026-12-22 · flagged [[S-131 Exhibitor Workspace Story]]: S11: the leads CSV is in the first release, with only what each person shows on the default Ring; S13 enquiries later; S6, S9 products at company level; the booth report's average shows from 5 exhibitors. For /pm
- 2026-12-22 · flagged [[FR-57 Exhibitor Workspace Frontend Requirements]]: The leads CSV is in the first release (default-Ring fields only); the average shows from 5 exhibitors; products at company level. For /frontend
- 2026-12-22 · flagged [[FR-49 Exhibitors & Booths Frontend Requirements]]: A product enquiry is not a lead; enquiries come later; products at company level. For /frontend
