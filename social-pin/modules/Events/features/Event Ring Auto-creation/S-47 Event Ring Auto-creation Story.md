---
id: S-47
type: story
module: events
feature: event-ring-auto
status: approved
scope: feature
screens: [s52, s16, s53, s56]
approvedBy: "Omar Fostok"
approvedAt: 2026-11-30
owner: "Omar Fostok"
depends: ["D-45 Each attendee owns their own Event Ring", "D-44 Paid tickets use a simulated checkout until Stripe is connected"]
related: ["S-49 Events Before Story", "S-53 Events During Story", "S-62 Post-Event Story", "S-69 Payments & Orders Story", "F-46 Event Setup & Publishing", "D-43 An organizer sees only what the attendee gave at registration", "Ring Access Model"]
created: 2026-10-18
updated: 2026-11-30
tags: [story, story/approved, module/events, layer/business]
---

# Event Ring Auto-creation · User Story

> ⚠ Affected by [[D-68 An event may have no end date]] (2026-12-22): an event may have no end date: open until the organizer closes it; Event Ring, event mode and the visitor's code active until the person leaves or the event closes; reminders only before the opening; final report on close

> ⚠ Affected by [[D-55 One level of events only]] (2026-12-22): D-55: one level of events only (ND-55 option 1): no parent or child events, no pass across events; repetition is a recurring series, a festival is one event with an agenda

> ⚠ Affected by [[BD-21 Event Ring Auto-creation Backend Delivery]] (2026-12-01): S1 shipped for a free RSVP on backend main 01de38d (local, not pushed): the attendee's own temporary EVENT Ring, the event's dates, named "{event} Event Ring" (" (2)", " (3)" on a name the owner already uses, kept on the user's word 2026-12-01), the organizer never a member and not read; one registration, one Ring. After a succeeded payment: not built (BD-27). Registrations made before it have no Ring (no backfill). For /pm

> ⚠ Affected by [[FR-21 Event Ring Auto-creation Frontend Requirements]] (2026-11-30): the backend's review: POST /rings refuses EVENT with 400 E_RING_11, not E_RING_01 (the 409 name clash; split on backend main 2026-11-11, cbe617c). S1's fifth criterion and the first line of Rules the backend already enforces. For /pm

> ⚠ Affected by [[D-52 Each stand team member gets their own Event Ring and pass]] (2026-11-30): a stand team member registered as an exhibitor gets their own Event Ring and pass like any attendee, level "Exhibitor · {company}", with no ticket and no payment (S1's persona and what D-45 left open). For /pm

**Feature:** [[F-21 Event Ring Auto-creation]] · **Status:** Approved 2026-11-30 by Omar Fostok, rewritten that day against the app as built and his decisions (first approved 2026-10-25 by khaled) · **Frontend Requirements:** [[FR-21 Event Ring Auto-creation Frontend Requirements]] · **API Integration:** not yet (backend not built)

A visitor has just registered for an event. Registering doesn't end in a receipt but in a new Ring: an **Event Ring of their own**, for the event's dates, which is how they show themselves at the event. "Entering" the event means switching to it. This story covers the moment the Ring is made, where it shows up, and switching to it.

**Who owns it** ([[D-45 Each attendee owns their own Event Ring]]): the attendee. The event and its organizer are tied to the attendee by the **registration** (`EventParticipant`), never by membership of the attendee's Ring, so the organizer never reads it ([[D-43 An organizer sees only what the attendee gave at registration]]). The event itself is set up in the Dashboard ([[F-46 Event Setup & Publishing]]).

**What the app shows today** (`social_pin` `main`, demo data, no events endpoint): s52, event mode (s53) and the pass (s56) are built on one sample event; nothing creates a real Event Ring, and the app's state is kept in memory only. The latest of it, `4432a60` (2026-11-30: s52 without the referral link, the pass no longer saying scanning grants the Ring), is on the local `main` and not pushed yet. Each part says what the app shows today.

## Persona

Visitor (User A) at the end of registration ([[S-49 Events Before Story]]: s50 → s51 → s52). What exhibitors' stand teams get is still open ([[D-45 Each attendee owns their own Event Ring|D-45]], *Still open*); the organizer has no screen here.

## Stories

### S1 · The Ring is made at registration

**As a** visitor, **I want** my registration to give me an Event Ring of my own **so that** the event becomes part of how I show myself.

Acceptance criteria:
- [ ] The Ring is made **in the registration**: after a free RSVP, or after a **succeeded** payment, simulated or real ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]). A pending or failed payment makes no Ring.
- [ ] It is a temporary `EVENT` Ring **owned by me**; its window is the event's dates; its card is my event-only view of myself.
- [ ] The registration (`EventParticipant`) points at it; the organizer is never a member of it and reads nothing of it (D-43, D-45).
- [ ] **Scanning the pass never makes the Ring** (decided by Omar Fostok 2026-11-11): it already exists from the registration.
- [ ] The app never makes it itself: `POST /rings` refuses `EVENT` (400 `E_RING_01`).
- [ ] One registration, one Ring: registering twice doesn't make two.

**Today:** nothing makes a Ring; the demo treats the visitor as registered (on Standard) from the start.

### S2 · You're registered ([[Screen Index#s52|s52]])

**As a** visitor who just registered, **I want** to see my new Event Ring **so that** I know my ticket is a Ring of mine, not a PDF.

Acceptance criteria:
- [ ] "You're registered", the Ring ("{event} Event Ring"), my level, my badge number, the event's dates and venue, and **"Your Event Ring ends after the event."**
- [ ] Two buttons only: **Enter event mode** (→ [[Screen Index#s53|s53]], S4) and **See it in my Ring hub** (→ [[Screen Index#s16|s16]], S3). **No referral link** (removed 2026-11-30).
- [ ] Reached only from a free RSVP or a succeeded payment; leaving it never goes back to the purchase screens.
- [ ] If the Ring can't be read yet, "Setting up your Ring…" until it can; s52 is never shown empty.

**Today:** built as above (`4432a60`) on demo data: the badge number is fixed; there is no "Setting up your Ring…" state.

### S3 · In my Ring hub ([[Screen Index#s16|s16]])

**As a** visitor, **I want** the Event Ring in My Rings with the event's dates **so that** I can find it and manage it like any Ring of mine.

Acceptance criteria:
- [ ] Listed by `GET /rings` as mine, `type = EVENT`, temporary, with the event's window; never my default Ring.
- [ ] Drawn as temporary everywhere it shows (hub, switcher, badge), by its shape, not its colour.
- [ ] *View as* works while the event is on; after its end the Ring reads "This event has ended" with what happens next ([[S-62 Post-Event Story]]: keep, merge or let it go, mine as its owner).

**Today:** My Rings can mark an `EVENT` Ring, but none exists, so none is listed.

### S4 · Enter and exit event mode ([[Screen Index#s53|s53]])

**As a** visitor, **I want** "Enter event mode" to make the Event Ring my active Ring **so that** my badge, nearby-by-Ring and what I show are the event's.

Acceptance criteria:
- [ ] **Enter event mode** switches the phone's **active Ring** to the Event Ring (confirmed by Omar Fostok 2026-11-30); s53 reads "{event} · Event Ring active". Nothing is written to the server.
- [ ] **Exit** switches the active Ring back to the one I had before, and leaves event mode.
- [ ] Not offered until the Ring exists (S2's pending state).
- [ ] The switch uses the Ring re-compose motion; reduced motion: a fade.

**Today:** s53 is built and reads "Event Ring active", but entering doesn't switch the active Ring and *Exit* only goes back; no Ring changes.

### S5 · The pass is the Event Ring's ([[Screen Index#s56|s56]])

**As a** visitor, **I want** my pass to belong to my Event Ring **so that** a scan at the door reaches my event self and nothing else.

Acceptance criteria:
- [ ] The rotating code ("The code rotates every 60s") is for the Event Ring, never the default Ring ([[S-53 Events During Story]]).
- [ ] The pass says the Ring came with the registration: "Your {event} Event Ring came with your registration and ends after the event, on {date}." It never says scanning grants the Ring.
- [ ] Not shown before the Ring exists (S2's pending state).

**Today:** built on demo data with the line above (`4432a60`); the code is a sample.

### S6 · What others learn ([[Screen Index#s53|s53]])

**As a** visitor in event mode, **I want** others to see my event self without learning my Rings **so that** the Ring model stays mine.

Acceptance criteria:
- [ ] Nothing shown to another attendee, an exhibitor or the organizer names a Ring id or a membership; what they see of me is a Ring view.
- [ ] The organizer sees only what I gave at registration (D-43); never my Event Ring.
- [ ] Lists in event mode are worked out by the server on every request; the app keeps nothing past the event's end.

**Today:** on demo data only; nothing is read from a server.

## States and motion the design asks for

- Motion: the **Event Ring joining the Ring carousel** after registering (brief §7.3); reduced motion: a fade. **Today:** not built; s52 fades in.
- Motion: entering event mode uses the **Ring re-compose** motion (brief §8.1). **Today:** not built.
- States: setting up the Ring, registered, event mode on, ended (after the event, [[S-62 Post-Event Story]]).

## Rules the backend already enforces

- `POST /rings` refuses `type = EVENT` with 400 `E_RING_01`: only the registration will make the Ring (S1).
- Access is checked on every request against now, the Ring's window and the membership's alike; at its end the Ring can't be read ([[Ring Access Model]]).
- The owner's *View as* of an ended Ring is 404 `E_RING_ACCESS_02`; the post-event screen doesn't rely on it.
- An owner can still edit an ended Ring, so keep, merge or let go stay possible after the event ([[F-11 Rings]]).
- A viewer never learns which Ring they're in (`RingProfileViewEntity` has no `ringId`).

## Open questions

- **Decided 2026-11-30:** the attendee owns the Event Ring, made at registration ([[D-45 Each attendee owns their own Event Ring]]); free RSVP and the simulated checkout ([[D-44 Paid tickets use a simulated checkout until Stripe is connected]]); the organizer sees only the registration ([[D-43 An organizer sees only what the attendee gave at registration]]).
- What exhibitors' stand teams get: with the Exhibitor story (D-45, *Still open*).
- How long "Setting up your Ring…" can last depends on whether the Ring is made with the order or when the payment succeeds ([[S-69 Payments & Orders Story]]).

## Log

- 2026-11-11 · `tickets/pm/M-05-events/F-21-event-ring-auto/S-47-design-nov-2026` · the Nov 2026 design's s56 "Scanning this pass grants your Event Ring" refused, decided by Omar Fostok: the Ring is made in the registration; a for-the-designer line added. The story stayed approved
- 2026-11-30 · `tickets/pm/M-05-events/F-21-event-ring-auto/S-47-rewrite-draft` · rewritten as one set of parts (S1–S6) against the app as built (`social_pin` `main`, demo data; `4432a60` local, not pushed) and the decisions of 2026-11-30: the old task block S6 folded into S1; the attendee owns the Ring (D-45); made at registration after a free RSVP or a succeeded payment, simulated or real (D-44), never by scanning the pass (2026-11-11); s52 without the referral link (removed 2026-11-30) and with "Your Event Ring ends after the event."; Enter event mode switches the active Ring and Exit switches back (confirmed 2026-11-30); the event set up in the Dashboard (F-46); what the app shows today per part. The D-45 flag cleared. Back to `draft` for Omar Fostok's review.
- 2026-11-30 · F-21's *Decisions* list written (D-44, D-45); its D-44 and D-45 flags cleared.
