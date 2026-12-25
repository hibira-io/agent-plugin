---
name: manage-workspace
description: Look after a Hibira Approvals workspace. Use when the user asks what is waiting, how long decisions take or who decided, or wants to change members, approver groups, auto-approve rules, reminders, stand-ins, webhooks or single sign-on.
---

# Manage an Approvals workspace

Read the workspace with `get_workspace` first, change only what the user asked for, and tell them what changed.

## Look

- What is waiting and what was decided: `list_requests`.
- Numbers over time, by person and by agent: `get_report`.
- Who changed which setting: `list_activity`.
- Whether a request would pass without a person: `test_rules`. It sends nothing.

## Change directly

`rename_workspace`, `create_webhook`, `update_webhook`, `test_webhook` and `set_embed_sites`. `set_embed_sites` replaces the whole list, so send the sites to keep as well. A webhook's signing secret is returned once: write it only to a git-ignored env file or the user's secret store, never into the chat or source code.

## Ask an admin

Who decides is a person's choice. Members, approver groups, auto-approve rules, reminders, stand-ins, single sign-on and user sync are only asked for here:

1. Call the tool, for example `set_member`. Nothing changes yet; it returns a link.
2. Give the user the link. The account's owner or an admin approves it on hibira.io, signed in.
3. Call the same tool again with `approval` set to the returned id to learn the outcome.

Never say that it is done before the tool does. If it is declined, stop. `set_approver_groups` and `set_auto_approve_rules` replace the whole list, so send the entries to keep as well.

## Delete

`delete_workspace`, `delete_webhook` and `rotate_webhook_secret` cannot be undone. Show the user exactly what goes and wait for their yes.
