# Review of `spec.md`

## Overall assessment

The spec has a strong measurement intent, a useful domain vocabulary, and good separation between generation, checking, and judging. It is not yet implementation-ready, however. The largest problems are contradictory storage statements, an unresolved boundary between core-suite and ad-hoc records, and missing contracts for plans, task files, failures, judge selection, and batch membership. Those gaps are likely to produce incompatible implementations and make later comparisons less trustworthy.

## High-priority findings

### 1. The record model is internally contradictory

`spec.md:92` says there are five immutable record types, but `spec.md:98` says `records/` contains all four machine-created per-event types. The model registry is also an array in a mutable `models/registry.json` (`spec.md:93`), so it is not immutable in the same sense as the event records. The list appears to count the registry as a record type while the directory statement excludes it.

Decide whether the canonical model registry is a mutable catalog or an immutable record collection, then state the exact count and ownership of each persisted artifact. Also define how registry refreshes are atomic and how a registry entry is updated without changing historical Generation Record snapshots.

### 2. The spec conflicts with ADR-0001 about the query/index layer

The ADR says a derived, rebuildable query/index layer is part of the intended architecture, while `spec.md:91`, `spec.md:247`, and the Solution section say a query/index layer is explicitly out of scope or “no database of any kind.” The ADR's consequences also require tooling to preserve enough information for rebuilding an index.

Clarify the boundary: for example, “no index is implemented in this effort; future indexes must remain derived from JSON.” If the stronger “no database of any kind” rule is intended, the ADR should be reopened or amended because the current spec does not faithfully implement it.

### 3. Core-suite, ad-hoc, and Batch semantics are not coherent

`spec.md:94` allows both run kinds in a Batch, while `spec.md:143` exempts ad-hoc runs from fixed sampling and trial groups. A Batch nevertheless owns cloud sampling and Judged Dimension weights (`spec.md:97`), and the judging pass discovers all Generation Records (`spec.md:216`). It is therefore unclear whether ad-hoc records receive Local/Cloud Judgment Records, whether they can be in a Batch, what weights apply to them, and whether they are included in the default backlog.

Define explicit eligibility rules, such as: core-suite records must have a Batch and are judged by default; ad-hoc records have no Batch and are never auto-judged unless explicitly selected. If ad-hoc records can be judged, specify which sampling, rubric, and selection settings apply.

### 4. Failed work has no defined persistence shape

The runner is required to retry, skip, continue, and “mark” failed task entries or model slices (`spec.md:209-210`), but the five record definitions do not include a failure record or a failure status in a Generation Record. A missing Generation Record is indistinguishable from a task that was never planned, a process interruption, or a skipped task. This also conflicts with the claim that a file's existence is a reliable completion signal (`spec.md:211`).

Specify a durable failure artifact or a plan-entry status file, including error category, attempts, timestamps, command/configuration, and whether the item is retryable. Define whether failed entries count as completed for resume and judging discovery.

### 5. The materialized plan contract is incomplete

`spec.md:204` describes plan tuples, while `spec.md:211` requires resuming the exact plan, but it does not define the plan schema, plan identity, CLI provenance, suite/category snapshots, deployment configuration, retry policy, or how a plan entry's `run_id` is generated. It also does not say whether the plan contains fully materialized prompts/settings or only references to live task files.

Make the plan self-contained enough for exact replay: include immutable task content or a content hash, model metadata identifiers, resolved sampling/deployment configuration, trial-group/control values, generated run IDs, and the invocation/configuration snapshot. State that `--resume` never re-reads mutable registry, roster, or suite state except perhaps to validate availability.

## Medium-priority findings

### 6. “Immutable” records lack an integrity and collision policy

The filename uses a shortened `run_id` (`spec.md:94`) but no ID format, length, collision handling, or canonical timestamp format is defined. Atomic rename prevents partial files but does not prevent duplicate IDs, accidental overwrite, or edits after creation. Judgment and Check filenames also use timestamps, which can collide under concurrency.

Define UUID/ULID or an equivalent collision-resistant ID policy, whether final writes use exclusive-create semantics, and whether records include content hashes or schema versions. Specify UTC timestamps and filename-safe encoding for Model IDs and Task IDs.

### 7. Task-file authoring is underspecified for a markdown-driven system

The spec promises that markdown append operations require no code changes (`spec.md:130`) but does not define parsing boundaries, required fields, unique task-ID rules, escaping, multiline prompt syntax, malformed-entry behavior, or how `suite_version` is bumped. “Structured `checks:` block” is not enough to implement interoperably.

Provide a normative minimal example for a category and task, including IDs, prompt, difficulty, checks, answer-extraction configuration, and version. Define validation behavior before a batch starts and whether invalid tasks fail the whole plan.

### 8. Judge selection and rubric versioning are missing

“Strongest locally-available model” and “designated Local judge” are used as if they were the same thing (`spec.md:174`, `spec.md:219`), but no source of truth or selection algorithm is specified. The rubric and failure vocabulary are mutable hand-authored files, yet Judgment Records do not snapshot their versions or content hashes. Re-judging could silently produce incomparable scores.

Define an explicit Local judge Model ID per invocation or configuration file, fallback behavior, and model-load feasibility checks. Snapshot rubric/failure-vocabulary versions or hashes, plus the judge prompt/template version, on every Judgment Record.

### 9. Cloud sampling strategies are named but not defined

`random`, `boundary`, and `fixed_count` have no normative parameters or algorithm (`spec.md:97`, `spec.md:222`). In particular, “boundary/inconsistent-score targeting” is mentioned in the user stories, but the implementation section only describes boundary as depending on Local scores; it never defines extremes, disagreement, ties, minimum/maximum counts, or behavior when the backlog is smaller than the target.

Specify target semantics, deterministic ordering, tie-breaking, hash inputs, percentage rounding, fixed-count overflow, and what happens when Local judgments are missing or fail. Clarify whether the sampling decision is stable for a record across changes to the Batch target.

### 10. The independent-check requirement conflicts with the Check Record's derived fields

The spec says checks have no shared context with the judge (`spec.md:179`), which is sensible, but `spec.md:181` requires `failure_mode` on every check and `all_passed` as a materialized aggregate without defining how failure tags are assigned or how malformed task declarations/check execution errors are represented. The phrase “failure mode” could be mistaken for a judge result.

Define check execution errors separately from response failures, the allowed null/omitted shape for passing `failure_mode`, and a deterministic mapping from each failed check to a shared Failure Mode Tag. State that `all_passed` is true only when every declared check executed and passed.

### 11. The final-answer extraction contract is too ambiguous for reliable scoring

`spec.md:192` combines a standard `Answer:` suffix with “last-line regex extraction” but does not specify case sensitivity, whitespace, multiline answers, punctuation, code fences, duplicate Answer markers, numeric parsing, NaN/infinity, or whether the expected value is scalar-only. A parser can easily produce different results across implementations.

Define one grammar and precedence order, preferably as a named versioned extractor. Define extraction failure, parse failure, and mismatch as distinct outcomes, with examples and exact `detail.expected`/`detail.actual` types.

### 12. Deployment comparability is asserted but not enforceable

The runner records requested GPU/offload values (`spec.md:203`), but there is no definition of the Deployment Config schema, defaults, units, or validation that the requested values were accepted. LM Studio load failures and read-back limitations are acknowledged in `spec.md:264`, so records may claim comparability based only on intent.

Define required fields and units, distinguish requested from observed/effective configuration, and state whether an unverified load is usable, failed, or merely annotated. Also specify whether CPU thread count, batch size, flash attention, KV-cache quantization, and other relevant runtime settings are in or out of scope.

## Completeness and risk gaps

- No schema version appears on Generation, Judgment, Check, Batch, or plan artifacts. A “suite_version” alone cannot evolve record formats.
- The Batch ownership rule is unclear when a runner invocation creates multiple Batches, resumes a plan, or mixes models/tasks with different settings. State whether `batch_id` is generated once per invocation and whether all plan entries must share weights/sampling policy.
- Repeated samples are described as `N=3`, but the CLI contract does not define whether N is overrideable, whether sample indices are contiguous, or whether a partial Trial Group is valid after failures.
- The “as-recommended” pass can vary sampling settings while the Trial Group definition says members are identical except for exactly one Control. The spec should define the baseline and verify that all other fields, including Deployment Config and prompt, are identical.
- Model metadata parsing and Architecture Type derivation are treated as automatic, but no accepted input grammar, unknown state, or manual override precedence is defined. A missing/ambiguous parameter shape must not silently classify a model as dense or MoE.
- Anchor promotion has no deterministic comparison rule, evidence threshold, eligibility rule, or handling for a deleted/unavailable anchor. “Outperforms” is not operationally defined.
- The Cloud judge introduces API keys, data egress, cost, rate limits, provider/model identity, and privacy concerns, but the spec has no configuration, redaction, retention, or failure policy for those risks.
- No concurrency/locking policy is defined for two runner or judging invocations writing the same directories. Atomic individual files do not prevent duplicate work or roster/registry lost updates.
- Performance fields are called “all from the API” (`spec.md:94`), but the expected units, nullability, and behavior when LM Studio omits a metric are unspecified.
- The spec says “deterministic scripts” while deliberately using unseeded generation (`spec.md:141`, `spec.md:229`). The scripts can be deterministic in planning and persistence, but generation outputs are not reproducible; this distinction should be explicit.
- The testing section lists desired modules but does not define acceptance criteria for schema validation, end-to-end batch recovery, malformed suite data, duplicate records, unload failure, power loss, or cloud sampling stability.

## Recommended readiness gate

Before implementation, add a short normative “Contracts” section covering:

1. artifact schemas, schema-version policy, IDs, timestamps, and atomic/exclusive writes;
2. core-suite/ad-hoc/Batch eligibility and judging rules;
3. materialized plan and failure-state schemas;
4. task markdown and final-answer grammar;
5. Local/Cloud judge selection, prompt/rubric versioning, and sampling algorithms;
6. Deployment Config and metadata parsing/unknown-value behavior; and
7. locking, secrets/data-egress, and recovery behavior.

With those contracts resolved, the current architecture is a reasonable foundation. Without them, implementation can begin, but the resulting corpus will be difficult to compare, resume, or audit consistently.
