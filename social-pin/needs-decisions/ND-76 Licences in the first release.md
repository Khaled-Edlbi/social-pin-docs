---
id: ND-76
type: needs-decision
status: open
features: [organizer-account, organizers-oversight, event-setup]
blocks: [organizer-account]
decider: "owner"
screens: []
owner: "Omar Fostok"
affects: ["F-45 Organizer Account & Team", "F-44 Organizers & Events Oversight", "F-46 Event Setup & Publishing"]
related: ["D-42 An organizer is an approved company"]
created: 2026-12-22
updated: 2026-12-22
tags: [needs-decision, needs-decision/open]
---

# ✅ ND-76 · Licences in the first release

**Status:** open · **Decider:** owner · **Raised:** 2026-12-22 · **Needed by:** [[F-45 Organizer Account & Team]] · **Feature:** [[F-45 Organizer Account & Team]]

> The needs-decision card: `draft` while the question is written, `open` once it is ready for the decider; it shows **Fulfilled** by itself once its decision card (D-NN) is `decided`. The cards in `blocks` are **Blocked · ND-76** while this is `draft` or `open` and return to their own status once it is fulfilled. Nobody edits their `status:` for this, and nobody types `fulfilled` or `decided` here.

## What has to be decided

Whether an organizer needs a **licence** to run events in the first release. A licence would set how many events a company may run: the organizer sees it and buys it in the Organizer Workspace, and Social Pin staff grant and change it in the Admin Console. Without one, an approved company ([[D-42 An organizer is an approved company]]) creates as many events as it likes. [[F-45 Organizer Account & Team]], [[F-44 Organizers & Events Oversight]] and [[F-46 Event Setup & Publishing]] need to know whether creating an event checks a limit.

## Notes

- The Dashboard design has a **Licence** screen under the company's section of the Organizer Workspace sidebar (OrgLicence); no card describes it yet.
- Staff already approve a company before it can create events ([[F-44 Organizers & Events Oversight]], release mvp since 2026-12-22).
- Raised and decided in one step on Omar Fostok's word, 2026-12-22.

## Options

1. **Licences come later. In the first release an approved company can create events with no licence limit.** *Chosen.*
2. Licences in the first release: a Dashboard feature "Licences" (release mvp); the organizer sees and buys a licence that sets how many events it may run; staff grant and change it in the Admin Console.

## Responsible

`decider` above: the owner.

## Decision

Fulfilled by [[D-76 Licences come later]], decided 2026-12-22 by Omar Fostok: option 1.
