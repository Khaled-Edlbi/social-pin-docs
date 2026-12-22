---
id: FR-53
type: frontend-requirements
module: dashboard
feature: event-page
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-127 Event Page & Sharing Story", "D-72 The app builds the event page", "D-70 Speakers without a Pin get a private invitation", "D-69 One registration form for every event", "F-22 Events Before", "F-49 Exhibitors & Booths", "FR-46 Event Setup & Publishing Frontend Requirements", "FR-47 Tickets & Registration Frontend Requirements", "FR-49 Exhibitors & Booths Frontend Requirements", "FR-52 Event Settings & Templates Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Event Page & Sharing · Frontend Requirements

> ⚠ Affected by [[S-127 Event Page & Sharing Story]] (2026-12-22): S1 a Sub-events part and no vouchers on the page; S3 an optional link to the organizer's own page; S4 the web page is the backend's, read-only, with Open in app. For /frontend

> ⚠ Affected by [[D-72 The app builds the event page]] (2026-12-22): The web page is served by the backend, read-only, with Open in app; an optional organizer link field. For /frontend

> Blocked by default until [[S-127 Event Page & Sharing Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-53 Event Page & Sharing]] · **Status:** Approved 2026-12-22 by Omar Fostok · **Story:** [[S-127 Event Page & Sharing Story]] · **Backend Integration:** [[Event Page & Sharing Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's view of the event page, its links and its preview need, and whether each need is met today. The screen is Organizer · Event page on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); it has no id in [[Screen Index]]. **The app builds the page** from the event's details, agenda, speakers and exhibitors ([[D-72 The app builds the event page]]): there is no page editor, so nothing on this screen is saved except through the screens it links to. The app's event page is [[F-22 Events Before]]'s (s48, s49). Nothing here exists yet, and there is no web page for an event.

## Per screen

### [Organizer · Event page](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventPage): what the page shows (S1)

- Needs: the page's parts in their fixed order (cover, name and date; about; agenda; speakers; exhibitors; sponsors; venue map; location). For each: whether it shows (it has something in it and its module is on) and the figures its line names: sessions and days, speakers, exhibitor companies, sponsors and tiers (later), the hall and its booths, the venue and city. The links to Setup, Agenda, Speakers, Exhibitors and Floor map are the client's.
- One call for the whole summary is preferred to reading each feature's list.
- Source today: not yet ([[S-127 Event Page & Sharing Story|S-127]] S1). The parts come from [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]] and [[FR-49 Exhibitors & Booths Frontend Requirements|FR-49]]; which modules are on from [[FR-52 Event Settings & Templates Frontend Requirements|FR-52]].

### [Organizer · Event page](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventPage): links and visibility (S2, S3)

- Needs: the event's **share link** (opens the event page) and its **link straight to the form in the app** (opens the registration form, [[FR-47 Tickets & Registration Frontend Requirements|FR-47]] S3). Both are stable URLs made by the server, so they keep working when the organizer copies them onto their own page (S3).
- Needs: the event's visibility, read with the settings ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]]), for its line; "Change in Event settings" is a client link.
- There is no field for the organizer's own landing page: nothing is saved on S3.
- Source today: not yet (S2). Today the app opens an event by its id; there is no shareable link that opens the app or a web page.

### [Organizer · Event page](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventPage): preview (S4)

- Needs: the event as the page shows it: cover, name, dates, venue and city, and a sample of each part that shows (about; the first sessions; speakers' names; the first exhibitors; the venue map line; the location). The same data the app's event page reads, from the organizer's side and for a draft too.
- Two views drawn by the client: in the app (phone width, button "Get tickets") and on the web (full width, button "Register in the app").
- **Registration stays in the app only** ([[D-72 The app builds the event page]]): the web page has no form; its button hands off to the app, opening the event in the app, or the app's store page when it is not installed. Web registration comes later: no row asks for it.
- Source today: not yet (S4). The app's event page data exists only for published events, and from the attendee's side ([[F-22 Events Before]]).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The page's parts: shown or not, and the figure of each | — | ❌ | [[S-127 Event Page & Sharing Story\|S-127]] S1, [[D-72 The app builds the event page\|D-72]] |
| The event's share link and its link to the form in the app | — | ❌ | S2, S3 |
| The event as its page shows it, for the organizer, a draft included | — | ❌ | S4 |
| The web page of an event, where "Register in the app" hands over to the app (the event in the app, or the store page); no registration on the web | — | ❌ | S4, D-72; who hosts it is an open question |

## Behaviour expectations

- Read-only screen: nothing is saved here. The summary and the preview are refetched on open and on return to the tab, so a change made on Setup, Agenda, Speakers or Exhibitors shows ("The preview updates as you change…").
- **Copy** writes the link to the clipboard and confirms; it calls nothing.
- A speaker added by hand shows what the organizer wrote until they link their Pin; once linked, their own Social Pin profile, what they share, replaces it and the talk title stays ([[D-70 Speakers without a Pin get a private invitation]]). The server returns them as the page shows them. The page and the preview never show who registered.
- Caching keys: `event:{id}:page`, `event:{id}:links`, `event:{id}:page:preview`.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not the owner or staff of the event's team | to be defined by [[S-127 Event Page & Sharing Story\|S-127]] S1 | Back to the workspace chooser |
| links not available (a private event, a taken-down event) | to be defined by S2 | The links greyed with the reason; the preview still shows |
| clipboard refused | — (browser) | Show the link selected, to copy by hand |
| network or 5xx | — | "This didn't load" · Try again |

## Blocked by

- No decision card. Open on [[S-127 Event Page & Sharing Story|S-127]]: who builds and hosts the web version of the page (the last row). Open on [[F-53 Event Page & Sharing]]: its wording about linking the organizer's own landing page, which the design does not have (flagged to the owner).

## Sign-off

- Approved by: — · on: —
- 2026-12-22 · still 📨 ready: S4 registration stays in the app, the web page hands off (D-72); a linked speaker shows their own profile, the talk title stays (D-70); the D-72 flag cleared
