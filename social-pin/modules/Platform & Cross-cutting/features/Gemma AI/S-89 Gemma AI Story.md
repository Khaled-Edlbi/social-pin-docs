---
id: S-89
type: story
module: platform
feature: gemma
status: draft
scope: feature
screens: [s13, s60]
owner: "Omar Fostok"
related: ["D-06 Yearly rename, old name freed, case-insensitive", "S-53 Events During Story", "S-64 Meetings Story"]
created: 2026-10-18
updated: 2026-12-27
tags: [story, story/draft, module/platform, layer/business]
---

# Gemma AI · User Story

> ⚠ Affected by [[S-18 Rings Story]] (2026-10-29): three more Gemma entry points are this story's and hidden until Gemma is built: "**Gemma: suggest**" (Ring names, s18), "**Gemma: rewrite**" (who a Ring is for, s22), "**Suggested by Gemma**" (people for a new Ring, s19).

> ⚠ Affected by [[S-17 Ring Projection Story]] (2026-10-29): s23's "**Gemma: rewrite**" (the bio) is this story's and is not shown until Gemma is built ([[S-17 Ring Projection Story|Ring Projection · S3]]), like s06's "Gemma: suggest" ([[S-14 Profiles & Pin Name Story|Profiles & Pin Name · S1]]).

**Feature:** [[F-36 Gemma AI]] · **Status:** Draft (awaiting product sign-off) · **Frontend Requirements:** [[FR-36 Gemma AI Frontend Requirements]] · **API Integration:** not yet (backend not built)

Gemma is the assistant that sits across the app rather than in a tab: a sheet opened from Home, a suggestion inside the accept flow, a list of matches at an event, and small nudges wherever a name or a bio is typed. The user is asking "what should I do next" about their Rings, their connections and their meetings, and the one rule that makes Gemma safe in this product is that she may only see what the asking user may see. Nothing is built; the schema for sessions, messages, actions and match results exists.

## Persona

A personal user on Home (Free, or Pro for automation), and the same user in event mode looking for the right five people to meet. **Smart Match at events is for every attendee, not only Pro** (decided by Omar Fostok, 2026-12-27, as [[S-53 Events During Story|Events During · S6]]); Pro gates any action Gemma takes on the user's behalf.

## Stories

### S1 · Open the Gemma sheet from Home ([[Screen Index#s13|s13]])

**As a** user on Home **I want** "Ask Gemma" to open a context-aware sheet **so that** I get suggestions about the Ring and screen I am on, not a generic chat.

Acceptance criteria:
- [ ] The sheet opens over s12 with the context set to the active Ring; its entry affordance is the same wherever Gemma appears ([[Wireframe Brief#Gemma|§13]]).
- [ ] Suggestions arrive as cards with one action each; a card that would change a Ring or send something is marked "needs your confirmation".
- [ ] "Later" dismisses to s11 with nothing changed.

### S2 · Suggest a Ring on accept ([[Screen Index#s13|s13]])

**As a** user accepting a connection **I want** Gemma to propose which Ring to put the person in **so that** I pick the right perspective in one tap.

Acceptance criteria:
- [ ] The card names a Ring from the user's own list with a reason that reveals nothing about the other person beyond what the user already sees.
- [ ] "Accept into Clients" goes to s46 with that Ring pre-selected; the actual grant is made there by [[F-14 Connections]], never by Gemma.

### S3 · Meeting actions from the sheet ([[Screen Index#s13|s13]])

**As a** user with meetings **I want** Gemma to surface "open meeting" and "reschedule" **so that** meeting admin is one tap from Home.

Acceptance criteria:
- [ ] "Open meeting" and "Reschedule" both go to s67 for that meeting; the change is made on s67 by [[F-26 Meetings]].
- [ ] A meeting the user cannot see never appears, even as a hint.

### S4 · Smart Match at an event ([[Screen Index#s60|s60]])

**As an** attendee in event mode **I want** a ranked list of people and exhibitors worth meeting, with Strong / Good / Weak strength **so that** I spend the event on the right conversations.

Acceptance criteria:
- [ ] Each card shows the match strength and human-readable reasons that never name a private interest ("shared industry", not which one).
- [ ] Cards surface and stack by strength; the list only includes people and exhibitors registered for the event and visible to the user.
- [ ] **Every attendee gets the list, Free or Pro** (decided by Omar Fostok, 2026-12-27, as [[S-53 Events During Story|Events During · S6]]); there is no upgrade prompt in its place.
- [ ] **For the designer** (Nov 2026 design, kept by Omar Fostok 2026-11-11): s60 shows 94% / 88% / 81% and a reason naming the interest ("You both work on AI support tools"). Strength stays Strong / Good / Weak and reasons stay general. (The design's list for a Free user stands since 2026-12-27.)
- [ ] **Interests never leave the app** (kept 2026-11-11): no organizer form (s50a, [[S-49 Events Before Story|Events Before]]) is pre-filled with my interests and nothing sends them out; they only shape suggestions inside the app (Rules, [[F-37 Interests]]).

### S5 · Request a meeting from a match ([[Screen Index#s60|s60]])

**As an** attendee **I want** "Request meeting" on a card to open the slot-based request **so that** acting on a match is continuous.

Acceptance criteria:
- [ ] "Request meeting" goes to s59 pre-filled with the matched person; the request is sent by [[F-26 Meetings]].
- [ ] **Later** (decided by Omar Fostok, 2026-12-23, [[S-64 Meetings Story|Meetings]]): automatic meeting requests by Gemma. When they come, Gemma may auto-send requests only after an explicit per-batch confirmation; each sent request is recorded as an executed AI action.

### S6 · Suggestions while typing

**As a** user choosing a Pin name, naming a Ring or writing a bio **I want** Gemma to offer options **so that** blank fields are easier.

Acceptance criteria:
- [ ] Pin-name suggestions are derived **only from the user's own name** (what they typed and their full name), the only input Gemma gets for them, and checked for availability one at a time; none is derived from other users' names ([[D-06 Yearly rename, old name freed, case-insensitive]]). Suggestions that differ from a taken name by capitals only are never offered: names ignore capitals.
- [ ] On a rename, suggestions are offered only when a rename is allowed (once a year, [[S-14 Profiles & Pin Name Story]] S5).
- [ ] Bio rewrite and Ring-name suggestions are offered inline and never applied without a tap.

### S7 · Gemma assistant sheet and suggestions

*From T-051 (status then: Needs a decision), merged 2026-10-27.*

Model and provider undecided. Every suggestion scoped by what the asking user can see.

Screens: [[Screen Index#s13|s13]] Gemma sheet


### S8 · Smart Match

*From T-052 (status then: Blocked), merged 2026-10-27.*

Over interests and event participants; strength Strong / Good / Weak; auto-request meetings via Meetings · S9. Since 2026-12-27 (decided by Omar Fostok): **for every attendee at events, not only Pro**; the automatic meeting requests are later (2026-12-23).

Screens: [[Screen Index#s60|s60]] Smart Match

## States and motion the design asks for

- State: sheet idle, loading, suggestions, "needs confirmation", Pro upsell; Smart Match empty (no event), loading, list ([[Wireframe Brief#Smart Match|§8.4]], [[Wireframe Brief#Gemma|§13]]); the brief's "Free locked" state is not built for Smart Match at events (S4, 2026-12-27).
- Motion: the sheet rises over the current screen; match cards surface and stack by strength; accepting a suggestion flows straight into the slot-based meeting request.

## Rules the backend already enforces

- Nothing is built. The schema fixes the shape: `AiSession` has a `contextType` (PROFILE, RING, EVENT, MEETING, DISCOVERY); `AiAction` types are SUGGEST_RING, SUGGEST_RING_MERGE, SUGGEST_LINK_CHANGE, INTRODUCE_FRIENDS, SEND_MEETING_REQUEST, SUGGEST_EXHIBITOR, SUGGEST_ATTENDEE; sensitive actions start at `AWAITING_CONFIRMATION`.
- `MatchResult.reasons` are scrubbed of the private interests that produced them; interests never have an outward entity ([[F-37 Interests]]).
- Every suggestion is scoped by [[F-08 Ring Access Engine]]; every AI action is audited ([[F-30 Audit Log]]).

## Open questions

- Decided: [[D-06 Yearly rename, old name freed, case-insensitive]] (S6). Whether the suggestions come from Gemma or from a plain server rule is not decided; either way the input is the person's own name only.
- [[S-89 Gemma AI Story|Gemma AI · S7]] needs a model and provider decision; no decision note exists for it yet.

## Log

- 2026-11-11 · `tickets/pm/M-08-platform/F-36-gemma/S-89-design-nov-2026` · the Nov 2026 design refused on s60 (% scores, a reason naming the interest, the list for Free users) and s50a (interests sent to the organizer), decided by Omar Fostok: S4 keeps Strong / Good / Weak, general reasons, Pro only; interests never leave the app. Stays draft
- 2026-11-11 · flagged [[S-49 Events Before Story]]: s50a must not pre-fill or send my interests to the organizer (S-89 S4)
- 2026-12-27 · `tickets/pm/M-06-meetings/F-26-meetings/S-64-mvp` · decided by Omar Fostok, 2026-12-27: Smart Match at events is for every attendee, not only Pro, as S-53 S6 (Persona, S4, S5, S8); Gemma's automatic meeting requests later (2026-12-23, S-64). Stays draft: the story was never approved as a whole
- 2026-12-27 · flagged [[FR-36 Gemma AI Frontend Requirements]]: Smart Match at events is for every attendee, not only Pro (decided by Omar Fostok 2026-12-27, as S-53 S6): no upgrade prompt in place of the list; Gemma's automatic meeting requests later (2026-12-23)
- 2026-12-27 · flagged [[F-36 Gemma AI]]: Smart Match at events is for every attendee, not only Pro (decided by Omar Fostok 2026-12-27, as S-53 S6); Gemma's automatic meeting requests later
