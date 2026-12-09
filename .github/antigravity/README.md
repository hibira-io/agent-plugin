# Hibira for Antigravity

The Hibira plugin for Google Antigravity (the IDE, the desktop app and Antigravity CLI): the [Hibira MCP server](https://hibira.io/mcp-server), the Hibira Live Chat and Gaya MCP servers, and skills that teach the agent to wire Hibira realtime channels, push notifications, AI streaming, human approvals, in-app chat (Chat API), virtual waiting rooms and the Live Chat widget into your app.

## Install

```sh
agy plugin install https://github.com/hibira-io/agent-plugin/tree/antigravity
```

All three MCP servers sign in with OAuth. There is no API key to paste: type `/mcp`, pick `hibira` (marked **Auth Needed**), choose **Authenticate** and approve on the Hibira page that opens. There you choose read only or read and write. You can revoke access at any time on the API tokens page of your Hibira account.

## What's inside

| Part | What it does |
|---|---|
| `hibira` MCP server (`https://hibira.io/mcp`) | List and create apps, read usage, send test events, watch the debug console, run waiting rooms, send push notifications, request approvals |
| `hibira-live-chat` MCP server (`https://api.hibira.io/live-chat/mcp`) | Set up Live Chat single sign-on and check its tokens |
| `gaya` MCP server (`https://gaya.hibira.io/mcp`) | Ask a group of AI personas for a second opinion |
| `rules/hibira.md` | When to use which tool, and how to keep app secrets out of code |
| Skills | Step-by-step guides for each Hibira product, used when the task matches |

## Links

- Guide: https://hibira.io/mcp-connectors#gemini
- Privacy policy: https://hibira.io/legal/privacy
- Support: support@hibira.io
- Source: https://github.com/hibira-io/agent-plugin (this branch is built from `main` by `.github/workflows/antigravity.yml`)

License: MIT.
