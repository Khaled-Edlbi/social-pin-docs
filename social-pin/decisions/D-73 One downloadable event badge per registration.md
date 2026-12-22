---
id: D-73
type: decision
status: decided
features: [check-in]
decision: ND-73
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["S-124 Check-in Story", "F-50 Check-in", "F-22 Events Before", "F-47 Tickets & Registration"]
related: ["ND-73 The event badge", "D-59 The badge code changes every 60 seconds", "F-18 Badge & QR"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-73 · One downloadable event badge per registration

**Answers:** [[ND-73 The event badge]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-50 Check-in]]

> This card is the answer to [[ND-73 The event badge]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-73 The event badge]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- Each attendee gets an **event badge they can download**, carrying a **fixed ticket code**.
- **One badge per registration.**
- It is used **only at the door**, for check-in.
- A **second scan** of the same badge shows **"Already checked in"**.
- It is **separate from the Pin badge**: the Pin badge's code still changes every 60 seconds ([[D-59 The badge code changes every 60 seconds]]) and is for connecting, never for entry.
- **Ruled out:** an organizer-designed printed badge (option 2); the Pin badge as the ticket (option 3).

## Why

- On Omar Fostok's word, 2026-12-22 (the event decisions of 22 Dec 2026).
- A door needs a code that works offline and on a screenshot; the Pin badge's changing code is built for the opposite.

## What it changes

- [[S-124 Check-in Story|Check-in · S10]] and [[F-50 Check-in]]: S10 becomes the downloadable event badge with its fixed code; a scan shows "Already checked in" the second time; badge design and printing are no longer the part (`/pm`).
- [[F-47 Tickets & Registration]]: every registration issues one badge.
- [[F-22 Events Before]]: the attendee downloads the badge from the event in the app.
- [[F-18 Badge & QR]]: unchanged; the Pin badge is not an entry ticket.

## Answered since (2026-12-22, Omar Fostok)

- **The badge downloads as an image** in the first release. **A wallet pass comes later.**

- **A badge code someone else used first:** the scan shows **"Already checked in at {time}"**; staff check the person's ID, **undo the wrong check-in** and **check the person in by name** ([[S-124 Check-in Story]] S10, S11, S5).

## Still open

- Nothing on this card.

## Log

- 2026-12-22 · flagged [[S-124 Check-in Story]]: a downloadable event badge with a fixed ticket code, one per registration, door only; a second scan shows Already checked in; separate from the Pin badge (D-59)
- 2026-12-22 · flagged [[FR-50 Check-in Frontend Requirements]]: a downloadable event badge with a fixed ticket code, one per registration, door only; a second scan shows Already checked in; separate from the Pin badge (D-59)
- 2026-12-22 · flagged [[S-49 Events Before Story]]: a downloadable event badge with a fixed ticket code, one per registration, door only; a second scan shows Already checked in; separate from the Pin badge (D-59)
- 2026-12-22 · flagged [[S-124 Check-in Story]]: the event badge downloads as an image in the first release; a wallet pass comes later (S10). For /pm
- 2026-12-22 · flagged [[FR-50 Check-in Frontend Requirements]]: the event badge downloads as an image in the first release; a wallet pass comes later. For /frontend
- 2026-12-22 · flagged [[S-124 Check-in Story]]: S10: a badge code used by someone else first shows 'Already checked in at {time}'; staff check ID, undo the wrong check-in (S11) and check the person in by name (S5). For /pm
- 2026-12-22 · flagged [[FR-50 Check-in Frontend Requirements]]: a badge code used by someone else first shows 'Already checked in at {time}'; staff check ID, undo the wrong check-in and check the person in by name. For /frontend
