# Ad-hoc Generation Records' cloud-judge eligibility

Type: grilling
Status: resolved
Blocked by: 07, 11, 19

## Question

[Ad-hoc / Batch / judging eligibility rules](./19-adhoc-batch-judging-eligibility.md) explicitly resolved Local-judge eligibility for ad-hoc Generation Records (yes, unconditional, same as core-suite), but that ticket's own Question section never asked about Cloud-judge eligibility — it's genuinely unaddressed. Compounding it: the deterministic cloud-selection hash is "salted by `batch_id`" (`spec.md:272`), and ad-hoc records don't get a `batch_id` by default (`spec.md:197`) — so the selection mechanism as currently specified can't even be computed for an ad-hoc record. Are ad-hoc Generation Records ever cloud-judge eligible?

Surfaced via [spec-review-chatgpt-2.md](./spec-review-chatgpt-2.md) finding #4, against [Judge rubric & calibration design](./07-judge-rubric-calibration.md), [Judge-invocation mechanics](./11-judge-invocation-mechanics.md), and [Ad-hoc / Batch / judging eligibility rules](./19-adhoc-batch-judging-eligibility.md).

## Answer

**Ad-hoc Generation Records are cloud-ineligible entirely** — not just `batch_id`-less by default (which ticket 19 already covered), but structurally excluded from Cloud-tier selection altogether. This extends ticket 19's own reasoning ("Batch config doesn't naturally apply to a one-off curiosity probe") from just `batch_id`/weights to cloud-judge eligibility itself: ad-hoc's entire value is being bookkeeping-free, and deciding a cloud-sampling strategy/config for a one-off probe would reintroduce exactly the kind of overhead ad-hoc is meant to avoid.

The alternative considered — an explicit opt-in path (e.g. letting the operator manually assign a `batch_id` to an ad-hoc run, or a separate ad-hoc-specific cloud-sampling config) — was rejected in favor of the existing ad-hoc → core-suite promotion path (story 17): an ad-hoc probe that turns out to be worth cloud-calibrating gets promoted, and it acquires a real `batch_id` through a real invocation exactly like any other core-suite run. No new mechanism needed.
