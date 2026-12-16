# Layers and course weeks

This factory is built across **14 weeks**. Week 1 ships the scaffold, install contract, and 19 skills. Later weeks add gates, reusable workflows, policy, and hooks. Rules stay in the app repo.

Pocock's public cohort is a 2-week lesson drop; the week numbers below are the factory build schedule that maps those lessons (and pstack, by reference) onto this repo.

## Factory weeks

| Week | What this repo adds | Pocock skills | pstack (link only) | Poteto layer |
|---|---|---|---|---|
| 1 | Scaffold, manifests, skill fallback, install contract | none | [pstack README](https://github.com/cursor/plugins/blob/main/pstack/README.md) | 7 Agent judgment (skills as text) |
| 2 | Domain language in apps (glossary, ADRs) | `grill-with-docs`, `writing-for-agents`, `domain-modeling` | `no-prose` | 7, plus domain language for layer 1 |
| 3 | Specs and tickets | `to-spec`, `to-tickets`, `grilling` | `swarm` | 7 |
| 4 | Maps for work larger than one session | `wayfinder`, `handoff`, `research`, `prototype` | none | 7 |
| 5 | Diagnosis; start encoding repeated mistakes | `diagnosing-bugs` | `correct`, `principle-encode-lessons-in-structure` | 7 → move up when a check can hold the rule |
| 6 | Automated checks (lint, types, tests) — not shipped in week 1 | none named | none named | 2 Static analysis, 3 Testing, 6 Feedback loop |
| 7 | Review loop | `code-review`, `retro`, `pr` | `create-verification-skill`, `interrogate`, `reflect` | 6–7 |
| 8 | Codebase shape | `improve-codebase-architecture`, `codebase-design`, `to-spec` | `no-comments`, `arena`, `correct` | 1 Codebase shape |
| 9 | Intake; safety hooks (planned) | `triage` | none | 6–7 |
| 10 | Implementation discipline | `implement`, `tdd` | `poteto-help`, `poteto-mode` | 3 Testing, 7 |
| 11 | Lane policy / gates (planned; empty `policy/`, `gates/` in week 1) | none | none | 6 Feedback loop |
| 12 | Unattended / long runs | none | `show-me-your-work` | 6–7 |
| 13 | Factory workflows and triggers (planned; empty `.github/workflows/`) | none | none | 6, plus poteto's "run work while you sleep" |
| 14 | App-specific factory design and ratchet | none | none | Whole stack; do not automate a low-trust loop |

Weeks 6, 11, 13, and 14 have no Pocock skill in the course table. They exist so checks, policy, and automation land in structure instead of more prose.

## Poteto's seven technique groups

Source: poteto / pstack (seven layers). A rule goes in the **highest** layer that can hold it. Layer 7 is last.

| Layer | What it stops | Where this factory puts it |
|---|---|---|
| 1 Codebase shape | A change that looks right in one file and is wrong for the repo | Week 8 skills. The app's `no-backwards-compatibility` rule stays in base-template |
| 2 Static analysis | Bad states that still compile | Week 6 (planned). The app's `eslint-never-disable` rule stays in base-template; a lint that fails the build is the layer-2 form |
| 3 Testing | Behavior that breaks with no one noticing | Week 10 `tdd`; week 6 checks |
| 4 Formal methods | Paths tests rarely reach | **Gap.** No course week. Do not pretend a skill covers this. |
| 5 Runtime | Bad input and half-finished steps in production | **Gap.** Course mentions data sources and frontend verification later; no runtime skill is copied. |
| 6 Feedback loop | Regressions between changes | Weeks 5–7, 9, 11–13: CI, review, triage, gates, workflows |
| 7 Agent judgment | Only what no tool above can decide | Week 1 skills here; app rules in base-template; prune with `no-prose` (pstack, not copied) |

## Gaps

- **pstack is not vendored.** Apps that want `/poteto-mode`, `/correct`, `/no-prose` install pstack themselves.
- **Formal methods** and most **runtime** checks are unnamed in the course skill list.
- **Hooks** are week 9, not week 1 (`hooks/README.md`).
- **Rules are not in this repo.** Keep them in the app (base-template).
- **Reusable workflows** are weeks 13–14, not week 1. Cross-org secret passing is documented now so apps do not invent a secrets path in this repo.
