---
id: FR-24
type: frontend-requirements
module: events
feature: exhibitor
status: draft
scope: feature
screens: [s63, s64, s65]
created: 2026-10-18
updated: 2026-10-29
tags: [frontend-requirements, frontend-requirements/draft, module/events, layer/frontend]
---

# Exhibitor · Frontend Requirements

> ⚠ Affected by [[S-59 Exhibitor Story]] (2026-11-30): rewritten as a draft (S1–S6) for Omar Fostok's review; the old S7 is in S1 and S8 in S6, so repoint those links. Decided: exhibitors are companies (D-42), the setup creates the company and its first Ring (S-29 P2), the team joins through S-33 invitations; stand team members registered as exhibitors with their own Event Ring and pass (D-52); the booth invited in the Dashboard, accepted and paid in the app through the simulated checkout (free skips payment), then assigned, with the payment status and file requests (upload per item); no "Message the organizer"; "Discoverable via Gemma" never sends requests by itself; leads only who connected or met, counts otherwise, the CSV with what each lead's card shows (D-51). Your three older flags (BD-15, S-53, S-29) are yours to clear. For /frontend, once it is approved

> ⚠ Affected by [[BD-15 Companies Backend Delivery]] (2026-11-30): The Companies API (backend main 5260b55) reads what the setup has to write: the setup must set Ring.businessId on the card Ring in the same transaction as Business.ringId, and leave the business ACTIVE, or it is listed for nobody and its owner reads ownsBusiness false. A team member counts once their BusinessMember row is ACTIVE with joinedAt; an INVITED row is not yet a place. For /frontend when the list is finished, and the backend when it is built

> ⚠ Affected by [[S-53 Events During Story]] (2026-11-30): rewritten as S1–S7; the old parts moved: S8 exhibitors → S3, S9 the pass → S2, S10 floor map → S4, S11 catalogue → S5, S12 lounges and upgrades → S7. Repoint the links that name Events During · S8–S12. For /frontend

> ⚠ Affected by [[S-29 Companies Story]] (2026-11-05): S-29 was rewritten as S1–S14 with its product rules decided inside the story (P1–P8, no decision cards). The old Companies · S6 (merged T-029) is gone: the list is S2, company detail S5, leave S9, and the business ↔ Ring link is decided as P2 (every company Ring carries its business; setup creates both). The domain shows as acme.co without Verified in the MVP (P6). Repoint the links that name Companies · S6.

**Feature:** [[F-24 Exhibitor]] · **Status:** Draft · **Story:** [[S-59 Exhibitor Story]] · **API Integration:** not yet (backend not built)

What the client needs for business setup, incoming meetings and booth analytics, and whether each need is met today. The Ring side (list, members, projection, view) exists; the business side does not.

## Per screen

### [[Screen Index#s63|s63]] Business account

- Needs: a multi-step create with draft persistence (industry, activity, tags, address, social links, logo, phone, email, website, P.O. Box, about, video link, gallery, files); the resulting business and its `CORPORATE` Ring; team members; the Discoverable-via-Gemma toggle.
- Source today: not yet ([[S-59 Exhibitor Story|Exhibitor · S7]]). Once the Ring exists, its projection is edited with the existing `GET / PATCH /rings/:ringId/projection`, `…/links`, `…/info-blocks`, `…/attachments`, and members with `GET / POST /rings/:ringId/members` ([[F-09 Ring Members]], [[F-10 Ring Projection]]).

### [[Screen Index#s64|s64]] Incoming meetings

- Needs: meeting requests addressed to the business or to me, grouped by status, with requester card, requested slot, event; accept-with-slots and decline-with-reason; organizer touchpoints (invitation, requested files, booth, payment status).
- Source today: not yet ([[S-64 Meetings Story|Meetings · S9]]; the organizer touchpoints have no task).

### [[Screen Index#s65|s65]] Booth analytics

- Needs: counts of QR scans, video clicks, Rings opened for the event window with a daily series; leads list; CSV export.
- Source today: not yet ([[S-59 Exhibitor Story|Exhibitor · S8]]).

## Endpoints required

| Need | Endpoint | Available | Task / decision |
|---|---|---|---|
| Business create (stepped), business Ring created with it | — | ❌ | [[S-59 Exhibitor Story|Exhibitor · S7]] |
| Edit the business Ring's projection | `GET / PATCH /rings/:ringId/projection` and sub-routes | ✅ | — |
| Team on the stand = business Ring members | `GET / POST /rings/:ringId/members`, `DELETE …/members/:userId` | ✅ | — (business-member sync is Exhibitor · S7) |
| Preview the business card as attendees see it | `GET /views/ring/:ringId` | ✅ | — |
| Incoming meeting requests, accept, decline | — | ❌ | [[S-64 Meetings Story|Meetings · S9]] |
| Availability slots to offer | — | ❌ | [[S-64 Meetings Story|Meetings · S8]] |
| Discoverable-via-Gemma toggle | — | ❌ | [[S-59 Exhibitor Story|Exhibitor · S7]] (feeds [[S-89 Gemma AI Story|Gemma AI · S8]]) |
| Scans, video clicks, Rings opened; leads CSV | — | ❌ | [[S-59 Exhibitor Story|Exhibitor · S8]] |
| Scan counting itself | — | ❌ | [[S-37 Badge & QR Story|Badge & QR · S19]] |
| Organizer invitation, requested files, booth and payment status | — | ❌ | no task yet; design-only |

## Behaviour expectations

- Refetch / realtime: incoming requests refetch on focus and when a meeting notification arrives ([[F-39 Notifications]]); the Need action badge count comes from the same list. Analytics refetch on focus with a minimum interval of 60 s.
- Caching keys: `business:mine`, `business:{id}`, `ring:{id}:members`, `meetingRequests:incoming:{status}`, `booth:{exhibitorId}:analytics:{eventId}`.
- Pagination / ordering: incoming requests paginated, newest first within each group; members list uses the existing pagination (`limit`, `skip`, `TABLE_MAX_LIMIT = 50`); leads export is a single request that returns a file.
- Drafts: each setup step is stored locally until the create call succeeds, so a lost connection does not lose the form; uploads (logo, gallery, files) use the existing upload shape.
- Decline: the reason is required (non-empty after trim) before the call is made.

## Error states the UI must handle

`ErrorCode` is not on the wire yet ([[S-87 Error Contract Story|Error Contract · S4–S8]]); branch on status and endpoint until it is.

| Status | ErrorCode | Show |
|---|---|---|
| 409 on the Ring created by setup (name clash) | `E_RING_01` | "You already have a Ring with this name", rename inline |
| 404 / 403 on `…/members` | `E_RING_02` / `E_RING_05` | "You cannot manage this business", back to s68 |
| 404 on `GET /views/ring/:ringId` | `E_RING_ACCESS_01` | "Preview not available" |
| business create validation | to be defined by [[S-59 Exhibitor Story|Exhibitor · S7]] | Field errors on the step that failed |
| accept / decline conflicts (slot taken, request withdrawn) | to be defined by [[S-64 Meetings Story|Meetings · S9]] | Refetch the request, show its current state |
| analytics unavailable | to be defined by [[S-59 Exhibitor Story|Exhibitor · S8]] | Counters at "—" with retry |

## Blocked by

- No decision note. Upstream tasks:
- [[S-59 Exhibitor Story|Exhibitor · S7]] — waits on [[S-29 Companies Story|Companies · S6]]; s63 entirely.
- [[S-64 Meetings Story|Meetings · S9]] and [[S-64 Meetings Story|Meetings · S8]] — s64.
- [[S-59 Exhibitor Story|Exhibitor · S8]] — waits on [[S-37 Badge & QR Story|Badge & QR · S19]] and [[S-53 Events During Story|Events During · S8]]; s65.
- Organizer touchpoints (invitation, requested files, booth and payment status) — no task yet.
