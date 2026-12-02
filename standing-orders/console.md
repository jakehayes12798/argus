# Console contract

What the Argus console (a Claude Artifact) renders, and what it writes. Not re-read by jobs every run — it documents the `db` contract, it doesn't drive it.

## Reads (renders directly from the `db`)

- `settings` → Overview status line, Settings tab fields, Connectors panel.
- `connectorStatus` → Overview connector-health strip, Connectors panel detail.
- `findings` → Inbox.
- `reviews` → Reviews tab.
- `runs` → History (filterable; shows `jobsSkipped` reasons inline).
- `digests` → Reports / Overview digest list.
- `programs` → Overview critical-program lights.
- `readiness`, `deliveries` → Reports / Inbox rows as relevant.
- `scheduledTasksCache` → Scheduled Tasks tab.

## Writes

Two kinds of action, and the distinction matters — don't blur them:

- **Instant** (the page writes directly, no job round-trip): Mark done / Snooze / Dismiss / Reopen on a finding; editing `settings` (mode, cadence, voice, program registry, Connectors panel bindings). None of these are destructive or need a job's judgment to apply safely.
- **Deferred** (the page writes a `requests` doc; the next relevant job applies it and marks it `applied`): Post a comment, Approve a PR, Create a work item, Reply to a follow-up, "run this job now." These either have external side effects or need the job's own logic to execute correctly.

## Modes shown in the UI

Off / Observe / Live, per `standing-orders.md`. In Observe, every section still renders fully — only the "applied" side of deferred actions doesn't happen.
