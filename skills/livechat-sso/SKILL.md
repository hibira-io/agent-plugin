---
name: livechat-sso
description: Connect a business's own admin panel or back office to Hibira Live Chat single sign-on, so its staff open the Live Chat inbox from it without a separate login. Uses the hibira MCP server (hibira.io/mcp) to read the workspace's setup, write the signing code for the project's stack and check the staff details it signs. Use when the user mentions Hibira Live Chat SSO, agent sign-in, or opening the Live Chat inbox from their admin.
---

# Hibira Live Chat single sign-on

The business's server signs a short-lived HS256 JWT with the workspace's SSO secret and sends the staff member's browser to `https://hibira.io/portal/live-chat/sso/jwt?jwt=<token>&return_to=/inbox`. Live Chat checks it, creates the agent on their first visit (while a seat is free) and signs them in for 12 hours.

Everything goes through the `hibira` MCP server (`https://hibira.io/mcp`), signed in as a Live Chat **owner or admin**. If the account is in more than one Live Chat workspace, call `hibira.list_livechat_workspaces({})` first and pass `workspace` to each call. The calls below are methods for `hibira_execute`, such as `await hibira.livechat_sso({ action: 'setup' })`.

## Steps

1. **Read the setup.** Call `livechat_sso` with `action: setup`. It returns the workspace ID (the token's `iss`), the login URL, the claims, the seats and `next`.
2. **The secret is the user's job.** If single sign-on is off, ask the user to open `portal_sso_url`, press **Create a secret** and store it on their server as `HIBIRA_LIVECHAT_SSO_SECRET` (in a file kept out of git, or the host's secret store). Never ask them to paste the secret into the chat, never print it, never write it into source code or commit it. If they rotate it later, the old one keeps working for a short grace period.
3. **Write the route.** Call `livechat_sso` with `action: code` and the project's `stack` (`node`, `laravel`, `php`, `python`, `django`, `rails`, `go`, `java`, `dotnet`); add `embed: true` to also show the inbox inside the admin panel. Add a staff-only route to the admin panel (behind its existing login and permission checks), plus a link or button such as "Live Chat" that points at it. The route signs a token **when it is clicked** and redirects; never sign tokens ahead of time or into cached pages.
   - `sub`: the user's stable ID in the project (not the email).
   - `email`, `name`: from the project's user.
   - `role`: `admin` for people who manage Live Chat settings, `agent` for everyone else. The token decides the role on every sign-in (the owner stays owner).
   - `jti`: a new random ID every time; `exp`: at most 5 minutes ahead (the code uses 2).
   - `return_to`: `/inbox`, or `/inbox/<conversation id>` to open one conversation.
4. **Check before anyone clicks.** Have the project's code (a test or a one-off script) print the claims it fills in for a sample staff member, **before they are signed**, and pass them to `livechat_sso` with `action: check` and `claims`. It says what a real sign-in would do (sign in, link an invited agent, or create one), or what to fix. Repeat until `ok` is true. Never pass or print the signed token or the finished URL: whoever holds it can sign in.
5. **Try it for real.** Ask the user to click the new link once. This is also what tests the signature. Then `hibira.livechat_request({ method: 'GET', path: '/agents' })` shows the agent with `via: sso` and their `external_id`.
6. **Optional: SSO only.** Only if the user asks, and only after a sign-in worked, turn on SSO-only sign-in with `livechat_request`: `POST /settings` with body `{"sso_only": true}` (owner only). Email sign-in then works for the owner only.

## Rules

- Never handle the SSO secret yourself beyond reading it from the server's configuration in code.
- If Live Chat answers "bad token signature", the server has an old or mistyped secret: ask the user to check `HIBIRA_LIVECHAT_SSO_SECRET`, not to send it to you.
- `seats_full` means the plan has no free seat: the user removes an agent or upgrades in the portal.
- Other languages: sign a standard HS256 JWT with the claims from the setup.
- Messaging apps (LINE, Telegram, email, SMS) are a separate step: `livechat_channels` with `action: setup` and `kind` gives the steps, `list` shows the connections and `test` with `channel_id` checks one.
