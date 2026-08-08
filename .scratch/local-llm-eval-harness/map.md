# Local LLM Evaluation Harness Spec

## Destination

A spec for a hybrid, semi-automated local-LLM evaluation system: a core task suite (fixed, comparable across models) plus a lightweight ad-hoc logging convention; a test-runner design that automates LM Studio's local OpenAI-compatible API across models; hybrid scoring (programmatic where checkable, tiered LLM-as-judge otherwise — strongest local model as default judge, cloud spot-checks to calibrate); structured per-model metadata (params, quantization, architecture family, context length) captured alongside every run; raw run artifacts as flat JSON (git-diffable source of truth) with a swappable query/index layer (SQLite to start). This is a spec only — implementation happens in a later effort.

## Notes

- Domain: single-context repo. Consult `CONTEXT.md` (root) and `docs/adr/` before exploring, per `docs/agents/domain.md` — these are created lazily as terms/decisions resolve, so don't flag their absence.
- HITL tickets: use `/grilling` (and `/domain-modeling` for terminology/schema work).
- AFK tickets: use `/research`.
- Hardware: AMD Ryzen 9 5900XT (16-core), 128GB DDR4 RAM @2667MHz, Nvidia RTX 3080 10GB VRAM, 2+TB NVMe, LM Studio as the local runtime.
- Standing preference: don't over-architect storage. Flat JSON run artifacts are the canonical source of truth; the query/index layer (SQLite by default) is swappable — Postgres-in-Docker or anything else later is fine without redesigning the source data.
- Standing preference: judge cost isn't a hard constraint — slow local judge TPS can run overnight in batch.
- Standing preference (revised 2026-08-08): this machine isn't the user's only computer, so **multi-day batch runs (up to ~48hr) are acceptable** if they yield valuable insights — don't treat a strict overnight (~8hr) window as the feasibility cutoff, and don't rule out slower/larger models on time-cost alone. Re-evaluate the ~48hr figure if it ever becomes a real constraint.
- Standing preference: DDR4 RAM speed (2667MHz) was likely a deliberate tradeoff for capacity (128GB) — the user may investigate upgrading it, but treat 2667MHz as the working assumption unless they say otherwise.
- Standing preference: this harness prioritizes **reasoning, coherence, cohesion, and semantic capability over factual-recall correctness**. Let this bias task-taxonomy design (ticket 03), judge rubric design (ticket 07), and model-metadata scope (e.g. why the registry deliberately excludes benchmark/leaderboard scores) away from factuality-benchmark framing.

## Decisions so far

- [LM Studio API/CLI capabilities](./issues/01-lm-studio-api-capabilities.md) — CLI + REST (new v1 API preferred over v0) fully support headless load/unload/JIT-load (no dedicated "switch" op); `/api/v1/models` auto-exposes publisher/arch/quant/size/params/max-context, only license is unexposed (manual); multiple models can coexist (VRAM-gated, no numeric cap) but JIT defaults to 1 via Auto-Evict; error/failure shapes and timeouts are largely undocumented by LM Studio and need empirical verification later.
- [Hardware / model feasibility](./issues/02-hardware-model-feasibility.md) — 7-8B fits to Q6_K comfortably (~130-140 tok/s, measured); 13-14B is a borderline Q4 fit; dense 30B+ doesn't fit in VRAM and runs ~1.3-1.9 tok/s CPU-offloaded — too slow for a strict overnight window but usable within the ~48hr batch budget (revised; originally flagged as impractical before that standing preference was set), tight at the low end of the estimate; Mixtral-class MoE doesn't fit either but is comfortably overnight-usable (~7-12 tok/s) via expert-only CPU offload — total size is a misleading feasibility proxy for MoE. Q4_K_M is the quality floor for any judge model.
- [Metadata schema](./issues/06-metadata-schema.md) — three flat, linked-not-nested JSON record types: a model registry (flat per model-key, auto-derived `base_model_id`, decomposed `total_params_string`/`active_params_string` for MoE, only `license` is manual); immutable generation records (denormalized model snapshot, explicit `run_kind` core-suite/ad-hoc split, a `deployment_config` block required on core-suite runs for GPU/MoE-expert offload settings); and separate judgment records linked by `run_id` (supports multiple judges per generation without mutating history). `sampling_params` and `score`/`rationale` shapes deferred to tickets 04 and 07. Storage architecture locked into [ADR-0001](../../docs/adr/0001-flat-json-records-with-separate-linked-judgments.md); glossary terms landed in [CONTEXT.md](../../CONTEXT.md).
- [Core task suite taxonomy](./issues/03-core-task-suite-taxonomy.md) — reasoning/coherence/cohesion/semantic-capability are cross-cutting judged dimensions applied to every task, not task categories themselves. Five starter categories (multi-step reasoning, long-form generation, summarization/compression, constrained instruction-following, ambiguity & nuance resolution), each its own markdown file under `suite/` for frictionless expansion; 3 difficulty tiers × 2-3 tasks/tier as a starting convention, not a structural limit; `suite_version` tracked per-category. Core-suite vs. ad-hoc is comparability-driven, with a promotion path from ad-hoc. Code reasoning and multi-turn dialogue deferred (not banned) pending infra this map hasn't resolved yet.
- [Sampling / determinism policy](./issues/04-sampling-determinism-policy.md) — fixed-by-default, per-category (not global) sampling presets with a transparent override; non-zero temperature with repeated sampling (N=3) rather than greedy decoding, since variance-under-repetition is itself a signal for this harness's reasoning/coherence focus. A generalized `trial_group_id` + `controls` map (not parallel arrays) links Generation Records that differ by exactly one deliberately-varied factor — covers both repeated-sample variance and an optional/selective "as-recommended" preset pass in one mechanism. Unseeded (cross-model seed portability isn't guaranteed). System prompt is also per-category, with a suite-level baseline fallback. Ad-hoc runs are exempt from all of this.

## Not yet specified

- Repo/workspace folder layout beyond the run-file naming convention already decided (depends on the test-runner design, ticket 08, landing)
- SQLite index/query layer design (depends on sampling policy and judge rubric filling in the remaining artifact fields, tickets 04 and 07)
- The actual "why models differ" analysis/reporting workflow once data exists
- Whether a locally-running app ever becomes justified (revisit once workflow friction is felt)
- Code reasoning and multi-turn dialogue consistency as future core-suite categories (deferred, not out of scope — usable as ad-hoc probes now; blocked on checkable-code mechanics and a multi-turn Generation Record shape respectively)

## Out of scope

(none yet)
