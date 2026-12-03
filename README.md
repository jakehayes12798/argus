# Argus

A personal, always-on dev lead: reviews pull requests, keeps a work tracker honest, watches production programs, and tells you what actually needs you — built to be cheap to run and to move with you between employers.

Argus is a Claude Artifact console (the thing you look at) plus a handful of locally scheduled Claude Code sessions (the thing that does the work). The split that makes it affordable: every job separates a **deterministic retrieval step** (plain tool calls — list PRs, query a run log, diff timestamps — no reasoning, no LLM judgment) from a **reasoning step** (review verdicts, triage, quality-gate calls) that only runs when the deterministic step actually found something new.

## Why this exists

A coworker built a similar system ("Foreman") that reasons about *everything* on a 15-minute-to-hourly timer, including "did anything change." That turned out expensive enough to burn through a full usage allotment in under a day. Argus exists to get the same outcome — nothing falls through the cracks, nothing needs babysitting — without that cost.

## How it's organized

- **`docs/`** — the capability vocabulary and job catalog: what Argus knows how to do, written in employer-agnostic terms.
- **`standing-orders/`** — the plain-English instructions each scheduled session reads. These are *templates*: capability names only, never literal tool names.
- **`config/connector-map.example.md`** — a placeholder showing how to bind Argus's abstract capabilities (`code-host`, `work-tracker`, `sql.prod`, ...) to whatever tools actually exist in your environment. Your real binding (`config/connector-map.md`) is local-only and gitignored — it's the one file that's allowed to know your employer's tool names, and it's the only thing that changes if you ever move employers.

## Portability

Nothing in this repo should ever name a specific company, GitHub org, or MCP server. If you find yourself writing `mcp__SomeCompany__github-*` anywhere outside `config/connector-map.md`, that's a bug — fix it by routing through a capability name instead.

## Status

Argus is an evolving build-out, not a claim that every catalogued job already runs. `docs/job-catalog.md` is the roadmap as well as the spec — a job with `cadence: "none"` in `standing-orders/heartbeat.md` isn't necessarily a gap: some are jobs whose procedure isn't written yet (a real gap), others are `"none"` permanently by design (a job that runs on its own schedule with no heartbeat-tracked cursor at all, like Daily Digest). `heartbeat.md` spells out which is which for every job currently `"none"`; update it alongside the catalog and console whenever a job's readiness changes. See the plan this was built from for the full architecture, job catalog, and build order.

## Working on Argus

1. Read `docs/capabilities.md` and `docs/job-catalog.md` first.
2. Read `standing-orders/heartbeat.md` before touching any cursor or cadence behavior.
3. Confirm the real environment scope in the relevant `config/policies/*.local.md` file — never infer scope from the generic `.example.md` template.
4. Keep the console's job catalog, `docs/job-catalog.md`, and the standing-orders files consistent whenever a job changes.
5. Prefer Observe mode while validating a new integration; only flip a job's `liveEnabled` once its real-world actions have been reviewed.
