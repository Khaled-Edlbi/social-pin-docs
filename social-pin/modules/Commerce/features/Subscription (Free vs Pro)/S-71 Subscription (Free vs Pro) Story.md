---
id: S-71
type: story
module: commerce
feature: subscription
status: approved
scope: feature
screens: [s53, s70]
approvedBy: "khaled"
approvedAt: 2026-10-25
owner: "Omar Fostok"
related: ["D-59 The badge code changes every 60 seconds", "D-61 Three free static codes on socialpin.me links", "D-57 Five Rings you made yourself, no paid extra in the MVP", "S-37 Badge & QR Story"]
created: 2026-10-18
updated: 2026-12-21
tags: [story, story/approved, module/commerce, layer/business]
---

# Subscription (Free vs Pro) · User Story

> ⚠ Affected by [[D-40 The bell count, the tab cross-fade and Go Pro coming soon stay]] (2026-11-12): kept on purpose in the MVP: "Go Pro" on s70 stays "coming soon" with no price; S2's price ("Go Pro — $9 / month") and S3's purchase are not in the MVP

**Feature:** [[F-28 Subscription (Free vs Pro)]] · **Status:** Approved 2026-10-25 by khaled; the badge's Pro code removed 2026-12-21 on Omar Fostok's decisions D-59 and D-61 · **Frontend Requirements:** [[FR-28 Subscription (Free vs Pro) Frontend Requirements]] · **API Integration:** not yet (backend not built)

A user meets a Pro lock somewhere in the app (Smart Match, any-lounge access, Gemma automation) and lands on one subscription screen that explains the two plans and lets them go Pro. The lock itself is a server decision: `User.accountType` and a `Subscription` row exist in the schema, but there is no endpoint and no single gate yet, so no screen can show a truthful lock today.

## Persona

Any signed-in user (visitor or exhibitor) meeting a Pro gate: from the badge (s34), the event hub (s53) or Me (s68). The organizer is not a Pro customer in the app.

## Stories

### S1 · Meet a lock ([[Screen Index#s53|s53]])

**As a** Free user meeting a Pro feature, **I want** to see what it would give me, **so that** I decide with the value in front of me.

Acceptance criteria:
- [ ] **The badge has no Pro lock** (since 2026-12-21): on Free, the phone badge's code changes every 60 seconds ([[D-59 The badge code changes every 60 seconds|D-59]], [[S-37 Badge & QR Story|Badge & QR · S16]]), and everyone gets **3 static codes free** to print ([[D-61 Three free static codes on socialpin.me links|D-61]], [[S-37 Badge & QR Story|Badge & QR · S18]]). The 24 h code and "make this QR permanent" are gone.
- [ ] A lock (Smart Match, any-lounge access, Gemma automation) states the benefit in one line and "Get Pro" → [[Screen Index#s70|s70]].
- [ ] The lock is rendered from the account's plan as the server reports it, not from a client flag or a cached purchase.

### S2 · Subscription screen ([[Screen Index#s70|s70]])

**As a** user, **I want** Free and Pro side by side with the Pro gates named, **so that** I know what changes.

Acceptance criteria:
- [ ] Pro gates listed exactly: Smart Match, any-lounge access at events, Gemma automation (auto-requests, suggestions). The AI assistant entry is Pro per the brief. Permanent QR is no longer a gate (D-61: 3 static codes are free); more static codes ([[D-61 Three free static codes on socialpin.me links|D-61]]) and more than 5 Rings ([[D-57 Five Rings you made yourself, no paid extra in the MVP|D-57]]) are candidates for Pro later, not listed until decided.
- [ ] Shows my current plan, renewal date and price ("Go Pro — $9 / month" in the design); on Pro, the primary action becomes "Manage".
- [ ] Reached from s34, s53 and s68; "Go Pro" returns to [[Screen Index#s68|s68]] on success, and the screen that sent the user now shows the feature unlocked.

### S3 · Go Pro ([[Screen Index#s70|s70]])

**As a** Free user, **I want** to subscribe in one step with the store or provider the app uses, **so that** the lock lifts immediately.

Acceptance criteria:
- [ ] One call starts the subscription; the receipt is stored server-side; the plan flips to Pro only when the server says so.
- [ ] Pending state while the provider confirms; a failed purchase leaves the user on Free with the reason.
- [ ] A second tap during pending is ignored; reopening s70 shows the pending state, not a second purchase.

### S4 · Gates lift everywhere ([[Screen Index#s53|s53]])

**As a** new Pro user at an event, **I want** Smart Match, lounges and Gemma automation to unlock without restarting, **so that** the upgrade is felt where it matters.

Acceptance criteria:
- [ ] After S3 the client refetches the account and every gated screen re-reads the plan; tiles on s53 lose their lock.
- [ ] Any-lounge access shows mini-events as owned with no price ([[S-53 Events During Story]] S7); Smart Match opens s60 ([[F-36 Gemma AI]]).
- [ ] A gate the server still refuses (403) is shown as locked even on Pro; the client never overrides the server.

### S5 · Cancel and lapse ([[Screen Index#s70|s70]])

**As a** Pro user, **I want** to cancel and keep Pro until the period ends, **so that** I am not cut off early.

Acceptance criteria:
- [ ] "Manage" offers cancel; the screen shows "Pro until <date>" afterwards; gates stay open until then.
- [ ] At lapse the plan returns to Free: Smart Match and any-lounge lock; nothing the user created is deleted.

### S6 · Subscription endpoints and a single Pro gate

*From T-049 (status then: To do), merged 2026-10-27.*

Subscribe / cancel / status; `ProGate` helper used by Smart Match, lounges and Gemma automation (permanent QR removed 2026-12-21, D-61).

Screens: [[Screen Index#s70|s70]] Subscription

## States and motion the design asks for

- State: locked (needs Pro), unlocked; purchase pending / failed / succeeded; "Pro until <date>" after cancel.
- Motion: on success, the lock on the originating screen dissolves in place.
- State: the "Upgrade access" tile on s53 distinguishes an event-level upgrade (an order, [[S-69 Payments & Orders Story]] S5) from Pro (a subscription).

## Rules the backend already enforces

- `User.accountType` is `FREE` or `PRO`; `Subscription` keeps one live row per owner and plan (partial unique index).
- Nothing reads `accountType` to gate a feature yet; the plan is to have one `ProGate` helper every gated feature calls ([[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]]), so a gate is a server 403, never a client check.
- Gates named in the glossary and the brief: Smart Match, any-lounge access, Gemma automation, and permanent QR, which is no longer a gate ([[Glossary]]; [[D-61 Three free static codes on socialpin.me links|D-61]]).
- The badge code is the same for everyone: 60 seconds on the phone ([[D-59 The badge code changes every 60 seconds|D-59]]), plus 3 free static codes ([[D-61 Three free static codes on socialpin.me links|D-61]]); neither depends on the plan ([[F-18 Badge & QR]], [[S-37 Badge & QR Story|Badge & QR · S16, S18]]). Not built yet: the badge still lives 24 h today.
- Every visibility decision still goes through `RingAccessService`; Pro changes what features a user may use, never what a viewer may see of a profile ([[Ring Access Model]]).

## Open questions

- No decision note exists. Open points:
- [[S-71 Subscription (Free vs Pro) Story|Subscription (Free vs Pro) · S6]] — billing channel (app store vs the payment provider of [[S-69 Payments & Orders Story|Payments & Orders · S2]]: Stripe, with a simulated checkout until it is connected, D-44) and receipt storage; S3 and S5 depend on it.
- Whether the AI assistant entry on s53 ("AI assistant (Pro)" in the brief) is a gate of its own or part of "Gemma automation"; S2's list has three items until decided.
- Whether an exhibitor's business account carries its own plan or inherits the owner's.
- Decided 2026-12-21 by Omar Fostok: [[D-59 The badge code changes every 60 seconds]] (the Free badge is the 60 s code, no longer 24 h) and [[D-61 Three free static codes on socialpin.me links]] (a permanent code is no longer Pro; 3 are free); [[D-57 Five Rings you made yourself, no paid extra in the MVP]] (no change in the MVP). Still open: more static codes or more Rings as Pro benefits once Pro can be bought (D-61, D-57).

## Log

- 2026-12-21 · the badge's Pro lock and the "permanent QR" gate removed (S1, S2, S5, S6, *States and motion*, *Rules*), on [[D-59 The badge code changes every 60 seconds|D-59]] and [[D-61 Three free static codes on socialpin.me links|D-61]] (decided by Omar Fostok 2026-12-21); S1 now meets its lock on s53. Clears the [[D-12 The badge QR is a socialpin.me link|D-12]] flag (the Pro permanent code no longer exists). Approved by Omar Fostok 2026-12-21 with the app-ready parts, so the story stays approved
- 2026-12-21 · flagged [[FR-28 Subscription (Free vs Pro) Frontend Requirements]]: the badge's Pro lock and the permanent-QR gate are removed (D-59, D-61): S1 meets its lock on s53, S2 lists three gates
