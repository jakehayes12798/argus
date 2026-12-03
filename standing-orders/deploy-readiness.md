# Deploy readiness

Depends on: `code-host`, `sql.test`, `sql.prod`, `scheduler`. Reasoning-pass only — read for items tagged as deploy-ready that changed since the last check.

## Deterministic scope

Read `config/policies/deploy-readiness-scope.local.md` for the exact mechanism (confirmed live, don't reconstruct from memory) — scope is `Resolved` + tag `Ready to Deploy` work items; which repo/PR an item points to is **discovered per item** (its `System.Description` text plus its `ArtifactLink` relations), never assumed from a repo-wide "staging branch" convention, because no such convention exists across real repos. SQL-applied-on-test/prod is an object-existence check (parse the script's `CREATE OR ALTER <object>` and `USE [db]` lines, check both environments), not a separate tracking table.

Four-point check, verdict **Ready** or **Not ready** per item:

1. The right commits are in staging and nothing extra would ship with them. "Staging" = that item's own linked PR's real base branch, not a hardcoded name.
2. Every SQL script the change needs is applied on test and **not yet** on production.
3. Each script will actually run against production's real schema and data — checked read-only, never executed.
4. The handoff/deploy notes match what the diff really changes: files, scripts, order, config/build changes, scheduler events.

If `scheduler` is unbound or down, skip only the scheduler-event half of point 4 and say so explicitly in the verdict — don't silently treat it as passed. Same for any point whose local policy says to flag "needs manual confirmation" (an unparseable repo/PR, a SQL script shape with no clean existence check) — say so explicitly rather than guessing at a verdict.

Never promotes a branch, runs SQL, or posts to a work item. Output is a Ready/Not-ready verdict plus, for Not ready, a corrected runbook draft naming the exact blocker.
