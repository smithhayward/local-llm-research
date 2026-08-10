# Cloud-judge data-handling note

Type: grilling
Status: resolved
Blocked by: 11

## Question

[Judge-invocation mechanics](./11-judge-invocation-mechanics.md) specifies the Cloud-judge sub-pass mechanically (deterministic-hash sample selection, runs after Local-tier) but nothing anywhere addresses the data-handling side of the one component in this harness that leaves the machine: where does the API key come from/get stored, what data actually leaves (prompt + response + rubric, task content, anything else), any retention/redaction concerns, and is cost treated as a constraint here or left to the earlier "judge cost isn't a hard constraint" standing preference (which was framed around local judge TPS, not cloud API spend)?

## Answer

**API key**: sourced from a local, gitignored config file, read by the Cloud-judge sub-pass at invocation — never committed to git, never embedded in any record (Generation/Judgment/Check/Batch).

**Data sent**: minimal necessary for judging only — the task prompt, the model's response, the rubric text (ticket 07's shared anchor rubric), and task category/dimension context. Not the full Generation Record: the denormalized model-registry snapshot, `deployment_config`, performance stats, and other machine/environment metadata don't leave the machine, since none of it bears on judging quality.

**Redaction**: none built. Instead, this is an authoring-time caveat: core-suite task prompts (ticket 03's markdown-per-category convention) and ad-hoc prompts are expected to be synthetic/generic content, not real personal data — task authors should keep that in mind since a core-suite task's records may get cloud-sampled. No automated PII-scrubbing pass is in scope.

**Cost**: no hard dollar budget is specified in the spec. Ticket 07's existing cloud-sampling strategy (random-%/boundary/fixed-count, never every record) is the only cost control, bounding spend by bounding how many records get sent at all — this is treated as sufficient, consistent with the map's standing "judge cost isn't a hard constraint" preference (previously scoped to local judge TPS/time; now extended to cover cloud spend the same way). **Flagged for future investigation, not built now**: using the cloud provider's CLI/API to monitor actual spend and trigger alerts and/or automated termination if it ever becomes a real concern — noted here as a forward-looking item, not a spec requirement.
