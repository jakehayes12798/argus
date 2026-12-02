# Work-tracker ticket rules — local policy (example)

Copy to `ado-ticket-rules.local.md` and fill in for real. This is the shape, not the content.

## Creating an item

- Does house format/field-standard knowledge already exist as a skill or documented process somewhere? Name it here (e.g. "use the `<skill-name>` skill — it owns field names, classification scheme, and description structure") rather than re-deriving it.
- If no such skill exists, write the real rules inline instead: required fields, classification scheme, description structure.

## Moving an item between states

- Same approach: name an existing skill/process that encodes the real merge/promotion/state-transition gates, or write the real checklist inline if none exists.

## Deterministic scope (for heartbeat's cursor queries)

- Confirm the real state names in your work tracker empirically (query items with no state filter and look at what's actually in use) rather than assuming a textbook Proposed/Ready/Active/Resolved/Closed flow — naming, terminal states, and which states are actually terminal vary by project/process template.
- Name the project (if not the default) and the exact work-item type(s) in scope for each of "every Proposed item," "every Ready item," and "items moving into/through your Resolved-equivalent state."
- Confirm whatever revision/counter field your work tracker exposes (e.g. ADO's `rev`) is returned by the same list/search call already used for scope, so the cursor key needs no extra round-trip.

## Service accounts / attribution quirks

- Note anything a job needs to know about who items get created/commented as (a service account, a specific person who should never be the assignee, etc.) — this is exactly the kind of detail that's real and employer-specific but easy to get wrong silently.
