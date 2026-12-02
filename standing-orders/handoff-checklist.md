# Resolved handoff checklist

What the handoff documentation must cover before a work-tracker item can sit in a Resolved-equivalent state. Read by the Resolved Handoff Check job.

**If `config/policies/handoff-checklist.local.md` exists, read it first and follow it in place of the generic placeholder checklist below** — it holds this environment's real field name, evidence rules, and which locally available skill owns the actual write-up. The checklist below is the generic fallback for an environment with no local policy file yet.

## Gather deterministically (no reasoning needed)

- [ ] Which repo(s) and files changed, from the linked PR's diff.
- [ ] Whether any SQL script was added, and if so, whether it's been applied on test.
- [ ] Whether any config/parameter entry changed.
- [ ] Whether a scheduled job/event was added, removed, or changed.

## Draft only where the gather leaves a gap

If every box above has a clean, unambiguous answer, assemble the handoff text directly from them — no reasoning pass needed. Only fall back to judgment when something's genuinely unclear (e.g., a SQL script exists but it's not obvious whether it's a true schema change or a one-time data fix) — and say plainly what's unclear rather than guessing.
