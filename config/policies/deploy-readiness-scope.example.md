# Deploy Readiness scope — local policy (example)

Copy to `deploy-readiness-scope.local.md` and fill in for real. This is the shape, not the content.

- Confirm the real tag/state combination that means "ready to ship" (don't assume "Ready to Deploy" is the literal tag text elsewhere — check it).
- Don't hardcode a "staging branch name" across repos — check more than one repo's real branch list first. If they differ (likely), the real design is to discover each item's actual linked PR and read *that PR's* base branch, not assume a name.
- Find the real way a work item links back to its PR in this environment (an artifact-link relation, a description field, a comment) — note where the structured link lives and where a human-authored fallback lives, and cross-check them rather than trusting either alone.
- Confirm the real SQL script naming/structure convention (file name pattern, what statement names the target database, what statement names the object) by reading one real example end to end, not from a style guide someone wrote once.
- Write down which script shapes have a clean existence check (e.g. `CREATE OR ALTER PROCEDURE`) and which don't (e.g. a bare `ALTER TABLE`, a data migration) — the ones that don't should be flagged for manual confirmation, never guessed at.
