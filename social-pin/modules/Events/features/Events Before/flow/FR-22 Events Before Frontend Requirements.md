---
id: FR-22
type: frontend-requirements
module: events
feature: events-before
status: draft
scope: feature
screens: [s48, s49, s50, s51, s52]
created: 2026-10-18
updated: 2026-10-29
tags: [frontend-requirements, frontend-requirements/draft, module/events, layer/frontend]
---

# Events Before · Frontend Requirements

> ⚠ Affected by [[S-49 Events Before Story]] (2026-11-30): still a draft, with Omar Fostok's decisions: S4 team booking in v1 (one payment, an invitation per teammate, who answers the questions themselves); S7 one checkout, no method choice, no codes; S6 a free RSVP makes no order. For /frontend, once it is approved

> ⚠ Affected by [[S-49 Events Before Story]] (2026-11-30): rewritten as a draft for Omar Fostok's review, as one set of parts S1–S8 against the app as built: S4 booking for my team and S5 the organizer's questions are new; free events as RSVP and the simulated checkout on development and staging, not on sale in production (D-44); interests never pre-filled (S-89); the organizer's side is in the Dashboard (F-46, F-47). For /frontend, once it is approved

> ⚠ Affected by [[S-23 Connections Story]] (2026-11-04): S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.

> ⚠ Affected by [[D-07 Stripe for all four flows]] (2026-10-21): the payment provider is Stripe; s51 is its hosted checkout. Which methods it offers is still open ([[S-69 Payments & Orders Story]] S2).

**Feature:** [[F-22 Events Before]] · **Status:** Draft · **Story:** [[S-49 Events Before Story]] · **API Integration:** not yet (backend not built)

What the client needs to build the events tab, landing page, ticket selection, payment and confirmation, and whether each need is met today. Nothing event-specific is available; the schema is complete.

## Per screen

### [[Screen Index#s48|s48]] Events tab

- Needs: paginated events with `name`, cover, `startsAt` / `endsAt`, location name and city, my participation flag, "contacts going" count and avatars; filters by date range, location and contacts-going; separate "my events" list.
- Source today: not yet ([[S-49 Events Before Story|Events Before · S7]]).

### [[Screen Index#s49|s49]] Event landing

- Needs: event detail with description, cover, location (coordinates for the map, `timezone`), schedule, mini-events, lounges, exhibitor preview, my participation and package, capacity summary for the CTA.
- Source today: not yet (Events Before · S7 for detail and schedule, [[S-49 Events Before Story|Events Before · S8]] for the capacity state).

### [[Screen Index#s50|s50]] Tickets & levels

- Needs: packages with price, currency, level, entitlements (mini-events / lounges), remaining capacity, availability per account type; the registration form's pre-fill from the base profile.
- Source today: not yet (Events Before · S8). Pre-fill from the existing profile endpoint is available.

### [[Screen Index#s51|s51]] Payment

- Needs: order creation from a package, accepted methods, provider hand-off, order and payment status.
- Source today: not yet ([[S-49 Events Before Story|Events Before · S9]], [[S-69 Payments & Orders Story|Payments & Orders · S7]]). See [[FR-27 Payments & Orders Frontend Requirements]].

### [[Screen Index#s52|s52]] Event Ring granted

- Needs: the Ring id from the registration response. See [[FR-21 Event Ring Auto-creation Frontend Requirements]].

## Endpoints required

| Need | Endpoint | Available | Task / decision |
|---|---|---|---|
| Events list with filters and "contacts going" | — | ❌ | [[S-49 Events Before Story|Events Before · S7]] (contacts going also needs [[S-23 Connections Story|Connections · S19–S24]]) |
| Event detail, schedule, mini-events | — | ❌ | [[S-49 Events Before Story|Events Before · S7]] |
| Packages, levels, entitlements, capacity / sold out | — | ❌ | [[S-49 Events Before Story|Events Before · S8]] |
| Register (participant + order + payment intent) | — | ❌ | [[S-49 Events Before Story|Events Before · S9]] |
| Payment methods, status, webhook completion | — | ❌ | [[S-69 Payments & Orders Story|Payments & Orders · S7]] |
| Event Ring created on success | — | ❌ | [[S-47 Event Ring Auto-creation Story|Event Ring Auto-creation · S6]] |
| Registered Ring in the hub after success | `GET /rings` | ✅ | — |

## Behaviour expectations

- Refetch / realtime: refetch the event detail when s49 regains focus (capacity changes); refetch packages on entering s50; after s51 reports succeeded, invalidate `events:mine`, `event:{id}` and `rings:list` before opening s52. Poll the order status on s51 while pending (interval set by Payments & Orders · S7).
- Caching keys: `events:list:{filters}`, `events:mine`, `event:{id}`, `event:{id}:packages`, `order:{id}`.
- Pagination / ordering: events list is paginated (`limit`, `skip`; `TABLE_MAX_LIMIT = 50`), default `limit` 20, ordered by `startsAt` ascending for Discover and descending for past "my events"; `meta.total` is the unpaginated count. Filters that are absent are not sent (the builder treats `undefined` as "no filter", `false` as a real value).
- Idempotency: one client-generated key per registration attempt, reused on retry; a second tap on "Pay" while pending is ignored by the client.
- Timezones: render `startsAt` / `endsAt` in `Event.timezone`, and show the user's zone only as a secondary line when it differs.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 404 event | to be defined by [[S-49 Events Before Story|Events Before · S7]] | "This event is no longer available", back to s48 |
| 409 sold out / capacity reached at order time | to be defined by [[S-49 Events Before Story|Events Before · S8]] | "Sold out while you were deciding", refetch packages, stay on s50 |
| 409 already registered | to be defined by [[S-49 Events Before Story|Events Before · S9]] | "You are already registered", CTA becomes "Enter event mode" |
| 402 / payment failed | to be defined by [[S-69 Payments & Orders Story|Payments & Orders · S7]] | Failed state on s51 with retry on the same order |
| 401 | `E_AUTH_04` | Sign in again; keep the selected package locally so the user resumes on s50 |

## Blocked by

- No decision note. Upstream tasks:
- [[S-49 Events Before Story|Events Before · S7]] — s48, s49; unblocks everything else here.
- [[S-49 Events Before Story|Events Before · S8]] — s50; waits on Events Before · S7.
- [[S-49 Events Before Story|Events Before · S9]] — s51, s52; waits on Events Before · S8 and Payments & Orders · S7.
- [[S-69 Payments & Orders Story|Payments & Orders · S7]] — payment provider undecided; s51.
- [[S-23 Connections Story|Connections · S19–S24]] — the "contacts going" filter on s48.
