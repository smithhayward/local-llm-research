# Local LLM Evaluation Harness

Status: ready-for-agent

## Problem Statement

The user runs multiple LLMs locally via LM Studio on a single machine (AMD Ryzen 9 5900XT, 128GB DDR4 RAM, RTX 3080 10GB VRAM) and wants to systematically compare how well they reason, stay coherent, demonstrate semantic capability, and actually address what's asked of them — deliberately not how much they know or how well they recall facts. Today that comparison only happens informally, one-off, in an LM Studio chat window or Cline, with no durable record of what was asked, what came back, what settings produced it, or how it was scored. There's no way to answer "did Model A actually reason better than Model B on this class of problem," to track a model's behavior across quantization levels, or to build any evidence base over time — every session's insight evaporates as soon as the chat window closes.

## Solution

A hybrid, semi-automated evaluation harness: a fixed, comparable **core task suite** (governed taxonomy, run identically across models) plus a lightweight **ad-hoc** logging convention for free-form probing; a Python **test-runner** that drives LM Studio headlessly (load/unload via `lms` CLI, generation via LM Studio's REST v1 API) across a model × task plan with no manual chat-window interaction; **hybrid scoring** — deterministic programmatic checks where a task is mechanically checkable, plus a tiered LLM-as-judge (the strongest locally-available model judges every run by default; a stronger cloud model spot-checks a sample to calibrate the local judge) applied uniformly via four cross-cutting judged dimensions (Reasoning, Coherence, Semantic Capability, Intent Adherence); structured per-model metadata (params, quantization, architecture, context length) captured alongside every run so results can be sliced by model characteristics; and flat, git-diffable JSON files as the sole persistence layer — no database, so every run is human-browsable and auditable by design (per [ADR-0001](../../docs/adr/0001-flat-json-records-with-separate-linked-judgments.md)).

This is a spec for the system's design only. Implementation (the actual Python scripts, task content, rubric text) happens in a later effort. A queryable index/analysis layer over the accumulated JSON corpus, and the "why do models differ" reporting workflow that would consume it, are both explicitly out of scope here — deferred to a later effort once the corpus and real query patterns exist.

## User Stories

1. As the harness operator, I want to run a fixed suite of tasks against a model with one command, so that I don't have to manually paste prompts into LM Studio's chat window one at a time.
2. As the harness operator, I want the test-runner to load a model, run every task assigned to it, and unload it before moving to the next model, so that I never exceed my 10GB VRAM budget or babysit model switching.
3. As the harness operator, I want a single core-suite invocation to cover multiple models and tasks in one batch, so that I can kick off an overnight (or multi-day) run and walk away.
4. As the harness operator, I want a batch that fails on one task to retry a few times and then skip that task and continue, so that one bad generation doesn't waste an entire unattended run.
5. As the harness operator, I want the runner to abort the whole batch if several models in a row fail to load, so that I'm not left with hours of failure records because the LM Studio server silently died.
6. As the harness operator, I want to resume an interrupted batch from exactly where it left off, so that a crash partway through a 48-hour run doesn't force a full restart.
7. As the harness operator, I want resumption to require an explicit `--resume <plan-file>` flag rather than happening automatically, so that I never accidentally continue a stale plan against registry/roster files that have since changed.
8. As the harness operator, I want every generation to be written atomically (temp file + rename), so that "the file exists" is always a reliable signal that a run genuinely completed, never a partial write.
9. As the harness operator, I want each Generation Record to capture a full snapshot of the model's metadata at the time it ran, so that later analysis doesn't break if I edit the registry afterward.
10. As the harness operator, I want `deployment_config` (GPU offload, MoE expert offload, context length, etc.) captured on every core-suite run, so that I can tell whether two runs of the same model are actually comparable.
11. As the harness operator, I want the test-runner to record the offload settings it requested (not rely on reading them back from the API), so that the record is still correct even where LM Studio doesn't expose a reliable read-back.
12. As the harness operator, I want a fixed core task suite spanning multi-step reasoning, long-form generation, summarization/compression, constrained instruction-following, and ambiguity & nuance resolution, so that every model gets compared on the same ground.
13. As a harness maintainer, I want to add a new task to an existing category by appending a markdown entry, so that growing the suite never requires a code change or schema migration.
14. As a harness maintainer, I want to add a whole new task category by adding one file and one index line, so that the suite structure stays frictionless to extend.
15. As the harness operator, I want each task category to track its own `suite_version`, so that editing one category's tasks doesn't invalidate the comparability of already-collected data in another category.
16. As the harness operator, I want an ad-hoc logging convention that isn't bound by the fixed suite's rules, so that I can freely probe a single model's behavior without needing every other model to run the same prompt.
17. As the harness operator, I want a clear path to promote a proven ad-hoc probe into the core suite, so that something I was "just curious about" can become a permanent, comparable measurement once it's proven worth repeating.
18. As the harness operator, I want the same four judged dimensions (Reasoning, Coherence, Semantic Capability, Intent Adherence) applied uniformly to every task category, so that scores are comparable across the whole suite rather than needing per-category interpretation.
19. As the harness operator, I want each dimension scored 1-5 by the judge, so that the score is coarse enough for a weaker local judge model to apply consistently, yet fine enough to distinguish models.
20. As the harness operator, I want a single generic rubric (not one rubric per category), so that maintaining the rubric doesn't multiply with every new task category.
21. As the harness operator, I want a computed weighted `overall` score stored on every Judgment Record, so that I don't have to recompute it at query time and risk it drifting if batch weights ever change.
22. As the harness operator, I want the strongest locally-available model to judge every Generation Record by default, so that I get full scoring coverage without spending cloud budget on every single run.
23. As the harness operator, I want a stronger cloud model to spot-check a configurable sample of runs, so that I can calibrate whether the local judge's scores are trustworthy.
24. As the harness operator, I want to choose the cloud-judge sampling strategy per batch (random percentage, boundary/inconsistent-score targeting, or fixed count), so that I can pick the strategy that fits what a given batch is actually trying to answer.
25. As the harness operator, I want local/cloud judge disagreement to be purely observational (nothing auto-flagged or reconciled), so that calibration analysis stays a query concern, not extra runtime machinery I have to maintain now.
26. As the harness operator, I want a judge's rationale captured as a single holistic free-text field, so that I get the "why" behind a score without paying for four separate per-dimension explanations.
27. As the harness operator, I want failure modes tagged from a controlled, frictionlessly-growable vocabulary, so that I can later query "which models hallucinate most" without re-reading prose across hundreds of records.
28. As the harness operator, I want tasks in Constrained Instruction-Following and Multi-step Reasoning to also get a deterministic pass/fail check, so that clearly mechanical failures (over a word limit, wrong final answer) are captured cheaply and reliably alongside the judged score.
29. As the harness operator, I want the programmatic check and the LLM judge to run independently with no shared context, so that I can later compare whether the judge's Intent Adherence score tracks a format failure, as a genuine cross-check rather than a self-fulfilling one.
30. As the harness operator, I want a programmatic check's outcome to never gate, block, or replace judged scoring, so that every checkable task still gets the full four-dimension rubric regardless of whether it passed its check.
31. As the harness operator, I want checks declared as structured data in task markdown (reusing a small fixed library of check types), so that adding a checkable task is still just a markdown append, with code changes needed only for a genuinely new kind of check.
32. As the harness operator, I want word-count, substring, regex, and final-answer-match checks available out of the box, so that the common Constrained Instruction-Following and Multi-step Reasoning cases are covered without writing new check code.
33. As the harness operator, I want a Multi-step Reasoning task's final answer extracted deterministically (a standard "Answer: `<value>`" suffix, last-line extraction), so that grading isn't fooled by fuzzy parsing of freeform reasoning text.
34. As the harness operator, I want an unextractable final answer to be recorded as a distinct failure mode rather than silently guessed, so that I can tell "wrong answer" apart from "didn't follow the answer format" in later analysis.
35. As the harness operator, I want checks and judgments to be produced in a separate pass from generation (not inline in the test-runner), so that I can fix or extend scoring logic later and re-run it against existing Generation Records for free.
36. As the harness operator, I want the judging pass to discover unscored records by scanning and diffing existing Judgment/Check Records against Generation Records, so that I never have to track "what's already been judged" as separate bookkeeping.
37. As the harness operator, I want the judging pass split into independent Check, Local-judge, and Cloud-judge sub-passes, so that I can run cheap deterministic checks without needing LM Studio running at all, and so the Local judge model loads/unloads exactly once per invocation regardless of backlog size.
38. As the harness operator, I want the Cloud-judge sub-pass to always run after the Local-judge sub-pass within an invocation, so that a `boundary` sampling strategy (which targets score extremes) always has Local scores available to select against.
39. As the harness operator, I want Cloud-tier selection to be a deterministic hash of the record rather than a fresh random roll, so that re-running the judging pass on a growing batch never re-samples records that were already decided against.
40. As the harness operator, I want a judge response that fails to parse into the expected score/rationale shape to be treated as just another retryable failure (not a special path), so that error handling stays uniform and I don't get a second bespoke failure-logging mechanism.
41. As the harness operator, I want the judging pass to abort if several consecutive judge responses fail to parse, so that a systemic prompt/format problem doesn't grind silently through the whole backlog producing nothing but skipped records.
42. As the harness operator, I want the judging pass to need no `--resume` flag, so that any interruption is trivially resumable — the next invocation's scan just finds whatever's still unscored.
43. As the harness operator, I want a 4-slot anchor model set (one per hardware-feasibility tier: 7-8B dense, 13-14B dense, 30B+ dense, MoE), so that I always have a stable, same-tier reference point across time even as I opportunistically try new models.
44. As the harness operator, I want an anchor to only ever change via a deliberate, atomic promotion (never left vacant), so that "the current 7B anchor" is always a well-defined, unambiguous reference.
45. As the harness operator, I want an uncapped, unreviewed "open slot" for trying any notable/trending model, so that I can add models opportunistically without process overhead or scheduled review.
46. As the harness operator, I want a core-suite batch to never require an anchor's participation, so that running a batch of purely open-slot models is a normal, everyday workflow rather than an exception.
47. As the harness operator, I want an anchor-change history log (timestamp, tier, old model, new model, reason), so that I can correctly interpret an old Generation Record against whichever model was actually the anchor at the time it ran.
48. As the harness operator, I want to occasionally run a deliberate quantization-variant study (same base model, several quant levels, held-constant deployment config), so that I can isolate quantization's effect on quality independent of which models happen to be in my roster.
49. As the harness operator, I want quantization-variant studies to reuse the existing Trial Group/Control mechanism rather than a bespoke comparison type, so that the harness doesn't grow a second, parallel comparison mechanism for what is structurally the same kind of controlled comparison.
50. As the harness operator, I want sampling settings (temperature, top_p, max tokens, stop sequences, system prompt) fixed per task category by default, so that comparisons within a category are fair, while still letting each category's settings suit what it's actually testing (e.g. lower temperature for reasoning, higher for long-form generation).
51. As the harness operator, I want non-zero temperature with N=3 repeated sampling per task (not greedy decoding), so that a model's consistency under repetition is itself captured as a signal, not discarded as noise.
52. As the harness operator, I want repeated samples and an optional "as-recommended settings" pass to share one `trial_group_id`/`controls` mechanism, so that both kinds of controlled comparison are the same underlying concept rather than two different schema features.
53. As the harness operator, I want a transparent override escape hatch for a category's fixed sampling defaults, so that I can deliberately deviate when I have a specific reason to, without that deviation being silently indistinguishable from the default.
54. As the harness operator, I want runs to stay unseeded, so that the metadata schema doesn't imply a cross-model determinism guarantee that seed portability can't actually deliver.
55. As the harness operator, I want ad-hoc runs completely exempt from the fixed-sampling and trial-group requirements, so that free-form probing never has to fight the core suite's comparability bookkeeping.
56. As the harness operator, I want a per-model registry capturing params, quantization, architecture, context length, and other LM-Studio-exposed metadata automatically, so that I don't have to hand-type most of a model's profile every time I add one.
57. As the harness operator, I want license to be the one field I must fill in by hand, so that I know exactly where the automatic/manual boundary sits rather than guessing which fields might silently be stale.
58. As the harness operator, I want a model's base identifier (grouping quantization variants of the same underlying model) derived automatically from its LM Studio key by convention, with a manual override when the convention doesn't parse, so that quantization-effect studies (story 48) can group variants without me maintaining that grouping by hand.
59. As the harness operator, I want dense vs. MoE architecture derived automatically from the model's parameter-count shape, so that I don't have to manually classify every model I add.
60. As the harness operator, I want every core-suite generation, judgment, check, and batch stored as its own flat, immutable JSON file (no database), so that the entire corpus stays git-diffable, human-browsable, and auditable by hand at any time.
61. As the harness operator, I want Generation Record filenames to encode timestamp, model, task, and run ID, so that I can browse or grep `records/generations/` directly and understand what's there without opening files.
62. As the harness operator, I want a Judgment Record linked to its Generation Record by `run_id` rather than embedded in it, so that a Generation Record can be judged more than once (local and cloud) without ever being mutated.
63. As the harness operator, I want the test-runner to never touch the query/index layer directly, so that layer stays genuinely swappable later without anyone needing to touch the runner.
64. As the harness operator, I want every mutating harness operation (adding a model, launching a run, launching a quant study) to be a fully standalone deterministic script usable directly from a terminal, so that the harness's reproducibility guarantee never depends on an LLM or skill being in the loop.
65. As the harness operator, I want an optional conversational skill layer over mutating scripts to assemble the exact command, show it to me, and only execute it after my explicit go-ahead, so that a misinterpreted natural-language request can never silently commit hardware to a multi-day batch or corrupt a registry file.
66. As the harness operator, I want that confirm-then-run gate applied uniformly regardless of how cheap or expensive the operation looks, so that I never have to reason about which mutations are "safe enough" to skip confirmation.
67. As the harness operator, I want read-only state questions ("what's my current 7B anchor?") answerable by any session just reading the documented JSON files directly, so that trivial reads don't require a dedicated skill to be built and maintained.
68. As the harness operator, I want the whole repo layout (registry, roster, suite, rubric, records, run-plans) fixed in one coherent tree at the repo root, so that every future script and skill agrees on where things live without re-deriving the layout from scattered ticket notes.
69. As the harness operator, I want the runner's materialized run-plan kept in `.state/` rather than mixed into wayfinder's own `.scratch/` planning files, so that harness runtime state and the spec/ticket system never get conflated.
70. As the harness operator, I want an ad-hoc run I fire off out of curiosity to still get a Local-judge score by default, so that I don't have to remember to opt in per run.
71. As the harness operator, I want a failed plan entry's error details (category, attempts, retryability) recorded directly on its run-plan entry, so that I can tell at a glance which entries need attention without hunting through logs.
72. As the harness operator, I want N (the repeated-sample count) overridable from the CLI, so that I can run a quick N=1 smoke test without editing a category's preset file.
73. As the harness operator, I want a partial trial group (one sample failed, the rest succeeded) to still be usable, so that one flaky generation doesn't waste the samples that did succeed.
74. As the harness operator, I want the run-plan to snapshot the exact task content hash and resolved sampling/deployment config at plan time, so that a `--resume` days later replays exactly what I originally planned even if I've since edited a task or a preset.
75. As the harness operator, I want a filename collision on the 8-character run ID to fall back to the full `run_id` automatically, so that I never lose or overwrite a record over an astronomically rare hash collision.
76. As the harness operator, I want a malformed task's `checks:` block to fail the whole batch loudly before any model loads, so that I don't burn GPU-hours generating against a task that was always going to produce broken results.
77. As the harness operator, I want the Local judge to be a model I explicitly designate, not one the harness guesses at, so that judge identity is always a deliberate choice I made, not an automatic derivation I have to double-check.
78. As the harness operator, I want the Judgment Record to record which rubric and failure-vocabulary version scored it, so that editing the rubric later doesn't silently make old and new scores look comparable when they aren't.
79. As the harness operator, I want a check that throws an unexpected error to be recorded distinctly from a check that legitimately failed, so that I can tell "the response didn't meet the bar" apart from "something in my check code broke."
80. As the harness operator, I want the final-answer extraction grammar (case-insensitivity, last-line handling, trimming) precisely defined, so that "unextractable" always means the same thing across every task and model.
81. As the harness operator, I want one runner invocation to always own exactly one batch, so that a batch's cloud-sampling strategy and dimension weights always mean exactly one coherent test purpose.
82. As the harness operator, I want the cloud-judge API key read from a local, gitignored file and only the minimum data a judgment needs (prompt, response, rubric, category) sent off-machine, so that nothing sensitive or irrelevant leaves my machine for a judge call.

## Implementation Decisions

### Storage & records (per [ADR-0001](../../docs/adr/0001-flat-json-records-with-separate-linked-judgments.md) and ticket 06/07/09/12/14)

- **Persistence**: flat, immutable JSON files are the sole, canonical persistence layer for this spec's destination. No database of any kind — a query/index layer is explicitly out of scope (see Out of Scope).
- **Five record types**: one mutable, hand-maintained catalog (Model registry, immediately below) plus four machine-created, immutable, per-event records:
  - **Model registry record** (mutable, hand-maintained — not immutable like the four below) — one flat entry per LM Studio model key (not nested by base model), stored as an array in `models/registry.json`. Auto-populated from LM Studio's `/api/v1/models` (publisher, architecture, architecture_type, format, quantization, size_bytes, total/active params strings, max_context_length, capabilities); `base_model_id`, `architecture_type`, and `total_params_string`/`active_params_string` are each auto-derived with their own manual-override escape hatch (`base_model_id_source`, `architecture_type_source`, `params_source`) for when the automatic parse doesn't hold cleanly; `license` is the one field with no automatic source at all (unexposed anywhere in LM Studio) — always manual; `notes` is optional free text. `release_date` and fine-tune lineage are deliberately excluded for now. Benchmark/leaderboard scores are deliberately excluded permanently — out of step with this harness's reasoning/coherence/semantic-capability/intent-adherence focus. Registry edits (filling in `license`, adding an override) never alter the meaning of historical records — every Generation Record embeds its own full snapshot of the relevant entry as of run time, so registry drift can't retroactively change what a past run means.
  - **Generation Record** — one immutable JSON file per run, in `records/generations/`, filename `{timestamp}__{model_id}__{task_id}__{run_id_short}.json`. Fields: `schema_version` (integer, starts at `1`), `run_id`, `run_kind` (`core-suite`/`ad-hoc`), `timestamp`, `task` (`task_id`, `suite_version`), `description` (ad-hoc only), a full denormalized snapshot of the model registry record as of run time, `sampling_params`, `trial_group_id`, `controls` (map), `deployment_config` (required on core-suite, optional on ad-hoc — `gpu_offload`: `max`/`off`/a 0-1 fraction, dense models; `moe_expert_offload`: boolean, MoE only; `context_length_used`, `eval_batch_size`, `parallel`, `flash_attention`, `offload_kv_cache_to_gpu`, `num_experts_per_token`: auto from the loaded-instance config; `gpu_offload`/`moe_expert_offload` are recorded from what the runner requested via CLI flags, not read back from the API — see Test-runner architecture below), `batch_id` (present on core-suite runs; absent by default on ad-hoc — see Judge rubric & scoring below), `prompt`, `response`, `performance` (tokens/sec, TTFT, generation time, output tokens, stop reason — passed through as returned by the API; a field LM Studio omits is recorded as absent/`null`, never fabricated), `engine` (name/version).
  - **Judgment Record** — one file per judgment, in `records/judgments/`, filename `{timestamp}__{model_id}__{task_id}__{run_id_short}__{judge_tier}.json`. Fields: `schema_version` (integer, starts at `1`), `judgment_id`, `run_id` (link), `timestamp`, `judge` (`tier`: `local`/`cloud`, `model_id`), `score` (`reasoning`/`coherence`/`semantic_capability`/`intent_adherence`, each 1-5 integer, plus computed `overall`), `rationale` (single holistic string), `failure_modes` (array, controlled vocabulary, empty when none), `rubric_version`, `failure_vocab_version` (integers, snapshotting which revision of `judging/rubric.md`/`judging/failure-modes.md` produced this score — see Judge rubric & scoring below).
  - **Check Record** — one file per Generation Record whose task declares checks, in `records/checks/`, filename `{timestamp}__{model_id}__{task_id}__{run_id_short}.json` (no judge-tier suffix — at most one per Generation Record). Fields: `schema_version` (integer, starts at `1`), `check_id`, `run_id` (link), `timestamp`, `checks` (array of `{name, passed, errored, detail, failure_mode}` — see Programmatic checks below for `errored`'s effect on `passed`/`detail`/`failure_mode`), `all_passed` (materialized aggregate; `false` if any entry errored).
  - **Batch Record** — one file per batch, in `records/batches/`, filename `{timestamp}__{batch_id_short}.json`. Fields: `schema_version` (integer, starts at `1`), `batch_id`, `created_at`, `cloud_sampling` (`strategy`: `random` default / `boundary` / `fixed_count`, plus strategy-specific params), `weights` (per-dimension, default even 25% each), `notes`.
  - **`schema_version` is independent per record type** (Generation/Judgment/Check/Batch each track their own), bumped only on a breaking change to that type's shape (field removed, renamed, retyped, or newly made required) — purely additive fields, like all of the above, don't bump it. `models/registry.json`/`models/roster.json` stay without a `schema_version` field, unchanged from their existing "stays minimal" decision.
- **`records/` holds all four machine-created per-event record types as sibling subdirectories** — one type per folder, so the judging pass's discovery (see below) is a plain directory listing per type.
- **`run_id_short`** (used in every `records/` filename above) is the first 8 hex characters of `run_id`. On a write-time filename collision (detected via the atomic temp-file-then-rename write itself), the write falls back to the full `run_id` in place of the truncated form for that file — no silent overwrite, no error. `run_id` (full) remains the only identifier records ever link by; the short form exists purely for filename browsability.
- **Registry vs. roster split**: `models/registry.json` stays pure per-model metadata; `models/roster.json` (co-located, separate schema) holds only tier→anchor mapping and anchor-change history — see Model roster below.
- **Full repo layout**:
  ```
  models/
    registry.json
    roster.json
  suite/
    index.md
    <category>.md ...
  judging/
    rubric.md
    failure-modes.md
    local-judge.json
  records/
    generations/
    judgments/
    checks/
    batches/
  .state/
    plans/
  .secrets/
    cloud-judge.json          # gitignored — see Judge-invocation mechanics below
  ```
  `judging/` holds hand-authored, frictionlessly-growable content (rubric anchor text, failure-mode vocabulary) — parallel in spirit to `suite/`, not process documentation, so it stays out of `docs/`. `judging/local-judge.json` (`{ model_id, designated_at, reason }`) holds the manually-designated current Local judge — a deliberate human call, not derived from `roster.json`'s anchors (see Judge rubric & scoring below); it's not a `roster.json` field, keeping that file's schema exactly as already locked. `.state/plans/` holds the test-runner's ephemeral materialized run-plan (`{timestamp}__{plan_id_short}.json`, one file per invocation — see Test-runner architecture below for its full field-level schema), deliberately separate from `.scratch/` (the wayfinder skill's own home). `.secrets/cloud-judge.json` holds the cloud-judge API key, gitignored, never embedded in any record.

### Domain glossary

- This spec uses the vocabulary already landed in [CONTEXT.md](../../CONTEXT.md) — Model ID, Base Model ID, Architecture Type, Total/Active Params, Generation Record, Run Kind, Deployment Config, Judgment Record, Judge Tier, Trial Group, Control, Judged Dimension, Intent Adherence, Batch, Failure Mode Tag, Check Record — throughout. No new terms are introduced by this spec beyond what's already there.

### Core task suite (ticket 03, amended by 07/09)

- **Core-suite vs. ad-hoc boundary**: comparability-driven. A task belongs in the core suite only if the same prompt + rubric should run identically across the whole roster for a comparable score. Anything model-specific or one-off stays ad-hoc, with a promotion path once an ad-hoc probe proves worth making permanent.
- **Judged dimensions are cross-cutting, not task categories**: Reasoning, Coherence, Semantic Capability, Intent Adherence apply uniformly to every task's output via one shared rubric — they are not dedicated task types.
- **Five starter task categories**, each its own markdown file under `suite/`: Multi-step reasoning; Long-form generation; Summarization/compression; Constrained instruction-following; Ambiguity & nuance resolution. `suite/index.md` lists all categories, one line each.
- **Authoring format**: category file has a short header (name, primarily-exercised dimensions, whether programmatically checkable, `suite_version`) followed by task entries (prompt, difficulty tag, and — for checkable categories — a structured `checks:` block, see Programmatic checks below). Adding a task is a markdown append; adding a category is one new file plus one index line. No code changes for either. A minimal worked example (one category file plus a checkable task in each of the two checkable categories) is captured in [ticket 23](./issues/23-task-markdown-authoring-example.md).
- **Malformed task declarations fail loudly, before any batch starts**: an unknown `checks:` check-type `name`, or a `checks:` entry missing a required `param`, is validated when the run-plan is materialized (see Test-runner architecture below) — before any model loads. This is treated as an authoring bug, not a runtime failure (a malformed declaration fails identically on every retry), so it isn't caught later and silently skipped like a generation-time failure would be.
- **Coverage convention** (not a structural limit): 3 difficulty tiers (easy/medium/hard) × 2-3 tasks/tier per category (~6-9 tasks/category, ~30-45 total).
- **Versioning**: `suite_version` tracked per-category file, bumped only when that file changes — editing one category never invalidates comparability of already-collected data in another.
- **Explicitly out of the core suite, not banned**: code reasoning (closed per ticket 16 — early manual testing was unsuccessful, not worth formalizing now) and multi-turn dialogue consistency (closed per ticket 18 — no multi-turn Generation Record shape is being designed in this spec). Both remain available as ad-hoc probes; either could motivate a fresh effort later.

### Sampling & determinism policy (ticket 04)

- **Fixed-by-default, per-category** sampling presets (temperature, top_p, top_k, max_tokens, stop sequences, system prompt) — not one global preset — with a transparent per-run override (`preset_source`: `category_default`/`override`, `override_reason` when overridden).
- **Non-zero temperature with N=3 repeated sampling** is the default determinism policy for core-suite tasks — not temperature=0/greedy. Variance under repetition is treated as a first-class signal of coherence/reasoning-soundness, not noise to eliminate. `N` is CLI-overridable per invocation (e.g. `--samples N`), defaulting to 3 when omitted — useful for a quick N=1 smoke test without editing a category's preset file. A **partial Trial Group** (one sample failed and was skipped per the runner's failure handling below, the rest succeeded) is valid and usable as-is: surviving Generation Records keep their `trial_group_id`/`controls` and are judged/analyzed normally, nothing is discarded — downstream consumers detect a partial group by counting Generation Records sharing a `trial_group_id` against the run-plan's expected count.
- **`trial_group_id` + `controls`** (a map, not parallel arrays) generalizes both repeated-sample variance and an optional "as-recommended settings" pass into one mechanism. Every core-suite Generation Record belongs to a trial group by design. `controls` examples: `{"sample_index": 2}`, `{"sampling_preset": "as_recommended"}`, `{"quantization": "Q4_K_M"}`. A `controls` entry represents one conceptual factor even when that factor changes several underlying settings together (e.g. `as_recommended` may shift several sampling fields at once, `quantization` swaps the whole model file) — the rule is about how many decisions differ between records, not how many fields change as a result of that one decision.
- **As-recommended pass**: available via the same trial-group mechanism, but optional/selective per model/task — not run systematically for every core-suite record.
- **Unseeded**: seed portability isn't guaranteed cross-architecture, so no seed field is fixed or recorded as a control.
- **System prompt**: a per-category field with a suite-level baseline fallback.
- **Ad-hoc runs are exempt** from all of the above — no fixed preset, no required trial grouping.
- **`sampling_params` shape** (always the actual values used, recorded on the Generation Record): `temperature`, `top_p`, `top_k`, `max_tokens`, `stop` (array), `system_prompt`, `preset_source`, `override_reason` (present only when overridden).

### Model roster & rotation (ticket 05, field schema per ticket 14)

- **Hybrid selection**: a 4-slot anchor set (`7b_dense`, `13b_dense`, `30b_dense`, `moe` — tier slugs fixed by ticket 14) always fully populated, changed only via atomic promotion; plus an uncapped, fully opportunistic open slot with no tracked membership, no review cadence.
- **Promotion**: the only mechanism by which an anchor changes — an open-slot model that outperforms the current tier anchor is promoted; the tier is never left vacant. "Outperforms" is deliberately a human judgment exercised through the confirm-then-run gate (see Agent skills vs. deterministic scripts below), not an algorithmic threshold.
- **Core-suite batches never require an anchor's participation** — running a batch of purely open-slot models is normal.
- **Quantization-variant studies**: an occasional, deliberate study (not standing roster overhead), reusing the Trial Group/Control mechanism with `controls: {"quantization": "<value>"}` under a shared `trial_group_id`. Independent of roster status (can target any registry model). Run as `run_kind: core-suite` with `deployment_config` held constant across variants to avoid confounding the isolated effect.
- **`roster.json` shape** (`models/roster.json`):
  ```json
  {
    "anchors": {
      "7b_dense": "<model_id>",
      "13b_dense": "<model_id>",
      "30b_dense": "<model_id>",
      "moe": "<model_id>"
    },
    "history": [
      { "timestamp": "<ISO 8601>", "tier": "<slug>", "old_model_id": null, "new_model_id": "<model_id>", "reason": "<free text>" }
    ]
  }
  ```
  `anchors` is stored explicitly (not derived from history) so any reader gets current state as a flat mapping. `history` is append-only; every assignment (including a tier's first-ever) is a history event, with `old_model_id: null` for the first. No `schema_version` field.

### Judge rubric & scoring (ticket 07)

- **Score shape** on a Judgment Record: `{ reasoning, coherence, semantic_capability, intent_adherence }` (1-5 integer Likert each) plus a computed `overall` (weighted average per the owning Batch Record's weights, default even 25%; materialized once, not recomputed at query time).
- **One generic rubric** (`judging/rubric.md`), shared across all task categories — not authored per-category. Anchor text is category-agnostic language for what each 1-5 point means per dimension.
- **Rationale**: single holistic free-text string, not split per-dimension.
- **Failure-mode tagging**: `failure_modes: []` on the Judgment Record, drawn from a controlled, frictionlessly-growable vocabulary (`judging/failure-modes.md` — append a tag + one-line definition, no review gate). Shared vocabulary with Check Record's `failure_mode` field — one list, not two.
- **Tiered workflow**: Local judge (strongest locally-available model) scores every Generation Record by default — **including ad-hoc Generation Records**, since Local judging is unconditional over its backlog and judge cost isn't a resource constraint; there's no ad-hoc opt-out. Cloud judge samples per the owning Batch Record's `cloud_sampling` config — `random`/`boundary`/`fixed_count` name what each strategy targets; their exact operational parameters (score-extreme thresholds, tie-breaking, minimum/maximum selected counts) are implementation-time decisions, not specified here, same as the deterministic hash-selection mechanism in Judge-invocation mechanics below.
- **Local/cloud disagreement is purely observational** — no threshold flag, no auto-reconciliation, no derived artifact. It's a query over Judgment Records sharing a `run_id` with differing `judge.tier`, left to future analysis tooling.
- **Local judge selection is manual, not derived**: the current Local judge model is explicitly designated by the operator (`judging/local-judge.json`), changed deliberately — not automatically computed from `roster.json`'s anchors. "Strongest locally-available model" isn't reducible to an algorithmic tier/size comparison (dense vs. MoE tiers don't obviously rank against each other), so this stays a human call, mirroring anchor promotion's confirm-then-run gate (see Agent skills vs. deterministic scripts below).
- **Rubric/failure-vocab versioning**: `judging/rubric.md` and `judging/failure-modes.md` each track their own flat-integer version, bumped on **any** edit to that file — not just breaking/structural changes, since even a wording tweak to a rubric anchor point can change how a judge model interprets and scores a dimension. Every Judgment Record snapshots `rubric_version`/`failure_vocab_version` as of the judgment, so re-judging after an edit never silently looks comparable to the pre-edit scores.
- **Ad-hoc runs without a `batch_id`** (see Core task suite above — ad-hoc doesn't get one by default) still get a materialized `overall` on their Judgment Record, computed using the same hardcoded default even-25%-per-dimension weighting a Batch Record would otherwise hold — no Batch Record needs to be instantiated just to hold a constant.
- **Batch ownership**: one runner invocation always creates exactly one `batch_id`, shared by every plan entry it produces regardless of how many models/tasks the invocation spans (see Test-runner architecture below). A Batch Record's config reflects one coherent test purpose, which is naturally set at the invocation level — a different purpose or weighting is a separate invocation with its own `batch_id`, never in-invocation batch-splitting. Every Generation Record sharing a `batch_id` therefore shares its `cloud_sampling`/`weights` config definitionally; there's no per-entry override.

### Programmatic checks (ticket 09, starter set per ticket 13)

- **Supplement, never gate or replace judging, fully independent**: every checkable Generation Record still gets its full four-dimension judged rubric regardless of check outcome. Check and judge run with no shared context — neither sees the other's result before producing its own.
- **Runs in the judging pass, not the test-runner** — deterministic code, but produced in the same separate pass as Judgment Records so checker logic can be fixed/extended and re-run against existing Generation Records for free.
- **Check Record**: `{check_id, run_id, timestamp, checks: [{name, passed, errored, detail: {expected, actual}, failure_mode}], all_passed}`. `passed` is always boolean per check when the check actually ran to completion (never partial/graded) — degree-of-miss lives in `detail`, not a forced numeric score.
- **`errored` distinguishes "the check itself threw" from "the check ran and legitimately failed"** — a narrow case (an unexpected exception in a well-declared check, e.g. an encoding issue), since a malformed *declaration* is now caught upfront at plan-materialization time (see Core task suite above), not here. `errored: bool`, default `false`. When `true`: `passed` is `null` (not `false`, which would misleadingly claim the check ran to a determination), `detail` holds `{error_message}` in place of `{expected, actual}`, and `failure_mode` isn't set (the controlled vocabulary describes documented task-failure kinds, not code bugs). `all_passed` is `false` if any entry errored. No retry on an errored check — it's deterministic code over an already-persisted Generation Record, with no external flakiness a retry would plausibly fix; it's recorded once and the pass moves on.
- **Declaration**: structured `checks:` list in task markdown, uniform shape `{name, params}` across every check type — `name` matches the Check Record's output field (no `type`/`name` synonym drift).
- **Starter set — six check types**:

  | `name` | `params` | Match logic | `detail.actual` |
  |---|---|---|---|
  | `word_count_max` | `{count}` | whitespace-split word count ≤ `count` | actual count (int) |
  | `word_count_min` | `{count}` | whitespace-split word count ≥ `count` | actual count (int) |
  | `must_contain` | `{text}` | case-insensitive substring present | matched substring (original casing) or `null` |
  | `must_not_contain` | `{text}` | case-insensitive substring absent | matched forbidden substring if found, else `null` |
  | `regex_match` | `{pattern}` | `re.search`, case-sensitive by default (author opts into `(?i)` inline) | `match.group(0)` or `null` |
  | `final_answer_match` | `{expected}` | numeric-aware (epsilon `1e-9` tolerance) else trim+case-fold string equality; extraction via standard "Answer: `<value>`" prompt suffix, last-line regex extraction | extracted value or `null` (distinct `failure_mode` when unextractable) |

  `must_contain`/`must_not_contain`/`regex_match` all report the match itself (or `null`) as `detail.actual`, not a bare boolean — `passed` is derivable from nullness, and a non-null match doubles as debugging context.
- **Final-answer extraction grammar** (the "Answer: `<value>`" mechanism `final_answer_match` builds on): trailing blank lines/whitespace are stripped from the response first, then the last remaining non-empty line is checked. That line must start (after trimming its own leading whitespace) with the `Answer:` marker, matched **case-insensitively** (`Answer:`/`answer:`/`ANSWER:` all match) — but the marker must *start* the line, not appear mid-sentence. Everything after the marker on that line is the captured value, trimmed of leading/trailing whitespace only — no punctuation stripping (the existing numeric-aware epsilon comparison already tolerates a trailing period on numeric values). If no line matches this grammar, the answer is unextractable (`passed: false`, distinct `failure_mode`, never a fallback guess). NaN/infinity, fractions, multiple acceptable answers, and unit/comma normalization stay explicitly deferred, unchanged from the exclusions below.
- **Coverage**: `final_answer_match` is Multi-step Reasoning's only check type. The other five cover Constrained Instruction-Following, with `regex_match` as a deliberate generic escape hatch for format constraints that don't fit a named type.
- **Explicitly excluded from the starter set**: `json_valid`/schema conformance (too weak alone as a bare parse check; real schema conformance is a materially bigger feature deserving its own future ticket if ever motivated). Numeric-comparison extras (unit/comma normalization, fractions, multiple acceptable answers) are noted as deferred, not part of this set.
- **Extension path**: reusing an existing check type is a pure markdown append; a genuinely new kind of check requires touching the check-type library's code.

### Test-runner architecture (ticket 08)

- **Language**: Python, stdlib-first (`json`, `pathlib`, `subprocess`) plus `requests`. No framework, no build step.
- **LM Studio integration is hybrid**: `lms load`/`lms unload` via `subprocess` (the only way to set GPU-offload fraction and MoE expert-CPU-offload, both required `deployment_config` fields — REST's load body has no field for either); everything else (model listing/metadata, generation) via REST v1 (`/api/v1/models`, `/api/v1/chat`).
- **`gpu_offload`/`moe_expert_offload` are recorded from what the runner requested via CLI flags**, not read back from the API — read-back support is unconfirmed and the runner should not assume it exists.
- **Run scope**: CLI-driven. A runner invocation's flags (models, tasks/categories, `--samples N` override, etc. — see Sampling & determinism policy above for the `N` override) expand at invocation start into a concrete, ephemeral **materialized run-plan**, read live from `registry.json`/`roster.json`/suite files — written to `.state/plans/{timestamp}__{plan_id_short}.json`, one file per invocation. Never a hand-authored manifest; always machine-generated from current state. Every plan entry in the invocation shares the same single `batch_id` (see Judge rubric & scoring above) regardless of how many models/tasks the invocation spans.
- **Materialized run-plan schema**: a single JSON object —
  ```json
  {
    "plan_id": "<uuid>",
    "created_at": "<ISO 8601>",
    "invocation": { "command": "...", "args": ["..."] },
    "entries": [
      {
        "model_id": "...",
        "task_id": "...",
        "run_id": "<uuid>",              // pre-assigned at plan time, not at execution time
        "trial_group_id": "<uuid>",
        "controls": { "...": "..." },
        "task_content_hash": "sha256:...",     // hash of the task markdown as of plan materialization
        "sampling_params": { "...": "..." },   // fully resolved, concrete values, snapshotted at plan time
        "deployment_config": { "...": "..." }, // fully resolved, requested values, snapshotted at plan time
        "status": "pending | done | failed",
        "attempts": 0,
        "last_error": { "category": "...", "message": "...", "timestamp": "..." },
        "retryable": true
      }
    ]
  }
  ```
  `run_id` is pre-assigned at plan-materialization time, not on execution — required for the file-exists-means-done resume check below, which needs to know the expected output filename *before* attempting the work. `task_content_hash` and the fully-resolved `sampling_params`/`deployment_config` (concrete values, not preset/category pointers) let a later `--resume` detect task or preset drift and replay exactly what was originally planned, even if the underlying task markdown or category preset changed in the meantime. A malformed task declaration (unknown check-type `name`, missing required `params`) fails plan materialization loudly for the whole invocation, before this file is written and before any model loads (see Core task suite above).
- **Loop ordering: model-outer, task-inner** — forced by the single-GPU/Auto-Evict constraint. Each model in the plan loads exactly once, runs every assigned plan entry, then unloads before the next model — minimizing load/unload cycles to the number of distinct models in the plan.
- **Judging is fully out of scope for the runner** — the runner produces Generation Records only; a separate invocation handles judging (see Judge-invocation mechanics below).
- **Error handling**:
  1. Timeouts sized per call type — short/conservative for load/unload; generation timeouts derived from `max_tokens` against the slowest feasible tok/s tier (~1.3-1.9 tok/s CPU-offloaded), with a generous margin.
  2. Per-task retry-then-skip-and-continue — a small fixed retry count with short backoff, then the entry's `status` is set to `failed` (`attempts`/`last_error`/`retryable` updated on its plan entry, per the schema above) and the runner moves on. A single task failure never aborts a model session or the batch. A partial Trial Group left behind by a skipped sample is valid and usable — see Sampling & determinism policy above.
  3. Circuit breaker at the model-load level — N consecutive (2-3) model-load failures aborts the whole batch (signals server death, not per-model issues); a model that fails to load after its own retries has just its plan slice marked `failed` and skipped.
- **Resumability**: every Generation Record is written to a temp file, renamed to its final path only on successful complete write — file-exists is always a valid "done" check, never partial. The run-plan file itself is rewritten via the same atomic temp-file-then-rename pattern every time an entry's `status` changes. Resuming is never automatic — identical CLI args do not silently resume. Resuming requires explicit `--resume <plan-file>`, which reloads that exact plan, scans for entries not already `done`, and continues the remainder in original order.
- **Storage handoff**: flat-file writes only — the runner never touches any index/query layer, keeping that layer genuinely swappable later without touching the runner.

### Judge-invocation mechanics (ticket 11, checks folded in per ticket 09's amendment)

- **Discovery: content-level scan-and-diff**, not a filename convention. The pass reads every existing Judgment Record (`run_id` + `judge.tier`) and every existing Check Record (`run_id`), builds lookup sets, diffs against every Generation Record's `run_id` (and, for checks, whether its task declares any) to find the backlog.
- **Three independent sub-passes, not one interleaved loop**:
  1. **Check sub-pass** — no model load required at all; can run standalone without LM Studio running.
  2. **Local-judge sub-pass** — loads the single designated Local judge model once, processes its whole backlog, unloads once.
  3. **Cloud-judge sub-pass** — always runs after the Local-judge sub-pass completes, uniformly regardless of `cloud_sampling.strategy` (the `boundary` strategy depends on Local scores existing; one invariant order is simpler than branching per-strategy).
  Check and Local-judge sub-passes have no ordering dependency on each other.
- **Cloud-tier selection is a deterministic function of the record** (e.g. a stable hash of `run_id` salted by `batch_id` against the batch's target percentage) — not a fresh random roll per invocation, so re-running against a growing batch never re-samples records already decided against, with no extra "considered but skipped" state to persist.
- **Invocation is a deliberate manual step**, its own separately-invoked command — never auto-chained after a test-runner batch. Within an invocation, Local-tier and Check sub-passes are unconditional over their backlog (no sampling); only Cloud-tier is sampled.
- **Error handling**: ticket 08's per-call-type timeouts and retry-then-skip-and-continue carry over unchanged. New failure category: a judge response that fails to parse into the `score`/`rationale`/`failure_modes` shape counts as just another failed attempt under the same retry counter — no distinct handling path, no re-prompt mechanism. After retries exhaust, skip and continue; no Judgment Record is written, so the record stays "missing" and is retried by the next invocation's scan. New circuit breaker: N consecutive parse failures across different records aborts the whole sub-pass.
- **Resumability**: no `--resume` flag needed — discovery is always a live scan-and-diff, so every invocation is inherently resumable; an interruption just leaves records unjudged for the next invocation to find.
- **Cloud-judge data handling**: the API key is read from `.secrets/cloud-judge.json` (gitignored, never embedded in any record). Only the minimum data a judgment needs leaves the machine — task prompt, model response, rubric text, task category/dimension context — never the full Generation Record (no model-registry snapshot, `deployment_config`, performance stats, or other machine/environment metadata). No automated redaction/PII-scrubbing step is built; instead this is an authoring-time caveat — core-suite and ad-hoc task prompts are expected to stay synthetic/generic content, since a core-suite task's records may get cloud-sampled. No hard dollar budget is specified here — the `cloud_sampling` strategy above is the only cost control, by bounding how many records get sent at all; consistent with the "judge cost isn't a hard constraint" standing preference (see Further Notes), now extended to cloud spend. Using the cloud provider's CLI/API to monitor actual spend and trigger alerts/automated termination is flagged as a future investigation item, not built as part of this spec.

### Agent skills vs. deterministic scripts (ticket 10) — general policy for all current and future harness operations

- **Every operation's core is a fully standalone deterministic script** — usable directly from a terminal with full flags, help text, and sane defaults, zero LLM or skill involvement required. This holds for the test-runner, the judging pass, and any future operation (add-model, launch-quant-study, etc.).
- **Mutations never get written by a skill directly.** A skill's role for any mutating operation is: converse to collect/derive parameters, assemble the exact underlying script invocation, show it, and execute it itself only after explicit human go-ahead. This confirm-then-run gate applies uniformly — no cheap-operation exception.
- **Reads get no formal skill at all** — once file locations/schema are documented in `CONTEXT.md`, any session can answer state questions by reading the JSON directly.
- **Mutating skills are one-per-operation**, not a single umbrella "harness-ops" skill.

## Testing Decisions

- **What makes a good test here**: test external behavior (a script's output given its inputs — CLI args, files on disk, HTTP/subprocess responses), not internal structure. Given the "flat JSON, immutable, human-diffable" design, most correctness lives in pure data transformations, which should be tested directly with real inputs and real temp-directory file I/O rather than mocked — mocking the filesystem for a plain read/write module under test buys nothing here.
- **Seams** (see conversation with user confirming this before spec was written): two thin, fakeable boundaries around actual external services; everything else is tested directly.
  - **LM Studio client** (wraps `lms load`/`unload` subprocess calls and LM Studio's REST v1 calls) — the one boundary the test-runner and the judging pass's Local-judge sub-pass call through. Faked in tests to avoid depending on a running LM Studio instance and real model weights.
  - **Cloud-judge client** (wraps the external cloud judge API call) — a separate seam from the LM Studio client, since it's a materially different integration: external paid service, API-key auth, no load/unload lifecycle, and network/auth/rate-limit failure modes distinct from "local server is down." Faked in tests to avoid real API calls/cost.
  - Not seamed, tested directly with real inputs: run-plan expansion (registry + roster + suite state → plan tuples), the check-type library (pure functions over text), judge-output parsing (raw text → `score`/`rationale`/`failure_modes`), atomic write-then-rename, the judging pass's scan-and-diff discovery, and the Cloud-tier deterministic hash-selection function — all pure or plain-filesystem-I/O, run against real temp directories rather than a faked filesystem.
- **Modules to be tested** (once implementation begins, out of scope for this spec to write test code for): the LM Studio client and Cloud-judge client (against their fakes, verifying request shape and response handling including malformed/error responses); run-plan expansion; the six starter check types; judge-output parsing (including malformed judge output); atomic write-then-rename (including a simulated crash mid-write); scan-and-diff discovery; Cloud-tier hash-selection (determinism and stability under a growing record set); the model-outer/task-inner loop's load/unload minimization; retry-then-skip-and-continue and circuit-breaker behavior for both the runner and the judging pass; `--resume` plan-reload-and-continue behavior.
- **Prior art**: none yet — this is a greenfield repo with no code or tests written so far. The seam split above is the first testing-architecture decision for this project and should be treated as the pattern future harness scripts follow.

## Out of Scope

- **Any implementation** — this is a spec only; no Python code, task content, rubric text, or failure-mode vocabulary is written as part of this effort.
- **A queryable index/analysis layer** (SQLite or otherwise) over the accumulated JSON corpus — no defined consumer exists yet within this spec's destination; deferred to a later effort once the corpus and real query patterns exist.
- **The "why models differ" analysis/reporting workflow** — the intended consumer of the index layer above; deferred alongside it.
- **A locally-running app or persistent UI/service** — closed per ticket 15; CLI/skills calling `lms`/a wrapper CLI is sufficient, no workflow friction has been felt yet to justify one.
- **Code reasoning as a core-suite category** — closed per ticket 16; early manual testing was unsuccessful, stays available only as an ad-hoc probe.
- **Multi-turn dialogue consistency as a core-suite category** — closed per ticket 18; no multi-turn Generation Record shape is designed here, stays available only as an ad-hoc probe.
- **Scheduled/automated invocation** (e.g. via n8n) of the test-runner or judging pass — closed per ticket 17; manual invocation stands, considered trivial to bolt on later over the existing CLI scripts if ever wanted.
- **Automatic local/cloud judge disagreement reconciliation** — disagreement is purely observational, left to future query-layer analysis.
- **JSON schema-conformance checking** as a check type — excluded from the starter set per ticket 13; would need its own future scoping ticket.
- **Seeded/reproducible sampling** — deliberately unseeded per ticket 04, since seed portability isn't guaranteed cross-architecture.
- **Automated PII redaction on cloud-judge submissions** — closed per ticket 28; task content is expected to stay synthetic/generic, handled as an authoring-time caveat rather than a scrubbing pass.
- **An explicit cloud-judge spend budget/ceiling** — closed per ticket 28; the existing cloud-sampling strategy is the only cost control specified here. Cloud-provider spend monitoring/alerting is noted as a future investigation item, not built now.
- **A per-entry override of a Batch Record's config** — closed per ticket 27; a batch's `cloud_sampling`/`weights` apply uniformly to every Generation Record sharing its `batch_id`, by construction (one invocation, one batch).

## Further Notes

- **Hardware**: AMD Ryzen 9 5900XT (16-core), 128GB DDR4 RAM @2667MHz, Nvidia RTX 3080 10GB VRAM, 2+TB NVMe, LM Studio as the local runtime. 7-8B dense fits to Q6_K comfortably (~130-140 tok/s); 13-14B dense is a borderline Q4 fit (~75-80 tok/s); 30B+ dense doesn't fit in VRAM (~1.3-1.9 tok/s CPU-offloaded, usable within a ~48hr batch budget but not a strict overnight window); Mixtral-class MoE doesn't fit either but is comfortably overnight-usable (~7-12 tok/s) via expert-only CPU offload. Q4_K_M is the quality floor for any judge model. Set a high-performance Windows power plan before long batch runs to avoid mid-run throttling.
- **Standing preference**: don't over-architect storage — flat JSON is the deliberate, sole persistence layer for this spec's destination.
- **Standing preference**: judge cost isn't a hard constraint — a slow local judge can run its backlog overnight. Extended (ticket 28) to explicitly cover cloud-judge API spend, not just local judge TPS/time; the cloud-sampling strategy is treated as sufficient cost control on its own. Future item, not yet built: cloud-provider spend monitoring/alerting/auto-termination, if cost ever becomes a real concern.
- **Standing preference**: multi-day batch runs (up to ~48hr) are acceptable if they yield valuable insight — this machine isn't the user's only computer, so a strict ~8hr overnight window isn't the feasibility cutoff. Re-evaluate if the ~48hr figure ever becomes a real constraint.
- **Standing preference**: this harness prioritizes reasoning, coherence, semantic capability, and intent adherence over factual-recall correctness — this bias intentionally shapes task-taxonomy design, judge rubric design, and model-metadata scope (e.g. why the registry deliberately excludes benchmark/leaderboard scores) away from factuality-benchmark framing.
- **Clarification**: "deterministic" in the Agent skills vs. deterministic scripts policy describes a script's control-flow/orchestration (same inputs → same calls, same file writes) — not model output, which stays deliberately unseeded per the Sampling & determinism policy above. The two aren't in tension; they describe different layers.
- **Assumption**: this harness assumes single-invocation-at-a-time use — one operator, one machine. No locking/concurrency protection is designed for two simultaneous runner or judging-pass invocations writing the same directories; this is an accepted scope boundary, not a deferred decision.
- LM Studio's own failure/error-shape documentation is thin (confirmed via primary-source research in ticket 01) — the test-runner and judging pass's error handling should expect to be hardened empirically once real implementation begins, since documented error shapes for load/unload failures and server-side timeouts don't exist.
- Full wayfinding history (every resolved ticket, research findings, and the map's decision log) lives at [.scratch/local-llm-eval-harness/map.md](./map.md) for anyone implementing against this spec who wants the full reasoning behind a given decision.
