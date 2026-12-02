# Quality gate / readiness rubric

Depends on: `work-tracker`, `code-host`, `sql.test`.

The design/soundness judgment for items in Ready (Quality Gate) and Proposed (readiness check). Reasoning-pass only — the "is there a delta worth checking" question is already answered deterministically before this file is read.

> First-draft placeholder — refine the specific thresholds and phrasing once real examples are on hand.

## For a Ready-state item (Quality Gate)

Verdict is **Go**, **Fix first**, or **Ask**:

- Do the files, scripts, and objects it names actually exist?
- Are the acceptance criteria testable, not aspirational?
- Is the design sound against the real SQL objects and models — not just the description?
- Is it already done, in whole or part, somewhere in the repo?
- Are its dependencies actually in place?

**Fix first** and **Ask** are not started — they come back with a drafted comment naming exactly what's missing. Only **Go** starts a delivery.

## For a Proposed-state item (readiness)

Same spirit, lower bar — not "is this buildable right now" but "is this specific enough that someone could start":

- Real requirements and testable criteria, or a concrete list of what's missing.
- One deliverable per item (see `ado-ticket-rules.md`).
- Points/estimate roughly in line with comparable finished work.
- Open questions that would materially change the work are called out, not glossed over.

A sparse Proposed item isn't a failure — it's a numbered list of exactly what to add.
