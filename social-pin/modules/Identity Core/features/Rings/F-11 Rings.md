---
id: F-11
type: feature
module: identity
feature: rings
priority: critical
release: mvp
screens: [s08, s09, s16, s17, s18, s19, s20, s21, s22, s26, s27, s62]
owner: "Omar Fostok"
created: 2026-10-18
updated: 2026-11-01
tags: [feature, module/identity, priority/critical, release/mvp]
---

# Rings

> ⚠ Affected by [[BD-11 Rings Backend Delivery]] (2026-11-05): backend main 12172c6: the six settings exist on a Ring and GET /rings/shared-with-me returns people, not the Ring's name; the 'Not built yet' line is stale (/owner)

**Backend:** Done · **Priority:** Critical · **Release:** MVP · **Module:** [[M-01 Identity Core Module|Identity Core]]

**Layers:** [[S-18 Rings Story|Story]] · [[FR-11 Rings Frontend Requirements|Frontend Requirements]] · [[BD-11 Rings Backend Delivery|Backend Delivery]] · [[BI-08 Rings Backend Integration|Backend Integration]] · [[FD-12 Rings Frontend Delivery|Frontend Delivery]] · [[QB-12 Rings QA Backend|QA Backend]] · [[Rings QA Frontend|QA Frontend]]

My Rings and Shared-with-me lists; the first Ring from a template at sign-up; a four-step wizard (name it → who is in it → what it shows → how you appear) with a colour, an icon, who it's for, and a start (blank, a copy of another Ring, or a temporary Event Ring); edit; the default Ring (the "Public" Ring strangers see, changed on a Ring's Access screen); delete; the six Ring settings; and the keep / merge / let it go choice for temporary Rings.

## Design reference

| Screen | Name | Note |
|---|---|---|
| [[Screen Index#s08|s08]] | First Ring | The default "Public" Ring is created by complete-registration; three templates (Work, Events, Personal) pre-fill s09 |
| [[Screen Index#s09|s09]] | Create first Ring | Name, colour (not drawn yet), what it shows, expiry |
| [[Screen Index#s16|s16]] | My Rings | Default first; no make-default or delete on the list |
| [[Screen Index#s17|s17]] | Shared with me | One row per person; a Ring's name only when joined knowingly (backend not yet); invites todo |
| [[Screen Index#s18|s18]] | New Ring · step 1 | "Start from": Blank, Copy an existing Ring (needs a copy endpoint, D-05), Event Ring (temporary, dates); no type picker |
| [[Screen Index#s19|s19]] | New Ring · step 2 (who is in it) | People from my connections (needs the connections list, [[F-14 Connections]]) |
| [[Screen Index#s20|s20]] | New Ring · step 3 (what it shows) | The library switched on per Ring ([[F-10 Ring Projection]]), not built |
| [[Screen Index#s21|s21]] | New Ring · step 4 (how you appear) | Photo, bio, three of the settings, a summary |
| [[Screen Index#s22|s22]] | Edit · name & purpose | Who it's for (a setting, D-04), not built |
| [[Screen Index#s26|s26]] | Edit · access | Expiry, "Make this my default Ring", Delete; settings decided (D-04), not built |
| [[Screen Index#s27|s27]] | Edit · permissions | The settings (D-04's three join choices; the three later ones hidden), not built |
| [[Screen Index#s62|s62]] | Post-event summary | Keep / merge / expire done |

Wireframe brief sections: [[Wireframe Brief#Ring management|§4.2 Ring management]], [[Wireframe Brief#Post-event|§8.5 Post-event]]

Prototype: `socialPin-design/.proto2.json` (screen ids above), click-through map in [[Navigation Map]], see [[Design Reference]].

## Product rules

- **Six settings at launch**, each defaulting to the private choice: who it's for (empty), who can request to join (**only with a code or by invitation**), **approve each one**, members can see each other (**off**), members can invite others (**off**), members can save attachments (**off**). Required work email domain, "members can message me" and "see when I'm at an event" come later, with companies, messaging and events ([[D-04 Ring settings at launch and their defaults]]).
- The **owner and the Ring's admins** can change a Ring's settings.
- When "members can see each other" is on, members see each other's **full cards**; while it is off, only the owner sees who is in the Ring.
- **A member never learns which Ring they are in**: Shared with me lists the people who share with me, never a Ring's name, colour or type ([[D-14 Shared with me lists people, never the Ring]]). The one exception: a Ring the member **joined knowingly** (an accepted invitation, a code, a verified work email) shows its name; one the owner placed them in never does ([[D-18 Ring names shown when joined knowingly]]).
- **Copying a Ring** copies its fields, bio, photo, colour and settings, **never its members**; afterwards the two are independent ([[D-05 Inherit per field, copy without members]]).
- Not built yet: none of the settings exist on a Ring today, and `GET /rings/shared-with-me` still returns the Ring's name to members.

## Work

One story per feature (since 2026-10-27): all of this feature's work is in [[S-18 Rings Story]]. The tasks merged into it on 2026-10-27:

| Was | Title | Status then | Priority | Now in the story |
|---|---|---|---|---|
| T-059 | Decide Ring settings | Done | critical | history only |

### Log of the merged tasks

- T-059 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-059 · 2026-10-25 · `tickets/pm/M-01-identity/F-11-rings/T-059-closed` · closed: ND-04 decided by molham on [[D-04 Ring settings at launch and their defaults]]; the empty T-059 Story template retired (a Decide task has no story of its own); flag cleared.

## Decisions

- [[ND-04 Ring settings]] — decided, six settings at launch with private defaults ([[D-04 Ring settings at launch and their defaults|D-04]])
- [[ND-05 Copy or inherit]] — decided, inherit per field, copy without members ([[D-05 Inherit per field, copy without members|D-05]])
- [[ND-14 Connection-granted Ring on Shared with me]] — decided, Shared with me lists people, never the Ring ([[D-14 Shared with me lists people, never the Ring|D-14]])
- [[ND-66 The default Ring is called Core]] — decided, the default Ring is called the Core Ring ([[D-66 The default Ring is called the Core Ring|D-66]]); S-18 part to come
- [[ND-57 How many Rings a person can make]] — decided, 5 Rings you made yourself, no paid extra in the MVP ([[D-57 Five Rings you made yourself, no paid extra in the MVP|D-57]]); S-18 part to come

## Related

- [[F-09 Ring Members]]
- [[F-10 Ring Projection]]
- [[F-08 Ring Access Engine]]
- [[F-03 Counts]]
- [[F-16 Delegated Admins]]
- [[F-17 Ring Invitations & Join]]
- [[F-21 Event Ring Auto-creation]]
- [[F-31 Cleanup Jobs]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
