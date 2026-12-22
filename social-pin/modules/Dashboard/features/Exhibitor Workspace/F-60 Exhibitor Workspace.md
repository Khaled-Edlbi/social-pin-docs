---
id: F-60
type: feature
module: dashboard
feature: exhibitor-workspace
release: mvp
screens: []
owner: "khaled"
depends: ["F-49 Exhibitors & Booths", "F-24 Exhibitor", "F-15 Companies", "F-45 Organizer Account & Team"]
affects: ["F-49 Exhibitors & Booths"]
related: ["F-23 Events During", "F-56 Activities", "F-58 Meeting Settings"]
created: 2026-12-09
updated: 2026-12-22
tags: [feature, module/dashboard, release/mvp]
---

# Exhibitor Workspace

**Backend:** in progress · **Priority:** — · **Release:** MVP · **Deadline:** — · **Module:** [[M-10 Dashboard Module|Dashboard]] (Organizer Workspace)

**Layers:** [[S-131 Exhibitor Workspace Story|Story]] · [[FR-57 Exhibitor Workspace Frontend Requirements|Frontend Requirements]] · [[BD-56 Exhibitor Workspace Backend Delivery|Backend Delivery]] · [[Exhibitor Workspace Backend Integration|Backend Integration]] · [[Exhibitor Workspace Frontend Delivery|Frontend Delivery]] · [[Exhibitor Workspace QA Backend|QA Backend]] · [[Exhibitor Workspace QA Frontend|QA Frontend]]

The web area where an exhibiting company does its heavy setup. A company signs in to the same Dashboard, picks itself in the same workspace chooser ([[F-45 Organizer Account & Team]]) and finds an **Exhibiting** area listing every event where it has a booth, with what is still to do. There it keeps its company profile once (logo, description, contacts, sectors), its product catalogue (one by one or from a spreadsheet), picks which products to show at each event and sends them for review, does the organizer's tasks and file requests, adds its stand team with roles (stand owner, catalogue editor, stand staff), sets its meeting availability, proposes an activity at its booth, sees its package and invoice, and after the event reads its leads, enquiries and own analytics. Quick actions on the day stay in the app ([[F-24 Exhibitor]]).

## Design reference

The [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6): Choose a workspace (exhibitor), Exhibiting, Set up for the event, Booth and vouchers, Profile and catalogue, On the day, Leads and reports; the story is [[S-131 Exhibitor Workspace Story]] (2026-12-22). What the app shows: [[F-24 Exhibitor]] (s63 to s65). The model it comes from: the [Dynamic Event Model](https://claude.ai/artifact/JfTt7pma6voGDGBNiLt8yU#people) research (2026-12-07).

## Product rules

- It is an area of the company's workspace, not a third workspace: a company can organize one event and exhibit at another in the same workspace.
- An exhibitor sees only its own booth, tasks and figures, never the rest of the event's setup.
- A lead is only someone who connected or met ([[D-51 A lead is someone who connected or met]]); everything else is a count.
- Each stand team member gets their own Event Ring and pass ([[D-52 Each stand team member gets their own Event Ring and pass]]).

## Decisions

- None yet. Open in the research: whether an exhibitor's products live at company level and are reused across events, or belong to one event; whether exhibitors may receive the contact details of people who scanned at their booth, with consent.

## Related

- [[F-49 Exhibitors & Booths]] — the organizer's side of the same booths, tasks and catalogue.
- [[F-24 Exhibitor]] — the exhibitor's tools in the app.
- [[F-15 Companies]] — the exhibitor is a company.
- [[F-45 Organizer Account & Team]] — the sign-in and the workspace chooser.
- [[F-23 Events During]] — the catalogue visitors browse.
- [[F-56 Activities]] — activities an exhibitor proposes.
- [[F-58 Meeting Settings]] — the stand team's meeting availability.

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]

## Log

- 2026-12-09 · created on khaled's word, from the Dynamic Event Model research
