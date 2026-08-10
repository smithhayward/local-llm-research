# Review of `spec.md`

## Overall assessment

The design is thoughtful and unusually explicit about measurement goals, immutability, independent checks, and unattended execution. It is close to an implementation blueprint, but several parts still cannot be implemented consistently without inventing policy. The highest-risk gaps concern the lifecycle of re-judgments and re-checks, the fidelity of resumed plans, the meaning of ad-hoc records in the batch/judging model, and the identity/overwrite rules for immutable files.

## High-priority findings

### 1. Re-judging is incompatible with discovery and filenames

The spec says a Generation Record may be judged more than once, and that rubric edits should permit re-judging with a new `rubric_version` (`spec.md:108`, `spec.md:196`). However, discovery keys existing judgments by `run_id + judge.tier` (`spec.md:266`), while the Judgment filename contains only `run_id_short` and `judge_tier` (`spec.md:108`). A second local judgment would therefore either be treated as already complete or collide with the first file. The same issue applies to deliberate re-judgment after a prompt/rubric/model change.

Define judgment identity and version-selection semantics. For example, include `judgment_id` or a judgment-policy fingerprint in the filename, and make discovery key on the exact intended judgment version. Specify whether the default pass creates a new judgment after rubric changes, whether old judgments remain eligible for comparison, and how `overall` weights are tied to the judgment's batch/configuration.

### 2. Re-running checks conflicts with immutable Check Records

The spec explicitly says checker logic can be fixed and re-run against existing Generation Records (`spec.md:203`, `spec.md:222`), but it also requires at most one Check Record per Generation Record and discovery to skip any `run_id` that already has one (`spec.md:109`, `spec.md:266`). An immutable file cannot be updated in place, so the promised re-run has no defined persistence path.

Choose one policy: versioned Check Records (with checker-library/version identity in the filename and discovery key), or a deliberate replacement/archive operation that preserves the old record. Also define how a changed task declaration is identified, since the Generation Record currently does not visibly snapshot its checks or their version.

### 3. Resume does not preserve the model snapshot it claims to preserve

The plan snapshots task content and resolved sampling/deployment settings, but it stores only `model_id` (`spec.md:230-254`). On a resume days later, the runner is expected to replay the original plan even if registry state changed; nevertheless, the Generation Record embeds the registry entry “as of run time” (`spec.md:106-107`). A registry refresh or manual override between attempts can produce different metadata snapshots for records in the same Trial Group and batch.

Snapshot the resolved model-registry entry (or a content hash plus an immutable registry snapshot) in each plan entry, and define whether resume requires the model key and loaded model metadata to match. If a model is unavailable or its metadata changes, specify whether the entry fails, pauses, or may proceed with an explicitly recorded deviation.

### 4. Ad-hoc records still have an unresolved cloud-judging contract

The spec now clearly says Local judging includes ad-hoc records and that ad-hoc records omit `batch_id` by default (`spec.md:193`, `spec.md:197`). Cloud judging, however, is selected from the owning Batch Record's `cloud_sampling` configuration (`spec.md:110`, `spec.md:193`, `spec.md:272-276`), and the batch rule says one runner invocation creates one batch even though ad-hoc runs do not get one by default (`spec.md:198`, `spec.md:229`). It is not defined whether ad-hoc records can be cloud-judged, what sampling config they use, or whether an ad-hoc invocation creates a Batch Record.

State the matrix explicitly: core-suite/ad-hoc × local/cloud, including default eligibility, required identifiers, weights, and sampling policy. If ad-hoc cloud judging is unsupported, the cloud sub-pass must exclude it deterministically; if supported, define an explicit ad-hoc batch/configuration mechanism.

### 5. Batch configuration is absent from the materialized plan

Every plan entry is said to share one `batch_id`, but `batch_id`, cloud-sampling settings, and dimension weights are absent from the run-plan schema (`spec.md:230-253`). The plan also does not snapshot which rubric/failure-vocabulary versions the eventual judgment is supposed to use. If a plan is resumed after a Batch Record, rubric, or judging configuration changes, it is unclear which policy applies to the newly generated records.

Add `batch_id` and the resolved batch-policy snapshot to the plan, or define an authoritative immutable Batch Record that is always referenced and created before plan execution. Specify whether resuming an existing plan may use a later rubric or only the policy captured at plan creation.

## Medium-priority findings

### 6. Immutable-write and filename rules are incomplete

Atomic temp-file rename prevents partial files but does not by itself guarantee no overwrite. The collision rule only discusses the shortened `run_id` (`spec.md:113`); it does not define exclusive creation for a full-ID collision, nor does it address two judgments with the same timestamp/model/task/tier. Model IDs commonly contain `/`, `:`, or other characters that may be invalid or ambiguous in filenames.

Define UTC timestamp formatting, a filename-safe encoding for Model IDs and Task IDs, exclusive-create behavior, and the response to a full-ID collision. Prefer putting the unique `judgment_id`/`check_id` in filenames where multiple immutable versions are allowed.

### 7. Deployment Config mixes requested and observed values without a complete contract

The spec says GPU offload and MoE expert offload come from requested CLI values, while other fields are “auto from the loaded-instance config” (`spec.md:107`, `spec.md:227-228`). It simultaneously says API read-back is unreliable. The source, default, unit, nullability, and failure behavior for `context_length_used`, `eval_batch_size`, `parallel`, flash attention, KV-cache offload, and experts-per-token are therefore unclear.

Define `requested`, `observed`, and `unknown` semantics, or state that all fields are requested configuration only. Specify validation and comparability behavior when LM Studio accepts a load but does not expose the effective value.

### 8. Cloud sampling algorithms are still not normative enough

The strategy names and deterministic-hash principle are specified, but percentage rounding, fixed-count overflow, tie-breaking, hash input, and missing-local-judgment behavior remain deferred (`spec.md:193`, `spec.md:272`). `boundary` is especially unstable over a growing backlog: the extreme records can change as new local scores arrive, so a record's prior selection decision cannot be inferred solely from its own hash.

Define each strategy as an algorithm with stable ordering and snapshot semantics. Decide whether boundary selects a fixed cohort once per Batch, is recalculated on every invocation, or records a durable selection decision. Include strategy parameters and the algorithm version in the Batch Record.

### 9. Task identity and markdown parsing still need a normative contract

The spec promises append-only Markdown authoring and pre-run validation, but it does not define the exact task-entry grammar, required task fields, task-ID uniqueness across categories, multiline prompt rules, escaping, or how `suite_version` is incremented (`spec.md:147-151`). The worked example is delegated to ticket 23 rather than incorporated into the spec's contract.

Include one normative minimal category/task example and validation rules. Define whether task IDs are globally unique, what the `task_content_hash` covers, and whether a task's checks/rubric context are included in that snapshot.

### 10. Judge output and failure-tag validation are underspecified

The Judgment Record requires four integer scores, rationale, and controlled failure tags, but there is no precise response format or validation policy for missing dimensions, out-of-range values, duplicate/unknown tags, empty rationale, Markdown fences, or partially parseable output (`spec.md:108`, `spec.md:274`). “Fails to parse” is a retryable category, but the boundary between parse failure and an invalid semantic value is undefined.

Specify a versioned judge-output schema and normalization rules. Define which validation failures are retryable, how unknown failure tags are handled, and whether a locally generated judgment records the exact judge prompt/template version and model configuration.

### 11. Trial-group invariants are not enforced

The Trial Group definition requires records to differ in exactly one deliberate factor, while `controls` can alter multiple underlying fields, and the optional as-recommended/quantization passes are selectively assembled (`spec.md:157-159`, `spec.md:170`). There is no plan-time validation that prompt, task version, deployment configuration, and all non-control settings are held constant.

Define the baseline and allowable control dimensions, and make plan materialization reject a malformed or confounded Trial Group. Clarify whether repeated samples with an overridden category preset remain one group and how expected group membership is represented when samples fail.

## Risk and completeness gaps

- The runner's circuit-breaker semantics need precise counters and reset rules: retries versus distinct models, load failure versus unload failure, and what happens to later entries after abort (`spec.md:257-261`).
- The registry's auto-derived metadata needs explicit unknown/ambiguous states and override precedence. In particular, parameter-shape parsing should never silently classify an unrecognized model as dense or MoE (`spec.md:106`, `spec.md:167`).
- Anchor promotion is intentionally human judgment, but the spec does not define eligibility, unavailable/deleted-anchor handling, or how an atomic promotion coordinates registry and roster updates (`spec.md:167-185`).
- The “sole persistence layer” is clear, but there is no schema-validation or migration policy for hand-edited registry, roster, suite, rubric, and plan files. A malformed roster or registry should fail before consuming GPU time.
- Cloud data handling says synthetic prompts are expected but provides no operational guardrail, provider/model configuration, retention policy, or behavior for API errors/rate limits. This is a material privacy and cost risk even if spend is not a hard constraint (`spec.md:276`, `spec.md:308`).
- The testing section lists modules and seams but lacks acceptance criteria for power-loss recovery, duplicate invocation, re-judgment, changed registry/task files during resume, and boundary sampling stability—the areas most likely to corrupt comparability.

## Recommended implementation gate

Before coding, add a compact normative contracts section covering:

1. versioned identity and discovery for judgments/checks, including re-runs;
2. ad-hoc versus core-suite batch and cloud eligibility;
3. complete plan and model-snapshot semantics for resume;
4. immutable-write, filename, timestamp, and locking rules;
5. deployment requested/observed-value semantics;
6. task Markdown, judge-output, and Trial Group grammars; and
7. deterministic cloud-sampling algorithms and acceptance tests.

With those decisions made, the architecture is a sound foundation. Without them, separate implementers can produce valid-looking JSON corpora that disagree about what was judged, what was comparable, and whether a resumed or re-run result supersedes an earlier one.
