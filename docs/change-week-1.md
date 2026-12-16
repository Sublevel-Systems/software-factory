# Week 1 change (for agents)

Read this before Plan A leftovers, Plan B (`base-template` purge), or any edit that moves skills, rules, or workflows.

**Repo:** `Sublevel-Systems/software-factory` (public, MIT, Copyright (c) 2026 Sublevel Systems).  
**Branch:** `week-1-scaffold`. **Base:** `main` (empty-tree commit only). **PR:** https://github.com/Sublevel-Systems/software-factory/pull/1 — open, unmerged, untagged.  
**Do not** merge, tag `v0.0.0`, or start Plan B until Taylor says so **and** the install test has passed in Cursor and Claude Code.

## Locked decisions (Taylor, 2026-12-16)

| Decision | Value |
|---|---|
| Factory org/repo | `Sublevel-Systems/software-factory` |
| App org | `Ghostcoded-2025` |
| License | MIT, copyright **Sublevel Systems** |
| What the factory ships in week 1 | **Skills** (plugin). **Workflows** later. |
| Where **rules** live | **App repo only** (`base-template` `.cursor/rules/`). Factory does not package, generate, or copy rules. |
| Skills set | Course-used 18 + `domain-modeling` (19). pstack is a link, never copied. |
| Cloud fallback | `adapters/sync-skills` may commit skill copies into the app. Rules in the clone stay the app’s. |
| Tools | Cursor / Grok Build and Claude Code |

## What is true in this repo now

Plugin name `software-factory`, version `0.0.0`. Marketplace name `sublevel-systems`.

- **Skills:** 19 folders under `skills/`, byte-identical to `mattpocock/skills` commit `9169c92c5e536f285f006f878095963b4afc675e`. Extra files kept. Credits: `THIRD_PARTY_LICENSES.md`.
- **Install:** `docs/install-contract.md` (pin, no-secrets, cross-org Actions notes).
- **Fallback:** `python adapters/sync-skills --dest <app> --tool cursor|claude|grok|all`
- **Placeholders:** `gates/`, `policy/`, `templates/`, `.github/workflows/`, `hooks/` (no factory hooks until week 9).
- **Absent on purpose:** `rules/`, `scripts/build-adapters`, `scripts/check-adapters`, `adapters/claude/`.

`main` exists only so the PR has a base. Factory files live on `week-1-scaffold`.

## Plan A deltas (ignore the original Plan A on these)

Original Plan A copied three generic rules into the factory and generated Cursor `.mdc` plus Claude `.claude/rules`. **Superseded.** Those files were removed in commit `aa2b4e6`.

Claude Code still has no plugin rules channel. That is fine: the app keeps rules. Do not invent factory rule adapters.

## Plan B deltas (base-template purge)

Wait for merge + `v0.0.0` + install test. Then:

- **Install** the factory plugin (and fallback only if a tool fails). Pin the tag.
- **Delete duplicated skills** in that tool’s folder only after that tool loaded factory skills. Dropped 21 skills still leave the app (not copied here).
- **Keep every `.cursor/rules/*.mdc` file**, including `documentation.mdc`, `eslint-never-disable.mdc`, `no-backwards-compatibility.mdc`. Do not add factory-generated `.claude/rules/`.
- Verify factory **skills** load. Verify **app rules** still load from the app. A missing factory rule is success.
- Keep `AGENTS.md`, `docs/agents/`, `GLOSSARY.md`, ADRs, husky, eslint, app-specific rules, `supabase` plugin entry.

## Install test (still open)

Not run except `claude plugin validate` on this repo (passed; warning `ICON_MISSING`). Still needed on a throwaway `base-template` clone, no PR there:

1. Cursor: plugin pinned to this branch or SHA; list loaded factory skills; record version.
2. Claude Code: marketplace + `claude plugin install software-factory@sublevel-systems --scope project`; `claude plugin list` / `details`; list skills.
3. One Grok Build cloud agent and one Claude Code cloud session: list skills. Expect fallback. App rules should still appear from the clone.

## Guardrails

- Pin a tag or SHA. Apps do not follow factory `main`.
- Factory never holds secrets. Apps pass secrets into later reusable workflows by name across orgs (`Sublevel-Systems` vs `Ghostcoded-2025`).
- Copy skills unchanged. If a skill differs from `9169c92`, stop.
- One source of truth per concern: skills here; rules in the app; workflows later in `.github/workflows/` here, called from the app.

## Pointers

| Doc | When to read |
|---|---|
| `docs/install-contract.md` | Installing, pinning, upgrading, secrets, cross-org Actions |
| `docs/upstream.md` | Skill source commit and what was not copied |
| `docs/layers.md` | 14-week map and pstack (link-only) |
| `README.md` | Layout |
| `CHANGELOG.md` | `v0.0.0` contents |
