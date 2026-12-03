# Health checks (Program Health)

Two distinct sections, read by different sessions. Don't merge them — the whole point is that one needs no judgment and the other does.

There is no curated "critical programs" list. Jake's own call: he wants visibility into every active program's run health, not a hand-picked subset that quietly hides problems in whatever didn't make the cut. Scope is **every program the system itself marks active** — see `config/policies/program-health-scope.md` / `.local.md` for the real query shape.

## Deterministic thresholds (heartbeat reads this section only)

Depends on: `sql.prod`.

Pull every active program's id/name once (cheap, small table), and the recent run-log rows once (one cheap query covering a window wide enough to hold at least the last 3 runs for every active program — see the local policy file for the real query). Group the run rows by program in this step itself; this is bookkeeping, not judgment. Then, per active program:

- Flag if its latest run failed.
- Flag if two of its last three runs failed (an active program with fewer than 3 runs in the window just gets checked against however many it has).
- Flag if a run started more than 6 hours ago and has no end time — **except** for a program whose `Program_Type` is a known always-on service (`API`, `ASP.NET`, `.NET MCP`, `blazor web app` — see `config/policies/program-health-scope.local.md` for how this was confirmed and why it's not just skipped generically). Those run one open-ended execution per process start by design; "no end time" there means nothing. Only check this threshold for other program types.

That's the whole deterministic check — a status/duration comparison, nothing more. Write the result per program; don't phrase an explanation here.

## Triage judgment (Daily Sweep reads this section)

Depends on: `sql.prod`, plus whatever the deterministic section already flagged.

- For each flag above that isn't a clean, recognized error code: say plainly what's known and what isn't — don't invent a root cause from a stack trace alone.
- The deterministic check already excludes known always-on service types from the "no end time" flag (see above) — but a flagged `C# Console`-type program with no end time could still be a legitimately long-running batch job rather than one that's hung. Say so as a real possibility rather than asserting it's hung.
- Rank by apparent severity, not by volume.
- Never create a ticket here — naming the likely cause is as far as this goes; a human decides whether it becomes work.
