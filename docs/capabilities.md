# Capability vocabulary

This is the fixed, closed list of abstract capabilities Argus's standing-orders and job catalog are allowed to reference. It does not change between employers — only the *binding* (`config/connector-map.md`) does. A job depending on a capability that has no binding in a given environment simply doesn't run; it is not an error.

| Capability | Covers | Typical provider |
|---|---|---|
| `code-host` | List/read/comment on pull requests, diffs, reviews, branches | GitHub, GitLab, Bitbucket |
| `work-tracker` | Work items / backlog: list, read, update, query, comment | Azure DevOps, Jira, Linear |
| `sql.prod` | Read-only access to the production relational database(s) | SQL Server, Postgres, MySQL |
| `sql.test` | Read-only access to a test/staging relational database | Same engine as `sql.prod`, different instance |
| `bi-model` | Semantic model / BI / warehouse reads | Power BI, Looker, Tableau |
| `scheduler` | Job/scheduler system status (what's scheduled, last run, enabled) | Whatever runs your batch jobs |
| `mail-chat` | Email + chat read access, for follow-up tracking | Outlook/Teams, Gmail/Slack |
| `facilities` (optional) | Ticketing outside the dev stack, only if a job actually uses it | FMX or similar |

## Rules for anything that references a capability

1. Standing-orders and job prompts name the **capability**, never a literal tool prefix — e.g. "using the `work-tracker` capability, list items in Ready state," not `mcp__HRM__azuredevops-get_my_work_items`.
2. A job's dependencies are declared explicitly (see `docs/job-catalog.md`'s `dependsOn` column) so a missing or failing capability has a known, bounded blast radius — see `standing-orders/standing-orders.md`'s degradation rule.
3. Resolution from capability name to actual tool prefix happens once, at the start of a job session, by reading `config/connector-map.md` (seeded into the console's `capabilityMap` collection).
4. A capability with no binding in `connector-map.md` is `unbound`, not `down` — jobs depending solely on it are skipped quietly, every run, with no alert. A capability that's bound but unreachable right now is `down` — see the degradation rule for how that's surfaced.
5. A capability can also be **bound but turned off on purpose** (`capabilityMap.<id>.enabled: false`) — the console's Connectors panel has a toggle for exactly this: keep a capability wired (provider, tool prefix, ping tool all still saved) but skip it every run without unbinding it. The heartbeat doesn't ping it, writes `connectorStatus: disabled` instead of pinging, and every job depending solely on it is skipped quietly, exactly like `unbound` — the difference is purely that re-enabling it needs one toggle, not re-entering any binding detail.
