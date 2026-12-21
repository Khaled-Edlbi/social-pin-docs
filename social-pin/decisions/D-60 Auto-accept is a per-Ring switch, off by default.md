---
id: D-60
type: decision
status: decided
features: [badge-qr, connections]
decision: ND-60
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-18 Badge & QR", "S-37 Badge & QR Story", "FR-18 Badge & QR Frontend Requirements", "BD-18 Badge & QR Backend Delivery", "F-14 Connections", "S-23 Connections Story", "BD-14 Connections Backend Delivery", "D-35 A join code can be shown as a QR", "D-28 Scan someone in is not in the MVP"]
related: ["ND-60 Accepting badge scans automatically", "D-18 Ring names shown when joined knowingly", "D-61 Three free static codes on socialpin.me links"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-60 · Auto-accept is a per-Ring switch, off by default

**Answers:** [[ND-60 Accepting badge scans automatically]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-18 Badge & QR]], [[F-14 Connections]]

> This card is the answer to [[ND-60 Accepting badge scans automatically]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-60 Accepting badge scans automatically]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1. This changes [[D-35 A join code can be shown as a QR]] (a personal badge never offers a Ring) and [[D-28 Scan someone in is not in the MVP]] for this case.**

- **"Accept scans automatically"** is a switch **per Ring**, and per static code ([[D-61 Three free static codes on socialpin.me links]]). It is **off by default**.
- With it on, a person who scans the code and taps Connect is **accepted straight into that Ring**, with no request waiting for the owner.
- The membership counts as **placed**: the person does **not** see the Ring's name ([[D-18 Ring names shown when joined knowingly]]).
- With it off, nothing changes: Connect sends a request, the owner accepts and picks the Ring.
- The owner still cannot scan someone *into* their own Ring (D-28 stands for that direction).
- **Ruled out:** showing the Ring's name (option 2); static codes only (option 3); no auto-accept (option 4).

## Why

- On Omar Fostok's word, 2026-12-21, from the 26 Nov 2026 meeting notes.
- At a busy stand the owner should not approve every scan one by one; off by default keeps today's behaviour for everyone else.

## What it changes

- [[F-18 Badge & QR]] and [[S-37 Badge & QR Story]]: a new part, *Accept automatically*, on s34 (`/pm`).
- [[BD-18 Badge & QR Backend Delivery]]: the auto-accept setting on the Ring's badge and on each static code (`/backend`).
- [[F-14 Connections]], [[S-23 Connections Story]] and [[BD-14 Connections Backend Delivery]]: `POST /connections/requests { qrToken }` accepts straight into the Ring when the code's auto-accept is on, as a placed membership (`/backend`).
- [[FR-18 Badge & QR Frontend Requirements]]: the switch on s34 and on the static-code sheet (`/frontend`).
- [[D-35 A join code can be shown as a QR]] and [[D-28 Scan someone in is not in the MVP]]: amended by this card.

## Still open

- Whether the owner is told about each automatic accept (a notification, [[F-39 Notifications]]).

## Log

- 2026-12-21 · decided by Omar Fostok, option 1 · `/pm`
- 2026-12-21 · flagged [[BD-18 Badge & QR Backend Delivery]]: an auto-accept setting (per Ring, off by default) on the Ring's badge and on each static code
- 2026-12-21 · flagged [[BD-14 Connections Backend Delivery]]: POST /connections/requests { qrToken } accepts straight into the Ring, as a placed membership, when the code's auto-accept is on
- 2026-12-21 · flagged [[FR-18 Badge & QR Frontend Requirements]]: the Accept automatically switch on s34 and on the static-code sheet
- 2026-12-21 · flagged [[D-35 A join code can be shown as a QR]]: amended: a badge or static code may accept Connect straight into its Ring when its owner turns auto-accept on (off by default, the Ring's name hidden, S-37 S17); join codes unchanged
