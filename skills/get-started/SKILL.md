---
name: get-started
description: Use when the user wants to start with the project manager or set it up, asks what it can do or how it works ("show me around", "how do I use this?"), or has just connected or installed it. Checks the connection, then shows them around and agrees with them how to work, ending with a short rules block their assistant keeps.
---

# Get started with the project manager

The project manager keeps the user's ongoing work, decisions and notes across conversations. The service
explains itself: follow what it says rather than this file where they differ.

1. **Check that its tools are there** (`guide`, `get_dashboard`, `get_task`…; your client may show them
   with a prefix). If they aren't, the service isn't connected or signed in: tell the user how, for their
   assistant, then stop.
   - Claude Code: run `/mcp`, choose `pm` (or the name they gave it), then Authenticate.
   - claude.ai, Claude Desktop, Cowork: Customize → Plugins (or Settings → Connectors), find the project
     manager and press Connect.
   - Codex: run `codex mcp login pm` in a terminal.
   - Any other assistant: add the server at `https://pm.dru.so/mcp` in its MCP settings, then sign in when
     asked.

   Signing in uses a Google account, and the account must have been invited; if the sign-in page says it
   isn't on the invitation list, the user asks whoever invited them.
2. **Call `guide` with the topic `onboarding`** and follow it: it judges who you are talking to, offers a
   short demo, and sets up their first project and dashboard.
3. **End by offering the local rules block** that topic describes (a short `## Project manager` block in
   their assistant's instructions): write it where you can, or give it to paste, step by step. If they
   already have one, update it; never add a second.

Keep each message short, one idea at a time. If the user's own instructions keep their work somewhere else
(notes files, another tool), ask which place they want to use before writing anything.
