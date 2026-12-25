---
name: get-started
description: First-run setup for Hibira Approvals. Use right after the plugin is added, or when the user asks how to start: sign in, pick or make a workspace, and send a sample request so they see one arrive and answer it.
---

# Get started with Hibira Approvals

A workspace holds the people who decide (members), approver groups and the rules. This takes a new user from "just added" to "first request answered".

## 1. Sign in

The first tool call opens a Hibira consent page. The user signs in, or makes a free account at https://hibira.io, and allows access. The sign-in covers Approvals only. Never ask for a password, key or token in the chat.

## 2. Pick a workspace

Call `list_workspaces`.

- One or more: ask which one to use, or take the only one.
- None: offer to make one. Ask for its name, then call `create_workspace`. The user becomes its admin.

## 3. Send a sample request

Ask first, because it counts as one of the month's requests, then call `send_test_request`. It arrives in the user's own inbox at https://approvals.hibira.io, where they answer it signed in.

## 4. Say what comes next

- Asking for a real decision: the `ask-before-acting` skill.
- Adding approvers, rules, reminders or webhooks: the `manage-workspace` skill.
- Setup guide: https://hibira.io/approvals/guide
