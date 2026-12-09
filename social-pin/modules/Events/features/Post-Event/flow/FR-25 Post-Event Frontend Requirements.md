---
id: FR-25
type: frontend-requirements
module: events
feature: post-event
status: approved
scope: feature
screens: [s62, s16, s14, s46]
approvedBy: "khaled"
approvedAt: 2026-12-03
owner: "Omar Fostok"
depends: ["S-62 Post-Event Story"]
affects: ["BD-25 Post-Event Backend Delivery"]
related: ["D-45 Each attendee owns their own Event Ring", "D-51 A lead is someone who connected or met", "FR-11 Rings Frontend Requirements", "FR-14 Connections Frontend Requirements", "FR-21 Event Ring Auto-creation Frontend Requirements", "FR-24 Exhibitor Frontend Requirements", "BI-08 Rings Backend Integration", "S-23 Connections Story", "S-59 Exhibitor Story"]
created: 2026-10-18
updated: 2026-12-09
tags: [frontend-requirements, frontend-requirements/approved, module/events, layer/frontend]
---

# 📨 Post-Event · Frontend Requirements

**Feature:** [[F-25 Post-Event]] · **Status:** Approved by the backend 2026-12-03 (three contract lines corrected, see *Log*) · **Story:** [[S-62 Post-Event Story]] (approved 2026-11-30) · **API Integration:** the disposition ✅ ([[BI-08 Rings Backend Integration|BI-08]]); the recap's numbers and the event's follow-ups ✅ ([[BI-28 Post-Event Backend Integration|BI-28]], 2026-12-03); the leads export ✅ ([[BI-27 Exhibitor Backend Integration|BI-27]]) · **Delivery:** [[FD-29 Post-Event Frontend Delivery]] (done @ `24ebbfd` on the API, S1, S2, S3, S5; S3, S4's "Event ended" since `bf5b5ae`, 2026-12-09)

What the client needs from the backend to build every part of [[S-62 Post-Event Story]], S1 to S5, and whether each need is met today. **Rewritten 2026-11-30** from the approved story and Omar Fostok's decisions of that day.

**Three rules that shape every row below:**

1. **Counts from the server, never worked out on the phone** (S1, S5): the recap's numbers come from the stored event summary; none of them names a person.
2. **One choice, the real one** (S3): the recap's Keep / Merge / Let go is the "Event ended" flow and its call, the attendee's alone ([[D-45 Each attendee owns their own Event Ring|D-45]]), read through the owner's path, never *View as*.
3. **Only what v1 has** (S1, S2): no certificate, no LinkedIn, no Gemma suggestions.

## Per screen

### [[Screen Index#s62|s62]] The recap (S1, S5)

- `GET /events/:id/summary` ✅ → `{ status: PENDING|READY, newConnections, meetingsHeld, badgeScansOfMe, pendingRequests }` for the attendee; for an exhibitor of the event also `{ booth: { scans, meetings, leads } }`, **leads only who connected or met** ([[D-51 A lead is someone who connected or met|D-51]]). All counts, from the stored `EventSummary`; never names.
- "Your {event}", "{dates} · {level}"; **three tiles**: New connections, Meetings held, Badge scans of you; for an exhibitor: Scans, Meetings, Leads, with *Export leads* ([[FR-24 Exhibitor Frontend Requirements|FR-24]]'s `…/leads.csv`).
- `PENDING`: "Your numbers are on their way"; the follow-ups and the Ring choice still show (S2, S3).
- No certificate, no "Download PDF", no "Share to LinkedIn".

### [[Screen Index#s62|s62]] → [[Screen Index#s46|s46]] Follow-ups (S2)

- Only the connection requests **from the event** still waiting on me: `pendingRequests` above, and the list `GET /connections/requests?direction=incoming&eventId=` ✅ (the event filter on [[FR-14 Connections Frontend Requirements|FR-14]]'s incoming requests; a request counts for the event only when sent from event mode with `eventId`, [[BI-28 Post-Event Backend Integration|BI-28]]).
- "Waiting on you", "{count} people from the event asked to connect…", *Review* → the accept sheet ([[Screen Index#s46|s46]], [[S-23 Connections Story|Connections · S5]]). Hidden at 0. *Later* closes without deciding. No Gemma suggestion.

### [[Screen Index#s62|s62]], "Event ended" Keep, merge or let go (S3, S4)

- **The real flow** ([[FR-11 Rings Frontend Requirements|FR-11]]): "Keep it", "Merge into…", "Let it go", nothing picked to start with; the merge targets from `GET /rings` ✅ (my other live Rings, not Public); the confirmations; `POST /rings/:id/disposition` ✅ with `{ disposition: KEEP }`, `{ disposition: MERGE, mergedIntoRingId }` or `{ disposition: AUTO_DELETE }`; then the motion, `GET /rings` refreshed, the message.
- The recap's choice **calls the same disposition** for the attendee's Event Ring (`eventRingId` from [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]]); no second choice.
- **Read through the owner's path:** `GET /rings/:id` ✅; never `GET /views/ring/:ringId` (404 `E_RING_ACCESS_02` once ended).
- Offered only while the Ring is undecided: `isTemporary`, `disposition: UNDECIDED` and `expiresAt` past, on `GET /rings` / `GET /rings/:id` ✅ ([[BI-08 Rings Backend Integration|BI-08]]; there is no `dispositionPending` field); where it shows: the recap, My Rings "Decide", the Ring page's banner.
- **The business Ring gets no choice** (S5): only the member's own Event Ring.

## Endpoints required

| Need | Endpoint | Available | Story part / decision |
|---|---|---|---|
| The recap's counts from the stored event summary; the exhibitor's scans, meetings, leads | `GET /events/:id/summary` | ✅ | S1, S5 · D-51 |
| The event's pending connection requests | `GET /connections/requests?direction=incoming&eventId=` | ✅ | S2 · [[FR-14 Connections Frontend Requirements\|FR-14]] |
| Accept into a Ring | [[FR-14 Connections Frontend Requirements\|FR-14]]'s accept | ✅ | S2 · s46 |
| The owner's read of an ended Ring | `GET /rings/:id` | ✅ | S3, S4 |
| Merge targets | `GET /rings` | ✅ | S3 |
| Keep, merge or let go | `POST /rings/:id/disposition` | ✅ | S3 · D-45 · [[BI-08 Rings Backend Integration\|BI-08]] |
| Export leads (exhibitor) | [[FR-24 Exhibitor Frontend Requirements\|FR-24]]'s `…/leads.csv` | ❌ | S5 · D-51 |

## Behaviour expectations

- **When the recap opens:** after the Event Ring's end, from My Rings "Decide", the Ring page's banner, or the "event ended" notification once [[F-39 Notifications]] exist.
- **Refetch:** the summary on open and while `PENDING` (on focus, not polled); `GET /rings` after a disposition.
- **Caching keys:** `event:{id}:summary`, `rings:list`, `ring:{id}`; `ringView:{id}` never used here.
- **Never:** work out a count on the phone; name who scanned me; call *View as* for an ended Ring; offer a disposition for the business Ring; show a certificate, LinkedIn or a Gemma suggestion.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]]) for the new routes; the disposition's codes are on it.

| Status | ErrorCode | Where | Show |
|---|---|---|---|
| 400 | `E_RING_07` | merge | "That Ring can't take them. Choose another of your Rings."; Merge stays picked, the target cleared |
| 404 | `E_RING_02` | the disposition, the owner's read | "This Ring is no longer available"; My Rings refreshes |
| 409 | `E_RING_10` | the disposition | not a temporary Ring whose window has ended (kept already, or not ended yet; a MERGE or AUTO_DELETE can still be changed while the Ring stays temporary): refresh My Rings, the standard message |
| 404 | `E_EVENT_01` | the summary | the recap without numbers; the Ring choice still works |
| 401 | `E_AUTH_04` | all | sign in again |

## Blocked by

- [[BD-25 Post-Event Backend Delivery|BD-25]]: `GET /events/:id/summary` and the stored `EventSummary`.
- [[FR-14 Connections Frontend Requirements|FR-14]]: the event filter on incoming requests.
- [[FR-21 Event Ring Auto-creation Frontend Requirements|FR-21]]: a real Event Ring to decide; [[FR-24 Exhibitor Frontend Requirements|FR-24]]: the leads export.
- [[S-87 Error Contract Story|Error Contract · S4–S8]]: the new codes are by status until then.

## Sign-off

- Approved by: khaled · on: 2026-12-03

## Log

- 2026-11-30 · `tickets/frontend/M-05-events/F-25-post-event/FR-25-rewrite-ready` · rewritten from [[S-62 Post-Event Story]] (approved 2026-11-30) and Omar Fostok's decisions: the recap's three counts (new connections, meetings held, badge scans of me; the exhibitor's scans, meetings and leads, D-51) from the stored event summary; the follow-up only the event's pending connection requests, opening s46; the Event Ring choice the real "Event ended" flow on `POST /rings/:id/disposition`, the attendee's alone (D-45), read through `GET /rings/:id`; no choice for the business Ring; no certificate, LinkedIn or Gemma. The old lines and the links to the old Post-Event · S6, S-59 · S4 and Connections · S19–S24 dropped; its three flags cleared (S-62, S-59, S-23). Set `ready` (📨) on Omar Fostok's word for the backend's review; flagged [[BD-25 Post-Event Backend Delivery]]
- 2026-12-03 · `tickets/backend/M-05-events/F-25-post-event/FR-25-accepted` · backend review of the `ready` list against [[S-62 Post-Event Story]] (approved 2026-11-30, S1–S5), D-45, D-51 and backend `main` `f8b2e2f`: `ready` → `approved` by khaled. Every ask matches the story and the decisions; the ✅ rows exist on `main` (`POST /rings/:id/disposition` with `KEEP` / `MERGE` + `mergedIntoRingId` / `AUTO_DELETE`, `GET /rings`, `GET /rings/:id`, `GET /connections/requests?direction=incoming`, `eventRingId` on the registration and the event detail) and the ❌ rows are still to build (`GET /events/:id/summary`: `EventSummary` is modelled, `metrics` JSON per event and user, nothing writes it; the `eventId` filter: a request carries only `source: EVENT` today, not which event). Three contract lines corrected: (1) the choice's gate is `isTemporary`, `disposition: UNDECIDED` and `expiresAt` past, as [[BI-08 Rings Backend Integration|BI-08]] says; there is no `dispositionPending` field; (2) `E_EVENT_01` is not proposed: it exists, 404 for an event nobody can open, and the summary reuses it; (3) 409 `E_RING_10` means not a temporary Ring whose window has ended, not "already decided": a `MERGE` or `AUTO_DELETE` can still be changed while the Ring stays temporary, only a `KEEP` closes it. For `/frontend`, outside the rows: the error body already carries `errorCode` (camelCase, on `main` since `70068f3`), so *Error states* can branch on it for every route now; and a lapsed access token is a plain 401 with no code, `E_AUTH_04` is the refresh token's. [[BD-25 Post-Event Backend Delivery]] → `in-progress`; flagged [[S-62 Post-Event Story]] (`E_RING_10`'s meaning).
