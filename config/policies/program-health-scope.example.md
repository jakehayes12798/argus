# Program Health scope — local policy (example)

Copy to `program-health-scope.local.md` and fill in for real. This is the shape, not the content.

- Confirm the real table/view names and column names empirically (`INFORMATION_SCHEMA.COLUMNS`, not a documentation page someone wrote once) — don't assume a documented "criticality" column actually exists on the live table.
- Scope is **every program the system marks active**, not a hand-picked "critical" subset — don't invent a curated list nobody asked for. If the person genuinely wants a narrower scope later, that's their call to make explicitly, not a default.
- Record the real row counts you found (how many active programs, how many run-log rows per day) so the next person can judge whether a `TOP N` window is wide enough.
- If a run-log view turns out to be slow for certain query shapes (a full sort, a join), write down exactly which shape is safe and which isn't — this is exactly the kind of local, environment-specific gotcha that's expensive to rediscover.
- If a cheap model keeps deferring a "fetch everything, then group/filter it yourself" step even after the instructions are made maximally explicit, don't just rewrite the prose again — that's a sign the step itself needs restructuring into many small pre-filtered calls (one per entity) instead of one big call plus in-session work. Verify a windowed/grouped SQL alternative actually runs before assuming it's the fix; it can hit the exact same perf wall as the thing it's replacing.
- A "no end time" / "still running" threshold is a real false-positive trap for anything that's a continuously-running service (an API, a web app, an MCP server) rather than a batch job — check real data for what "no end time" actually correlates with before assuming it means stuck. A free-text type/category column is often enough to tell them apart cheaply; don't wait on a cleaner schema fix if one's merged-but-not-yet-deployed when a working interim exists today.
