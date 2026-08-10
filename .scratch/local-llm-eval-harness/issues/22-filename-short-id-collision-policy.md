# Filename short-ID collision policy

Type: grilling
Status: resolved
Blocked by: 06

## Question

[Metadata schema](./06-metadata-schema.md) defines the Generation Record filename pattern `{timestamp}__{model_id}__{task_id}__{run_id_short}.json`, but `run_id_short` has no defined derivation (how many characters of the `run_id` UUID) or collision-handling rule. What's the truncation length, and what happens if two records in the same directory land on the same short ID (e.g. within the same timestamp second)?

## Answer

**Truncation length**: `run_id_short` is the first 8 hex characters of the `run_id` UUID (e.g. `a3f9c21b`) — matches git's default abbreviated-hash length, ~4.3 billion combinations, stays readable alongside the timestamp/model_id/task_id segments. `run_id` (full) remains the load-bearing reference everywhere records link to each other (Judgment/Check Records reference full `run_id`, never the short form) — the short form exists purely for filename browsability.

**Collision handling**: detected at write time via the existing atomic temp-file-then-rename mechanism (ticket 08) — if the target filename already exists at rename time, fall back to using the full `run_id` in place of the truncated short form for that write. No silent overwrite, no error, no manual intervention required for what's already a statistically rare event (collision requires matching timestamp *and* model_id *and* task_id *and* the 8-char prefix).
