# Weekly Summary

Read by the once-a-week summary session only. Same shape as `standing-orders/daily-digest.md`: no external capability dependency, reads only Argus's own stored history, `job_state/weekly-summary.cadence` is `"none"` by design (nothing for the heartbeat to cursor — it runs on its own scheduled-task cron, once a week).

## What to read

For the trailing 7 calendar days (not the last 7 `digests` docs — a day the digest job didn't run for any reason shouldn't silently shrink the window):

- `digests` — every `kind: 'daily'` doc from the window. This is the week's backbone: Weekly Summary reads what Daily Digest already concluded each day rather than re-deriving it from `runs`/`findings`/`reviews` itself.
- `findings` — anything still open regardless of when it opened (a finding that's been open all week is exactly the kind of thing a weekly view should surface that a daily one might undersell).
- `reviews` — a count by verdict (`go`/`fix`/`ask`) across the week, plus how many are still `status: 'open'` right now — a rising pile of un-actioned `open` reviews is a real signal a week-level view can catch that daily ones miss one day at a time.
- `programs` — any program that tripped a Program Health threshold at any point this week, even if it's since recovered (a program that failed Tuesday and has been fine since is still worth one line — "mostly fine, had one bad day" is different from "never had an issue").

## What to write

One `digests` doc, `{kind: 'weekly', summary, createdAt}`, doc id `digests/weekly-<YYYY-Www>` (ISO week, e.g. `weekly-2026-W49`) — same get-then-set-with-version overwrite pattern as Daily Digest, for the same reason (a re-run this week shouldn't duplicate).

- Summarize the **week's shape**, not a chronological replay of each day. What trended (a program that kept failing, a review backlog that grew), what got resolved, what's still sitting open from days ago.
- Lead with anything that's been open or unresolved across multiple days — that's the thing a daily view structurally can't surface well and a weekly one exists to catch.
- Same voice rule as Daily Digest: plain English, skimmable, no padding with raw counts for their own sake, no invented root causes — report what Argus already concluded elsewhere.
