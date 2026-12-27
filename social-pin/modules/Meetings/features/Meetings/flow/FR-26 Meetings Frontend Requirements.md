---
id: FR-26
type: frontend-requirements
module: meetings
feature: meetings
status: ready
scope: feature
screens: [s59, s61, s64, s66, s67]
owner: "Omar Fostok"
affects: ["backend-delivery"]
related: ["S-64 Meetings Story", "S-133 Meeting Settings Story", "S-131 Exhibitor Workspace Story", "S-96 Notifications Story", "S-62 Post-Event Story", "FR-57 Exhibitor Workspace Frontend Requirements", "FR-59 Meeting Settings Frontend Requirements", "FR-25 Post-Event Frontend Requirements", "Frontend Contract", "Ring Access Model"]
created: 2026-10-18
updated: 2026-12-27
tags: [frontend-requirements, frontend-requirements/ready, module/meetings, layer/frontend]
---

# Meetings · Frontend Requirements

**Feature:** [[F-26 Meetings]] · **Status:** 📨 Ready 2026-12-27, brought to the approved S-64 (the client's MVP scope), for the backend's review · **Story:** [[S-64 Meetings Story]] · **API Integration:** not yet (backend not built)

What the client needs for the slot-based request, the incoming list, the calendar and the detail, and whether each need is met today. Only the Ring lifecycle (list, view, disposition) exists.

**In the MVP** ([[S-64 Meetings Story|S-64]], decided by Omar Fostok 2026-12-23): meetings at an event whose organizer has switched **Meetings** on ([[S-133 Meeting Settings Story|Meeting Settings · S1]], [[FR-59 Meeting Settings Frontend Requirements]]), visitor with exhibitor and exhibitor with exhibitor. An exhibitor's free slots **belong to the booth**, not to one person; **any member of the stand team** answers a request made to the booth. **Not asked for here:** a meeting booked from a Ring's Availability widget outside events (S8, later, 2026-12-27), Gemma's automatic meeting requests (later), calendar sync.

## Per screen

### [[Screen Index#s59|s59]] Request a meeting

- Needs: the other party's free slots for the event (start, end, in the event's timezone), only those still free; for an exhibitor, **the booth's** slots, whoever on the stand team set them; create a request with slot, title, note, and an optional reference to a meeting being rescheduled.
- Who may request whom: a visitor requests an exhibitor; **an exhibitor requests another exhibitor only at an event where both exhibit**. The server says which targets can be requested at this event, so the client never offers "Request a meeting" where it would be refused; a refusal still has its own error (below).
- At an event whose Meetings module is off, there is no "Request a meeting" entry at all: the client needs the event's Meetings switch on the event it already reads.
- For the exhibitor answering: the booth's free slots to offer (up to three) and the accept call.
- Source today: not yet ([[S-64 Meetings Story|Meetings · S1, S8, S9]]).

### [[Screen Index#s61|s61]] My meetings

- Needs: today's meetings and requests for the active event with status (requested, slots offered, confirmed, declined with reason, cancelled, past) and the offered slots to confirm; the confirm call.
- **Offered times are not held**: confirming one that someone else booked first is refused, and the client refreshes the offer with that time removed (the first confirmed booking gets the slot).
- Source today: not yet ([[S-64 Meetings Story|Meetings · S2, S4, S9, S11]]).

### [[Screen Index#s64|s64]] Incoming meetings

- Needs: the requests made **to my booth** (for a stand team member) or to me, grouped by Need action, Accepted, Declined; per request the requester's card as the meeting Ring lets me see it, the requested slot and the event.
- **Accept and Decline are the only actions**; Decline needs a reason (the client validates first; the server refuses an empty one).
- **Any stand team member can answer**: when a teammate answered first, my accept or decline is refused as already answered, and the client refetches and shows the current state.
- Source today: not yet ([[S-64 Meetings Story|Meetings · S3, S5, S9]]).

### [[Screen Index#s66|s66]] Meetings

- Needs: all my meetings, paginated, with filters (upcoming, past, event) and the fields for a calendar; the meeting Ring id per card for the visual link.
- Source today: not yet (Meetings · S6, S11). The Ring itself will be readable with `GET /rings/:id` or under `GET /rings/shared-with-me` (Meetings · S10).

### [[Screen Index#s67|s67]] Meeting detail

- Needs: participants, agenda, shared files, slot, booth, status; reschedule (a new request referencing this meeting) and cancel.
- **The meeting Ring is live from 15 minutes before to 15 minutes after the meeting**: the client needs the window's start and end on the meeting, from the server, and never works it out itself.
- **Both people own the meeting Ring**: after the window each gets the keep / merge / delete sheet and chooses for themselves ([[S-62 Post-Event Story]] S3, `POST /rings/:id/disposition`); the other's choice never shows. **A kept meeting Ring does not count in the 5-Ring limit**: the server leaves it out of the count the Ring creation checks, and the client shows no limit warning for it.
- **A block between the two closes the meeting Ring at once**, as a decline does: the participant card then reads as any Ring the viewer can't see (below).
- Source today: not yet (Meetings · S7, S10, S11). The other participant's card renders with `GET /views/ring/:ringId` once Meetings · S10 creates the Ring; the disposition is available.

### Notifications

- **A new request, an accept, the times offered and a decline (with its reason) are in-app notifications** ([[S-96 Notifications Story|Notifications · S7]]): the request goes to the whole stand team of the booth; the answer goes to the requester. Each deep-links: a request to s64, an answer to s61.
- Source today: not yet (the types exist in the enum: meeting request received / accepted / declined).

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| Whether Meetings is on for the event | — | ❌ | [[S-133 Meeting Settings Story\|S-133]] S1 ([[FR-59 Meeting Settings Frontend Requirements]]) |
| The booth's availability slots: list, create, delete (any stand team member) | — | ❌ | [[S-64 Meetings Story\|Meetings · S8]] |
| Another party's free slots for an event (an exhibitor's are the booth's) | — | ❌ | Meetings · S1, S8 |
| Who I can request at this event (exhibitor with exhibitor only where both exhibit) | — | ❌ | Meetings · S1 |
| Create a request with a slot | — | ❌ | [[S-64 Meetings Story\|Meetings · S9]] |
| Accept (confirm or offer up to three slots, none held), decline with a required reason, requester confirms | — | ❌ | Meetings · S4, S5, S9 |
| Requests made to my booth, for every stand team member | — | ❌ | Meetings · S3 |
| Meeting Ring per request, both owners, window 15 minutes before to 15 minutes after, closed on decline or block | — | ❌ | [[S-64 Meetings Story\|Meetings · S10]] |
| The other participant as the meeting Ring shows them | `GET /views/ring/:ringId` | ✅ | — (needs the Ring from Meetings · S10) |
| My meetings list, calendar, detail, reschedule, cancel | — | ❌ | [[S-64 Meetings Story\|Meetings · S11]] |
| In-app notifications: request to the stand team, answers and decline reason to the requester | — | ❌ | [[S-96 Notifications Story\|Notifications · S7]] |
| Keep / merge / delete the lapsed meeting Ring, each owner for themselves; a kept one outside the 5-Ring limit | `POST /rings/:id/disposition` | ✅ the call; ❌ per-owner disposition and the limit exception | Meetings · S7, S10 |

## Behaviour expectations

- Refetch / realtime: a request's status is refetched on focus and when a meeting notification arrives; while a request is "Requested" or "Slots offered", s61 and s64 poll every 30 s in event mode. Slots are refetched on opening s59 and after any failed send or confirm.
- Caching keys: `event:{id}:modules` (shared with FR-52), `slots:booth:{boothId}:{eventId}`, `slots:{userId}:{eventId}`, `meetingRequest:{id}`, `meetingRequests:incoming:{status}`, `meetings:{filter}`, `meeting:{id}`, `ring:{meetingRingId}`. Drop `meeting:{id}` and the Ring key at the window's end.
- Pagination / ordering: s66 paginated (`limit` 20, `TABLE_MAX_LIMIT = 50`), by start time ascending for upcoming and descending for past; `meta.total` is the unpaginated count. s61 and s64 are per event and unpaginated in the UI.
- Idempotency: one request per send; the button is disabled in flight; a 409 on a taken slot refreshes the slots and re-opens the picker with the taken slot removed.
- Timezones: slots are stored in UTC and rendered in the event's `timezone`; the user's zone is a secondary line when it differs.
- Reschedule is a new request that references the old meeting; the old one shows as confirmed until the new one is.
- The window and the 5-Ring count come from the server; the client adds nothing up.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 401 | `E_AUTH_04` | Sign in again |
| 403 Meetings is off at this event | to be defined by [[S-133 Meeting Settings Story\|S-133]] S1 | "Meetings aren't available at {event}." Hide the entry |
| 403 an exhibitor requesting an exhibitor of another event | to be defined by [[S-64 Meetings Story\|Meetings · S1]] | "You can only book exhibitors at events where you exhibit too." |
| 403 not on the booth's stand team (answer or edit slots) | to be defined by Meetings · S3, S8 | Hide the action; on a refusal, "Only the stand team can answer." |
| 409 slot already booked (exclusion constraint), on send or on confirming an offered time | to be defined by Meetings · S4, S8 | "That time was just taken", refresh the slots or the offer |
| 409 request already answered (by a teammate) or withdrawn | to be defined by Meetings · S3, S9 | Refetch and show the current state |
| 400 decline without a reason | to be defined by Meetings · S5 | Field error; the client validates first |
| 400 more than three times offered | to be defined by Meetings · S4 | The picker stops at three; field error otherwise |
| 404 on `GET /views/ring/:ringId` (window not open, declined, blocked) | `E_RING_ACCESS_01` | "Profile not available", the same copy for every cause |
| 404 on `GET /views/ring/:ringId` (window ended) | `E_RING_ACCESS_02` | "This meeting has ended", open the disposition sheet |
| 400 / 404 on the disposition | `E_RING_07` / `E_RING_02` | As in [[FR-25 Post-Event Frontend Requirements]] |
| network or 5xx | — | "This didn't load" · Try again; nothing is sent on a failed call |

## Blocked by

- No decision card: the open points of S-64 are answered (2026-12-23). Upstream story parts, all ❌:
- [[S-64 Meetings Story|Meetings · S8]] — the booth's slots; unblocks Meetings · S9.
- [[S-64 Meetings Story|Meetings · S9]] — s59, s61, s64; unblocks Meetings · S10 and S11.
- [[S-64 Meetings Story|Meetings · S10]] — the Ring behind every card and the participant card on s67.
- [[S-64 Meetings Story|Meetings · S11]] — s61, s66, s67.
- [[S-133 Meeting Settings Story|Meeting Settings · S1]] — the Meetings switch on the event.
- [[S-96 Notifications Story|Notifications · S7]] — the in-app notifications.

## Sign-off

- Approved by: — · on: —
- 2026-12-27 · brought to the approved [[S-64 Meetings Story|S-64]] (the client's MVP scope, decided by Omar Fostok 2026-12-23 and 2026-12-27) and set 📨 ready by the frontend: booth slots, any stand team member answers, accept and decline only, decline with a reason, offered times not held, exhibitor with exhibitor only where both exhibit, the meeting Ring window 15 minutes either side, both owners each choosing the disposition, a kept one outside the 5-Ring limit, a block closes it, in-app notifications, the Meetings switch; S8 outside events, Gemma's auto-requests and calendar sync not asked for; both S-64 flags cleared; waiting on the backend's review
