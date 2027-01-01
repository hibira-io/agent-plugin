---
name: live-polls
description: Run a live poll, word cloud, star rating or audience Q&A on a page Hibira hosts, which people open on their phones with a link or a 6-digit code. Use when the user wants an audience, class, team or meeting to vote or ask questions live, wants a poll link or QR code. No website, server or code is needed.
---

# Live polls and Q&A

Hibira hosts the voting page. The audience opens a link (or types a 6-digit code), answers without signing in, and sees the results move. So for "make a poll", **run one; don't build a site**. Build a page only when the user asks for the poll inside their own website.

## Run a poll

You need the question and, for a choice poll, 2 to 10 answers. If the user gave them, go ahead without more questions. Use `hibira_execute`:

```js
const { apps } = await hibira.list_apps({});
const app = apps.find((a) => a.enabled);
if (!app) return { no_app: true };
const at = { app_id: app.id };
const event = await hibira.realtime.create_live_event({ ...at, name: 'Team poll', settings: { results: 'live' } });
const poll = await hibira.realtime.add_poll({ ...at, event_id: event.id, type: 'choice', question: 'Coffee or tea?', options: ['Coffee', 'Tea'] });
await hibira.realtime.start_live_event({ ...at, event_id: event.id });
await hibira.realtime.open_poll({ ...at, event_id: event.id, poll_id: poll.id });
return { app: app.name, join_url: event.join_url, code: event.code, presenter_url: event.presenter_url };
```

- `no_app`: offer to create an app, then call `hibira.create_app({ name })` once the user agrees, and go on.
- More than one app: say which one you used, or ask when it matters.
- `type` is `choice`, `wordcloud` (type a word) or `rating`. `multi: true` lets people pick more than one answer.
- `settings`: `results` is `live`, `closed` (shown once the poll closes) or `hidden`; `qa: true` lets the audience ask questions, `qa_moderation: true` holds each question until the user approves it, `reactions: true` adds emoji. Give every setting you want on: the ones left out are off.

Then give the user:

1. `join_url` and `code` for the audience.
2. `presenter_url` for the big screen. It **controls** the event, so tell the user to keep it to themselves.

If the talk is later, stop after `add_poll` and say the poll is ready; start it when they ask.

## During and after

| The user wants | Call |
|---|---|
| The results, or the questions people asked | `hibira.realtime.get_live_event({ app_id, event_id })` |
| The next question | `add_poll`, then `open_poll` |
| To stop the votes | `close_poll` |
| To finish | `end_live_event`; the results stay |

The plan sets how many events may be open at once. If `create_live_event` answers `live_plan_limit`, show the user the events that are still open (`list_live_events`) and ask which one to end. Never delete one to make room: that removes its votes for good.

## On the user's own site

Updates go out on the public channel `live-<event id>`. Follow https://hibira.io/guides/live-polls and the `realtime-integration` skill.
