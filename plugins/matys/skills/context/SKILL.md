---
name: context
description: Read or change the business context the Matys analyst follows — metric definitions, table meanings, naming and business rules. Use when the user asks what Matys knows about their business, or explicitly asks to add, correct or remove something in the Matys organization context.
argument-hint: "[what to read or change]"
---

# Matys: organization context

Matys answers by following a written business context: the organization's global context, plus the context of each group the user belongs to. `get_context` reads it; `edit_context` changes the organization context.

If the user passed a request with the command, it is: $ARGUMENTS

If `get_context` is missing, the Matys server does not offer these tools to this account: tell the user to look at the context in Matys. If only `edit_context` is missing, you can read the context but not change it: propose the change and tell the user to make it in Matys.

## Read

Call `get_context`. The organization context comes in an `<organization-context>` tag, each group context in a `<group-context>` tag that starts with `Group: <name>`. A context that is empty is left out, so the organization block may be missing. Quote what the user asked about; do not dump the whole context unless they asked for it.

## Edit

`edit_context` is **admin only**, and saves a new version attributed to the signed-in user, which every Matys answer in the organization then follows.

1. Edit **only when the user explicitly asks** to change the organization context. Never edit it to work around a wrong answer on your own initiative: propose the change and wait.
2. Call `get_context` first. If it has no `<organization-context>` block, the organization context is empty and `edit_context` cannot add to it: tell the user to write its first version in Matys. Show the user the exact change you will make and get their go-ahead.
3. Call `edit_context` with `edits`: each `oldStr` MUST be an exact, unique substring copied from the **`<organization-context>` block**, never from a group context; `newStr` replaces it, and an empty `newStr` deletes it. Batch related edits in one call.
4. On `edit_failed` or `conflict`, re-anchor your `oldStr` against the returned `currentContent` and retry once. On `too_long`, tell the user the context is over its size limit and propose what to trim. If the user is not an admin, the tool says so: tell them to ask an admin.

Group contexts cannot be edited through these tools.
