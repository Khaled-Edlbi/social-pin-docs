---
id: QB-30
type: qa-backend
module: dashboard
feature: event-settings
status: failing
scope: feature
screens: []
depends: ["BD-53 Event Settings & Templates Backend Delivery", "BI-35 Event Settings & Templates Backend Integration", "S-126 Event Settings & Templates Story"]
affects: ["S-126 Event Settings & Templates Story"]
related: ["FR-52 Event Settings & Templates Frontend Requirements", "D-67 One standard event, templates later", "D-68 An event may have no end date", "D-71 Event messages go by email only", "D-73 One downloadable event badge per registration", "D-75 Three team roles across all company events", "GET /organizer/events/:eventId/settings", "POST /organizer/events/:eventId/settings/effects", "PATCH /organizer/events/:eventId/settings", "GET /organizer/events/:eventId/modules", "GET /organizer/events/:eventId/modules/:module", "PATCH /organizer/events/:eventId/modules/:module", "PATCH /organizer/events/:eventId/modules/:module/options/:option", "E_EVENT_01"]
pending: []
unmet: ["[[BD-53 Event Settings & Templates Backend Delivery]]: S1, S2 · entry None keeps Check-in on as the headcount; it switches it off (B15)", "[[BD-53 Event Settings & Templates Backend Delivery]]: S1 · at an Approval required event people ask to join and wait; they are refused and nobody can approve (B24)", "[[BD-53 Event Settings & Templates Backend Delivery]]: S3 · the notice of a tightened setting goes by email; nothing is emailed (B29)", "[[BD-53 Event Settings & Templates Backend Delivery]]: S2, S3 · Free RSVP confirms the people waiting; nobody can wait (B30)", "[[BD-53 Event Settings & Templates Backend Delivery]]: S4 · Meetings can be switched on, with its two needs; it is not offered (B34)", "[[BD-53 Event Settings & Templates Backend Delivery]]: S2, S4 · Exit scan can be switched on and goes off with QR scan; there is no such module (B35)"]
created: 2026-12-30
updated: 2026-12-30
tags: [qa-backend, qa-backend/failing, module/dashboard, layer/qa]
---

# 🧪 Event Settings & Templates · QA Backend

**Feature:** [[F-52 Event Settings & Templates]] · **Verifies:** [[BD-53 Event Settings & Templates Backend Delivery]] against [[S-126 Event Settings & Templates Story]] and [[FR-52 Event Settings & Templates Frontend Requirements]], with the shapes and codes of [[BI-35 Event Settings & Templates Backend Integration]] · **Verdict:** Failing on backend `main` `dd01990` (2026-12-30): 6 story parts unmet, no bug

Expected behaviour of the API, as artefacts a person can check a build against: tables and diagrams, **not test code** (the specs live in the backend repo). `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against [[BI-35 Event Settings & Templates Backend Integration]] and goes in `pending`, and leaves the story alone.

## Scope

**Covered:** [[S-126 Event Settings & Templates Story|S-126]] S1 to S6: the five settings, what a change does, saving it on a published event, the modules, switching them off and on, and a module's options. Also what each setting changes in the app and at the door.

**Recorded only**, because the story contradicts itself or does not say:

- **B4**, Tickets on a new event: S1 starts an event as Free RSVP and S4 with Tickets on, while S2 says Free RSVP switches Tickets off. The PM has not answered.
- **B22**, Unlisted against Private: the story leaves open how they differ ([[S-127 Event Page & Sharing Story|S-127]]).
- **B43**, walk-in registration and the waitlist as options: [[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] offers them once their features are built; S6 does not name them.

**Not covered here:**

- **Messages, Sub-events, Products and Vouchers** (S4, S5): they stay listed as not offered, by the user's decision. Messages is therefore not on for a new event, and no row asks for any of the four.
- **S7 templates and S8 copy, repeat and reuse:** later.
- **The labels, descriptions and the module panel's words** (S1, S2, S6): the client's copy, QA Frontend.
- **The headcount itself and scanning people out** (S1, S4): [[S-124 Check-in Story|S-124]] S8 and S13. Here only whether the module is there and on.
- **"I'm interested" and the link to share** (S1): [[F-53 Event Page & Sharing]].
- **Plus-ones and the invited list** (S1, S2): [[F-48 Attendees]].
- **Events made before these settings:** a fresh database has none.

## How to run

- **The build:** the commit alone, installed from the lockfile, type check and unit tests first, then the built API on a free local port. Routes under `/api/v1`; `…` below is `/organizer/events/:eventId`.
- **The database:** a fresh local PostgreSQL with PostGIS, every migration applied, dropped after the run.
- **People:** company K with a live licence, verified, its event limit well above the events made here: owner O, ST staff of the events team, DS the only door scanner, M a member outside the events team. X a stranger. A, B, C and D people of the app, with verified emails.
- **Events of K**, made and published with the routes of [[BI-31 Event Setup & Publishing Backend Integration|BI-31]]: V1 a draft of one day, some weeks ahead. V2 published, Free RSVP, A and B registered. V3 published with paid tickets, a free and a paid level; A registered on the free one, B holding a paid order (simulated checkout, [[BI-32 Tickets & Registration Backend Integration|BI-32]]). V4 published, on today, for the door and the badge ([[BI-33 Check-in Backend Integration|BI-33]]). V5 published, for access, with nobody registered.
- **Written in the database,** where no route does it: an invitation of C to V5, a company with a stand at V3, the end date of an event in the past, the staff state.
- Rows run in order; later rows build on earlier ones. A setting changed for a row is put back when a later row needs it.

## Expected behaviour

### The five settings (S1)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B1 | V1 just created | O and ST `GET …/settings` | 200: `FREE_RSVP`, `IN_PERSON`, `PUBLIC`, `ONE_DAY`, `QR_SCAN`; `published` and `readOnly` false | ✅ |
| B2 | V1 | signed out, DS, M and X read the settings and the modules, ask for effects, save a setting, switch a module and an option; O reads an unknown event | 401; 403 `E_EVENT_MANAGE_01` for the three, on each; 404 `E_EVENT_01`. Nothing is written | ✅ |
| B3 | V1 just created | O `GET …/modules` | 18 modules, `meta.total` 18, in the order of S-126 S4 (`REGISTRATION_FORM`, `TICKETS`, `GUEST_LIST`). On: `DETAILS`, `EVENT_PAGE`, `ANALYTICS`, `REGISTRATION_FORM`, `GUEST_LIST`, `CHECK_IN`. Off: `AGENDA`, `SPEAKERS`, `EXHIBITORS` | ✅ |
| B4 | B3 | read `TICKETS` in the same answer | recorded only: on or off on a new event (see *Scope*) | recorded: off |
| B5 | V1 | O asks for the effects of `ONLINE`, `HYBRID` and `SELF_CHECK_IN`, then saves each | 400 `E_EVENT_SETTINGS_01` each time, with `setting`; the settings are unchanged | ✅ |
| B6 | V1 | O saves an access, a visibility and an entry control that are not on their lists | 400 each, no `errorCode` | ✅ |
| B7 | V1 | ST saves each access in turn: `OPEN`, `FREE_RSVP`, `PAID_TICKETS`, `APPROVAL_REQUIRED`, `INVITE_ONLY` | 200 with `settings` and `modules`. `OPEN`: `REGISTRATION_FORM`, `TICKETS` and `GUEST_LIST` off. `FREE_RSVP`: only `TICKETS` off. The other three: all three on | ✅ |
| B8 | V1 | O saves the schedule `OPEN`; reads the event of Setup; there saves an `endsAt` on the same day; reads the settings | `endsAt` null; `noEndDate` true; then `ONE_DAY`: one value, saved from either screen | ✅ |
| B9 | V1, one day | O saves `SEVERAL_DAYS` alone; with an `endsAt` two days later; `OPEN` with an `endsAt`; an `endsAt` alone | 400 `E_EVENT_SETTINGS_02` with `given`; 200 `SEVERAL_DAYS`; 400; 400 | ✅ |
| B10 | V1 of several days, `AGENDA` on, a session on day 2 | O saves the schedule with an `endsAt` before the start; `ONE_DAY` with an `endsAt` on day 1 | 400 `E_EVENT_SETUP_01`; 400 `E_EVENT_SETUP_09`; the dates are unchanged | ✅ |

### What a change does before it is saved (S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B11 | V3 | O asks for effects with the saved answers; then with `access` `OPEN`; then reads the settings | 200, `effects` empty; 200 with effects and a `basis`; the settings unchanged: nothing is written | ✅ |
| B12 | V3, two registered and one order | O asks for the effects of `OPEN`, then of `FREE_RSVP` | `OPEN`: `WARNING`, `switchesOff` holds `REGISTRATION_FORM`, `TICKETS` and `GUEST_LIST`, `registrationsArchived` 2, `ordersArchived` 1. `FREE_RSVP`: `switchesOff` holds only `TICKETS`, `ordersArchived` 1 | ✅ |
| B13 | V2 | O asks for `UNLISTED` and `GUEST_LIST` in one call | one `ANSWER` line for each setting changed, each with its `setting`, `answer` and `tone` | ✅ |
| B14 | V2, entry `QR_SCAN` | O asks for the effects of entry `NONE` | the line counts `doorScanners` 1 | ✅ |
| B15 | V2 | the same answer as B14; O saves entry `NONE` on V1 and reads the modules | `switchesOff` does not hold `CHECK_IN`, and `CHECK_IN` stays `on`: it keeps the headcount (S1, S2) | ❌ differs: entry `NONE` switches `CHECK_IN` off |
| B16 | B15 | O reads the events team | DS is still `DOOR_SCANNER`: the role stays | ✅ |
| B17 | V2, effects read by O | C registers; O saves with the old `basis`; reads the effects again and saves with the new one | 409 `E_EVENT_SETTINGS_03`, nothing saved; 200 | ✅ |
| B18 | V1, one `basis` read by O and by ST | both save at the same moment with it, each another access than the saved one | one 200, the other 409 `E_EVENT_SETTINGS_03` | ✅ |

### What the settings change in the app and at the door (S1, S2)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B19 | V5 `OPEN` | D reads the event and registers | `access` `OPEN`; 409 `E_EVENT_REGISTRATION_06` with `access` `OPEN` | ✅ |
| B20 | V5 `FREE_RSVP`, a total capacity of 1 in its registration settings | A registers with a `levelId`; A and D register without one at the same moment | 400; one 201, one 409 `E_EVENT_02`. `GET /events/:id/levels` gives no level | ✅ |
| B21 | V5 `INVITE_ONLY`, no total capacity, C invited, a free level | a person not registered and not invited registers; then C | 409 `E_EVENT_REGISTRATION_06` with `access` `INVITE_ONLY`; 201 | ✅ |
| B22 | V2 saved `UNLISTED`, then `PRIVATE` | D `GET /events` and `GET /events/V2` after each | off the Events tab; 200 by its id. Recorded only: any difference between the two (see *Scope*) | ✅ · recorded: the two answer the same |
| B23 | V2 `PUBLIC` again | D `GET /events` | listed again | ✅ |
| B24 | V5 `APPROVAL_REQUIRED` | B, not registered there, asks to join | the request is taken and waits; O can approve or decline it (S1, "People ask to join and wait") | ❌ not built: 409 `E_EVENT_REGISTRATION_06`, no approval route |
| B25 | V4 on today, A registered, entry `GUEST_LIST` | DS scans A's code, then checks A in by name; O saves `QR_SCAN` and DS scans A's code | 409 `E_CHECK_IN_05`; 201; 201 `ALREADY_CHECKED_IN` | ✅ |

### Changing a published event (S3)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B26 | V2 `FREE_RSVP`, three registered | O reads the settings; asks for the effects of `INVITE_ONLY`; of `OPEN` | `published` true, `registered` 3; a `NOTICE` line with `notified` 3 and `tightens` true; no `NOTICE` and `tightens` false | ✅ |
| B27 | V2, entry `GUEST_LIST` | O asks for the effects of `QR_SCAN`, then of `NONE`; asks for the same tightening on V1, a draft | `NOTICE` and `tightens` true; no `NOTICE`; no `NOTICE` on a draft | ✅ |
| B28 | B26 | O saves `INVITE_ONLY`; A, B and C read the event | 200, `notice.due` 3; each still has `myRegistration` | ✅ |
| B29 | B28 | read `notice.emailed` and the three email addresses | `emailed` true, and a change notice reached each (S3, "The notice goes by email") | ❌ not built: `emailed` false, nothing sent |
| B30 | V5 with B waiting for approval (B24), no total capacity | O asks for the effects of `FREE_RSVP`, then saves it | the effects name one person waiting; B is then registered and emailed that the place is confirmed (S2, S3) | ❌ not built: nobody can wait, so nobody is confirmed |

### Modules: switching on (S4)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B31 | V1, `AGENDA` off | O reads `SPEAKERS`, switches it on; switches `AGENDA` on, then `SPEAKERS` | `needs` `AGENDA`, `needIsOff` true; 409 `E_EVENT_MODULE_02` with `needs`; 200 twice, both on, `needIsOff` false | ✅ |
| B32 | V1 | O switches `DETAILS`, `TICKETS`, `REGISTRATION_FORM`, `GUEST_LIST` and `CHECK_IN` | 409 `E_EVENT_MODULE_03` each; `follows` is `ACCESS` for the three of access and `ENTRY_CONTROL` for `CHECK_IN` | ✅ |
| B33 | V1 | O reads and switches on `PROMOTION`, `SPONSORS` and `FEEDBACK_CERTIFICATES`; an unknown module | `offered` false and `on` false; 400 `E_EVENT_MODULE_04` with `module` each; 400 with no code | ✅ |
| B34 | V1, `EXHIBITORS` off | O reads `MEETINGS`, switches it on; switches `EXHIBITORS` on and tries again | offered, off on a new event; refused, it needs exhibitors and booths and registration; then on (S4) | ❌ not built: `offered` false, names registration only, 400 `E_EVENT_MODULE_04` |
| B35 | V1, entry `QR_SCAN` | O looks for Exit scan among the modules, switches it on, then saves entry `GUEST_LIST` | offered, off on a new event; on; switched off with QR scan, and the effects said so (S2, S4) | ❌ not built: there is no Exit scan module |
| B36 | V1 | O reads the publish checklist with access `PAID_TICKETS` and `EXHIBITORS` on; then with `OPEN` and `EXHIBITORS` off | `TICKETS`, `REGISTRATION_FORM` and `EXHIBITORS` lines; then none of the three: a module that is off has no line | ✅ |

### Modules: switching off and back (S5)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B37 | V3 with `AGENDA` on and four sessions, `SPEAKERS` on and one speaker; `EXHIBITORS` on and empty | O `GET …/modules/AGENDA` and `…/EXHIBITORS` | `holds` `SESSIONS` 4, `switchesOffWithIt` `SPEAKERS`, `asksFirst` true; `holds` empty, `asksFirst` false | ✅ |
| B38 | B37 | ST switches `AGENDA` off; O reads the sessions and the speakers; A reads the event | 200 with every module, `AGENDA` and `SPEAKERS` off; 404 `E_EVENT_MODULE_01` twice, with `module`; no session in the event's `schedule` | ✅ |
| B39 | B38 | O switches `AGENDA` on | `SPEAKERS` comes back on with it; the four sessions and the speaker are as they were, in the Dashboard and in the app | ✅ |
| B40 | V3 with the stand written in the database | O reads `EXHIBITORS`, switches it off, A reads the event; O switches it on again | `holds` `EXHIBITORS` 1; the event shows no stand; the stand is back | ✅ |
| B41 | V3, `PAID_TICKETS` | O saves `FREE_RSVP`, reads the levels and the orders; D orders a ticket; O saves `PAID_TICKETS` and reads both again | 404 `E_EVENT_MODULE_01` for each, D's too; the levels and the order are back, still `PAID`; A and B kept their registration throughout | ✅ |

### A module's options (S6)

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B42 | V4, A registered | O reads `CHECK_IN`; A asks for the badge; O switches `BADGE` off, A asks; on again, A asks | `BADGE` on and offered; 201; 404 `E_EVENT_MODULE_01`; 201 with the same code as before | ✅ |
| B43 | V4 | O reads `CHECK_IN` and `GUEST_LIST`, looking for `WALK_IN` and `WAITLIST`; switches an unknown option | recorded only: `offered` for each (see *Scope*); 400 for the unknown one | recorded: both `offered` false; 400 |

### An event that is over

| # | Given | When | Then | Checked |
|---|---|---|---|---|
| B44 | one event ended by its date, one cancelled, one closed | O reads the settings and the modules; asks for effects; saves a setting; switches `AGENDA` | 200, `readOnly` true; 409 `E_EVENT_MANAGE_02` for the other three, on each event | ✅ |
| B45 | one event taken down in the database | the same calls | 200, `readOnly` true; 409 `E_EVENT_SETUP_03` for the other three | ✅ |

## State diagram

Access, from the loosest to the strictest. Moving right tightens; on a published event with people registered it owes them a notice.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> FREE_RSVP: new event
  OPEN --> FREE_RSVP: tighten
  FREE_RSVP --> PAID_TICKETS: tighten
  PAID_TICKETS --> APPROVAL_REQUIRED: tighten
  APPROVAL_REQUIRED --> INVITE_ONLY: tighten
  INVITE_ONLY --> OPEN: loosen, no notice
```

Any answer can follow any other; only the steps are drawn. A module that is a switch:

```mermaid
stateDiagram-v2
  [*] --> OFF: new event
  OFF --> ON: switch on, what it needs is on
  ON --> OFF: switch off, its data archived
  ON --> OFF_WITH_ITS_NEED: what it needs goes off
  OFF_WITH_ITS_NEED --> ON: what it needs comes back
```

## Error matrix

| Situation | Status | ErrorCode | Same body as |
|---|---|---|---|
| not owner or staff of the event's company, a door scanner too | 403 | `E_EVENT_MANAGE_01` | each other |
| no such event | 404 | `E_EVENT_01` | — |
| the event ended, was closed or cancelled · was taken down | 409 | `E_EVENT_MANAGE_02` · `E_EVENT_SETUP_03` | — |
| an answer not offered (Online, Hybrid, Self check-in) | 400 | `E_EVENT_SETTINGS_01` | — |
| the schedule and the dates disagree | 400 | `E_EVENT_SETTINGS_02` | — |
| the event changed since the effects were read | 409 | `E_EVENT_SETTINGS_03` | — |
| the new end not after the start · a session left outside | 400 | `E_EVENT_SETUP_01` · `E_EVENT_SETUP_09` | — |
| a part of the event that is switched off | 404 | `E_EVENT_MODULE_01` | — |
| switch on a module whose need is off | 409 | `E_EVENT_MODULE_02` | — |
| switch a module that is always on or follows a setting | 409 | `E_EVENT_MODULE_03` | — |
| switch a module not offered yet | 400 | `E_EVENT_MODULE_04` | — |
| register where the access takes nobody this way | 409 | `E_EVENT_REGISTRATION_06` | — |
| a scan at an event that ticks names off a list | 409 | `E_CHECK_IN_05` | — |
| a value, module or option not on its list | 400 | — | any validation failure |

## Privacy and access checks

- Only the owner and staff read or change the settings and the modules; a door scanner is refused like a stranger (B2).
- The effects and what a module holds are counts, never names (B12, B14, B37).
- An Unlisted or Private event is not on the Events tab; only someone who has its id opens it (B22).
- A part that is switched off is not in the app's answers (B20, B38, B40).
- Someone refused at an Invite-only event learns the event's access, not who is invited (B21).

## Verdict

- Run on: 2026-12-30 · build: backend `main` `dd01990` (cloned alone; type check and build clean, unit tests 3,490/3,490; 46 migrations on an empty database, PostgreSQL 17.4 with PostGIS 3.6.2; the built API on a local port, signed tokens) · result: **failing** · failing rows: B15, B24, B29, B30, B34, B35 · story parts unmet: S1, S2, S3, S4 · bugs: none
- **As expected:** B1–B3, B5–B14, B16–B23, B25–B28, B31–B33, B36–B42, B44, B45. The five settings, their effects before saving, two people saving at once, and modules switched off and back on with what they hold behave as the story says.
- **Not built:** the approval queue (B24) and so the waiting people a Free RSVP confirms (B30), the email of a tightened setting (B29), Meetings (B34), Exit scan (B35).
- **Other than the story:** entry None switches Check-in off (B15).
- **Row corrected:** B3 took its order from [[BI-35 Event Settings & Templates Backend Integration]], whose table puts `GUEST_LIST` before `TICKETS`; the API sends the story's order. BI-35 is flagged.
- **B10** was run with `ONE_DAY`; `SEVERAL_DAYS` with an end before the start answers 400 `E_EVENT_SETTINGS_02`.
- **Recorded only:** B4, B22 (its second half), B43; the questions stay with the PM.
- **Approximations:** the email row was judged from the API's log and the code, not from an inbox. V3's dates were moved in the database for B40, then put back.

## Log

- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · written as a draft, not run: B1–B45, from S-126 S1–S6, BD-53 and BI-35
- 2026-12-30 · `docs/qa/M-10-dashboard/dashboard-backend-run` · first run on backend `main` `dd01990`: 6 rows of the story unmet, no bug; B3 corrected. `draft` → `failing`
- 2026-12-30 · flagged [[BD-53 Event Settings & Templates Backend Delivery]]: QA on main dd01990, failing: B15, B24, B29, B30, B34, B35 unmet, all among this note's gaps; no bug. For /backend
- 2026-12-30 · flagged [[BI-35 Event Settings & Templates Backend Integration]]: The modules table puts GUEST_LIST before TICKETS; the API sends REGISTRATION_FORM, TICKETS, GUEST_LIST, as S-126 S4 (main dd01990, B3). For /backend
