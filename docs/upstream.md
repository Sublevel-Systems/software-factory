# Upstream

Copied files and whether they were changed.

Factory license: MIT, Copyright (c) 2026 Sublevel Systems. Copied skill text stays under Matt Pocock's MIT notice in `THIRD_PARTY_LICENSES.md`.

## Skills

Source repo: [mattpocock/skills](https://github.com/mattpocock/skills)
Commit: `9169c92c5e536f285f006f878095963b4afc675e` (2026-12-08)
License: MIT, Copyright (c) 2026 Matt Pocock
Change: **none**. Each `skills/<name>/` is a copy of the upstream skill folder, flattened from `skills/engineering/` or `skills/productivity/`. Extra files (`agents/openai.yaml`, sibling markdown, scripts) are kept.

| Skill | Upstream path | Changed? |
|---|---|---|
| `grill-with-docs` | `skills/engineering/grill-with-docs` | no |
| `writing-for-agents` | `skills/productivity/writing-for-agents` | no |
| `to-spec` | `skills/engineering/to-spec` | no |
| `to-tickets` | `skills/engineering/to-tickets` | no |
| `grilling` | `skills/productivity/grilling` | no |
| `wayfinder` | `skills/engineering/wayfinder` | no |
| `handoff` | `skills/productivity/handoff` | no |
| `research` | `skills/engineering/research` | no |
| `prototype` | `skills/engineering/prototype` | no |
| `diagnosing-bugs` | `skills/engineering/diagnosing-bugs` | no |
| `code-review` | `skills/engineering/code-review` | no |
| `retro` | `skills/engineering/retro` | no |
| `pr` | `skills/engineering/pr` | no |
| `improve-codebase-architecture` | `skills/engineering/improve-codebase-architecture` | no |
| `codebase-design` | `skills/engineering/codebase-design` | no |
| `triage` | `skills/engineering/triage` | no |
| `implement` | `skills/engineering/implement` | no |
| `tdd` | `skills/engineering/tdd` | no |
| `domain-modeling` | `skills/engineering/domain-modeling` | no |

`domain-modeling` is not named on the course page. It is included because `grill-with-docs` and `improve-codebase-architecture` call it.

## Rules

Source repo: [Ghostcoded-2025/base-template](https://github.com/Ghostcoded-2025/base-template)
Source paths: `.cursor/rules/documentation.mdc`, `.cursor/rules/eslint-never-disable.mdc`, `.cursor/rules/no-backwards-compatibility.mdc`
Change: **header only** in `rules/src/` (`scope: always` plus `description`). Generated `rules/*.mdc` matches the base-template `.mdc` bytes. Generated `adapters/claude/rules/*.md` is the body (always-on; no `paths`).

App-specific base-template rules (`seo-ssg.mdc`, `supabase-data-api-grants.mdc`) are not copied.

## pstack

Not copied. Reference: [cursor/plugins pstack](https://github.com/cursor/plugins/tree/main/pstack), MIT, Copyright (c) 2026 Lauren Tan.
