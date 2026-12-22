---
id: S-53
type: story
module: events
feature: events-during
status: approved
scope: feature
screens: [s53, s54, s55, s56, s57, s58, s59, s60, s61]
approvedBy: "Omar Fostok"
approvedAt: 2026-11-30
owner: "Omar Fostok"
depends: ["S-47 Event Ring Auto-creation Story"]
related: ["D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-43 An organizer sees only what the attendee gave at registration", "D-40 The bell count, the tab cross-fade and Go Pro coming soon stay", "D-45 Each attendee owns their own Event Ring", "S-45 PinCast & Nearby Story", "S-49 Events Before Story", "S-59 Exhibitor Story", "S-62 Post-Event Story", "S-64 Meetings Story", "S-69 Payments & Orders Story", "S-89 Gemma AI Story", "F-46 Event Setup & Publishing", "F-49 Exhibitors & Booths", "Ring Access Model"]
created: 2026-10-18
updated: 2026-11-30
tags: [story, story/approved, module/events, layer/business]
---

# Events During · User Story

> ⚠ Affected by [[D-68 An event may have no end date]] (2026-12-22): an event may have no end date: open until the organizer closes it; Event Ring, event mode and the visitor's code active until the person leaves or the event closes; reminders only before the opening; final report on close

> ⚠ Affected by [[D-55 One level of events only]] (2026-12-22): D-55 wording: an event is always one event; sub-events (s50, lounges, MiniEvent) cover the parts inside it, never child events with their own page, list and reports

> ⚠ Affected by [[BD-23 Events During Backend Delivery]] (2026-12-01): decided by the user 2026-12-01 while building: event mode stays inside the Event Ring's window, so before the event starts every event-mode read is 'not available' and the pass is refused; S1 and S2 do not say what the app shows before the start. 'Rules the backend already enforces' and each part's 'Today' can now cite backend main f8b2e2f (BD-23). For /pm

> ⚠ Affected by [[D-51 A lead is someone who connected or met]] (2026-11-30): what an exhibitor learns about who opened their stand is settled: a count, never a name; only connecting or meeting makes a lead (S3's open point). For /pm

**Feature:** [[F-23 Events During]] · **Status:** Approved 2026-11-30 by Omar Fostok, rewritten that day against the app as built and his decisions · **Frontend Requirements:** [[FR-23 Events During Frontend Requirements]] · **API Integration:** not yet (backend not built)

The visitor is at the venue with their Event Ring active. They need their pass at the door, the schedule, the floor map, the exhibitors and their products, people worth meeting, and a way into the lounges and sessions their ticket allows. Every list in event mode is a question to the access engine: what may this attendee see of this event, right now?

**What the app shows today** (`social_pin` `main` `4912ec8`, local, not pushed): every screen below is built, on **demo data only** (one sample event, TechSummit '26; `DemoWorld`, `SummitSession` in memory, nothing stored); no events API exists. Each part says what the app shows today.

**Not here:** what the organizer sets up (the agenda, [[F-46 Event Setup & Publishing]]; exhibitors, booths, the floor map, catalogue approval, [[F-49 Exhibitors & Booths]]); requesting and managing meetings with an exhibitor ([[S-64 Meetings Story]], linked from here, not described); what an exhibitor learns about who viewed or met them (open, with [[S-59 Exhibitor Story]] and [[D-43 An organizer sees only what the attendee gave at registration|D-43]]).

## Persona

Visitor (User A) in event mode, from *Enter event mode* (s52, s49) until *Exit*. The exhibitor (User B) sees the same hub plus their own tools ([[S-59 Exhibitor Story]]).

## Stories

### S1 · Event mode ([[Screen Index#s53|s53]])

**As a** visitor, **I want** a hub built around my Event Ring **so that** everything I need at the venue is one tap away.

Acceptance criteria:
- [ ] Entered and exited as [[S-47 Event Ring Auto-creation Story|S-47 S4]] says: *Enter event mode* makes the Event Ring the phone's active Ring; *Exit* switches back to the Ring I had before. "{event} · Event Ring active · {when}".
- [ ] The hub: my pass (S2), Schedule, Floor map (S4), Catalogue (S5), Exhibitors (S3), Smart Match (S6), Lounges (S7), My meetings at the event ([[S-64 Meetings Story]]), *Upgrade access* (S7), *Get help*.
- [ ] **No Nearby by Ring** tile in v1 ([[S-45 PinCast & Nearby Story|S-45 N10]]: the radar is later).
- [ ] Once the event ends, the hub closes and what happens next opens ([[S-62 Post-Event Story]]).

**Today:** the hub is built with its tiles, a "PRO" badge on Smart Match (a label only), the Lounges tile ("Investor lounge · with Pro", LOCKED, on a Standard pass) and a **Nearby by Ring** row that opens PinCast, against the third criterion. "Event Ring active" is a label: entering switches no Ring, and *Exit* only goes back. *Schedule* opens the Catalogue; *Get help* says "Coming soon".

### S2 · The pass ([[Screen Index#s56|s56]])

**As a** visitor at the door, **I want** a pass with a code that rotates every 60 seconds **so that** a screenshot can't be reused.

Acceptance criteria:
- [ ] The pass is the Event Ring's ([[S-47 Event Ring Auto-creation Story|S-47 S5]]): the code is requested for the Event Ring and carries my level; it **rotates every 60 s** ("Show at the gate. The code rotates every 60s."), and the next code is fetched before the current one lapses.
- [ ] Offline: the last code is shown with "may be expired" after its window; no code is made up on the phone.
- [ ] The ticket (type, order, purchased, price) and the access (days, halls, what's included and not).
- [ ] The note: "Show this pass at the gate. Your {event} Event Ring came with your registration and ends after the event, on {date}."
- [ ] *Show my badge* opens the badge ([[Screen Index#s34|s34]]) for the Event Ring.
- [ ] "Not on your pass" and its upgrade lead to S7.

**Today:** built; the code is a **fixed pattern that doesn't rotate** (the 60 s is copy only); the note as above; the ticket says "demo card"; *Show my badge* opens the default Ring's badge (no Event Ring exists); *Wallet* and *Transfer* say "Coming soon". A share icon opens an "Invite a colleague" sheet with a referral link, not in this story.

### S3 · Exhibitors ([[Screen Index#s54|s54]], [[Screen Index#s55|s55]])

**As a** visitor, **I want** the exhibitors of this event and each one's stand **so that** I can plan whom to visit.

Acceptance criteria:
- [ ] **s54:** the exhibitors the organizer added ([[F-49 Exhibitors & Booths]]), each with logo, name, field and booth; search by company, product or booth; chips; "Your Smart Matches are here" first, then everyone else; *Saved* ones on a chip. "No stand matches. Try another word or chip."
- [ ] **s55:** the exhibitor's stand as a Ring view (nothing names a Ring id or a membership): field, booth and hall, tags, about, materials, the people on the stand, *Save*.
- [ ] *Meet* and *Request a meeting* open the Meetings flow ([[S-64 Meetings Story]], s59); it is that story's, not this one's.
- [ ] Scoped by my Event Ring on the server: an attendee whose Ring has ended gets the same "not found" as a non-attendee, and the app shows "Not available for this event".
- [ ] What the exhibitor learns about who opened their stand stays open ([[S-59 Exhibitor Story]], D-43).

**Today:** both screens built on demo exhibitors; *Meet* and *Request a meeting* open a demo *Pick a slot* and *My meetings*; materials say "Coming soon"; *Keep their card* only shows a message.

### S4 · Floor map ([[Screen Index#s57|s57]])

**As a** visitor, **I want** the halls and booths on a map **so that** I can find a stand.

Acceptance criteria:
- [ ] The map shows **the halls, the booths, the entrance and my saved booths only** (decided by Omar Fostok 2026-11-30): **no "You are here", no distance, no "nearest"**, since there is no indoor positioning (as PinCast shows no distances).
- [ ] The map and booth positions come from the organizer ([[F-49 Exhibitors & Booths]]); search by booth, brand or hall; hall chips and *Saved*; tapping a booth opens s55; *List* returns to s54.
- [ ] Scoped like S3.

**Today:** built on a demo plan with halls, the entrance ("Entrance · Gate 2") and saved booths, but also a **"You are here"** marker at a fixed spot and a **"Nearest to you"** list with metres, against the first criterion.

### S5 · Catalogue ([[Screen Index#s58|s58]])

**As a** visitor, **I want** the exhibitors' products and the event's sessions in one place **so that** I find what to see.

Acceptance criteria:
- [ ] The Catalogue holds **the exhibitors' products**, shown **only once the organizer approves them** ([[F-49 Exhibitors & Booths]]), and **the event's agenda sessions** set in the Dashboard ([[F-46 Event Setup & Publishing]]) (decided by Omar Fostok 2026-11-30).
- [ ] Search; chips Everything, Exhibitors, Products, Talks; a product opens its exhibitor (s55); a session shows its day, time, room, speakers and its access (S7); *Save* a session.
- [ ] "Nothing matches. Try another word."

**Today:** built on demo products (one per booth), demo talks with *Save*, and a "Gemma picks for you" card; there is no approval notion, and the *Saved* action opens the exhibitors list.

### S6 · Smart Match ([[Screen Index#s60|s60]])

**As a** visitor, **I want** a list of people worth meeting at this event **so that** I spend my time on the right conversations.

Acceptance criteria:
- [ ] **Open to every attendee in v1, not Pro** (decided by Omar Fostok 2026-11-30); no Pro badge or lock.
- [ ] Each card: the person, their work and booth, a strength **Strong / Good / Weak** and a general reason that never names a private interest ([[S-89 Gemma AI Story|S-89 S4]]); *Request meeting* (→ [[S-64 Meetings Story]]) and *Skip*.
- [ ] Only people and exhibitors registered for this event and visible to me.

**Today:** open to anyone (the "PRO" pill is a label); the cards show a **percent** (94%, 88%, 81%) and a reason naming the interest ("You both work on AI support tools"), against the second criterion; chips Best first, Near me (sorted by metres), Free now, Exhibitors.

### S7 · Lounges, sessions and upgrades ([[Screen Index#s53|s53]], [[Screen Index#s56|s56]])

**As a** visitor, **I want** to know which lounges and sessions I can enter, and to upgrade if I want more **so that** I never walk to a locked door.

Acceptance criteria:
- [ ] Each lounge or paid session shows one of three states: **on my pass** (my ticket level includes it), **can buy** (its price), **locked** (a higher ticket level adds it). Reached **by ticket level or an upgrade only, never "with Pro"** (decided by Omar Fostok 2026-11-30; Pro is "coming soon", [[D-40 The bell count, the tab cross-fade and Go Pro coming soon stay|D-40]]).
- [ ] *Upgrade access* and "Upgrade to {level} · {price}" charge **the difference** for the higher level and pay through **the simulated checkout** until Stripe ([[D-44 Paid tickets use a simulated checkout until Stripe is connected|D-44]], [[S-69 Payments & Orders Story|S-69 S5]]); on success the state flips to on my pass without leaving event mode. In production, upgrades are not on sale until Stripe.
- [ ] The states come from the server; the app only reads them.

**Today:** the Lounges tile reads "Investor lounge · with Pro" (locked on Standard), against the first criterion; the upgrade goes through the whole booking flow (s50 → questions → s51) on the simulated checkout, charging the **full order**, not the difference, and ends on s52, leaving event mode.

## States and motion the design asks for

- Motion: entering event mode switches the active Ring with the Ring re-compose (brief §8.1). **Today:** not built.
- States: pass code countdown and expired; lounge on my pass / can buy / locked (brief §8.3); exhibitors empty and "not available for this event"; catalogue empty; the simulated checkout's paying, failed, succeeded.

## Rules the backend already enforces

- Exhibitor lists, the floor map and the catalogue are scoped by Event Ring membership, resolved on every request ([[Ring Access Model]]).
- "Not shared", "blocked" and "no such thing" are one 404 body; the app must not tell them apart.
- A Ring view never carries `ringId`, the owner's user id or the membership.
- The pass reuses the badge's token (`RingQrToken`: opaque, hashed, revocable) with a 60 s window ([[F-18 Badge & QR]]).
- Ticket-level access to sessions is data (`PackageEntitlement.featureType = MINI_EVENT_ACCESS`), so the states are read, not worked out, by the app.

## Open questions

- **Decided 2026-11-30 by Omar Fostok:** the floor map without position or distance (S4); Smart Match for every attendee and lounges by ticket level only (S6, S7); no Nearby by Ring in v1 (S1); the Catalogue's products after approval and the agenda sessions (S5); event mode and the pass as S-47 says (S1, S2).
- What an exhibitor learns about who viewed or met them: with [[S-59 Exhibitor Story]] (D-43).
- The products' and sessions' schema: no products table yet; the backend proposes it with [[F-49 Exhibitors & Booths]].
- **For the review:** the sample ticket level named "Pro" (Standard, Pro, Exhibitor team) reads like the Pro subscription; whether the event levels need other names.

## Log

- 2026-11-30 · `tickets/pm/M-05-events/F-23-events-during/S-53-rewrite-draft` · rewritten as one set of parts (S1–S7) against the app as built (`social_pin` `main` `4912ec8`, demo data) and Omar Fostok's decisions of 2026-11-30: the old task blocks S8 (exhibitors), S9 (the pass), S10 (floor map), S11 (catalogue) and S12 (lounges) folded into S3, S2, S4, S5 and S7; (1) the floor map without "You are here", distance or "nearest"; (2) Smart Match for every attendee, lounges and sessions by ticket level or upgrade only, upgrades through the simulated checkout (D-44); (3) no Nearby by Ring in v1 (S-45 N10); (4) the Catalogue holds approved products (F-49) and the agenda sessions (F-46); (5) event mode and the pass as S-47 S4 and S5; meetings linked to S-64. What the app shows today per part. `draft` for Omar Fostok's review.
- 2026-11-30 · the old part links repointed in [[S-69 Payments & Orders Story]] (S12 → S7) and [[S-37 Badge & QR Story]] (S9 → S2); flagged [[FR-23 Events During Frontend Requirements]] (the rewrite) and, for the moved part numbers, [[FD-16 Badge & QR Frontend Delivery]], [[FR-18 Badge & QR Frontend Requirements]], [[FR-24 Exhibitor Frontend Requirements]], [[FR-27 Payments & Orders Frontend Requirements]], [[FR-28 Subscription (Free vs Pro) Frontend Requirements]], [[FR-36 Gemma AI Frontend Requirements]]; for `/frontend`.
