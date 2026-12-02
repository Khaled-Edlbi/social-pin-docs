---
id: QF-10
type: qa-frontend
module: shared-rings
feature: companies
status: draft
scope: feature
screens: [s68, s72, s73, s14, s15]
depends: ["FD-20 Companies Frontend Delivery"]
affects: []
related: ["S-29 Companies Story", "FR-15 Companies Frontend Requirements", "BI-21 Companies Backend Integration", "QB-20 Companies QA Backend", "QF-11 Delegated Admins QA Frontend", "FD-15 Ring Invitations & Join Frontend Delivery", "FR-24 Exhibitor Frontend Requirements", "GET /businesses/mine", "GET /businesses/:id", "POST /businesses/:id/leave", "POST /businesses/:id/organizer-request", "E_BUSINESS_01", "E_BUSINESS_02", "E_BUSINESS_04", "E_BUSINESS_05", "E_BUSINESS_06"]
pending: []
unmet: []
created: 2026-12-02
updated: 2026-12-02
tags: [qa-frontend, qa-frontend/draft, module/shared-rings, layer/qa]
---

# 🧪 Companies · QA Frontend

**Feature:** [[F-15 Companies]] · **Verifies:** [[FD-20 Companies Frontend Delivery]] against [[S-29 Companies Story]] · **Build:** `social_pin` `main` `f45ecbc` (contains `b6119d5`, FD-20's build) · **Verdict:** Draft (not run)

Expected behaviour of the screens, as artefacts: journeys, states and copy to check a build against, **not test code**. `status: passing` or `failing` after a run. A failing row is either a story part the delivery doesn't fulfil (`unmet`, the story shows ✕) or a bug filed against [[FD-20 Companies Frontend Delivery|FD-20]] (`pending`).

**On the development server:** nothing creates a business until [[F-24 Exhibitor]]'s setup ([[FR-24 Exhibitor Frontend Requirements|FR-24]]). Every row that needs **a listed company or a company Ring** is marked **⏸ F-24** in the *Dev* column: it can run against a fake API (`test/features/account/companies_test.dart`) but not on the development server. **✅ dev** rows run there today.

## Scope

s68 Me's *Companies* row; s72 My companies (PENDING, MEMBER OF, joining, YOUR WORK IDENTITY, YOUR BUSINESS ACCOUNT); s73 Company detail (header, RINGS IT SHARES WITH YOU, YOUR COLLEAGUES, MY ROLE HERE, EVENTS, Leave). The Ring screens a company Ring opens (s14, s15, the managed Ring) are checked here only as where a row leads; what an admin may do there is [[QF-11 Delegated Admins QA Frontend|QF-11]]'s. Joining itself is S-33's ([[FD-15 Ring Invitations & Join Frontend Delivery|FD-15]]).

## Journeys

| # | Story | Steps | Expected | Dev | Checked |
|---|---|---|---|---|---|
| F1 | S1 | Part of no company; open Me | The *Companies* row shows **no number** | ✅ dev (Patrol CO-01) | ⬜ |
| F2 | S1 | Part of one company or more; open Me | "Companies · N", N = `meta.total` | ⏸ F-24 | ⬜ |
| F3 | S1, S2 | Part of no company; open s72 | "You're not part of a company yet" / "Join a company Ring with an invitation, a code or a join QR."; no MEMBER OF, no footnote | ✅ dev (CO-01) | ⬜ |
| F4 | S1, P13 | Own no business; tap *Your business account* | The setup (s63) opens; back on s72, the list is read again | ✅ dev (CO-02) | ⬜ |
| F5 | S1, P13 | Own an `ACTIVE` business | The row is the company; tap → its s73 | ⏸ F-24 | ⬜ |
| F6 | S1, P13 | Own a `DRAFT` business | "Finish setting up {name}"; tap → the setup (**from the start**, a recorded deviation; FR-24 asks for the step reached) | ⏸ F-24 | ⬜ |
| F7 | S1 | Own a business `PENDING_REVIEW` / `REJECTED` / `SUSPENDED` | "{name} · Being reviewed" (no tap) / "{name} · Not approved" and "{name} · Suspended" (*Contact support* opens mail) — shown, **not decided in S-29** (FD-20 deviation; S-59 *Open questions*) | ⏸ F-24 | ⬜ |
| F8 | S2 | Part of a company; open s72 | **MEMBER OF · N**; each row: initials mark, name, badge *OWNER* / *ADMIN* / none; footnote "Leaving a company removes its shared Rings. Connections you made stay yours." | ⏸ F-24 | ⬜ |
| F9 | S2, P11 | My profile's company matches one row's name | My title ("Design lead", or "Team member" with no role) **only on that row** | ⏸ F-24 | ⬜ |
| F10 | S2, P15 | A row where I may see the people / may not | "22 people" (or "0 people") / no count | ⏸ F-24 | ⬜ |
| F11 | S2 | Tap *Join a company Ring* | S-33's code entry (s74) opens, nothing picked; back → s72 read again | ✅ dev | ⬜ |
| F12 | S2 | Tap *Scan a join QR* | The scanner opens | ✅ dev | ⬜ |
| F13 | S3 | An invitation to a company Ring waits | PENDING: "{company} invited you" / "From {name} · {Ring}", *Review* → S-33's review; never the Ring's purpose | ⏸ F-24 | ⬜ |
| F14 | S3 | An invitation no longer valid | *Dismiss*; the row leaves | ⏸ F-24 | ⬜ |
| F15 | S3 | My join request to a company Ring is pending | "Requested today / yesterday / N days ago · waiting on their admin", *Cancel*: the row goes at once; on failure it comes back with "Couldn't cancel" | ⏸ F-24 | ⬜ |
| F16 | S3 | My request was declined | "Not approved", *Dismiss* | ⏸ F-24 | ⬜ |
| F17 | S3 | An invitation or request to a **personal** Ring | Not listed on s72 (only rows with a `business`) | ✅ dev | ⬜ |
| F18 | S4, P10 | Open s72 with role and company on my profile / one of them / none | YOUR WORK IDENTITY always shown: *Shown as* "{role}, {company}" / the one I have / "Add your role and company"; tap → the profile editor | ✅ dev | ⬜ |
| F19 | S4 | Toggle *Show company on my Public Ring* | Saved at once on my default Ring (company and role together); reopening s24 of that Ring agrees; on failure the switch goes back with "Couldn't save. Try again." | ✅ dev | ⬜ |
| F20 | S5 | Open s73 of a company | Header: initials, name, "Verified · {domain}" when there's a domain, "{title} · joined {date}" (or "Joined {date}"), badge | ⏸ F-24 | ⬜ |
| F21 | S5, P9 | Tap the header | The company's card (s14) opens; no tap when there's no card Ring | ⏸ F-24 | ⬜ |
| F22 | S5 | Open s73 for a company I'm not part of (a stale id) | "You're no longer part of this company", back to s72 | ✅ dev (CO-03, 404 `E_BUSINESS_01`) | ⬜ |
| F23 | S6, D-18, P7 | The company's Rings I'm in, joined knowingly and placed | By name / "{company} card"; "22 people · until 12 Nov" each part only when sent; never colour or purpose | ⏸ F-24 | ⬜ |
| F24 | S6 | Tap a Ring row as owner / `MEMBER_MANAGER` / `CONTENT_MANAGER` or member | Own Ring's screen / the managed Ring / the card (s14) — the last for a `CONTENT_MANAGER` is FD-20's and FD-30's recorded deviation | ⏸ F-24 | ⬜ |
| F25 | S7 | Colleagues visible / not | YOUR COLLEAGUES · N with "{n} already in one of your Rings" (hidden at 0) / the section hidden, never "0" | ⏸ F-24 | ⬜ |
| F26 | S7 | *See your colleagues* with one Ring / several | That Ring's people / "Whose people?" then the Ring picked | ⏸ F-24 | ⬜ |
| F27 | S8 | MY ROLE HERE as admin / member | *Title* (→ profile editor); *Admin rights* "Can manage who's in {Ring}" / "Can edit what {Ring} shows"; nothing for a member | ⏸ F-24 | ⬜ |
| F28 | S8, D-39 | *Let {company} update my title* | On by default; toggling keeps it for the visit only; reopening shows on | ⏸ F-24 | ⬜ |
| F29 | S9 | Leave as a member / admin / team member in no Ring | "Leave {company}?" with "You leave its {n} Rings…" / the admin clause / "You'll no longer be on its team."; "Leaving…"; "You left {company}."; back on s72 the row collapses out (a fade with reduced motion); Me's count and Shared with me read again | ⏸ F-24 | ⬜ |
| F30 | S9 | Leave fails (offline) | "Couldn't leave. Try again."; nothing changes | ⏸ F-24 | ⬜ |
| F31 | S9, S11, P5 | Open s73 as the owner | "You own {company}. Hand it over before you leave."; no *Leave company* | ⏸ F-24 | ⬜ |
| F32 | S15 | Owner, no request yet / declined | EVENTS: *Organize events* / "Ask Social Pin to let {company} organize events."; tap → "Sending…", then "Pending · your request is waiting" | ⏸ F-24 | ⬜ |
| F33 | S15 | Owner, request approved | "You can create events in the Dashboard." | ⏸ F-24 | ⬜ |
| F34 | S15 | Admin or member | No EVENTS section | ⏸ F-24 | ⬜ |
| F35 | S10 | Removed from the company's last Ring, or a block with its owner, while s72 is open | Gone from the list on the next read (pull or reopen); no message | ⏸ F-24 | ⬜ |
| F36 | S14 | Sign out and back in | The list is read again from the server | ✅ dev | ⬜ |

## Screen states

| Screen | State | Expected rendering |
|---|---|---|
| [[Screen Index#s68\|s68]] | none / some / read failed | no number / "Companies · N" / no number |
| [[Screen Index#s72\|s72]] | loading | loading; nothing from an earlier visit |
| s72 | failed, nothing shown yet | the failure with *Retry* |
| s72 | failed, list on screen | the list stays |
| s72 | empty | "You're not part of a company yet" (F3) |
| s72 | PENDING | only when not empty; invitations then requests |
| s72 | MEMBER OF | rows, footnote |
| s72 | work identity | switch hidden until read; on / off |
| s72 | *Business account* | the six cases (F4–F7) |
| s72 | leaving | the left row collapses out, 280 ms; a fade with reduced motion |
| [[Screen Index#s73\|s73]] | loading / failed / loaded | loading / *Retry* / sections in order RINGS · COLLEAGUES · MY ROLE HERE · EVENTS (owner) · Leave |
| s73 | not part of it | "You're no longer part of this company", back |
| s73 | leaving / requesting | "Leaving…" / "Sending…"; the button waits |

## Flow diagram

```mermaid
flowchart LR
  s68["s68 Me · Companies"] --> s72["s72 My companies"]
  s72 -->|row| s73["s73 Company detail"]
  s72 -->|Business account: none / DRAFT| s63["s63 setup (F-24)"]
  s72 -->|Business account: ACTIVE| s73
  s72 -->|Join a company Ring / Review| s74["s74 S-33 join flow"]
  s72 -->|Shown as| ed["Profile editor"]
  s73 -->|header| s14["s14 company card"]
  s73 -->|Ring: owner| own["Own Ring"]
  s73 -->|Ring: MEMBER_MANAGER| man["Managed Ring (QF-11)"]
  s73 -->|Ring: CONTENT_MANAGER / member| s14
  s73 -->|Leave| s72
  s73 -->|404| s72
```

## Error copy

| ErrorCode | Where | Copy shown | Dev |
|---|---|---|---|
| 404 / `E_BUSINESS_01` | s73 read | "You're no longer part of this company", back to s72 | ✅ dev |
| 404 | Leave | counts as left: "You left {company}." | ⏸ F-24 |
| `E_BUSINESS_02` | Leave | "The owner can't leave their company" | ⏸ F-24 |
| `E_BUSINESS_04`, `E_BUSINESS_06`, `E_BUSINESS_05`, `E_BUSINESS_01` | *Organize events* | no error; s73 read again | ⏸ F-24 |
| other | *Organize events* | "Couldn't send. Try again." | ⏸ F-24 |
| other | Leave | "Couldn't leave. Try again." | ⏸ F-24 |
| any | *Cancel* / *Dismiss* a request | the row comes back, "Couldn't cancel" (404 counts as done) | ⏸ F-24 |
| any | *Show company on my Public Ring* | the switch goes back, "Couldn't save. Try again." | ✅ dev |
| `E_BUSINESS_07` | the setup | not handled (FD-20 deviation; FR-24) | ⏸ F-24 |

## Verdict

- Run on: — · build: `social_pin` `main` `f45ecbc` (not pushed to the remote at the time of writing) · result: — · failing rows: — · story parts unmet: — · bugs: —
- Runnable on the development server today: F1, F3, F4, F11, F12, F17, F18, F19, F22, F36 (Patrol CO-01–CO-03 cover F1, F3, F4, F22). Everything else waits on F-24's setup creating a business.
- Known deviations, recorded in [[FD-20 Companies Frontend Delivery|FD-20]] and its `pending`, not counted as failures: F6 from the start, F7 undecided, `E_BUSINESS_07` unhandled, logos as initials, the title switch on screen only.

## Log

- 2026-12-02 · `docs/qa/M-03-shared-rings/F-15-companies/QF-10-QF-11-f45ecbc` · written from [[S-29 Companies Story]] and [[FD-20 Companies Frontend Delivery]] for `social_pin` `main` `f45ecbc`: 36 journeys, screen states, flow, error copy; rows needing a listed company or a company Ring marked ⏸ F-24. `draft` until a run.
