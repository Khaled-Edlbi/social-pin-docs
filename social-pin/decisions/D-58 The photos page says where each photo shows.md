---
id: D-58
type: decision
status: decided
features: [photo-library]
decision: ND-58
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-06 Photo Library", "S-11 Photo Library Story", "FR-06 Photo Library Frontend Requirements"]
related: ["ND-58 What the photos page clarifies", "D-02 One main profile every Ring starts from"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-58 · The photos page says where each photo shows

**Answers:** [[ND-58 What the photos page clarifies]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-06 Photo Library]]

> This card is the answer to [[ND-58 What the photos page clarifies]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-58 What the photos page clarifies]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1: only a clearer page.**

- One photos page that says, for each photo, **where it shows**: the main photo (on the Pin and the Core Ring, everyone sees it), each Ring's own photo or "uses your main photo", and the library ("upload once, pick which Rings show each one; a photo in no Ring is private").
- **No backend change**: everything it shows is already in `GET /files?kind=image` (`usedBy`, `isMainPhoto`) and the projection.
- **Ruled out:** a "no photo in this Ring" mode (option 2); a cover photo or gallery (option 3).

## Why

- On Omar Fostok's word, 2026-12-21.
- The behaviour is built; what was unclear is the explanation.

## What it changes

- [[F-06 Photo Library]] and [[S-11 Photo Library Story]]: a new part, *Where each photo shows*, on s30; the story reopens from fulfilled (`/pm`).
- [[FR-06 Photo Library Frontend Requirements]]: the page layout and copy (`/frontend`).

## Still open

- Nothing.

## Log

- 2026-12-21 · decided by Omar Fostok, option 1 · `/pm`
- 2026-12-21 · flagged [[FR-06 Photo Library Frontend Requirements]]: the photos page (s30) says where each photo shows: page layout and copy
