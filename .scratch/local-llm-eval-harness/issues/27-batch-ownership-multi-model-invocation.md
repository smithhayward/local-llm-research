# Batch ownership across a multi-model/task invocation

Type: grilling
Status: resolved
Blocked by: 07, 08, 21

## Question

[Judge rubric & calibration design](./07-judge-rubric-calibration.md) introduced the Batch record (per-batch cloud-sampling strategy + dimension weights) and gave Generation Record a `batch_id`. [Test-runner architecture](./08-test-runner-architecture.md) established that a single runner invocation can span multiple models and tasks (model-outer/task-inner loop). Does one runner invocation create exactly one `batch_id` shared by every plan entry it produces, or can/should a single invocation span multiple batches? Do all Generation Records sharing a `batch_id` have to share the same sampling policy and dimension weights, or can a batch mix them?

## Answer

**One invocation = one batch, always.** A single runner invocation creates exactly one `batch_id`, shared by every plan entry it produces — even one spanning multiple models and tasks under ticket 08's model-outer/task-inner loop. A Batch record's config (cloud-sampling strategy, dimension weights) reflects "the test's purpose" (ticket 07), and purpose is naturally set at the invocation level: you ran this specific invocation because you wanted to compare these models on these tasks under this weighting. A different purpose or weighting means a separate invocation with its own `batch_id`, not in-invocation batch-splitting — no batch-assignment logic is needed anywhere in plan materialization ([Materialized run-plan schema](./21-materialized-run-plan-schema.md)).

**All entries in a batch share the same config, definitionally.** Since every Generation Record in the invocation's plan points to the same single Batch record, they automatically share whatever that record's `cloud_sampling`/`weights` say. There's no per-entry override mechanism, and none is needed given the answer above.
