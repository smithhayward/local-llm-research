# Metadata schema

Type: grilling
Status: resolved
Blocked by: 01

## Question

Given what LM Studio actually exposes ([LM Studio API/CLI capabilities](./01-lm-studio-api-capabilities.md)), what's the exact structured schema for:

- Per-model metadata (e.g. params, quantization, architecture family, context length, license, file size)
- Per-run metadata (e.g. sampling params used, timestamp, hardware state, prompt/suite version, judge used)

These terms should also feed the project's domain glossary (`CONTEXT.md`) per `docs/agents/domain.md`.

## Answer

Three record types, all flat JSON, no referential-integrity dependence between them:

### Model registry record (one per LM Studio model key/variant, flat — not base-model/variant nested, to match how LM Studio itself addresses models)

```json
{
  "model_id": "qwen/qwen3-30b-a3b-q4_k_m",   // = LM Studio's own key, primary key
  "base_model_id": "qwen3-30b-a3b",           // auto-derived from model_id by convention
  "base_model_id_source": "auto | manual",    // manual override escape hatch
  "publisher": "...",                          // auto (LM Studio API)
  "architecture": "...",                       // auto
  "architecture_type": "dense | moe",          // auto-derived from params_string shape (has "-AxB" suffix or not)
  "format": "gguf | mlx",                      // auto
  "quantization": { "name": "Q4_K_M", "bits_per_weight": 4.8 },  // auto
  "size_bytes": 0,                              // auto
  "total_params_string": "30B",                 // auto-parsed from LM Studio's params_string
  "active_params_string": "3B",                  // auto-parsed; dense models mirror total_params_string (100% active), not null
  "params_source": "auto | manual",              // manual override escape hatch, same pattern as base_model_id
  "max_context_length": 0,                        // auto
  "capabilities": { "vision": false, "tool_use": true, "reasoning": false },  // auto
  "license": "...",                                // MANUAL — the only field with no automatic source anywhere in LM Studio
  "notes": "..."                                    // optional free text
}
```
Stored as a single registry file (`models/registry.json`, an array of these records) rather than one file per model — small, hand-edited occasionally, easier to diff as one file. `release_date` and `fine_tune_of`/lineage are explicitly **not** included now — earmarked as likely future additions once a specific comparison need surfaces, per the "stay minimal, add later" call. Deliberately excludes benchmark/leaderboard scores and other factuality-oriented metadata — this harness prioritizes reasoning, coherence, cohesion, and semantic capability over factual-recall benchmarking (stated preference, now also recorded in the map's Notes).

### Generation record (immutable, one JSON file per run — the model's output plus everything needed to reproduce/interpret it)

```json
{
  "run_id": "<uuid>",                    // canonical id; judgments link back to this
  "run_kind": "core-suite | ad-hoc",
  "timestamp": "<ISO 8601>",
  "task": {
    "task_id": "...",                    // governed taxonomy id (core-suite) or free-text slug (ad-hoc)
    "suite_version": "... | ad-hoc"
  },
  "description": "...",                  // ad-hoc only, free text
  "model": { /* full denormalized snapshot of the registry record as of run time */ },
  "sampling_params": { /* shape defined by the sampling/determinism policy ticket */ },
  "deployment_config": {                 // REQUIRED on every core-suite run (optional on ad-hoc) — two runs of the same model at different offload settings aren't comparable
    "gpu_offload": "max | off | <0-1 fraction>",   // dense models, from `lms load --gpu` — not confirmed readable back via REST, may need to be echoed from what the test-runner requested rather than read from the API (verify empirically in ticket 08)
    "moe_expert_offload": true,           // MoE only — "Force Model Expert Weights onto CPU"; same read-back caveat as gpu_offload
    "context_length_used": 0,              // auto, from loaded-instance config
    "eval_batch_size": 0,                   // auto
    "parallel": 0,                           // auto
    "flash_attention": true,                  // auto
    "offload_kv_cache_to_gpu": true,           // auto
    "num_experts_per_token": 0                  // auto; renamed from LM Studio's `num_experts` to distinguish routing config from the registry's total-expert count
  },
  "prompt": "...",
  "response": "...",
  "performance": { "tokens_per_second": 0, "time_to_first_token": 0, "generation_time": 0, "total_output_tokens": 0, "stop_reason": "..." },  // auto, free from the API response
  "engine": { "engine_name": "...", "engine_version": "..." }  // auto
}
```
Filename on disk: `{timestamp}__{model_id}__{task_id}__{run_id_short}.json` — human-browsable/sortable/greppable; `run_id` stays the load-bearing reference so filename changes never break links.

### Judgment record (separate file, one-to-many per generation, linked by `run_id` — supports the tiered local+cloud judge design without mutating history)

```json
{
  "judgment_id": "<uuid>",
  "run_id": "<links to the generation record>",
  "timestamp": "<ISO 8601>",
  "judge": { "tier": "local | cloud", "model_id": "..." },
  "score": "...",       // shape defined by the judge rubric & calibration ticket
  "rationale": "..."    // shape defined by the judge rubric & calibration ticket
}
```

**Design principles locked in**: flat model records (matches LM Studio's own addressing, no invented base/variant hierarchy); registry as editable source of truth + denormalized snapshot embedded in every run (runs are self-contained, immune to registry drift, no referential integrity required); generation and judgment as separate linked artifacts (fits 1-to-many tiered judging, keeps generation records truly immutable); `run_kind` as an explicit field (not a sentinel value) so core-suite vs. ad-hoc data can be cleanly segmented in later analysis; `deployment_config` split out from `performance`/`engine` and required on core-suite runs, since offload settings materially affect both speed and (per the hardware-feasibility research) output quality/behavior.

**Open gap carried to ticket 08 (test-runner architecture)**: whether `gpu_offload` and `moe_expert_offload` can actually be read back from the API after loading, or must be recorded from what was requested — verify empirically, don't assume.

**Amendment (2026-08-08)**: resolving the sampling/determinism policy ticket added two top-level fields to the Generation Record, siblings of `sampling_params`: `trial_group_id` (uuid, shared by Generation Records that differ by exactly one deliberately-controlled factor — e.g. repeated-sample variance or a fixed-vs-as-recommended comparison) and `controls` (a map naming what's varied and its value, e.g. `{"sample_index": 2}`). Every core-suite run is part of a trial group by design (default N=3 samples/task); ad-hoc runs may use it but aren't required to. See [Sampling / determinism policy](./04-sampling-determinism-policy.md) for the full mechanism and the finalized `sampling_params` shape.

**Amendment (2026-08-08)**: resolving [Judge rubric & calibration design](./07-judge-rubric-calibration.md) finalized the Judgment Record's `score`/`rationale` shapes (deferred above) and added a fourth record type:

- `score` is now `{ reasoning, coherence, semantic_capability, intent_adherence }` (1-5 integer Likert each, dimension set per ticket 07's amendment to ticket 03) plus a computed `overall` (weighted average, weights from the owning batch, materialized on the record rather than recomputed).
- `rationale` stays a single free-text string (holistic, not per-dimension).
- Judgment Record gains `failure_modes: []`, values from a controlled, frictionlessly-growable vocabulary — empty array when nothing notable.
- **New Batch record** (`{ batch_id, created_at, cloud_sampling: { strategy, ...params }, weights, notes }`): holds per-batch config for cloud-judge sampling strategy and dimension weighting, both of which turned out to be "depends on the test's purpose" rather than fixed policy. Generation Record gains a sibling `batch_id` field referencing it.

See ticket 07 for the full rationale and the Batch record's default values. File location/naming for `batch.json` (and the rubric/failure-mode-vocabulary content files it implies) is deferred to the repo-layout fog item on the map, same open status as `roster.json`'s file shape.

**Amendment (2026-08-08)**: resolving [Programmatic scoring mechanics for checkable categories](./09-programmatic-scoring-mechanics.md) added a fifth record type:

- **Check Record** (`{ check_id, run_id, timestamp, checks: [{ name, passed, detail, failure_mode }], all_passed }`) — one per Generation Record whose task declares at least one programmatic check (Constrained instruction-following, Multi-step reasoning), linked by `run_id` like a Judgment Record but judge-agnostic (no `judge` field — a deterministic check has no judge identity). `all_passed` is a materialized aggregate, same derived-field pattern as Judgment Record's `overall`. `failure_mode` on a failed check draws from the same controlled vocabulary as Judgment Record's `failure_modes` — no separate list.

See ticket 09 for the full rationale, the per-category check mechanics, and why this is a separate record type rather than a field on Judgment Record.

## Amendment (2026-08-09)

Reviewing this ticket's schema against a spec-readiness pass surfaced two small gaps, both fixed in place rather than via a new ticket since neither changes a decision already made, only fills a gap in how it was recorded:

- **`architecture_type` gains an `architecture_type_source: "auto" | "manual"` field**, matching the escape-hatch pattern already used for `base_model_id_source` and `params_source`. `architecture_type` is derived the same way those are (auto-parsed from `params_string`'s shape) and needs the same manual-override path for the case where that shape doesn't parse cleanly — there was no principled reason it was left without one.
- **`performance` fields are passed through as returned by the LM Studio API, not synthesized** — a field LM Studio omits from a given response is recorded as absent/`null` on the Generation Record rather than defaulted to `0` or fabricated. The placeholder `0` values in this ticket's example JSON are illustrative, not a claim that every field is always populated.

`CONTEXT.md`'s Architecture Type entry is updated to mention the override, matching Base Model ID's existing phrasing.

## Amendment (2026-08-09)

Resolving [`schema_version` on the four event record types](./29-schema-version-field.md) adds a `schema_version` field (flat integer, starting at `1`) to each of the four record types defined/amended above: Generation, Judgment, Check, and Batch. Each type's version is independent — bumped only on a breaking change to that specific type's shape (field removed, renamed, retyped, or newly made required), never on purely additive optional fields. `registry.json`/`roster.json` are explicitly excluded, unchanged from ticket 14's existing decision. See ticket 29 for the full rationale.

## Amendment (2026-08-09)

Resolving [Filename short-ID collision policy](./22-filename-short-id-collision-policy.md) pins down the Generation Record filename's `run_id_short` segment: the first 8 hex characters of `run_id`. On a write-time collision, the filename falls back to the full `run_id` for that write (detected via the existing atomic temp-file-then-rename mechanism). See ticket 22 for the full rationale.

## Amendment (2026-08-09)

Resolving [Local judge selection + rubric/failure-vocab versioning](./24-local-judge-selection-rubric-versioning.md) adds two fields to the Judgment Record: `rubric_version` and `failure_vocab_version` (separate flat integers, each bumped on any edit to `judging/rubric.md`/`judging/failure-modes.md` respectively — not just breaking changes, since even a wording tweak can change how a judge scores). See ticket 24 for the full rationale.

## Amendment (2026-08-09)

Resolving [Check-execution errors vs. failed checks](./25-check-errors-vs-failed-checks.md) adds an `errored: bool` field to each Check Record entry (sibling to `passed`), for the rare case where a check's own execution throws an unexpected exception rather than running to a pass/fail determination. When `errored: true`: `passed` is `null`, `detail` holds `{error_message}` in place of `{expected, actual}`, and `failure_mode` isn't set. `all_passed` is `false` if any entry errored. See ticket 25 for the full rationale.
