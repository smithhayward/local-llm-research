# Batch of small spec clarifications

Type: grilling
Status: resolved
Blocked by: 06, 08, 09, 11, 21

## Question

Five smaller, lower-stakes gaps surfaced by an external spec review (`spec-review-chatgpt-2.md`), each independent and each resolvable in one decision:

a) Does a resumed Trial Group need a stronger guarantee that its records' embedded model-registry snapshots stay consistent, given plan entries only store `model_id` (a string), not a registry snapshot (`spec.md:106-107`, confirmed against [Materialized run-plan schema](./21-materialized-run-plan-schema.md))?
b) Does the `performance` fields' "omitted → recorded as absent/null, never fabricated" rule (`spec.md:107`) also extend to `deployment_config`'s six loaded-instance fields (`context_length_used`, `eval_batch_size`, `parallel`, `flash_attention`, `offload_kv_cache_to_gpu`, `num_experts_per_token`)?
c) Does `task_content_hash` (`spec.md:243`) hash just a task's own entry text, or the whole category file it lives in?
d) Does a structurally-valid-but-semantically-invalid judge response (out-of-range score, unknown `failure_mode` tag) count as the same retryable "fails to parse" failure (`spec.md:274`), or does it need separate handling?
e) Should plan-materialization validate that only the declared `controls` differ between Generation Records sharing a `trial_group_id`, or is that left as an unenforced authoring convention?

Surfaced via [spec-review-chatgpt-2.md](./spec-review-chatgpt-2.md) findings #3, #7, #9, #10, #11, against [Metadata schema](./06-metadata-schema.md), [Test-runner architecture](./08-test-runner-architecture.md), [Programmatic scoring mechanics](./09-programmatic-scoring-mechanics.md), [Judge-invocation mechanics](./11-judge-invocation-mechanics.md), and [Materialized run-plan schema](./21-materialized-run-plan-schema.md).

## Answer

**(a) Accepted as a documented risk, not fixed.** Two samples in the same Trial Group could carry slightly different embedded model-registry metadata if a registry edit lands between their execution times across a multi-day `--resume` — same precedent as the project's existing single-operator/no-concurrency scope boundary (`spec.md:319`). Closing this fully would mean snapshotting the whole resolved registry entry into the plan at materialization time, which cuts against ticket 21's deliberate "hash only, don't duplicate content" minimalism for exactly this kind of drift-guarding tradeoff.

**(b) Yes — same rule extends.** `deployment_config`'s six loaded-instance fields (`context_length_used`, `eval_batch_size`, `parallel`, `flash_attention`, `offload_kv_cache_to_gpu`, `num_experts_per_token`) follow the identical "omitted by the API → recorded as absent/`null`, never fabricated" rule already stated for `performance` fields. No new mechanism.

**(c) Just the task's own entry**, not the whole category file. Prevents a resume from falsely flagging drift on every task in a category file whenever an unrelated task in that same file gets edited.

**(d) Yes — folded into the same retryable failure category.** An out-of-range score or an unknown `failure_mode` tag is treated identically to a structural parse failure: same retry counter, same circuit breaker, no separate handling path or re-prompt mechanism.

**(e) Enforced at plan-materialization time.** Reversed from the initial recommendation (unenforced convention) after working through the concrete failure mode: a plan-expansion bug (e.g. a `system_prompt` resolved incorrectly for one sample in an otherwise-identical repeated-sample group) could silently produce a confounded Trial Group, burning real GPU-hours generating data whose apparent variance partly reflects an accidental settings difference rather than genuine model behavior — and since this spec's analysis/query layer is explicitly out of scope, nothing downstream would ever catch it. The check itself is cheap: every field needed (resolved `sampling_params`/`deployment_config`, `controls`) is already present per-entry in the materialized plan (ticket 21), so it's a pure local comparison across entries sharing a `trial_group_id` — reject the plan loudly if anything outside the declared `controls` differs, same "fail before any model loads" treatment already given to malformed `checks:` declarations (ticket 23).
