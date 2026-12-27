---
id: S-20
type: story
module: identity
feature: widgets
status: approved
scope: feature
screens: [s14, s31, s36, s37, s44]
approvedBy: "Omar Fostok"
approvedAt: 2026-12-27
owner: "Omar Fostok"
related: ["D-03 Links entered once, switched on or off per Ring", "F-36 Gemma AI", "S-64 Meetings Story", "F-26 Meetings", "S-17 Ring Projection Story", "D-56 The main button uses a contact detail on its Ring"]
created: 2026-10-18
updated: 2026-12-27
tags: [story, story/approved, module/identity, layer/business]
---

# Widgets · User Story

**Feature:** [[F-13 Widgets]] · **Status:** Approved 2026-12-27 by Omar Fostok (S8 marked later; S8 added and approved 2026-12-21 by Omar Fostok; first approved 2026-10-25 by khaled) · **Frontend Requirements:** [[FR-13 Widgets Frontend Requirements]] · **API Integration:** not yet (backend not built)

A Ring owner wants a Ring to do more than list facts: show availability for a meeting, a way to pay, what they are playing, a testimonial, a map, a gallery. Widgets are blocks on a Ring's projection, ordered and switchable per Ring, and rendered to viewers through the same perspective as everything else. They are built on the library model ND-03 chose for links ([[D-03 Links entered once, switched on or off per Ring]]): a widget is set up once and each Ring switches it on or off. The table exists; the endpoints and the design's full type list do not.

## Persona

A Ring owner on "Add to this Ring" ([[Screen Index#s36|s36]]) choosing widgets for a Ring ([[Screen Index#s37|s37]]), typically a professional or exhibitor Ring; and the viewer who sees the result on the scanned card.

## Stories

### S1 · Add a widget from the sheet ([[Screen Index#s36|s36]])

**As a** Ring owner **I want** "Widget" on the Add sheet **so that** widgets sit next to fields, links and files.

Acceptance criteria:
- [ ] The "Widget" entry on s36 ("Video, map, availability, and more") is shown but disabled, dimmed, with a "Coming soon" label and no chevron. It doesn't open s37 until widget endpoints exist; once they do, it leads to s37.
- [ ] Gemma's "Booking availability" suggestion on s36 (under "GEMMA SUGGESTS FOR {ring}") is a widget, so it is disabled with it: dimmed, with a "Coming soon" label instead of Add. The other suggestion, "A deck or portfolio", stays.
- [ ] Done returns to s14 and refetches the projection, where `widgets[]` already arrives today.

### S2 · Pick widgets ([[Screen Index#s37|s37]])

**As a** Ring owner **I want** to pick from the design's widget list **so that** this Ring gets the blocks that fit its audience.

Acceptance criteria:
- [ ] The picker lists the design's types: Availability, Payment, Now playing, Testimonial, Map, plus the existing Links, Gallery, Video, Files, Calendar, Contact card, Custom.
- [ ] Types the backend does not have yet (Availability, Payment, Now playing, Testimonial) are greyed with "coming soon".
- [ ] "Add 2 widgets" creates the selected widgets on the projection in one go when CRUD exists, then lands on s14; Cancel returns to s36.
- [ ] Each widget's `config` is validated per type on the client before sending, mirroring the server rules once defined.

### S3 · Order and visibility on Ring data ([[Screen Index#s14|s14]])

**As a** Ring owner **I want** to switch widgets on or off for this Ring, and reorder them, like links **so that** the Ring reads the way I want.

Acceptance criteria:
- [ ] Widgets render from `widgets[]` of `GET /rings/:ringId/projection` by `sortOrder`; hidden ones greyed.
- [ ] Editing a widget's content changes it in every Ring that has it on; this Ring only switches it on or off ([[D-03 Links entered once, switched on or off per Ring]]).
- [ ] Reorder and on / off are disabled until CRUD exists; today the list is read-only.

### S4 · A viewer sees the widgets ([[Screen Index#s44|s44]], [[Screen Index#s31|s31]])

**As a** viewer **I want** widgets on the person's card **so that** I can book, pay or listen from the same place.

Acceptance criteria:
- [ ] Visible widgets arrive in `widgets[]` of the view, hidden ones never; the client renders each type with a fallback for unknown types.
- [ ] Viewer rendering through `toView` is not written; until it is, the client renders what the field carries and tolerates an empty array.
- [ ] Availability widgets link into the meeting flow ([[F-26 Meetings]]) when it exists.

### S5 · Today's read-only widgets (journey, no prototype screen)

**As a** developer **I want** to know what `widgets[]` holds today **so that** I build the renderer once.

Acceptance criteria:
- [ ] `WIDGET_TYPE` today: `LINKS`, `GALLERY`, `VIDEO`, `FILES`, `CALENDAR`, `CONTACT_CARD`, `MAP`, `CUSTOM`; rows have `sortOrder` and `isVisible`.
- [ ] No row can be created from the app; the array is empty for every Ring created through the API.

### S6 · Extend WIDGET_TYPE to the design's list

*From T-017 (status then: To do), merged 2026-10-27.*

Add AVAILABILITY, PAYMENT, NOW_PLAYING, TESTIMONIAL. New migration; never edit an applied one.

Screens: [[Screen Index#s37|s37]] Widgets


### S7 · Widget CRUD on the projection

*From T-018 (status then: Needs a decision), merged 2026-10-27.*

`…/projection/widgets` with `type`, `config` (validated per type), `sortOrder`, `isVisible`. Viewer rendering in `toView`. Built on the library model ND-03 chose (one library, on/off per Ring: [[D-03 Links entered once, switched on or off per Ring]]), not on the per-Ring copies.

Screens: [[Screen Index#s36|s36]] Add to this Ring · [[Screen Index#s37|s37]] Widgets

### S8 · Availability widget ([[Screen Index#s37|s37]], [[Screen Index#s14|s14]], [[Screen Index#s44|s44]]) · later

> **Later**, not the MVP (decided by Omar Fostok, 2026-12-27): booking a meeting from a Ring's Availability widget, outside events, comes later; meetings in the MVP are booked at events only ([[S-64 Meetings Story|Meetings · S8]]). The criteria are kept for when it comes.

*Added 2026-12-21 (app-ready plan item 16). Where the slots come from and what a booking makes: decided by Omar Fostok, 2026-12-21 (the Meetings slots; a meeting request, not a booked meeting). New scope. It defines the Availability `config` that S7 asked for.*

**As a** Ring owner **I want** a widget that shows when I'm free and lets the people who see this Ring ask for one of those times **so that** "Book a meeting" works inside Social Pin, without an outside booking link; **and as** a viewer **I want** to pick a free time and send a request **so that** we agree on a time without a message thread.

Acceptance criteria:
- [ ] **One availability, the Meetings one:** the widget shows the owner's availability from Meetings ([[S-64 Meetings Story|Meetings · S8]]), the same times an event visitor picks from, **extended to times outside any event**. There is no second calendar: a time booked through an event is no longer free on the widget, and the other way round. The existing guard stops two requests confirming the same time.
- [ ] **What the widget holds** (its `config`, S7): the **meeting length** (15, 30, 45 or 60 minutes; 30 to start) and **how far ahead** it shows (7, 14 or 30 days; 14 to start). Nothing else: the times themselves live in Meetings.
- [ ] **The owner sets it up** from the widget (s37, then its row on s14): the length, how far ahead, and **Your available times**, which edits the Meetings availability (the same times everywhere). With no available time set, the widget says so to the owner and shows nothing to viewers.
- [ ] Like every widget, it is entered once and switched on or off per Ring ([[D-03 Links entered once, switched on or off per Ring|D-03]]); its row on s14 follows S3.
- [ ] **The viewer** (s44, and View As s31) sees "**Book a meeting**" with the next free times of that length, day by day, within the days it shows, in the viewer's time zone; times already requested and confirmed are not shown. Only someone who can see the Ring sees the widget (S4), and a hidden widget is never sent.
- [ ] **Picking a time sends a meeting request**, never a booked meeting: the request carries the time, and an optional title and note, as [[S-64 Meetings Story|Meetings · S1]] does; "Send request · {time}" names it. The owner **confirms it or offers other times** ([[S-64 Meetings Story|Meetings · S4]]) or declines ([[S-64 Meetings Story|Meetings · S5]]); nothing is held until the owner says yes. A time taken between loading and sending fails cleanly and the list refreshes.
- [ ] The request and the meeting are Meetings' from then on: My meetings, the temporary meeting Ring and the detail ([[S-64 Meetings Story|Meetings · S10, S11]]).
- [ ] **The Ring's main button** may point at this widget: "Book a meeting" then opens it ([[S-17 Ring Projection Story|Ring Projection · S12]], [[D-56 The main button uses a contact detail on its Ring|D-56]]); until the widget exists, "Book a meeting" points at a booking link.
- [ ] **Not available yet:** the `AVAILABILITY` type (S6), widget create, edit and remove (S7), availability outside an event, the free times for a viewer, and a meeting request made from a Ring rather than from an event ([[S-64 Meetings Story|Meetings · S9]]). The backend names the routes. **For the designer:** the widget on the card, its set-up sheet and the "Your available times" editor are not drawn.

## States and motion the design asks for

- State: picker with selectable and "coming soon" types, selected count on the primary button, widget rows on Ring data (greyed when hidden), empty ("No widgets yet").
- Motion: added widgets take their place in the Ring data list as part of the Ring re-compose; the widget sheet rises from s36. Reduced motion: fade.

## Rules the backend already enforces

- `RingWidget` exists with `WIDGET_TYPE` (8 values); the projection selects and returns `widgets[]` for the owner and the viewer, so the shape is stable.
- There are no widget endpoints; nothing can be created, edited, reordered, hidden or deleted.
- Viewer rendering must go through `RingProfileService.toView` and the access engine, like every other row; hidden widgets must be excluded by the query.

## Open questions

- Decided: [[D-03 Links entered once, switched on or off per Ring]]; widgets are built on the library from the start ([[S-20 Widgets Story|Widgets · S7]], which still waits on [[S-20 Widgets Story|Widgets · S6]]).
- Whether the order of widgets is shared or per Ring, as for links (D-03, *Still open*).
- Per-type `config` schemas (what an Availability or Payment widget carries) are not defined; [[S-20 Widgets Story|Widgets · S7]] must specify them before the picker can validate. **Availability's is defined by S8** (2026-12-21): the meeting length and how far ahead; Payment, Now playing and Testimonial are still open.

## Log

- 2026-11-12 · `tickets/pm/M-01-identity/F-13-widgets/S-20-app-778d9b4` · S1: the Widget entry on s36 and Gemma's "Booking availability" suggestion are shown disabled with "Coming soon"; the Widget entry doesn't open s37 yet. Decided by Omar Fostok 2026-11-11, app 778d9b4
- 2026-11-12 · flagged [[FR-13 Widgets Frontend Requirements]]: the same
- 2026-12-21 · `tickets/pm/M-01-identity/F-13-widgets/S-20-availability-widget` · **S8 Availability widget** added (app-ready plan item 16): the slots are the owner's Meetings availability, extended outside events (one calendar); the widget holds the meeting length and how far ahead; picking a time sends a Meetings request the owner confirms or answers with other times; the main button may point at it. Both choices decided by Omar Fostok, 2026-12-21. Defines the Availability `config` S7 asked for. New scope, waiting on product approval
- 2026-12-21 · flagged [[FR-13 Widgets Frontend Requirements]]: S8 Availability widget written: the slots are the owner's Meetings availability (also outside events), config holds the meeting length (15/30/45/60) and how far ahead (7/14/30 days), a picked time sends a Meetings request the owner confirms; the main button may point at it. FR-13 can leave draft once you add it; new scope, waiting on product approval
- 2026-12-27 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-mvp` · S8 marked later, decided by Omar Fostok, 2026-12-27: booking a meeting from a Ring's Availability widget, outside events, is not in the MVP; the criteria kept. Approved by Omar Fostok on his word · `/pm`
- 2026-12-27 · flagged [[FR-13 Widgets Frontend Requirements]]: S8 Availability widget marked later (decided by Omar Fostok 2026-12-27): booking a meeting from a Ring's Availability widget, outside events, is not in the MVP
