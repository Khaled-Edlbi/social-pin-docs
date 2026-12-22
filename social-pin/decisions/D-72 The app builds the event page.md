---
id: D-72
type: decision
status: decided
features: [event-page]
decision: ND-72
decidedBy: "Omar Fostok"
decidedAt: 2026-12-22
owner: "Omar Fostok"
affects: ["F-53 Event Page & Sharing", "F-46 Event Setup & Publishing", "F-22 Events Before", "F-54 Promotion"]
related: ["ND-72 Who builds the event page"]
created: 2026-12-22
updated: 2026-12-22
tags: [decision, decision/decided]
---

# ✅ D-72 · The app builds the event page

**Answers:** [[ND-72 Who builds the event page]] · **Decided by:** Omar Fostok · **On:** 2026-12-22 · **Feature:** [[F-53 Event Page & Sharing]]

> This card is the answer to [[ND-72 Who builds the event page]]. The needs-decision card keeps the question, the facts and the options; this decision card says what was decided, why, and what it changes. `draft` while the answer is prepared; `decided` only by the PM or the owner, on the user's word, with `decidedBy` and `decidedAt`: then [[ND-72 Who builds the event page]] shows Fulfilled by itself and the cards it blocked continue.

## What was decided

**Option 1.**

- The **event page is built by the app** from the event's details, agenda and speakers, the same layout for every event.
- **No page builder, no themes, no share kit.**
- **What stays:** the **share link** and the organizer's **preview**.
- An organizer **may link their own landing page** from the event.
- **Ruled out:** a section-based builder (option 2) and a free-form one (option 3).

## Why

- On Omar Fostok's word, 2026-12-22 (the event decisions of 22 Dec 2026).
- One page layout is less to build and keeps every event looking like Social Pin; an organizer who wants their own design already has a site to link.

## What it changes

- [[F-53 Event Page & Sharing]]: no sections, order, cover, colours or font to choose; what is left is the share link, the preview and a field for the organizer's own landing page.
- [[F-46 Event Setup & Publishing]]: the preview stays as it is; the landing-page link is a field of the event's details.
- [[F-22 Events Before]]: the app's event page shows the organizer's landing-page link when there is one.
- [[F-54 Promotion]]: no share kit (ready-made images or posts) to promote the event.

## Answered since (2026-12-22, Omar Fostok)

- **Registration stays in the app only.** The web page **hands off to the app** to register; **web registration comes later** ([[F-53 Event Page & Sharing]]).
- **The backend serves the web page**: a **read-only** page of the event with **"Open in app"** ([[S-127 Event Page & Sharing Story]]).
- **The organizer may add an optional link to their own page**, shown on the event page.

## Still open

- Nothing on this card.

## Log

- 2026-12-22 · flagged [[S-49 Events Before Story]]: the app builds the event page: no page builder, themes or share kit; share link and preview stay; the organizer may link their own landing page
- 2026-12-22 · flagged [[S-127 Event Page & Sharing Story]]: registration stays in the app only; the web page hands off to the app; web registration comes later. For /pm
- 2026-12-22 · flagged [[FR-53 Event Page & Sharing Frontend Requirements]]: registration stays in the app only; the web page hands off to the app; web registration comes later. For /frontend
- 2026-12-22 · flagged [[S-49 Events Before Story]]: the event's web page hands off to the app to register; web registration comes later. For /pm
- 2026-12-22 · flagged [[S-127 Event Page & Sharing Story]]: The backend serves a read-only web page with Open in app; the organizer may add an optional link to their own page. For /pm
- 2026-12-22 · flagged [[FR-53 Event Page & Sharing Frontend Requirements]]: The web page is served by the backend, read-only, with Open in app; an optional organizer link field. For /frontend
