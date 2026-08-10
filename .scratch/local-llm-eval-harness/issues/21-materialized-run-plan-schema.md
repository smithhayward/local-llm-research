# Materialized run-plan schema

Type: grilling
Status: resolved
Blocked by: 08, 20

## Question

[Test-runner architecture & execution design](./08-test-runner-architecture.md) named the concept — `(model_id, task_id, run_id, trial_group_id, controls)` tuples materialized into `.state/plans/` at invocation start — but never gave a full field-level schema. Needs to be self-contained enough for exact `--resume` replay: does it snapshot task content (or a content hash), resolved sampling/deployment config, and invocation provenance (command/args/timestamp)? What's the file format and per-entry status field (pending/done/failed, tying into ticket 20's failure-record shape)?

## Answer

**File structure**: one JSON file per invocation at `.state/plans/<plan_id>.json` — top-level invocation metadata plus an `entries` array. The whole file is rewritten atomically (temp-file-then-rename, same pattern ticket 08 already established for output records) every time an entry's status changes. Per-entry files under a per-invocation directory were considered and dropped — that granularity only pays off under concurrent writers, which the map's standing single-invocation assumption rules out.

**Top-level (invocation) metadata**:
```json
{
  "plan_id": "<uuid>",
  "created_at": "<ISO 8601>",
  "invocation": { "command": "...", "args": [ "..." ] },
  "entries": [ /* see below */ ]
}
```

**Per-entry schema**:
```json
{
  "model_id": "...",
  "task_id": "...",
  "run_id": "<uuid>",              // pre-assigned at plan time, not at execution time
  "trial_group_id": "<uuid>",
  "controls": { /* ticket 04 shape */ },
  "task_content_hash": "sha256:...",   // hash of the task markdown as of plan materialization
  "sampling_params": { /* fully resolved, concrete values, snapshotted at plan time */ },
  "deployment_config": { /* fully resolved, requested values, snapshotted at plan time */ },
  "status": "pending | done | failed",
  "attempts": 0,
  "last_error": { "category": "...", "message": "...", "timestamp": "..." },
  "retryable": true
}
```

**`run_id` is pre-assigned at plan-materialization time**, not generated on execution — this falls directly out of ticket 08's already-decided "file-exists = done" resume mechanic, which requires the runner to know the expected output filename (which embeds `run_id_short`) *before* attempting the work, in order to check whether it's already done.

**Task snapshotting — hash only, not full content**: `task_content_hash` lets `--resume` detect drift (someone edited the task markdown between initial planning and a later resume) without duplicating potentially-large task content into every plan file.

**Config snapshotting — fully resolved, not a preset reference**: `sampling_params`/`deployment_config` store the concrete values resolved at plan time, not a pointer to "category X's current preset." This guards against preset drift the same way the content hash guards against task drift — a resumed run replays exactly what was originally planned even if the underlying category preset changes in the meantime.

**Status fields** (`status`/`attempts`/`last_error`/`retryable`) are exactly [ticket 20](./20-failure-record-persistence-shape.md)'s decision, applied here as the concrete schema for the plan entry it specified generically.

## Correction (2026-08-09, caught while folding into spec.md)

This ticket's answer above names the file `.state/plans/<plan_id>.json`, but [ticket 12](./12-repo-workspace-folder-layout.md) had already locked the filename convention as `.state/plans/{timestamp}__{plan_id_short}.json` — this ticket didn't re-litigate that, it just wrote an example without cross-checking it. Reconciled in favor of ticket 12's already-established convention (consistent with every other record type's `{timestamp}__..._short}.json` pattern) when amending `spec.md`. The one-file-per-invocation structure and full entries-array schema above are unaffected — only the filename's exact form changes.
