# Maintaining the plugin

## What is where

| File | Read by | What it holds |
|---|---|---|
| `.claude-plugin/plugin.json` | Claude (claude.ai, Desktop, Cowork, Claude Code) | The plugin's manifest |
| `.claude-plugin/marketplace.json` | Claude; the ChatGPT desktop app (as a "legacy-compatible" marketplace) | A marketplace of one plugin, at the repository root (`"source": "./"`) |
| `.mcp.json` | Claude | The server `pm`, `"type": "http"` |
| `plugin.json` | Agent Plugins 1.1.0 clients (Codex, ChatGPT desktop, VS Code + Copilot, Antigravity, Cursor / Grok Build, Kiro) | The portable manifest |
| `mcp.json` | Agent Plugins 1.1.0 clients | The server `pm`, `"type": "streamable-http"` |
| `.agents/plugins/marketplace.json` | Codex and the ChatGPT desktop app | A marketplace of one plugin, at the repository root (`"path": "./"`) |
| `skills/<name>/SKILL.md` | Both formats | The three skills ([Agent Skills](https://agentskills.io/specification) format) |

## Rules

- **The server's address is exactly `https://pm.dru.so/mcp`** in `.mcp.json` and `mcp.json`: no trailing
  slash, no query. Claude merges the plugin's server with a connector or a `claude mcp add` server only when
  the address is the same, so a different spelling gives the user two sets of tools.
- **Names stay short** (plugin `project-manager`, server `pm`): Claude Code names tools
  `mcp__plugin_<plugin>_<server>__<tool>`, cut at 128 characters.
- **Raise the version on every change**, the same in `.claude-plugin/plugin.json` and `plugin.json`: users on
  a pinned version get an update only when it changes.
- **Skills stay short.** The details come from the service (its instructions, `guide`, the dashboard), so a
  change in the service needs no change here. A skill's `name` is at most 64 characters (lowercase, digits,
  hyphens, equal to its folder's name); its `description` at most 1,024 characters and says **when** to use
  it, in the user's words. The skills follow the rules the service sends first in its instructions (look
  first when the user comes back to something; save decisions, dates, awaited people and results, then say
  so in one line; ask first if personal or sensitive; not for quick questions; the user's own instructions
  win): if those rules change, check the descriptions.
- **No hooks and no `CLAUDE.md`.** Hooks don't run in chat apps and break on some systems; a `CLAUDE.md` in a
  plugin isn't loaded. What an assistant should always know comes from the service's instructions.
- **Nothing personal, no keys** in any file: the author is a role, the server signs users in by itself.

## Checking a change

```bash
claude plugin validate .                     # Claude's manifest, marketplace, .mcp.json and skills
uvx check-jsonschema --schemafile https://agent-plugins.org/schemas/1.1.0/plugin.schema.json plugin.json
uvx check-jsonschema --schemafile https://agent-plugins.org/schemas/1.1.0/mcp.schema.json mcp.json
```

Then install it on at least one assistant of each format and run each skill once.

## Sources (checked 2026-12-18)

Vendors change these often: check again before relying on a field or a step.

- Claude plugins: the plugin manifest reference (`code.claude.com/docs/en/plugins-reference`), creating and
  hosting a marketplace (`code.claude.com/docs/en/plugin-marketplaces`), the marketplace reference
  (`code.claude.com/docs/en/plugins/marketplace-reference`).
- Agent Plugins 1.1.0: the specification (`agent-plugins.org/specification`) and its schemas
  (`agent-plugins.org/schemas/1.1.0/plugin.schema.json`, `mcp.schema.json`).
- Agent Skills: the specification (`agentskills.io/specification`).
- Codex and the ChatGPT desktop app: building plugins, marketplace metadata (`developers.openai.com/codex/plugins/build`),
  using plugins (`developers.openai.com/codex/plugins`), MCP sign-in (`developers.openai.com/codex/mcp`).
- VS Code + Copilot: agent plugins (`code.visualstudio.com/docs/agent-customization/agent-plugins`).
- Google Antigravity: the marketplace and `agy plugin install` (`antigravity.google/docs/marketplace`).
- Cursor / Grok Build: plugins and team marketplaces (`cursor.com/docs/plugins`).
