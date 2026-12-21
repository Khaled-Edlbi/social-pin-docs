---
id: F-28
type: feature
module: commerce
feature: subscription
priority: critical
release: mvp
screens: [s34, s70]
created: 2026-10-15
updated: 2026-11-01
tags: [feature, module/commerce, priority/critical, release/mvp]
---

# Subscription (Free vs Pro)

> ⚠ Affected by [[ND-07 Payment provider]] (2026-10-21): Pro is billed as a Stripe subscription; the story and the requirements can name it where the design says "subscription".

**Backend:** TODO · **Priority:** Critical · **Release:** MVP · **Module:** [[M-07 Commerce Module|Commerce]]

**Layers:** [[S-71 Subscription (Free vs Pro) Story|Story]] · [[FR-28 Subscription (Free vs Pro) Frontend Requirements|Frontend Requirements]] · [[BD-28 Subscription (Free vs Pro) Backend Delivery|Backend Delivery]] · [[Subscription (Free vs Pro) Backend Integration|Backend Integration]] · [[Subscription (Free vs Pro) Frontend Delivery|Frontend Delivery]] · [[Subscription (Free vs Pro) QA Backend|QA Backend]] · [[Subscription (Free vs Pro) QA Frontend|QA Frontend]]

Free vs Pro (s70) and the Pro gates: Smart Match, any-lounge access, Gemma automation, permanent QR.

## Design reference

| Screen | Name | Note |
|---|---|---|
| [[Screen Index#s34|s34]] | Badge (flip) |  |
| [[Screen Index#s70|s70]] | Subscription |  |

Wireframe brief sections: [[Wireframe Brief#Sub-events, lounges, upgrades|§8.3 Sub-events, lounges, upgrades]], [[Wireframe Brief#Account, subscription & settings|§12 Account, subscription & settings]]

Prototype: `socialPin-design/.proto2.json` (screen ids above), click-through map in [[Navigation Map]], see [[Design Reference]].

## Work

One story per feature (since 2026-10-27): all of this feature's work is in [[S-71 Subscription (Free vs Pro) Story]]. The tasks merged into it on 2026-10-27:

| Was | Title | Status then | Priority | Now in the story |
|---|---|---|---|---|
| T-049 | Subscription endpoints and a single Pro gate | To do | high | S6 |

### Log of the merged tasks

- T-049 · 2026-10-15 · created from the backend vs design comparison ([[Status Report 2026-10-15]])
- T-049 · 2026-10-18 · created as the backend half of T-049
- T-049 · 2026-10-18 · created as the frontend half of T-049

## Decisions

- [[ND-61 Three free static codes]] — decided, 3 static codes are free, so a permanent code is no longer a Pro benefit ([[D-61 Three free static codes on socialpin.me links|D-61]]); S-71 to update
- [[ND-57 How many Rings a person can make]] — decided, 5 Rings, no paid extra in the MVP ([[D-57 Five Rings you made yourself, no paid extra in the MVP|D-57]])
- [[ND-59 How long a badge code lives]] — decided, the Free badge code changes every 60 seconds, no longer 24 h ([[D-59 The badge code changes every 60 seconds|D-59]]); S-71 to update

## Related

- [[F-18 Badge & QR]]
- [[F-36 Gemma AI]]
- [[F-23 Events During]]
- [[F-27 Payments & Orders]]

Project context: [[Ring Access Model]] · [[Architecture]] · [[API Conventions]] · [[Spec Map]]
