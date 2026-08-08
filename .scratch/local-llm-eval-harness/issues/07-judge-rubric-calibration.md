# Judge rubric & calibration design

Type: grilling
Status: resolved
Blocked by: 03

## Question

Given the task taxonomy ([Core task suite taxonomy](./03-core-task-suite-taxonomy.md)), what does the scoring rubric look like per task type/category for the LLM-as-judge role? How is the tiered judge workflow structured in practice (local judge scores every run; cloud judge samples what fraction, how often, and how are local/cloud disagreements reconciled or logged)? What does the judge need to capture beyond a numeric score to serve the "why models differ" goal (e.g. failure-mode tagging, rationale text)?

## Answer

**Dimension set revisited (amends ticket 03's resolved answer)**: the four cross-cutting judged dimensions from ticket 03 (reasoning, coherence, cohesion, semantic capability) were re-examined before building a rubric on top of them, since they'd been picked informally. Cohesion and Coherence were judged too easy for a judge model (especially the local/weaker tier) to reliably tell apart, and nothing in the original four captured whether a response actually addressed what was asked, as distinct from ticket 09's mechanical format-compliance check. Result: **Reasoning, Coherence, Semantic Capability, Intent Adherence** — Cohesion retired, its local-flow sense folded into Coherence; Intent Adherence added. Still four dimensions, still cross-cutting, still applied uniformly to every task category (no per-category N/A) per ticket 03's original "shared rubric" design — a mid-scale score on a weakly-exercised dimension is legitimately "acceptable," not necessarily mediocre; that's an anchor-text nuance, not a schema branch.

**Score shape** — `score` on a Judgment Record is now an object, not a placeholder:
```json
"score": {
  "reasoning": 1,          // 1-5 integer Likert
  "coherence": 1,
  "semantic_capability": 1,
  "intent_adherence": 1,
  "overall": 0.0            // weighted average of the four, per the run's batch weights (see below)
}
```
1-5 integer Likert per dimension: coarse enough for a local judge model to apply consistently across hundreds of runs, fine enough to separate models. `overall` is a weighted average, weights configurable per batch (see Batch record below), defaulting to an even 25% each. `overall` is computed once and stored on the immutable Judgment Record (denormalized, same self-containment principle as the model snapshot on Generation Records) rather than recomputed at query time — batch weights don't change after the batch exists.

**Anchor text**: one generic rubric, shared across all task categories, not authored per-category. Defines what each 1-5 point means per dimension in category-agnostic language. Rejected per-category anchor authoring (mirroring `suite/`'s per-category files) as unnecessary upkeep multiplication — the dimensions are already category-agnostic by design (ticket 03), so the anchors should be too.

**Rationale**: single holistic free-text field (unchanged shape from ticket 06's placeholder) covering the judge's reasoning across all four dimensions — not split per-dimension. Cheaper for the judge to produce at scale; the structured per-dimension scores already carry the granular signal.

**Failure-mode tagging**: new field on the Judgment Record, `failure_modes: []`, values drawn from a controlled vocabulary (not free text) so later analysis can query "which models hallucinate most" without re-parsing prose. The vocabulary itself lives in a shared, flat list file, grown frictionlessly (append a tag + one-line definition, no review gate) — same philosophy as ticket 03's suite expansion. Empty array when nothing notable.

**New schema surface: Batch record.** Cloud-sampling strategy and dimension weights both turned out to be "depends on the purpose of this test" decisions rather than fixed policy, and neither ticket 06's three record types nor the domain glossary had a place for that config to live. New record type:
```json
{
  "batch_id": "<uuid>",
  "created_at": "<ISO 8601>",
  "cloud_sampling": { "strategy": "random | boundary | fixed_count", /* strategy-specific params */ },
  "weights": { "reasoning": 0.25, "coherence": 0.25, "semantic_capability": 0.25, "intent_adherence": 0.25 },
  "notes": "..."
}
```
Generation Records gain a `batch_id` field referencing this. `cloud_sampling.strategy` defaults to `"random"` (with a configurable percentage) when unspecified — `"boundary"` (target score extremes / internally-inconsistent local scores) and `"fixed_count"` (constant N per batch regardless of size) are available when a batch's purpose calls for targeted review instead. This is additive to ticket 06's metadata schema, not a replacement.

**Tiered workflow in practice**: local judge (strongest locally-available model, per the existing Judge Tier definition) scores every Generation Record. Cloud judge samples per the owning batch's `cloud_sampling` config. Local/cloud disagreement is **purely observational** — no threshold flag, no mutation of either Judgment Record, no derived artifact. It's a query over Judgment Records sharing a `run_id` with differing `judge.tier`, left to the future SQLite query/analysis layer as part of the "why models differ" reporting work (still fog on the map). Deliberately no auto-reconciliation logic now: calibration is a reporting concern, not a runtime one, and building reconciliation machinery before the query layer exists would be premature.

**Design principle carried forward from ticket 06**: judgments stay separate, linked, immutable artifacts — this ticket only fills in shapes ticket 06 explicitly deferred (`score`, `rationale`) and adds one new record type (`Batch`) rather than touching Generation Record or Judgment Record's core structure.

**Amendments this creates elsewhere**:
- [Core task suite taxonomy](./03-core-task-suite-taxonomy.md) — dimension rename (see amendment note added there)
- [Metadata schema](./06-metadata-schema.md) — new Batch record, `batch_id` on Generation Record, finalized `score`/`rationale`/`failure_modes` shapes (see amendment note added there)
- `CONTEXT.md` glossary — dimension terms updated, new terms added (Batch, Intent Adherence, Failure Mode Tag)

**Not yet specified (carried to future tickets/implementation)**: the generic rubric's actual anchor text (1-5 wording per dimension) and the failure-mode tag starter vocabulary are described here by shape, not authored — this effort is spec-only, so the actual `rubric.md` / `failure-modes.md` content files don't exist yet, same status as `suite/`'s task files from ticket 03. File location/naming for both, and for `batch.json`, is deferred to the repo-layout fog item (blocked on ticket 08).
