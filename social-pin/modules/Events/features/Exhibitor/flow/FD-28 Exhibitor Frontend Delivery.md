---
id: FD-28
type: frontend-delivery
module: events
feature: exhibitor
status: todo
scope: feature
deployedTo: []
screens: [s63, s64, s65]
owner: "Omar Fostok"
depends: []
affects: []
related: ["S-59 Exhibitor Story", "FR-24 Exhibitor Frontend Requirements", "BD-24 Exhibitor Backend Delivery", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "FD-20 Companies Frontend Delivery", "FD-26 Events Before Frontend Delivery", "S-64 Meetings Story"]
pending: []
created: 2026-11-30
updated: 2026-11-30
tags: [frontend-delivery, frontend-delivery/todo, module/events, layer/frontend]
---

# ⬜ Exhibitor · Frontend Delivery

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): S3, S5 and S6 are on backend main (S3 056bbe7 pushed; S5, S6 and a fix up to 6dfabe5 local), BI-27 current: GET /businesses/:id/event-invitations (paged, discoverable on each row), POST .../accept and .../decline (a free booth only; a paid booth is 403 E_EVENT_04 until F-27), PUT .../file-requests/:requestId with a fileId from POST /files, PATCH /businesses/:id/events/:eventId with a JSON boolean discoverable (off by default, the app shows it on today), GET .../analytics, .../leads and .../leads.csv. New codes E_EXHIBITOR_01, E_EXHIBITOR_05, E_EVENT_04. Deck and video views read 0. For /frontend

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): S2 the team on the stand is on backend main 5ba81b1 (BI-27): GET and PUT /businesses/:id/events/:eventId/team, not FR-24's /events/:id/exhibitors/:businessId/team; PUT sends the whole list { userIds }; colleagues join the team by accepting an invitation to the card Ring; each stand member gets their own Event Ring and pass, levelLabel Exhibitor · {company}, no price. Codes E_BUSINESS_09, E_EXHIBITOR_02, E_EXHIBITOR_03, E_EXHIBITOR_04. Nothing makes an exhibitor record yet (F-49, S3). For /frontend

> ⚠ Affected by [[BD-24 Exhibitor Backend Delivery]] (2026-12-03): S1 the business setup is on backend main 490c16c, BI-27 Exhibitor Backend Integration current: POST /businesses (step 1, name and website, gives the DRAFT and its Ring), PATCH /businesses/:id (each step with setupStep), POST /businesses/:id/finish (400 E_BUSINESS_08 with missing; required name, website, industry, email, about), GET /businesses/:id gives the owner their DRAFT with setup. Codes E_BUSINESS_07, E_BUSINESS_08. FR-24's first line still reads API Integration: not yet. S2, S3, S5, S6 not built. For /frontend

> Blocked by default until [[BI-27 Exhibitor Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-24 Exhibitor]] · **Status:** To do · **Built from:** [[BI-27 Exhibitor Backend Integration]] (not written: no exhibitor API yet) · **Against:** [[S-59 Exhibitor Story]] (approved 2026-11-30) · **Requirements:** [[FR-24 Exhibitor Frontend Requirements]] · **QA:** [[Exhibitor QA Frontend]]

What the client has for the exhibitor, on `social_pin` `main`: the business account (s63), meeting requests (s64), booth analytics (s65) and the exhibitor tools, **on demo data only** (booth A07, demo requests and figures in `booth_summary.dart` and `exhibitor_data.dart`). The exhibitor data source is empty: no exhibitor, booth, business or analytics endpoint exists. Nothing here is delivered against a backend: the note stays `todo` and blocked by the flow. `423f1dc` (2026-11-30, pushed to `origin/main`) brought s65 in line with S-59 S6 and D-51.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s63\|s63]] Business account | 🟡 demo | "Business account", "Set up once, use at every event"; the business Ring note; the company's name from my Pin; profile rows (industry, address, phone and email, website, social links, about), the showcase and the uploads all "Coming soon"; "Team on the stand": me only, *Invite a colleague* "Coming soon"; the exhibitor tools. *Create business Ring* only shows "Business Ring created" and opens s64: no company and no Ring are created. Reached from YOUR BUSINESS ACCOUNT on s72 and *Exhibiting?* on s50. |
| [[Screen Index#s64\|s64]] Meeting requests | 🟡 demo | "{company} · Booth A07"; *Need action*, *Accepted*, *Declined*; two demo requests; *Accept — offer slots* and *Decline* with a reason change only the screen; "Discoverable via Gemma" / "Let the assistant suggest us to visitors", **on by default**, kept on screen; *See booth analytics*. |
| [[Screen Index#s65\|s65]] Booth analytics | 🟡 demo | QR scans, Rings opened, video clicks and scans by hour, per day. **Only leads are named**: "Leads · connected or met you", each "connected with you" or "met you at the booth"; everything else is **counted, never named** ("Counted, never named: scans, Ring opens, deck and video views"); **the leads export is based on the leads**; **no "Message the organizer"** (`423f1dc`). *Export leads* and *Share report* "Coming soon". |
| Exhibitor tools | 🟡 demo | "You exhibit · Booth A07" with *Incoming meetings* and *Booth analytics*; on the event landing only for an exhibitor ([[FD-26 Events Before Frontend Delivery\|FD-26]], `4912ec8`), and on s63. |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| none | s63, s64, s65 | Demo data. Only my own Pin is read (s63's prefilled rows). |

## State kept on the client

- `BoothSummary`, `exhibitor_data.dart` (the demo requests, days and leads), `MyBusiness`, the business account, meeting requests and booth analytics controllers, under `lib/src/features/exhibitor/`. In memory only.

## Deviations from the story or the integration note

- **Demo data, no API**: no company, Ring, booth or analytics on a server ([[S-59 Exhibitor Story|S-59]]).
- **The setup creates nothing** (S1); **the team** has no invitation and no stand team registration (S2).
- **No booth invitation, payment, assignment or file requests** (S3); the booth is a fixed "A07".
- **"Discoverable via Gemma" is on by default** (S5 says off).

## Not done yet

- Everything against a real API → [[FR-24 Exhibitor Frontend Requirements]], [[BD-24 Exhibitor Backend Delivery]].
- The company and its Ring created by the setup (S1); the team through invitations and the stand team's Event Rings (S2).
- The booth invitation, accepting and paying, the booth, the payment status and file requests (S3).
- The real leads CSV (S6).

## Log

- 2026-11-30 · `main` @ `423f1dc` (social_pin, pushed) · s65 names only leads ("Leads · connected or met you": connected with you / met you at the booth), counts everything else ("Counted, never named"), bases the leads export on the leads, and drops "Message the organizer" · S-59 S3, S6 · D-51 · s63, s64, s65 on demo data · flagged nothing
