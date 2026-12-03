# Local policies

Generic standing-orders files (`standing-orders/ado-ticket-rules.md`, `standing-orders/handoff-checklist.md`, ...) describe the *process* Argus follows, in employer-agnostic terms. Where a job needs real, environment-specific detail — exact field names, a classification scheme, a service-account name, or an existing skill/tool that already encodes house rules — that detail lives here instead, in a `*.local.md` file, never committed.

Each generic standing-orders file says, near the top, "if `config/policies/<name>.local.md` exists, read it and apply its specifics in place of this file's generic placeholder." A job with no local policy file for something just uses the generic rules as-is.

## Why point at skills instead of copying their content in

If the real house rules already exist as a maintained skill (`~/.claude/skills/...`), the local policy file should **name that skill** and summarize when to invoke it, not paste its content. Two reasons: the skill is the one place that content gets kept current, and a pasted copy would silently drift out of sync with it. Only inline real content here when there's no existing skill to point at.

## Moving to a new environment

Delete or rewrite the `*.local.md` files for the new employer's actual rules (new field names, a different classification scheme, different or no equivalent skills). Nothing else in the repo needs to change.

## Files here

- `connector-map.local.md` lives one level up, at `config/connector-map.md` (tool bindings — see `docs/capabilities.md`).
- `ado-ticket-rules.local.md` / `.example.md` — real house rules for creating and transitioning work-tracker items.
- `handoff-checklist.local.md` / `.example.md` — real rules for what a Resolved-bound item's handoff must contain.
- `code-host-scope.local.md` / `.example.md` — real org/login and PR scope for Own Open PRs and PR Review Sweep.
- `program-health-scope.local.md` / `.example.md` — real schema, perf gotchas, and query shape for Program Health (every active program, not a curated "critical" subset).
- `daily-sweep-scope.local.md` / `.example.md` — real query shapes for Daily Sweep's error-log and stale-item legs, and why its `mail-chat`/`bi-model` legs are dropped for now.
- `deploy-readiness-scope.local.md` / `.example.md` — real "Ready to Deploy" tag + Resolved-state scope, how a work item's repo/PR is discovered per item (no repo-wide "staging branch" convention exists), and the SQL object-existence-check mechanism.
