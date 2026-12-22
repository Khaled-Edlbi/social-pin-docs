---
id: F-57
type: feature
module: dashboard
feature: sponsors
release: later
screens: []
owner: "khaled"
depends: ["F-46 Event Setup & Publishing"]
affects: ["F-53 Event Page & Sharing"]
related: ["F-49 Exhibitors & Booths", "F-15 Companies", "F-58 Meeting Settings"]
created: 2026-12-09
updated: 2026-12-22
tags: [feature, module/dashboard, release/later]
---

# Sponsors

**Backend:** not started · **Priority:** — · **Release:** Later · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[Sponsors Story|Story]] · [[Sponsors Frontend Requirements|Frontend Requirements]] · [[Sponsors Backend Delivery|Backend Delivery]] · [[Sponsors Backend Integration|Backend Integration]] · [[Sponsors Frontend Delivery|Frontend Delivery]] · [[Sponsors QA Backend|QA Backend]] · [[Sponsors QA Frontend|QA Frontend]]

Companies that pay for visibility without needing a booth. The organizer defines tiers (Gold, Silver …) with a price and what each includes, and places sponsor logos by tier on the event page, in the app and on the agenda. A sponsor gets the same kind of scoped view as an exhibitor, with only its own tasks. Today the Dashboard has no sponsors.

## Design reference

No prototype screens exist for the Dashboard (decided by Omar Fostok 2026-11-30); the screens are still to be designed. The model it comes from: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#modules) research (2026-12-07).

## Product rules

- On when the event has sponsors; works with or without exhibitors.
- A sponsor is a Social Pin company ([[F-15 Companies]]).
- A tier's payment goes through the same checkout as tickets, simulated until Stripe is connected ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]).

## Decisions

- None yet.

## Related

- [[F-53 Event Page & Sharing]] — the sponsors section of the page.
- [[F-49 Exhibitors & Booths]] — home banners and a company that both sponsors and exhibits.
- [[F-15 Companies]] — sponsors are companies.
- [[F-58 Meeting Settings]] — a tier can include meeting capacity.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research
