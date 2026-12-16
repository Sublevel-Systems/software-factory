# Adapters

One source of truth: `skills/`.

| Output | Tool | Command |
|---|---|---|
| app `.agents/skills/`, `.claude/skills/`, `.grok/skills/` | Fallback only | `python adapters/sync-skills --dest <app> --tool …` |

Use the fallback when a tool cannot load the plugin (hosted cloud agents, or a failed project install).

This factory does not ship rules. App repos keep `.cursor/rules/` (and Claude Code `.claude/rules/` if they use them).

See [docs/install-contract.md](../docs/install-contract.md).
