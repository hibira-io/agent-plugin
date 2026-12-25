---
name: ask-before-acting
description: Ask people to decide before a step goes on, and act only on their answer. Use when the user wants someone to approve a refund, a price change, a deployment, a message to customers or any step that is hard to undo.
---

# Ask before acting

## Write the request

Call `request_approval` with the workspace's ID (`list_workspaces` shows it).

- `title`: the decision in one line, with the amount, name or place that matters. "Refund order 1042, 120 USD", not "Please review".
- `details`: what happens on yes, what happens on no, and what you checked. Leave out passwords, keys and personal data the approver does not need.
- `options`: the first one means approved. Two are enough for most requests.
- `approvers`, `quorum` and `expires_in_minutes`: only when the user asks for certain people, more than one yes, or a deadline.

Show the user the title and details before sending, unless they told you exactly what to ask.

## Follow the answer

Call `get_approval` with `wait_seconds` until the status is no longer pending. If the answer takes long, say that it is waiting and stop; look again when the user asks.

- `awaiting_reply` is true: an approver asked a question. Answer it with `reply_approval` from what you know, or ask the user.
- `approved`: do the step, and only the step that was approved.
- `rejected` or `expired`: do not do it, tell the user, and pass on the comment. Do not look for another way to do the same thing, and do not ask again unless the user wants to.

You cannot answer a request yourself. Approvers decide signed in, in the approvals inbox or a connected chat app.
