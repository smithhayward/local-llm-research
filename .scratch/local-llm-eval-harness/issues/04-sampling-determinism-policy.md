# Sampling / determinism policy

Type: grilling
Status: resolved

## Question

What must be held constant across models for a comparison to be considered fair — temperature, top_p/top_k, seed, system prompt, max tokens, stop sequences? Where should model-specific defaults (e.g. a model's recommended chat template or sampling settings) override the fixed policy, if ever? Does the policy differ between the core suite (needs comparability) and ad-hoc probes (doesn't)?

## Answer

**Core stance**: fixed-by-default, **per-category** (not one global preset), with a transparent override mechanism — same auto-with-override pattern already used for `base_model_id` and params in the metadata schema. Per-category because categories were chosen to stress different dimensions and a uniform setting would work against that (e.g. reasoning wants stability, long-form generation wants expressiveness); testing across the full spectrum of settings per task would waste time on combinations already known to be worse for that task type.

**Determinism**: non-zero temperature with repeated sampling, **not** temperature=0/greedy. Consistency under repetition is treated as part of what "coherent"/"reasoning-sound" means for this harness's standing preference (process quality, not single-shot correctness) — variance itself is a first-class signal, not noise to eliminate.

**Trial-group mechanism** (generalizes variance-sampling and the as-recommended pass into one concept): Generation Records that differ by exactly one deliberately-controlled factor share a `trial_group_id`, plus a `controls` object (a map, not parallel arrays — avoids array-length-sync issues and stays directly queryable by key) naming what's varied and its value, e.g. `{"sample_index": 2}` or `{"sampling_preset": "as_recommended"}`. Multi-variate designs are just more keys in the same map. Every core-suite task execution is, by design, part of a trial group (see N below); ad-hoc runs may use the same mechanism but aren't required to.

**Sample count**: **N=3** per task as the default trial-group size (a convention, matching the same "proportionate to what one person can maintain" reasoning as the taxonomy's 3-tier/2-3-task convention — raise it later per-category if warranted, not a hard ceiling).

**Seed**: **unseeded**. Seed portability isn't guaranteed across different model architectures/backends, so fixing seeds would imply a cross-model control it can't actually deliver — the trial-group repeated-sampling already captures real variance directly.

**System prompt**: a per-category header field (alongside temperature/top_p/max_tokens/stop-sequences in the category's markdown file, per the taxonomy ticket's authoring format), falling back to one suite-level baseline default when a category has no specific reason to override it.

**As-recommended pass**: available via the trial-group mechanism (`controls: {"sampling_preset": "as_recommended"}`, using the model publisher's own recommended settings instead of the category default) but **optional/selective, not run systematically** for every model/task — doubling every core-suite run isn't proportionate to the ~48hr batch budget given many models won't diverge much from the fixed default anyway. Use it when a specific result looks off and you want to check whether settings explain the gap.

**Ad-hoc runs**: exempt from this policy entirely — no fixed preset, no required trial grouping, no override bookkeeping. Free-form is the point.

**`sampling_params` object shape** (per Generation Record, category-default or override values — always the actual values used, so the record stays self-contained):
```json
{
  "temperature": 0.0,
  "top_p": 0.0,
  "top_k": 0,
  "max_tokens": 0,
  "stop": ["..."],
  "system_prompt": "...",
  "preset_source": "category_default | override",
  "override_reason": "..."          // present only when preset_source is "override"
}
```
Plus two new top-level fields on the Generation Record (siblings of `sampling_params`, not nested inside it): `trial_group_id` (uuid) and `controls` (map, as above).

**Exact numeric defaults per category** (actual temperature/top_p/max_tokens/stop-sequence/system-prompt values for each of the five categories) are suite-authoring content, not this ticket's job to enumerate — set when each category's markdown file is written, per the taxonomy ticket's format. General guidance to carry forward: lower temperature suits Multi-step Reasoning and Constrained Instruction-Following (stability matters more there); moderate-to-higher temperature suits Long-form Generation and Ambiguity & Nuance Resolution (expressiveness matters more there).

## Amendment (2026-08-09)

Clarifying, not changing, the Trial Group mechanism: a `controls` entry can represent one *conceptual* factor even when that factor changes several underlying settings together — e.g. `{"sampling_preset": "as_recommended"}` may shift temperature, top_p, and other sampling fields all at once, and `{"quantization": "Q4_K_M"}` swaps the entire model file. Both are still "exactly one deliberately-varied factor" in Trial Group terms as long as everything outside that factor (prompt, task, deployment config unrelated to the swap) stays fixed — the rule is about how many *decisions* differ between records, not how many *fields* change as a consequence of that one decision.
