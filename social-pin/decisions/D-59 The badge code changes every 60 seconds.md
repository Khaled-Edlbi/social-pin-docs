---
id: D-59
type: decision
status: decided
features: [badge-qr, connections]
decision: ND-59
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-18 Badge & QR", "S-37 Badge & QR Story", "FR-18 Badge & QR Frontend Requirements", "BD-18 Badge & QR Backend Delivery", "F-14 Connections", "BD-14 Connections Backend Delivery", "S-71 Subscription (Free vs Pro) Story", "D-11 The badge code stays the same for its day"]
related: ["ND-59 How long a badge code lives", "D-11 The badge code stays the same for its day"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-59 · The badge code changes every 60 seconds

**Answers:** [[ND-59 How long a badge code lives]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-18 Badge & QR]], [[F-14 Connections]]

> This card is the answer to [[ND-59 How long a badge code lives]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-59 How long a badge code lives]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1. This replaces [[D-11 The badge code stays the same for its day]].**

- The badge code on the phone **changes every 60 seconds**, with a live countdown ("New code in 0:42"). A photo of the badge stops working.
- A code with only a few seconds left is not handed out (the same reuse margin as the event pass).
- **10 minutes of grace:** a person who scanned a code can still **Connect** (and Block, or read the relationship) with it for **10 minutes after the scan**. Opening the card from an old code after it changed still fails.
- The scan count keeps adding up every code the Ring has had.
- Printed codes that never change are separate ([[D-61 Three free static codes on socialpin.me links]]).
- **Ruled out:** 60 s with no grace (option 2); one code a day (option 3).

## Why

- On Omar Fostok's word, 2026-12-21, from the 26 Nov 2026 meeting notes.
- The pass already proves 60 s codes in the same table; the grace window keeps Connect reliable, the reason D-11 chose a day.

## What it changes

- [[F-18 Badge & QR]] and [[S-37 Badge & QR Story]]: a new part, *60-second code*, on s34 (`/pm`).
- [[BD-18 Badge & QR Backend Delivery]]: badge lifetime 60 s, a reuse margin, a look at the `E_BADGE_01` rate limit (`/backend`).
- [[F-14 Connections]] and [[BD-14 Connections Backend Delivery]]: `{ qrToken }` routes accept a code for 10 minutes after the scan (`/backend`).
- [[FR-18 Badge & QR Frontend Requirements]]: the countdown and refresh (`/frontend`).
- [[S-71 Subscription (Free vs Pro) Story]]: the Free badge code is the 60 s code, no longer 24 h (`/pm`).
- [[D-11 The badge code stays the same for its day]]: replaced by this card.

## Still open

- How the grace is enforced (a short-lived token given when the card opens, or the scan time kept with the code): for the backend part.

## Log

- 2026-12-21 · decided by Omar Fostok, option 1, replaces D-11 · `/pm`
- 2026-12-21 · flagged [[BD-18 Badge & QR Backend Delivery]]: the badge code lives 60 s (was 24 h), with a reuse margin; look again at the E_BADGE_01 rate limit
- 2026-12-21 · flagged [[BD-14 Connections Backend Delivery]]: { qrToken } routes accept a badge code for 10 minutes after the scan (codes now change every 60 s)
- 2026-12-21 · flagged [[FR-18 Badge & QR Frontend Requirements]]: the badge code changes every 60 s: countdown and refresh on s34
- 2026-12-21 · flagged [[D-11 The badge code stays the same for its day]]: replaced: the badge code now changes every 60 seconds, with 10 minutes of grace for Connect after a scan (S-37 S16); this card no longer holds
