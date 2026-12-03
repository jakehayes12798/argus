# Job catalog

Every job has two halves. The **deterministic step** runs on every due cycle: plain capability calls and comparisons against a stored cursor, no judgment involved. The **reasoning step** runs only when the deterministic step found a real delta, and does its thinking in one batched pass rather than interleaved think-call-think-call cycles.

| Job | Depends on | Deterministic step | Reasoning step (delta-triggered only) | Frequency |
|---|---|---|---|---|
| Proposed-item readiness | `work-tracker` | List Proposed-state items assigned to Jake, diff last-changed timestamp vs cursor | Completeness check against `standing-orders/ado-ticket-rules.md`; draft exact edits needed | Daily |
| Quality Gate & Deliveries | `work-tracker`, `code-host`, `sql.test` | List Ready-state items assigned to Jake, diff last-changed timestamp | Go / Fix first / Ask verdict against the repo, SQL, and models; start delivery on Go | Daily |
| Delivery nudge | (whichever capabilities the active delivery needs) | Check branch/PR activity timestamp and explicit stop-rule conditions | Word a nudge, or escalate to an Ask, never override a stop rule | Every heartbeat, only while a delivery is active |
| PR Review Sweep | `code-host` (+ `work-tracker`/`sql.*` when a PR links a work item) | Diff each queued PR's `updatedAt` / head SHA / comment count vs cursor | Full review against diff/comments/linked item/SQL; Go / Fix / Ask verdict | Reasoning passes, mid-morning and mid-afternoon |
| Own Open PRs | `code-host` | New-comment count, behind-by-commits count, reviewer-requested state, human-approval state, presence of an automated-review clearance on the latest commit | Go / Fix / Ask verdict via the `open-pr-review-check` skill's checks; Go needs nothing further, Fix or Ask drafts a `reviews` entry (console's "Own PRs" section) since no auto-reply/auto-fix is wired — a human applies it, same as every other job | Folded into the daily reasoning pass |
| Resolved Handoff Check | `work-tracker`, `code-host`, `sql.test` | For items assigned to Jake moving to/into a Resolved-equivalent state: gather what actually changed — files, scripts, config/parameter entries | Draft the handoff text, but only to fill a gap the deterministic gather couldn't resolve on its own | Folded into the daily Quality Gate pass |
| Program Health | `sql.prod` | Query the run log for every active program (no curated "critical" subset); compare status/duration against a threshold | Only to phrase an alert when a failure isn't a clean, known error code | Every 2 hours |
| Deploy Readiness | `code-host`, `sql.test`, `sql.prod`, `scheduler` | For each Resolved + "Ready to Deploy" item, discover its real repo/PR (no repo-wide "staging branch" convention exists — see `config/policies/deploy-readiness-scope.local.md`) and check whether its SQL scripts' objects exist on test/prod | Four-point Ready/Not-ready judgment (commits in staging, SQL applied to test not prod, scripts compatible with prod schema, handoff matches the diff) | Daily |
| Daily Sweep | `sql.prod`, `work-tracker` | Pull error-log rows (capped per-program sample, not a full dump) and stale work-tracker items (`mail-chat`/`bi-model` dropped for now — no real queryable signal existed for either; see `config/policies/daily-sweep-scope.local.md`) | Rank and triage in one batched pass; draft follow-up work items against `standing-orders/ado-ticket-rules.md` | Daily |
| Daily Digest | none (reads Argus's own stored history) | — | Summarize the day | Once, end of day |
| Weekly Summary | none | — | Summarize the week | Once, end of week |
| Heartbeat / Housekeeping | all (ping sweep) | Apply pending console actions; refresh cursors for every due job; ping every bound capability and record its status | Flags that a reasoning pass is needed — does no reasoning itself | Every 30 min during the day on weekdays |

**Two different frequencies, don't conflate them.** The "Frequency" column above is how often a *reasoning* pass looks at whatever's been flagged (e.g. "Daily" for the AM reasoning pass). It's separate from `job_state.<jobId>.cadence`, the field `heartbeat.md` §3 actually checks to decide whether to refresh a job's cursor/delta this cycle (`every_heartbeat`, `every_2h`, or `none` for a job with no procedure written yet) — a job can be checked for deltas every 30 minutes while still only being reasoned about once a day.

## Build order

1. Console skeleton + capability bindings + heartbeat (no real jobs yet — this is the plumbing everything else sits on).
2. Proposed-item readiness + Quality Gate & Deliveries + Resolved Handoff Check (`work-tracker` is the highest-value capability to get right first).
3. PR Review Sweep + Own Open PRs.
4. Program Health (cheap, single-capability — a good second smoke test).
5. Daily Digest.
6. Daily Sweep (real scope narrowed to `sql.prod` + `work-tracker`; `mail-chat`/`bi-model` dropped, no real signal existed for either).
7. Weekly Summary + Deploy Readiness — delivery nudges remains explicitly blocked (depends on "a delivery is in flight" tracking, which in turn depends on Quality Gate & Deliveries' "start delivery on Go" mechanism, not yet wired).
