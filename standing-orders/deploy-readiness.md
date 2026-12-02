# Deploy readiness

Depends on: `code-host`, `sql.test`, `sql.prod`, `scheduler`. Reasoning-pass only — read for items tagged as deploy-ready that changed since the last check.

Four-point check, verdict **Ready** or **Not ready** per item:

1. The right commits are in staging and nothing extra would ship with them.
2. Every SQL script the change needs is applied on test and **not yet** on production.
3. Each script will actually run against production's real schema and data — checked read-only, never executed.
4. The handoff/deploy notes match what the diff really changes: files, scripts, order, config/build changes, scheduler events.

If `scheduler` is unbound or down, skip only the scheduler-event half of point 4 and say so explicitly in the verdict — don't silently treat it as passed.

Never promotes a branch, runs SQL, or posts to a work item. Output is a Ready/Not-ready verdict plus, for Not ready, a corrected runbook draft naming the exact blocker.
