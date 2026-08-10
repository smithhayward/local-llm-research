# Failure-record persistence shape

Type: grilling
Status: resolved
Blocked by: 08, 11

## Question

The runner ([Test-runner architecture & execution design](./08-test-runner-architecture.md)) and judging pass ([Judge-invocation mechanics](./11-judge-invocation-mechanics.md)) are both specified to retry-then-skip-and-continue and "mark" failed entries, but no artifact for that mark exists yet. Needs a durable failure artifact or plan-entry status file: what fields does it carry (error category, attempts, timestamps, retryability), where does it live, and how does `--resume` interact with it?

Fold in **D23** while this is open: is `N=3` (ticket 04's default repeated-sample count) CLI-overridable, and is a partial Trial Group — one that lost a sample to a skip-and-continue failure — a valid, usable state, or does the whole trial group get discarded? Same underlying question (what a failed sample leaves behind and how downstream consumers treat it).

## Answer

**Where failure info lives**: on the plan entry itself, inside the materialized run-plan file ([Materialized run-plan schema](./21-materialized-run-plan-schema.md)'s `.state/plans/`) — not a new standalone durable record type under `records/`. The run-plan already has to track per-entry status for `--resume` to work (file-exists = done, never partial); a failure mark is a natural extension of that same status, not corpus data. `records/`'s four sibling directories (ticket 12) stay reserved for machine-created immutable corpus records (Generation/Judgment/Check/Batch) — a failure is run-control bookkeeping, not that.

**Field shape**: each plan entry carries:
- `status`: `"pending" | "done" | "failed"`
- `attempts`: int, incremented per retry
- `last_error`: `{ category, message, timestamp }` — `category` from a small fixed vocabulary aligned with the error classes tickets 08/11 already named (e.g. timeout, model-load-failure, generation-error, judge-parse-error)
- `retryable`: bool — lets a later manual re-run skip entries a circuit breaker already gave up on

**D23a — `N` override**: `N=3` (ticket 04's default) is CLI-overridable per invocation (e.g. `--samples N`), defaulting to 3 when omitted.

**D23b — partial Trial Group validity**: valid and usable as-is. If one sample in a Trial Group fails and the rest succeed, the surviving Generation Records keep their `trial_group_id`/`controls` and are judged/analyzed normally — nothing is discarded. Downstream consumers detect a partial group by counting Generation Records sharing a `trial_group_id` against the plan's expected count; the failed slot's `last_error` (via this ticket's plan-entry shape) documents what's missing.
