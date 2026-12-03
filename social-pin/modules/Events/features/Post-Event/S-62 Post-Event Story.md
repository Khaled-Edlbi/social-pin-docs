---
id: S-62
type: story
module: events
feature: post-event
status: approved
scope: feature
screens: [s62, s16, s14, s46]
approvedBy: "Omar Fostok"
approvedAt: 2026-11-30
owner: "khaled"
depends: ["D-45 Each attendee owns their own Event Ring", "D-51 A lead is someone who connected or met"]
related: ["S-47 Event Ring Auto-creation Story", "S-53 Events During Story", "S-59 Exhibitor Story", "S-23 Connections Story", "S-64 Meetings Story", "S-18 Rings Story", "D-43 An organizer sees only what the attendee gave at registration", "Ring Access Model"]
created: 2026-10-18
updated: 2026-12-03
tags: [story, story/approved, module/events, layer/business]
---

# Post-Event · User Story

**Feature:** [[F-25 Post-Event]] · **Status:** Approved 2026-11-30 by Omar Fostok, rewritten that day against the app as built and his decisions (first approved 2026-10-25 by khaled) · **Frontend Requirements:** [[FR-25 Post-Event Frontend Requirements]] · **API Integration:** the disposition exists (`POST /rings/:id/disposition`); the recap's numbers don't

The event is over and the attendee's Event Ring has ended. They get one recap of what the event was worth, a way into the connection requests still waiting on them, and the one question a temporary Ring leaves: keep it, merge it into another Ring, or let it go. **The Event Ring is the attendee's own** ([[D-45 Each attendee owns their own Event Ring]]), so the choice is theirs alone; the organizer never reads it.

**What the app shows today** (`social_pin` `main`): the recap s62 ("Your TechSummit") is a **demo** with no call; the **"Event ended"** screen in the Rings feature is **real**: it resolves an ended temporary Ring through `POST /rings/:id/disposition`. Each part says what the app shows today.

## Persona

Visitor (User A) or exhibitor (User B) after the event has ended, arriving from the recap, from My Rings ("Decide") or from the ended Ring's own page. The same "Event ended" choice serves any ended temporary Ring, a meeting Ring too ([[S-64 Meetings Story]]).

## Stories

### S1 · The recap ([[Screen Index#s62|s62]])

**As a** visitor whose event ended, **I want** to see how I used the event **so that** I know what it was worth.

Acceptance criteria:
- [ ] "Your {event}", "{dates} · {level}".
- [ ] **The numbers, all counts** (decided by Omar Fostok 2026-11-30): **new connections**, **meetings held**, **badge scans of me**; worked out by the server, never on the phone. They never name who scanned me.
- [ ] **No certificate of attendance and no LinkedIn sharing in v1** (decided 2026-11-30).
- [ ] If the numbers aren't ready yet, the recap shows the follow-ups (S2) and the Ring choice (S3) with "Your numbers are on their way"; the choice is never held up by them.
- [ ] The numbers build up with the continuous-build motion; reduced motion shows them at once.

**Today:** a demo with four tiles (New connections 14, Meetings held 3, Badge scans of you 27, **Follow-ups suggested 5**), a **certificate of attendance** with "Download PDF" (Coming soon) and **"Share to LinkedIn"**, against the second criterion; no call is made.

### S2 · Follow-ups ([[Screen Index#s62|s62]] → [[Screen Index#s46|s46]])

**As a** visitor, **I want** the connection requests from the event that still wait on me **so that** the event turns into connections.

Acceptance criteria:
- [ ] **Only "Review N pending requests"** (decided 2026-11-30): the connection requests waiting on me from the event; it opens the accept sheet ([[Screen Index#s46|s46]], [[S-23 Connections Story|Connections · S5]]). Hidden at 0.
- [ ] **No Gemma suggestions in v1.**
- [ ] *Later* closes the recap without deciding anything; it can be opened again until the Ring is decided.

**Today:** a "Follow-ups Gemma suggests" panel ("Move 5 people from the Event Ring into Clients — they asked for your booking link.") with *Review 5*, which opens the requests list, and *Later* ("We'll remind you tomorrow"), against the second criterion.

### S3 · Keep, merge or let go ([[Screen Index#s62|s62]], "Event ended")

**As a** visitor, **I want** to decide what happens to my Event Ring **so that** the people I met land where I want them.

Acceptance criteria:
- [ ] **The recap's choice is the real "Event ended" flow**, its wording and its API, not a second choice (decided by Omar Fostok 2026-11-30): "The event for {ring} is over. Choose what happens to the Ring and the people in it."
  - **Keep it**: "It stays as a regular Ring, with no end date. Everyone in it stays."
  - **Merge into…**: "Everyone moves to another of your Rings, with the same access dates. This Ring is archived." It lists my other live Rings (not Public); with none, "You have no other Ring to merge into yet."; confirming with none chosen reads "Choose the Ring to merge into."
  - **Let it go**: "It's archived now, and everyone in it loses access."
- [ ] Nothing is picked to start with; the button reads "Choose one" until a choice is made, then *Keep it*, *Merge* or *Let it go*. *Later* leaves without deciding.
- [ ] Confirming: *Merge* asks "Merge {ring} into {target}?"; *Let it go* asks "Let {ring} go?", "…This can't be undone in the app."; *Keep it* asks nothing.
- [ ] One call: `POST /rings/:id/disposition` with `KEEP`, `MERGE` and `mergedIntoRingId`, or `AUTO_DELETE`; then the motion (keep pulses, merge slides into the target, let go collapses; a fade with reduced motion), My Rings refreshed, and "{ring} is a regular Ring now." / "{ring} merged into {target}." / "{ring} was let go."
- [ ] **The choice is the attendee's alone**, as the Ring's owner ([[D-45 Each attendee owns their own Event Ring|D-45]]); offered only while the Ring is undecided. Where it shows: the recap, My Rings ("Decide") and the ended Ring's page ("This event has ended — decide what happens").
- [ ] Whatever is chosen, the people stay in my contacts; only their access changes.

**Today:** the **"Event ended" screen is built on the real API** as above (My Rings "Decide", the Ring page's banner). The recap's own choice is a **separate demo**: "Keep it", "Merge into Clients" (a fixed target) and **"Let it expire"** (preselected); *Confirm* just goes home and nothing is saved, against the first criterion.

### S4 · My ended Ring, still mine

**As a** visitor, **I want** the choice to work after the Ring has ended **so that** I'm never locked out of my own decision.

Acceptance criteria:
- [ ] The Ring is read through the owner's path (`GET /rings/:id`), never through *View as* (`GET /views/ring/:ringId`, 404 `E_RING_ACCESS_02` once ended, even for the owner).
- [ ] The members of the ended Ring see nothing from it from its end on; the recap never shows them what they lost.
- [ ] A Ring that can no longer be decided, or is gone, reads as such: 409 `E_RING_10` (not a temporary Ring whose window has ended: kept already, or not ended yet) refreshes My Rings; a 404 leaves the screen with "This Ring is no longer available".

**Today:** built on the "Event ended" screen (the owner's Rings; `E_RING_07`, `E_RING_02`, `E_RING_10` handled).

### S5 · The exhibitor's recap ([[Screen Index#s62|s62]])

**As an** exhibitor, **I want** the same recap with my booth's numbers **so that** my team can follow up.

Acceptance criteria:
- [ ] The numbers read **scans, meetings and leads**, all counts; **leads are only who connected or met** ([[D-51 A lead is someone who connected or met|D-51]]); **Export leads** is [[S-59 Exhibitor Story|S-59 S6]]'s.
- [ ] **The business Ring gets no disposition**: it is permanent; only the member's own Event Ring is decided (S3).

**Today:** not present: the recap has no exhibitor version.

## States and motion the design asks for

- Motion: the numbers **assemble from the event activity** (brief §8.5). **Today:** not built.
- Motion: keep (stays), merge (two Rings combine), let go (collapses out) (brief §8.5, signature motion 9). **Today:** built on "Event ended" (650 ms, a fade with reduced motion).
- States: numbers on their way, numbers ready; follow-ups 0 or N; undecided, deciding, decided; no Ring to merge into; already decided; gone.

## Rules the backend already enforces

- `POST /rings/:id/disposition` runs `UNDECIDED → KEEP | MERGE | AUTO_DELETE` in one transaction: `KEEP` clears the end date and the temporary flag; `MERGE` needs another Ring of the same owner (400 `E_RING_07`), moves every active member into it with their window and archives the source; `AUTO_DELETE` archives it and ends it now. Any Ring that is not a temporary Ring whose window has ended answers 409 `E_RING_10` (a permanent Ring, the default, one not ended yet); a `MERGE` or `AUTO_DELETE` can still be changed while the Ring stays temporary, only a `KEEP` closes the choice.
- Owner editing ignores the end date (`assertCanAdminister`), so the choice stays possible after the event ([[Ring Access Model]]).
- The owner's *View as* of an ended Ring is 404 `E_RING_ACCESS_02`.
- `EventSummary` is modelled; nothing works out the numbers yet.

## Open questions

- **Decided 2026-11-30 by Omar Fostok:** the recap's choice is the real "Event ended" flow (S3); no certificate and no LinkedIn in v1 (S1); follow-ups only "Review N pending requests", no Gemma (S2); the numbers as counts, the exhibitor's leads per D-51, no disposition for the business Ring (S1, S5).
- What starts the numbers (a job at the event's end, or the first open of the recap) decides how long "on their way" lasts.

## Log

- 2026-11-30 · `tickets/pm/M-05-events/F-25-post-event/S-62-rewrite-draft` · rewritten as one set of parts (S1–S5) against the app as built (`social_pin` `main`: the demo recap s62 and the real "Event ended" screen on `POST /rings/:id/disposition`) and Omar Fostok's decisions of 2026-11-30: the old task block S6 (the summary and follow-ups) folded into S1 and S2; (1) the recap's Keep / Merge / Let go is the real "Event ended" flow with its wording and API; (2) no certificate and no LinkedIn in v1; (3) follow-ups only "Review N pending requests", opening s46, no Gemma; (4) the numbers as counts; for an exhibitor scans, meetings and leads (D-51), "Export leads" from S-59, no disposition for the business Ring; the choice the attendee's alone (D-45). What the app shows today per part. Cleared the D-45 and S-23 flags (S-23's part numbers: the accept sheet is Connections · S5). Back to `draft` for Omar Fostok's review.
- 2026-11-30 · [[F-25 Post-Event]]'s *Decisions* list written (D-45, D-51), its D-45 flag cleared; flagged [[FR-25 Post-Event Frontend Requirements]] (its S-59 and S-23 flags are `/frontend`'s to clear).
- 2026-12-03 · `tickets/pm/M-05-events/F-25-post-event/S-62-e-ring-10-fixed` · per the [[FR-25 Post-Event Frontend Requirements]] flag (backend review, `main` `f8b2e2f`): 409 `E_RING_10` corrected in S4 and *Rules the backend already enforces*: it answers any Ring that is not a temporary Ring whose window has ended, not "already decided"; a `MERGE` or `AUTO_DELETE` can still be changed while the Ring stays temporary, only a `KEEP` closes the choice. What the user sees is unchanged (My Rings refreshes), so the story stays `approved`. The FR-25 flag cleared.
