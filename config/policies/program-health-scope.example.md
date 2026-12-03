# Program Health scope — local policy (example)

Copy to `program-health-scope.local.md` and fill in for real. This is the shape, not the content.

- Confirm the real table/view names and column names empirically (`INFORMATION_SCHEMA.COLUMNS`, not a documentation page someone wrote once) — don't assume a documented "criticality" column actually exists on the live table.
- Scope is **every program the system marks active**, not a hand-picked "critical" subset — don't invent a curated list nobody asked for. If the person genuinely wants a narrower scope later, that's their call to make explicitly, not a default.
- Record the real row counts you found (how many active programs, how many run-log rows per day) so the next person can judge whether a `TOP N` window is wide enough.
- If a run-log view turns out to be slow for certain query shapes (a full sort, a join), write down exactly which shape is safe and which isn't — this is exactly the kind of local, environment-specific gotcha that's expensive to rediscover.
