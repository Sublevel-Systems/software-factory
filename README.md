# software-factory

Pinned agent **skills** (and, later, reusable **workflows**) for app repos in `Ghostcoded-2025`, packaged so **Cursor / Grok Build** and **Claude Code** install from the same source.

This repo is the factory. App repos keep their own `AGENTS.md`, glossary, ADRs, specs, **rules**, lint config, and hooks. The factory never holds secrets.

Agents continuing this work: read [docs/change-week-1.md](docs/change-week-1.md) before Plan B or any move of skills, rules, or workflows.

## Layout

| Path | Role |
|---|---|
| `skills/<name>/` | Source of truth for skills (Agent Skills format) |
| `.cursor-plugin/` | Cursor / Grok Build plugin and marketplace manifests |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |
| `adapters/sync-skills` | Fallback: copy pinned skills into an app repo |
| `docs/install-contract.md` | Install, pin, upgrade, no-secrets, cross-org notes |

Empty folders (`gates/`, `policy/`, `templates/`, `.github/workflows/`) are placeholders. Gates, reusable workflows, lane policy, and safety hooks are later weeks. App rules stay in the app (for example `Ghostcoded-2025/base-template`).

## Install

Pin an app to a factory tag (start with `v0.0.0` once that tag exists). Full steps: [docs/install-contract.md](docs/install-contract.md).

- **Cursor / Grok Build (Agents Window):** project plugin entry in `.cursor/settings.json`.
- **Claude Code:** `extraKnownMarketplaces` plus `enabledPlugins` in `.claude/settings.json`, then `claude plugin install software-factory@sublevel-systems --scope project` on each clone.
- **Grok terminal UI:** enabled plugin skills, or `./.grok/skills/` via the fallback.
- **Cloud agents:** expect the fallback. Run `python adapters/sync-skills --dest <app-repo> --tool …`.

## Skills (19)

Course-used skills from [mattpocock/skills](https://github.com/mattpocock/skills) at `9169c92`, plus `domain-modeling` (called by `grill-with-docs` and `improve-codebase-architecture`). See [docs/upstream.md](docs/upstream.md) and [docs/layers.md](docs/layers.md).

pstack is referenced, never copied. Install pstack from its own marketplace.

## Rules

Not shipped here. Keep Cursor `.mdc` rules (and any Claude Code `.claude/rules/`) in the app repo.

## License

MIT. Copyright (c) 2026 Sublevel Systems. Copied skills remain MIT Copyright (c) 2026 Matt Pocock; see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
