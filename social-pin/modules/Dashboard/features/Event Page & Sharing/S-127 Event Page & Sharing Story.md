---
id: S-127
type: story
module: dashboard
feature: event-page
status: approved
scope: feature
screens: []
approvedBy: "Omar Fostok"
approvedAt: 2026-12-22
owner: "Omar Fostok"
depends: []
affects: ["F-22 Events Before"]
related: ["D-72 The app builds the event page", "D-70 Speakers without a Pin get a private invitation", "D-69 One registration form for every event", "S-120 Event Setup & Publishing Story", "S-126 Event Settings & Templates Story", "F-49 Exhibitors & Booths", "F-57 Sponsors", "D-79 Sub-events in the first release", "S-130 Sub-events Story", "D-74 Exhibitors publish vouchers, staff scan them", "D-67 One standard event, templates later"]
pending: []
created: 2026-12-22
updated: 2026-12-22
tags: [story, story/approved, module/dashboard, layer/business]
---

# Event Page & Sharing · User Story

**Feature:** [[F-53 Event Page & Sharing]] · **Status:** Approved 2026-12-22 by Omar Fostok (written 2026-12-22 from the Dashboard design; S1–S4 brought to the owner's answers and sub-events 2026-12-22) · **Frontend Requirements:** [[FR-53 Event Page & Sharing Frontend Requirements]] · **Backend Integration:** [[Event Page & Sharing Backend Integration]] · **Verified by:** [[Event Page & Sharing QA Backend]], [[Event Page & Sharing QA Frontend]]

Every event has a page, and **the app builds it** from what the organizer has already filled in: the details, the agenda, the speakers and the exhibitors ([[D-72 The app builds the event page]]). There is nothing to lay out: no page builder, no themes, no share kit. The organizer sees what the page shows and where each part comes from, copies its links, and previews it as people will see it in the app and on the web. Registration always happens in the Social Pin app. An organizer who wants their own design builds their page elsewhere and puts one of these links on its button, and may add a link back to it. The web version is a read-only page the backend serves, with **Open in app**. The screen is Organizer · Event page on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer) (sample data: TechSummit '26). The app's event page itself is [[F-22 Events Before]]'s (s48, s49). No route returns an event page for the organizer yet, and there is no web page for an event.

**In the MVP:** S1 to S4. Sponsors on the page come with [[F-57 Sponsors]], later.

## Persona

The **owner** or a **staff** member of an organizer's events team. They are about to announce the event and want to check what people will see and get a link to share, or to put on their company's own website.

## Stories

### S1 · What the page shows ([Organizer · Event page](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventPage))

**As an** organizer **I want** to see what the page shows and where each part comes from **so that** I know where to fix something without a page editor.

Acceptance criteria:
- [ ] "Event page" · "What people see for {event}, in the app and through its share link. The app builds the page from what you already filled in, so there is nothing to lay out." · **Preview in the app**. Event page is always on ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S4]]).
- [ ] **What the page shows** · "Always in this order. A part shows only when it has something in it and its module is on." One row per part, with where it comes from and a link to that screen:
  - **Cover, name and date**: "From Setup" · Setup → ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S3]]).
  - **About**: "The description from Setup" · Setup →.
  - **Agenda**: "{n} sessions over {n} days" · Agenda → ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S4]]).
  - **Sub-events**: "{n} sub-events", each with its time, place and places left, or **Full** · Sub-events → ([[S-130 Sub-events Story|Sub-events · S5]], [[D-79 Sub-events in the first release]]).
  - **Speakers**: "{n} speakers" · Speakers → ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S5]]).
  - **Exhibitors**: "{n} companies, with the product catalogue" · Exhibitors → ([[F-49 Exhibitors & Booths]]).
  - **Sponsors**: "{n} sponsors in {n} tiers" · Sponsors → (later, [[F-57 Sponsors]]).
  - **Venue map**: "{hall} and its booths" · Floor map →.
  - **Location**: "{venue}, {city}" · Setup →; "directions open in your maps app".
- [ ] The order is fixed; the organizer cannot reorder, hide or restyle a part except by emptying it or switching its module off.
- [ ] A speaker added by hand shows what the organizer wrote until they link their Pin. Once linked, **their own Social Pin profile, what they choose to share, replaces what the organizer typed**; the **talk title stays** as the organizer set it ([[D-70 Speakers without a Pin get a private invitation]]).
- [ ] The page never shows who registered.
- [ ] Exhibitors' **vouchers are never on the page**: only people registered for the event see them, in the app ([[D-74 Exhibitors publish vouchers, staff scan them]], [[S-132 Vouchers Story|Vouchers · S5]]).
- [ ] Not available yet: no route returns the page's parts and their counts.

### S2 · Share link and link to the form ([Organizer · Event page](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventPage))

**As an** organizer **I want** a link to the event and a link straight to its registration form **so that** I can share the event anywhere and people register in a tap.

Acceptance criteria:
- [ ] **Link and visibility** · "Anyone opening the link sees this page. Registration happens in the Social Pin app: someone without an account creates one first, then fills in the form."
- [ ] **Share link** · **Copy**: opens the event page.
- [ ] **Straight to the form in the app** · **Copy**: opens the registration form in the app ([[S-121 Tickets & Registration Story|Tickets & Registration · S3]], [[D-69 One registration form for every event]]).
- [ ] The event's visibility with its line (for example **Public in the app** · "Listed on the Events tab and reachable by link.") · **Change in Event settings →** ([[S-126 Event Settings & Templates Story|Event Settings & Templates · S1]]).
- [ ] An unlisted event's links keep working for anyone who has them. A **private** event is reached **only through its link**, with no password ([[D-67 One standard event, templates later]], [[S-126 Event Settings & Templates Story|Event Settings & Templates · S1]]).
- [ ] Not available yet: no share link or form link exists for an event.

### S3 · Your own landing page ([Organizer · Event page](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventPage))

**As an** organizer with my own website **I want** to send people from my page to the event **so that** I keep my design and they still register in the app.

Acceptance criteria:
- [ ] **Your own landing page** · "Want a page with your own design? Build it wherever you like and put one of the links above on its button. People land on this event and register in the app."
- [ ] **Link to your own page**, optional: a web address the organizer may add; the event page shows it as a link ("More on {domain}") in the app and on the web. Left empty, nothing shows ([[D-72 The app builds the event page]], answered 2026-12-22).
- [ ] Not available yet.

### S4 · Preview ([Organizer · Event page](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventPage))

**As an** organizer **I want** to preview the page in the app and on the web **so that** I see exactly what people see before I share it.

Acceptance criteria:
- [ ] **Preview**, with two views: **In the app** (phone width) and **On the web** (full width).
- [ ] It shows the cover, name, "{dates} · {venue}, {city}", the button, and a sample of each part that has something in it (S1).
- [ ] The button reads **Get tickets** in the app and **Open in app** on the web: **registration stays in the app only**, and the web page hands off to the app (it opens the event in the app, or the app's store page when it is not installed). **Web registration comes later** ([[D-72 The app builds the event page]]).
- [ ] **The web page is served by the backend**: a **read-only** page of the event, built from the same parts as in the app (S1), at the share link, with **Open in app** (D-72, answered 2026-12-22). In place of the design's "Register in the app".
- [ ] "The preview updates as you change Setup, Agenda, Speakers and Exhibitors."
- [ ] **Preview in the app** at the top opens the same preview ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing · S6]]).
- [ ] Not available yet: there is no web page for an event.

## States and motion the design asks for

- State: a part with nothing in it, or whose module is off, is left off the page and the preview (S1).
- State: the two preview views (S4).
- State: **Copy** confirms the link was copied.
- State: loading and couldn't-load as on every Organizer Workspace screen ([[S-120 Event Setup & Publishing Story|Event Setup & Publishing]], states).
- Motion: none asked for.

## Rules the backend already enforces

None yet: no backend work exists for this feature. The rules it must enforce are on [[F-53 Event Page & Sharing]]: the page is built by the app, the same layout for every event; it shows only what the organizer and the speakers chose to share; visibility decides who can open it.

## Open questions

- Answered 2026-12-22 by Omar Fostok on [[D-72 The app builds the event page]]: the backend serves a read-only web page with Open in app (S4); the organizer may add an optional link to their own page (S3), as [[F-53 Event Page & Sharing]] says. A private event has no password: it is reached by its link only ([[D-67 One standard event, templates later]], S2).
- Private and Unlisted now both mean "by link only" (S2, [[S-126 Event Settings & Templates Story|Event Settings & Templates · S1]]): whether Private differs in any way, for example by being left out of the app's search as well, is for the owner.

## Log

- 2026-12-22 · `tickets/pm/M-10-dashboard/F-53-event-page/S-127-written` · written on Omar Fostok's word from Organizer · Event page of the Social Pin Dashboard design, to D-72: S1 what the page shows, S2 share link and link to the form, S3 your own landing page, S4 preview · `/pm`
- 2026-12-22 · flagged [[F-53 Event Page & Sharing]]: the design has no field for the organizer's own landing page: the organizer puts our share link or form link on their own page (S-127 S3); 'the organizer may link their own landing page' and the Design reference line (screens now exist) are for /owner to align
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-53-event-page/S-127-dec-22-answers` · the status line reads approved (approved 2026-12-22 by Omar Fostok) · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-53-event-page/S-127-open-answers` · S1: a linked speaker shows their own profile, the talk title stays (D-70); S4: registration stays in the app only, the web page hands off to the app, web registration later (D-72); the D-70 and D-72 flags cleared. The story stays approved: the change records the owner's decisions · `/pm`
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · the owner's answers folded in: S4 the backend serves a read-only web page with Open in app; S3 an optional link to the organizer's own page (D-72); S2 a private event by link only, no password (D-67); S1 the Sub-events part (D-79) and no vouchers on the page (D-74); how Private differs from Unlisted asked of the owner; the D-72 and D-79 flags cleared. The story stays approved: the change records the owner's decision · `/pm`
- 2026-12-22 · flagged [[FR-53 Event Page & Sharing Frontend Requirements]]: S1 a Sub-events part and no vouchers on the page; S3 an optional link to the organizer's own page; S4 the web page is the backend's, read-only, with Open in app. For /frontend
