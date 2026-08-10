# Local LLM Evaluation Harness

Evaluates and compares locally-run LLMs (via LM Studio) on reasoning, coherence, semantic capability, and intent adherence — deliberately not factual-recall correctness. That framing scopes every capability-related term below: this is not a generic knowledge-benchmark project.

## Language

**Model ID**:
LM Studio's own identifier for one specific quantized variant of a model — the primary key of a model registry entry. One per quantization variant, not one per underlying model.
_Avoid_: model name, model (too vague — could mean the variant or the underlying model)

**Base Model ID**:
The identifier shared by every quantization variant of the same underlying model, letting variants be grouped for analysis (e.g. isolating quantization effects). Derived automatically from a Model ID by naming convention, with a manual override when the convention doesn't parse cleanly.
_Avoid_: model family, base model (as a bare noun — use Base Model ID)

**Architecture Type**:
Whether a model is dense (every parameter active on every token) or MoE (mixture-of-experts — only a subset of parameters active per token). Derived automatically from whether the model's parameter count is expressed as a single figure or a total/active pair, with a manual override when that shape doesn't parse cleanly.
_Avoid_: model type, MoE flag

**Total Params / Active Params**:
Total Params is a model's full parameter count. Active Params is the subset actually used per token. The two are equal for dense models; for MoE models, Active Params is smaller and is generally the more relevant figure for reasoning about both speed and capability.
_Avoid_: param count (ambiguous between the two)

**Generation Record**:
An immutable record of one execution of a model against one task — the model's snapshot, task, sampling and deployment configuration, prompt, response, and performance stats, captured together at the moment it happened.
_Avoid_: run, test, execution (all ambiguous between "the act of testing" and "the record produced" — Generation Record always means the record)

**Run Kind**:
Whether a Generation Record belongs to the core suite (governed task taxonomy, comparable across models) or is ad-hoc (exploratory, free-form task identification).
_Avoid_: suite type, test mode

**Deployment Config**:
The GPU/CPU offload settings under which a Generation Record's model ran. Captured because differing offload settings break comparability between otherwise-identical runs; required on every core-suite Generation Record.
_Avoid_: runtime settings, load config

**Judgment Record**:
A scored assessment of a Generation Record, produced by a judge and linked to it by identifier rather than embedded within it — allowing multiple judgments (e.g. from different Judge Tiers) of the same Generation Record without altering it.
_Avoid_: score, evaluation, verdict

**Judge Tier**:
Whether a Judgment Record came from the Local judge (default — the strongest locally-available model, judges every Generation Record) or the Cloud judge (a stronger external model, spot-checks a sample to calibrate the Local judge).
_Avoid_: judge type, judge level

**Trial Group**:
A set of Generation Records that are identical except for exactly one deliberately-varied factor, letting that factor's effect be isolated — e.g. repeated-sample variance, or a fixed-vs-as-recommended sampling preset comparison. Every core-suite Generation Record belongs to one.
_Avoid_: experiment group, variant set

**Control**:
Within a Trial Group, the specific factor being deliberately varied (e.g. `sample_index`, `sampling_preset`) and its value for a given Generation Record. A Trial Group with more than one Control is a multi-variate comparison.
_Avoid_: variable, parameter (too generic — Control specifically means "the thing being deliberately varied for comparison")

**Judged Dimension**:
One of the four cross-cutting axes a judge scores on every task, regardless of task category: Reasoning, Coherence, Semantic Capability, Intent Adherence. Not task categories themselves — a shared rubric shape applied uniformly across the whole core suite, each scored independently (1-5) on a Judgment Record, rolled up into a weighted `overall`.
_Avoid_: rubric category, scoring criterion

**Intent Adherence**:
Whether a response actually addressed what was asked — a Judged Dimension, distinct from the mechanically-checkable format/constraint compliance used for programmatically-scorable task categories.
_Avoid_: instruction-following (too easily conflated with checkable format compliance, which is a separate scoring path)

**Batch**:
A group of Generation Records sharing one cloud-judge sampling strategy and one set of Judged Dimension weights, recorded as its own linked record (`batch_id`) rather than repeated on every run.
_Avoid_: run group, test session, suite (Batch is orthogonal to Run Kind — a batch can mix core-suite and ad-hoc runs)

**Failure Mode Tag**:
A controlled-vocabulary label on a Judgment Record or Check Record flagging a specific way a response fell short (e.g. hallucination, format_violation) — captured alongside the numeric score and rationale so cross-model failure patterns are queryable without re-reading prose. One shared vocabulary across both record types, not separate lists.
_Avoid_: error type, issue tag

**Check Record**:
A deterministic, judge-agnostic record of whether a Generation Record's response passed its task's declared programmatic checks (e.g. format/constraint compliance, final-answer match) — linked to the Generation Record by `run_id`, produced unconditionally alongside (not instead of) Judgment Records for any task that declares checks. Supplements judged scoring rather than gating or replacing it; the two are scored fully independently.
_Avoid_: programmatic score, format check (too narrow — covers both constraint-checking and answer-matching)
