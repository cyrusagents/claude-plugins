# Cyrus plugins for Claude

The official [Cyrus](https://www.atcyrus.com) plugin marketplace for Claude (claude.ai, Claude Desktop, Cowork and Claude Code).

## What's included

The **cyrus** plugin contains:

- **Cyrus connector**: the remote MCP server at `https://app.atcyrus.com/mcp`, authorized with your Cyrus account through OAuth. No API keys or tokens go in this repository or your config.
- **`cyrus-onboarding` skill**: guides you through setting up Cyrus for your workspace. It connects GitHub, Linear and Slack, chooses repositories, and configures automations like instant security patching and PR follow-through, one step at a time.

## Install on claude.ai

1. Open [claude.ai/plugins](https://claude.ai/plugins).
2. Click **Add** → **Add marketplace** → **Add from a repository**.
3. Paste `https://github.com/cyrusagents/claude-plugins`.
4. Find the **Cyrus** plugin and click **Add**.
5. Open the plugin's **Connectors** tab and connect Cyrus. You'll sign in to Cyrus and approve access. Workspace admins can grant **Set up Cyrus**, which lets the onboarding skill configure integrations and automations for you.

Then ask Claude something like: *"Help me set up Cyrus so it can patch security vulnerabilities automatically."*

## Install in Claude Code

```bash
claude plugin marketplace add cyrusagents/claude-plugins
claude plugin install cyrus@cyrus
```

Run `/mcp` and authenticate the `cyrus` server when prompted.

## Other agents

The onboarding skill is also served over MCP (the skills extension, at `skill://cyrus-onboarding/SKILL.md`). Any MCP client that supports skills over MCP picks it up after you connect `https://app.atcyrus.com/mcp`.

## Support

[atcyrus.com/support](https://www.atcyrus.com/support)

On supported Claude Code sessions, the `cyrus-events` skill helps you follow updates through the native [MCP Events interface](https://code.claude.com/docs/en/mcp#mcp-events).
