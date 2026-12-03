# Daily Sweep

Read by the once-daily Daily Sweep reasoning session. Real scope today is **sql.prod (error-log rows) + work-tracker (stale items)** only — `mail-chat` and `bi-model` are deliberately dropped for now; see `config/policies/daily-sweep-scope.local.md` for exactly why (both are real, confirmed limitations, not oversights). Don't add either capability back in without first confirming a real signal exists for it.

This job is a full, once-a-day pull-then-triage, not a cursor/delta job like the heartbeat-driven ones — there's no prior-run comparison here, just "what does today's data say."

## Deterministic pull

Read `config/policies/daily-sweep-scope.local.md` for the exact query shapes (both confirmed live — don't reconstruct from memory, the SQL has a real volume gotcha and the ADO call has a real macro-syntax gotcha):

1. **Error-log rows** (`sql.prod`): per-program failure counts for the last 24h, plus a capped sample (top 5 most recent per program) of real `Message`/`Exception` text.
2. **Stale work items** (`work-tracker`): `Active`/`Testing` items in `Change Request`/`Story`/`QA Story` whose `ChangedDate` is more than 14 days old.

## Triage judgment

- **Error-log rows**: group the sample by apparent cause, not by program alone — one program can have several distinct real problems. State the real failure count per program (from the volume query) alongside however many distinct causes the sample shows, so "501 failures" doesn't read as 501 separate problems when it's actually 3. Don't invent a root cause from a stack trace/exception dump alone — if the `Exception`/`Message` text doesn't make the cause obvious, say what's known and what isn't, per `standing-orders/health-checks.md`'s same principle.
- **Stale items**: a stale item isn't automatically a problem — some are legitimately blocked on something external (another team, a vendor, a scheduled deploy window). Where the item's own `Tags` or recent comments explain the wait, say so rather than flagging it as neglected. Where nothing explains it, that's the real signal worth surfacing.
- Rank by apparent severity/impact, not by raw count — a program failing on every single order (operationally urgent) outranks a stale documentation-only Story, regardless of which has a bigger number attached.

## Drafting follow-up work items

Daily Sweep may draft a **new** work item (never edit an existing one directly) when triage surfaces something that genuinely needs tracked follow-up — a recurring error with no existing ticket, a stale item with no explanation that's been silent long enough to need an owner's attention. Before drafting:

- Check the item doesn't already exist (search `work-tracker` for a matching open item first — don't draft a duplicate).
- Invoke the **`it-ado-work-items`** skill for format/RGT classification, per `config/policies/ado-ticket-rules.md` — never reimplement that logic here.
- Write the draft as a `requests` doc (`kind: 'create-work-item'`), never create it directly — per `standing-orders.md`, every externally-visible write needs per-item human approval first, work-item creation included.

## Write-up

Write one `findings` doc per genuinely distinct issue (not one per raw row) at severity ranked per above. Daily Sweep's output feeds into the same day's Daily Digest — keep each finding's text standalone and skimmable, since the digest will likely just surface a one-line pointer to it rather than re-explaining it.
