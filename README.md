<p align="center">
  <a href="https://reveata.com"><img src="https://reveata.com/icon.svg" alt="Reveata" width="72" height="72"></a>
</p>

<h1 align="center">Reveata MCP server</h1>

<p align="center">
  Ask Claude, ChatGPT, Cursor or any MCP client about your website's traffic, revenue, goals and funnels.
</p>

<p align="center">
  <a href="https://reveata.com">Website</a> ·
  <a href="https://reveata.com/mcp">MCP page</a> ·
  <a href="https://reveata.com/docs/mcp-server">Docs</a> ·
  <a href="TOOLS.md">All tools</a>
</p>

---

[Reveata](https://reveata.com) is revenue-first web analytics. It connects your website traffic to your payments (Stripe, Polar or Dodo Payments) and shows which channels, pages and campaigns bring paying customers.

This is a **remote MCP server**. There's nothing to install or run. Add the URL to your AI assistant and sign in with your Reveata account in the browser.

```
https://reveata.com/api/mcp
```

- **Transport:** Streamable HTTP
- **Sign-in:** OAuth 2.1 with PKCE and dynamic client registration. There's no API key, and no config file contains a secret.
- **Safe by default:** read tools never change anything. Write tools appear only if you grant write permissions, and they ask you to confirm before changing anything.
- **Listed in the official MCP Registry** as `com.reveata/reveata`.

## Ask things like

- "Which channels brought paying customers last month, and how much revenue each?"
- "Why did signups drop this week? Compare to last week by source."
- "Which landing pages convert best for visitors from Google?"
- "Show me the journey of the last customer who paid."
- "How many AI crawlers visited my site this month?"

## Connect

You need a [Reveata account](https://reveata.com/pricing) (7-day free trial). On first use, your assistant opens a browser window where you approve access.

### Claude (claude.ai and the desktop app)

1. Open **Settings → Connectors → Add custom connector**.
2. Name: `Reveata`. URL: `https://reveata.com/api/mcp`.
3. Click **Connect** and approve access in the browser.

### Claude Code

```bash
claude mcp add --transport http reveata https://reveata.com/api/mcp
```

### ChatGPT

In **Settings → Apps & Connectors**, turn on developer mode, then create a connector with the URL `https://reveata.com/api/mcp` and sign in.

### Cursor

[**Add Reveata to Cursor**](cursor://anysphere.cursor-deeplink/mcp/install?name=reveata&config=eyJ1cmwiOiJodHRwczovL3JldmVhdGEuY29tL2FwaS9tY3AifQ%3D%3D), or add [`clients/cursor/mcp.json`](clients/cursor/mcp.json) to `~/.cursor/mcp.json`.

### VS Code (GitHub Copilot)

```bash
code --add-mcp '{"name":"reveata","type":"http","url":"https://reveata.com/api/mcp"}'
```

Or use [`clients/vscode/mcp.json`](clients/vscode/mcp.json) in `.vscode/mcp.json`.

### Gemini CLI

```bash
gemini extensions install https://github.com/reveata-software/reveata-mcp
```

Or add only the server: `gemini mcp add --transport http reveata https://reveata.com/api/mcp`.

### Windsurf and Zed

Copy [`clients/windsurf/mcp_config.json`](clients/windsurf/mcp_config.json) or [`clients/zed/settings.json`](clients/zed/settings.json) into your config.

## Tools

The server shows each connection only the tools its permissions allow. Read tools are marked `readOnlyHint`, and destructive ones (delete, reset, revoke) are marked `destructiveHint`. No tool reaches outside Reveata. See the full list in [TOOLS.md](TOOLS.md).

| Group | Examples |
| --- | --- |
| Analytics | overview, timeseries, realtime, pages, referrers, channels (including AI assistants), campaigns, countries, devices |
| Revenue | revenue by channel, payments |
| Visitors | search visitors, full visitor journey |
| Goals and funnels | goal reports, funnel conversion, step timings |
| Segments, notes and alerts | saved segments, annotations, traffic and revenue alerts |
| Bots | AI crawler visits (GPTBot, ClaudeBot and others) |

## Privacy and security

- Your data stays in your Reveata account. The server only answers your assistant's requests over HTTPS.
- Each connection only gets the permissions you approve at sign-in, and you can disconnect it from your assistant at any time.
- [Privacy policy](https://reveata.com/legal/privacy) · [Terms](https://reveata.com/legal/terms)

## Support

Email [support@reveata.com](mailto:support@reveata.com), or open an issue in this repository.

## License

The setup files and docs in this repository are MIT licensed. The Reveata service itself is governed by its [Terms](https://reveata.com/legal/terms).
