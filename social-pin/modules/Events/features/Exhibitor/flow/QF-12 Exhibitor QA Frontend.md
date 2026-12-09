---
id: QF-12
type: qa-frontend
module: events
feature: exhibitor
status: failing
scope: feature
screens: [s63, s64, s65]
owner: "Omar Fostok"
depends: ["FD-28 Exhibitor Frontend Delivery", "S-59 Exhibitor Story"]
affects: ["S-59 Exhibitor Story"]
related: ["QB-24 Exhibitor QA Backend", "BI-27 Exhibitor Backend Integration", "BD-24 Exhibitor Backend Delivery", "FR-24 Exhibitor Frontend Requirements", "FD-20 Companies Frontend Delivery", "FD-26 Events Before Frontend Delivery", "FD-27 Events During Frontend Delivery", "S-64 Meetings Story", "F-27 Payments & Orders", "D-16 Files load from signed links that expire in 15 minutes", "D-44 Paid tickets use a simulated checkout until Stripe is connected", "D-51 A lead is someone who connected or met", "D-52 Each stand team member gets their own Event Ring and pass", "B-34 Discoverable switch turns on for any string", "POST /businesses", "PATCH /businesses/:id", "POST /businesses/:id/finish", "GET /businesses/:id/event-invitations", "PUT /businesses/:id/events/:eventId/team", "PATCH /businesses/:id/events/:eventId", E_BUSINESS_01, E_BUSINESS_07, E_BUSINESS_08, E_BUSINESS_09, E_EXHIBITOR_01, E_EXHIBITOR_04, E_EVENT_04, E_FILE_04]
pending: ["@qa: J1, J8, J9, J11, J21, J22, J23, J35, J36, J37, J40, J47 not run: they need the app on a device against the development API (or a second account), which this run did not have", "[[S-64 Meetings Story]]: S4 · s64 incoming meetings not checked, still demo data", "[[FD-26 Events Before Frontend Delivery]]: the exhibitor tools on s49 and s53 not checked, still opening the demo s64 and s65", "[[FD-27 Events During Frontend Delivery]]: S6 · deck and video views are not sent from s55 yet, so their tiles cannot be checked above 0 (J48)"]
unmet: ["[[BD-24 Exhibitor Backend Delivery]]: S3 · the story says accepting pays the booth price through the same checkout as tickets (S-69, D-44); delivered: a paid booth shows Not on sale yet and Accept sends nothing, until F-27 (J29)"]
created: 2026-12-09
updated: 2026-12-09
tags: [qa-frontend, qa-frontend/failing, module/events, layer/qa]
---

# 🧪 Exhibitor · QA Frontend

**Feature:** [[F-24 Exhibitor]] · **Verifies:** [[FD-28 Exhibitor Frontend Delivery]] against [[S-59 Exhibitor Story]] (approved 2026-11-30) and [[FR-24 Exhibitor Frontend Requirements]] · **Verdict:** Failing on `social_pin` `main` `081ac8d`, 2026-12-09, against a faked API: 34 rows ✅, the S3 paid booth unmet, 13 rows not run

Expected behaviour of the screens, as artefacts: journeys, states and copy to check a build against, **not test code**. `status: passing` or `failing` after a run; the verdict tells the PM whether the story can be fulfilled (passing with nothing pending or unmet). A failing row is one of two things: a story part the delivery does not fulfil (not built, or built other than the story says) goes in `unmet` and turns the story's badge ✕; a bug (built as asked, but it breaks) is filed against the Frontend Delivery and goes in `pending`, and leaves the story alone.

## Scope

S-59 S1, S2, S3, S5 and S6 as the app shows them on the real API ([[BI-27 Exhibitor Backend Integration|BI-27]]): [[Screen Index#s63|s63]] the business account setup, the team on the stand, booth invitations and one invitation (reached from Company detail), the booth's *Discoverable via Gemma*, and [[Screen Index#s65|s65]] booth analytics and leads. **Not here:** S4 (s64 incoming meetings, demo data until [[S-64 Meetings Story|S-64]]) and the exhibitor tools on s49 and s53 (demo, [[FD-26 Events Before Frontend Delivery|FD-26]]), both `pending`; the server's own rules (one business per person, the Ring made only with the company, Smart Match following the switch, leads only who connected or met) are [[QB-24 Exhibitor QA Backend|QB-24]]'s; here only what the app does with them.

**How this run was made:** the app's own widget and unit tests in `test/features/exhibitor/` (6 files, 52 tests), run through the real data source, repo, controllers and screens with the API, the file picker and the share sheet faked. They are the app's tests, not written for this note: each ✅ row below names what it was checked by. No emulator or device and no development API were available, so a row that needs the phone, the real server or a second account is ⬜ and `pending`, not passed.

## Journeys

| # | Story | Steps | Expected | Checked |
|---|---|---|---|---|
| J1 | S1 | Open the setup from YOUR BUSINESS ACCOUNT on [[Screen Index#s72\|s72]] and from *Exhibiting?* → *Set up* on s50 | Both open s63 at step 1, "Your company" | ⬜ not run |
| J2 | S1 | Step 1 with fields empty, tap *Next* | *Next* waits and says why: "Add the company name", "Add a website, like acme.io", "Pick an industry" | ✅ `business_setup_test` |
| J3 | S1 | Step 1: name, website, industry, activity → *Next · Contact* | `POST /businesses` once with `{ name, website, industry, activity }`; "Verified · {domain}" shown; step 2 "How to reach you", "draft saved", *Later* offered | ✅ `business_setup_test` |
| J4 | S1 | Step 2: email only → *Next · About* | `PATCH /businesses/:id` with `setupStep: 2`, the email, and `phone`, `address`, `poBox` sent `null` | ✅ `business_setup_test` |
| J5 | S1 | Step 3: about and a tag → *Next · Showcase* | `PATCH` with `setupStep: 3`, `about`, `tags`, `socialLinks` | ✅ `business_setup_test` |
| J6 | S1 | Step 4 "Show your work" → *Finish · Create {name}* | `PATCH` with `setupStep: 4` and `fileIds`, then `POST /businesses/:id/finish` once; "{name} is live" and *Invite your team* | ✅ `business_setup_test` |
| J7 | S1 | An upload fails on a step, tap *Finish* | Finish stops until the upload is tried again or removed; the draft's logo is never cleared by a failed or unfinished one | ✅ `booth_fixes_test` |
| J8 | S1 | Logo, video and files: pick, watch the progress, cancel, *Try again* | `POST /files` with progress; cancel stops it; the file shows once sent | ⬜ not run |
| J9 | S1 | After *Finish* | The company Ring forms in the hub with the Ring-creation motion (a fade with reduced motion); My Rings and My companies read again; s72 lists the company as *Owner* | ⬜ not run |
| J10 | S1 | Reopen a draft saved at step 2 | Opens at step 3, "Step 3 of 4 · About · draft saved", the fields filled | ✅ `business_setup_test` |
| J11 | S1 | My companies' *Business account* row on a draft | Reads "Finish setting up {name}" and opens J10 | ⬜ not run |
| J12 | S1 | Reopen a draft the server can't answer | "Couldn't open your draft." with *Try again* | ✅ `business_setup_test` |
| J13 | S1 | *Finish* refused 400 `E_BUSINESS_08` with `missing` | "One thing before it goes live"; the step of `missing[0]` opens; the field reads "ABOUT · NEEDED TO FINISH" | ✅ `business_setup_test` |
| J14 | S1 | Step 1 when I already have a business (409 `E_BUSINESS_07`) | "You already have a business", *Open {name}*; no second company started | ✅ `business_setup_test` |
| J15 | S2 | An accepted invitation → *Team on the stand* | "TEAM ON THE STAND", "2 people on the stand", the names; the picker "Who works the booth?" with "Owner · Founder"; tapping a person makes *Save · 3 people*; *Save* sends the whole list (`PUT …/team { userIds }`) and the row reads "3 people on the stand" | ✅ `stand_team_test` |
| J16 | S2 | Tap a person on, then off again | *Save* waits for a change; a change undone is no change; nothing sent | ✅ `stand_team_test` |
| J17 | S2 | The stand while the organizer has not approved | "Waiting for the organizer's approval", "ON THE STAND" with only who is on it, no *Save* | ✅ `stand_team_test` |
| J18 | S2 | *Save* refused `E_EXHIBITOR_04` | "Not saved"; "Already registered for this event" on the people the error names, gone when they are taken off | ✅ `stand_team_test` |
| J19 | S2 | *Save* refused `E_BUSINESS_09` | "No longer on your team" on the person; *Save* settles back | ✅ `stand_team_test` |
| J20 | S2 | The stand with only the owner on the team | "Only you so far" with *Invite your team* | ✅ `stand_team_test` |
| J21 | S2 | *Invite your team* | Opens the company Ring's invitations ([[BI-17 Ring Invitations & Join Backend Integration\|BI-17]]) | ⬜ not run |
| J22 | S2 | A colleague accepts the company Ring invitation | Listed on their own s72 as part of the company, before any Ring | ⬜ not run |
| J23 | S2 | A stand team member at the event | Their own Event Ring and pass, level "Exhibitor · {company}", no ticket bought; they see the company Ring as a member does, no membership row | ⬜ not run |
| J24 | S3 | Company detail of an `ACTIVE` company I own | "EXHIBITING", *Booth invitations* with how many wait; a `DRAFT` has no row and reads nothing | ✅ `booth_invitations_test` |
| J25 | S3 | *Booth invitations* | "Events that invited you"; "NEEDS YOUR ANSWER" on top, then "ANSWERED"; each row with dates and city, "Free booth" or "Booth price · {price}", "Booth {code} · {hall}", "{n} file to send", "Declined" | ✅ `booth_invitations_test` |
| J26 | S3 | *Booth invitations* with none | "No invitations yet" | ✅ `booth_invitations_test` |
| J27 | S3 | A free booth: *Accept invitation* → confirm | "{event} invites {company} to exhibit"; "Exhibit at {event}?"; `POST …/accept` once; "YOUR BOOTH", "Not assigned yet", "Free booth · nothing to pay" | ✅ `booth_invitations_test` |
| J28 | S3 | *Decline* → confirm | "Decline {event}?"; `POST …/decline`; the row reads "Declined" and offers no *Accept* | ✅ `booth_invitations_test` |
| J29 | S3 | A paid booth: *Accept · {price}* | **The story:** accepting pays through the shared checkout (simulated until Stripe, [[D-44 Paid tickets use a simulated checkout until Stripe is connected\|D-44]]). **Delivered:** "Not on sale yet", nothing opens, nothing sent | ✕ unmet (as delivered, the app behaves as FD-28 says) |
| J30 | S3 | A booth paid in the simulated checkout | "{price} · test payment, no money moved", never "{price} · paid" | ✅ `booth_invitations_test` |
| J31 | S3 | *Accept* answered `E_EXHIBITOR_01` (answered elsewhere) | The row is read again and shown as it is ("YOUR BOOTH"), no error | ✅ `booth_invitations_test` |
| J32 | S3 | An assigned booth with a file request | "Booth A07"; the request "Due {date}", "1 to send"; *Upload* sends it (`PUT …/file-requests/:requestId`); its name shows, with *Replace*, and "All sent" | ✅ `booth_invitations_test` |
| J33 | S3 | *Upload* refused `E_FILE_04` | "Choose a file you uploaded", "Couldn't send {file}", *Try again* | ✅ `booth_invitations_test` |
| J34 | S3 | The invitation's rows from the API | Every row read with its booth, price and file requests; an unassigned or empty booth reads as none; a paid accept refused `E_EVENT_04` | ✅ `booth_repo_test` |
| J35 | S3 | Open a sent file after 15 minutes | Its signed link is read again first ([[D-16 Files load from signed links that expire in 15 minutes\|D-16]]) | ⬜ not run |
| J36 | S3 | Every exhibitor screen | No "Message the organizer" anywhere | ⬜ not run |
| J37 | S3 | Upload progress and cancel on a file request | Progress shown; cancel stops it; *Try again* after a failure | ⬜ not run |
| J38 | S5 | An accepted booth, "AT THE EVENT" | "Discoverable via Gemma" off unless the row says on; tapping sends `{ discoverable: true }` as a JSON boolean and shows what the server answers; *Booth analytics* below | ✅ `booth_stats_test`, `booth_repo_test` (on only for a JSON true, [[B-34 Discoverable switch turns on for any string\|B-34]]) |
| J39 | S6 | *Booth analytics* | The counts as tiles (QR scans, Deck views …) for the server's default day (no `day` sent), "Day 1 · {date}" in the picker, the hours as bars ("10:00 · 7 scans"); another day reads `?day=` and its counts replace the tiles | ✅ `booth_stats_test` |
| J40 | S6 | The same screen | Rings opened and video views tiles; nobody listed for opening the Ring (no "Who opened your Ring") | ⬜ not run |
| J41 | S6 | Pick a day, then another before the first answers; a day that failed | The slow answer never lands over the day picked after it; a failed day can be picked again | ✅ `booth_fixes_test` |
| J42 | S6 | Leads | "{n} leads", newest first; each with name, "{headline} · {company} · Connected" or "· Met"; "!pinname" when no name | ✅ `booth_stats_test` |
| J43 | S6 | A lead whose card shows contacts and links | Every key their card shows (headline, company, location, email, phone, links) and nothing else | ✅ `booth_stats_test`, `booth_fixes_test` |
| J44 | S6 | More leads than a page | *Show more* reads the next page, then is gone | ✅ `booth_stats_test` |
| J45 | S6 | A quiet day with no leads | "Nothing counted on this day yet."; "No leads yet. People who connect with you at the event show here."; no *Export leads* | ✅ `booth_stats_test` |
| J46 | S6 | *Export leads* | The server's CSV, fetched once, to the share sheet as `leads.csv`, `text/csv`, the bytes as sent (`name,pinName,…`) | ✅ `booth_stats_test` |
| J47 | S6 | Export on a phone | The phone's share sheet opens with the file | ⬜ not run |
| J48 | S6 | Deck and video views after s55 sends them | Their tiles count them | ⬜ not run ([[FD-27 Events During Frontend Delivery\|FD-27]]) |

## Screen states

| Screen | State | Expected rendering |
|---|---|---|
| [[Screen Index#s63\|s63]] setup | new | "Your company", "Step 1 of 4 · Company" |
| s63 setup | draft | "Step {n} of 4 · {step} · draft saved", the fields filled; *Later* offered |
| s63 setup | draft unreadable | "Couldn't open your draft." · *Try again* |
| s63 setup | Finish refused | "One thing before it goes live", the step with the missing field marked "{FIELD} · NEEDED TO FINISH" |
| s63 setup | finished | "{name} is live" · *Invite your team* |
| Team on the stand | owner only | "Only you so far" · *Invite your team* |
| Team on the stand | not approved | "Waiting for the organizer's approval", read-only |
| Booth invitations | none | "No invitations yet" |
| Booth invitations | some | "NEEDS YOUR ANSWER", then "ANSWERED" |
| One invitation | free, waiting | *Accept invitation*, *Decline* |
| One invitation | paid, waiting | "Not on sale yet", no *Accept* |
| One invitation | accepted | "YOUR BOOTH": "Not assigned yet" or "Booth {code}"; the payment; the team; *Discoverable via Gemma*; *Booth analytics*; the file requests |
| One invitation | declined | "Declined", no *Accept* |
| [[Screen Index#s65\|s65]] analytics | quiet day, no leads | "Nothing counted on this day yet." · "No leads yet. People who connect with you at the event show here." · no *Export leads* |
| s65 analytics | with leads | "{n} leads", *Show more* while there are more, *Export leads* |

## Flow diagram

```mermaid
flowchart LR
  s72[s72 My companies] -->|YOUR BUSINESS ACCOUNT| s63[s63 setup 1→4]
  s50[s50 Exhibiting? · Set up] --> s63
  s63 -->|Finish| live[company ACTIVE · Ring formed]
  live --> cd[Company detail]
  cd -->|Booth invitations| list[Booth invitations]
  list --> inv[One invitation]
  inv -->|Accept free / Decline| inv
  inv --> team[Team on the stand]
  inv --> s65[s65 Booth analytics]
  s65 -->|Export leads| share[share sheet]
```

## Error copy

| ErrorCode | Where | Copy shown |
|---|---|---|
| `E_BUSINESS_01` | s63 reopening a draft | "Couldn't open your draft." · *Try again* |
| `E_BUSINESS_07` | s63 step 1 | "You already have a business" · *Open {name}* |
| `E_BUSINESS_08` | s63 *Finish* | "One thing before it goes live", the field "{FIELD} · NEEDED TO FINISH" |
| `E_BUSINESS_09` | Team on the stand *Save* | "No longer on your team" on the person |
| `E_EXHIBITOR_01` | One invitation *Accept* / *Decline* | none: the row is read again and shown as it is |
| `E_EXHIBITOR_04` | Team on the stand *Save* | "Not saved" · "Already registered for this event" on the person |
| `E_EVENT_04` | One invitation, a paid booth | never reached: the app shows "Not on sale yet" and sends nothing |
| `E_FILE_04` | One invitation *Upload* | "Choose a file you uploaded" · "Couldn't send {file}" · *Try again* |

## Verdict

- Run on: 2026-12-09 · build: `social_pin` `main` `081ac8d` (the working tree clean at that commit), Flutter 3.47.5; `flutter analyze` no errors (28 infos, 3 warnings, none in `lib/src/features/exhibitor/`); `flutter test` 1,894 passing; `flutter test test/features/exhibitor` 52 of 52 passing, against a faked API, the file picker and the share sheet faked; no emulator, device or development API · result: **failing**, on the story part only: 34 rows ✅, J29 ✕, 13 rows ⬜ not run (J1, J8, J9, J11, J21, J22, J23, J35, J36, J37, J40, J47 need a device or the development API; J48 waits on FD-27: see `pending`) · failing rows: J29 · story parts unmet: S3 the paid booth's checkout (the same part [[QB-24 Exhibitor QA Backend|QB-24]] holds unmet against BD-24) · bugs: none · FD-28 matches what the app does: nothing flagged.
- Not in the story's criteria, noted for the PM: the app keeps no cache and does not read the booth again when it comes back to the foreground (FD-28 *Deviations*); *Discoverable via Gemma* sits on the accepted invitation, per event, not on s64 (FD-28 explains why); counted as S5 fulfilled.

## Log

- 2026-12-09 · `docs/qa/M-05-events/F-24-exhibitor/QF-12-failing` · written from [[S-59 Exhibitor Story]] S1, S2, S3, S5, S6 and [[FD-28 Exhibitor Frontend Delivery]]; run on `social_pin` `main` `081ac8d` against a faked API: failing on S3's paid booth (unmet, addressed to BD-24), 13 rows not run (`pending`), no bug · flagged nothing
