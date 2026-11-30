---
id: S-62
type: story
module: events
feature: post-event
status: approved
scope: feature
screens: [s62]
approvedBy: "khaled"
approvedAt: 2026-10-25
owner: "khaled"
created: 2026-10-18
updated: 2026-10-29
tags: [story, story/approved, module/events, layer/business]
---

# Post-Event · User Story

> ⚠ Affected by [[D-45 Each attendee owns their own Event Ring]] (2026-11-30): each attendee owns their own Event Ring; keep, merge or let go are the attendee's as its owner, and the organizer never reads it. For /pm

> ⚠ Affected by [[S-23 Connections Story]] (2026-11-04): S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.

**Feature:** [[F-25 Post-Event]] · **Status:** Approved 2026-10-25 by khaled · **Frontend Requirements:** [[FR-25 Post-Event Frontend Requirements]] · **API Integration:** not yet (backend not built)

The event has ended and the Event Ring has lapsed. The visitor gets one screen that tells them what the event was worth (connections, meetings, scans), proposes follow-ups, and asks the one identity question a temporary Ring leaves behind: keep it, merge it into another Ring, or let it go. The disposition endpoint exists; the summary does not.

## Persona

Visitor (User A) or exhibitor (User B) after the event's `expiresAt`, arriving from a notification, from the hub, or from the event-mode exit. The same screen serves a lapsed meeting Ring with smaller numbers ([[S-64 Meetings Story]] S7).

## Stories

### S1 · Summary assembles ([[Screen Index#s62|s62]])

**As a** visitor whose event ended, **I want** a summary of connections made, meetings held and scans received, **so that** I know how I used the event.

Acceptance criteria:
- [ ] Three counters (connections, meetings, scans) for the event window, taken from the stored `EventSummary`, never recomputed on the client.
- [ ] The summary builds up from the user's activity with the continuous-build motion; reduced-motion shows the final numbers at once.
- [ ] If the summary is not computed yet, the screen shows the Ring choice (S3) with a "summary coming" placeholder; the choice is never blocked by the stats.

### S2 · Follow-up suggestions ([[Screen Index#s62|s62]])

**As a** visitor, **I want** suggested follow-ups ("Review 4 pending requests", "Thank the people you met"), **so that** the event turns into connections.

Acceptance criteria:
- [ ] "Review N" opens the accept sheet ([[Screen Index#s46|s46]]) for the pending connection requests received during the event.
- [ ] Suggestions come from Gemma over what I may see; nothing suggests a person who is not already visible to me ([[F-36 Gemma AI]]).
- [ ] "Later" dismisses without deciding; the screen can be reopened from the hub until a disposition is chosen.

### S3 · Keep, merge or let go ([[Screen Index#s62|s62]])

**As a** visitor, **I want** to choose what happens to my Event Ring, **so that** the people I met land in the Ring I want them in.

Acceptance criteria:
- [ ] Three options with the design's motion: keep (stays, loses its expiry), merge (two Rings combine into a chosen one of mine), delete (collapses out).
- [ ] Merge asks for a target Ring from `GET /rings` (my own, excluding this one); the call is `POST /rings/:id/disposition` with `disposition: MERGE` and `mergedIntoRingId`.
- [ ] "Confirm" sends one call and returns to [[Screen Index#s11|s11]]; the Ring carousel reflects the result (kept Ring now permanent, merged Ring gone, target unchanged in count until refetched).
- [ ] The choice is only offered while the Ring's disposition is `UNDECIDED`; a decided Ring reopens the summary without the sheet.

### S4 · The Ring is unreadable, still mine ([[Screen Index#s62|s62]])

**As a** visitor, **I want** the post-event screen to work even though the Event Ring has lapsed, **so that** I am not locked out of my own decision.

Acceptance criteria:
- [ ] The screen reads the Ring via `GET /rings/:id` (owner path), never via `GET /views/ring/:ringId`, which returns 404 for an expired Ring even to the owner.
- [ ] Members of the lapsed Ring see nothing from it from `expiresAt` on; the summary never shows them what they lost access to.

### S5 · Exhibitor's post-event ([[Screen Index#s62|s62]])

**As an** exhibitor, **I want** the same summary with leads instead of connections, **so that** my team can follow up.

Acceptance criteria:
- [ ] Counters read scans, meetings and leads; "Export leads" reuses [[S-59 Exhibitor Story]] S4.
- [ ] The business Ring is permanent and gets no disposition sheet; only the Event Ring does.

### S6 · Post-event summary and follow-ups

*From T-050 (status then: Blocked), merged 2026-10-27.*

Compute `EventSummary` (connections, meetings, scans); follow-up suggestions.

Screens: [[Screen Index#s62|s62]] Post-event summary

## States and motion the design asks for

- Motion: the summary **assembles from the user's event activity** (brief §8.5).
- Motion: the lifecycle choice animates keep (stays), merge (two Rings combine), delete (collapses out) (brief §8.5, signature motion 9).
- State: summary pending, summary ready, disposition undecided / decided, "Later".

## Rules the backend already enforces

- `POST /rings/:id/disposition` runs `UNDECIDED → KEEP | MERGE | AUTO_DELETE` in one transaction. `KEEP` clears the expiry and the temporary flag; `MERGE` needs another Ring of the same owner (400 `E_RING_07`), moves every active member into the target with their window and archives the source with `mergedIntoRingId`; `AUTO_DELETE` archives and sets `expiresAt` to now, leaving the purge to the retention job ([[F-11 Rings]], [[F-31 Cleanup Jobs]]).
- Owner editing ignores expiry (`assertCanAdminister`), so the choice stays possible after the event ([[Ring Access Model]]).
- The owner's "View as" of an expired Ring is 404 `E_RING_ACCESS_02`; s62 must not use it to preview.
- The backend never writes `RING_STATUS.EXPIRED`; expiry is evaluated live from the timestamps.
- `EventSummary` and `FollowUpAutomation` (unique `dedupeKey`) are modelled; nothing computes or sends them yet.

## Open questions

- No decision note exists. Open points:
- [[S-62 Post-Event Story|Post-Event · S6]] — waits on [[S-37 Badge & QR Story|Badge & QR · S19]], [[S-23 Connections Story|Connections · S19–S24]] and [[S-64 Meetings Story|Meetings · S11]]; S1 and S2.
- Who triggers the summary (a job at `expiresAt`, or the first open of s62) decides how long S1's placeholder lasts.
- Whether "delete" on s62 should read "expire" (the Screen Index note says keep / merge / expire) is copy, not behaviour: the call is `AUTO_DELETE` either way.
