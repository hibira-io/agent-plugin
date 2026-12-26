# Hibira for Claude Code

The Hibira plugin for Claude Code: the [Hibira MCP server](https://hibira.io/mcp-server) and skills that teach Claude to wire Hibira realtime channels, push notifications, AI streaming, human approvals, in-app chat (Chat API), virtual waiting rooms and the Live Chat widget into your app, to connect Live Chat single sign-on to your admin panel, and to run the Live Chat help desk.

## Getting started

Add the plugin from the Claude plugin directory. The MCP server signs in with OAuth. There is no API key to paste: open the MCP server list, pick `hibira` and sign in. On the Hibira consent page you choose read only or read and write, and which apps Claude may use. You can revoke access at any time in the Hibira portal.

## What's inside

| Part | What it does |
|---|---|
| `hibira` MCP server (`https://hibira.io/mcp`) | List and create apps, read usage, send test events, watch the debug console, run waiting rooms, send push notifications, request approvals, answer Live Chat customers |
| Skills | Step-by-step guides for each Hibira product, used by Claude when the task matches |

The plugin talks to one server, hibira.io, and to nothing else.

## Links

- Guides: https://hibira.io/guides/agent-plugin
- Privacy policy: https://hibira.io/legal/privacy
- Support: support@hibira.io
- Source: https://github.com/hibira-io/agent-plugin

License: MIT.
