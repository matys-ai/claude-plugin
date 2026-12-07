# Matys plugin for Claude Code

Connects Claude Code to [Matys](https://www.matys.ai), the AI data analyst, and teaches Claude how to use it well.

It ships:

- **The Matys MCP server**
  - `list_datasources`, `send_message`, `list_chats`, `get_chat`: ask the Matys analyst. Its replies can export CSV files and create or edit Matys dashboards.
  - `execute_sql_query`, `extract_data`: run read-only SQL against a datasource and export the full result as CSV.
  - `get_context`, `edit_context`: read the business context Matys follows; admins can edit the organization context.

  The direct SQL and context tools are switched on per Matys deployment, so a server may not offer them. The skills fall back to asking Matys when they are absent.
- **Skills**
  - `ask`: phrase business questions so Matys answers in few, grounded round trips, waits for long replies and retries safely.
  - `dashboard`: create, edit or list Matys dashboards.
  - `sql`: query a datasource directly, following the organization context, and export CSV files.
  - `context`: read the organization context, and change it when an admin asks.

## Install

In a Claude Code session:

```
/plugin marketplace add matys-ai/claude-plugin
/plugin install matys@matys
```

Then run `/mcp`, select `matys` and sign in with your Matys account.

## Use

Ask a data question in plain language, for example *"What was our monthly revenue by region this year?"*. Claude picks up the right skill on its own. To call one explicitly, run `/matys:ask <question>`, `/matys:dashboard <request>`, `/matys:sql <query>` or `/matys:context <request>`.

## Develop

```
claude plugin validate ./plugins/matys
claude --plugin-dir ./plugins/matys
```
