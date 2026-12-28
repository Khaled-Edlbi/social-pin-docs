---
id: FR-59
type: frontend-requirements
module: dashboard
feature: meeting-settings
status: approved
scope: feature
screens: []
approvedBy: "khaled"
approvedAt: 2026-12-28
owner: "Omar Fostok"
blockedBy: []
depends: []
affects: ["backend-delivery"]
related: ["S-133 Meeting Settings Story", "S-64 Meetings Story", "S-126 Event Settings & Templates Story", "S-125 Event Analytics & Reports Story", "FR-26 Meetings Frontend Requirements", "FR-52 Event Settings & Templates Frontend Requirements", "FR-51 Event Analytics & Reports Frontend Requirements", "FR-57 Exhibitor Workspace Frontend Requirements", "Frontend Contract"]
pending: []
created: 2026-12-27
updated: 2026-12-28
tags: [frontend-requirements, frontend-requirements/approved, module/dashboard, layer/frontend]
---

# Meeting Settings · Frontend Requirements

> Blocked by default until [[S-133 Meeting Settings Story]] is `approved` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-58 Meeting Settings]] · **Status:** Approved 2026-12-28 by khaled after the backend's review; written 2026-12-27 from the approved S-133 · **Story:** [[S-133 Meeting Settings Story]] · **Backend Integration:** [[Meeting Settings Backend Integration]]

Written by the **frontend** team, read by the backend: what the organizer's side of meetings needs in the first release, and whether each need is met today. It is small ([[S-133 Meeting Settings Story|S-133]], decided by Omar Fostok 2026-12-27): **one switch that turns meetings on for an event**, off by default, and **the meeting counts**. No screen is designed for either; both sit on screens other lists already ask for, so this list names what Meetings adds to them and does not repeat their rows: the switch is a row on **Organizer · Modules** ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]], S4–S6), the counts a block on **Organizer · Analytics & report** ([[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]], S6). The meetings themselves, in the app and in the exhibitor's workspace, are [[FR-26 Meetings Frontend Requirements|FR-26]] and [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S12. **Not asked for here:** S3, the organizer's meeting settings (hours, slot length, tables, zones, requests per ticket level, breaks, proposed schedules), later.

## Per screen

### [Organizer · Modules](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgModules): the Meetings switch (S1)

- **Meetings** is a switch module, **off on every event, a new one included**, until the organizer switches it on.
- **It needs Exhibitors and booths, and registration**: while Exhibitors and booths is off or Access is Open, the row cannot be switched on and reads "Needs {module}, which is off" (for Open access, the module named is Registration form, which follows Access). The server says which module is missing; the client shows it and never works it out itself.
- Its panel ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] S6): what it does (the copy is not written yet; the client keeps it), **NEEDS** Exhibitors and booths and registration, and **OPTIONS INSIDE IT**: "None." in the first release.
- Switching it off follows every module ([[FR-52 Event Settings & Templates Frontend Requirements|FR-52]] S5): when it holds meetings, the confirm says how many ("It holds {n} meetings.") and that they are archived, not deleted. Switching off Exhibitors and booths, or setting Access to Open, takes Meetings with it, and the confirm and the effects list name it.
- Once on, the app and the exhibitor workspace offer meetings at this event ([[FR-26 Meetings Frontend Requirements|FR-26]], [[FR-57 Exhibitor Workspace Frontend Requirements|FR-57]] S12); once off, they offer none.
- Source today: not yet ([[S-126 Event Settings & Templates Story|S-126]] S4: no route stores an event's modules).

### [Organizer · Analytics & report](https://claude.ai/artifact/8PVBoRnj1k6ru9JUzGWTF6#artboard-OrgAnalytics): the meeting counts (S2)

- **Requested, confirmed, declined and held**, with the acceptance rate, in total, per exhibitor and by hour; shown only while Meetings is on (the rows are [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]] S6).
- **Held** is a confirmed meeting whose time passed without being cancelled; the server counts it, and there is no meeting check-in in the first release.
- Counts only: nothing names who met whom.
- Source today: not yet.

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Meetings in the event's modules: on or off, off by default, what it needs and which is missing | — (the modules route of [[FR-52 Event Settings & Templates Frontend Requirements\|FR-52]]) | ❌ | [[S-133 Meeting Settings Story\|S-133]] S1, [[S-126 Event Settings & Templates Story\|S-126]] S4 |
| Switch Meetings on or off; what it holds (meetings to archive) for the confirm | — (FR-52's switch route) | ❌ | S-133 S1, S-126 S5 |
| Whether Meetings is on, for the app and the workspace to read with the event | — | ❌ | S-133 S1 ([[FR-26 Meetings Frontend Requirements\|FR-26]]) |
| Meeting counts: requested, confirmed, declined, held (confirmed and not cancelled once its time passed), acceptance rate, per exhibitor, by hour | — (the analytics route of [[FR-51 Event Analytics & Reports Frontend Requirements\|FR-51]]) | ❌ | S-133 S2, [[S-125 Event Analytics & Reports Story\|S-125]] S6 |

## Behaviour expectations

- Refetch / realtime: none. Modules on open and after a switch; the counts as the Analytics screen refetches them ([[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]]).
- Caching keys: `event:{id}:modules` (shared with FR-52 and FR-26), `event:{id}:analytics` (shared with FR-51).
- Mutations: one switch in flight; the answer replaces the module list, so modules switched off with it update at once.
- Role-aware UI: Owner and Staff switch modules and read Analytics; a Door scanner sees neither ([[D-75 Three team roles across all company events]]).

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]], [[Frontend Contract]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 the role can't switch modules | to be defined by [[S-126 Event Settings & Templates Story\|S-126]] S4 | Hide the switch; on a refusal, "Your role can't do this." |
| 409 Meetings switched on while Exhibitors and booths is off or Access is Open | to be defined by [[S-133 Meeting Settings Story\|S-133]] S1 | "Needs {module}, which is off"; refetch the modules |
| network or 5xx | — | "This didn't load" · Try again; the switch goes back to its saved state |

## Blocked by

- No decision card: [[S-133 Meeting Settings Story|S-133]] has no open question for the first release.
- The modules route and the analytics route are [[FR-52 Event Settings & Templates Frontend Requirements|FR-52]]'s and [[FR-51 Event Analytics & Reports Frontend Requirements|FR-51]]'s; this list adds Meetings to them.

## Sign-off

- Approved by: — · on: —
- 2026-12-27 · written and set 📨 ready by the frontend from the approved [[S-133 Meeting Settings Story|S-133]] (S1 the Meetings switch, S2 the meeting counts; S3 later, no rows); waiting on the backend's review
- 2026-12-28 · approved by khaled after the backend's review against S-133 · the modules answer names every missing need, not one, since Meetings has two. What Meetings holds and its counts read 0 until meetings themselves are built ([[FR-26 Meetings Frontend Requirements|FR-26]], still waiting for the backend's review) · `/backend`
