---
id: F-16
type: feature
module: shared-rings
feature: delegated-admins
priority: critical
release: mvp
screens: [s15, s16, s22, s73]
owner: "omar"
created: 2026-10-15
updated: 2026-12-02
tags: [feature, module/shared-rings, priority/critical, release/mvp]
---

# Delegated Admins

**Backend:** Done on `main` @ `ea0648f`, but for the notification on appointment (S-96) · **Priority:** Critical · **Release:** MVP · **Module:** [[M-03 Shared Rings & Companies Module|Shared Rings & Companies]]

**Layers:** [[S-31 Delegated Admins Story|Story]] · [[FR-16 Delegated Admins Frontend Requirements|Frontend Requirements]] · [[BD-16 Delegated Admins Backend Delivery|Backend Delivery]] · [[BI-23 Delegated Admins Backend Integration|Backend Integration]] · [[FD-30 Delegated Admins Frontend Delivery|Frontend Delivery]] · [[QB-26 Delegated Admins QA Backend|QA Backend]] · [[QF-11 Delegated Admins QA Frontend|QA Frontend]]

A company Ring's owner makes some of its members admins, at one of two levels, **"Can edit what the Ring shows"** or **"Can also manage who's in it"**. The owner adds, changes and removes admins on the Ring's People tab; an admin finds the Rings they run under *Rings you manage* and edits them as far as their level allows. On backend `main` `ea0648f` ([[BI-23 Delegated Admins Backend Integration]]) and in the app ([[FD-30 Delegated Admins Frontend Delivery]], `social_pin` `main` `f45ecbc`); the notification on being made an admin waits on [[S-96 Notifications Story|S-96]].

## Design reference

| Screen | Name | Note |
|---|---|---|
| [[Screen Index#s15|s15]] | Ring people | The owner's **ADMINS** section (add, change, remove); the People tab for a "Can also manage who's in it" admin |
| [[Screen Index#s16|s16]] | My Rings | *Rings you manage* |
| [[Screen Index#s22|s22]] | Edit Ring | As an admin, by level |
| [[Screen Index#s73|s73]] | Company detail | My admin rights under *MY ROLE HERE* |

The design's two screens Edit · access (s26) and Edit · permissions (s27) are not used: the app has one Edit Ring screen, and the admins sit on the People tab ([[S-31 Delegated Admins Story|S-31]], *Where the design disagrees*).

Wireframe brief sections: [[Wireframe Brief#Ring management|§4.2 Ring management]]

Prototype: `socialPin-design/.proto2.json` (screen ids above), click-through map in [[Navigation Map]], see [[Design Reference]].

## Product rules

- **Admins are for company Rings**, and only the Ring's owner adds, changes or removes them; an admin must be a member of the Ring ([[S-31 Delegated Admins Story|S-31]] A1–A3).
- **Settings are by level** ([[D-47 Every admin reads the joining settings, the owner the rest|D-47]]): both levels edit the Ring's name, colour and icon, dates and what it shows; "Can also manage who's in it" also manages its people and the three joining settings. *Who it's for*, the two privacy settings, delete and default stay the owner's, and so do the parent Ring, the profile and the temporary switch ([[D-46 Parent Ring, profile and temporary stay the owner's|D-46]]).
- Every admin sees the Ring's member count ([[D-48 Every admin of a Ring sees its member count|D-48]]); a lapsed membership suspends the rights until it's renewed ([[D-49 A lapsed membership suspends admin rights until it is renewed|D-49]]).
- Not built yet: the notification on being made an admin ([[S-96 Notifications Story|S-96]]).

## Work

One story per feature (since 2026-10-27): all of this feature's work is in [[S-31 Delegated Admins Story]]. The tasks merged into it on 2026-10-27:

| Was | Title | Status then | Priority | Now in the story |
|---|---|---|---|---|
| T-006 | Delegated admin endpoints | To do | high | S6 |

### Log of the merged tasks

- T-006 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-006 · 2026-10-18 · created as the backend half of T-006
- T-006 · 2026-10-18 · created as the frontend half of T-006

## Decisions

- [[ND-04 Ring settings]] — decided, six settings at launch; the owner and the Ring's admins change them ([[D-04 Ring settings at launch and their defaults|D-04]])

## Related

- [[F-11 Rings]]
- [[F-15 Companies]]
- [[F-08 Ring Access Engine]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
