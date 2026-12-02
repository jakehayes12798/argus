# Connector map (example — copy to connector-map.md and fill in for real)

This is the only file in the repo allowed to name literal tool prefixes — and your real copy (`connector-map.md`) stays local and gitignored, never committed. This example uses placeholder names only.

| capability | provider | toolPrefix | pingTool | status |
|---|---|---|---|---|
| `code-host` | (e.g. GitHub) | `mcp__your-code-host__` | `mcp__your-code-host__ping` | bound |
| `work-tracker` | (e.g. Azure DevOps, Jira) | `mcp__your-work-tracker__` | `mcp__your-work-tracker__ping` | bound |
| `sql.prod` | (e.g. SQL Server, Postgres) | `mcp__your-sql-prod__` | `mcp__your-sql-prod__ping` | bound |
| `sql.test` | (e.g. SQL Server, Postgres — test instance) | `mcp__your-sql-test__` | `mcp__your-sql-test__ping` | bound |
| `bi-model` | (e.g. Power BI) | `mcp__your-bi-tool__` | `mcp__your-bi-tool__ping` | unbound |
| `scheduler` | (e.g. your job scheduler) | `mcp__your-scheduler__` | `mcp__your-scheduler__ping` | unbound |
| `mail-chat` | (e.g. Outlook/Teams, Gmail/Slack) | `mcp__your-mail-chat__` | — | unbound |
| `facilities` | (optional) | — | — | unbound |

A capability with `status: unbound` means nothing is configured for it in this environment — every job depending solely on it is skipped quietly, every run. Delete rows you'll never use, or leave them `unbound`; either is fine.
