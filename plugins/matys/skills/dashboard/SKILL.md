---
name: dashboard
description: Create, edit or list Matys dashboards from Claude. Use when the user wants a dashboard or a chart in Matys, wants to add, change or remove charts on an existing Matys dashboard, or asks which dashboards exist.
argument-hint: "[what the dashboard should show or change]"
---

# Matys: dashboards

Matys builds dashboards itself. You describe the dashboard in business terms through `send_message`; Matys picks the data, writes the queries and lays out the charts.

## Sending

- Give each new message a new UUID as `messageId`, generated with a tool (`uuidgen`), never written by hand.
- A reply that takes longer than about 45 seconds returns `status: "running"`. Call `send_message` again with the same `message`, `datasourceId`, `messageId` and the returned `chatId` until `status` is `complete`. Do not send the request with a new id while it runs: you would ask for the dashboard twice.
- On a network error, retry with the same `messageId`. On an error from Matys, tell the user before asking again.
- If `send_message` returns `subscription_lapsed` or `token_balance_exhausted`, stop and tell the user.

If the user passed a request with the command, it is: $ARGUMENTS

## Ask

1. Call `list_datasources` if you have no confirmed datasource ID, and pick the one that covers the dashboard's domain.
2. Call `send_message` with a plain request that names the dashboard. Matys only creates or edits a dashboard when the message asks for it. For example:
   - *"Create a dashboard 'Revenue overview' with monthly revenue by plan over the last 12 months, new customers per month, and churn rate per month."*
   - *"Add a chart of weekly active users by country to the 'Product usage' dashboard."*
   - *"Which dashboards do we have about sales?"*
3. For an existing dashboard, use its exact name. If the user's name is vague, ask Matys to list the matching dashboards first and confirm with the user.

State what each chart shows: the metric and its definition, the breakdown, the date range and grain. Leave chart types and layout to Matys unless the user asked for something specific.

## The reply

The reply's `dashboards` lists each dashboard it created or edited, with its `name`, `url` and `status`:

- `started`: the dashboard agent is building it. **The charts appear within a few minutes**, after the reply. Give the user the `url` and say so. Do not poll and do not send the request again.
- `busy`: the dashboard was still working on an earlier request, so this one was not sent. Do not resend it at once. Tell the user, and offer to send it again once they see the earlier change on the dashboard.
- `failed`: the dashboard was created but its agent could not start. Tell the user and give them the `url`.

You cannot read a dashboard's charts through the tools. To check what is on a dashboard, ask Matys in the same chat.
