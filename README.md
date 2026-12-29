<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <a href="https://www.pushengage.com/">
    <img src=".github/assets/pushengage-logo.svg" alt="PushEngage" width="280">
  </a>
</p>
<!-- markdownlint-enable MD033 MD041 -->

# PushEngage for AI agents

Lets an AI agent work with [PushEngage](https://www.pushengage.com/) in two ways:

- **Run your PushEngage account** through the hosted [PushEngage MCP server](https://www.pushengage.com/api/ai-agents#mcp-server): send and schedule push notifications, build segments and audience groups, read analytics, and manage site settings. You sign in through your browser; there is nothing to install.
- **Integrate and debug the PushEngage mobile SDK**, push notifications **and in-app messaging**, on **iOS, Android, Flutter, and React Native**, with six agent skills.

The Claude Code, Cursor, ChatGPT desktop and Codex plugins install both. Any other MCP client can connect to the server alone, and any agent that supports the open [Agent Skills (`SKILL.md`) standard](https://agentskills.io/specification) can install the skills alone.

## Requirements

- A [PushEngage](https://www.pushengage.com/) account.
- For the account tools: an AI client that connects to remote MCP servers over HTTP with OAuth.
- For the SDK skills: an agent that supports Agent Skills, and an app configured in the PushEngage dashboard.

## Install

### Claude Code / Cowork (plugin)

```text
/plugin marketplace add awesomemotive/pushengage-skills
/plugin install pushengage
```

On Claude Code 2.1.275 or later you can do it in one step:

```text
/plugin install pushengage --marketplace awesomemotive/pushengage-skills
```

To use the account tools, run `/mcp`, pick `pushengage` and choose **Authenticate**.

### Cursor (plugin)

1. Open **Customize** in the Cursor sidebar.
2. Search for **PushEngage**.
3. Select **Install** and choose project or user scope.

### ChatGPT desktop app (plugin)

1. Open **Plugins** and choose **Add a marketplace**.
2. Under **Source**, enter `awesomemotive/pushengage-skills`, then select **Add marketplace**.
3. Install **PushEngage** and sign in when asked.

### Codex CLI (plugin)

```bash
codex plugin marketplace add awesomemotive/pushengage-skills
codex plugin add pushengage@pushengage
```

To use the account tools, run `codex mcp login pushengage`.

### Other clients (MCP server only)

These connect the account tools without the skills. The server address is `https://mcp.pushengage.com/mcp`.

| Client | How |
|---|---|
| Claude (web and desktop) | **Settings**, **Connectors**, **Add custom connector**. Name it `PushEngage`, enter the address, select **Add**, then **Connect** |
| ChatGPT (web) | Open [Plugins](https://chatgpt.com/plugins), select **+**, then **Add custom MCP server**. Name it `PushEngage`, enter the address, configure authentication, accept the risk warning and select **Create as a plugin**. Then install it. Your account or workspace may not allow custom servers |
| Claude Code | `claude mcp add --transport http pushengage https://mcp.pushengage.com/mcp`, then run `/mcp`, pick `pushengage` and choose **Authenticate** |
| Cursor | Add `{ "mcpServers": { "pushengage": { "type": "http", "url": "https://mcp.pushengage.com/mcp" } } }` to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project) |
| VS Code (Copilot) | Add `{ "servers": { "pushengage": { "type": "http", "url": "https://mcp.pushengage.com/mcp" } } }` to `.vscode/mcp.json`, or run **MCP: Add Server** |
| Gemini CLI | Add `{ "mcpServers": { "pushengage": { "httpUrl": "https://mcp.pushengage.com/mcp" } } }` to `~/.gemini/settings.json` |
| Windsurf (now Devin Desktop) | Add `{ "mcpServers": { "pushengage": { "url": "https://mcp.pushengage.com/mcp" } } }` to `~/.config/devin/mcp_config.json` (`%AppData%\devin\mcp_config.json` on Windows) |
| OpenCode | Add `{ "mcp": { "pushengage": { "type": "remote", "url": "https://mcp.pushengage.com/mcp", "enabled": true } } }` to `opencode.json` |
| Anything else | Any client that connects to a remote MCP server over HTTP with OAuth, such as Warp or Devin: add the address as a remote (HTTP) server in its settings |

Step-by-step guides, with **Add to Cursor** and **Install in VS Code** buttons, are in the [PushEngage MCP server guide](https://www.pushengage.com/api/ai-agents#install).

### Other agents (skills only)

With the [skills CLI](https://skills.sh), for Cursor, Codex, Copilot, Windsurf and other SKILL.md-compatible agents:

```bash
npx skills add awesomemotive/pushengage-skills
```

Or copy the folders under `skills/` into your agent's skills directory. Each skill is a `SKILL.md` folder and activates on its own when it detects the project type.

## Sign in to your account

The account tools work only after you sign in and approve access in your browser. How you start depends on the client:

- **Claude Code:** run `/mcp`, pick `pushengage` and choose **Authenticate**.
- **Claude (web and desktop):** select **Connect** on the PushEngage connector.
- **Codex CLI:** run `codex mcp login pushengage`.
- **Other clients:** follow the client's sign-in prompt for the `pushengage` server.

Your password and API keys never reach the agent. You can see or disconnect connected agents at any time under **Connected Apps** in the PushEngage dashboard.

## Usage

Talk to your agent in plain language.

**Run your PushEngage account** (MCP server):

- "Send a push notification to subscribers in the 'Cart visitors' segment announcing free shipping this weekend, linking to https://example.com/shop."
- "How did my site do last week? Show notifications sent, views, clicks and CTR by day."
- "Create a segment called 'Pricing page visitors' for subscribers who visit any page under https://example.com/pricing, and keep it updated as they browse."
- "Which of my scheduled notifications go out tomorrow, and can you move the 9 AM one to 11 AM?"
- "Schedule an A/B test for 8 PM tonight with two titles, 'Flash sale: 30% off' and 'Tonight only: 30% off everything', linking to https://example.com/sale. Send each title to 20% of subscribers, then send the winner to everyone else after an hour."

**Integrate and debug the mobile SDK** (skills):

- "Help me integrate PushEngage into this app." Runs the full integration flow.
- "PushEngage notifications aren't arriving on my iPhone." Runs the diagnostic flow.
- "Audit my PushEngage setup." Runs the static audit.
- "Add PushEngage in-app messages to this app" or "My in-app message never shows." Walks through in-app messaging setup or its troubleshooting checklist (SDK iOS 1.1.0+, Android 1.0.0+, Flutter 1.1.0+, React Native 1.1.0+).

The skills detect your platform and hand off to the matching integration or debug skill.

## What's inside

The `pushengage` plugin contains six skills:

| Skill | Purpose |
|---|---|
| `pushengage` | Entry skill. Detects the platform and routes to the right platform skill; holds the cross-platform concepts, best practices and in-app messaging behavior. |
| `pushengage-ios` | iOS integration and debugging. |
| `pushengage-android` | Android integration and debugging. |
| `pushengage-flutter` | Flutter integration and debugging. |
| `pushengage-react-native` | React Native integration and debugging. |
| `pushengage-debug` | Shared diagnostic skill for broken integrations. |

## License

[MIT](LICENSE) © 2026 PushEngage

## Feedback

Questions or feedback? [Open an issue](https://github.com/awesomemotive/pushengage-skills/issues) or reach the PushEngage team via [pushengage.com](https://www.pushengage.com/).
