---
id: FR-52
type: frontend-requirements
module: dashboard
feature: event-settings
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-28
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-126 Event Settings & Templates Story", "D-77 Sub-events come later", "D-67 One standard event, templates later", "D-68 An event may have no end date", "D-55 One level of events only", "D-69 One registration form for every event", "D-73 One downloadable event badge per registration", "D-74 Exhibitors publish vouchers, staff scan them", "D-71 Event messages go by email only", "FR-46 Event Setup & Publishing Frontend Requirements", "FR-47 Tickets & Registration Frontend Requirements", "FR-48 Attendees Frontend Requirements", "FR-50 Check-in Frontend Requirements", "FR-51 Event Analytics & Reports Frontend Requirements", "FR-54 Messages Frontend Requirements", "Frontend Contract", "FR-59 Meeting Settings Frontend Requirements", "FR-26 Meetings Frontend Requirements", "S-133 Meeting Settings Story", "S-124 Check-in Story"]
pending: []
created: 2026-12-22
updated: 2026-12-30
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Event Settings & Templates · Frontend Requirements

> Blocked by default until [[S-126 Event Settings & Templates Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-52 Event Settings & Templates]] · **Status:** Approved 2026-12-28 by khaled after the backend's review; 📨 ready 2026-12-27, brought to the approved S-126 of 2026-12-27 (Meetings and Exit scan modules, the headcount when Entry is None); before that, 2026-12-22, to the approved S-126, D-67 and D-79 (Online, Hybrid and Self check-in hidden, Private by link only, Free RSVP confirms the people waiting, Entry · None keeps the scanners, Sub-events a switch, Vouchers off; approved 2026-12-22 by Omar Fostok) · **Story:** [[S-126 Event Settings & Templates Story]] · **Backend Integration:** [[BI-35 Event Settings & Templates Backend Integration]]

Written by the **frontend** team, read by the backend: what the event's five settings and its modules need, and whether each need is met today. The screens are Organizer · Event settings and Organizer · Modules on the Organizer Workspace page of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer). They have no ids in [[Screen Index]], so each section links its artboard. Every event starts as the one standard event ([[D-67 One standard event, templates later]]). What is set here decides which screens every other Dashboard feature shows, so the event's settings and modules are read by every organizer screen. Nothing here exists yet: an event has no settings and no modules today.

S1 to S6 are asked for. S7 (templates) and S8 (copy, repeat and reuse) are **later**: this list asks nothing for them.

## Per screen

### [Organizer · Event settings](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSettings): the five settings (S1)

- Needs: the event's saved answer to each setting:
  - **access**: open, free RSVP, paid tickets, approval required, invite-only;
  - **format**: in person, online, hybrid;
  - **visibility**: public in the app, unlisted link, private;
  - **schedule**: one day, several days, open with no end date;
  - **entry control**: none, guest-list tick-off, QR scan, self check-in.
- The labels and one-line descriptions are drawn by the client from its own copy; the server sends the ids. **A new event starts as free RSVP, in person, public in the app, one day, QR scan** ([[D-67 One standard event, templates later]]): the server sets these when the event is created, and the organizer changes any of them through S2.
- Schedule "open, no end date" is the same field as the No end date switch on Setup ([[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]], S3): one value, saved from either screen ([[D-68 An event may have no end date]]).
- **Hidden in the first release**: Format **Online** and **Hybrid**, and Entry control **Self check-in** ([[D-67 One standard event, templates later]]): the client does not show them, and the server refuses them. Only In person is offered for format.
- **Private** means by link only, with **no password**: there is no password field ([[D-67 One standard event, templates later]]). How Private differs from Unlisted is open on [[S-127 Event Page & Sharing Story|S-127]]; the client sends the id either way.
- **Entry control None keeps Check-in, as the open-event headcount** (decided by Omar Fostok 2026-12-27; [[FR-50 Check-in Frontend Requirements|FR-50]] S8): Check-in and badges stays on with Entry · None, and the client shows it as the counter.
- With **QR scan**, the organizer may switch on the **Exit scan** module (S4); it needs QR scan.
- Source today: not yet ([[S-126 Event Settings & Templates Story|S-126]] S1).

### [Organizer · Event settings](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgEventSettings): what a change does, and saving (S2, S3)

- Needs, before saving: for a set of changed answers, **what they would do**, computed by the server so the screen and the save agree. Each effect has its setting and answer, a tone (warning when it removes something, information otherwise) and the counts it names: the registrations and orders that would be archived, the door scanners who keep their role with no passes to scan at this event (Entry · None: the role stays, [[D-75 Three team roles across all company events]]; Check-in becomes the headcount, it does not leave the sidebar), whether **Exit scan** switches off with the change (Entry · None or Tick-off while Exit scan is on), **Meetings** switching off (Access · Open while Meetings is on), the people registered who would get a notice, and the people waiting who would be confirmed and emailed (Access · Free RSVP from Approval required or a waitlist). The client draws the sentence for each effect from its copy, filled with those counts.
- Needs, on a published event: the number registered, for the banner; whether a change tightens access or entry control, so the **Notice** effect shows.
- **Save changes** sends the new answers. The server switches the modules that follow a setting, archives their data, and sends the change notice by email when access or entry control is tightened ([[FR-54 Messages Frontend Requirements|FR-54]], [[D-71 Event messages go by email only]]). When access moves to **Free RSVP**, the server confirms everyone waiting (for approval or on the waitlist) and emails them that their place is confirmed ([[FR-48 Attendees Frontend Requirements|FR-48]] S8). It returns the saved answers and the modules as they now are. **Discard** is client-only.
- Source today: not yet (S2, S3).

### [Organizer · Modules](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgModules): the list and the sidebar (S4)

- Needs: the event's modules, each with its id, group, kind (always on, follows a setting, a switch), on or off, the setting it follows (access or entry control), the module it needs and whether that one is off, and whether it is offered yet (a module whose feature is later is not).
- The modules: details, event page, analytics and report (always on); registration form, tickets and orders, guest list and invites (follow access); check-in and badges (follows entry control, and stays on with Entry · None as the headcount); messages, agenda, **sub-events** ([[D-79 Sub-events in the first release]], [[FR-56 Sub-events Frontend Requirements|FR-56]]), speakers, exhibitors and booths, products, vouchers, **meetings** ([[FR-59 Meeting Settings Frontend Requirements|FR-59]]), **exit scan** ([[FR-50 Check-in Frontend Requirements|FR-50]] S13) (switches, in the MVP; meetings and exit scan since 2026-12-27, decided by Omar Fostok); promotion, sponsors, feedback and certificates (later, not offered).
- **The needs** the server sends: speakers needs agenda; products and vouchers need exhibitors and booths; **meetings needs exhibitors and booths and registration** (access is not open); **exit scan needs entry control set to QR scan**.
- **A new event starts with** details, event page, analytics, registration form, tickets and messages **on**; agenda, speakers, exhibitors and booths, products, vouchers, **meetings** and **exit scan** start off ([[D-67 One standard event, templates later]]; meetings off by default, decided by Omar Fostok 2026-12-27). The server sets this when the event is created; the client draws what it returns.
- The same list drives **the sidebar for this event** on every organizer screen, and the publish checklist ([[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]], S6): one read per event, cached.
- Source today: not yet (S4).

### [Organizer · Modules](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgModules): switching off and on (S5)

- Needs: switch a module on or off. Before switching off, **what it holds** (for example "It holds 4 sessions", "18 exhibitors, 24 booths and their catalogue items") and **the modules that switch off with it** (those that need it and are on), for the confirm. Switching off archives its data and the dependants' data; switching on brings it back. A module that holds nothing switches off without the confirm.
- A module that follows a setting is refused here: it changes only through S1.
- Switching off **exhibitors and booths** takes products, vouchers and **meetings** with it; the confirm names each, and what meetings hold ("{n} meetings", archived).
- Switching **Vouchers** off hides every voucher from the app and the stands at once; their saved and used counts stay in the reports ([[D-74 Exhibitors publish vouchers, staff scan them]], [[FR-58 Vouchers Frontend Requirements|FR-58]] S4). The confirm says so.
- Source today: not yet (S5).

### [Organizer · Modules](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgModules): a module's panel (S6)

- Needs: for the selected module, its **options**, each with an id, on or off, and whether it is offered yet; switch an option on or off. The description, "switched on when" and "needs" texts are the client's copy.
- Options offered in the MVP: the **Badge** option of check-in and badges ([[D-73 One downloadable event badge per registration]], [[FR-50 Check-in Frontend Requirements|FR-50]] S10), walk-in registration (FR-50 S7), the waitlist (guest list and invites, [[FR-48 Attendees Frontend Requirements|FR-48]] S9). Not offered: session sign-up, networking breaks, add-ons, donation, timed entry, group discount, unlock codes, cancel or transfer, session check-in, referrals and the partner options of later features.
- Source today: not yet (S6).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The event's five settings (Online, Hybrid and Self check-in refused in the first release; no private password) | `GET /organizer/events/:eventId/settings` | ✅ | [[S-126 Event Settings & Templates Story\|S-126]] S1, [[D-67 One standard event, templates later\|D-67]] |
| What a set of changed answers would do: effects, tone, counts | `POST /organizer/events/:eventId/settings/effects` | ✅ | S2 |
| Save the settings: modules switched and archived, the notice sent, the people waiting confirmed and emailed on Free RSVP; returns settings and modules | `PATCH /organizer/events/:eventId/settings` | 🟡 saved, and the modules follow; no notice is sent and nobody waiting is confirmed or emailed | S2, S3, D-67 |
| The registered count and whether a change tightens access or entry (in the effects) | `POST /organizer/events/:eventId/settings/effects` | ✅ | S3 |
| The event's modules: kind, on or off, follows, needs, offered; meetings and exit scan among the switches, off on a new event | `GET /organizer/events/:eventId/modules` | 🟡 no exit scan yet | S4 |
| Check-in kept with Entry · None (the headcount) | — | ❌ | S1, S2 ([[FR-50 Check-in Frontend Requirements\|FR-50]] S8) |
| What a module holds, and its dependants that are on | `GET /organizer/events/:eventId/modules/:module` | ✅ | S5 |
| Switch a module on or off (archive, restore) | `PATCH /organizer/events/:eventId/modules/:module` | ✅ | S5 |
| A module's options; switch an option | `PATCH /organizer/events/:eventId/modules/:module/options/:option` | 🟡 Badge only | S6 |

## Behaviour expectations

- The event's settings and modules are read once per event and cached; every organizer screen and the sidebar read them from the cache. After a save or a switch, the cache is replaced with what the server returns and the sidebar redraws.
- The effects list is asked each time the picked answers change (debounced); the client never works out an effect on its own.
- Save: one request in flight; on success the screen shows "Nothing changed yet" with the new saved answers.
- Archiving is never shown as deleting; the client says "archived" wherever data goes away.
- A screen whose module is switched off while it is open goes back to Setup.
- Caching keys: `event:{id}:settings`, `event:{id}:settings:effects:{answers}`, `event:{id}:modules`, `event:{id}:module:{moduleId}`.
- Ordering: settings in the fixed order of S1; modules by group, in the design's order.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 not the owner or staff of the event's team | to be defined by [[S-126 Event Settings & Templates Story\|S-126]] S1 | Back to the workspace chooser; a door scanner never reaches these screens |
| 400 an answer that is not offered | to be defined by S1 | Refetch the settings |
| 409 the event changed since the effects were read (new registrations) | to be defined by S2 | Refetch the effects and ask again |
| 409 switch on a module whose need is off; switch a module that follows a setting | to be defined by S4, S5 | Refetch the modules; show "Needs {module}, which is off" or "Change it in Event settings" |
| 409 change to an ended, closed or taken-down event | to be defined by S1 | Refetch, show it read-only |
| network or 5xx | — | "This didn't load" · Try again; nothing is saved on a failed call |

## Blocked by

- No decision card. Answered on [[D-67 One standard event, templates later]]: Online, Hybrid and Self check-in hidden; Free RSVP confirms and emails the people waiting; no private password. Open on [[S-127 Event Page & Sharing Story|S-127]]: how Private differs from Unlisted (no row changes here).
- Every Dashboard feature reads these settings and modules: [[FR-46 Event Setup & Publishing Frontend Requirements|FR-46]], [[FR-47 Tickets & Registration Frontend Requirements|FR-47]], [[FR-48 Attendees Frontend Requirements|FR-48]], [[FR-50 Check-in Frontend Requirements|FR-50]], [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]], [[FR-54 Messages Frontend Requirements|FR-54]].

## Sign-off

- Approved by: — · on: —
- 2026-12-22 · still 📨 ready: S4's starting modules (D-67); Sub-events moved to later, not offered (D-77); the D-67 and D-77 flags cleared
- 2026-12-22 · still 📨 ready: S1's starting answers, free RSVP, in person, public in the app, one day, QR scan (D-67); that open question removed; the D-67 flag cleared
- 2026-12-22 · set 📨 ready again by the frontend, to the approved S-126, D-67 and D-79: Online, Hybrid and Self check-in hidden; Private by link only, no password; Free RSVP confirms and emails the people waiting; Entry · None keeps the door scanners' role; Sub-events a switch again; Vouchers off hides them, counts stay; the open questions answered; the S-126, D-67 and D-79 flags cleared; waiting on the backend's review
- 2026-12-22 · approved by khaled after the backend's review against S-126 · the starting modules wait on an answer: a new event starts as Free RSVP with Tickets on (S1, S4), while Free RSVP switches Tickets off (S2); flagged on S-126 · `/backend`
- 2026-12-27 · set 📨 ready again by the frontend, to the approved S-126 of 2026-12-27 (decided by Omar Fostok): meetings and exit scan switch modules, off on a new event; meetings needs exhibitors and booths and registration; exit scan needs QR scan; Entry · None keeps Check-in as the headcount; the effects name exit scan and meetings switching off; exhibitors and booths takes meetings; exit scan no longer among the options not offered; the S-126 flag cleared; waiting on the backend's review
- 2026-12-28 · approved by khaled after the backend's review against S-126 of 2026-12-27 · Tickets on a new event stays held: S1 starts it as Free RSVP and S4 with Tickets on, while S2 says Free RSVP switches Tickets off (flagged on S-126). Walk-in and the waitlist are offered as options once the features behind them are built · `/backend`
