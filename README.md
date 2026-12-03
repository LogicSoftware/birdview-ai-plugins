# Birdview AI Plugins

Connect AI assistants to [Birdview PSA](https://birdviewpsa.com) through the Birdview MCP server.
One plugin, [`plugins/birdview`](plugins/birdview), serves several AI tools. Each tool reads its own
manifest, and they share the connector URL and the skill:

| Tool | Manifest | MCP config | Marketplace | Status |
|------|----------|------------|-------------|--------|
| Claude | `.claude-plugin/plugin.json` | `.mcp.json` | `.claude-plugin/marketplace.json` | Available |
| ChatGPT / Codex | `plugin.json` | `mcp.json` | `.agents/plugins/marketplace.json` | Testing |
| GitHub / Microsoft Copilot | | | | Planned |

Edit the skill in `plugins/birdview/skills/` once; every tool picks it up.

## MCP server

```
https://mcp.go.easyprojects.net/services/mcp
```

One URL for every Birdview account. When you connect, Birdview asks for your account name (the
subdomain you use to open Birdview, e.g. `acme`) and you sign in with your own Birdview account
through OAuth. The assistant can only see and change what that user is allowed to in Birdview. The plugin
itself contains no credentials.

## Claude (claude.ai and Cowork)

1. **Install from the directory.** Open [Birdview PSA in the Claude directory](https://claude.ai/directory/birdview-psa)
   (or **Customize > Connectors > Browse** and search for **Birdview PSA**) and install it. The plugin with the Birdview skill is in the same listing.
2. **Connect Birdview.** Select **Connect**, enter your account name and sign in.

To install the plugin from this repository instead (for example before a new version reaches the
directory), open **Customize > Plugins > Add > Add marketplace** and enter
`LogicSoftware/birdview-ai-plugins`.

The plugin bundles the Birdview connector and a skill that tells Claude how to use it: paging,
confirming changes, dry-running bulk edits and reporting unsupported operations.

## ChatGPT and Codex

Adding this repository as a marketplace works in Codex and the ChatGPT desktop app:

```bash
codex plugin marketplace add LogicSoftware/birdview-ai-plugins
codex plugin add birdview@birdview-psa
```

Then sign in to the Birdview connector when the plugin asks (or run `codex mcp login birdview`).
ChatGPT on the web can't add a GitHub marketplace: there the plugin comes from the ChatGPT plugin
directory, after OpenAI reviews it, or from a workspace admin who shares it with the workspace.

## What the connector can do

Read and search projects, tasks, time logs, users, teams, customers, portfolios, PTO, custom fields,
expenses and payments. Create and update tasks, projects, time logs, customers and custom fields,
including bulk task updates with dry-run and confirmation.
