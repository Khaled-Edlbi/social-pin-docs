---
id: S-64
type: story
module: meetings
feature: meetings
status: approved
scope: feature
screens: [s59, s61, s64, s66, s67]
approvedBy: "Omar Fostok"
approvedAt: 2026-12-27
owner: "Omar Fostok"
related: ["S-20 Widgets Story", "F-13 Widgets", "S-133 Meeting Settings Story", "S-131 Exhibitor Workspace Story", "S-96 Notifications Story", "S-89 Gemma AI Story"]
created: 2026-10-18
updated: 2026-12-27
tags: [story, story/approved, module/meetings, layer/business]
---

# Meetings · User Story

**Feature:** [[F-26 Meetings]] · **Status:** Approved 2026-12-27 by Omar Fostok (the client's MVP scope of 2026-12-23 written into S1–S11; S8 availability outside events later; earlier approved 2026-12-21 by Omar Fostok, first 2026-10-25 by khaled) · **Frontend Requirements:** [[FR-26 Meetings Frontend Requirements]] · **API Integration:** not yet (backend not built)

A visitor wants to meet an exhibitor (or an exhibitor another exhibitor). They pick a slot from the other party's availability, the request spawns a temporary meeting Ring that holds the meeting's details, the other party accepts by offering slots or declines with a reason, and confirmed meetings land on a calendar. The meeting Ring makes both parties visible to each other for the meeting window only. The schema exists, with the exclusion constraint that stops two bookings of one slot; no endpoint does.

**In the MVP** (at the client's request, 2026-12-23, decided by Omar Fostok): meetings between visitors and exhibitors and between exhibitors, at an event where the organizer has switched Meetings on ([[S-133 Meeting Settings Story|Meeting Settings · S1]]): S1 to S7 and S9 to S11. **Later:** a meeting booked from a Ring's Availability widget outside events (S8, decided by Omar Fostok, 2026-12-27) and automatic meeting requests by Gemma.

## Persona

Visitor (User A) requesting; exhibitor (User B) receiving on s64 and also requesting exhibitor-to-exhibitor. **Automatic meeting requests by Gemma are later**, not the MVP (decided by Omar Fostok, 2026-12-23); when they come, they enter the same flow as requests from the visitor ([[S-89 Gemma AI Story|Gemma AI · S8]]).

## Stories

### S1 · Request a meeting ([[Screen Index#s59|s59]])

**As a** visitor on an exhibitor's card, **I want** to pick one of their available slots and send a request, **so that** we have a time without a message thread.

Acceptance criteria:
- [ ] Slots come from the other party's availability for this event, shown in the event's timezone, only those still free; a slot taken between load and send fails cleanly and refreshes the list.
- [ ] **An exhibitor's free slots belong to the booth, not to one person**: the exhibitor sets them for its booth ([[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S4, S12]]), and a visitor requests a slot with the booth (decided by Omar Fostok, 2026-12-23).
- [ ] **Who can request whom:** a visitor requests an exhibitor; **an exhibitor requests another exhibitor only at an event where both exhibit** (decided by Omar Fostok, 2026-12-23). Only at an event whose organizer has switched Meetings on ([[S-133 Meeting Settings Story|Meeting Settings · S1]]).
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
- [ ] **Any member of the stand team can answer** a request made to the booth (decided by Omar Fostok, 2026-12-23; the stand team is [[S-131 Exhibitor Workspace Story|Exhibitor Workspace · S7]]).
- [ ] **A new request is an in-app notification** to the stand team ([[S-96 Notifications Story|Notifications · S7]]; decided by Omar Fostok, 2026-12-23).

### S4 · Accept by offering slots ([[Screen Index#s59|s59]])

**As an** exhibitor, **I want** to accept by confirming the requested slot or offering alternatives from my availability, **so that** the meeting gets a time we both hold.

Acceptance criteria:
- [ ] The requested slot is pre-selected; I can add up to three alternatives from my free slots.
- [ ] Accepting with exactly the requested slot confirms the meeting at once; offering alternatives sends them back and the request waits for the requester's "Confirm" (S2).
- [ ] **Offering other times does not hold them**: until the requester confirms one, each stays free for anyone, and **the first confirmed booking gets the slot** (decided by Omar Fostok, 2026-12-23).
- [ ] The answer, a confirmation or the times offered, is an **in-app notification** to the requester (decided by Omar Fostok, 2026-12-23).
- [ ] A confirmed meeting animates onto both calendars; the meeting Ring is live **from 15 minutes before to 15 minutes after the meeting** (S10; decided by Omar Fostok, 2026-12-23).

### S5 · Decline with a reason ([[Screen Index#s64|s64]])

**As an** exhibitor, **I want** to decline with a short reason, **so that** the requester knows why and whether to try again.

Acceptance criteria:
- [ ] The reason is required (decided by Omar Fostok, 2026-12-23); the requester receives an in-app notification with it and sees it on s61 / s66.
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
- [ ] After the meeting window, the meeting Ring lapses; the keep / merge / auto-delete sheet reuses [[S-62 Post-Event Story]] S3 with `POST /rings/:id/disposition`. **Both people own the meeting Ring and each chooses** keep, merge or delete for themselves; **a kept meeting Ring does not count in the 5-Ring limit** (decided by Omar Fostok, 2026-12-23; S10).

### S8 · Availability slots CRUD

*From T-041 (status then: To do), merged 2026-10-27.*

Exclusion constraint already guards overlaps; map the DB error to a domain error. **The exhibitor sets its own free slots for the event, and they belong to the booth**, not to one person (decided by Omar Fostok, 2026-12-23).

> **Later**, not the MVP (decided by Omar Fostok, 2026-12-27): booking a meeting from a Ring's Availability widget, outside events ([[S-20 Widgets Story|Widgets · S8]]). The paragraph below is kept for when it comes.

*Since 2026-12-21 ([[S-20 Widgets Story|Widgets · S8]], decided by Omar Fostok): availability is not only per event. A person's available times also exist **outside any event**, and the Availability widget on a Ring shows them; it is the same availability, so a time requested through an event or through the widget is free in neither once confirmed. A request made from the widget is a meeting request like S1's (a time, an optional title and note), answered as S4 and S5 say. Not available yet.*

Screens: [[Screen Index#s59|s59]] Request a meeting · [[Screen Index#s64|s64]] Incoming meetings


### S9 · Meeting request, accept with slots, decline with reason

*From T-042 (status then: To do), merged 2026-10-27.*

Each transition `@Transactional`. Decline → notification with reason (Notifications · S7). Requests and answers are **in-app notifications**; any stand team member answers for the booth; accept and decline are the only actions and a decline needs a reason; up to three other times may be offered and **none is held**: the first confirmed booking gets the slot (decided by Omar Fostok, 2026-12-23).

Screens: [[Screen Index#s59|s59]] Request a meeting · [[Screen Index#s64|s64]] Incoming meetings


### S10 · Temporary meeting Ring per meeting

*From T-043 (status then: To do), merged 2026-10-27.*

`MEETING` Ring with window = meeting time ± margin; both participants are members; disposition after.

Decided by Omar Fostok, 2026-12-23: the window is **from 15 minutes before to 15 minutes after the meeting**; **both people own the meeting Ring**, and after the window each chooses keep, merge or delete for themselves; a kept meeting Ring **does not count in the 5-Ring limit**; **a block between the two closes the meeting Ring** at once, as a decline does (S5).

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

- Answered by Omar Fostok, 2026-12-23 (the client's request): both people own the meeting Ring and each chooses its disposition (S7, S10); the window is 15 minutes before to 15 minutes after (S4, S10); offered times are not held, the first confirmed booking wins (S4, S9); requests and answers are in-app notifications ([[S-96 Notifications Story|Notifications · S7]]).
- A meeting requested from a Ring's Availability widget, with no event: later with S8 (decided by Omar Fostok, 2026-12-27); which Ring it starts in is settled when it comes.

## Log

- 2026-12-21 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-availability-outside-events` · S8: availability also exists outside events, shown by the Ring's Availability widget ([[S-20 Widgets Story|Widgets · S8]]); one availability for both; a request from the widget is a meeting request answered as S4 and S5. Decided by Omar Fostok; an open question added on S10 (a meeting with no event). New scope, waiting on product approval
- 2026-12-21 · flagged [[FR-26 Meetings Frontend Requirements]]: S8: availability also exists outside events (the Ring's Availability widget, S-20 S8); a request from the widget is a meeting request answered as S4/S5; new scope, waiting on product approval
- 2026-12-27 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-mvp` · the client's MVP scope (2026-12-23) written in, decided by Omar Fostok: meetings in the MVP, visitor with exhibitor and exhibitor with exhibitor (only at an event where both exhibit); slots belong to the booth; any stand team member answers; accept and decline only, decline with a reason; offered times not held, first confirmed booking wins; the meeting Ring live 15 minutes before to 15 minutes after, owned by both, each choosing keep, merge or delete, a kept one outside the 5-Ring limit; requests and answers in-app; a block closes the meeting Ring; Gemma's automatic requests later; S8 booking from a Ring's Availability widget outside events later (2026-12-27). Approved by Omar Fostok on his word · `/pm`
- 2026-12-27 · flagged [[FR-26 Meetings Frontend Requirements]]: client MVP scope written in (decided by Omar Fostok 2026-12-23): visitor-exhibitor and exhibitor-exhibitor (only at an event where both exhibit, Meetings switched on); slots belong to the booth; any stand team member answers; accept/decline only, decline needs a reason; offered times not held, first confirmed booking wins; meeting Ring live 15 min before to 15 min after, both own it, each chooses keep/merge/delete, a kept one outside the 5-Ring limit; requests and answers in-app; a block closes the meeting Ring; Gemma auto-requests later; S8 booking from a Ring's Availability widget outside events later (2026-12-27)
