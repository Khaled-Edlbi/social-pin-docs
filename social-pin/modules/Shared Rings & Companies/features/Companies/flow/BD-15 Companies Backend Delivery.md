---
id: BD-15
type: backend-delivery
module: shared-rings
feature: companies
status: in-progress
scope: feature
screens: [s72, s73]
created: 2026-10-18
updated: 2026-11-30
tags: [backend-delivery, backend-delivery/in-progress, module/shared-rings, layer/backend]
---

# 🟡 Companies · Backend Delivery

> ⚠ Affected by [[FR-15 Companies Frontend Requirements]] (2026-11-30): new asks from S-29 S15 (D-42): POST /businesses/:id/organizer-request (owner only, one open request at a time, 201; 409 E_BUSINESS_04 when one is open, 403 E_BUSINESS_05 for a non-owner, both proposed) and organizerStatus (NONE, PENDING, APPROVED, DECLINED) on GET /businesses/:id for the owner, null for others; APPROVED also when a super admin made the company an organizer directly (F-44); the same request as the Dashboard's (F-45). meta.ownsBusiness now drives s72's Business account row. For /backend

> ⚠ Affected by [[FR-15 Companies Frontend Requirements]] (2026-11-18): /backend: FR-15 is `ready` again with your 2026-11-16 points settled (decided by Omar Fostok). (1) rings[] on GET /businesses/:id carries myAdminLevel per Ring, null for a plain member; s73 picks the roster (owner or MEMBER_MANAGER) or the colleagues list (peopleCount not null) from it. (2) POST /businesses/:id/leave answers 201. (3) The leave copy for a team member in no Ring: "Leave {company}? You'll no longer be on its team." (4) The owner's joinedAt is when the business was created. Approve it or send it back to draft with what is missing.

> ⚠ Affected by [[FR-15 Companies Frontend Requirements]] (2026-11-15): FR-15 is `ready` again for review, rewritten to S-29 of 2026-11-15: new `meta.ownsBusiness` on `GET /businesses/mine` (for *Create a business account*); team members with no Ring listed, `rings: []` on `GET /businesses/:id`, the team place ended by leave (P12); `domain` is the business's website (P6); no `verifiedEmail`, no Ring `label`, no `requiredEmailDomain` (D-33, D-36, S12 not in this version)

> ⚠ Affected by [[S-29 Companies Story]] (2026-11-15): P12 added: a team member (accepted the owner's team invitation, Exhibitor · S2) is part of the company with no Ring membership; `GET /businesses/mine` lists the company for them (S2: "at least one live membership, or on its team"), and leaving the last Ring doesn't drop a company they're still on the team of (S10)

> ⚠ Affected by [[D-39 The company domain and the title switch show in the MVP]] (2026-11-12): s73's "Verified · {domain}" and s72's title switch show in the MVP; nothing new for the MVP, the proof of the domain and the company's title updates start right after it

> ⚠ Affected by [[S-29 Companies Story]] (2026-11-05): S-29 added P9 (every company member reads the company's card Ring, through the access engine) and P11 (the title shows only on the company matching the profile's company).

**Feature:** [[F-15 Companies]] · **Status:** In progress · **Integration guide:** [[Companies Backend Integration]] · **Requirements:** [[FR-15 Companies Frontend Requirements]] · **QA:** [[Companies QA Backend]]

What the backend shipped for this feature and how it works. The sum of this feature's task-level Backend Delivery notes (see the *Tasks* table below).

## Endpoints, tables and code

**Endpoints:** none yet.

**Tables / models:** `Business`, `BusinessMember`, `BusinessTag`, `BusinessFile`

### What exists

- Business schema with members, tags and files.

### Gaps

- List my companies, company detail, leave company.
- Company Rings (`CORPORATE` with `parentRingId` hierarchy: public / employees / c-suite) and their admins.
- Overlaps with [[F-24 Exhibitor]] business account setup.
- Everything [[FR-15 Companies Frontend Requirements]] marks ❌ (approved 2026-11-30): the business ↔ Ring link, team members as company members, `GET /businesses/mine`, `GET /businesses/:id`, `POST /businesses/:id/leave`, `POST /businesses/:id/organizer-request` with `organizerStatus`, the business error codes, logos on the business routes.

### Decided by the backend

- **The owned business's id on `GET /businesses/mine`** (2026-11-30, on khaled's word when FR-15 was approved): the list asks for `meta.ownsBusiness` only, and s72's *Business account* row has to open the business I own, which may not be on the page the app holds. The route will answer the owned business's id in `meta`, `null` when I own none, beside `ownsBusiness`. Not built yet; the field's name is set when the route ships and goes into the integration note.

## Log

- 2026-10-18 · split out of [[F-15 Companies]] when the vault moved to layers
- 2026-11-30 · `tickets/backend/M-03-shared-rings/F-15-companies/FR-15-accepted` · [[FR-15 Companies Frontend Requirements]] approved by the backend, so this note is picked up: `todo` → `in-progress`. Nothing shipped yet (backend `main` `198d76f` has no business route). Recorded the backend's choice to answer the owned business's id in `meta` of `GET /businesses/mine`
- 2026-11-30 · flagged [[FD-20 Companies Frontend Delivery]]: FR-15 is approved by the backend. GET /businesses/mine will answer the owned business's id in meta (null when I own none) beside ownsBusiness, so s72's Business account row can open my business; not built yet, the field's name comes with the Backend Integration. For /frontend
