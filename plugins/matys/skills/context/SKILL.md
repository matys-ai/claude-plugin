---
name: context
description: Read or change the business context the Matys analyst follows — metric definitions, table meanings, naming and business rules. Use when the user asks what Matys knows about their business, or explicitly asks to add, correct or remove something in the Matys organization context.
argument-hint: "[what to read or change]"
---

# Matys: organization context

Matys answers by following a written business context: the organization's global context, plus the context of each group the user belongs to. `get_context` reads it; `edit_context` changes the organization context.

If the user passed a request with the command, it is: $ARGUMENTS

If these tools are missing, the Matys server does not offer them to this account. Tell the user to edit the context in Matys instead.

## Read

Call `get_context`. Each context comes in its own tag: the organization block first, then one block per group. Quote what the user asked about; do not dump the whole context unless they asked for it.

## Edit

`edit_context` is **admin only**, and saves a new version attributed to the signed-in user, which every Matys answer in the organization then follows.

1. Edit **only when the user explicitly asks** to change the organization context. Never edit it to work around a wrong answer on your own initiative: propose the change and wait.
2. Call `get_context` first. Show the user the exact change you will make and get their go-ahead.
3. Call `edit_context` with `edits`: each `oldStr` MUST be an exact, unique substring copied from the **organization block**, never from a group context; `newStr` replaces it, and an empty `newStr` deletes it. Batch related edits in one call.
4. On `edit_failed` or `conflict`, re-anchor your `oldStr` against the returned `currentContent` and retry once. On `too_long`, tell the user the context is over its size limit and propose what to trim. If the user is not an admin, the tool says so: tell them to ask an admin.

Group contexts cannot be edited through these tools.
