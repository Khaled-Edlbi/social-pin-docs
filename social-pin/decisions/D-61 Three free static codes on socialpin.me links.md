---
id: D-61
type: decision
status: decided
features: [badge-qr, subscription]
decision: ND-61
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-18 Badge & QR", "S-37 Badge & QR Story", "FR-18 Badge & QR Frontend Requirements", "BD-18 Badge & QR Backend Delivery", "F-28 Subscription (Free vs Pro)", "S-71 Subscription (Free vs Pro) Story", "D-12 The badge QR is a socialpin.me link"]
related: ["ND-61 Three free static codes", "D-60 Auto-accept is a per-Ring switch, off by default", "D-59 The badge code changes every 60 seconds", "D-35 A join code can be shown as a QR"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-61 · Three free static codes on socialpin.me links

**Answers:** [[ND-61 Three free static codes]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-18 Badge & QR]], [[F-28 Subscription (Free vs Pro)]]

> This card is the answer to [[ND-61 Three free static codes]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-61 Three free static codes]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1. This replaces "a permanent code is part of Pro" ([[S-71 Subscription (Free vs Pro) Story]], [[F-28 Subscription (Free vs Pro)]]).**

- Everyone gets **3 static codes free**: badge codes that **never change**, for printing.
- Each static code has a label, **opens a Ring the owner chooses**, has its own **auto-accept** switch ([[D-60 Auto-accept is a per-Ring switch, off by default]]), can be **turned off** at any time (it then stops working), and shows **how many times it was scanned**.
- They are **badge codes**, not join codes: scanning one opens the chosen Ring's card like the phone badge, and never names the Ring to the person who scans ([[D-35 A join code can be shown as a QR]] stays for join codes).
- Their QR is a **socialpin.me link** ([[D-12 The badge QR is a socialpin.me link]]), so a phone camera opens it. They are **built now as if the link is ready**: the link route and the app-link files are part of this work, not a blocker. The domain must be live before release.
- The phone badge keeps its 60-second code ([[D-59 The badge code changes every 60 seconds]]).
- **Ruled out:** waiting for the domain before building (option 2); app-only links (option 3); Pro-only (option 4).

## Why

- On Omar Fostok's word, 2026-12-21, from the 26 Nov 2026 meeting notes.
- Printing needs a code that never changes; badge codes keep the badge's privacy (no Ring name).

## What it changes

- [[F-18 Badge & QR]] and [[S-37 Badge & QR Story]]: a new part, *Static codes*, on s34 (`/pm`).
- [[BD-18 Badge & QR Backend Delivery]]: static codes on `ring_qr_tokens` (no expiry, a label, the chosen Ring, auto-accept, turned off, scan count), a limit of 3 per person, the socialpin.me link route and app-link files (`/backend`).
- [[FR-18 Badge & QR Frontend Requirements]]: the *Make a static code* sheet and the *Static codes* list (`/frontend`).
- [[F-28 Subscription (Free vs Pro)]] and [[S-71 Subscription (Free vs Pro) Story]]: a permanent code is no longer a Pro benefit; 3 are free (`/pm`).
- [[D-12 The badge QR is a socialpin.me link]]: the link is built with this work; the domain must be live before release.

## Still open

- Whether more than 3 becomes a Pro benefit once Pro can be bought.
- What a turned-off code's link shows to someone who scans it.

## Log

- 2026-12-21 · decided by Omar Fostok, option 1, built now as if the socialpin.me link is ready · `/pm`
- 2026-12-21 · flagged [[BD-18 Badge & QR Backend Delivery]]: static codes on ring_qr_tokens (no expiry, a label, the chosen Ring, auto-accept, turned off, scan count), 3 per person, the socialpin.me link route and app-link files
- 2026-12-21 · flagged [[FR-18 Badge & QR Frontend Requirements]]: the Make a static code sheet and the Static codes list (3 free)
- 2026-12-21 · flagged [[D-12 The badge QR is a socialpin.me link]]: static codes are built now as socialpin.me links: the /q/:token route and the app-link files go in with S-37 S18; the domain must be live before release
