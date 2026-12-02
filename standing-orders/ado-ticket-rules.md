# Work-tracker ticket rules

House rules for creating and moving work-tracker items. Read by Proposed-item readiness, Quality Gate & Deliveries, and Daily Sweep's work-item drafts. This file absorbs what used to be two separate slash-command skills — creation format/classification, and state-transition policy — because both are checklist-shaped, not judgment-shaped, almost all of the time.

**If `config/policies/ado-ticket-rules.local.md` exists, read it first and follow it in place of the generic placeholder checklist below** — it holds this environment's real house rules (field names, classification scheme, and which locally available skill or process owns the real procedure) **and the real "Deterministic scope" section** (exact project, work-item types, and state names heartbeat's cursor queries use for "every Proposed item" / "every Ready item" / items moving into the Resolved-equivalent state). The checklist below is the generic fallback for an environment with no local policy file yet.

## Creating an item (format)

- [ ] Required fields present (describe the house-standard field set here once confirmed).
- [ ] One deliverable per item — if the description names more than one, it should be split, not flagged as fine.
- [ ] Portfolio classification set from the lookup table below, not left blank or guessed per-item.
- [ ] Points/estimate in line with similarly-scoped finished work, where comparable history exists.

### Portfolio classification lookup

(Placeholder — fill in the real Run/Grow/Transform, or equivalent, classification rules here.)

## Moving an item between states

State transitions are a checklist, not a conversation — most of this should resolve without reasoning:

- [ ] Proposed → Ready: requirements are concrete enough to build from; acceptance criteria are testable; no open question that would change the work.
- [ ] Ready → Resolved: see `handoff-checklist.md` — a Resolved-bound item needs its handoff documented, not just its code merged.
- [ ] Anything → Resolved while an open blocking dependency exists: hold, don't pass.

Escalate to reasoning only when a transition's checklist can't be resolved by a plain field/state check — e.g. a genuinely ambiguous classification, or a requirement that's arguably but not clearly complete.

## Deterministic scope (for heartbeat's cursor queries)

(Placeholder — confirm real state names against actual work-tracker data before wiring any cursor query; see `config/policies/ado-ticket-rules.example.md` for how.)
