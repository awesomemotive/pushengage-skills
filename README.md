<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <a href="https://www.pushengage.com/">
    <img src=".github/assets/pushengage-logo.svg" alt="PushEngage" width="280">
  </a>
</p>
<!-- markdownlint-enable MD033 MD041 -->

# PushEngage Agent Skills

Lets an AI agent work with [PushEngage](https://www.pushengage.com/) in two ways:

- **Run your PushEngage account** through the hosted [PushEngage MCP server](https://www.pushengage.com/api/ai-agents#mcp-server): send and schedule push notifications, build segments and audience groups, read analytics, and manage site settings. You sign in through your browser; there is nothing to install.
- **Integrate and debug the PushEngage mobile SDK**, push notifications **and in-app messaging**, on **iOS, Android, Flutter, and React Native**.

Things you can ask once it is installed:

- "Send a push notification to all subscribers about tonight's flash sale, with a link to /sale."
- "Create a segment of subscribers who visited /pricing in the last 30 days."
- "How did last week's notifications perform? Compare clicks and CTR with the week before."
- "Add PushEngage push notifications to my Flutter app."

The six skills follow the open [Agent Skills (`SKILL.md`) standard](https://agentskills.io/specification), so they work with **any agent that supports it**: Claude Code, Cowork, Cursor, and other SKILL.md-compatible agents. The repository also installs as a Claude Code plugin and a Cursor plugin, which add the MCP server as well.

## Requirements

- A [PushEngage](https://www.pushengage.com/) account with an app configured in the dashboard.
- An AI coding agent that supports Agent Skills (Claude Code recommended).

## Install

### Claude Code / Cowork (plugin)

```text
/plugin marketplace add awesomemotive/pushengage-skills
/plugin install pushengage
```

Installing the plugin also configures the official [PushEngage MCP server](https://www.pushengage.com/api/ai-agents#mcp-server), hosted at `https://mcp.pushengage.com/mcp` (nothing to install), which lets the agent operate your PushEngage account — send and schedule notifications, build segments, read analytics, manage site settings. On first use your browser opens the PushEngage sign-in and consent page; until you approve it the account tools simply stay idle. You can disconnect the agent at any time under **Connected apps** in the PushEngage dashboard.

### Cursor (plugin)

The PushEngage plugin installs the six skills and the [PushEngage MCP server](https://www.pushengage.com/api/ai-agents#mcp-server):

1. Open **Customize** in the Cursor sidebar.
2. Search for **PushEngage**.
3. Select **Install** and choose project or user scope.

The first time the agent uses an account tool, your browser opens the PushEngage sign-in and consent page.

**MCP server only.** To add just the account tools, without the skills, add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "pushengage": {
      "type": "http",
      "url": "https://mcp.pushengage.com/mcp"
    }
  }
}
```

If that file already has a `pushengage` entry that runs `npx @pushengage/mcp`, replace it: that package is deprecated.

**From a local copy.** To try an unreleased branch, clone it into Cursor's local plugins folder, then run **Developer: Reload Window**:

```bash
git clone -b <branch> https://github.com/awesomemotive/pushengage-skills ~/.cursor/plugins/local/pushengage
```

Remove that folder once you install the plugin from **Customize**, so Cursor does not load it twice.

### Other agents via the skills CLI ([skills.sh](https://skills.sh))

Works with Codex, Copilot, Windsurf, and other SKILL.md-compatible agents (this installs the skills only, not the MCP server):

```bash
npx skills add awesomemotive/pushengage-skills
```

### Manual install

The skills live under `skills/`. Copy the skill folders into your agent's skills directory, or point your agent at this repository. Each skill is a `SKILL.md` directory and activates automatically based on the project type it detects.

## Usage

After installing, just talk to Claude:

- "Help me integrate PushEngage into this app." — runs the full integration flow.
- "PushEngage notifications aren't arriving on my iPhone." — runs the diagnostic flow.
- "Audit my PushEngage setup." — runs the static audit.
- "Add PushEngage in-app messages to this app" / "My in-app message never shows." — walks the in-app messaging setup or its troubleshooting checklist (SDK iOS 1.1.0+, Android 1.0.0+, Flutter 1.1.0+, React Native 1.1.0+).

The plugin detects your platform automatically and hands off to the matching integration/debug skill.

With the MCP server connected, you can also operate your account: "Send a notification titled 'Sale ends tonight' to my US segment", "How did last week's campaign perform?"

## What's inside

This marketplace ships one plugin, `pushengage`, containing six skills:

| Skill | Purpose |
|---|---|
| `pushengage` | Entry skill — detects platform and routes to the right spoke; holds the cross-platform concepts, best practices, and in-app messaging semantics. |
| `pushengage-ios` | iOS integration and debugging. |
| `pushengage-android` | Android integration and debugging. |
| `pushengage-flutter` | Flutter integration and debugging. |
| `pushengage-react-native` | React Native integration and debugging. |
| `pushengage-debug` | Shared diagnostic skill for broken integrations. |

## License

[MIT](LICENSE) © 2026 PushEngage

## Feedback

Questions or feedback? [Open an issue](https://github.com/awesomemotive/pushengage-skills/issues) or reach the PushEngage team via [pushengage.com](https://www.pushengage.com/).
