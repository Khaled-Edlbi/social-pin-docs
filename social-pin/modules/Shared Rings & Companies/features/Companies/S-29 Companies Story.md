---
id: S-29
type: story
module: shared-rings
feature: companies
status: approved
scope: feature
screens: [s14, s15, s26, s38, s63, s68, s72, s73, s74]
approvedBy: "Omar Fostok"
approvedAt: 2026-11-30
owner: "Omar Fostok"
depends: []
affects: ["S-33 Ring Invitations & Join Story", "S-59 Exhibitor Story", "S-31 Delegated Admins Story", "S-16 Ring Members Story", "S-18 Rings Story", "S-03 Counts Story"]
related: ["D-39 The company domain and the title switch show in the MVP", "D-31 An invitation is its own record", "D-33 Work email joining waits for real emails and Companies", "D-34 A member shows one of their own Rings", "D-35 A join code can be shown as a QR", "D-36 Who it's for stays the owner's alone", "D-42 An organizer is an approved company", "D-78 Licences in the first release", "F-62 Licences", "S-129 Licences Story", "S-119 Organizer Account & Team Story", "S-118 Organizers & Events Oversight Story", "BD-15 Companies Backend Delivery", "F-44 Organizers & Events Oversight", "F-45 Organizer Account & Team", "BD-09 Ring Members Backend Delivery", "BI-17 Ring Invitations & Join Backend Integration", "D-02 One main profile every Ring starts from", "S-14 Profiles & Pin Name Story", "S-15 Ring Access Engine Story", "D-04 Ring settings at launch and their defaults", "D-14 Shared with me lists people, never the Ring", "D-15 Several Rings per connection, remove or disconnect", "D-16 Files load from signed links that expire in 15 minutes", "D-18 Ring names shown when joined knowingly", "Ring Access Model"]
pending: []
created: 2026-10-18
updated: 2026-12-22
tags: [story, story/approved, module/shared-rings, layer/business]
---

# Companies · User Story

**Feature:** [[F-15 Companies]] · **Status:** Approved 2026-11-30 by Omar Fostok, with his decisions of that day (earlier approved 2026-11-05 by Omar Fostok; S15 brought to the licence model of D-78 2026-12-22) · **Frontend Requirements:** [[FR-15 Companies Frontend Requirements]] · **Backend Integration:** not yet · **Verified by:** [[QB-20 Companies QA Backend]], [[QF-10 Companies QA Frontend]]

> **Rewritten 2026-11-05.** The earlier draft (S1–S6) was written before the design was checked, and still carried the merged task T-029 as S6. This version is one set of parts, ordered as the member's journey happens, checked against the design (s72, s73, s74 in the prototype; Wireframe Brief §9.1, §9.3), the backend as it is today ([[BD-15 Companies Backend Delivery]]: tables, no routes), the decisions D-04, D-14, D-16 and D-18, and the stories next to it (S-33 Invitations & Join, S-59 Exhibitor, S-31 Delegated Admins). Eight product questions had no answer; Omar Fostok decided them on 2026-11-05, and they are recorded **in this story** under *Decided in this story* (P1–P8), on purpose without decision cards. The old S6 (list, detail, leave, the business ↔ Ring link) is now S2, S5, S9 and P2.

A person's work identity comes from the companies they belong to: an employee of Acme Studio, an advisor to Northstar, a speaker an organizer brought into their business account. A company shows itself through its **company Rings** (`CORPORATE`, nested with `parentRingId`: a public card, an employees Ring, a leadership Ring). The member is in some of them. **My companies** (s72) is the list of those companies and my work identity; **Company detail** (s73) is one company from the member's side: who I am there, which of its Rings I'm in, my colleagues, and the way out.

**What exists today.** The backend has the tables (`Business`, `BusinessMember`, `BusinessTag`, `BusinessFile`) and **no route** for businesses. `CORPORATE` Rings can be made with `POST /rings` and a `parentRingId`, but nothing links a Ring to a business. In the app, s72, s73 and s74 exist as **sample screens** (Acme Studio, Northstar, Loop, Alma Group) and send nothing.

## Persona

- **The member**: an employee or associate who joined a company Ring by invitation, with a code or a join QR, or accepted the owner's invitation to the team. Not the owner. (Joining with a work email is not in this version, [[D-33 Work email joining waits for real emails and Companies|D-33]].) They check which companies they're attached to, open one, see their colleagues, and sometimes leave.
- **The company admin**: a member who also administers one or more of the company's Rings, at one of the two levels of [[S-31 Delegated Admins Story]] ("Can edit what the Ring shows", "Can manage who's in it", [[F-16 Delegated Admins]]). Marked *Admin*; sees the roster.
- **The owner**: the person who created the business account ([[F-24 Exhibitor]]). Sees the company as *Owner*; can't leave it from here.

A company has three roles: **owner**, **admin** (two levels) and **member**.

## Decided in this story

Decided 2026-11-05 by Omar Fostok. Each is a rule the design needs and no card had decided; they live here rather than on decision cards, so a story or a requirements list that relies on one links this section and the part it names.

| # | Question | Decided | Parts |
|---|---|---|---|
| P1 | **Who counts as part of a company?** | Only someone who **chose** to be: accepted an invitation, used a code or a join QR, into any of its Rings (a verified work email too, once it exists, [[D-33 Work email joining waits for real emails and Companies\|D-33]]); or accepted the owner's invitation to the team ([[S-59 Exhibitor Story\|Exhibitor · S2]]). Someone the owner **placed** in a company Ring (added directly, or accepted their connection request into it) is not a company member: the company isn't on their s72, and they see its owner as a person on Shared with me, as D-14 says. | S2, S5, S6 |
| P2 | **How is a business linked to its Rings?** | Every company Ring carries its **business**. The business setup creates the business and its first Ring together ([[S-59 Exhibitor Story\|Exhibitor · S1]]); a Ring made later under it (`parentRingId`) belongs to the same business. This part is Companies'; Exhibitor · S1 builds on it. | S2, S5, S13 |
| P3 | **"Company · Your own Ring · uses the Acme logo"** (s73) | **Out of the MVP.** It's a Ring of mine branded with the company's logo; branding a personal Ring is not built anywhere. s73 lists only the company's own Rings. | S6 |
| P4 | **Work identity: whose is the title, and the two switches** (s72) | The title is **mine**: my profile's *Company & role* field, which I edit. *Show company on my Public Ring* is the same switch as that field on my Public Ring's *What this Ring shows* (s24), offered here as a shortcut. *Let Acme update my title* (the company keeps my title current) is **shown in the MVP**, kept on purpose ([[D-39 The company domain and the title switch show in the MVP|D-39]]); the company keeping my title current starts right after the MVP. | S4, S8 |
| P5 | **What leaving ends** | Every membership of mine in the company's Rings, my admin rights on them, my pending join requests to it, and my place in the company, **in one step**. My **connections stay**, and so do the Rings of mine people are in. Joining again takes a new invitation or code (once work email exists, the address I verified stops counting for that company too). **The owner can't leave.** | S9, S11 |
| P6 | **The company's domain on s73** | Shown as **"Verified · acme.co"** in the MVP, kept on purpose ([[D-39 The company domain and the title switch show in the MVP|D-39]]). The domain is the **business's website domain**, set in the business setup ([[S-59 Exhibitor Story\|Exhibitor · S1]]), not a Ring setting (S12 is not in this version). In the MVP, *Verified* rests only on that; a real proof of ownership (a DNS record, or an email to the domain's admin) starts right after the MVP. | S5, S12 |
| P7 | **Moved between company Rings** (D-18's *Still open*) | Someone the owner **moves** from a Ring they joined knowingly into another company Ring reads as **placed** there: the new Ring stays unnamed ([[D-18 Ring names shown when joined knowingly]]). | S6 |
| P8 | **Handing a company to someone else, or deleting it** | **Not in the MVP**; it belongs with [[F-24 Exhibitor]] later. | S10, S11 |
| P9 | **Who can read the company's card** (the header tap on s73) | **Every member of the company** (P1) can read its card Ring, the top Ring with its about text, address, contacts, links and files, even when they're only in a lower Ring of it. Reading the card gives no membership in that Ring, no place in its roster and no other of the company's Rings; the access engine answers it like every other view ([[S-15 Ring Access Engine Story]]). | S5 |
| P10 | **A role field on the main profile** | The main profile ([[D-02 One main profile every Ring starts from]]) gets a **role** (job title, "Design lead") next to **company**; together they are the *Company & role* field P4 names. Mine to edit; a Ring shows them only where its *What this Ring shows* has them on. This adds to [[S-14 Profiles & Pin Name Story]]. | S4, S8 |
| P11 | **My title on a company row** (s72) | With one *Company & role* field (P4), my title shows **only on the company whose name matches my profile's company**; the other companies' rows show no title. Never a title per company. Built together with the Companies API, not before (Omar Fostok, 2026-11-30). | S2, S4 |
| P12 | **A team member in no Ring** (P1 against S2) | Someone who accepted the owner's invitation to the team ([[S-59 Exhibitor Story\|Exhibitor · S2]]) is part of the company **and listed on s72**, even while in none of its Rings. Their row has no Rings on s73 (RINGS IT SHARES WITH YOU hidden) until they're added to one. | S2, S5, S10 |

| P13 | **Which companies are listed** | Only **active** companies, for everyone, the owner included. The setup saves as it goes (decided 2026-12-01, [[S-59 Exhibitor Story\|Exhibitor · S1]]): step 1 creates the company as a **draft** with its first company Ring, each later step saves, and *Finish* makes it **active**, listed and open to its team. A draft is listed for nobody; **its owner sees "Finish setting up {name}"** on My companies' *Business account* row, which reopens the setup at the step where they stopped (S1). | S1, S2, S13 |
| P14 | **How many companies a person may own** | **One, in the MVP**: the setup refuses a second one, draft or active; a second creation is refused by the server. | S1 |
| P15 | **Who sees a company's people count** | Where I'm the owner, **an admin of one of its Rings at any level**, or in one of its Rings while it lets members see each other (S2, S7). A count I may see that is empty reads **0**; one I may not see isn't shown. | S2, S6, S7 |
| P16 | **A block with the owner** | Removes the company from my list, **team members included** (S10). | S10 |
| P17 | **Where the badge comes from** | *Owner* from owning the company; *Admin* from administering one of its Rings; otherwise none. Nothing else sets it. | S2, S5, S11 |

Added 2026-11-05 by Omar Fostok: P9, P10, P11. Added 2026-11-15 by Omar Fostok: P12. Added 2026-12-01 by Omar Fostok, on the readings the backend took ([[BD-15 Companies Backend Delivery]], *Readings the code took*): P13 to P17; P13's "Finish setting up" and P14 are changes, the rest confirm what was built. P13's saving step by step decided by Omar Fostok later that day.

## Stories

### S1 · Where I find my companies ([[Screen Index#s38|s38]], [[Screen Index#s68|s68]])

**As a** member **I want** one place for my work identity **so that** I don't look for it Ring by Ring.

Acceptance criteria:
- [ ] **Companies** on Discover (s38) and a **Companies** row on Me (s68) open My companies (s72).
- [ ] Me shows the number of companies on the row ("Companies · 2") when there are any; nothing when there are none. Built together with the Companies API, not before (decided by Omar Fostok 2026-11-30): until then the row has no number.
- [ ] The business account's entry is a **YOUR BUSINESS ACCOUNT** section on My companies (s72), **shown to everyone**, with a *Business account* row that opens the setup ([[Screen Index#s63|s63]], [[S-59 Exhibitor Story|Exhibitor · S1]]), as the app has it (decided by Omar Fostok 2026-11-30). Me has no *Create a business account* row.
- [ ] **An unfinished setup:** the setup saves after step 1 (the company as a draft, with its first company Ring) and after each later step; *Finish* makes it active. While it's a draft, the row reads **"Finish setting up {name}"** and reopens the setup at the step where I stopped; the draft company is listed for nobody until it's active (P13, decided by Omar Fostok 2026-12-01).
- [ ] **One company per person** in the MVP: once I own one, the row opens it, and the setup refuses a second (P14).

### S2 · My companies ([[Screen Index#s72|s72]])

**As a** member **I want** the companies I belong to, each with who I am there **so that** I can open one.

Acceptance criteria:
- [ ] Title "My companies", "Where your work identity comes from". A **MEMBER OF · N** section lists my companies (P1), by name.
- [ ] Each row: the company's logo (its initial until files load, [[D-16 Files load from signed links that expire in 15 minutes]]), its name, **my title** ("Design lead") only on the company matching my profile's company (P11), and a badge: *Owner*, *Admin*, or none for a member. No verified email line in this version (D-33).
- [ ] **The people count** on a row ("22 people") shows only where I may see them: I'm the owner or an admin of one of its Rings (at any level), or one of its Rings I'm in has "members can see each other" on ([[D-04 Ring settings at launch and their defaults]]). An allowed count that is empty reads "0 people"; otherwise no count (P15).
- [ ] A row opens Company detail (s73).
- [ ] A company is listed while I have **at least one live membership** in its Rings, **or** I'm on its team (P12). A company whose Rings I'm in have all ended, or that removed me, leaves the list (S10), unless I'm still on its team.
- [ ] Empty: "You're not part of a company yet", with *Join a company Ring* (s74, [[S-33 Ring Invitations & Join Story]]). The empty state and the footnote below are built together with the Companies API, not before (decided by Omar Fostok 2026-11-30).
- [ ] *+ Join a company Ring*, "Invitation, code or a join QR", always at the end of the list → s74 with nothing picked: it opens the existing join flow of [[S-33 Ring Invitations & Join Story]] (invitation, code, join QR), not a separate company screen (decided by Omar Fostok 2026-11-30). Each way in follows [[S-33 Ring Invitations & Join Story]] (invitation: S2; code: S3; join QR shown by the company: S9, [[D-35 A join code can be shown as a QR|D-35]]; my join requests: S5). No work email way in this version, and nothing names it as coming soon ([[D-33 Work email joining waits for real emails and Companies|D-33]]).
- [ ] The footnote: "Leaving a company removes its shared Rings. Connections you made stay yours."
- [ ] Refetches when the screen opens (an invitation, an approval or a removal can happen without me doing anything). Available: `GET /businesses/mine` ([[BD-15 Companies Backend Delivery]]).

### S3 · Waiting: invitations and my join requests ([[Screen Index#s72|s72]])

**As a** member **I want** what's waiting, on top **so that** I don't miss an invitation or forget a request.

Acceptance criteria:
- [ ] Above the list, only when not empty:
  - **An invitation I received**: "Alma Group invited you", "From {inviter} · {Ring name}", *Review* → s74 for it, the existing join flow of [[S-33 Ring Invitations & Join Story|Ring Invitations & Join · S2]], not a separate company screen. Never what the Ring is for: "who it's for" is the owner's alone ([[D-36 Who it's for stays the owner's alone|D-36]]); the company says it in the Ring's bio, read after joining.
  - **A join request I sent** to a company Ring (with a code, while it waits for "approve each one"): "Loop · Requested 2 days ago · waiting on their admin", *Cancel*.
- [ ] *Cancel* withdraws the request at once; the row leaves. One that was answered a moment ago refreshes the list instead of failing.
- [ ] When my request is **approved**, the company moves into MEMBER OF on the next refetch; when **declined**, the row reads "Not approved" with *Dismiss*, and nothing says why.
- [ ] An invitation to a Ring that has since ended or been deleted reads "This invitation is no longer valid", *Dismiss* only (as S-33 S2).
- [ ] Available: invitations to me (`GET /rings/invitations/mine`) and my join requests with cancel and dismiss (`GET /rings/join-requests/mine`, `DELETE /rings/join-requests/:id`), each row with its `business`, which stays `null` until a company Ring carries its business (P2; [[BI-17 Ring Invitations & Join Backend Integration]]). Not available yet: the business ↔ Ring link, so the rows can't be grouped by company yet.

### S4 · My work identity ([[Screen Index#s72|s72]])

**As a** member **I want** to see and set how I appear at work **so that** Rings that show my company show it right.

Acceptance criteria:
- [ ] **YOUR WORK IDENTITY**: *Shown as* "Design lead, Acme Studio", from my main profile's **role** and **company** (P10); tapping it edits them (P4). Not available yet: the role field ([[S-14 Profiles & Pin Name Story]]). "Used by Rings that show company & role."
- [ ] No *Verified email* line in this version: joining with a work email waits ([[D-33 Work email joining waits for real emails and Companies|D-33]]).
- [ ] *Show company on my Public Ring*, "Strangers see where you work": a switch for *Company & role* on my Public Ring, the same one as on that Ring's *What this Ring shows* (s24). Turning it here turns it there, and the other way round. Saved at once. Not available yet if my Public Ring has no such field: the switch is hidden.
- [ ] *Let Acme Studio update my title*, "Admins keep your role current when it changes": **shown** in the MVP (P4, D-39). In the app it is on by default and kept only on screen: nothing is saved and the company can't change my title yet. That starts right after the MVP ([[#Open questions]]).
- [ ] With several companies, *Shown as* is the one *Company & role* field; it isn't per company.

### S5 · Company detail ([[Screen Index#s73|s73]])

**As a** member **I want** one screen per company **so that** I see who I am there and what I'm part of.

Acceptance criteria:
- [ ] Header: the company's logo (initial until files load), name, and **"Verified · acme.co"** when the business has a website domain (P6); my title and **"joined 12 Feb 2026"** (when I first joined one of its Rings); my badge (*Owner* / *Admin*).
- [ ] Tapping the header opens the company's **public card** (its top Ring, s14), which every member of the company may read, whichever of its Rings they're in (P9; not available yet: today a view answers only members of that Ring), where its about text, address, contacts, links and files are. **s73 doesn't repeat them** (they belong to the business Ring the setup made, [[S-59 Exhibitor Story|Exhibitor · S1]]).
- [ ] Sections, in order: **RINGS IT SHARES WITH YOU** (S6), **PEOPLE** (S7), **MY ROLE HERE** (S8), *Leave company* (S9).
- [ ] Opening a company I'm no longer part of (removed while the screen was open, a stale link) reads "You're no longer part of this company" and goes back to s72.
- [ ] Available: `GET /businesses/:id` ([[BD-15 Companies Backend Delivery]]).

### S6 · The company's Rings I'm in, named or not ([[Screen Index#s73|s73]] → [[Screen Index#s14|s14]])

**As a** member of several Rings of one company **I want** each one listed and opened as itself **so that** "Acme Team" and the public card read as two views of one company.

Acceptance criteria:
- [ ] Lists only the company Rings **I'm a live member of**. Rings I'm not in aren't listed, and their number isn't shown.
- [ ] A Ring I **joined knowingly** (invitation, code, join QR) shows **its name** ("Acme Team"); one I was **placed** in shows as "{Company} card", unnamed ([[D-18 Ring names shown when joined knowingly]]). A Ring I was **moved** into by the owner reads as placed, even when I joined the first one knowingly (P7). Never its colour, type, or place in the hierarchy. Available: a membership records how it was made (`RingMember.origin`: `PLACED`, `INVITATION`, `JOIN_CODE`, `JOIN_REQUEST`; a reassign writes `PLACED`, [[BD-09 Ring Members Backend Delivery]]).
- [ ] Under the name, the people count when I may see it ("22 people", by S7's rule). Never what the Ring is for: "who it's for" is the owner's alone ([[D-36 Who it's for stays the owner's alone|D-36]]).
- [ ] Ordered top Ring first, then by name. The parent and child structure is used **only to order**, never drawn as a tree.
- [ ] A row opens the Ring's card (s14) through the same view as a scan (`GET /views/ring/:ringId`). An ended Ring reads "This Ring has ended" and leaves the list on the next refetch.
- [ ] My own Rings branded with the company's logo ("Company · Your own Ring") are **not** listed (P3, v1).
- [ ] A membership with an end date shows it: "until 12 Nov".

### S7 · My colleagues ([[Screen Index#s73|s73]] → [[Screen Index#s15|s15]])

**As a** member **I want** to find my colleagues **so that** I can reach someone at work without scanning them.

Acceptance criteria:
- [ ] **YOUR COLLEAGUES · 22** (the colleagues and their count) shows only where I may see them:
  - I'm the **owner or an admin** at member level of one of its Rings: the roster of the Rings I administer, through the Ring people screen (s15, [[S-16 Ring Members Story]]);
  - or one of its Rings I'm in has **"members can see each other"** on: the other members' full cards for that Ring ([[S-16 Ring Members Story|Ring Members · S8]], D-04).
  - Otherwise the section is **hidden**, not "0" and not a sample.
- [ ] Each person is counted once however many of its Rings we share; I'm not counted.
- [ ] "**14 already in one of your Rings**": how many of those colleagues are in one of my own Rings, a number only; shown with the section, hidden at 0.
- [ ] Someone in a block with me, either way, is neither listed nor counted ([[Ring Access Model]]).
- [ ] Available: the setting (`membersCanSeeEachOther`, [[S-18 Rings Story|Rings · S9]]), names on the owner's and admins' roster (`GET /rings/:ringId/members`, with `?name=`), and the members-facing list (`GET /rings/:ringId/colleagues`, each colleague as the card of the Ring they picked, [[D-34 A member shows one of their own Rings|D-34]]). Available too: the colleagues of a whole company counted once, and the "already in your Rings" count (both on `GET /businesses/:id`, [[BD-15 Companies Backend Delivery]]).

### S8 · My role here ([[Screen Index#s73|s73]])

**As a** member **I want** to see what I am at this company **so that** I know what I can do.

Acceptance criteria:
- [ ] **MY ROLE HERE**: *Title* (my *Company & role* field, editable from here as in S4); no *Verified email* line in this version (D-33); *Admin rights* when I administer one of its Rings, in words from the admin level ("Can edit what the Ring shows", "Can manage who's in it", [[S-31 Delegated Admins Story]]); none for a member.
- [ ] *Admin rights* for several Rings at different levels shows the highest, with the Ring's name when I joined it knowingly ("Can manage who's in Acme Team").
- [ ] Not available yet: admin levels by member ([[S-31 Delegated Admins Story|Delegated Admins]]'s levels, S3/A3, and its *What the backend has to build*).

### S9 · Leave a company ([[Screen Index#s73|s73]] → [[Screen Index#s72|s72]])

**As a** member who moved on **I want** to leave in one action **so that** its Rings stop showing me and I stop seeing them.

Acceptance criteria:
- [ ] *Leave company* at the bottom, destructive, with a confirmation that says what ends (P5): "Leave {company}?" and
  - for an admin: "You leave its {n} Rings and lose your admin rights there. The connections you made stay yours." ("its Ring" for one);
  - for a member, with no admin clause: "You leave its {n} Rings. The connections you made stay yours."
- [ ] In **one step**: every membership of mine in its Rings ends, my admin rights on them end, my pending join requests to it close, my place in the company ends. All or nothing. Available: `POST /businesses/:id/leave` ([[BD-15 Companies Backend Delivery]]).
- [ ] My **connections stay**, and nothing changes in my own Rings (the colleagues I put in them stay there).
- [ ] The company's owner and admins keep the record that I was there; they aren't notified.
- [ ] After leaving, s72 reloads without it (the row collapses out; reduced motion: a fade), and its Rings leave Shared with me on the next refetch.
- [ ] **The owner** can't leave: there is no *Leave company*; in its place, "You own {company}. Hand it over before you leave." (P5, S11).
- [ ] **The last admin** may leave; the owner still runs the company.
- [ ] Offline or failed: "Couldn't leave. Try again." Nothing changes.
- [ ] Joining again takes a new invitation or code.

### S10 · When a company leaves my list without me ([[Screen Index#s72|s72]])

**As a** member **I want** my list to stay honest **so that** I don't see a company I'm no longer part of.

Acceptance criteria:
- [ ] **Removed** by the owner or an admin from its last Ring: the company leaves my list on the next refetch; no notification.
- [ ] **Its Rings ended** (their end dates passed) or **were deleted**: the same.
- [ ] **A block** between me and the company's owner, either way: its Rings stop showing me and I them ([[Ring Access Model]]), so the company leaves my list. Nothing says "blocked".
- [ ] **The business is deleted** by its owner: it leaves every member's list. Deleting a business is not in the MVP (P8).
- [ ] A block between me and a **colleague** (not the owner) changes nothing about the company: we stop seeing each other (S7).

### S11 · The owner's and admins' view ([[Screen Index#s72|s72]], [[Screen Index#s73|s73]])

**As the** company's owner or an admin **I want** the same screens, with what I may do **so that** I don't need a second app.

Acceptance criteria:
- [ ] The owner sees their company on s72 marked *Owner*, with the people count; s73 lists **every** Ring of the company (they own them all), by name, top first.
- [ ] An admin sees *Admin*, the Rings they're in (S6) and the roster of the Rings they administer (S7).
- [ ] Inviting people and changing a Ring's settings happen on the Ring's own screens (s26, s27, [[S-31 Delegated Admins Story]]), not here.
- [ ] The owner also sees *Organize events* and the state of the company's licence on s73 (S15).
- [ ] The owner sees "You own {company}. Hand it over before you leave." and no *Leave company* (P5). Handing the company to someone else, or deleting it, is not in the MVP (P8).
- [ ] The roles, as they read on s72 and s73: *Owner*, *Admin* (with its rights line from the admin level, S8), and no badge and no rights line for a member.

### S12 · Join with a work email: the company's domain ([[Screen Index#s26|s26]]) · not in this version

> **Not in this version** ([[D-33 Work email joining waits for real emails and Companies|D-33]]): joining with a work email waits on real emails ([[S-78 Code Delivery Story]]) and on this part. The app shows no domain setting and no work-email way in, and nothing names them as coming soon. The domain on s73 comes from the business's website (P6), not from this setting. The criteria below are kept for when it comes back.

**As a** company's owner or admin **I want** to let anyone with an address at our domain join the employees Ring **so that** nobody has to invite each new hire.

Acceptance criteria:
- [ ] A company Ring's settings (s26) get **Required work email domain** ("acme.co"): the setting [[D-04 Ring settings at launch and their defaults]] left for this feature. The owner and the Ring's admins change it.
- [ ] Only on `CORPORATE` Rings. The domain is the company's: it must be the domain of the business's website.
- [ ] With it set, s74's *Work email* path works for that Ring ([[S-33 Ring Invitations & Join Story|Ring Invitations & Join · S4]]): an address at the domain, a one-time code to that address, then the usual review and *Join Ring*. "Approve each one" still applies.
- [ ] The setting uses the same domain s73 already shows as "Verified · acme.co" (P6, D-39). A real proof that the company owns the domain starts right after the MVP.
- [ ] Clearing it stops new joins by work email; members who joined that way stay.
- [ ] Not available yet: the setting, the email verification for joining.

### S13 · A business forms after setup (from [[Screen Index#s63|s63]] to [[Screen Index#s72|s72]])

**As a** visitor who just created a business account **I want** the new business in My companies and its Ring in my Rings **so that** the business sits beside my personal Rings.

Acceptance criteria:
- [ ] The setup's step 1 ([[S-59 Exhibitor Story|Exhibitor · S1]]) creates the business, as a draft, and its first `CORPORATE` Ring together (P2, P13). When I *Finish*, the business is active: s72 lists the company with me as *Owner*; My Rings (s16) shows the Ring. Whether the Ring shows in My Rings while the business is a draft is not decided ([[S-59 Exhibitor Story|Exhibitor]], *Open questions*).
- [ ] The Ring-forming motion plays once for the new Ring; reduced motion: a fade.
- [ ] Colleagues added to the team on s63 get an **invitation** (S-33), and become part of the company when they accept (P1), listed on their s72 even before they're in a Ring (P12). Not available yet: the team invitation itself ([[S-59 Exhibitor Story|Exhibitor · S2]]); Ring invitations exist.

### S14 · When the account changes

**As a** member **I want** companies to follow me, not a name **so that** nothing points at the wrong person.

Acceptance criteria:
- [ ] Company membership is kept by user id; a new Pin name shows on the next fetch.
- [ ] Deleting my account ends my memberships and my place in every company; the owner keeps the record that I was there.
- [ ] Signing out keeps everything on the server; only the phone's caches clear.

### S15 · Get a licence to organize events ([[Screen Index#s73|s73]], the Dashboard)

**As a** company's owner **I want** to ask Social Pin for an Events manager licence **so that** we can create and run our own events.

Acceptance criteria:
- [ ] Since [[D-78 Licences in the first release]], a company organizes events under an **Events manager licence**, not by being approved as an organizer ([[D-42 An organizer is an approved company]]): the owner **asks for a licence** with a **plan** (Starter, Standard, or limits made by staff) and the **business details** (legal name, registration number, country, website); staff verify the business and grant the licence. It is not a new kind of account.
- [ ] **Organize events** on Company detail (s73, shown to the owner only) **becomes this licence request**: it sends the same request as **Buy a licence** in the Dashboard ([[S-129 Licences Story|Licences · S1]], [[S-119 Organizer Account & Team Story|Organizer Account & Team · S5]]). One company has one request at a time. Nothing is charged in the app; payment is arranged with Social Pin outside it.
- [ ] Once sent, the company can make drafts in the Dashboard at once; publishing and payouts wait until staff verify the business.
- [ ] s73 shows the licence's state to the owner, as the Dashboard does ([[S-129 Licences Story|Licences · S2, S5]]):
  - **No licence yet**: **Organize events**.
  - **Waiting for Social Pin**: the request is with staff. "You can start a draft in the Dashboard."
  - **Licence active · verification pending** and **Licence active · business verified**: "You can create events in the Dashboard."
  - **Not granted**: the owner may ask again; nothing says why.
  - **Suspended** or **Ended**: "Live events run to their end; nothing new is published." ([[S-129 Licences Story|Licences · S6, S11]]).
- [ ] A super admin grants, verifies or declines the request in the Admin Console, or grants a licence directly with no request ([[S-118 Organizers & Events Oversight Story|Organizers & Events Oversight · S1–S2]], [[S-129 Licences Story|Licences · S8–S9]]).
- [ ] Admins and members see nothing of it.
- [ ] Not available yet: the licence request and its states. The organizer request the backend built ([[BD-15 Companies Backend Delivery]], `POST /businesses/:id/organizer-request`, `organizerStatus`) is the old model and is replaced.

## States and motion the design asks for

- **s73, the owner's licence (S15):** no licence yet, waiting for Social Pin, active with verification pending, active and verified, not granted, suspended, ended.
- **s72:** loading; MEMBER OF with companies; the waiting section (an invitation, a request with *Cancel*, "Not approved", "no longer valid"); work identity with the switch on or off, or hidden; empty; offline.
- **s73:** loading; header with or without "Verified · {domain}"; Rings named and unnamed; PEOPLE shown or hidden; MY ROLE HERE with or without admin rights; leaving (progress); left; "no longer part of this company".
- **Motion:** a new business Ring forms with the Ring-creation motion (S13); a company row collapses out after leaving (S9); reduced motion fades both.
- No logos or photos until files load (D-16): initials everywhere.

## Where the design disagrees (for the designer)

| Screen | What's drawn | What the decisions need |
|---|---|---|
| s72 | "Northstar · 6 people share a Ring with you" for a plain member | No count unless I administer a Ring of it or "members can see each other" is on (D-04, S2) |
| s72 | *Let Acme Studio update my title* | Agrees: shown in the MVP (P4, D-39); the company updating the title starts right after |
| s72 | The pending request has *Cancel* only | Also "Not approved" with *Dismiss*, and "no longer valid" (S3) |
| s72 (Nov 2026) | An invitation row with the purpose ("Company Ring · directory, brand kit, support line"); "Invite code, work email or a QR from a colleague"; "verified email" on rows | Kept by Omar Fostok 2026-11-11: the company and Ring name only, never the purpose (D-36); "Invitation, code or a join QR" (D-33, D-35); no work email until a later version ([[S-33 Ring Invitations & Join Story|S-33 S4]]) |
| s73 | "Verified · acme.co" | Agrees: kept in the MVP (P6, D-39) |
| s73 | "Company · Your own Ring · uses the Acme logo" | Not in the MVP (P3) |
| s73 | Ring rows with names only | A Ring I was placed in, or moved into, shows as "{Company} card", unnamed (D-18, P7, S6) |
| s73 | *Leave company* for everyone | Hidden for the owner, who reads "You own {company}. Hand it over before you leave."; the confirmation names what ends, the admin clause only for admins (S9) |
| s73 | "Leaving removes Acme's shared Rings… connections stay" | Also: admin rights end (P5) |
| s74 | *Join Ring* goes to My Rings (s16) | Shared with me (s17), as S-33 S2 says |
| s26 | No *Required work email domain* | Agrees for this version: S12 is not in it (D-33) |
| — | No owner view of s72 / s73 | *Owner* badge, every Ring listed, no *Leave* (S11) |

## What the backend has to build

Not available yet, in the order the journey needs them:

*Since 2026-11-30, items 1, 3, 4, 6, 9 and 10 (the owner's side) are built on backend `main` `5260b55` ([[BD-15 Companies Backend Delivery]]); the setup that writes the link is [[S-59 Exhibitor Story|Exhibitor · S1]]'s.*

1. ~~**The business ↔ Ring link**~~ (P2): built (`Business.ringId`, `Ring.businessId`); the setup creates both in one step ([[S-59 Exhibitor Story|Exhibitor · S1]], not built yet).
2. ~~**How a membership was made**~~: built (`RingMember.origin`, backend `main` `1c460b0`, [[BD-09 Ring Members Backend Delivery]]).
3. ~~**My companies**~~ (built): `GET /businesses/mine`: each company with name, logo, my badge (owner / admin / member), joined date, and the people count only where I may see it; team members with no Ring included (P12).
4. ~~**Company detail**~~ (built): `GET /businesses/:id`: the above, plus the company Rings I'm in (named or not, ordered top first, each with its end date for me), my admin level per Ring, the colleague count and the "already in your Rings" count where allowed; the business's website domain (P6).
5. ~~**Waiting**~~: built ([[BI-17 Ring Invitations & Join Backend Integration]]); its rows group by company once item 1 exists.
6. ~~**Leave**~~ (built, `POST /businesses/:id/leave`): one call that ends every membership, admin right and pending request of mine in the company, and my place on its team (P5); refused for the owner.
7. **The required work email domain** and joining by verified work email: **not in this version** (D-33; [[S-33 Ring Invitations & Join Story|Ring Invitations & Join · S4]]).
8. ~~**Colleagues for a plain member**~~ and names on the roster: built (`GET /rings/:ringId/colleagues`, `GET /rings/:ringId/members` with names, [[BD-09 Ring Members Backend Delivery]]). The company-wide count stays on item 4.
9. ~~**Business error codes**~~ (built, `E_BUSINESS_*`): no such company or not part of it, the owner can't leave.
10. **The licence request** (S15, [[D-78 Licences in the first release]]): the owner sends a plan and the business details, reads the licence's state and may ask again after Not granted; staff grant, verify, decline or grant directly ([[F-62 Licences]]). The organizer request built earlier (`POST /businesses/:id/organizer-request`, `organizerStatus`, a pending / approved / declined request with a note) is the **old model**: it is replaced by the licence request, which [[F-62 Licences]] specifies.
11. **An unfinished setup and one company per person** (P13, P14, decided 2026-12-01): the setup saves step by step: step 1's creation makes the company `DRAFT` with its first company Ring, each later step saves its part, and *Finish* sets it `ACTIVE`. The owner reads the draft company they're setting up and the step they reached (so the *Business account* row reads "Finish setting up {name}" and reopens it there), while it stays listed for nobody; a second creation by the same person is refused, draft or active.

## Rules the backend already enforces

- `CORPORATE` is an allowed type on `POST /rings`, with `parentRingId` required to be the caller's own (400 `E_RING_06`), so the hierarchy is owner-built ([[BI-08 Rings Backend Integration]]).
- `GET /rings/shared-with-me` lists only Rings whose access is live right now (Ring window, membership window, no block); it doesn't carry the business.
- A Ring's card is read with `GET /views/ring/:ringId`; an ended company Ring is 404 `E_RING_ACCESS_02` to a member.
- The roster (`GET /rings/:ringId/members`) is for the owner or an admin at `MEMBER_MANAGER` only (403 `E_RING_05`), with names and `?name=` search. A plain member reads `GET /rings/:ringId/colleagues` only while `membersCanSeeEachOther` is on (else the not-shared 404).
- A membership records how it was made (`origin`); an owner add and a reassign always write `PLACED` (D-18, P7).
- A block is mutual and overrides membership both ways ([[Ring Access Model]]).
- Admin rights on a company Ring come from `RingAdmin` levels ([[F-16 Delegated Admins]]).

## Open questions

- **Whether a business has a Pin name** that resolves on Discover (the `!vertexlabs` path to s55, asked from [[S-42 Discover Hub & Search Story]]): not answered by this story.
- **What *Let {company} update my title* does in the MVP** ([[D-39 The company domain and the title switch show in the MVP|D-39]]'s *Still open*): the app keeps it on screen only, on by default, saved nowhere. Whether its choice should be saved now, so it applies once companies can update titles: open.
- **"Hand it over before you leave"** names a hand-over that isn't in the MVP (P8): the owner can't leave a company at all until it is.
- **What you contribute to a company Ring** after joining (s74's *WHAT YOU CONTRIBUTE*): [[S-33 Ring Invitations & Join Story|Ring Invitations & Join · S6]], not built.

## Log

- 2026-11-05 · flagged [[FR-15 Companies Frontend Requirements]]: S-29 was rewritten as S1–S14 with its product rules decided inside the story (P1–P8, no decision cards). The old Companies · S6 (merged T-029) is gone: the list is S2, company detail S5, leave S9, and the business ↔ Ring link is decided as P2 (every company Ring carries its business; setup creates both). The domain shows as acme.co without Verified in the MVP (P6). Repoint the links that name Companies · S6.
- 2026-11-05 · flagged [[FR-19 Discover Hub & Search Frontend Requirements]]: S-29 was rewritten as S1–S14 with its product rules decided inside the story (P1–P8, no decision cards). The old Companies · S6 (merged T-029) is gone: the list is S2, company detail S5, leave S9, and the business ↔ Ring link is decided as P2 (every company Ring carries its business; setup creates both). The domain shows as acme.co without Verified in the MVP (P6). Repoint the links that name Companies · S6.
- 2026-11-05 · flagged [[FR-24 Exhibitor Frontend Requirements]]: S-29 was rewritten as S1–S14 with its product rules decided inside the story (P1–P8, no decision cards). The old Companies · S6 (merged T-029) is gone: the list is S2, company detail S5, leave S9, and the business ↔ Ring link is decided as P2 (every company Ring carries its business; setup creates both). The domain shows as acme.co without Verified in the MVP (P6). Repoint the links that name Companies · S6.
- 2026-11-05 · flagged [[S-42 Discover Hub & Search Story]]: S-29 was rewritten as S1–S14 with its product rules decided inside the story (P1–P8, no decision cards). The old Companies · S6 (merged T-029) is gone: the list is S2, company detail S5, leave S9, and the business ↔ Ring link is decided as P2 (every company Ring carries its business; setup creates both). The domain shows as acme.co without Verified in the MVP (P6). Repoint the links that name Companies · S6.
- 2026-11-05 · flagged [[S-59 Exhibitor Story]]: S-29 was rewritten as S1–S14 with its product rules decided inside the story (P1–P8, no decision cards). The old Companies · S6 (merged T-029) is gone: the list is S2, company detail S5, leave S9, and the business ↔ Ring link is decided as P2 (every company Ring carries its business; setup creates both). The domain shows as acme.co without Verified in the MVP (P6). Repoint the links that name Companies · S6.
- 2026-11-05 · flagged [[S-15 Ring Access Engine Story]]: S-29 P9 (decided in the story, 2026-11-05): every member of a company can read the company's card Ring (its top Ring), even when only in a lower Ring of it; reading gives no membership, no roster, no other Ring. The engine answers it like every other view.
- 2026-11-05 · flagged [[BD-08 Ring Access Engine Backend Delivery]]: S-29 P9 (decided in the story, 2026-11-05): every member of a company can read the company's card Ring (its top Ring), even when only in a lower Ring of it; reading gives no membership, no roster, no other Ring. The engine answers it like every other view.
- 2026-11-05 · flagged [[S-14 Profiles & Pin Name Story]]: S-29 P10 (decided in the story, 2026-11-05): the main profile gets a role field (job title) next to company; together they are the Company & role field Companies shows as the work identity (S-29 S4, S8).
- 2026-11-05 · flagged [[FR-07 Profiles & Pin Name Frontend Requirements]]: S-29 P10 (decided in the story, 2026-11-05): the main profile gets a role field (job title) next to company; together they are the Company & role field Companies shows as the work identity (S-29 S4, S8).
- 2026-11-05 · flagged [[FR-15 Companies Frontend Requirements]]: S-29 added P9 (every company member reads the company's card Ring), P10 (a role field on the main profile) and P11 (my title only on the company row matching my profile's company), all decided in the story; cite them.
- 2026-11-05 · flagged [[BD-15 Companies Backend Delivery]]: S-29 added P9 (every company member reads the company's card Ring, through the access engine) and P11 (the title shows only on the company matching the profile's company).
- 2026-11-11 · `tickets/pm/M-03-shared-rings/F-15-companies/S-29-design-nov-2026` · the Nov 2026 design's s72 refused on three points, decided by Omar Fostok: no purpose on an invitation row (D-36), no work email or colleague's QR as a way in (D-33, D-35; work email wanted later); a design-disagrees row added. The story's status is unchanged
- 2026-11-12 · `tickets/pm/M-03-shared-rings/F-15-companies/S-29-app-778d9b4` · roles owner, admin (two levels, S-31) and member; rights lines for admins only; YOUR COLLEAGUES and the count for the owner, an admin, or when members can see each other; the owner's "You own {company}. Hand it over before you leave." and no Leave; the Leave copy with the admin clause only for admins; P4 and P6 kept in the MVP per D-39 (criteria, states and design rows rewritten; the switch's MVP behaviour an open question), decided by Omar Fostok 2026-11-11, app 778d9b4; cleared the D-39 and FD-15 (2026-11-11) flags
- 2026-11-12 · flagged [[FR-15 Companies Frontend Requirements]]: the owner line in place of Leave, the member's Leave copy, YOUR COLLEAGUES, P4/P6 per D-39
- 2026-11-15 · `tickets/pm/M-03-shared-rings/F-15-companies/S-29-decisions-applied` · criteria brought in line with decisions already made: D-33 (no verified email on S2, S4, S8, S9, persona, P1, P5; S12 marked not in this version), D-35 ("Invitation, code or a join QR"), D-36 (no "who it's for" on the S3 invitation row or under each Ring in S6), D-34 (colleagues as the card they picked); P6's domain is the business's website, not S12; "not available yet" refreshed against the backend (invitations and join requests, `RingMember.origin`, roster names, `membersCanSeeEachOther`, `GET /rings/:ringId/colleagues` built), Delegated Admins · S6 repointed to S-31; **P12 added, decided by Omar Fostok 2026-11-15**: a team member with no Ring is listed on s72 (closes P1 against S2). Cleared the D-31, D-33, D-34, D-35, D-36 and S-31 flags. Status kept `approved` (records decisions already made; P12 is Omar Fostok's own call)
- 2026-11-30 · `tickets/pm/M-03-shared-rings/F-15-companies/S-29-decisions-2026-11-30` · decided by Omar Fostok: (1) S1, the business account entry is a YOUR BUSINESS ACCOUNT section on My companies (s72), shown to everyone, as the app has it; *Create a business account* on Me removed (and from the backend's item 3); (2) **S15 added** from [[D-42 An organizer is an approved company]]: the owner asks to organize events from *Organize events* on s73 (owner only) or *Ask to organize events* in the Dashboard, the same request; s73 shows Pending, Approved ("You can create events in the Dashboard") or Declined (may ask again, never why); a super admin approves it or makes the company an organizer directly ([[F-44 Organizers & Events Oversight]]); S11 and the backend's item 10 follow; (3) S2 / S3, *Join a company Ring* and *Review* open S-33's existing join flow (invitation, code, join QR), not a separate company screen; (4) the S1 count on Me, the S2 empty state and footnote, and P11 are built together with the Companies API, not before. The D-42 flag cleared. Back to `draft` for Omar Fostok's review (S15 is new scope).
- 2026-11-30 · flagged [[FR-15 Companies Frontend Requirements]]: S1's business account section on s72 (none on Me), S15 *Organize events* on s73 with its three states, S2 / S3 through S-33's join flow, and what waits for the Companies API; for `/frontend` once the story is approved.
- 2026-12-01 · `tickets/pm/M-03-shared-rings/F-15-companies/S-29-readings-2026-12-01` · decided by Omar Fostok on the readings the backend took ([[BD-15 Companies Backend Delivery]], *Readings the code took*), recorded as P13–P17. **Confirmed as built:** only active companies are listed (P13); any admin level of a Ring, the owner, and members while the Ring lets them see each other see its people count, and an allowed count that is empty reads 0 (P15); a block with the owner removes the company, team members included (P16); the badge comes from owning the company or administering one of its Rings (P17). **Changed:** (1) an owner whose setup isn't finished sees "Finish setting up {name}" on My companies' *Business account* row, opening the setup where they stopped, the draft still listed for nobody (P13, S1); (2) one company per person in the MVP, the setup refuses a second (P14, S1). The "Not available yet" lines of S2, S5, S7 and S9 now name the shipped routes; the backend list marks items 1, 3, 4, 6, 9 and 10 (owner's side) built and adds item 11. The BD-15 flag cleared. The story stays approved (it records decisions on what was built). Flagged [[BD-15 Companies Backend Delivery]] (its `@pm` item is answered, and item 11 is new) and [[FR-15 Companies Frontend Requirements]] (the "Finish setting up" row).
- 2026-12-01 · `tickets/pm/M-05-events/F-24-exhibitor/S-59-setup-saves` · decided by Omar Fostok: how the setup saves (answers [[BD-15 Companies Backend Delivery]]'s flag on S-59). Step 1 creates the company as a draft with its first company Ring; each later step saves; *Finish* makes it active, listed and open to its team; a draft is listed for nobody and "Finish setting up {name}" reopens the setup at the step where the owner stopped (P13, S1, S13, backend item 11); one company per person, a second creation refused (P14). P2's link to Exhibitor · S7 repointed to S1. The story stays approved (it records Omar Fostok's decision). Flagged [[BD-15 Companies Backend Delivery]] and [[FR-15 Companies Frontend Requirements]].
- 2026-12-22 · `tickets/pm/M-10-dashboard/F-62-licences/S-129-answers` · S15 to the licence model of [[D-78 Licences in the first release]], on Omar Fostok's word: the app's *Organize events* on s73 becomes the licence request (a plan and the business details, the same request as the Dashboard's Buy a licence), with the licence's states in place of pending / approved / declined; backend item 10 says the built organizer request is the old model, replaced; the D-78 flag cleared. The story stays approved: the change records the owner's decision. Flagged [[FR-15 Companies Frontend Requirements]] and [[BD-15 Companies Backend Delivery]].
- 2026-12-22 · flagged [[FR-15 Companies Frontend Requirements]]: S15: Organize events on s73 becomes the licence request of D-78 (plan and business details, the same request as the Dashboard's Buy a licence), with the licence's states (no licence, waiting, active · verification pending, active · verified, not granted, suspended, ended) in place of pending / approved / declined. For /frontend
- 2026-12-22 · flagged [[BD-15 Companies Backend Delivery]]: S15 and backend item 10: the built organizer request (POST /businesses/:id/organizer-request, organizerStatus) is the old model, replaced by the licence request of D-78 that F-62 specifies. For /backend
