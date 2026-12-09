# Hibira for Claude Code

The Hibira plugin for Claude Code: the [Hibira MCP server](https://hibira.io/mcp-server), the Hibira Live Chat and Gaya MCP servers, and skills that teach Claude to wire Hibira realtime channels, push notifications, AI streaming, human approvals, in-app chat (Chat API), virtual waiting rooms and the Live Chat widget into your app.

## Install

```
/plugin install hibira --marketplace hibira-io/agent-plugin
```

All three MCP servers sign in with OAuth. There is no API key to paste: run `/mcp`, pick a server and sign in. On the Hibira consent page you choose read only or read and write, and which apps Claude may use. You can revoke access at any time in the Hibira portal.

## What's inside

| Part | What it does |
|---|---|
| `hibira` MCP server (`https://hibira.io/mcp`) | List and create apps, read usage, send test events, watch the debug console, run waiting rooms, send push notifications, request approvals |
| `hibira-live-chat` MCP server (`https://api.hibira.io/live-chat/mcp`) | Set up the Live Chat widget, knowledge base and single sign-on |
| `gaya` MCP server (`https://gaya.hibira.io/mcp`) | Ask a group of AI personas for a second opinion |
| Skills | Step-by-step guides for each Hibira product, used by Claude when the task matches |

## Links

- Guides: https://hibira.io/guides/agent-plugin
- Privacy policy: https://hibira.io/legal/privacy
- Support: support@hibira.io
- Source: https://github.com/hibira-io/agent-plugin (this branch is built from `main` by `.github/workflows/claude-directory.yml`)

License: MIT.
