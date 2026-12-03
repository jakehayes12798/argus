# Daily Digest

Read by the end-of-day digest session only. This job has no external capability dependency — it never calls `work-tracker`, `code-host`, `sql.*`, or anything else live. It only reads Argus's own stored history (the artifact db) and summarizes it. There's no deterministic step to speak of and nothing for the heartbeat to cursor — this is why `job_state/daily-digest.cadence` is `"none"`: the heartbeat correctly never touches this job, it runs purely on its own scheduled-task cron.

## What to read

For "today" (the local calendar day this session is running in — don't assume UTC-midnight boundaries match the user's day):

- `runs` — every entry from today. This tells you which heartbeat/reasoning passes actually ran, how many tool calls they used (the `toolCallCount` cost proxy), and any `jobsSkipped` reasons (a capability down, a job dormant, etc.) — summarize degradation, don't just silently omit it.
- `findings` — anything opened or closed today, plus anything still open regardless of when it opened (a stale open finding is still worth a one-line mention so it doesn't quietly age out of sight).
- `reviews` — anything drafted today (`kind: 'work-item'` or `'pr'`), split by verdict (`go`/`fix`/`ask`), and a count of how many are still sitting `status: 'open'` waiting on a human click, regardless of when they were drafted.
- `programs` — any program currently showing a tripped Program Health threshold (latest run failed / 2-of-3 failed / stuck >6h). This reads whatever the heartbeat's most recent Program Health pass wrote, not a fresh query — Daily Digest has no `sql.prod` dependency.

## What to write

One `digests` doc, `{kind: 'daily', summary, createdAt}`:

- `summary` is **plain English, skimmable in under a minute** — a person glancing at Overview's "Latest digest" card should get the shape of the day without clicking through to History. Lead with anything that actually needs a decision (open reviews, tripped Program Health flags, a capability that's been down all day); routine "everything ran, nothing to see" days should say that in one line, not pad it out.
- Don't repeat raw counts for their own sake — "14 runs, 0 errors" is not useful by itself; "heartbeat ran all day without issue, nothing needs you" is.
- Never invent a root cause or a verdict here — Daily Digest reports what Argus already concluded elsewhere (a review's verdict, a finding's severity); it doesn't re-judge anything itself.

## Write it once, not incrementally

Use a deterministic doc id so a re-run overwrites instead of duplicating: `digests/daily-<YYYY-MM-DD>` (the local calendar day this covers). `get` that id first — if it exists (task fired twice today), `set` with its `version`; if not, `set` with no `if_version`. Don't let the console's "Latest digest" or Reports list show two entries for one day.
