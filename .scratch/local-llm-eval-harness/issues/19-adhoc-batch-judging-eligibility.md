# Ad-hoc / Batch / judging eligibility rules

Type: grilling
Status: resolved
Blocked by: 06, 07

## Question

Does an ad-hoc Generation Record get a `batch_id`? If it has no Batch, what dimension weights apply when materializing its Judgment Record's `overall`? Is an ad-hoc Generation Record included in the Local-judge sub-pass's default backlog — the glossary's Judge Tier definition literally says Local judges "every Generation Record," which reads as yes, but this was never stated explicitly for ad-hoc anywhere in `spec.md`.

Feeds [Metadata schema](./06-metadata-schema.md) (Batch record, `batch_id` field) and [Judge rubric & calibration design](./07-judge-rubric-calibration.md) (weights, Local-judge backlog).

## Answer

**Local-judge backlog**: ad-hoc Generation Records **are** included in the Local-judge sub-pass's default backlog, same as core-suite runs — matches the literal reading of the glossary's Judge Tier definition ("Local judges every Generation Record"). Local judge cost isn't a hard constraint (standing preference), so there's no resource reason to withhold scoring, and ticket 11's judging pass is already a content-level scan of whatever Generation Records exist — it doesn't need a special case to pick up ad-hoc ones.

**`batch_id`**: ad-hoc Generation Records do **not** get a `batch_id` by default — it stays optional/absent on ad-hoc records, the same pattern already established for `deployment_config` (required on core-suite, optional on ad-hoc) and ticket 04's trial-group/controls exemption. A Batch record's purpose (cloud-sampling strategy + dimension weights for a deliberate test run) doesn't naturally apply to a one-off curiosity probe.

**`overall` weights with no Batch**: an ad-hoc Judgment Record still gets a materialized `overall`, computed using a **hardcoded default even 25%-per-dimension weighting** — the same default value the Batch record would otherwise hold (per ticket 07) — applied directly whenever `batch_id` is absent. No Batch record needs to be instantiated just to hold a constant; ad-hoc stays genuinely lightweight while still producing a comparable score.
