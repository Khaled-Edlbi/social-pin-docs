---
id: D-62
type: decision
status: decided
features: [ring-access, discover-hub, view-as]
decision: ND-62
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-08 Ring Access Engine", "S-15 Ring Access Engine Story", "BD-08 Ring Access Engine Backend Delivery", "FR-08 Ring Access Engine Frontend Requirements", "F-19 Discover Hub & Search", "S-42 Discover Hub & Search Story", "BD-19 Discover Hub & Search Backend Delivery", "FR-19 Discover Hub & Search Frontend Requirements", "F-12 View As & Pin Views", "FR-12 View As & Pin Views Frontend Requirements", "D-41 Discover searches people by part of their Pin name"]
related: ["ND-62 A stranger opening the Core Ring", "D-22 The public page only says the Pin exists", "D-66 The default Ring is called the Core Ring"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-62 · Signed-in people may open a stranger's Core Ring

**Answers:** [[ND-62 A stranger opening the Core Ring]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-08 Ring Access Engine]], [[F-19 Discover Hub & Search]], [[F-12 View As & Pin Views]]

> This card is the answer to [[ND-62 A stranger opening the Core Ring]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-62 A stranger opening the Core Ring]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1. This changes rule 3 of [[D-41 Discover searches people by part of their Pin name]].**

- A **signed-in** person who is **not blocked** may open the **Core Ring** (the default Ring, [[D-66 The default Ring is called the Core Ring]]) of someone they are not connected to, from search or Discover. They see it read-only, with **Connect** (and the owner's main button, [[D-56 The main button uses a contact detail on its Ring]]).
- Only the Core Ring: no other Ring opens for a stranger.
- A privacy switch, **"Strangers can see my Core Ring"**, is **on by default**; turned off, a stranger sees name and photo only, as today.
- Blocked, unknown and switched-off keep the one 404 `E_RING_ACCESS_01`, so nothing tells them apart.
- The public web page is unchanged ([[D-22 The public page only says the Pin exists]]).
- **Ruled out:** the switch off by default (option 2); always visible (option 3); no change (option 4).

## Why

- On Omar Fostok's word, 2026-12-21, from the 26 Nov 2026 meeting notes.
- The Core Ring is meant to hold only what you would show a stranger, and the scan path already presents a Ring without membership.

## What it changes

- [[F-08 Ring Access Engine]], [[S-15 Ring Access Engine Story]] and [[BD-08 Ring Access Engine Backend Delivery]]: a new rule, the default Ring readable by signed-in, unblocked users when the owner's switch is on (`/pm`, `/backend`).
- [[F-19 Discover Hub & Search]], [[S-42 Discover Hub & Search Story]] and [[BD-19 Discover Hub & Search Backend Delivery]]: `canOpenCard` true for strangers whose switch is on; S5's copy changes (`/pm`, `/backend`).
- [[F-12 View As & Pin Views]] and [[FR-12 View As & Pin Views Frontend Requirements]]: the stranger's view of a Core Ring (`/frontend`).
- [[FR-08 Ring Access Engine Frontend Requirements]] and [[FR-19 Discover Hub & Search Frontend Requirements]]: the privacy switch and the row that opens (`/frontend`).
- [[D-41 Discover searches people by part of their Pin name]]: rule 3 amended by this card.

## Still open

- Where the switch lives (Privacy settings, or the Core Ring's settings) and whether it merges with `findableByPinName`: for the S-15 part.

## Log

- 2026-12-21 · decided by Omar Fostok, option 1 · `/pm`
- 2026-12-21 · flagged [[BD-08 Ring Access Engine Backend Delivery]]: new rule: the default (Core) Ring is readable by signed-in, unblocked users when the owner's switch is on
- 2026-12-21 · flagged [[BD-19 Discover Hub & Search Backend Delivery]]: canOpenCard is true for strangers whose Core Ring switch is on
- 2026-12-21 · flagged [[F-12 View As & Pin Views]]: a stranger who is signed in may open a person's Core Ring when that person's switch is on
- 2026-12-21 · flagged [[FR-12 View As & Pin Views Frontend Requirements]]: the stranger's view of a Core Ring
- 2026-12-21 · flagged [[FR-08 Ring Access Engine Frontend Requirements]]: the privacy switch that lets signed-in strangers open the Core Ring
- 2026-12-21 · flagged [[FR-19 Discover Hub & Search Frontend Requirements]]: a Discover row opens the stranger's Core Ring when their switch is on
- 2026-12-21 · flagged [[D-41 Discover searches people by part of their Pin name]]: rule 3 amended: a signed-in, unblocked stranger may open your Core Ring from search when 'Strangers can see my Core Ring' is on (on by default, S-15 S9, S-42 S2)
