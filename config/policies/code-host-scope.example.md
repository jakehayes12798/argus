# Code-host PR scope — local policy (example)

Copy to `code-host-scope.local.md` and fill in for real. This is the shape, not the content.

## Deterministic scope (for heartbeat's cursor queries)

- Confirm your real org/workspace name and your own real code-host login empirically (search for your own open PRs, don't assume your login matches your work-tracker identity or email — in this example environment the code-host API even authenticates as a separate service account from the human user).
- **Own Open PRs** — the search/filter that returns every PR you authored that's still open. Record the real count you found; if it's large (dozens+), note that explicitly so `heartbeat.md`'s two-stage cursor approach gets used rather than hydrating everything every cycle.
- **PR Review Sweep** — the search/filter for PRs where you're a requested reviewer. If that count is zero because your org doesn't use formal review requests, say so plainly and decide (with the person, not by guessing) whether this job stays dormant or gets redefined around a different real signal (e.g. "any PR not authored by me"). Don't invent a scope nobody asked for.
