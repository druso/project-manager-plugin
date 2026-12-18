# Project manager plugin

Connects your AI assistant to the **project manager** ([pm.dru.so](https://pm.dru.so)): your ongoing work,
decisions and notes, kept across conversations. Your assistant looks there when you come back to something
ongoing, saves what's worth keeping (and says so in one line), and you read the same records on the web.

The plugin holds no code: it adds the service's address (`https://pm.dru.so/mcp`) and three short skills.
The service itself tells your assistant how to use it, so the plugin doesn't go out of date when the service
changes.

| Skill | When it's used |
|---|---|
| `get-started` | You want to start, set it up, or ask what it can do: it checks the connection, shows you around and agrees with you how to work. |
| `plan-my-day` | You start your day or ask what to work on, what's due or what you're waiting on: a few lines on what needs you today. |
| `wrap-up` | You finish a work session or switch topic: each task you worked on is brought up to date, so the next conversation picks up from there. |

You can call a skill by name (in Claude Code, `/project-manager:plan-my-day`) or just say what you want.

**Access is by invitation.** You sign in with a Google account, which must have been added by the service's
maintainer; otherwise the sign-in page says it isn't on the invitation list.

## Install

Replace `<owner>` with the GitHub account that hosts this repository. Each assistant signs in once, in the
browser; after that the plugin updates itself where the assistant allows it (turn that on as below).

### Claude: claude.ai, Claude Desktop, Cowork (personal plans)

1. Customize → **Plugins** → **Add** → **Add marketplace** → `<owner>/project-manager-plugin`.
2. Install **Project manager**, and turn on **Sync automatically** for the marketplace.
3. On the plugin's page, **Connect** the `pm` connector and sign in. If you had already added the project
   manager as a connector with the same address, it shows **Connected**: there is one set of tools, not two.

**Team and Enterprise plans:** a member can add the marketplace as above if the organisation's owner allows
member-added sources. Syncing a plugin for the whole organisation needs a private copy of this repository,
which is the owner's choice.

### Claude Code

```text
/plugin marketplace add <owner>/project-manager-plugin
/plugin install project-manager@project-manager-plugin
```

Then turn on auto-update for this marketplace (`/plugin` → Marketplaces), and sign in: `/mcp` → `pm` →
Authenticate. If you had already added the server with `claude mcp add` at the same address, Claude Code keeps
one set of tools.

### Codex

```bash
codex plugin marketplace add <owner>/project-manager-plugin
```

Then, in Codex, `/plugins` → the **Project manager** marketplace → install **project-manager**, and sign in
with `codex mcp login pm` (if Codex doesn't ask by itself).

### ChatGPT (web)

ChatGPT on the web doesn't install plugins from a repository. Add the server by its address instead:
chatgpt.com → Plugins → **+** → **Add custom MCP server** → name `Project manager`, URL
`https://pm.dru.so/mcp`, authentication OAuth → **Create as a plugin**, then sign in. In a chat, call it with
**@**. The skills aren't available there; the service's own instructions still are.

### Not yet tested

These assistants read the open plugin format this repository also ships ([Agent Plugins
1.1.0](https://agent-plugins.org/specification)). The steps come from their documentation and haven't been
tried on a real install yet: if you try one, please [report how it went](#report-a-problem).

- **ChatGPT desktop app:** Plugins → add this repository's marketplace (it reads
  `.agents/plugins/marketplace.json`, or the Claude one), install **project-manager**, sign in when asked.
- **VS Code + GitHub Copilot:** Command Palette → **Chat: Install Plugin from Source** →
  `https://github.com/<owner>/project-manager-plugin` → User. Start the `pm` server and allow the sign-in
  when asked.
- **Google Antigravity:** `agy plugin install https://github.com/<owner>/project-manager-plugin`, then sign in
  when the plugin shows "Sign in required" (Customizations → Installed).
- **Cursor (now Grok Build):** a team admin imports this repository as a team marketplace (Dashboard →
  Plugins → Add marketplace → Import from a repository), then members install it from Customize. Alone:
  clone it into `~/.cursor/plugins/local/project-manager` and reload. Then Connect the `pm` server.

## Privacy

This repository contains no code, no keys and no personal data: only the service's address and the skills'
text. What you save goes to the project manager, under your own account; its
[privacy policy](https://pm.dru.so/privacy) and [terms](https://pm.dru.so/terms) say what it keeps and why.
The skills ask before saving anything personal or sensitive, and your own instructions to your assistant
always win over them.

## Report a problem

Open an issue on this repository (`https://github.com/<owner>/project-manager-plugin/issues`): which
assistant and plan, what you did, what you expected and what happened (a screenshot of an error helps).
Leave out anything private from your records.

## License

[MIT](LICENSE).

For maintainers: [MAINTAINING.md](MAINTAINING.md).
