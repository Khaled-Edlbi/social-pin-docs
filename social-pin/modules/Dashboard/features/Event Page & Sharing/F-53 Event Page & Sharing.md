---
id: F-53
type: feature
module: dashboard
feature: event-page
release: mvp
screens: []
owner: "khaled"
depends: ["F-46 Event Setup & Publishing", "F-22 Events Before"]
affects: ["F-22 Events Before"]
related: ["F-52 Event Settings & Templates", "F-57 Sponsors", "F-54 Promotion"]
created: 2026-12-09
updated: 2026-12-22
tags: [feature, module/dashboard, release/mvp]
---

# Event Page & Sharing

> ⚠ Affected by [[S-127 Event Page & Sharing Story]] (2026-12-22): the design has no field for the organizer's own landing page: the organizer puts our share link or form link on their own page (S-127 S3); 'the organizer may link their own landing page' and the Design reference line (screens now exist) are for /owner to align

**Backend:** in progress · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-127 Event Page & Sharing Story|Story]] · [[FR-53 Event Page & Sharing Frontend Requirements|Frontend Requirements]] · [[BD-54 Event Page & Sharing Backend Delivery|Backend Delivery]] · [[Event Page & Sharing Backend Integration|Backend Integration]] · [[Event Page & Sharing Frontend Delivery|Frontend Delivery]] · [[Event Page & Sharing QA Backend|QA Backend]] · [[Event Page & Sharing QA Frontend|QA Frontend]]

Every event has a page, and **the app builds it** from what the organizer has set up: the event's details, dates and venue, its agenda and sub-events ([[D-79 Sub-events in the first release]]), and its speakers ([[D-72 The app builds the event page]]). The app already shows that page ([[F-22 Events Before]]) and the organizer previews it ([[F-46 Event Setup & Publishing]]). What this feature adds is the **share link** that opens the event, and a field where the organizer may put **their own landing page**, which the event page then links to. There is **no page builder, no themes and no share kit**: the organizer does not choose sections, order, cover, colours or font, and gets no flyer or social card. An open event with no tickets still needs this page to send people to.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. What the app shows: [[F-22 Events Before]] (s48, s49). The model it comes from: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#modules) research (2026-12-07).

## Product rules

- On in every event: every event has a page, built by the app, the same layout for every event.
- The organizer controls what is on it only through the event's details, agenda and speakers; there is no page builder, theme or share kit.
- The share link and the preview are always there; the organizer's own landing page is an optional link.
- The page shows only what the organizer and the speakers chose to share; never who registered. A speaker added by hand shows what the organizer entered until they link their Pin; then their own profile, what they share, replaces it, and the talk title stays ([[D-70 Speakers without a Pin get a private invitation]]).
- A private event's page opens only for invited people, with an optional password; an unlisted one is not on the Events tab.

## Decisions

- [[ND-72 Who builds the event page]] → [[D-72 The app builds the event page]] (decided 2026-12-22): no page builder, themes or share kit; the share link and the preview stay; the organizer may link their own landing page.
- Registration stays in the app only: the web page hands off to the app to register; web registration comes later ([[D-72 The app builds the event page]], answered 2026-12-22).
- [[ND-77 Sub-events in the first release]] → [[D-77 Sub-events come later]] (decided 2026-12-22): replaced the same day by D-79.
- [[ND-79 Revisit sub-events in the first release]] → [[D-79 Sub-events in the first release]] (decided 2026-12-22): the page shows the sub-events with the agenda ([[F-63 Sub-events]]).

## Related

- [[F-22 Events Before]] — the app's event page that this shapes.
- [[F-46 Event Setup & Publishing]] — the event's details and its preview.
- [[F-52 Event Settings & Templates]] — visibility decides who can open the page.
- [[F-57 Sponsors]] — later: sponsors shown on the page.
- [[F-54 Promotion]] — later: tracking links point to this page.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research
- 2026-12-22 · business side rewritten to match D-72 on Omar Fostok's word: the app builds the page; no page builder, themes or share kit; the share link, the preview and an optional link to the organizer's landing page
- 2026-12-22 · on Omar Fostok's word: registration stays in the app, web registration later (D-72); a linked speaker shows their own profile, the talk title stays (D-70) · `/owner`
