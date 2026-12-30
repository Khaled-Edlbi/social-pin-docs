---
id: BD-53
type: backend-delivery
module: dashboard
feature: event-settings
status: done
scope: feature
deployedTo: []
screens: []
depends: ["FR-52 Event Settings & Templates Frontend Requirements"]
affects: ["backend-integration"]
related: ["S-126 Event Settings & Templates Story", "FR-52 Event Settings & Templates Frontend Requirements", "D-67 One standard event, templates later", "D-68 An event may have no end date", "D-75 Three team roles across all company events", "D-79 Sub-events in the first release", "BD-46 Event Setup & Publishing Backend Delivery", "BD-47 Tickets & Registration Backend Delivery", "BD-50 Check-in Backend Delivery"]
pending: ["[[S-126 Event Settings & Templates Story]]: S1, S4 whether Tickets is on or off on a new event; built as off until the PM answers", "[[FR-52 Event Settings & Templates Frontend Requirements]]: S4 Meetings offered as a switch that needs exhibitors and booths and registration", "[[FR-52 Event Settings & Templates Frontend Requirements]]: S4 the Exit scan switch, which needs QR scan", "[[FR-52 Event Settings & Templates Frontend Requirements]]: S1, S2 Check-in kept on with Entry None as the headcount", "[[FR-52 Event Settings & Templates Frontend Requirements]]: S4 Messages, Sub-events, Products and Vouchers offered, once their features are on main", "[[FR-52 Event Settings & Templates Frontend Requirements]]: S3 the change notice sent by email", "[[FR-52 Event Settings & Templates Frontend Requirements]]: S2 the people waiting confirmed on Free RSVP, once a waitlist or an approval queue exists", "[[FR-52 Event Settings & Templates Frontend Requirements]]: S6 walk-in registration and the waitlist as options"]
created: 2026-12-22
updated: 2026-12-30
tags: [backend-delivery, backend-delivery/done, module/dashboard, layer/backend]
---

# ✅ Event Settings & Templates · Backend Delivery

> ⚠ Affected by [[QB-30 Event Settings & Templates QA Backend]] (2026-12-30): QA on main dd01990, failing: B15, B24, B29, B30, B34, B35 unmet, all among this note's gaps; no bug. For /backend

**Feature:** [[F-52 Event Settings & Templates]] · **Status:** Done · **Integration guide:** [[BI-35 Event Settings & Templates Backend Integration]] · **Requirements:** [[FR-52 Event Settings & Templates Frontend Requirements]] · **QA:** [[QB-30 Event Settings & Templates QA Backend]]

Written by the **backend** team: what shipped and how it works, as it **is**. One note per feature: a new part of the story adds its rows here. This note describes `main` at `ca2d955`, pushed 2026-12-30. What the story asks and the code does not do is under *Gaps*.

## Endpoints, tables and code

All under `/api/v1/organizer/events/:eventId`, bearer auth, for the owner of the event's company and its events team as staff. Anyone else, a door scanner included, gets 403 `E_EVENT_MANAGE_01`; an unknown event 404 `E_EVENT_01`; a change to an event that is over, closed or taken down 409. How to call each one is [[BI-35 Event Settings & Templates Backend Integration|BI-35]].

| Method · path | What | Story part |
|---|---|---|
| `GET settings` | the five answers, `published`, `registered`, `readOnly` | [[S-126 Event Settings & Templates Story\|S-126]] S1, S3 |
| `POST settings/effects` | what a set of answers would do, with its counts; answers 200 and writes nothing | S2, S3 |
| `PATCH settings` | saves the answers, switches the modules that follow them; returns the settings, the modules and the notice owed | S1–S3 |
| `GET modules` | the eighteen modules in the screen's order. Unpaged | S4 |
| `GET modules/:module` | one module, what it holds, what switches off with it | S5, S6 |
| `PATCH modules/:module` | switches one on or off; returns every module | S4, S5 |
| `PATCH modules/:module/options/:option` | switches one option; returns the module | S6 |

**Error codes of this feature:** `E_EVENT_SETTINGS_01` (400, an answer not offered), `_02` (400, the schedule and the dates disagree), `_03` (409, the event changed since the effects were read); `E_EVENT_MODULE_01` (404, the part is switched off), `_02` (409, what it needs is off), `_03` (409, not a switch), `_04` (400, not offered). Answered by other routes because of these settings: `E_EVENT_REGISTRATION_06` (409, the access takes no registration) and `E_CHECK_IN_05` (409, a scan at an event that ticks names off a list).

**Tables / models:** columns on `events`: `access`, `format`, `visibility`, `entry_control`, `switched_modules`, `module_options`. The schedule is not stored: it is read from the event's dates. Migration `20261223100000_event_settings_modules`, additive only: an existing event that is not an empty draft becomes `PAID_TICKETS`, and Agenda, Speakers and Exhibitors are switched on where the event already has some.

**Code:** `src/modules/event-settings/`; the rules of the modules are `event-module.rules.ts`.

## How it works

- **A new event** starts as Free RSVP, In person, Public, QR scan, with the Badge option on. So Registration form, Guest list and Check-in are on; Tickets, Agenda, Speakers and Exhibitors are off.
- **Access decides three modules.** Open: Registration form, Tickets and Guest list are off. Free RSVP: Tickets is off. Paid tickets, Approval required and Invite-only: all three are on.
- **Entry control decides Check-in:** on, unless it is None.
- **Switches.** Agenda, Speakers (needs Agenda) and Exhibitors (needs nothing). Promotion, Messages, Sub-events, Products, Sponsors, Vouchers, Meetings, and Feedback and certificates are listed as **not offered**: they read off and cannot be switched on.
- **Switching off archives, never deletes.** Only the event's list of switched modules changes; its sessions, speakers, stands, levels and orders stay as they are and come back with the module. A module that needs the one switched off goes with it, keeps its own switch and comes back with it. No order is refunded, and people already registered keep their registration.
- **A module that is off is off everywhere.** Its organizer routes answer 404 `E_EVENT_MODULE_01`, its line leaves the publish checklist, and the app stops showing it.
- **What a change does** is worked out by the same code that saves it. The effects carry a `basis`; a save that sends it back is refused if the event changed in between.
- **Tightening** is moving access down its list (Open, Free RSVP, Paid tickets, Approval required, Invite-only) or making entry control stricter. On a published event with people registered it adds a notice to the effects and says how many are owed it. **The notice is not sent.**
- **Visibility.** Only a Public event is on the app's Events tab. Unlisted and Private behave the same today: any signed-in person who has the event's id can open it.
- **Schedule.** One day, or several days, by the event's dates in its timezone (under 12 hours over midnight is one day). Open is the same value as Setup's *No end date* ([[D-68 An event may have no end date]]).

**What it changed on other features' routes**

| Where | What changed |
|---|---|
| Registering, `POST /events/:id/registrations` | 409 `E_EVENT_REGISTRATION_06` at an Open or Approval required event, and at an Invite-only one without an invitation or a free ticket waiting. `levelId` is required while the event has levels and refused while it has none; a free event without levels is full at its total capacity |
| Ordering and paying | 404 `E_EVENT_MODULE_01` while Tickets is off, or Agenda for a session; 409 `E_EVENT_REGISTRATION_06` |
| The event in the app | `access` on the event and on its levels; no levels, prices or paid sessions while Tickets is off; no stands or speakers while theirs is off; the Events tab lists Public events only |
| The organizer's levels, orders, registration settings, attendees, agenda, speakers, stands | 404 `E_EVENT_MODULE_01` while their module is off. Giving a free ticket needs Tickets as well as Guest list |
| The publish checklist ([[BD-46 Event Setup & Publishing Backend Delivery\|BD-46]]) | asks only for the modules that are on |
| The door ([[BD-50 Check-in Backend Delivery\|BD-50]]) | no door at an event with entry None: 403 `E_CHECK_IN_01`; no scan at a guest-list event: 409 `E_CHECK_IN_05` |
| The event badge | 404 `E_EVENT_MODULE_01` while Check-in or its Badge option is off |

### What exists

- S1: the five settings; Online, Hybrid and Self check-in refused.
- S2, S3: the effects with their counts; the save; the banner's numbers; how many people are owed a notice.
- S4, S5: the module list, what a module holds, switching with the ones that need it, archive and restore.
- S6: the Badge option.

### Gaps

Against [[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] as approved 2026-12-28 and [[S-126 Event Settings & Templates Story|S-126]]:

- S1, S4 · **waits on the PM:** S1 starts an event as Free RSVP and S4 with Tickets on, while S2 says Free RSVP switches Tickets off. Built as off.
- S4 · Meetings is listed as not offered, and names one need, registration. The story offers it, with two.
- S4 · there is no Exit scan module.
- S1, S2 · Entry None switches Check-in off and its routes refuse; the story keeps it on as the headcount.
- S4 · Messages, Sub-events, Products and Vouchers are not offered, because their features are not on `main`. The story starts Messages on.
- S3 · the notice of a tightened setting is not emailed: no email service exists.
- S2 · Free RSVP confirms nobody: there is no approval queue and no waitlist. For the same reason an Approval required event takes no new registration at all.
- S6 · walk-in registration and the waitlist are listed as options and not offered.
- S1 · Unlisted and Private have no link to share yet ([[F-53 Event Page & Sharing]]), and no difference between them ([[S-127 Event Page & Sharing Story|S-127]]).

## Log

- 2026-12-22 · `in-progress`: work started on branch `dashboard/F-52/event-settings-modules`; gaps listed against S-126 · `/backend`
- 2026-12-28 · [[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] approved again by khaled with the Meetings and Exit scan modules and the headcount at Entry · None; the gaps say what the branch lacks · `/backend`
- 2026-12-28 · flagged [[S-126 Event Settings & Templates Story]]: S1 and S4 start a new event as Free RSVP with Tickets on, while S2 says Free RSVP switches Tickets off: is Tickets on or off on a new event? Built as off until answered. For /pm
- 2026-12-28 · merged to the backend's `main` (`997fe14`; branch `dashboard/F-52/event-settings-modules`, `ef0d1d0` and `e1385f7`) · S-126 S1 to S6 as they stood on 2026-12-22, with every module whose feature is not on `main` listed as not offered; the migration has not been confirmed on any server's data · BI-35 written 2026-12-30 · `/backend`
- 2026-12-30 · flagged [[S-126 Event Settings & Templates Story]]: S1-S6 are on main (ca2d955). Not as the story says: Meetings, Messages, Sub-events, Products and Vouchers are not offered; there is no Exit scan; Entry None switches Check-in off, headcount included; Approval required takes no new registration, since nobody can approve; no notice is emailed. For /pm
- 2026-12-30 · flagged [[BI-22 Events Before Backend Integration]]: main ca2d955: an event carries its access, and a part the organizer switched off is absent (levels, sessions, speakers, stands); registering, ordering and the event badge can answer E_EVENT_REGISTRATION_06 or E_EVENT_MODULE_01. The shapes are in BI-35, In the app, and BI-32
- 2026-12-30 · flagged [[BI-26 Events During Backend Integration]]: main ca2d955: an event carries its access, and a part the organizer switched off is absent (levels, sessions, speakers, stands); registering, ordering and the event badge can answer E_EVENT_REGISTRATION_06 or E_EVENT_MODULE_01. The shapes are in BI-35, In the app, and BI-32
- 2026-12-30 · flagged [[BI-27 Exhibitor Backend Integration]]: main ca2d955: an event carries its access, and a part the organizer switched off is absent (levels, sessions, speakers, stands); registering, ordering and the event badge can answer E_EVENT_REGISTRATION_06 or E_EVENT_MODULE_01. The shapes are in BI-35, In the app, and BI-32
- 2026-12-30 · flagged [[QB-21 Events During QA Backend]]: main ca2d955: an event's settings switch its parts on and off (access, levels, speakers, stands, door, badge), which this run predates; no row covers a part that is off. For /qa
- 2026-12-30 · flagged [[QB-22 Events Before QA Backend]]: main ca2d955: an event's settings switch its parts on and off (access, levels, speakers, stands, door, badge), which this run predates; no row covers a part that is off. For /qa
- 2026-12-30 · flagged [[QB-24 Exhibitor QA Backend]]: main ca2d955: an event's settings switch its parts on and off (access, levels, speakers, stands, door, badge), which this run predates; no row covers a part that is off. For /qa
- 2026-12-30 · flagged [[Frontend Contract]]: main ca2d955: seven new routes under /organizer/events/:eventId (settings, modules) and GET /admin/waiting-on-staff; new codes E_EVENT_SETTINGS_01 to _03, E_EVENT_MODULE_01 to _04, E_EVENT_REGISTRATION_06, E_CHECK_IN_05 (BI-35, Frontend API Guide). For /frontend
- 2026-12-30 · flagged [[FD-26 Events Before Frontend Delivery]]: main ca2d955: an event carries its access; levels are empty while it has no tickets, and then POST /events/:id/registrations takes no levelId; new 409 E_EVENT_REGISTRATION_06 (BI-35, In the app). For /frontend
