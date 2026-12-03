# Console contract

What the Argus console (a Claude Artifact) renders, and what it writes. Not re-read by jobs every run — it documents the `db` contract, it doesn't drive it.

## Reads (renders directly from the `db`)

- `settings` → Overview status line, Settings tab fields, Connectors panel.
- `connectorStatus` → Overview connector-health strip, Connectors panel detail.
- `findings` → Inbox.
- `reviews` → Reviews tab. Each doc carries `kind: 'pr'|'work-item'` — a PR review renders the existing repo/PR-link/Approve layout; a work-item review (`workItemId`, `workItemType`, `workItemUrl`, `title`, `verdict: go|fix|ask`, `draftComments`, optional `fieldEdit` for a drafted field write like Handoff Documentation) renders as "{Type} #{id} — {title}" with "Apply handoff doc" in place of "Approve" when `fieldEdit` is set, else "Post comment". Both kinds share the same verdict chip classes (`go`/`fix`/`ask`) and the same Skip/queue-a-request mechanics below.
- `runs` → History (filterable; shows `jobsSkipped` reasons inline).
- `digests` → Reports / Overview digest list.
- `programs` → Overview program-health lights (every active program, heartbeat-populated — no curated subset).
- `readiness`, `deliveries` → Reports / Inbox rows as relevant.
- `scheduledTasksCache` → Scheduled Tasks tab.

## Writes

Two kinds of action, and the distinction matters — don't blur them:

- **Instant** (the page writes directly, no job round-trip): Mark done / Snooze / Dismiss / Reopen on a finding; editing `settings` (mode, cadence, voice, Connectors panel bindings). None of these are destructive or need a job's judgment to apply safely.
- **Deferred** (the page writes a `requests` doc; the next relevant job applies it and marks it `applied`): Post a comment, Approve a PR, Create a work item, Reply to a follow-up, "run this job now." These either have external side effects or need the job's own logic to execute correctly.

## Modes shown in the UI

Off / Observe / Live, per `standing-orders.md`. In Observe, every section still renders fully — only the "applied" side of deferred actions doesn't happen.

Live doesn't apply every job's deferred actions uniformly — each job also carries its own `liveEnabled` flag (Settings → Jobs tab, a per-job toggle), defaulting to off. A deferred request only goes out when the global mode is Live **and** the job that owns it has `liveEnabled: true`; otherwise it queues exactly as in Observe. `run-job` requests are the one exception — they have no external effect, so they apply whenever mode isn't Off, regardless of any job's `liveEnabled`. A request the console writes from the Reviews tab carries the owning review's `jobId` so this can be checked.
