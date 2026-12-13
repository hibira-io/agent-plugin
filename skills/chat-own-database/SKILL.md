---
name: chat-own-database
description: Add in-app chat whose conversations and messages stay in the app's own database (customer-managed chat), with Hibira carrying only realtime hints. Use when the user wants chat but must keep message data in their own database (privacy, compliance, data residency, existing schema) in Laravel, Livewire, Filament, Django, Rails, Express, Fastify or NestJS, or asks to check such a backend with the conformance suite.
---

# Chat in your own database (customer-managed chat)

Two ways to add chat with Hibira:

| | Managed chat (`chat-api` skill) | Customer-managed chat (this skill) |
|---|---|---|
| Messages stored | By Hibira (Chat API) | In the app's own database, through its ORM |
| Hibira carries | Full message events | Only hints such as `{"seq": 7, "rev": 12}` |
| Needs | A Chat API plan | Hibira Realtime only |
| Auth | Hibira user tokens | The app's own sessions or tokens |

Pick customer-managed when the user says messages must stay in their database or region, must be joinable with their own tables, or must not leave their systems. Never switch silently between modes. If the user wants customer-managed and something is missing, say so. Don't fall back to the Chat API.

## How it works (the same in every framework)

1. The browser calls the app's own routes (`/api/chat/...`, spec: https://github.com/hibira-io/chat-ui/tree/main/spec). The app checks membership (non-members get 404) and writes to its tables in one transaction: the conversation's `last_seq`/`rev`, the message, and an **outbox** row holding the hint.
2. After the commit, the outbox publishes the hint to `private-chat.{conversationId}` (and `private-chat-user.{userId}` for list updates). If Hibira is unreachable, it retries with backoff and dead-letters after 12 attempts. Nothing is lost, because the database is the source of truth.
3. The page gets the hint and loads what changed: `GET …/messages?after=<last seq>&since_rev=<rev>` returns new messages plus edits, deletes and reactions. After a reconnect it does the same, so missed hints don't matter.
4. Channel auth (`/broadcasting/auth` or the framework's equivalent) lets only current members subscribe. Removing a member ends access at once.

## Set up by framework

Always set up Hibira Realtime first (`realtime-integration` skill, or `setup_project` with the MCP server). Then:

| Framework | Package | Steps |
|---|---|---|
| Laravel 10+ | `hibira-io/laravel` 0.9+ | `php artisan hibira:chat:install --driver=local`, `php artisan migrate`, schedule `hibira:chat:outbox` every minute |
| Livewire | `hibira-io/livewire` 0.3+ | Laravel steps, then `<livewire:hibira-chat :conversation="$id" />` (it switches to local by itself) |
| Filament 3–5 | `hibira-io/filament` 0.11+ | Laravel steps, then `HibiraPlugin::make()->chat()` |
| Django 4.2+ | `django-hibira` 0.6+ | add `"django_hibira.chat"` to `INSTALLED_APPS`, `path("api/chat/", include("django_hibira.chat.urls"))`, `python manage.py hibira_chat_install`, run `python manage.py hibira_chat_outbox` |
| Rails 7–8 | `hibira-rails` 0.6+ | `bin/rails generate hibira:chat`, `bin/rails db:migrate`, run `bin/rails hibira:chat:outbox` |
| Express / Fastify | `@hibira-io/node` 0.2+ (`/chat-backend`) + `kysely` | `createChatBackend({ db, resolveUser })`, mount `chat.express()` at `/api/chat`, add `chat.expressChannelAuth()` to the channel-auth route |
| NestJS | `@hibira-io/nestjs` + `@hibira-io/node` | `HibiraChatModule.forRootAsync({ guards, useFactory: (db) => ({ db }) })` |

In the browser, `@hibira-io/chat-ui` 0.7+ works with any of them:

```js
import { createChatClient, createConversation } from '@hibira-io/chat-ui';

const chat = createChatClient({ baseUrl: '/api/chat', headers: () => ({ 'X-CSRF-TOKEN': csrfToken }) });
const { channel, load, send } = chat.forConversation(conversationId);
createConversation({ pusher, channel, me: String(userId), load, send }).start();
```

Check the package README or registry for the current version before naming one.

## Check it works

- **Conformance suite** (any backend): install `@hibira-io/chat-ui` as a dev dependency, then run its `hibira-chat-conformance` bin (see the package's `spec/` README) with `CHAT_BASE_URL`, `CHAT_TOKEN_A`, `CHAT_TOKEN_B`, `CHAT_TOKEN_C` (three users; a value starting with `Header:` is sent as a raw header) and `CHAT_AUTH_URL` for channel auth. All tests should pass. It checks 404 for outsiders, idempotent retries, gap-free `seq` under concurrent sends, edits and deletes through sync, revoked access and tenant isolation.
- **Hints carry no content:** with the MCP server, `watch_debug_events` on the app while sending a message. The `private-chat.*` events should show only `seq`, `rev` and user IDs, never text or names.
- Two signed-in browsers in one conversation: a message appears in the other within a second, and an outsider gets 404 and is refused by channel auth.

## Rules

- **The app's secret stays on the server.** Browsers authenticate to the app (session, CSRF, bearer token), never to Hibira directly.
- **Never put message text, names or file names in hints.** Anything that needs content is read from the app's routes.
- **Run the outbox.** Without the worker or schedule (or the default after-response delivery in Laravel), hints that failed once are never retried.
- **SQLite with several workers** needs `busy_timeout`, WAL and, on PHP 8.4+, `transaction_mode=IMMEDIATE`, or concurrent sends fail with "database is locked". Use PostgreSQL or MySQL in production.
- Ask before running migrations on a production database or deleting chat tables.
