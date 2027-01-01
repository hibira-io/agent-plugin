---
name: get-started
description: First steps with Hibira. Use right after the plugin is added, or when the user asks what Hibira can do or how to start: sign in, pick one job to do now (a live poll, a waiting room for a ticket sale, live updates on a site) and finish it in the chat.
---

# Get started with Hibira

Hibira gives a website or app live features: live polls, waiting rooms for busy sales, realtime updates and chat, push notifications and approvals by a person. This skill takes a new user from "just added" to one thing that works.

## 1. Sign in

The first Hibira tool call opens a Hibira page, where the user signs in or creates an account and chooses what you may read or change. Never ask for a password, key or token in chat.

Call `hibira_whoami`. It shows the account, how many apps it has and what this connection may do. If the connection is read only and the job needs a change, tell the user they can add the permission on Hibira.

## 2. Pick one job

If the user already said what they want, do that. Otherwise offer these three, in one short message, and let them pick:

- **Run a live poll.** "Coffee or tea?" becomes a page people open on their phones. No site needed. Follow the `live-polls` skill.
- **Set up a waiting room** for a ticket sale or product drop. Ask for the page's address, the start time with its time zone, and how many people to let in per minute. Follow the `waiting-room` skill.
- **Add live updates to a site or app**, such as order status, chat or who is online. Ask what it is built with, then follow step 3.

## 3. Add live updates to a project

1. `hibira_execute` with `return await hibira.list_apps({})`. With one app, use it; with several, ask which. With none, offer to create one and, once the user agrees, call `hibira.create_app({ name, allowed_origins })`. Its secret is returned once: in a project, write it into a git-ignored env file; otherwise tell the user where to find the app on Hibira. Never repeat the secret in chat.
2. `hibira_docs` with the framework (`laravel`, `react`, `flutter`…) and the `app_id`. The guide comes with the app's ID, key and host filled in. If you can edit the project, follow it there; otherwise show the key steps.
3. Send a first event and say where it arrives:

```js
return await hibira.publish_event({ app_id, channels: ['orders'], event: 'order-updated', data: { id: 1024, status: 'shipped' } });
```

The user sees it on their page, or in the app's debug console in the Hibira portal. No page yet? `hibira.get_app({ app_id })` returns `live_demo`: `live_demo.url` is a page connected to the app that the user opens in any browser, and `live_demo.how` is the call that sends an event to it.

## What to suggest next

One thing that follows from what they just did, not a list: moving from Pusher (`migrate-from-pusher`), push notifications (`push-notifications`), streaming AI answers (`ai-streaming`), asking a person before a step (`agent-approvals`).

Guides: https://hibira.io/guides. Before anything that deletes, replaces a secret or reaches real people, see the safety rules in `hibira-mcp-usage`.
