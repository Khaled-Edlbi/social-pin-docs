---
id: S-19
type: story
module: identity
feature: view-as
status: approved
scope: feature
screens: [s10, s31, s44, s62]
approvedBy: "Omar Fostok"
approvedAt: 2026-12-21
owner: "Omar Fostok"
related: ["S-02 Auth & Sign-up Story", "D-15 Several Rings per connection, remove or disconnect", "D-14 Shared with me lists people, never the Ring", "D-16 Files load from signed links that expire in 15 minutes", "D-18 Ring names shown when joined knowingly", "ND-12 What the badge QR encodes", "ND-22 Public web page by Pin name", "S-14 Profiles & Pin Name Story", "S-17 Ring Projection Story", "S-23 Connections Story", "F-03 Counts"]
created: 2026-10-18
updated: 2026-12-21
tags: [story, story/approved, module/identity, layer/business]
---

# View As & Pin Views · User Story

> ⚠ Affected by [[FD-17 View As & Pin Views Frontend Delivery]] (2026-11-09): shipped on social_pin rings/F-11/honest-rings @ 0005f00 with these differences: S7 Save contact asks for no contacts permission (the phone's own editor needs none, so no denied state) and carries no nickname; S2 the audience face has no disabled Save contact / Connect; S3 a file row shows its name, not its size; S6 View as still opens on an expired Ring from s14 and reads This Ring has expired; S1 s10 shows a card from sign-up while the new Ring's view is slow

> ⚠ Affected by [[BD-18 Badge & QR Backend Delivery]] (2026-11-08): S3: a scanned badge now resolves with GET /views/qr/:token (backend main 1c460b0), not GET /views/ring/:ringId; the QR carries https://socialpin.me/q/<token>, never a Ring id

> ⚠ Affected by [[S-23 Connections Story]] (2026-11-04): S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.

**Feature:** [[F-12 View As & Pin Views]] · **Status:** Approved 2026-12-21 by Omar Fostok (S1 retired from sign-up); before that approved 2026-11-09 by khaled (S4 and S5 now follow D-15: the Ring the viewer was put in first; before: approved 2026-10-29 by Omar Fostok, first approved 2026-10-25 by khaled; reworked 2026-10-29 by the design review: S1, S2, S3, S7 changed) · **Frontend Requirements:** [[FR-12 View As & Pin Views Frontend Requirements]] · **Backend Integration:** [[BI-09 View As & Pin Views Backend Integration]]

Two people, one screen component. The owner flips to "View as" to see a Ring exactly as its members do: the "aha" that teaches the whole model. A viewer scans a badge or types a `!pinname` and gets the one perspective they are allowed, with no hint of which Ring that is or whether other Rings exist. Both render the same shape from the same route, which is what makes the preview trustworthy. Photos and files load from signed links that expire in 15 minutes ([[D-16 Files load from signed links that expire in 15 minutes]]).

## Persona

A Ring owner in onboarding ([[Screen Index#s10|s10]]) or on Ring data flipping to the audience view ([[Screen Index#s31|s31]]); and a viewer, member or stranger, who just scanned a badge or looked up a handle ([[Screen Index#s44|s44]]).

## Stories

### S1 · View as teaser ([[Screen Index#s10|s10]])

*Retired 2026-12-21 (sign-up round, APP_READY_PLAN S5): sign-up ends on "You're all set" ([[S-02 Auth & Sign-up Story|Auth & Sign-up · S7]], [[S-18 Rings Story|Rings · S1]]) and s10 is no longer shown; View As stays on each Ring (s31, S2). Kept as the record of what was approved.*

**As a** new user **I want** to see my first Ring the way its audience will, and the way I see it **so that** I understand what a Ring is before I reach Home.

Acceptance criteria:
- [ ] s10 appears after "Create Ring" on s09 ("Later" goes straight to Home), with "{ring} is ready".
- [ ] It shows **the labelled card** the Ring's members get (`GET /views/ring/:ringId` with the new Ring's id), **with no flip** and no Ring picker: the title "**This is what {ring} sees**", "Each Ring gets its own version of you. Nothing else of yours shows, not even that the Ring exists.", and under the card "Members of {ring} see this card."
- [ ] While the Ring's view is slow, it shows a preview built from what I entered on s09 ("A preview from what you entered here. Your live card shows once it loads.").
- [ ] When what the Ring shows didn't all save: "Finish it in {ring}: open it from the Rings tab, then What they see." and Try again.
- [ ] "**Go to the app**" → Home; "You can open View as any time from a Ring." The flip is s31's (S2).
- [ ] Works on a Ring with almost nothing set: the name from the profile and whatever s09 set; the rest absent.

### S2 · View as, the flip ([[Screen Index#s31|s31]])

**As a** Ring owner **I want** to flip from my editor to the audience view and back, and see where each field goes **so that** I trust a Ring before I share it.

Acceptance criteria:
- [ ] "View as <Ring>" on s14 invalidates the cached view and calls `GET /views/ring/:ringId` with the owner's own Ring id; the response is byte for byte what a member gets.
- [ ] The flip is a perspective transition between "your view" and "their view", continuous and reversible; the audience view is clearly marked as a preview. The Ring chips (my live Rings) stay put on both faces, so I step through audiences; an expired Ring reads "This Ring has expired" (404 `E_RING_ACCESS_02`) instead of a view.
- [ ] **The audience face** ("WHAT <RING> SEES") is the card (S3), with Save contact and Connect shown as the viewer sees them but **disabled** (it's me).
- [ ] **The owner face** ("YOUR VIEW · OWNER"):
  - my name, then "All N fields · N Rings · N connections" (my totals; counts are [[F-03 Counts]]');
  - **WHERE EACH FIELD GOES**: each field, link, custom field and file I have with the Rings that show it: "**Every Ring**", a list ("Clients, Company"), "**<Ring> only**", or "**Hidden**"; the name always reads "Every Ring"; what reaches no one is marked differently;
  - the three counts for the Ring on the chip: **FIELDS** n/m, **SOCIALS** n/m, **BIO** "Own" or "Inherited";
  - "**Edit what <Ring> sees**" → s24 for that Ring.
- [ ] The owner face is **worked out on the phone** from my Rings' projections (and the main profile); nothing new for the backend.
- [ ] Hidden rows and off switches are absent from the audience face; `null` reads "Not shared"; `displayName` is the Ring's or the profile's full name, never the nickname.

### S3 · Scanned Pin from a badge ([[Screen Index#s44|s44]])

**As a** viewer **I want** a scanned badge to become the person's card **so that** I see what they chose to share with me.

Acceptance criteria:
- [ ] The scan resolves to `GET /views/ring/:ringId` (today the QR can only carry a Ring id; what it should carry is [[ND-12 What the badge QR encodes]]) and the detected code animates into the resolved profile card.
- [ ] **The top of the card**: the name (`displayName`, never the nickname); the **nickname** in a lighter style, in quotes ("“Nono”"), only when this Ring shows one; the headline and company ("Partnerships lead · Vertex Labs") when the Ring shows them; `!pinname`.
- [ ] Under it, **my own context** ("Scanned just now · TechSummit '26"): when and where I scanned, kept on my phone by the scan ([[F-18 Badge & QR]]), never sent by the view.
- [ ] Then "WHAT <NAME> SHARES WITH YOU": the shared fields, links, custom fields, widgets, and the sensitive rows only when not `null`.
- [ ] **The photo** from the view's `avatarUrl`; **each attachment** with its name and size (no date: a file is never replaced), opening (PDF, image) or downloading from its `url`. Both are signed links valid 15 minutes ([[D-16 Files load from signed links that expire in 15 minutes]]): when one has expired, the app reads the view again; it never builds a link itself. Not available yet: the view doesn't carry the links until the backend ships D-16; until then, a placeholder and no download.
- [ ] Any 404 reads "This profile isn't available to you", with no cause given.
- [ ] **Save contact** and **Connect** (S7). Connect sends a request ([[S-23 Connections Story|Connections · S8–S12]], waiting on [[ND-10 How Connect addresses the scanned person]]); it is disabled until then. The prototype links it to s46, the owner's "accept" screen; that's a placeholder.
- [ ] The **⋯** menu holds **Block** ([[S-23 Connections Story|Connections · S25]]) and, later, Report; disabled until block exists.

### S4 · Open someone by Pin name ([[Screen Index#s44|s44]], reached from [[Screen Index#s38|s38]])

**As a** viewer **I want** to type `!sara` and get her profile **so that** I can find someone I met without a scan.

Acceptance criteria:
- [ ] `GET /views/pin/:pinName` without the `!`; the answer is the perspective of the Ring of hers I was **put in first** (my oldest live membership), whatever her default Ring is ([[D-15 Several Rings per connection, remove or disconnect]]). Adding me to another of her Rings later doesn't change what I see first. *Changed 2026-11-09 on khaled's word; it was "her default Ring if I am in it, else the oldest Ring".*
- [ ] The same one-message 404 for "no such name", "not shared" and "blocked"; no retry hint differs by cause.
- [ ] My own handle renders my default Ring's view, which doubles as a quick self-check.
- [ ] A public web page by Pin name is a separate question: [[ND-22 Public web page by Pin name]].

### S5 · Flip between the perspectives I hold (journey, no prototype screen)

**As a** viewer in several of one person's Rings **I want** to flip between them **so that** I see each side they gave me.

Acceptance criteria:
- [ ] `GET /views/user/:userId/perspectives` returns an array in a stable order: the Ring I was put in first, then the others in the order I was put in them ([[D-15 Several Rings per connection, remove or disconnect]]), so View 1 is always the one `GET /views/pin` shows; the switcher labels them "View 1 / View 2" or by `themeConfig`, never by a Ring name. *Changed 2026-11-09 on khaled's word; it was "default Ring first, then oldest".* The owner's own perspectives keep their default Ring first.
- [ ] An empty array renders "Nothing shared with you", not an error.
- [ ] The person's `userId` comes from a connection or a scan payload, never from a view.

### S6 · An expired Ring has no preview (journey, [[Screen Index#s62|s62]])

**As a** Ring owner **I want** the post-event sheet to avoid a broken preview **so that** I can decide keep / merge / delete without a 404.

Acceptance criteria:
- [ ] s62 does not call `GET /views/ring/:id` on an expired Ring; it uses the Ring row and the owner projection instead.
- [ ] The owner's View as is offered only on live Rings.

### S7 · After the card: Connect or save the contact (journey, [[Screen Index#s44|s44]])

**As a** viewer **I want** to ask for access or keep the person in my phone **so that** the encounter is not lost.

Acceptance criteria:
- [ ] **Save contact** sits **next to** *Save for later* ([[S-37 Badge & QR Story|Badge & QR · S8]]), not instead of it, and is shown **only when the card shares a phone number** (decided by Omar Fostok, 2026-11-09). It opens the phone's own "new contact" screen, pre-filled with **only what this card shows me**: the name (the nickname as the contact's nickname), the headline and company, email, phone, the links (as URLs), and the photo (from `avatarUrl`, while its link is valid). No Ring, no owner id, no hidden field. I can edit it before saving.
- [ ] The app asks for the **contacts permission** the first time; denied: a short message with a link to the phone's settings, and nothing saved.
- [ ] "Connect" waits on [[S-23 Connections Story|Connections · S8–S12]].
- [ ] **For the designer:** s44 keeps "Save for later" and gains "Save contact" beside it, only when the card shares a phone number.

## States and motion the design asks for

- State ([[Wireframe Brief#QR scan|§4.5]]): scanning, no camera permission, invalid code, resolved profile; plus "not available" (one message), expired (owner only), preview frame, an expired photo or file link (refetched), contacts permission asked / denied.
- Motion: View as is a flip / perspective transition, continuous and reversible (signature motion 10); a scanned code animates into the resolved profile card (signature motion 5). Reduced motion: cross-fade.

## Rules the backend already enforces

- All three routes return `RingProfileViewEntity` and resolve access **first** through `RingAccessService`.
- `GET /views/pin/:pinName` looks up the normalised handle then `resolveDefaultAccess`: the owner's own Rings for the owner; otherwise, after the mutual-block check, the live Rings the viewer is a live member of, default first then oldest; the first is rendered. **Not yet D-15's order:** S4 and S5 now ask for the Ring the viewer was put in first (backend work, BD-12). No profile, no live Ring or a block throw the **same** 404 `E_RING_ACCESS_01`, asserted by specs.
- `GET /views/ring/:ringId` uses `assertRingReadable`: not live is 404 `E_RING_ACCESS_02` (owner included); the owner passes; blocked or non-member gets the not-shared 404.
- `GET /views/user/:userId/perspectives` returns one projection per accessible Ring in order, an empty array when nothing is shared.
- Rendering goes through `selectRingProfileProjection` (hidden rows excluded) and `toView` (sensitive fields gated by `show*`). Nothing in the entity names the Ring, the owner's user id or the membership.

## Open questions

- No decision blocks the read path. What the badge QR carries is [[ND-12 What the badge QR encodes]] ([[S-37 Badge & QR Story|Badge & QR · S7–S12]], [[S-37 Badge & QR Story|Badge & QR · S13–S18]]); until then a Ring id in the QR is temporary.
- Decided: [[D-16 Files load from signed links that expire in 15 minutes]] (S3, S7: the photo and the files); building it is the backend's.
- Later, not in v1: a list of saved cards inside the app (S7 saves to the phone's contacts instead).

## Log

- 2026-11-09 · flagged [[BD-12 View As & Pin Views Backend Delivery]]: S-19 S4/S5 now follow D-15 (2026-11-09, khaled): GET /views/pin and the perspectives list start from the Ring the viewer was put in first (oldest live membership), then the others in the order they were added; the owner's own lookup keeps their default Ring first; backend work for /backend
- 2026-11-09 · flagged [[BD-08 Ring Access Engine Backend Delivery]]: S-19 S4/S5 now follow D-15 (2026-11-09, khaled): GET /views/pin and the perspectives list start from the Ring the viewer was put in first (oldest live membership), then the others in the order they were added; the owner's own lookup keeps their default Ring first; resolveAccessibleRings orders by the viewer's membership, for /backend
- 2026-11-09 · flagged [[FR-12 View As & Pin Views Frontend Requirements]]: S-19 S4/S5 now follow D-15 (2026-11-09, khaled): GET /views/pin and the perspectives list start from the Ring the viewer was put in first (oldest live membership), then the others in the order they were added; the owner's own lookup keeps their default Ring first; for /frontend: View 1 is the Ring the viewer was put in first
- 2026-11-09 · flagged [[QB-14 View As & Pin Views QA Backend]]: S-19 S4/S5 now follow D-15 (2026-11-09, khaled): GET /views/pin and the perspectives list start from the Ring the viewer was put in first (oldest live membership), then the others in the order they were added; the owner's own lookup keeps their default Ring first; the perspectives-order rows change, for /qa after the backend change ships
- 2026-11-09 · flagged [[QB-09 Ring Access Engine QA Backend]]: S-19 S4/S5 now follow D-15 (2026-11-09, khaled): GET /views/pin and the perspectives list start from the Ring the viewer was put in first (oldest live membership), then the others in the order they were added; the owner's own lookup keeps their default Ring first; B58's expectation (D-15) is now also the story's, re-run after the backend change ships, for /qa
- 2026-11-09 · `tickets/pm/M-01-identity/F-12-view-as/S-19-save-contact` · S7 Save contact sits next to Save for later (S-37 S8), not instead of it, only when the card shares a phone number; decided by Omar Fostok, the story stays approved
- 2026-11-09 · flagged [[FR-12 View As & Pin Views Frontend Requirements]]: S7 Save contact sits next to Save for later, not instead of it, only when the card shares a phone number
- 2026-11-12 · `tickets/pm/M-01-identity/F-12-view-as/S-19-app-778d9b4` · S1 (s10) matched to the app: the first View as shows the labelled card with no flip and no Ring picker, "This is what {ring} sees", a preview from sign-up while the view is slow, and "Go to the app"; decided by Omar Fostok 2026-11-11, app 778d9b4. The story stays approved. Flagged [[FR-12 View As & Pin Views Frontend Requirements]] and [[FD-17 View As & Pin Views Frontend Delivery]]
- 2026-12-21 · `tickets/pm/M-01-identity/F-12-view-as/S-19-sign-up-round` · S1 View as teaser (s10) retired: sign-up ends on "You're all set" (APP_READY_PLAN "Sign-up round", S5; S-02 S7, S-18 S1); View As stays on each Ring (S2). New scope, waiting on product approval
- 2026-12-21 · flagged [[FR-12 View As & Pin Views Frontend Requirements]]: S1 View as teaser (s10) retired: sign-up ends on You're all set; View As stays on each Ring (S2); waiting on product approval
