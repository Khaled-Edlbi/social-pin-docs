---
id: FD-28
type: frontend-delivery
module: events
feature: exhibitor
status: done
scope: feature
deployedTo: []
screens: [s63, s64, s65]
owner: "Omar Fostok"
depends: []
affects: []
related: ["S-59 Exhibitor Story", "FR-24 Exhibitor Frontend Requirements", "BD-24 Exhibitor Backend Delivery", "BI-27 Exhibitor Backend Integration", "BI-21 Companies Backend Integration", "BI-17 Ring Invitations & Join Backend Integration", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-16 Files load from signed links that expire in 15 minutes", "B-34 Discoverable switch turns on for any string", "FD-20 Companies Frontend Delivery", "FD-26 Events Before Frontend Delivery", "FD-27 Events During Frontend Delivery", "S-64 Meetings Story", "F-27 Payments & Orders", "F-49 Exhibitors & Booths"]
pending: ["[[S-64 Meetings Story]]: s64 incoming meetings at the booth are still demo data, until the meetings routes", "[[FD-27 Events During Frontend Delivery]]: the exhibitor tools in event mode (s53) are not recorded as opening the real booth yet (s49's shipped in 71d3243)", "[[F-27 Payments & Orders]]: a paid booth shows Not on sale yet and offers no Accept, until the shared checkout exists"]
created: 2026-11-30
updated: 2026-12-09
tags: [frontend-delivery, frontend-delivery/done, module/events, layer/frontend]
---

# ✅ Exhibitor · Frontend Delivery

> Blocked by default until [[BI-27 Exhibitor Backend Integration]] is `current` (the hand-off order in `docs.config.json`); `blockedBy: []` opts out, `blockedBy: [...]` names other blockers.

**Feature:** [[F-24 Exhibitor]] · **Status:** Done · **Built from:** [[BI-27 Exhibitor Backend Integration]] (the company reads from [[BI-21 Companies Backend Integration]]) · **Against:** [[S-59 Exhibitor Story]] (approved 2026-11-30) · **Requirements:** [[FR-24 Exhibitor Frontend Requirements]] · **QA:** [[QF-12 Exhibitor QA Frontend]]

What the client has for the exhibitor on `social_pin`, **on the real API** ([[BI-27 Exhibitor Backend Integration|BI-27]]) for S1, S2, S3, S5 and S6. The backend has every route of BI-27 on `origin/main` (the user's word, 2026-12-09). The client code is committed on `social_pin` `main` @ `081ac8d` (2026-12-09). The tests run against a faked API (`test/features/exhibitor/`, 1,894 tests in the app, all passing); no run against a live backend is recorded yet.

## Screens shipped

| Screen | State | Note |
|---|---|---|
| [[Screen Index#s63\|s63]] Business account setup (S1) | ✅ API | Four steps that **save as they go**: step 1 *Next* creates the company `DRAFT` and its first Ring (`POST /businesses`); each later step saves on *Next* with its own fields and `setupStep` (`PATCH /businesses/:id`); the last step's *Finish* makes it `ACTIVE` (`POST /businesses/:id/finish`). A refused *Finish* (`E_BUSINESS_08`) opens the step of `missing[0]` and marks each field `missing` names, cleared as they are filled. A draft reopens at the step after `setup.setupStep`, fields filled, from My companies' "Finish setting up {name}" ([[FD-20 Companies Frontend Delivery\|FD-20]]). A second company (`E_BUSINESS_07`) offers the one I own: a draft reopens here, an active one opens Company detail. Logo and files upload first (`POST /files`), with progress, cancel and *Try again*. After *Finish*: the Ring forms once (a fade with reduced motion), My Rings and My companies read again; *Invite your team* opens the card Ring's invitations. Reached from YOUR BUSINESS ACCOUNT on s72 and *Exhibiting?* → *Set up* on s50. |
| Team on the stand (S2) | ✅ API | Its own screen, from an accepted invitation: who is on the stand and who could be (`GET /businesses/:id/events/:eventId/team`); the owner taps people on or off and *Save* sends the **whole list** (`PUT … { userIds }`), the answer is the new state (no optimistic save). Read-only with "Waiting for the organizer's approval" while `editable` is false; `E_BUSINESS_09` marks people "No longer on your team", `E_EXHIBITOR_04` "Already registered for this event", by the `userIds` the error names. Nobody but the owner: *Invite your team* opens the card Ring's invitations ([[BI-17 Ring Invitations & Join Backend Integration\|BI-17]]). |
| Booth invitations (S3) | ✅ API | From Company detail's *Booth invitations* row (the owner of an `ACTIVE` company only, with how many wait): every event that invited the company, all pages read, those waiting for an answer on top. Read on open, on pull and on coming back from one. |
| One invitation (S3, S5) | ✅ API | *Accept* (a free booth, after a confirm) or *Decline* (confirmed, final); the answer is the new row; `E_EXHIBITOR_01` reads the row again with no error. **A paid booth shows "Not on sale yet"** and offers no *Accept* (`E_EVENT_04`, until [[F-27 Payments & Orders\|F-27]]). Once accepted: the booth, or "Your booth is not assigned yet"; the payment ("Free booth · nothing to pay", "{price} · paid", a simulated one "{price} · test payment, no money moved", a failed one); the team on the stand; **Discoverable via Gemma**, off unless the row says on, saved as a JSON boolean and shown as the server answers ([[B-34 Discoverable switch turns on for any string\|B-34]]); *Booth analytics*; each file request with *Upload* (`POST /files`, then `PUT …/file-requests/:requestId`), progress, cancel and *Try again*, the sent file's name, its signed link read again after 14 minutes ([[D-16 Files load from signed links that expire in 15 minutes\|D-16]]). No "Message the organizer". |
| [[Screen Index#s65\|s65]] Booth analytics (S6) | ✅ API | The day's counts (QR scans, Rings opened, deck views, video views) and the 24 hours, never who ([[D-51 A lead is someone who connected or met\|D-51]]); the event's days in the picker, the server's default day first; the day on screen stays while another loads. "Leads · connected or met you", 20 at a time, newest first, **each with every key its card shows** (headline, role, company, location, email, phone, links) and nothing else, "!pinname" when there is no name. *Export leads*: the server's CSV, fetched once, to the share sheet as sent. |
| [[Screen Index#s64\|s64]] Incoming meetings (S4) | 🟡 demo | Unchanged: the demo requests. The *Discoverable via Gemma* switch is gone from here (see Deviations). Its *See booth analytics* still opens the demo s65. |
| Exhibitor tools | ✅ API (s49) | "You exhibit" on the event landing opens the owner's booth invitations and analytics (`71d3243`, [[FD-26 Events Before Frontend Delivery\|FD-26]]). In event mode (s53): not recorded yet (`pending`, [[FD-27 Events During Frontend Delivery\|FD-27]]). |

## Calls made

| Endpoint | Where | Notes (retries, cache keys, optimistic updates) |
|---|---|---|
| `POST /businesses` | s63 step 1 | once; `E_BUSINESS_07` → `GET /businesses/mine` and the owned company offered |
| `PATCH /businesses/:id` | s63 each later step, and step 1 again after going back | only the step's fields and `setupStep`; an emptied optional field is sent `null`; `logoFileId: null` only when the owner removed the logo, never for one still uploading or failed |
| `POST /businesses/:id/finish` | s63 last step | `E_BUSINESS_08` → `missing` from the error body |
| `GET /businesses/:id` | s63 reopening a draft; the stand team's *Invite your team* (`cardRingId`) | `setup` read for the step and the fields |
| `GET /businesses/mine`, `GET /rings` | after *Finish* | My companies on the way back, My Rings at once |
| `POST /files` | s63 logo and files; a file request | progress, cancel; nothing queued offline |
| `GET` / `PUT /businesses/:id/events/:eventId/team` | Team on the stand; one invitation once accepted | the whole list; no optimistic save |
| `GET /businesses/:id/event-invitations` | Booth invitations; Company detail's count; one invitation on pull, after `E_EXHIBITOR_01` and before opening a file whose link may have lapsed | every page (`limit` 50) |
| `POST …/event-invitations/:eventId/accept` · `…/decline` | one invitation | not retried; the answer replaces the row |
| `PUT …/event-invitations/:eventId/file-requests/:requestId` | one invitation | the answer replaces that request |
| `PATCH /businesses/:id/events/:eventId` | one invitation, Discoverable | `{ discoverable: true \| false }`; the answer is the state shown |
| `GET …/events/:eventId/analytics?day=` | s65 | an answer for a day no longer asked for is dropped |
| `GET …/events/:eventId/leads?limit=&skip=` | s65 | 20 a page; a pull reads the first page again even while another page loads, whose answer is then dropped |
| `GET …/events/:eventId/leads.csv` | s65 *Export leads* | bytes as sent, never cached |
| `POST /events/:id/exhibitors/:exhibitorId/views` | s55, the deck or the video opened (`b21fd8d`, [[FD-27 Events During Frontend Delivery\|FD-27]]) | fire and forget, never retried, only `DECK` or `VIDEO` by the material's type |

## State kept on the client

- `BusinessSetupController` (s63): the company's id once step 1 saved, the step, the fields and the uploads; the step to reopen comes from `setup.setupStep`, never from the phone. In memory, one per visit.
- `BoothInvitationsController`, `BoothInvitationController`, `StandTeamController`, `EventBoothAnalyticsController`, under `lib/src/features/exhibitor/presentation/controller/`: each screen's rows as the server last answered, one per visit, nothing stored on the phone. No cache keys yet (FR-24's `business:{id}:eventInvitations`, `stand:…`, `booth:…`): each screen reads again on open.
- The data layer: `ExhibitorRemoteDataSource` → `ExhibitorRepo` → use cases (`lib/src/features/exhibitor/`); the setup's routes in `CompaniesRemoteDataSource`; `missing` and `userIds` read from the error body (`ApiError`).

## Deviations from the story or the integration note

- **Discoverable via Gemma is on the invitation, not on s64**: it is set per event (BI-27), and s64 has no event; on the invitation it reads and saves the event's own state. s64's demo switch is gone.
- **The team on the stand is its own screen**, opened from an accepted invitation, not a section of s63: the stand is per event (S-59 S2).
- **A failed upload stops the step** ("An upload failed. Try it again or remove it") instead of being saved without the file; a logo that failed or is still uploading never clears the logo the draft has.
- **Booth invitations are reached from Company detail** (the owner's), not from s63: the business account setup ends at *Finish* ([[FD-20 Companies Frontend Delivery|FD-20]]).
- **No refetch when the app comes back to the foreground**: the booth reads again on open, on pull and on coming back from another screen (BI-27 asks for "on focus").
- **No client cache keys** (see State).

## Not done yet

- s64 incoming meetings at the booth → [[S-64 Meetings Story]] (`pending`).
- The exhibitor tools in event mode (s53) opening the real booth → [[FD-27 Events During Frontend Delivery]] (`pending`).
- Paying for a booth through the shared checkout → [[F-27 Payments & Orders]] (`pending`).

## Log

- 2026-11-30 · `main` @ `423f1dc` (social_pin, pushed) · s65 names only leads ("Leads · connected or met you": connected with you / met you at the booth), counts everything else ("Counted, never named"), bases the leads export on the leads, and drops "Message the organizer" · S-59 S3, S6 · D-51 · s63, s64, s65 on demo data · flagged nothing
- 2026-12-09 · `main` @ `081ac8d` (social_pin) · S-59 S1, S2, S3, S5, S6 on the API (BI-27): s63 the setup saving as it goes, the team on the stand, booth invitations and one invitation (accept a free booth, decline, the booth, the payment, a file per request, Discoverable), s65 analytics, leads and the CSV; review fixes the same day (a failed upload never clears the logo, a simulated payment marked, leads with every key their card shows, no stale day or leads page) · `todo` → `done`; four `pending` entries (S-64, FD-26, FD-27, F-27) · cleared BD-24's three flags of 2026-12-03, now covered here
- 2026-12-09 · `main` @ `71d3243`, `b21fd8d` (social_pin) · two `pending` entries settled by other deliveries: "You exhibit" on s49 opens the owner's booth invitations and analytics (`71d3243`, [[FD-26 Events Before Frontend Delivery|FD-26]]); s55 reports deck and video views (`b21fd8d`, [[FD-27 Events During Frontend Delivery|FD-27]]). The FD-26 entry narrowed to event mode (s53), now addressed to FD-27; the FD-27 views entry removed. Three `pending` left (S-64, FD-27 s53, F-27) · flagged nothing
