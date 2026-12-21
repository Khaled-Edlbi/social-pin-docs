---
id: S-18
type: story
module: identity
feature: rings
status: approved
scope: feature
screens: [s08, s09, s16, s17, s18, s19, s20, s21, s22, s26, s27, s28, s62]
approvedBy: "Omar Fostok"
approvedAt: 2026-12-21
owner: "Omar Fostok"
related: ["S-02 Auth & Sign-up Story", "D-45 Each attendee owns their own Event Ring", "D-04 Ring settings at launch and their defaults", "D-05 Inherit per field, copy without members", "D-14 Shared with me lists people, never the Ring", "D-15 Several Rings per connection, remove or disconnect", "D-18 Ring names shown when joined knowingly", "S-15 Ring Access Engine Story", "S-16 Ring Members Story", "S-17 Ring Projection Story", "S-23 Connections Story", "S-33 Ring Invitations & Join Story", "S-89 Gemma AI Story", "D-28 Scan someone in is not in the MVP", "D-35 A join code can be shown as a QR", "S-19 View As & Pin Views Story", "D-66 The default Ring is called the Core Ring", "D-57 Five Rings you made yourself, no paid extra in the MVP", "D-45 Each attendee owns their own Event Ring", "D-40 The bell count, the tab cross-fade and Go Pro coming soon stay", "POST /rings", "POST /rings/:id/copy", "POST /rings/:id/default", "POST /auth/complete-registration"]
created: 2026-10-18
updated: 2026-12-21
tags: [story, story/approved, module/identity, layer/business]
---

# Rings · User Story

> ⚠ Affected by [[FD-12 Rings Frontend Delivery]] (2026-11-09): app rings/F-11/honest-rings @ 0005f00: S4 'Not available yet' lines are stale (Copy is built; step 2 lists my connections, GET /connections); S1 the s08 templates leave Email (Work, Events) and Personal's photo off, s09 has no such row; S4 the Ring is still created at the end, picked people added after Create; S6 Delegated admins shows on company Rings only (S-31 A1), the S-31 · S6 link is stale; motion: a new Ring forming and delete collapsing out are not built (only s62's) (/pm)

> ⚠ Affected by [[BD-11 Rings Backend Delivery]] (2026-11-05): backend main 12172c6: S3 per-person Shared with me, S4 copy (POST /rings/:id/copy), S7 the server refuses a temporary default (409 E_RING_09) and S9 the six settings are built; their 'Not available yet' lines are stale except Ring names when joined knowingly (F-09) and the join/invite/save flows (F-17) (/pm)

> ⚠ Affected by [[S-31 Delegated Admins Story]] (2026-11-05): S-31 was rewritten (2026-11-05) to match the app's one Edit Ring screen, with rules A1–A7 decided inside the story (no decision cards): company Rings only; an admin must be a member of the Ring; two levels (edit what it shows / also manage who's in it), owner-only appointing; member-managers change the joining settings, who it's for, delete and default stay owner-only; Rings you manage on My Rings and Company detail; rights end on removal, leaving the Ring or the company, silently. The old Delegated Admins · S6 (T-006, the admin routes) is now its 'What the backend has to build'; the levels are S3/A3. Repoint the links that name Delegated Admins · S6.

> ⚠ Affected by [[S-23 Connections Story]] (2026-11-04): S-23 was rewritten as one set of parts, so the part numbers moved: Connections · S8–S12 (send, blocked pair, inbox, sent, notify) → S2–S4; S13–S18 (accept, window, Ring kept private, decline, errors) → S5–S7; S19–S24 (contacts, detail, shares, roster names, wizard, in common) → S8–S12; S25 (block) → S13; S26 (introduce) → S9 and Open questions. Repoint the links that name the old parts.

**Feature:** [[F-11 Rings]] · **Status:** Approved 2026-12-21 by Omar Fostok (first approved 2026-10-25 by khaled; reworked 2026-10-29 by the design review: S1, S2, S3, S4, S5, S6, S7, S9 changed; S10 and S11 added and approved 2026-12-21) · **Frontend Requirements:** [[FR-11 Rings Frontend Requirements]] · **Backend Integration:** [[BI-08 Rings Backend Integration]]

A person has one profile and many audiences. A Ring is one audience bound to one perspective: Family, Clients, Company, a temporary Event Ring. The owner creates Rings, names and colours them, gives them a window, picks the default (what a scanned badge or a Pin-name lookup resolves to), and, when a temporary Ring lapses, decides whether to keep it, merge it into another, or let it go. Each Ring has a few settings (who it's for, who can join, approve each request, what members may do), all private by default ([[D-04 Ring settings at launch and their defaults]]). Members see the people who share with them on a separate list, never the owner's roster, and never a Ring's name unless they joined it knowingly ([[D-14 Shared with me lists people, never the Ring]], [[D-18 Ring names shown when joined knowingly]]).

## Persona

A Ring owner on My Rings ([[Screen Index#s16|s16]]), in the create wizard ([[Screen Index#s18|s18]] – [[Screen Index#s21|s21]]), on the edit screens, or on the post-event sheet ([[Screen Index#s62|s62]]); and a member on Shared with me ([[Screen Index#s17|s17]]).

## Stories

### S1 · First Ring ([[Screen Index#s08|s08]], [[Screen Index#s09|s09]])

**As a** new user **I want** to see my default Ring and create a first real one from a template **so that** I learn Rings by doing.

Acceptance criteria:
*Changed 2026-12-21 (sign-up round, APP_READY_PLAN, design v2 [design](https://claude.ai/artifact/9t6JEH3ubZm4KEruCZSHFQ)): two templates, one tap creates the Ring, sign-up ends on "You're all set". New scope. The s09 criteria further down are no longer part of sign-up and are kept as the record of what was approved.*

- [ ] s08 is **step 9 of 9** of sign-up ([[S-02 Auth & Sign-up Story|Auth & Sign-up · S7]]): "**Create your first Ring**" · "A Ring is a group of people. You decide what each Ring can see about you."
- [ ] **Two templates**, Work picked to start; there is no Events template (Event Rings come when you join an event, [[D-45 Each attendee owns their own Event Ring|D-45]]):

  | Template | Line on the card | Name | What it shows (on) | Window |
  |---|---|---|---|---|
  | **Work** (picked to start) | "For colleagues and clients: job title, company, email" | "Work" | Headline, Role & company, Booking link, Email | none |
  | **Personal** | "For friends and family: phone and photos" | "Personal" | Phone, the photo | none |

  A field that can't be switched on yet is left off.
- [ ] **One tap creates the Ring from its template:** "**Create {Template} Ring**" ("Create Work Ring") sends `POST /rings { name, colorHex }` with the template's name and the first colour no other Ring of mine uses, then the projection writes for the template's fields; no editor opens first. The Ring is edited later from the Ring (s22, s24). A failure keeps the step: "Couldn't create {ring}" · "Check your connection." with Try again.
- [ ] **Later** creates nothing and goes on to "You're all set".
- [ ] **You're all set** ends sign-up: the Core Ring and the new Ring as two rings · "**You're all set**" · "People who scan your Pin see your **Core** card. People you add to {Ring} see your work details." (for Personal, "…see your phone and photos") · **Go to the app** (→ Home). It says **Core**, never "Public" ([[D-66 The default Ring is called the Core Ring|D-66]]). After **Later**, it names the Core Ring only. No View As step follows ([[S-02 Auth & Sign-up Story|Auth & Sign-up · S7]]).
- [ ] *Before 2026-12-21:* **s09 is one screen** ("Your first Ring": "A Ring is a group of people and the version of you they see."), top to bottom:
  - **NAME** (1–24), with the line "**Only you see this name, unless someone joins it with an invitation or a code.**" There are no name chips.
  - **Colour**: "Change the colour" (the s18 swatches; pre-selected: the template's colour, or the first one no other Ring of mine uses).
  - **WHAT {ring} SEES**: one row per field, each set to **Your Pin / Own here / Hidden** ([[S-17 Ring Projection Story|Ring Projection · S10]]); "+ Add one for {ring}" where my Pin has none.
  - **A dates row**: always, or "Or give it an end date, for an event or a project" ("Until {date}"; "Members stop seeing it after that day"). There is no none / 7 / 30-day expiry choice.
  - "**More options: photo, bio, files, who can join ›**" opens the New Ring wizard (S4) with what s09 holds.
  - **Later** (→ Home, with "Make Rings any time from the Rings tab.") and **Create Ring** ("Give it a name" under it while the name is empty; "You already have a Ring called {name}." on a clash).
- [ ] *Before 2026-12-21:* "Create Ring" sends `POST /rings { name, colorHex, isTemporary?, startsAt?, expiresAt? }`, then the projection writes for what was set, then continues to the View as teaser (s10, [[S-19 View As & Pin Views Story|View As · S1]]). A failure keeps everything: "Couldn't create {ring}" · "Check your connection. Everything you picked is still here."
- [ ] A new Ring animates as a ring forming and taking its place in the carousel.
- [ ] **For the designer:** s09's Colour section is not drawn (between the name and "WHAT {ring} SEES").

### S2 · My Rings ([[Screen Index#s16|s16]])

**As a** Ring owner **I want** my Rings listed with the default first **so that** I can open one and start a new one.

Acceptance criteria:
- [ ] `GET /rings?limit=20&skip=0`, default first then newest; `meta.total` on the "My Rings · N" chip.
- [ ] Each row: name, colour, the purpose or what it shows in a few words ("deck & metrics"), a "DEFAULT" mark on the default, an "EVENT" badge on a temporary Ring with "expires 16 Mar", an "expired" chip computed from `expiresAt` in the past; "**N people**" (not "connections") once counts exist ([[F-03 Counts]]).
- [ ] "+ New" and "Create a Ring" open s18; "Join" opens s74 (not available yet); a row opens s14.
- [ ] No make-default or delete on the list: both are on the Ring's Access screen (S6, S7).

### S3 · Shared with me ([[Screen Index#s17|s17]])

**As a** member **I want** to see everyone who shares with me **so that** I can open the card each of them gave me.

Acceptance criteria:
- [ ] `GET /rings/shared-with-me`, newest first; only access that is live right now; refetched on screen focus because it changes without any action of mine.
- [ ] **One row per person** who shares with me, however I got in ([[D-14 Shared with me lists people, never the Ring]]):
  - a Ring the owner **placed** me in (accepted my request into it, added me, moved me into it): the row is **the person** (their name and photo from the card they share with me); no Ring name, colour or type;
  - a Ring I **joined knowingly** (an invitation I accepted, a code, my verified work email): the row may carry **the Ring's name and who shared it** ("Acme Team · Shared by Acme Studio") ([[D-18 Ring names shown when joined knowingly]]);
  - several Rings from one person: one row, the version from the Ring I was put in first ([[D-15 Several Rings per connection, remove or disconnect]]).
- [ ] A **member count** ("· N people") only on a named-Ring row, and only when that Ring's "members can see each other" is on; never on a person row ([[S-15 Ring Access Engine Story|Ring Access Engine · S1]]).
- [ ] Tapping a row opens the person's card (`GET /views/ring/:id`), never the owner's Ring data (s14); it never shows a roster or my own membership row.
- [ ] Not available yet: the endpoint returns the Ring's name, colour and type to every member today and does not know how a membership was created; **until it does, every row is shown as the person, with no Ring name and no count**.
- [ ] "Review invite" and "Join with a code" are shown disabled until invitations exist ([[S-33 Ring Invitations & Join Story]]); an invitation names its Ring (D-18).
- [ ] Empty state: "Nothing shared with you yet".

### S4 · New Ring wizard ([[Screen Index#s18|s18]] → [[Screen Index#s21|s21]])

**As a** Ring owner **I want** a four-step wizard, name and kind → who's in it → what it shows → who can join, **so that** a Ring is complete when I tap Create.

Acceptance criteria:
- [ ] The header reads "Step {n} of 4 · {label}"; the steps are **Name and kind**, **Who's in it · optional**, **What it shows**, **Who can join**.
- [ ] **Step 1 · Name and kind (s18):**
  - **Ring name**, 1–24 characters in the app (the counter reads /24; the server allows up to 80), unique per owner (409 `E_RING_01` inline); "Gemma: suggest" is [[S-89 Gemma AI Story]]'s and not shown until Gemma is built. Under it: "**Only you see this name, unless someone joins it with an invitation or a code.**"
  - **Colour & icon**: `colorHex`; the icon is kept in `style` (the backend stores it as-is).
  - **Who is it for**: the purpose (S5, S9).
  - **Start from**: **Blank Ring** (default); **Copy an existing Ring**: pick one of mine. The new Ring ("{ring} copy") starts with its settings, what it shows, bio, photo and colour, **never its people, invitations or join codes** ("{ring} starts with what {source} shows. Its people, invitations and join codes aren't copied.", [[D-05 Inherit per field, copy without members]]), and runs through all four steps prefilled; **Event Ring** (a temporary Ring: start and end, end required).
  - **No type picker**: every Ring made here is `PERSONAL` (an Event Ring is `PERSONAL` with `isTemporary`; the `EVENT` type is only for Rings an event creates, [[F-21 Event Ring Auto-creation]]; a `CORPORATE` Ring is made through [[F-15 Companies]]).
- [ ] **Step 2 · Who's in it · optional (s19):** search my connections (`GET /connections`); picked people show as chips (× to unpick); filters **All** and **No Ring yet**; "Met this month" is later; "Suggested by Gemma" is hidden until Gemma; "Invite" is [[S-33 Ring Invitations & Join Story]]'s. The step can be skipped.
- [ ] **Step 3 · What it shows (s20):** the fields, each **Your Pin / Own here / Hidden** ([[S-17 Ring Projection Story|Ring Projection · S2, S10]]); **ABOUT YOU** holds the photo and the bio ([[S-17 Ring Projection Story|Ring Projection · S3]]), with "**Copy from another Ring**" ([[Screen Index#s28|s28]]), which copies another Ring's bio or photo into this one.
- [ ] **Step 4 · Who can join (s21):** the dates (start, end); who can ask to join (S9's three choices); approve each one; members can see each other, members can invite others, members can save attachments; then **BEFORE YOU CREATE IT**, the summary (who's in it, what it shows, the photo and bio, who can join and whether "you approve." or "they're in at once.").
- [ ] **Create {ring}** sends `POST /rings { name, colorHex, style?, isTemporary?, startsAt?, expiresAt? }` (a copy: `POST /rings/:id/copy`), then the projection writes, the settings, and places the people picked in step 2 (`POST /rings/:ringId/members { userId }`, placed by me, never told the Ring's name, D-18). A write that fails after the Ring exists is said on the Ring ("{ring} is ready, but who can join wasn't saved"). Create and Copy open the new Ring (s14).
- [ ] Nothing is created before Create; Cancel, or back on step 1, asks first when there is something to lose.
- [ ] Join codes and invitations live on the Ring's **People** tab ([[S-33 Ring Invitations & Join Story|Ring Invitations · S7]]); the wizard and Edit Ring only point there.

### S5 · Edit name & purpose ([[Screen Index#s22|s22]])

**As a** Ring owner **I want** to rename and recolour a Ring and say who it's for **so that** the carousel stays legible.

Acceptance criteria:
- [ ] `PATCH /rings/:id { name?, colorHex?, style? }`; name 1–24 in the app; Save returns to s14 and the Ring re-composes with the new header.
- [ ] Under the name: "**Only you see this name, unless someone joins it with an invitation or a code.**"
- [ ] **Who this Ring is for**: a short description, a few words or a sentence ("People who hire or brief me. Sees work identity only."); "Gemma: rewrite" hidden until Gemma. Not available yet: shown as a placeholder until the setting exists (S9).

### S6 · Edit access and expiry ([[Screen Index#s26|s26]])

**As a** Ring owner **I want** to set when a Ring starts and ends, choose my default and delete a Ring **so that** an audience is time-boxed when it should be.

Acceptance criteria:
- [ ] `PATCH /rings/:id { startsAt?, expiresAt?, isTemporary? }`; `null` clears a bound; the copy explains expiry applies to every member at that instant.
- [ ] An expired Ring remains editable here; its members cannot read it.
- [ ] **Make this my default Ring** (S7) is a row on this screen.
- [ ] "Delete Ring" behind a confirmation, "Delete {ring}?": "**The N people in it lose this card, and its join codes stop working. This can't be undone. Your connections stay in your contacts.**" (one person: "The 1 person in it loses this card…"; count unknown: "The people in it lose this card…"); `DELETE /rings/:id`; on the default Ring it's disabled with "Choose another default first." (409 `E_RING_04`).
- [ ] Settings and Permissions (s27) are S9; delegated admins are [[S-31 Delegated Admins Story]] (company Rings only).
- [ ] Join codes and invitations aren't here: Edit Ring keeps one row pointing to the Ring's **People** tab ([[S-33 Ring Invitations & Join Story|Ring Invitations · S7]]).

### S7 · Make a Ring the default ([[Screen Index#s26|s26]])

**As a** Ring owner **I want** to choose which Ring strangers get **so that** a scanned badge resolves to the right me.

Acceptance criteria:
- [ ] On s26 of a Ring that isn't the default: "**Make this my default Ring**", with "**This is what someone sees when they scan you and they're in no other Ring of yours.**" Tapping it confirms ("Make {ring} your default?" · "Strangers who scan you will see {ring} instead of {current}." · "Make it my default"), then `POST /rings/:id/default`; the previous default is demoted in the same transaction; "{ring} is now your default Ring."
- [ ] On the default Ring: "**This is your default Ring**", with the same sentence and no action.
- [ ] **A temporary Ring can't be the default**: the row is disabled with "A temporary Ring can't be your default. Set Expires to Never first." The server refuses it too (409 `E_RING_09`).
- [ ] s16 keeps the "DEFAULT" mark; there's no make-default action on the list.
- [ ] **For the designer:** the row, its confirmation and its "This is your default Ring" state are not drawn.

### S8 · After the event: keep, merge or let it go ([[Screen Index#s62|s62]])

**As a** Ring owner **I want** an explicit choice when a temporary Ring lapses **so that** event contacts end up where I want them.

Acceptance criteria:
- [ ] The sheet appears when `isTemporary`, `disposition === "UNDECIDED"` and `expiresAt` is past.
- [ ] `POST /rings/:id/disposition { disposition, mergedIntoRingId? }`: KEEP makes it permanent ("Keep it"); MERGE needs a picker of my other Rings and moves every active member with their window ("Merge into…"); AUTO_DELETE archives it and expires it now ("Let it go").
- [ ] **Let it go offers no way back.** It asks "Let {ring} go?" · "{ring} is archived now, and everyone in it loses access to what it shows. **This can't be undone in the app.**" The server would still take AUTO_DELETE → KEEP until the purge; the app doesn't offer it.
- [ ] Motion: keep stays, merge shows two Rings combining, delete collapses out.
- [ ] The preview on this sheet must not use `GET /views/ring/:id`, which is a 404 for an expired Ring.

### S9 · Ring settings ([[Screen Index#s19|s19]], [[Screen Index#s21|s21]], [[Screen Index#s26|s26]], [[Screen Index#s27|s27]])

**As a** Ring owner **I want** a short list of settings with safe defaults **so that** a Ring is private until I open it up ([[D-04 Ring settings at launch and their defaults]]).

Acceptance criteria:
- [ ] Six settings at launch, with these defaults on a new Ring: **who it's for** (a short description, empty), **who can ask to join** (D-04's three choices: **Anyone with a join code or its QR**, **Only with a join code or invitation**, **Only by invitation**; default **only with a join code or invitation**; not "Contacts of members"; no badge-scan join in the MVP, [[D-28 Scan someone in is not in the MVP|D-28]], [[D-35 A join code can be shown as a QR|D-35]]), **approve each one** (on; off means auto-accept), **members can see each other** (off), **members can invite others** (off), **members can save attachments** (off).
- [ ] The wizard's step 4, Who can join (s21), shows all but "who it's for" (step 1): who can ask to join, approve each one, members can see each other, invite others, save attachments; all six are on Edit Ring (s26 / s27).
- [ ] When "members can see each other" is on, members see each other's **full cards**, not just names; while it is off, only the owner sees who is in the Ring ([[S-16 Ring Members Story|Ring Members · S8]]).
- [ ] **The owner and the Ring's admins** can change the settings ([[S-31 Delegated Admins Story]]); a member cannot.
- [ ] **Not shown in v1** (no switch that saves nothing): required work email domain (comes with [[F-15 Companies]]), members can message me (comes with messaging), see when I'm at an event (comes with events).
- [ ] The engine enforces them ([[S-15 Ring Access Engine Story|Ring Access Engine · S8]]).
- [ ] Not available yet: none of these settings exist on a Ring.

### S10 · The Core Ring ([[Screen Index#s08|s08]], [[Screen Index#s16|s16]], [[Screen Index#s24|s24]])

**As a** new user **I want** my default Ring to have a name that says what it is **so that** I understand it is the card everyone who scans me sees, and what belongs on it ([[D-66 The default Ring is called the Core Ring]]).

Acceptance criteria:
- [ ] The default Ring is called the **Core Ring** wherever the app said "Public Ring": s08 (S1), My Rings (s16), the Ring's editor ([[S-17 Ring Projection Story|Ring Projection · S11]]) and the default row on s26 (S7).
- [ ] Registration (`POST /auth/complete-registration`) creates the default Ring named **Core**. Not available yet: today it is named "Public".
- [ ] On My Rings (s16) the default Ring comes first with its mark, as today (S2).
- [ ] The rules don't change: one default per person (`isDefault`), it can't be deleted (409 `E_RING_04`), and another Ring can be made the default with `POST /rings/:id/default` (S7). The Core Ring is always the default Ring: there is no separate Core flag (D-66 ruled it out).
- [ ] Accounts whose default Ring is already named "Public": renamed or left as they are is the backend's to say (D-66, *Still open*).

### S11 · Ring limit ([[Screen Index#s16|s16]], [[Screen Index#s18|s18]])

**As a** Ring owner **I want** to know how many Rings I can make and what to do when I reach the limit **so that** I'm never stopped without a way forward ([[D-57 Five Rings you made yourself, no paid extra in the MVP]]).

Acceptance criteria:
- [ ] A person can have **at most 5 Rings they made themselves**, the Core Ring included. A temporary Ring made in the wizard (S4) counts.
- [ ] **Not counted:** Event Rings created by an event registration (type `EVENT`, [[D-45 Each attendee owns their own Event Ring]]), company Rings (`CORPORATE`, [[F-15 Companies]]) and archived Rings (merged or let go, S8).
- [ ] My Rings (s16) shows the count next to "My Rings": **"4 of 5 Rings"**.
- [ ] At 5, **"+ New"**, "Create a Ring" and **Copy** (S4) open the limit sheet instead of the wizard: **"5 of 5 Rings"** · "Merge or delete a Ring to make room." with **Go to my Rings**, and the line "More Rings with a paid account isn't decided yet." No Go Pro button ([[D-40 The bell count, the tab cross-fade and Go Pro coming soon stay|D-40]]).
- [ ] The server refuses a sixth: `POST /rings` and `POST /rings/:id/copy` answer with a new error code (named by the backend); the app shows the same sheet. Not available yet: no limit is checked today.
- [ ] **Someone already over 5 keeps their Rings** and can use, edit, merge and delete them; they can't make or copy a new one until they are under 5. The count reads "7 of 5 Rings".
- [ ] Joining a Ring someone else owns, or registering for an event, is never limited by this.

## States and motion the design asks for

- State: default mark, temporary / EVENT badge, expired chip, archived, disposition pending, empty lists, read-only (403), name clash, template picked, copying a Ring, a write that failed after Create, temporary Ring can't be default.
- Motion: a new Ring forms and takes its place in the carousel; deleting collapses it out; switching Rings re-composes the profile; the lifecycle choice animates keep / merge / delete. Reduced motion: fades.

## Rules the backend already enforces

- `POST /rings` defaults to `PERSONAL`, rejects `EVENT` / `MINI_EVENT` / `MEETING` (400 `E_RING_01`), checks the per-owner name clash in one transaction (409 `E_RING_01`), names up to 80 characters, requires `parentRingId` / `profileId` to be the caller's (400 `E_RING_06` / `E_RING_08`), falls back to the default profile; `style` is stored as-is.
- `GET /rings` filters `name`, `type`, `status`, `isTemporary` (`false` is a real filter), default first then newest; `GET /rings/shared-with-me` applies both live filters, newest first.
- `PATCH /rings/:id` passes `assertCanAdminister(…, 'CONTENT_MANAGER')`, which ignores expiry, so an expired Ring stays editable.
- One default per owner (partial unique index); `POST …/default` demotes then promotes in one transaction; `DELETE` refuses the default (409 `E_RING_04`) and is a soft delete.
- Disposition runs `UNDECIDED → KEEP | MERGE | AUTO_DELETE`; MERGE needs a Ring of the same owner (400 `E_RING_07`), reactivates lapsed rows in the target, archives the source with `mergedIntoRingId`; AUTO_DELETE archives and sets `expiresAt` to now, leaving the purge to a job that is not written.
- `RING_STATUS.EXPIRED` is never written; expiry is evaluated live.

## Open questions

- Decided: [[D-04 Ring settings at launch and their defaults]] (S9, built in this story), [[D-05 Inherit per field, copy without members]] (Copy a Ring, S4; needs a copy endpoint), [[D-14 Shared with me lists people, never the Ring]] and [[D-18 Ring names shown when joined knowingly]] (S3; the membership's origin is [[S-15 Ring Access Engine Story|Ring Access Engine · S1]]).
- Whose card a member sees when members can see each other; whether an admin may change every setting (D-04, *Still open*).
- Whether a copied Ring's fields keep following the Pin where the source Ring followed it (D-05, *Still open*).
- Answered 2026-12-21: the default Ring is called the **Core Ring** ([[D-66 The default Ring is called the Core Ring]], S10). Still open (D-66): rename existing "Public" default Rings, or leave them.
- Decided 2026-12-21: at most 5 Rings you made yourself ([[D-57 Five Rings you made yourself, no paid extra in the MVP]], S11). Still open (D-57): whether more Rings becomes a Pro benefit once Pro can be bought.

## Log

- 2026-11-11 · `tickets/pm/M-01-identity/F-11-rings/S-18-design-nov-2026` · the Nov 2026 design's s09 "Only you see its name." refused, decided by Omar Fostok: S1 keeps the full line with "…unless someone joins it with an invitation or a code." (D-18); a for-the-designer line added. The story's status is unchanged
- 2026-11-12 · `tickets/pm/M-01-identity/F-11-rings/S-18-app-778d9b4` · matched to the app: S1 s09 is one screen (name, colour, WHAT {ring} SEES with Your Pin / Own here / Hidden, a dates row, More options, Later; no name chips, no none/7/30-day expiry); S4 four steps (Name and kind · Who's in it · What it shows with photo, bio and Copy from another Ring (s28) · Who can join with the dates, join policy, approve each one, the three member switches and the summary), Copy runs through all four, Create and Copy open s14, join codes on the People tab; S6 the delete copy; S7 the default row and its confirmation; S8 Let it go "can't be undone in the app" (AUTO_DELETE → KEEP not offered); S9 the join choices "Anyone with a join code or its QR" (clears FD-12's 2026-11-11 flag); decided by Omar Fostok 2026-11-11, app 778d9b4. The story stays approved. Flagged [[FR-11 Rings Frontend Requirements]] and [[FD-12 Rings Frontend Delivery]]
- 2026-12-21 · S10 *The Core Ring* ([[D-66 The default Ring is called the Core Ring|D-66]]) and S11 *Ring limit* ([[D-57 Five Rings you made yourself, no paid extra in the MVP|D-57]]) added (app-ready plan items 4 and 6, 26 Nov 2026 meeting notes); S1's s08 line reads "Core Ring"; the open question on the default Ring's name answered. New scope approved by Omar Fostok 2026-12-21, so the story stays approved
- 2026-12-21 · flagged [[FR-11 Rings Frontend Requirements]]: S10 The Core Ring and S11 Ring limit ('4 of 5 Rings', the 5 of 5 sheet, a new error code) written and approved: add the rows
- 2026-12-21 · `tickets/pm/M-01-identity/F-11-rings/S-18-sign-up-round` · S1 changed for the sign-up round (APP_READY_PLAN, design v2): step 9 of 9, two templates (Work, Personal; Events dropped, D-45), one tap creates the Ring from its template with no editor first, Later goes on, "You're all set" names the Core Ring (D-66) and ends sign-up with no View As step. The old s09 lines stay, marked as before 2026-12-21. New scope, waiting on product approval; no backend change
- 2026-12-21 · flagged [[FR-11 Rings Frontend Requirements]]: S1 changed for sign-up: step 9 of 9, two templates (Work, Personal), one tap creates the Ring with no s09 first, Later goes on, You're all set names the Core Ring and ends sign-up; new scope, waiting on product approval
