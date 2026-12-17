# Cyrus for Claude

Get help setting up Cyrus, connect GitHub, Linear, and Slack, and pick up where you left off. Ask Claude to check your setup progress or help finish a specific connection. Workspace automation settings require an authorized administrator.

## Connection and data

The plugin connects to the Cyrus MCP server at https://app.atcyrus.com/mcp over HTTPS. Cyrus uses OAuth to authorize the connection. Claude sends the tool arguments needed for the task, which can include setup goals, checklist changes, and selected integration or automation settings. Cyrus returns the relevant setup status and links. Integration sign-in and approvals are completed on the pages Cyrus returns.

See the [Cyrus privacy policy](https://www.atcyrus.com/legal/privacy) and [support](https://www.atcyrus.com/support).

On supported Claude Code sessions, the `cyrus-events` skill helps you follow updates through the native [MCP Events interface](https://code.claude.com/docs/en/mcp#mcp-events).
