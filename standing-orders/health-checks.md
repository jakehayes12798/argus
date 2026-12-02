# Health checks

Two distinct sections, read by different sessions. Don't merge them — the whole point is that one needs no judgment and the other does.

## Deterministic thresholds (heartbeat reads this section only)

Depends on: `sql.prod`.

For each program in the registry (`config/connector-map.md`'s neighbor, the local program list):

- Flag if the latest run failed.
- Flag if two of the last three runs failed.
- Flag if a run started more than 6 hours ago and has no end time.

That's the whole deterministic check — a status/duration comparison, nothing more. Write the result; don't phrase an explanation here.

## Triage judgment (Daily Sweep reads this section)

Depends on: `sql.prod`, plus whatever the deterministic section already flagged.

- For each flag above that isn't a clean, recognized error code: say plainly what's known and what isn't — don't invent a root cause from a stack trace alone.
- Rank by apparent severity, not by volume.
- Never create a ticket here — naming the likely cause is as far as this goes; a human decides whether it becomes work.
