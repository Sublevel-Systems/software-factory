# Install contract

How an app repo consumes this factory. The factory is `Sublevel-Systems/software-factory`. Apps live in `Ghostcoded-2025`.

## Two ways to consume the factory

1. **Plugins** — skills, and (later) hooks. This is the week 1 path.
2. **Reusable GitHub Actions workflows** — later weeks. Not shipped yet.

Rules stay in the app repo (Cursor `.cursor/rules/`, and Claude Code `.claude/rules/` or `AGENTS.md` if the app uses them). The factory does not package or generate rules.

Do not mix a plugin pin and a fallback copy of the same skills for a tool that already loaded the plugin.

## No-secrets rule

The factory never holds secrets. Apps supply secrets through their own repo or org secrets. Workflows receive secrets only when called, and never by committing them here.

## Pin

Always pin. Do not follow `main`.

| Consumer | Pin |
|---|---|
| Cursor / Grok Build plugin | git ref (tag or commit SHA) on the plugin entry |
| Claude Code marketplace | `ref` (tag, branch, or SHA) on the `github` source |
| Fallback copies | the same tag or SHA recorded in `.software-factory-lock.json` |

Show the installed version:

- Cursor: the plugin version in the plugin UI (`0.0.0` for this release).
- Claude Code: `claude plugin list` and `claude plugin details software-factory`.
- Fallback: `cat .software-factory-lock.json`.

Until `v0.0.0` is tagged, pin the `week-1-scaffold` branch or a commit SHA for install tests only.

## Cursor / Grok Build (Agents Window)

Add a project-scope plugin entry in `.cursor/settings.json`. Keep any existing plugins (for example `supabase`).

A Cursor staff forum answer describes an entry with `gitUrl` and `gitRef`. That shape is **not** in the official plugins reference as of the week 1 read; if the editor UI offers a GitHub import, use that and still pin `gitRef` to the tag.

Example shape to try (adjust if the editor writes a different schema):

```json
{
  "plugins": {
    "supabase": { "enabled": true },
    "software-factory": {
      "enabled": true,
      "gitUrl": "https://github.com/Sublevel-Systems/software-factory",
      "gitRef": "v0.0.0"
    }
  }
}
```

The repo's marketplace file is `.cursor-plugin/marketplace.json` (marketplace name `sublevel-systems`, plugin name `software-factory`). Importing a GitHub repo as a marketplace needs that file.

Skills load from `skills/<name>/SKILL.md`. App rules stay in the app's `.cursor/rules/`.

Grok Build's terminal UI reads `./.grok/skills/` and enabled plugins' `skills/`. It does not read `.mdc` rules in `.cursor/rules`.

## Claude Code

In the app's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "sublevel-systems": {
      "source": {
        "source": "github",
        "repo": "Sublevel-Systems/software-factory",
        "ref": "v0.0.0"
      }
    }
  },
  "enabledPlugins": {
    "software-factory@sublevel-systems": true
  }
}
```

Committing that entry does not download the plugin. Each clone also runs:

```bash
claude plugin marketplace add Sublevel-Systems/software-factory
claude plugin install software-factory@sublevel-systems --scope project
```

Then check:

```bash
claude plugin list
claude plugin details software-factory
```

Plugin skills are invoked as `/software-factory:<skill>`.

Claude Code plugins do not package rules. Keep any Claude rules in the app (`.claude/rules/` or `AGENTS.md`). The factory does not generate or copy them.

Claude Code reads `AGENTS.md` when the repo has no `CLAUDE.md`, or through an `@AGENTS.md` import. The factory does not ship `AGENTS.md`; the app keeps its own.

## Fallback (`adapters/sync-skills`)

Use only when plugin install fails for a tool you use, including hosted cloud agents.

```bash
python adapters/sync-skills --dest /path/to/app --tool cursor
python adapters/sync-skills --dest /path/to/app --tool claude
python adapters/sync-skills --dest /path/to/app --tool grok
python adapters/sync-skills --dest /path/to/app --tool all
```

`--tool cursor` writes `.agents/skills/`. `--tool claude` writes `.claude/skills/`. `--tool grok` writes `.grok/skills/`. The script records the pin in the app's `.software-factory-lock.json`.

Committed copies of skills in the app repo are acceptable for this fallback. Hosted Claude Code cloud sessions do not add marketplaces from `.claude/settings.json`; they do load `.claude/skills/` and `.claude/rules/` already in the clone. Hosted Grok Build cloud agents load account/team plugins, not a repo marketplace. Expect cloud to need this fallback for skills. App rules in the clone still load without the factory.

## Upgrade and rollback

1. Read this `CHANGELOG.md`.
2. Change the pin (tag or SHA) in the app's settings and/or lock file.
3. Re-run plugin install, or re-run `adapters/sync-skills`.
4. Re-run the app's checks.
5. Rollback by restoring the previous pin and repeating the install.

## What the app keeps

The app, not the factory, owns:

- `AGENTS.md`, `GLOSSARY.md`, ADRs, specs, tickets
- All rules, including generic ones (`documentation`, `eslint-never-disable`, `no-backwards-compatibility`) and app-specific ones (SEO, product database grants)
- Lint/typecheck config and `.husky/pre-commit`
- Repo and org secrets

## Cross-org notes

The factory is in `Sublevel-Systems`. Apps are in `Ghostcoded-2025`.

- `secrets: inherit` works for reusable workflows in the same organization or enterprise. Across orgs, pass each secret by name. See [Reuse workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows).
- If an org or repo limits Actions to specific actions and reusable workflows, allowlist `Sublevel-Systems`. See [Disabling or limiting GitHub Actions for your organization](https://docs.github.com/en/organizations/managing-organization-settings/disabling-or-limiting-github-actions-for-your-organization).
- GitHub Apps are installed per org. Install the Cursor GitHub App on `Sublevel-Systems` too if a feature needs it.

Week 1 does not ship reusable workflows. These notes apply when later weeks add them.
