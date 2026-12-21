---
id: S-08
type: story
module: identity
feature: onboarding-imports
status: approved
scope: feature
screens: [s03, s03a, s03b, s04, s05]
approvedBy: "khaled"
approvedAt: 2026-10-25
owner: "Omar Fostok"
related: ["D-02 One main profile every Ring starts from", "S-02 Auth & Sign-up Story", "S-14 Profiles & Pin Name Story"]
created: 2026-10-18
updated: 2026-12-21
tags: [story, story/approved, module/identity, layer/business]
---

# Onboarding Imports · User Story

**Feature:** [[F-05 Onboarding Imports]] · **Status:** Approved 2026-10-25 by khaled · **Frontend Requirements:** [[FR-05 Onboarding Imports Frontend Requirements]] · **API Integration:** not yet (backend not built)

A new user has just verified their code and does not want to type a profile from scratch. They start from something they already have: a LinkedIn account, a paper business card, or a portfolio URL. The import proposes fields, the user reviews each one (include / skip, edit inline), and the confirmed fields populate the **main profile** (headline, role, company, location, photo, bio, and the full name), which every Ring then follows field by field, the first Ring included ([[Wireframe Brief#LinkedIn profile import|§3.3]], [[D-02 One main profile every Ring starts from]]). Nothing is written before the user confirms.

## Persona

A new user between Verify ([[Screen Index#s02|s02]]) and Claim your Pin ([[Screen Index#s06|s06]]), still inside the onboarding narrative with the ring progress indicator on screen. Professionals with a LinkedIn presence or a stack of cards; the "fill it in myself" path must stay one tap away at every step.

## Stories

### S1 · Start from ([[Screen Index#s03|s03]])

**As a** new user **I want** to choose where my profile starts from **so that** I type as little as possible.

Acceptance criteria:
- [ ] Four options: Import from LinkedIn (→ s04), Scan a paper business card (→ s03a), Behance or a portfolio URL (→ s03b), Fill it in myself (→ s06). *Since 2026-12-21 the wording, order and routes are S9's: "Type it myself" → the Name step.*
- [ ] Options whose backend does not exist are visible but marked "coming soon" and do not navigate; "Fill it in myself" always works.
- [ ] The ring progress indicator keeps its position; this step does not fill a segment until the import is confirmed or skipped.

### S2 · Importing from LinkedIn ([[Screen Index#s04|s04]])

**As a** new user **I want** to hand off to LinkedIn and come back with my profile **so that** my name, headline, company and photo are filled in.

Acceptance criteria:
- [ ] OAuth hand-off, return, then an "importing" state while candidate fields are fetched.
- [ ] "Skip and fill it in myself" is available during the wait and leads to s06 without writing anything.
- [ ] OAuth cancelled or failed, and permissions denied, each show a message and return to s03.
- [ ] Nothing is written to the profile on this screen; the result goes to s05.

### S3 · Scan a card ([[Screen Index#s03a|s03a]])

**As a** new user **I want** to photograph my business card **so that** the printed fields become my profile.

Acceptance criteria:
- [ ] Camera view with a card guide; "Use this card" sends the image for recognition and continues to s05 with the candidates; "Type it in instead" goes to s06.
- [ ] Camera permission denied shows the fallback copy and the manual path.
- [ ] The card image is treated as a temporary upload; it is not attached to any Ring.

### S4 · Portfolio URL ([[Screen Index#s03b|s03b]])

**As a** new user **I want** to paste my Behance or portfolio link **so that** my headline, bio and links are proposed from it.

Acceptance criteria:
- [ ] URL field with client validation (absolute `http(s)`); "Import from this site" continues to s05; "Skip for now" goes to s06.
- [ ] A site that returns nothing usable shows "We couldn't read this page" and the manual path.

### S5 · Review import ([[Screen Index#s05|s05]])

*Retired 2026-12-21 by S9: imported values prefill each sign-up step instead, checked one at a time. Kept as the record of what was approved.*

**As a** new user **I want** to see every imported field with an include / skip toggle and edit it inline **so that** nothing lands on my profile without my say.

Acceptance criteria:
- [ ] Elements per §3.3: imported avatar, full name, headline / role, company, location, and a list of importable fields, each with a toggle and an editable value. Only the main profile's fields (headline, role, company, location, photo, bio) and the full name are imported; nothing else is added to the profile.
- [ ] The relationship imported data → main profile → every Ring is shown structurally (a short "your Rings start from this" strip); the first Ring shows these values because it follows the main profile, not because the import wrote to it.
- [ ] "Confirm & continue" writes only the included fields and proceeds to s06; "Skip" proceeds to s06 with nothing written.
- [ ] Partial import (some fields unavailable) shows the missing ones as empty and editable; nothing returned falls back to the manual path.
- [ ] Imported fields animate into their slots as a continuous "assembling your profile" sequence.

### S6 · Fall back to manual (journey, [[Screen Index#s06|s06]])

**As a** new user whose import failed **I want** to continue to the Pin name without losing progress **so that** onboarding never dead-ends.

Acceptance criteria:
- [ ] Every import screen has a one-tap route to the **Name** step (S9; it was s06, then *Profile basics* s05b).
- [ ] The full name typed on the Name step is sent as `fullName` on `POST /auth/complete-registration`, the only profile field registration accepts today.

### S7 · LinkedIn import → review → base profile

*From T-020 (status then: To do), merged 2026-10-27.*

Import endpoint returns candidate fields; confirm endpoint writes the chosen ones to the main profile (headline, role, company, location, photo, bio: [[D-02 One main profile every Ring starts from]]), which every Ring then inherits field by field.

Screens: [[Screen Index#s04|s04]] Importing · [[Screen Index#s05|s05]] Review import


### S8 · Business card scan and portfolio URL import

*From T-020b (status then: To do), merged 2026-10-27.*

How the card and the page are read is [[ND-21 How a business card and a portfolio page are read]]. Same review step as Onboarding Imports · S7, writing to the main profile ([[D-02 One main profile every Ring starts from]]).

Screens: [[Screen Index#s03a|s03a]] Scan a card · [[Screen Index#s03b|s03b]] Portfolio URL

### S9 · How to fill your profile ([[Screen Index#s03|s03]], step 1 of 9)

*Added 2026-12-21 (sign-up round), from the design "Social Pin sign-up: before and after", version 2 ([design](https://claude.ai/artifact/9t6JEH3ubZm4KEruCZSHFQ)). New scope: it replaces S1's wording and routes, retires S5 (Review import) and changes S6.*

**As a** new user **I want** the first step after Verify to say plainly how my profile gets filled **so that** I pick the quickest way without wondering what happens next.

Acceptance criteria:
- [ ] s03 is **step 1 of 9** ([[S-02 Auth & Sign-up Story|Auth & Sign-up · S7]]): "**How do you want to fill in your profile?**" · "Pick one. You'll check everything before it's saved."
- [ ] **The four choices stay**, in this order and with these lines:
  - **Import from LinkedIn** · "Photo, name and email";
  - **Type it myself** · "Takes about a minute";
  - **Scan a business card** · "Use your phone's camera";
  - **Use a portfolio link** · "Behance or your website".
- [ ] **Type it myself** goes to the **Name** step (S-02 S7). The three imports work as they do today, simulated on the phone, until their APIs come in a later round (S7, S8); nothing is sent for them.
- [ ] **An import prefills the steps; there is no Review import screen.** What an import finds fills **Name, Photo, Job title, Company and City**, and each value is checked on its own step, one at a time, where it can be changed or cleared before Continue. S5 (s05) is retired.
- [ ] A value found by an import is never written to the profile until its step is passed: the name with `complete-registration`, the rest after it ([[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S9]]).
- [ ] An import that finds nothing, or fails, goes on to the Name step with empty fields (S6).

## States and motion the design asks for

- State (§3.2, §3.3): OAuth cancelled / failed, permissions denied, importing, partial import, nothing returned, edit-before-import.
- Motion: the LinkedIn import assembly, imported fields animating into a profile being built, is signature motion 3 in §14 of the [[Wireframe Brief]]. Reduced motion: fields appear together with a fade.
- Motion: the ring progress indicator stays as the shared anchor across s03 → s05.

## Rules the backend already enforces

- Only `SocialIdentity` has a table; there is no import, review or confirm endpoint, no OCR and no scraping. Nothing in this feature can be called yet.
- Registration accepts `fullName` only; headline, role, company, location, the main photo and the main bio do not exist on `Profile` yet. [[D-02 One main profile every Ring starts from]] puts them there; until that is built, imported values have nowhere to go, and writing them to a Ring projection instead is not what was decided.
- Whatever the import writes must go through `ProfileService` (Pin-name uniqueness, default profile) and `RingProfileService` (the first Ring's projection); the import must never bypass them.

## Open questions

- Decided: [[D-02 One main profile every Ring starts from]]. S5 still waits for the main profile fields to be built (not ticketed yet).
- Which main-profile fields an import may overwrite without asking, when the profile already has values (D-02, *Still open*).
- Provider choice for card OCR and URL scraping ([[S-08 Onboarding Imports Story|Onboarding Imports · S8]]) — blocks S3 and S4.
- Whether a LinkedIn login (not only import) is offered on s01 depends on [[ND-01 Passwordless login]] and [[S-94 Linked Accounts (OAuth) Story|Linked Accounts (OAuth) · S7]].
- Answered 2026-12-21 (sign-up round): where imported details are checked once Review import goes: on each sign-up step they prefill (S9).

## Log

- 2026-12-21 · `tickets/pm/M-01-identity/F-05-onboarding-imports/S-08-sign-up-round` · **S9 How to fill your profile** added (APP_READY_PLAN "Sign-up round", design v2): the clearer words, the four choices kept (the three imports simulated until their APIs), imported values prefilling Name, Photo, Job title, Company and City; S5 Review import retired; S1 and S6 point to S9 and the Name step. Cleared the 2026-10-29 S-14 flag (s05b): Profile basics is now split into steps (S-14 S9). New scope, waiting on product approval
- 2026-12-21 · flagged [[FR-05 Onboarding Imports Frontend Requirements]]: S9 How to fill your profile: new words, the four choices kept (imports simulated), imported values prefill Name, Photo, Job title, Company, City; S5 Review import retired; new scope, waiting on product approval
