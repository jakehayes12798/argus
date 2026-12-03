# Heartbeat — the deterministic playbook

This is the only file the heartbeat scheduled task reads. It is a fixed checklist, not a conversation: every step below is a plain capability call and a comparison, never a judgment call. If you find yourself about to reason beyond what's written here, stop — that belongs in a reasoning-pass file instead.

## 1. Apply pending console actions

Read `settings/general.mode` first — it gates this whole section, per `standing-orders.md`'s mode definitions:

- **Off**: don't touch `requests` at all this cycle. Leave every pending request exactly as it is.
- **Observe**: apply only requests whose `kind` has no external side effect — today that's `run-job` only (it just triggers Argus's own deterministic/reasoning steps, which separately re-check mode before doing anything external). Every other kind (`post-comment`, `approve-pr`, `create-work-item`, `reply-followup`, and anything else with a real-world effect) stays `pending` untouched — Observe means post or act on nothing, so these simply wait for Live, however long that takes. Don't mark them `failed`; they aren't failing, they're held.
- **Live**: `run-job` requests always apply (no external effect). Any other pending request also needs its own job's per-job override — read `job_state/<jobId>.liveEnabled` for the request's `jobId`; apply it only if that's `true`. A request with `liveEnabled: false` (the default) or no resolvable `jobId` stays `pending`, same as Observe — don't mark it `failed`. For every request that does apply, perform the literal action it names (it was already validated when the console wrote it) and set `status: applied` with a timestamp. If it fails, set `status: failed` and record why — don't retry silently. A `write-work-item-field` request targeting the Handoff Documentation field is never a blind overwrite — read `config/policies/handoff-checklist.md` (and its `.local.md` override)'s merge-into-field mechanics first and follow them exactly (locate the existing "Handoff checklist" heading and merge, never retype the whole field).
  - The request's own `payload` is empty by design — the console queues only `kind`/`refId`/`jobId`, never a frozen copy of the text, so the applying session always reads the *current* `reviews/<refId>` doc rather than a stale snapshot from click-time. For `post-comment`: read that review's `draftComments` field and post it verbatim as the comment (PR review comment or work-item comment, whichever `kind` the review is). For `approve-pr`: submit a GitHub "Approve" review on `reviews/<refId>.prUrl`, no text needed beyond whatever `draftComments` holds as the approval's own comment, if any. If the referenced `reviews/<refId>` doc no longer exists or its `status` is already `closed` (e.g. skipped after the request was queued), don't apply — mark the request `failed` with that reason instead of posting something the drafted context might no longer reflect.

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
- `"none"` — **never** due. Two different reasons land here, and they're not the same kind of gap:
  - Not yet built: no cursor/delta procedure exists for this job yet (or, for a PR job, no real scope is currently defined — see the PR rule below). Today that's `delivery-nudge`, `deploy-readiness`, and `daily-sweep`. Skip these with that specific reason and move on — this is the gap the README's maturity note is about.
  - Permanently `"none"` by design, not a gap: `heartbeat` itself (nothing refreshes its own cursor), `daily-digest` and `weekly-summary` (both run as their own scheduled task on their own cron, with no external capability dependency and nothing for a cursor to track — see `standing-orders/daily-digest.md`), and `pr-review-sweep` (real scope is currently empty — no PR anywhere has a human review-requested; re-enable once that changes). Skip these too, same mechanism, but don't describe them as "not implemented" — they're working exactly as intended.

As of this writing, the jobs with a real procedure below (and `cadence: "every_heartbeat"`) are: `proposed-item-readiness`, `quality-gate-deliveries`, `resolved-handoff-check` (the work-tracker rule), and `own-open-prs` (the PR rule). `program-health` (`cadence: "every_2h"`) has its own rule further down. Do not skip any of these five with "no retrieval procedure" — that reason only applies to the `cadence: "none"` jobs listed above. For a job whose `cadence` is due, also confirm every `dependsOn` capability is currently `bound`, `enabled`, and not `down` before running its rule:

Cursors are never time-window comparisons (`updatedAt` ranges, "stuff since last run") — the ~15-minute cron dispatch jitter makes a window-based check both miss things (a job fires a few minutes late and a delta that landed just before the window opened falls outside it) and double-count things (overlapping windows across two runs). Every cursor below is instead a **state fingerprint**: something that either changed or didn't, independent of exactly when the heartbeat happened to fire.

**Work-tracker items** (Proposed-item readiness, Quality Gate & Deliveries, Resolved Handoff Check): cursor is `{itemId: rev}` for every item currently in the job's scope. The exact scope (which project, which work-item types, which real state name counts as "Proposed"/"Ready"/the Resolved-equivalent) is environment-specific — read it from `config/policies/ado-ticket-rules.md`'s (or its `.local.md` override's) "Deterministic scope" section, never assume a generic Proposed/Ready/Resolved flow without confirming it against real data first. `rev` is the work-tracker's monotonic revision counter, not `ChangedDate` — a revision number can only go up, so it's immune to clock skew and jitter in a way a timestamp comparison isn't.

**Fetch in bounded pages, never one call for the whole scope.** A real scope here runs in the hundreds (546 Proposed items alone, confirmed live) — one call requesting everything at once returns a result too large to reliably hold and diff in-session (confirmed: two real heartbeat runs in a row reported the full-scope fetch as "too large to compare inline" and left the cursor unrefreshed both times — a recurring failure, not a one-off). Page it instead:
  1. Call the search with a bounded `top` (e.g. 100) and no `skip`; diff that page's items against the stored cursor map immediately (same rules as below), before fetching the next page.
  2. Repeat with increasing `skip` until the result's `hasMore` is false.
  3. Track which stored ids you've seen across all pages combined; after the last page, any stored id you never saw this run has left scope.

Diff each item, page by page, as it arrives:
  - An id present today that wasn't in the stored map → new → `needsReasoning: true`, add to `changedIds`.
  - An id whose `rev` increased → changed → `needsReasoning: true`, add to `changedIds`.
  - An id that was in the stored map but wasn't seen in any page this run (moved to a different state, closed, etc.) → just drop it from the cursor; that's not this job's delta to raise.
  - Write the full refreshed `{itemId: rev}` map back as the new cursor regardless of whether anything changed.

**PRs** (PR Review Sweep, Own Open PRs): the exact scope for each (which org, whose PRs count as "own," what counts as a review request) is environment-specific — read it from `config/policies/code-host-scope.md`'s (or its `.local.md` override's) "Deterministic scope" section, never assume a generic "all open PRs" without confirming real volume first. A job with no real scope defined yet (its local policy file says so explicitly) is simply skipped, same as a `cadence: "none"` job — don't invent a fallback scope.

This cursor is two-staged on purpose: computing `headSha`/comment-count/review-state per PR needs several extra calls each, so never do that for every PR in scope every cycle — that gets expensive fast once scope is more than a handful of PRs. Instead:
  1. One cheap list/search call returns every in-scope PR's `updated_at` (or equivalent "last touched" field) in a single round-trip. Cursor stage one is `{prId: updatedAt}`.
  2. Compare against the stored stage-one map: a PR that's new, or whose `updatedAt` moved, is the only kind that gets the expensive per-PR hydration (`headSha`, `humanCommentCount` — non-bot authors only, excluding known automated logins like CI bots, dependabot, the Codex/automated-review account — and `reviewStateHash`, a cheap hash of each reviewer's current state). Store that as stage two: `{prId: {headSha, humanCommentCount, reviewStateHash}}`.
  3. Only a PR that got hydrated this cycle can trigger a delta, and only if its hydrated values actually differ from last time it was hydrated (a PR can have `updatedAt` bump from something irrelevant, e.g. a label change) — `headSha` changed, `humanCommentCount` increased, or `reviewStateHash` changed.
  4. Write both stage maps back for every PR still in scope regardless of whether anything changed; a PR no longer in scope (merged/closed) drops from both.

**Program Health**: no cursor at all, and no curated program list — scope is every program `IsActive = 1` marks active, full stop (Jake's explicit call: he wants visibility into everything, not a hand-picked subset that hides whatever didn't make the cut). "Did it change" isn't the relevant question here either; this is a live threshold check every time it's due, let its own cadence (every 2h) decide when that is. Real query shape, schema, and a real perf gotcha (one query shape times out against the live run-log view, another doesn't) are in `config/policies/program-health-scope.local.md` — read it before running this, don't reconstruct the queries from memory.

**This whole procedure is bookkeeping, not judgment — do not defer it or skip it as "too complex for this pass."** It failed to execute on real runs twice already with a "fetch 1000 rows, then group them by program in-session" design (recorded, don't repeat it): both times the session had the query results in hand and still bailed out with "must be grouped by program in-session, which was not done this run," despite an earlier, maximally explicit rewrite of this exact section. A windowed SQL alternative (`ROW_NUMBER() OVER (PARTITION BY ProgramID ...)`) was also tried and confirmed to time out against the view for the same reason the original gotcha describes. **The fix was structural, not more emphatic wording**: there is no "fetch everything, then group/filter it yourself" step anymore. There is no judgment call anywhere in the steps below — every one is a literal, mechanical, repeated action:

  1. Query 1: every active program's id/name/**Program_Type** (tiny, cheap) — call it `activePrograms`. `Program_Type` is needed for step 3b below.
  2. Query 3 (stuck-run check): a separate, already-6h-filtered query for runs with no end time — call it `stuckRuns`.
  3. For **each** program in `activePrograms` (loop over all of them, one at a time):
     a. Run the per-program query from `program-health-scope.local.md` with this program's id: `SELECT TOP 3 ID, StartDate, EndDate, Log_Status FROM vw_Program_Execution WHERE ProgramID = <id> ORDER BY StartDate DESC`. This already returns exactly this program's last (up to) 3 runs, pre-sorted — nothing to filter or group, just read the rows you got back. `ID` is the execution's own id, needed for step 3c below.
     b. Apply the three thresholds from `health-checks.md` to those (at most 3) rows: is row 1 (if any) `Log_Status = 'F'`? Are 2 of the (up to 3) rows `Log_Status = 'F'`? Does this program's id appear anywhere in `stuckRuns` — **and** is its `Program_Type` not one of the known always-on service types (`API`, `ASP.NET`, `.NET MCP`, `blazor web app` — see the local policy file)? Skip the stuck check entirely for those types.
     c. If the first threshold (latest run failed) tripped, run the one extra error-sample query from `program-health-scope.local.md` against that run's `ID` and store the result (truncated) as `sampleError`. Skip this for every program that isn't currently flagged failing — it's one extra query per failing program, not per program.
     d. Write one `programs/<ProgramID>` doc now, before moving to the next program: `{name, programType, status: ok|failing|stuck, lastCheckedAt: now, trippedThresholds: [...], sampleError}` (`sampleError` omitted/null unless step 3c ran).
  4. No `needsReasoning`/`changedIds` here — a tripped threshold is itself the signal; Daily Sweep's Triage judgment section (`health-checks.md`) phrases anything that needs explaining, it doesn't wait on a reasoning-pass cursor like the other jobs.

**First-ever run for any job** (no stored cursor yet): write the full in-scope map as the new baseline cursor, exactly as any other run would — but do **not** set `needsReasoning` or populate `changedIds` from it. A pre-existing backlog isn't a delta; it was simply never tracked before today, and treating hundreds of old items as "new" would hand the next reasoning pass an unreasonable, expensive pile with no real signal in it. Reasoning starts catching genuine deltas from the *next* cycle onward, once there's a real prior baseline to diff against. This does need explicit handling, not just "an empty map makes everything look new" — check for a missing/empty stored cursor explicitly and skip the flagging step on that specific run.

**Efficiency note**: always write `changedIds` (the specific ids that triggered the delta), not just the boolean. The reasoning pass that picks this up should re-examine only those ids, not re-fetch and re-read the job's entire scope.

If `needsReasoning` is set true by the above, leave it set for the next reasoning-pass session to pick up and clear.

## 4. Prune and refresh

- Delete `runs` entries older than ~90 days.
- Refresh `scheduledTasksCache` from `list_scheduled_tasks` (one cheap call).
- Write a `runs` entry for this heartbeat itself: what was applied, what was pinged, which jobs got flagged, nothing more. Include `modelUsed` and `toolCallCount` (a plain count of every tool call this run made, pings included) — not a token count (no session can see its own real token cost), but a cheap, honest proxy for relative cost between runs, visible in the console's History tab.
