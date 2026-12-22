---
id: D-70
type: decision
status: decided
features: [event-setup]
decision: ND-70
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["S-120 Event Setup & Publishing Story", "F-46 Event Setup & Publishing", "F-22 Events Before", "D-71 Event messages go by email only"]
related: ["ND-70 Speakers without a Pin"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-70 · Speakers without a Pin get a private invitation

**Answers:** [[ND-70 Speakers without a Pin]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-46 Event Setup & Publishing]]

> This card is the answer to [[ND-70 Speakers without a Pin]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-70 Speakers without a Pin]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- The organizer can **add a speaker by hand** (name, and the email the invitation goes to), as well as by Pin name. A speaker added by hand is **listed on the event at once**.
- The speaker gets a **private, one-use invitation**: a **link and a code**.
- When they accept, the speaker is **linked to their Pin if the Pin has the same verified email**. **Otherwise the organizer approves** the link before it is made.
- The organizer can **cancel** an invitation and **resend** it (resending replaces the old link and code).
- A speaker is **never matched to a Pin by name**.
- **Ruled out:** Pin name only (option 2); speakers never linked to a Pin (option 3).

## Why

- On Omar Fostok's word, 2026-12-22 (the event decisions of 22 Dec 2026).
- Many speakers are not on Social Pin when the programme is announced; the verified email, or the organizer's approval, keeps someone else from claiming their slot.

## What it changes

- [[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S5]] and [[F-46 Event Setup & Publishing]]: *Add a speaker* gains "by hand"; the waiting state, cancel, resend and the approval of a link on a different email (`/pm`).
- [[F-22 Events Before]]: the event page lists a speaker added by hand straight away, with what the organizer entered, until they link a Pin.
- [[D-71 Event messages go by email only]]: the invitation goes by email.

## Answered since (2026-12-22, Omar Fostok)

- **An invitation is valid for 30 days.**
- **Send again** makes a **new link and code** and **cancels the old one**.
- **Once a speaker links their account, their own Social Pin profile (what they choose to share) replaces what the organizer typed**; the **talk title stays** as the organizer set it.

## Still open

- Nothing on this card.

## Log

- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: speakers without a Pin: added by hand and listed at once; private one-use invitation (link and code); linked on the same verified email, otherwise the organizer approves; cancel and resend; never matched by name
- 2026-12-22 · flagged [[FR-46 Event Setup & Publishing Frontend Requirements]]: speakers without a Pin: added by hand and listed at once; private one-use invitation (link and code); linked on the same verified email, otherwise the organizer approves; cancel and resend; never matched by name
- 2026-12-22 · flagged [[S-49 Events Before Story]]: a speaker without a Pin accepts the event's private invitation (link and code, valid 30 days) in the app; the same verified email links the listing, another email waits for the organizer. For /pm
- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: a speaker invitation is valid for 30 days; Send again makes a new link and code and cancels the old one (S5, open question answered). For /pm
- 2026-12-22 · flagged [[FR-46 Event Setup & Publishing Frontend Requirements]]: a speaker invitation is valid for 30 days; Send again makes a new link and code and cancels the old one. For /frontend
- 2026-12-22 · flagged [[S-120 Event Setup & Publishing Story]]: S5: once a speaker links their account, their own profile (what they share) replaces what the organizer typed; the talk title stays. For /pm
- 2026-12-22 · flagged [[FR-46 Event Setup & Publishing Frontend Requirements]]: once a speaker links their account, their own profile (what they share) replaces what the organizer typed; the talk title stays. For /frontend
- 2026-12-22 · flagged [[S-127 Event Page & Sharing Story]]: a linked speaker shows their own profile (what they share), not what the organizer typed; the talk title stays. For /pm
