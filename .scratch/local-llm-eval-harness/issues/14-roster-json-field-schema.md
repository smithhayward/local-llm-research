# roster.json field-level schema

Type: grilling
Status: resolved
Blocked by: 05, 12

## Question

[Model roster & rotation policy](./05-model-roster-rotation-policy.md) locked in `roster.json`'s purpose and contents (a tier→anchor `model_id` mapping, 4 entries, plus a history log of past anchor changes: timestamp, tier, old `model_id`, new `model_id`, reason), and [Repo/workspace folder layout](./12-repo-workspace-folder-layout.md) locked in its path (`models/roster.json`, alongside `registry.json`). Neither ticket fixed the actual field-level JSON shape.

Resolve:

- Top-level JSON structure (object with named sections vs. something else) — and whether the "current anchor" mapping is its own stored section or simply derived from the latest history entry per tier (avoiding two sources of truth).
- Stable tier identifiers to use as keys/values — the four tiers from [Hardware / model feasibility](./02-hardware-model-feasibility.md) ("7-8B dense", "13-14B dense", "30-32B dense", "Mixtral-class MoE") are prose descriptions, not slugs; this ticket needs to fix the actual tier key strings used in JSON.
- Exact field names and types for each history entry (timestamp format — likely ISO 8601 to match Generation Record convention; old/new model_id field names; reason as free text or controlled vocabulary).
- How the very first anchor assignment per tier is represented in history (is there an "old" value, e.g. `null`, or is the initial assignment not a history event at all?).

## Answer

Two top-level keys — explicit current-state mapping plus an append-only history log, rather than deriving the current mapping from history:

```json
{
  "anchors": {
    "7b_dense": "qwen/qwen3-8b",
    "13b_dense": "...",
    "30b_dense": "...",
    "moe": "..."
  },
  "history": [
    {
      "timestamp": "2026-08-08T00:00:00Z",
      "tier": "7b_dense",
      "old_model_id": null,
      "new_model_id": "qwen/qwen3-8b",
      "reason": "initial anchor"
    }
  ]
}
```

- **`anchors`**: object with exactly the four tier-slug keys below, always all four present (never vacant, per [Model roster & rotation policy](./05-model-roster-rotation-policy.md)). Each value is a `model_id` string matching the registry's primary key ([Metadata schema](./06-metadata-schema.md)).
- **Tier slugs** (stable identifiers, used as both `anchors` keys and history `tier` values — not the prose descriptions from [Hardware / model feasibility](./02-hardware-model-feasibility.md)): `7b_dense`, `13b_dense`, `30b_dense`, `moe`. Size-first, terse, read consistently with `model_id` conventions.
- **`history`**: append-only array. Chosen over deriving the current mapping from the latest history entry per tier — keeps every consumer (including a human skimming the file) able to read current state as a flat mapping without scan/filter logic, at the accepted cost of `anchors` being redundant with the latest matching history entry.
- **History entry fields**:
  - `timestamp` — ISO 8601, matching Generation Record's convention.
  - `tier` — one of the four slugs above.
  - `old_model_id` — string, or `null`.
  - `new_model_id` — string, required.
  - `reason` — free-text string, required.
- **Initial assignment**: every anchor assignment, including the first-ever one per tier, is a history event — the first just has `old_model_id: null`. One uniform code path handles all assignments, no special-casing "is this the first one."
- **No `schema_version` or other top-level metadata field** — stays minimal, consistent with `roster.json`/`registry.json` both being small, hand-edited files.

