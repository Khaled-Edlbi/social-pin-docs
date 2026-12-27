---
id: FR-36
type: frontend-requirements
module: platform
feature: gemma
status: draft
scope: feature
screens: [s13, s60]
created: 2026-10-18
updated: 2026-10-29
tags: [frontend-requirements, frontend-requirements/draft, module/platform, layer/frontend]
---

# Gemma AI · Frontend Requirements

> ⚠ Affected by [[S-89 Gemma AI Story]] (2026-12-27): Smart Match at events is for every attendee, not only Pro (decided by Omar Fostok 2026-12-27, as S-53 S6): no upgrade prompt in place of the list; Gemma's automatic meeting requests later (2026-12-23)

> ⚠ Affected by [[S-53 Events During Story]] (2026-11-30): rewritten as S1–S7: Smart Match (S6) is open to every attendee in v1, not Pro, with Strong / Good / Weak and general reasons. The old parts moved: S8 → S3, S9 → S2, S10 → S4, S11 → S5, S12 → S7; repoint the links that name Events During · S8–S12. For /frontend

> ⚠ Affected by [[D-06 Yearly rename, old name freed, case-insensitive]] (2026-10-25): ND-06 decided, a Pin name can be changed once a year, the old name is free at once, names ignore capitals, suggestions come only from the person's own name.

**Feature:** [[F-36 Gemma AI]] · **Status:** Draft · **Story:** [[S-89 Gemma AI Story]] · **API Integration:** not yet (backend not built)

What the client needs to build the Gemma sheet, Smart Match and the inline suggestions. Nothing is available; the schema fixes the vocabulary the client will see.

## Per screen

### [[Screen Index#s13|s13]] Gemma sheet

- Needs: a session for the current context (`contextType` and the Ring, meeting or event id); the message thread; suggestion cards with an `actionType`, a target, a `status` (`AWAITING_CONFIRMATION`, `CONFIRMED`, `EXECUTED`, `REJECTED`, `FAILED`) and a reason; confirm / reject per card; "Later".
- Source today: not yet.

### [[Screen Index#s60|s60]] Smart Match

- Needs: the match list for the current event with `strength` (`STRONG` | `GOOD` | `WEAK`), `reasons`, the matched person's perspective as the user may see it, and `status` (`SUGGESTED`, `VIEWED`, `ACTED_ON`, `DISMISSED`); "Request meeting"; a Pro lock for Free accounts.
- Source today: not yet.

### Inline suggestions (s06 Pin name, Ring name, bio; no screen of their own)

- Needs: a list of candidate strings for the field being typed, each pre-checked for availability where that applies.
- Source today: not yet; the Pin-name availability check (`GET /profiles/pin-name/:pinName/availability`, owned by [[F-07 Profiles & Pin Name]]) returns no suggestions by design.

## Endpoints required

| Need | Endpoint | Available | Task / decision |
|---|---|---|---|
| Open a session, send a message, receive suggestion cards | — | ❌ | [[S-89 Gemma AI Story|Gemma AI · S7]] (needs a model / provider decision) |
| Confirm or reject an AI action | — | ❌ | [[S-89 Gemma AI Story|Gemma AI · S7]] |
| Smart Match list for an event; mark viewed / dismissed | — | ❌ | [[S-89 Gemma AI Story|Gemma AI · S8]] (blocked on Gemma AI · S7 and [[S-53 Events During Story|Events During · S8]]) |
| Auto-send meeting requests from matches (Pro) | — | ❌ | [[S-89 Gemma AI Story|Gemma AI · S8]] via [[S-64 Meetings Story|Meetings · S9]] |
| Pro gate on Smart Match and automation | — | ❌ | [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] |
| Interests feeding matchmaking | — | ❌ | [[S-92 Interests Story|Interests · S5]] |
| Pin-name suggestions | — | ❌ | [[ND-06 Pin name rules]] |

## Behaviour expectations

- Scoping: every suggestion, match and reason the client renders was already filtered by what the asking user may see; the client never fetches a matched person except through `/views`, so a person the user cannot see is a 404 there and the card must handle it.
- Confirmation: any action that changes a Ring or sends something arrives as `AWAITING_CONFIRMATION` and is executed only after the client posts a confirm; the client never performs the side effect itself.
- Refetch / realtime: refetch the session after each confirm; refetch Smart Match on entering event mode and after a request is sent. No streaming is specified.
- Caching keys: `gemma:session:{contextType}:{contextId}`; `smartMatch:{eventId}`; clear both on logout and on a Ring switch.
- Pagination / ordering: Smart Match ordered by `strength` then `score` descending; the paginated envelope `{ data, meta: { total } }` with `limit` ≤ 50 applies if the list is paginated.
- Pro: render the Smart Match entry for every user; the list for Pro only. The gate's error is not defined until Subscription (Free vs Pro) · S6.

## Error states the UI must handle

| Status | ErrorCode | Show |
|---|---|---|
| 403 | not defined yet (Pro gate, Subscription (Free vs Pro) · S6) | upgrade prompt |
| 404 | `E_RING_ACCESS_*` on `/views` for a matched person who became invisible | drop the card; one generic message |
| 409 | not defined yet | action already confirmed or executed; refetch the session |

No Gemma codes exist yet. `ErrorCode` is not on the wire until [[S-87 Error Contract Story|Error Contract · S4–S8]] ships.

## Blocked by

- [[ND-06 Pin name rules]] — the Pin-name suggestion row waits on it.
- [[S-89 Gemma AI Story|Gemma AI · S7]] is ❓ (model and provider undecided); [[S-89 Gemma AI Story|Gemma AI · S8]] is ⛔ behind it and Events During · S8.
