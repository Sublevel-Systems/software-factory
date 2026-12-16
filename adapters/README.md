# Adapters

One source of truth: `skills/` and `rules/src/`.

| Output | Tool | Command |
|---|---|---|
| `rules/*.mdc` | Cursor / Grok Build plugin | `python scripts/build-adapters` |
| `adapters/claude/rules/*.md` | Claude Code project rules | same command |
| app `.agents/skills/`, `.claude/skills/`, `.grok/skills/` | Fallback only | `python adapters/sync-skills --dest <app> --tool …` |

`python scripts/check-adapters` rebuilds into a temp directory and fails if committed output differs. CI for that check is week 5.

Claude Code plugins do not package rules. Copy or symlink `adapters/claude/rules/*.md` into the app's `.claude/rules/`.

Grok's terminal UI does not read `.mdc` plugin rules. Skills still load from an enabled plugin or from `.grok/skills/` after the fallback.

See [docs/install-contract.md](../docs/install-contract.md).
