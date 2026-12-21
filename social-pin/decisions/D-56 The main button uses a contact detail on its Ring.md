---
id: D-56
type: decision
status: decided
features: [ring-projection]
decision: ND-56
decidedBy: "Omar Fostok"
decidedAt: 2026-12-21
owner: "Omar Fostok"
affects: ["F-10 Ring Projection", "S-17 Ring Projection Story", "FR-10 Ring Projection Frontend Requirements", "BD-10 Ring Projection Backend Delivery", "F-13 Widgets", "BD-13 Widgets Backend Delivery", "F-12 View As & Pin Views"]
related: ["ND-56 What a Ring's main button points at", "D-03 Links entered once, switched on or off per Ring"]
created: 2026-12-21
updated: 2026-12-21
tags: [decision, decision/decided]
---

# ✅ D-56 · The main button uses a contact detail on its Ring

**Answers:** [[ND-56 What a Ring's main button points at]] · **Decided by:** Omar Fostok · **On:** 2026-12-21 · **Feature:** [[F-10 Ring Projection]]

> This card is the answer to [[ND-56 What a Ring's main button points at]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-56 What a Ring's main button points at]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1, with (a).**

- Each Ring may have **one main button**. Its target is **a contact detail already switched on in that Ring** (booking link, website, email, phone or WhatsApp), or **Connect**. Nothing is typed again.
- If that contact detail is later switched off in the Ring, or deleted, the button **falls back to Connect**. The button never shows something the Ring hides.
- **Who sees it:** someone **not connected** sees **Connect and the main button side by side**; someone **already in the Ring** sees **the main button only**.
- "Book a meeting" uses the Ring's booking link; an Availability widget can serve it once Widgets has one.
- **Ruled out:** a target typed for the button alone (option 2); only two fixed buttons (option 3); the button replacing Connect for strangers.

## Why

- On Omar Fostok's word, 2026-12-21, from the 26 Nov 2026 meeting notes.
- Reusing the Ring's own links keeps one source for each contact detail ([[D-03 Links entered once, switched on or off per Ring]]) and keeps the Ring's privacy intact.

## What it changes

- [[F-10 Ring Projection]] and [[S-17 Ring Projection Story]]: a new part, *Main button*, on s24 (`/pm`).
- [[BD-10 Ring Projection Backend Delivery]]: a main-button field on the Ring's projection (Connect, or the id of a link switched on in that Ring), set with `PATCH /rings/:ringId/projection`, returned to viewers, copied with the Ring, falling back to Connect when the link is off (`/backend`).
- [[FR-10 Ring Projection Frontend Requirements]]: the picker on s24 and the button on the card (`/frontend`).
- [[F-13 Widgets]] and [[BD-13 Widgets Backend Delivery]]: an Availability widget, when built, can be the target of "Book a meeting" (`/backend`).
- [[F-12 View As & Pin Views]]: the card shows Connect + main button to non-members, the main button alone to members.

## Still open

- What the main button does for a member when the target is Connect (they are already in): hidden, or the next contact detail. For the S-17 part.

## Log

- 2026-12-21 · decided by Omar Fostok, option 1 with (a) · `/pm`
- 2026-12-21 · flagged [[BD-10 Ring Projection Backend Delivery]]: a main-button field on the Ring's projection (Connect, or the id of a link switched on in that Ring), set with PATCH /rings/:ringId/projection, returned to viewers, copied with the Ring, falling back to Connect when the link is off
- 2026-12-21 · flagged [[FR-10 Ring Projection Frontend Requirements]]: the main-button picker on s24 and the main button on the card
- 2026-12-21 · flagged [[F-13 Widgets]]: an Availability widget, when built, can be the target of a Ring's main button ("Book a meeting")
- 2026-12-21 · flagged [[BD-13 Widgets Backend Delivery]]: an Availability widget, when built, can be the target of a Ring's main button ("Book a meeting")
- 2026-12-21 · flagged [[F-12 View As & Pin Views]]: the card shows Connect + the Ring's main button to non-members, the main button alone to members
