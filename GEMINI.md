# Hibira

This extension connects Gemini to [Hibira](https://hibira.io): hosted realtime channels that speak the Pusher Channels protocol, push notifications for iOS, Android and browsers, human approvals, virtual waiting rooms and in-app chat (Chat API). It also adds Hibira Live Chat (single sign-on, widget, knowledge base).

## MCP servers

| Server | URL | Use it for |
|---|---|---|
| `hibira` | `https://hibira.io/mcp` | The user's Hibira account: apps, usage, setup guides with the app's values filled in, test events, debug console, channels and presence, webhooks, push, approvals, waiting rooms, Chat API |
| `hibira-live-chat` | `https://api.hibira.io/live-chat/mcp` | Hibira Live Chat single sign-on setup, agents |

Each server signs in with OAuth the first time it is used: Gemini CLI runs `/mcp auth <server>`, Antigravity CLI uses `/mcp` and **Authenticate**. A Hibira page opens where the user chooses read only or read and write. There is no API key to paste. If the Hibira tools are missing, ask the user to sign in that way instead of asking for a key.

## How to work with Hibira

- There are four tools. `hibira_search` finds the methods for a task, `hibira_execute` runs one short JavaScript program that calls them (such as `await hibira.list_apps({})`), `hibira_docs` has the setup guides and `hibira_whoami` shows the account. The names below are methods for `hibira_execute`.
- To add Hibira to a project, call `hibira.setup_project` first: it sets up every product the project needs and returns the env values and next steps. Then read the guide for the project's framework with `hibira_docs` and follow it.
- Pusher client and server libraries work unchanged: point them at the Hibira host from `get_app`. Moving from Pusher usually needs only new env values.
- In a workflow or agent run, `publish_event` streams progress to the app's channels, `send_push` sends a push notification, and `request_approval` asks a person for a decision: share its link, then call `get_approval` until it is no longer pending.
- For a ticket drop, flash sale or traffic peak, `set_waiting_room` puts a waiting room in front of the page; the `waiting-room` guide in `hibira_docs` shows how the site checks the signed pass.
- Read before you change: read the current value, change only what the user asked for, and say what changed. Every change shows in the account's activity log.

## Rules

- App secrets are returned once, by `create_app` and `rotate_app_secret`. Write them only to a git-ignored env file (such as `.env`) or the user's secret store, never into source code, commits, chat output or client-side code. No other tool returns a secret; a lost one can only be replaced with `rotate_app_secret`.
- `delete_app` and `rotate_app_secret` are destructive. Show the user which app (name and ID) and what happens, wait for them to agree, then pass the app's exact name as `confirm`. Never delete or rotate an app the user did not ask about.
- A program runs at once and does not stop for the user. Before it deletes something, replaces a secret, sends a push notification or a message, or changes a waiting room that people are in, show the user exactly what will happen and wait for their yes. Changes to the team, tokens or sign-in stop with a link for the account's owner; go on with the `resume` code once it is approved. Plans and payments are done by the user in the Hibira portal.
- The skills in this extension (`live-polls`, `realtime-integration`, `migrate-from-pusher`, `push-notifications`, `ai-streaming`, `agent-approvals`, `waiting-room`, `chat-api`, `chat-own-database`, `livechat-*`) hold the step-by-step instructions for each task. Without the MCP server, follow them and https://hibira.io/guides.
