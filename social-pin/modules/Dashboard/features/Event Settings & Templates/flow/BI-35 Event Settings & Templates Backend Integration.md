---
id: BI-35
type: backend-integration
module: dashboard
feature: event-settings
status: current
scope: feature
screens: []
depends: ["BD-53 Event Settings & Templates Backend Delivery"]
affects: ["frontend-delivery"]
related: ["S-126 Event Settings & Templates Story", "FR-52 Event Settings & Templates Frontend Requirements", "D-67 One standard event, templates later", "D-68 An event may have no end date", "D-75 Three team roles across all company events", "BI-31 Event Setup & Publishing Backend Integration", "BI-32 Tickets & Registration Backend Integration", "BI-33 Check-in Backend Integration", "Frontend Contract", "Frontend API Guide"]
pending: []
created: 2026-12-28
updated: 2026-12-30
tags: [backend-integration, backend-integration/current, module/dashboard, layer/backend]
---

# 🔌 Event Settings & Templates · Backend Integration

> ⚠ Affected by [[QB-30 Event Settings & Templates QA Backend]] (2026-12-30): The modules table puts GUEST_LIST before TICKETS; the API sends REGISTRATION_FORM, TICKETS, GUEST_LIST, as S-126 S4 (main dd01990, B3). For /backend

**Feature:** [[F-52 Event Settings & Templates]] · **Backend:** [[BD-53 Event Settings & Templates Backend Delivery]] · **Requirements:** [[FR-52 Event Settings & Templates Frontend Requirements]] · **Read first:** [[Frontend Contract]], [[Frontend API Guide]]

Written by the **backend** team for the frontend: how the Dashboard calls what was delivered for [[S-126 Event Settings & Templates Story|S-126]] S1 to S6. It matches the backend's `main` at `ca2d955` (pushed 2026-12-30). The screens are Organizer · Event settings and Organizer · Modules of the [Social Pin Dashboard design](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#page-organizer); they have no ids in [[Screen Index]].

Every path below is under `/api/v1/organizer/events/:eventId` with the bearer token, for the **owner** of the event's company and its events team as **staff**. A door scanner is refused like a stranger ([[D-75 Three team roles across all company events]]).

## Screens → calls

| Screen | The user does | Calls |
|---|---|---|
| Every organizer screen of an event (S4) | opens the event | `GET modules`: the sidebar shows the modules with `on: true` |
| Event settings (S1, S3) | opens it | `GET settings`: the five answers and the banner's numbers |
| Event settings, *What your changes do* (S2, S3) | picks another answer | `POST settings/effects` with every answer that differs, debounced |
| Event settings (S2, S3) | **Save changes** | `PATCH settings` with the same answers and the `basis` of the effects shown |
| Event settings | **Discard** | nothing: client only |
| Modules (S4) | opens it | `GET modules` |
| Modules, the panel (S5, S6) | selects a module | `GET modules/:module` |
| Modules (S5) | switches one on or off | `PATCH modules/:module` `{ on }` |
| Modules, the panel (S6) | switches the Badge option | `PATCH modules/CHECK_IN/options/BADGE` `{ on }` |

## Flow

1. Open the event: read `GET modules` once and cache it. Draw the sidebar from it.
2. Open Event settings: `GET settings`. `published: true` shows the banner with `registered`. `readOnly: true` disables every answer.
3. The organizer picks answers: send all the changed ones to `POST settings/effects`. An empty `effects` reads "Nothing changed yet". Keep `basis`.
4. **Save changes**: `PATCH settings` with the same answers and that `basis`. Replace both caches with `settings` and `modules` from the answer, and redraw the sidebar.
5. On 409 `E_EVENT_SETTINGS_03`, something changed since the effects were read, a new registration for example: read the effects again and let the organizer confirm again. Nothing was saved.
6. Switch a module off: read `GET modules/:module` first. `asksFirst: true` opens the confirm, worded from `holds` and `switchesOffWithIt`; `false` switches it off at once.
7. `PATCH modules/:module` answers every module as it now stands: replace the cache with it.

## Shapes that matter

```json
// GET settings
{ "eventId": "uuid", "access": "FREE_RSVP", "format": "IN_PERSON", "visibility": "PUBLIC",
  "schedule": "SEVERAL_DAYS", "endsAt": "2027-03-12T16:00:00.000Z", "entryControl": "QR_SCAN",
  "published": true, "registered": 1248, "readOnly": false }

// POST settings/effects → 200, writes nothing
{ "access": "INVITE_ONLY", "entryControl": "NONE" }

{ "effects": [
  { "setting": "ACCESS", "answer": "INVITE_ONLY", "kind": "ANSWER", "tone": "WARNING",
    "switchesOff": [], "switchesOn": ["TICKETS"],
    "counts": { "registrationsArchived": null, "ordersArchived": null, "doorScanners": null, "notified": null } },
  { "setting": "ACCESS", "answer": "INVITE_ONLY", "kind": "NOTICE", "tone": "WARNING",
    "switchesOff": [], "switchesOn": [],
    "counts": { "registrationsArchived": null, "ordersArchived": null, "doorScanners": null, "notified": 1248 } },
  { "setting": "ENTRY_CONTROL", "answer": "NONE", "kind": "ANSWER", "tone": "WARNING",
    "switchesOff": ["CHECK_IN"], "switchesOn": [],
    "counts": { "registrationsArchived": null, "ordersArchived": null, "doorScanners": 3, "notified": null } }
], "registered": 1248, "tightens": true, "basis": "an opaque string" }

// PATCH settings: any of the answers, and "basis"
{ "settings": { "…": "as GET settings" }, "modules": [ { "…": "the eighteen, as GET modules" } ],
  "notice": { "due": 1248, "emailed": false } }
```

**The answers**, in the screen's order. The labels are the client's.

| Setting | Values | Notes |
|---|---|---|
| `access` | `OPEN`, `FREE_RSVP`, `PAID_TICKETS`, `APPROVAL_REQUIRED`, `INVITE_ONLY` | moving down the list tightens it |
| `format` | `IN_PERSON`, `ONLINE`, `HYBRID` | only `IN_PERSON` is accepted |
| `visibility` | `PUBLIC`, `UNLISTED`, `PRIVATE` | the last two behave the same today: off the Events tab |
| `schedule` | `ONE_DAY`, `SEVERAL_DAYS`, `OPEN` | read from the event's dates; `OPEN` is Setup's *No end date* |
| `entryControl` | `NONE`, `GUEST_LIST`, `QR_SCAN`, `SELF_CHECK_IN` | the last is refused; moving down the list tightens it |

- **Changing the schedule.** `OPEN` clears the end date and takes no `endsAt`. `ONE_DAY` and `SEVERAL_DAYS` must agree with the event's dates: when they do not, send the new `endsAt` with it. `endsAt` never goes alone.
- **An effect** is one line of the panel. `kind: ANSWER` is what the answer does; `kind: NOTICE` is the notice owed to those registered, sent only for a published event with somebody registered. `tone` is `WARNING` or `INFO`. A count is null when the line has no number to name. A changed `format` gives no effect.
- **`notice`** after a save: `due` people should be told. `emailed` is always `false` today.

```json
// GET modules → { "data": [ 18 modules ], "meta": { "total": 18 } }, not paged
{ "id": "SPEAKERS", "group": "THE_PROGRAMME", "kind": "SWITCH", "on": false, "offered": true,
  "follows": null, "needs": "AGENDA", "needIsOff": true, "options": [] }

{ "id": "CHECK_IN", "group": "THE_DAY_AND_AFTER", "kind": "FOLLOWS_SETTING", "on": true, "offered": true,
  "follows": "ENTRY_CONTROL", "needs": null, "needIsOff": false,
  "options": [ { "id": "BADGE", "on": true, "offered": true }, { "id": "WALK_IN", "on": false, "offered": false } ] }

// GET modules/:module → the same fields, and
{ "holds": [ { "what": "SESSIONS", "count": 4 } ], "switchesOffWithIt": ["SPEAKERS"], "asksFirst": true }
```

**The modules**, in the order they are sent:

| Group | Module | Kind | On when |
|---|---|---|---|
| `ALWAYS_ON` | `DETAILS`, `EVENT_PAGE`, `ANALYTICS` | `ALWAYS_ON` | always |
| `GETTING_PEOPLE_IN` | `REGISTRATION_FORM`, `GUEST_LIST` | `FOLLOWS_SETTING` | access is not `OPEN` |
| `GETTING_PEOPLE_IN` | `TICKETS` | `FOLLOWS_SETTING` | access is neither `OPEN` nor `FREE_RSVP` |
| `REACHING_PEOPLE` | `PROMOTION`, `MESSAGES` | `SWITCH` | not offered yet |
| `THE_PROGRAMME` | `AGENDA` | `SWITCH` | switched on |
| `THE_PROGRAMME` | `SUB_EVENTS` | `SWITCH` | not offered yet |
| `THE_PROGRAMME` | `SPEAKERS` | `SWITCH` | switched on, and `AGENDA` is on |
| `PARTNERS` | `EXHIBITORS` | `SWITCH` | switched on |
| `PARTNERS` | `PRODUCTS`, `SPONSORS`, `VOUCHERS`, `MEETINGS` | `SWITCH` | not offered yet |
| `THE_DAY_AND_AFTER` | `CHECK_IN` | `FOLLOWS_SETTING` | entry control is not `NONE` |
| `THE_DAY_AND_AFTER` | `FEEDBACK_CERTIFICATES` | `SWITCH` | not offered yet |

- `options`: `WAITLIST` in `GUEST_LIST`, `BADGE` and `WALK_IN` in `CHECK_IN`. Only `BADGE` is offered.
- `holds` counts only what there is. `what` is one of `REGISTRATIONS`, `LEVELS`, `ORDERS`, `FREE_TICKETS_WAITING`, `INVITATIONS`, `SESSIONS`, `SPEAKERS`, `EXHIBITORS`, `BOOTHS`, `CHECK_INS`.

## State to keep on the client

- The keys [[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] names: `event:{id}:settings`, `event:{id}:settings:effects:{answers}`, `event:{id}:modules`, `event:{id}:module:{moduleId}`.
- After a save or a switch, replace the caches with the answer and drop every `event:{id}:module:…`. Refetch the event of Setup too: its publish checklist follows the modules.
- Saving a schedule changes the event's end date: Setup's cached event is stale.

## Errors to handle

The body is `{ statusCode, errorCode, message, error, path, timestamp, … }`. Branch on `errorCode`. The extra field named below sits beside it.

| Status | ErrorCode | Where | Meaning | Show |
|---|---|---|---|---|
| 403 | `E_EVENT_MANAGE_01` | all | not the owner or staff of the event's company; a door scanner too | back to the workspace chooser |
| 404 | `E_EVENT_01` | all | no such event, or deleted | back to the events list |
| 409 | `E_EVENT_MANAGE_02` | effects, save, switches | the event ended, or was closed or cancelled | refetch, show it read-only |
| 409 | `E_EVENT_SETUP_03` | effects, save, switches | staff took the event down | refetch, show it read-only with its banner |
| 400 | `E_EVENT_SETTINGS_01` | effects, save | that answer is not offered; `setting` names it | never offered by the client; refetch |
| 400 | `E_EVENT_SETTINGS_02` | effects, save | the schedule and the dates disagree; `given` is what the dates give | ask for the end date |
| 409 | `E_EVENT_SETTINGS_03` | save | the event changed since the effects were read | read the effects again, ask again |
| 400 | `E_EVENT_SETUP_01`, `E_EVENT_SETUP_09` | save | the new end is not after the start; a session of the agenda would fall outside | under the end date |
| 409 | `E_EVENT_MODULE_02` | switch on | what it needs is off; `needs` names it | "Needs {module}, which is off"; refetch |
| 409 | `E_EVENT_MODULE_03` | switch | always on, or it follows a setting, named by `follows` | "Change it in Event settings" |
| 400 | `E_EVENT_MODULE_04` | switch | not offered yet; `module` names it | never offered: `offered: false` |
| 404 | `E_EVENT_MODULE_01` | an option | the module it belongs to is off; `module` names it | refetch the modules |
| 400 | — | all | a value not on its list, an unknown module or option | the field's error |

**On the other organizer screens** 404 `E_EVENT_MODULE_01` means the screen's module was switched off, perhaps by a colleague: refetch the modules and go back to Setup. It comes from the agenda, the speakers, the levels and the orders, the registration settings, the attendees and the stands.

**In the app**, two answers are new because of these settings:

| Status | ErrorCode | Where | Meaning |
|---|---|---|---|
| 409 | `E_EVENT_REGISTRATION_06` | registering, ordering, paying | this event's access takes no registration this way; `access` names it |
| 404 | `E_EVENT_MODULE_01` | ordering, paying, the event badge | that part of the event is switched off; `module` names it |

## Rules the UI must respect

- **Never work out an effect or a module's state on the client.** The server sends both.
- **Hide** Online, Hybrid and Self check-in: the server refuses them.
- **Show a module with `offered: false` as coming later, or not at all**, never as a switch. A switch that is off because of its need has `needIsOff: true`.
- **Say "archived", never "deleted".** Nothing is deleted, and no order is refunded: `ordersArchived` orders stay paid.
- **Do not say people were emailed** while `notice.emailed` is `false`.
- **Tickets is off on a new event**, because a new event is Free RSVP. Paid levels need `PAID_TICKETS`, `APPROVAL_REQUIRED` or `INVITE_ONLY`.
- **Warn before Approval required:** nobody can approve a request yet, so the event would take no new registration at all.
- **An event made before these settings** reads `PAID_TICKETS`, with its agenda, speakers and stands switched on where it has some.

## Not available yet

- **Meetings** as a switch → [[S-126 Event Settings & Templates Story|S-126]] S4, [[F-58 Meeting Settings]].
- **Exit scan**: there is no such module → S4, [[F-50 Check-in]].
- **The headcount with entry None**: Check-in goes off, and its routes refuse → S1, S2, [[F-50 Check-in]].
- **Messages, Sub-events, Products and Vouchers**: listed, not offered → S4, [[F-55 Messages]], [[F-63 Sub-events]], [[F-60 Exhibitor Workspace]], [[F-61 Vouchers]].
- **The email of a tightened setting** → S3, [[F-55 Messages]].
- **Confirming the people waiting** when access becomes Free RSVP: there is no waitlist and no approval queue → S2, [[F-48 Attendees]].
- **Walk-in registration and the waitlist** as options → S6.
- **A link to share** for an Unlisted or Private event → [[F-53 Event Page & Sharing]].

## Checklist

- [ ] The sidebar and the publish checklist follow `GET modules`; a module that is off has no entry and no empty screen.
- [ ] Effects are asked again on each change, and the save sends their `basis`.
- [ ] `E_EVENT_SETTINGS_03` reads the effects again and asks again; it never saves by itself.
- [ ] Switching off asks only when `asksFirst` is true, and names what it holds and what goes with it.
- [ ] A screen whose module is switched off goes back to Setup.
- [ ] Nothing says an email was sent.
- [ ] Each error above maps to its screen.

## Log

- 2026-12-30 · written against the backend's `main` at `ca2d955` · `/backend`
