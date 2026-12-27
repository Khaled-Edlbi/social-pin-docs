---
id: FR-36
type: frontend-requirements
module: platform
feature: gemma
status: draft
scope: feature
screens: [s13, s60]
created: 2026-10-18
updated: 2026-12-27
tags: [frontend-requirements, frontend-requirements/draft, module/platform, layer/frontend]
---

# Gemma AI · Frontend Requirements

> ⚠ Affected by [[D-06 Yearly rename, old name freed, case-insensitive]] (2026-10-25): ND-06 decided, a Pin name can be changed once a year, the old name is free at once, names ignore capitals, suggestions come only from the person's own name.

**Feature:** [[F-36 Gemma AI]] · **Status:** Draft · **Story:** [[S-89 Gemma AI Story]] · **API Integration:** not yet (backend not built)

What the client needs to build the Gemma sheet, Smart Match and the inline suggestions. Nothing is available; the schema fixes the vocabulary the client will see.

**Smart Match at events is for every attendee, Free or Pro** (decided by Omar Fostok 2026-12-27, [[S-89 Gemma AI Story|S-89]] S4 and S8, as [[S-53 Events During Story|Events During · S6]]): no Pro lock and no upgrade prompt in place of the list. **Gemma's automatic meeting requests are later** (decided by Omar Fostok 2026-12-23, S-89 S5): this list asks nothing for them now.

## Per screen

### [[Screen Index#s13|s13]] Gemma sheet

- Needs: a session for the current context (`contextType` and the Ring, meeting or event id); the message thread; suggestion cards with an `actionType`, a target, a `status` (`AWAITING_CONFIRMATION`, `CONFIRMED`, `EXECUTED`, `REJECTED`, `FAILED`) and a reason; confirm / reject per card; "Later".
- Source today: not yet.

### [[Screen Index#s60|s60]] Smart Match

- Needs: the match list for the current event with `strength` (`STRONG` | `GOOD` | `WEAK`), `reasons`, the matched person's perspective as the user may see it, and `status` (`SUGGESTED`, `VIEWED`, `ACTED_ON`, `DISMISSED`); "Request meeting", which opens the meeting request at the event ([[FR-26 Meetings Frontend Requirements|FR-26]]). The list is for every attendee: no Pro lock, no upgrade prompt.
- States: empty (not in an event), loading, list.
- Source today: not yet.

### Inline suggestions (s06 Pin name, Ring name, bio; no screen of their own)

- Needs: a list of candidate strings for the field being typed, each pre-checked for availability where that applies.
- Source today: not yet; the Pin-name availability check (`GET /profiles/pin-name/:pinName/availability`, owned by [[F-07 Profiles & Pin Name]]) returns no suggestions by design.

## Endpoints required

| Need | Endpoint | Available | Task / decision |
|---|---|---|---|
| Open a session, send a message, receive suggestion cards | — | ❌ | [[S-89 Gemma AI Story|Gemma AI · S7]] (needs a model / provider decision) |
| Confirm or reject an AI action | — | ❌ | [[S-89 Gemma AI Story|Gemma AI · S7]] |
| Smart Match list for an event, for every attendee; mark viewed / dismissed | — | ❌ | [[S-89 Gemma AI Story|Gemma AI · S4, S8]] (blocked on Gemma AI · S7 and [[S-53 Events During Story|Events During · S6]]) |
| Auto-send meeting requests from matches (Pro) | — | ❌ **later** (decided by Omar Fostok 2026-12-23): not asked for now | [[S-89 Gemma AI Story|Gemma AI · S5, S8]] via [[S-64 Meetings Story|Meetings · S9]] |
| Pro gate on automation only (Smart Match is not gated since 2026-12-27); later, with the automatic requests | — | ❌ | [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] |
| Interests feeding matchmaking | — | ❌ | [[S-92 Interests Story|Interests · S5]] |
| Pin-name suggestions | — | ❌ | [[ND-06 Pin name rules]] |

## Behaviour expectations

- Scoping: every suggestion, match and reason the client renders was already filtered by what the asking user may see; the client never fetches a matched person except through `/views`, so a person the user cannot see is a 404 there and the card must handle it.
- Confirmation: any action that changes a Ring or sends something arrives as `AWAITING_CONFIRMATION` and is executed only after the client posts a confirm; the client never performs the side effect itself.
- Refetch / realtime: refetch the session after each confirm; refetch Smart Match on entering event mode and after a request is sent. No streaming is specified.
- Caching keys: `gemma:session:{contextType}:{contextId}`; `smartMatch:{eventId}`; clear both on logout and on a Ring switch.
- Pagination / ordering: Smart Match ordered by `strength` then `score` descending; the paginated envelope `{ data, meta: { total } }` with `limit` ≤ 50 applies if the list is paginated.
- Pro: the Smart Match entry and the list for every attendee, Free or Pro (2026-12-27); no Pro gate on the client's Smart Match path. The gate on automation comes later with it.

## Error states the UI must handle

| Status | ErrorCode | Show |
|---|---|---|
| 404 | `E_RING_ACCESS_*` on `/views` for a matched person who became invisible | drop the card; one generic message |
| 409 | not defined yet | action already confirmed or executed; refetch the session |

No Gemma codes exist yet. `ErrorCode` is not on the wire until [[S-87 Error Contract Story|Error Contract · S4–S8]] ships.

## Blocked by

- [[ND-06 Pin name rules]] — the Pin-name suggestion row waits on it.
- [[S-89 Gemma AI Story|Gemma AI · S7]] is ❓ (model and provider undecided); [[S-89 Gemma AI Story|Gemma AI · S8]] is ⛔ behind it and Events During · S6.

## Log

- 2026-12-27 · brought to the changed S-89 (decided by Omar Fostok): Smart Match at events is for every attendee, so the Pro lock, the upgrade prompt and the 403 Pro-gate row on Smart Match are gone; Gemma's automatic meeting requests are marked later (2026-12-23); the Events During links repointed from S8 to S6. The S-89 flag cleared, and with it the S-53 flag of 2026-11-30 (same change). Stays draft: S-89 is a draft and S7's model is undecided · `/frontend`
