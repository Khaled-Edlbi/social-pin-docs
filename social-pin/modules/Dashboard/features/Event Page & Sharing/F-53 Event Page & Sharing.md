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

**Backend:** not started · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[Event Page & Sharing Story|Story]] · [[Event Page & Sharing Frontend Requirements|Frontend Requirements]] · [[Event Page & Sharing Backend Delivery|Backend Delivery]] · [[Event Page & Sharing Backend Integration|Backend Integration]] · [[Event Page & Sharing Frontend Delivery|Frontend Delivery]] · [[Event Page & Sharing QA Backend|QA Backend]] · [[Event Page & Sharing QA Frontend|QA Frontend]]

The organizer shapes the page people see for the event and gets a link to share it. The app already shows an event page, with its agenda and speakers ([[F-22 Events Before]]), and the organizer can only preview it today ([[F-46 Event Setup & Publishing]]). Here the organizer chooses which sections show and in what order (about, agenda, speakers, sponsors, venue map, FAQ), sets a cover, logo, colours and font from a few presets, and gets a share link that opens the event in the app, or a web version for someone who does not have the app yet. A share kit gives a flyer and a social card that carry the link. An open event with no tickets still needs this page to send people to.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. What the app shows: [[F-22 Events Before]] (s48, s49). The model it comes from: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#modules) research (2026-12-07).

## Product rules

- On in every event: every event has a page.
- The page shows only what the organizer and the speakers chose to share; never who registered.
- A private event's page opens only for invited people, with an optional password; an unlisted one is not on the Events tab.

## Decisions

- [[ND-72 Who builds the event page]] → [[D-72 The app builds the event page]] (decided 2026-12-22): no page builder, themes or share kit; the share link and the preview stay; the organizer may link their own landing page.
- Still open in the research: whether someone without the app can register from the web page, or the page always hands off to the app.

## Related

- [[F-22 Events Before]] — the app's event page that this shapes.
- [[F-46 Event Setup & Publishing]] — the event's details and its preview.
- [[F-52 Event Settings & Templates]] — visibility decides who can open the page.
- [[F-57 Sponsors]] — the sponsors section.
- [[F-54 Promotion]] — tracking links point to this page.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research
