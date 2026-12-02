# Socialyfy for AI apps

Post to your social accounts from the AI app you already use. Ask in plain
words, and Socialyfy connects your accounts, drafts and publishes or schedules
posts, shows how they did, answers comments and runs comment automations, on
**Instagram, Facebook, Threads, X and LinkedIn**.

Every app talks to one hosted MCP server:

```
https://console.socialyfy.com/mcp
```

Nothing runs on your machine, and this repository holds no code: just the
plugin files for each app, one skill and a few commands.

## Before you start

1. Create a free account at [console.socialyfy.com](https://console.socialyfy.com).
2. Claude Code, Cursor, Codex, Gemini CLI, claude.ai and ChatGPT sign you in
   through the browser the first time you use Socialyfy: nothing to set up.
   Apps that cannot sign in take an **API key** in a header instead: create one
   under **API keys** in the Console (examples below). Never put a key in a
   file you share.

## Install

### Claude Code (plugin: server + skill + commands)

```text
/plugin marketplace add Fealty-Technologies-Pvt-Ltd/Socialyfy-Plugin
/plugin install socialyfy@socialyfy
```

Then try `/socialyfy:onboard`.

### Claude (claude.ai, Desktop) and ChatGPT

Add a **custom connector** with the address `https://console.socialyfy.com/mcp`,
then sign in with your Socialyfy account when asked.

### Cursor

Install **Socialyfy** from the Cursor Marketplace, or add it under
Settings → MCP:

```json
{ "mcpServers": { "socialyfy": { "url": "https://console.socialyfy.com/mcp",
  "headers": { "Authorization": "Bearer ${env:SOCIALYFY_API_KEY}" } } } }
```

### Codex

Plugin (server + skill), from this repository's marketplace (`.agents/plugins/marketplace.json`):

```bash
codex plugin marketplace add Fealty-Technologies-Pvt-Ltd/Socialyfy-Plugin
```

Or the server alone:

```bash
codex mcp add socialyfy --url https://console.socialyfy.com/mcp
```

### Gemini CLI (extension: server + skill)

```bash
gemini extensions install https://github.com/Fealty-Technologies-Pvt-Ltd/Socialyfy-Plugin
```

### VS Code (GitHub Copilot)

`.vscode/mcp.json`:

```json
{
  "inputs": [{ "id": "socialyfy-key", "type": "promptString", "description": "Socialyfy API key", "password": true }],
  "servers": { "socialyfy": { "type": "http", "url": "https://console.socialyfy.com/mcp",
    "headers": { "Authorization": "Bearer ${input:socialyfy-key}" } } }
}
```

### Hermes Agent

`~/.hermes/config.yaml` (put `SOCIALYFY_API_KEY=sfk_…` in `~/.hermes/.env`),
then `/reload mcp`:

```yaml
mcp_servers:
  socialyfy:
    url: "https://console.socialyfy.com/mcp"
    headers:
      Authorization: "Bearer ${SOCIALYFY_API_KEY}"
```

### OpenClaw

Add the server to your OpenClaw config, and optionally copy
`skills/socialyfy/` into your skills folder:

```json5
{ mcp: { servers: { socialyfy: {
  url: "https://console.socialyfy.com/mcp",
  transport: "streamable-http",
  headers: { Authorization: "Bearer ${SOCIALYFY_API_KEY}" },
} } } }
```

Check it with `openclaw mcp doctor socialyfy --probe`.

### Any other MCP app (Kimi, Manus, Windsurf, Zed, …)

Most apps take a remote MCP server as an address and a header:

- **Address:** `https://console.socialyfy.com/mcp` (Streamable HTTP)
- **Header:** `Authorization: Bearer <your API key>`

## What you can ask

- "Connect my Instagram." The AI gives you a one-tap link to log in.
- "Write a post about our weekend sale and schedule it for Friday 10am."
- "How did last week's posts do?" (or `/socialyfy:recap`)
- "Reply to new comments that ask for the price, after I approve the text."
- Partners: "Set up a workspace for my client Acme and give me their connect link."

Commands (Claude Code, Cursor): `/socialyfy:onboard`, `setup`, `connect`,
`post`, `status`, `recap`, `partner`. Apps that support MCP prompts get the same
flows straight from the server.

## Good to know

- **Posts go live immediately.** There is no approval queue behind the AI. The
  skill tells it to show you the exact post and wait for your yes, and apps
  ask before running a tool that publishes or deletes.
- **Publishing uses Console credits** (1 credit = US$0.01). See your balance
  with "how many credits do I have?"
- To cut an app off, revoke its key under Console → API keys.

## Files

| File | Used by |
|---|---|
| `.claude-plugin/`, `.mcp.json` | Claude Code |
| `.cursor-plugin/plugin.json`, `mcp.json` | Cursor |
| `plugin.json`, `mcp.json` | Codex and other [Agent Plugins](https://agent-plugins.org) apps |
| `gemini-extension.json` | Gemini CLI |
| `server.json` | the [MCP Registry](https://registry.modelcontextprotocol.io) listing |
| `skills/socialyfy/SKILL.md` | every app that loads skills (also OpenClaw / ClawHub) |
| `commands/` | Claude Code and Cursor |
| `SECURITY.md` | how to report a vulnerability |

## Support, privacy and terms

- Docs: [console.socialyfy.com/docs](https://console.socialyfy.com/docs/)
- Privacy: [console.socialyfy.com/privacy](https://console.socialyfy.com/privacy)
- Terms: [console.socialyfy.com/terms](https://console.socialyfy.com/terms)
- Security issues: please report them privately (see [SECURITY.md](SECURITY.md)), not in a public issue.

## License

MIT. See [LICENSE](LICENSE).
