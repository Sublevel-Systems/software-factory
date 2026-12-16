# software-factory

Pinned agent skills and generic rules for app repos in `Ghostcoded-2025`, packaged so **Cursor / Grok Build** and **Claude Code** install from the same source.

This repo is the factory. App repos keep their own `AGENTS.md`, glossary, ADRs, specs, app-specific rules, lint config, and hooks. The factory never holds secrets.

## Layout

| Path | Role |
|---|---|
| `skills/<name>/` | Source of truth for skills (Agent Skills format) |
| `rules/src/` | Source of truth for rules |
| `rules/*.mdc` | Generated Cursor / Grok Build plugin rules |
| `adapters/claude/rules/` | Generated Claude Code rules |
| `.cursor-plugin/` | Cursor / Grok Build plugin and marketplace manifests |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |
| `adapters/sync-skills` | Fallback: copy pinned skills into an app repo |
| `docs/install-contract.md` | Install, pin, upgrade, no-secrets, cross-org notes |

Empty folders (`gates/`, `policy/`, `templates/`, `.github/workflows/`) are placeholders. Gates, workflows, lane policy, and safety hooks are later weeks.

## Install

Pin an app to a factory tag (start with `v0.0.0` once that tag exists). Full steps: [docs/install-contract.md](docs/install-contract.md).

- **Cursor / Grok Build (Agents Window):** project plugin entry in `.cursor/settings.json`.
- **Claude Code:** `extraKnownMarketplaces` plus `enabledPlugins` in `.claude/settings.json`, then `claude plugin install software-factory@sublevel-systems --scope project` on each clone.
- **Grok terminal UI:** enabled plugin skills, or `./.grok/skills/` via the fallback.
- **Cloud agents:** expect the fallback. Run `python adapters/sync-skills --dest <app-repo> --tool …`.

## Skills (19)

Course-used skills from [mattpocock/skills](https://github.com/mattpocock/skills) at `9169c92`, plus `domain-modeling` (called by `grill-with-docs` and `improve-codebase-architecture`). See [docs/upstream.md](docs/upstream.md) and [docs/layers.md](docs/layers.md).

pstack is referenced, never copied. Install pstack from its own marketplace.

## Rules (3)

`documentation`, `eslint-never-disable`, `no-backwards-compatibility`. Edit `rules/src/`, then `python scripts/build-adapters`. `python scripts/check-adapters` fails if generated files drift.

## License

MIT. Copyright (c) 2026 Sublevel Systems. Copied skills remain MIT Copyright (c) 2026 Matt Pocock; see [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
