---
id: S-64
type: story
module: meetings
feature: meetings
status: approved
scope: feature
screens: [s59, s61, s64, s66, s67]
approvedBy: "Omar Fostok"
approvedAt: 2026-12-21
owner: "Omar Fostok"
related: ["S-20 Widgets Story", "F-13 Widgets"]
created: 2026-10-18
updated: 2026-12-21
tags: [story, story/approved, module/meetings, layer/business]
---

# Meetings · User Story

**Feature:** [[F-26 Meetings]] · **Status:** Approved 2026-12-21 by Omar Fostok (S8: availability outside events; first approved 2026-10-25 by khaled) · **Frontend Requirements:** [[FR-26 Meetings Frontend Requirements]] · **API Integration:** not yet (backend not built)

A visitor wants to meet an exhibitor (or an exhibitor another exhibitor). They pick a slot from the other party's availability, the request spawns a temporary meeting Ring that holds the meeting's details, the other party accepts by offering slots or declines with a reason, and confirmed meetings land on a calendar. The meeting Ring makes both parties visible to each other for the meeting window only. The schema exists, with the exclusion constraint that stops two bookings of one slot; no endpoint does.

## Persona

Visitor (User A) requesting; exhibitor (User B) receiving on s64 and also requesting exhibitor-to-exhibitor. Gemma's auto-requests (Pro, [[S-89 Gemma AI Story|Gemma AI · S8]]) enter the same flow as requests from the visitor.

## Stories

### S1 · Request a meeting ([[Screen Index#s59|s59]])

**As a** visitor on an exhibitor's card, **I want** to pick one of their available slots and send a request, **so that** we have a time without a message thread.

Acceptance criteria:
- [ ] Slots come from the other party's availability for this event, shown in the event's timezone, only those still free; a slot taken between load and send fails cleanly and refreshes the list.
- [ ] The request carries the slot, an optional title and note; "Send request · 11:20" names the chosen slot; "Cancel" returns to s55.
- [ ] On send, a temporary meeting Ring animates in with the dashed treatment, and the request appears on [[Screen Index#s61|s61]] as "Requested".
- [ ] From Smart Match (s60) the exhibitor and a suggested slot are pre-selected; the user still confirms.

### S2 · My meetings today ([[Screen Index#s61|s61]])

**As a** visitor in event mode, **I want** today's meetings and pending requests in one list, **so that** I know where to be next.

Acceptance criteria:
- [ ] Cards show the other party, time slot, booth or room, status (requested, confirmed, declined with reason, cancelled, past).
- [ ] "Confirm" appears on a request where the other party offered slots; it picks one and confirms. "View" opens s67. "Propose a new meeting" opens s59.
- [ ] A declined request shows the reason inline and offers "Propose another time".

### S3 · Incoming meetings ([[Screen Index#s64|s64]])

**As an** exhibitor, **I want** requests grouped by Need action, Accepted and Declined, **so that** leads are handled in order.

Acceptance criteria:
- [ ] Need action lists requests with the requester's card as my meeting Ring lets me see it, the requested slot and the event.
- [ ] Accept and Decline are the only actions; a request withdrawn by the requester disappears on refetch.

### S4 · Accept by offering slots ([[Screen Index#s59|s59]])

**As an** exhibitor, **I want** to accept by confirming the requested slot or offering alternatives from my availability, **so that** the meeting gets a time we both hold.

Acceptance criteria:
- [ ] The requested slot is pre-selected; I can add up to three alternatives from my free slots.
- [ ] Accepting with exactly the requested slot confirms the meeting at once; offering alternatives sends them back and the request waits for the requester's "Confirm" (S2).
- [ ] A confirmed meeting animates onto both calendars; the meeting Ring's window becomes the meeting time plus the margin the backend sets.

### S5 · Decline with a reason ([[Screen Index#s64|s64]])

**As an** exhibitor, **I want** to decline with a short reason, **so that** the requester knows why and whether to try again.

Acceptance criteria:
- [ ] The reason is required; the requester receives a notification with it and sees it on s61 / s66.
- [ ] Declining closes the meeting Ring at once; neither party sees the other through it afterwards.

### S6 · Meetings and calendar ([[Screen Index#s66|s66]])

**As a** user, **I want** all my meetings across events as cards and in a calendar, **so that** I can plan beyond today.

Acceptance criteria:
- [ ] Cards: event, date, time slot, title, organisation, room or location; a calendar view with the same data; each card is visibly linked to its temporary Ring.
- [ ] Filters: upcoming, past, by event; ordering by start time.

### S7 · Meeting detail ([[Screen Index#s67|s67]])

**As a** participant, **I want** the agenda, shared files, directions, my badge, and the power to reschedule or cancel, **so that** the meeting goes well.

Acceptance criteria:
- [ ] Shows participants as the meeting Ring lets each see the other, agenda, shared files (`File` rows), the slot, the booth; "Directions" → s57, "Show my badge" → s34.
- [ ] "Reschedule" opens s59 as a new request referencing this meeting; the old meeting stays until the new one is confirmed. "Cancel" asks for confirmation and returns to s66 as cancelled.
- [ ] After the meeting window, the meeting Ring lapses; the keep / merge / auto-delete sheet reuses [[S-62 Post-Event Story]] S3 with `POST /rings/:id/disposition`.

### S8 · Availability slots CRUD

*From T-041 (status then: To do), merged 2026-10-27.*

Exclusion constraint already guards overlaps; map the DB error to a domain error.

*Since 2026-12-21 ([[S-20 Widgets Story|Widgets · S8]], decided by Omar Fostok): availability is not only per event. A person's available times also exist **outside any event**, and the Availability widget on a Ring shows them; it is the same availability, so a time requested through an event or through the widget is free in neither once confirmed. A request made from the widget is a meeting request like S1's (a time, an optional title and note), answered as S4 and S5 say. Not available yet.*

Screens: [[Screen Index#s59|s59]] Request a meeting · [[Screen Index#s64|s64]] Incoming meetings


### S9 · Meeting request, accept with slots, decline with reason

*From T-042 (status then: To do), merged 2026-10-27.*

Each transition `@Transactional`. Decline → notification with reason (Notifications · S7).

Screens: [[Screen Index#s59|s59]] Request a meeting · [[Screen Index#s64|s64]] Incoming meetings


### S10 · Temporary meeting Ring per meeting

*From T-043 (status then: To do), merged 2026-10-27.*

`MEETING` Ring with window = meeting time ± margin; both participants are members; disposition after.

Screens: [[Screen Index#s59|s59]] Request a meeting · [[Screen Index#s67|s67]] Meeting detail


### S11 · My meetings, calendar, detail, reschedule, cancel

*From T-044 (status then: To do), merged 2026-10-27.*

Agenda, shared files (via `File`), reschedule = new request referencing the old meeting.

Screens: [[Screen Index#s61|s61]] My meetings · [[Screen Index#s66|s66]] Meetings · [[Screen Index#s67|s67]] Meeting detail

## States and motion the design asks for

- Motion: requesting a meeting **spawns a temporary Ring** that animates in as a distinct, time-limited object, differentiated by structure (dashed), not colour (brief §8.2, signature motion 9).
- Motion: **confirmed meetings animate onto the calendar**; each meeting's temporary Ring is visibly linked to its card (brief §10).
- State: requested, confirmed, declined (with reason), cancelled, past (brief §10); need-action, accepted, declined, no requests (brief §9.2).
- Motion: accepting a Smart Match suggestion flows straight into the slot-based request (brief §8.4).

## Rules the backend already enforces

- `availability_slots` carries an exclusion constraint (`tstzrange`, `btree_gist`): two concurrent bookings of one slot cannot both commit; the loser gets a domain error, not a duplicate meeting ([[S-64 Meetings Story|Meetings · S8]]).
- `SLOT_SOURCE` records where a slot came from (`MANUAL`, `CALENDAR_SYNC`, `PACKAGE`); a revoked calendar integration removes only what it created.
- The meeting Ring (`RING_TYPE.MEETING`) cannot be created by `POST /rings` (400 `E_RING_01`); the request flow creates it with both participants as members ([[S-64 Meetings Story|Meetings · S10]]).
- The meeting Ring makes both parties visible to each other for the meeting window only, resolved on every request; a block overrides it in both directions ([[Ring Access Model]]).
- Neither party learns which Ring the other placed them in; the meeting Ring view carries no `ringId`.
- Disposition after the window is the existing `UNDECIDED → KEEP | MERGE | AUTO_DELETE` ([[F-11 Rings]]).

## Open questions

- No decision note exists. Open points:
- [[S-64 Meetings Story|Meetings · S10]] — who owns the meeting Ring (requester, receiver, or both as members of a Ring without an owner) decides who sees the disposition sheet in S7.
- [[S-64 Meetings Story|Meetings · S9]] — the margin around the meeting window and whether offering alternatives holds those slots.
- [[S-96 Notifications Story|Notifications · S7]] — the decline notification and its reason depend on it.
- [[S-64 Meetings Story|Meetings · S10]] — a meeting requested from a Ring's Availability widget has no event: which Ring it starts in, and its window, follow S10's answer.

## Log

- 2026-12-21 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-availability-outside-events` · S8: availability also exists outside events, shown by the Ring's Availability widget ([[S-20 Widgets Story|Widgets · S8]]); one availability for both; a request from the widget is a meeting request answered as S4 and S5. Decided by Omar Fostok; an open question added on S10 (a meeting with no event). New scope, waiting on product approval
- 2026-12-21 · flagged [[FR-26 Meetings Frontend Requirements]]: S8: availability also exists outside events (the Ring's Availability widget, S-20 S8); a request from the widget is a meeting request answered as S4/S5; new scope, waiting on product approval
