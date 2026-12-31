---
trigger: model_decision
description: Use when the task involves Hibira (realtime channels, Pusher-compatible WebSockets, push notifications, approvals, waiting rooms, Chat API or Live Chat) or the hibira MCP tools.
---

# Hibira

This extension connects Gemini to [Hibira](https://hibira.io): hosted realtime channels that speak the Pusher Channels protocol, push notifications for iOS, Android and browsers, human approvals, virtual waiting rooms and in-app chat (Chat API). It also adds Hibira Live Chat (single sign-on, widget, knowledge base).

## MCP servers

| Server | URL | Use it for |
|---|---|---|
| `hibira` | `https://hibira.io/mcp` | The user's Hibira account: apps, usage, setup guides with the app's values filled in, test events, debug console, channels and presence, webhooks, push, approvals, waiting rooms, Chat API |
| `hibira-live-chat` | `https://api.hibira.io/live-chat/mcp` | Hibira Live Chat single sign-on setup, agents |

Each server signs in with OAuth the first time it is used: Gemini CLI runs `/mcp auth <server>`, Antigravity CLI uses `/mcp` and **Authenticate**. A Hibira page opens where the user chooses read only or read and write. There is no API key to paste. If the Hibira tools are missing, ask the user to sign in that way instead of asking for a key.

## How to work with Hibira

- If you have `hibira_search` and `hibira_execute`, find the methods for the task with the first, then do the whole task in one short program with the second. The tools named below are then methods, such as `await hibira.list_apps()`, and `hibira_docs` has the setup guides. A program stops by itself where the user must agree; go on with the `resume` code after they did.
- To add Hibira to a project, call `setup_project` first: it sets up every product the project needs and returns the env values and next steps. Then call `get_integration_guide` for the project's framework and follow it.
- Pusher client and server libraries work unchanged: point them at the Hibira host from `get_app`. Moving from Pusher usually needs only new env values.
- In a workflow or agent run, `publish_event` streams progress to the app's channels, `send_push` sends a push notification, and `request_approval` asks a person for a decision: share its link, then call `get_approval` until it is no longer pending.
- For a ticket drop, flash sale or traffic peak, `set_waiting_room` puts a waiting room in front of the page; `get_integration_guide` with sdk `waiting-room` shows how the site checks the signed pass.
- Read before you change: read the current value, change only what the user asked for, and say what changed. Every change shows in the account's activity log.

## Rules

- App secrets are returned once, by `create_app` and `rotate_app_secret`. Write them only to a git-ignored env file (such as `.env`) or the user's secret store, never into source code, commits, chat output or client-side code. No other tool returns a secret; a lost one can only be replaced with `rotate_app_secret`.
- `delete_app` and `rotate_app_secret` are destructive. Show the user which app (name and ID) and what happens, wait for them to agree, then pass the app's exact name as `confirm`. Never delete or rotate an app the user did not ask about.
- Ask before sending push notifications to real devices or changing a waiting room that people are in.
- The skills in this extension (`realtime-integration`, `migrate-from-pusher`, `push-notifications`, `ai-streaming`, `agent-approvals`, `waiting-room`, `chat-api`, `chat-own-database`, `livechat-*`) hold the step-by-step instructions for each task. Without the MCP server, follow them and https://hibira.io/guides.
