# Heartbeat — the deterministic playbook

This is the only file the heartbeat scheduled task reads. It is a fixed checklist, not a conversation: every step below is a plain capability call and a comparison, never a judgment call. If you find yourself about to reason beyond what's written here, stop — that belongs in a reasoning-pass file instead.

## 1. Apply pending console actions

Read `settings/general.mode` first — it gates this whole section, per `standing-orders.md`'s mode definitions:

- **Off**: don't touch `requests` at all this cycle. Leave every pending request exactly as it is.
- **Observe**: apply only requests whose `kind` has no external side effect — today that's `run-job` only (it just triggers Argus's own deterministic/reasoning steps, which separately re-check mode before doing anything external). Every other kind (`post-comment`, `approve-pr`, `create-work-item`, `reply-followup`, and anything else with a real-world effect) stays `pending` untouched — Observe means post or act on nothing, so these simply wait for Live, however long that takes. Don't mark them `failed`; they aren't failing, they're held.
- **Live**: `run-job` requests always apply (no external effect). Any other pending request also needs its own job's per-job override — read `job_state/<jobId>.liveEnabled` for the request's `jobId`; apply it only if that's `true`. A request with `liveEnabled: false` (the default) or no resolvable `jobId` stays `pending`, same as Observe — don't mark it `failed`. For every request that does apply, perform the literal action it names (it was already validated when the console wrote it) and set `status: applied` with a timestamp. If it fails, set `status: failed` and record why — don't retry silently. A `write-work-item-field` request targeting the Handoff Documentation field is never a blind overwrite — read `config/policies/handoff-checklist.md` (and its `.local.md` override)'s merge-into-field mechanics first and follow them exactly (locate the existing "Handoff checklist" heading and merge, never retype the whole field).

## 2. Ping every bound, enabled capability

- For each capability in `capabilityMap` with `status: bound` AND `enabled` not `false`, call its `pingTool` (or cheapest equivalent read, e.g. a trivial `SELECT 1` for a SQL capability, a "list my repos" call for a code host).
- Write the result to `connectorStatus`: `ok` on success, `down` on error/timeout, with `lastError` and `lastCheckedAt` set either way.
- On a transition into `down`, open (or refresh) a `degraded-capability` finding naming the capability and which jobs it affects (`job_state` entries listing it in `dependsOn`). On a transition back to `ok`, close that finding.
- A capability with `status: unbound` is not pinged — leave `connectorStatus` for it as `unbound`, not `unknown`/`down`.
- A capability with `status: bound` but `enabled: false` is not pinged either — write `connectorStatus: disabled` and clear `lastError` (it isn't failing, it's off). The binding itself (`toolPrefix`, `pingTool`, `provider`) stays untouched, so re-enabling it needs no reconfiguration.

## 3. Refresh cursors and flag deltas

Every `job_state` doc carries a `cadence` field — this is the only thing that decides whether this section touches a given job this cycle, so check it fresh every run, never from memory of a prior run's conclusion:

- `"every_heartbeat"` — due every cycle this section runs.
- `"every_2h"` — due if `lastRunAt` is null or at least ~110 minutes have passed (small buffer under 2h for dispatch jitter).
- `"none"` — **never** due. No cursor/delta procedure exists for this job yet; skip it with reason "no retrieval procedure implemented yet" and move on. Today that's `delivery-nudge`, `deploy-readiness`, `daily-sweep`, `daily-digest`, `weekly-summary`, `heartbeat` itself.

As of this writing, the jobs with a real procedure below (and `cadence: "every_heartbeat"`) are: `proposed-item-readiness`, `quality-gate-deliveries`, `resolved-handoff-check` (the work-tracker rule), and `pr-review-sweep`, `own-open-prs` (the PR rule). `critical-program-health` (`cadence: "every_2h"`) has its own rule further down. Do not skip any of these five with "no retrieval procedure" — that reason only applies to the `cadence: "none"` jobs listed above. For a job whose `cadence` is due, also confirm every `dependsOn` capability is currently `bound`, `enabled`, and not `down` before running its rule:

Cursors are never time-window comparisons (`updatedAt` ranges, "stuff since last run") — the ~15-minute cron dispatch jitter makes a window-based check both miss things (a job fires a few minutes late and a delta that landed just before the window opened falls outside it) and double-count things (overlapping windows across two runs). Every cursor below is instead a **state fingerprint**: something that either changed or didn't, independent of exactly when the heartbeat happened to fire.

**Work-tracker items** (Proposed-item readiness, Quality Gate & Deliveries, Resolved Handoff Check): cursor is `{itemId: rev}` for every item currently in the job's scope. The exact scope (which project, which work-item types, which real state name counts as "Proposed"/"Ready"/the Resolved-equivalent) is environment-specific — read it from `config/policies/ado-ticket-rules.md`'s (or its `.local.md` override's) "Deterministic scope" section, never assume a generic Proposed/Ready/Resolved flow without confirming it against real data first. `rev` is the work-tracker's monotonic revision counter, not `ChangedDate` — a revision number can only go up, so it's immune to clock skew and jitter in a way a timestamp comparison isn't. Compare today's scope against the stored map:
  - An id present today that wasn't in the stored map → new → `needsReasoning: true`, add to `changedIds`.
  - An id whose `rev` increased → changed → `needsReasoning: true`, add to `changedIds`.
  - An id that was in the stored map but isn't in today's scope (moved to a different state, closed, etc.) → just drop it from the cursor; that's not this job's delta to raise.
  - Write the full refreshed `{itemId: rev}` map back as the new cursor regardless of whether anything changed.

**PRs** (PR Review Sweep, Own Open PRs): cursor is `{prId: {headSha, humanCommentCount, reviewStateHash}}` per open PR in scope. `humanCommentCount` counts only comments from non-bot authors — exclude known automated logins (CI bots, dependabot, the Codex/automated-review account) by login pattern before counting, so a bot-only status comment never trips a delta on its own. `reviewStateHash` is a cheap hash of each reviewer's current state (approved/changes-requested/commented/pending) so a review-state flip is caught even with no new comment. Compare per PR:
  - `headSha` changed → code changed → delta.
  - `humanCommentCount` increased → delta.
  - `reviewStateHash` changed → delta.
  - Otherwise → no delta; still refresh the stored values (they may be unchanged, which is fine).
  - A PR no longer in scope (merged/closed) drops from the cursor the same way as above.

**Critical Program Health**: no cursor at all. It's already a cheap, single live threshold query every cycle per the job catalog — "did it change" isn't the relevant question, so skip delta-detection for this job entirely and let its own cadence (every 2h) decide when it runs.

**First-ever run for any job** (no stored cursor yet): write the full in-scope map as the new baseline cursor, exactly as any other run would — but do **not** set `needsReasoning` or populate `changedIds` from it. A pre-existing backlog isn't a delta; it was simply never tracked before today, and treating hundreds of old items as "new" would hand the next reasoning pass an unreasonable, expensive pile with no real signal in it. Reasoning starts catching genuine deltas from the *next* cycle onward, once there's a real prior baseline to diff against. This does need explicit handling, not just "an empty map makes everything look new" — check for a missing/empty stored cursor explicitly and skip the flagging step on that specific run.

**Efficiency note**: always write `changedIds` (the specific ids that triggered the delta), not just the boolean. The reasoning pass that picks this up should re-examine only those ids, not re-fetch and re-read the job's entire scope.

If `needsReasoning` is set true by the above, leave it set for the next reasoning-pass session to pick up and clear.

## 4. Prune and refresh

- Delete `runs` entries older than ~90 days.
- Refresh `scheduledTasksCache` from `list_scheduled_tasks` (one cheap call).
- Write a `runs` entry for this heartbeat itself: what was applied, what was pinged, which jobs got flagged, nothing more. Include `modelUsed` and `toolCallCount` (a plain count of every tool call this run made, pings included) — not a token count (no session can see its own real token cost), but a cheap, honest proxy for relative cost between runs, visible in the console's History tab.
