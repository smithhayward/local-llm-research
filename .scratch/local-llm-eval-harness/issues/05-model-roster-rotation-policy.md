# Model roster & rotation policy

Type: grilling
Status: resolved
Blocked by: 02

## Question

Given what's feasible on this hardware ([Hardware / model feasibility](./02-hardware-model-feasibility.md)), how do models get chosen for the roster — a curated fixed list, an open policy of "whatever's notable/trending," or something else? How does the roster evolve over time (adding new releases, retiring stale ones, tracking quantization variants of the same base model to isolate quantization effects)?

## Answer

**Selection philosophy: hybrid** — a small curated anchor set for longitudinal comparability, plus an open, uncapped slot for opportunistic additions.

- **Anchor set**: exactly one model per feasibility tier from [Hardware / model feasibility](./02-hardware-model-feasibility.md) — 7-8B dense, 13-14B dense, 30B+ dense, Mixtral-class MoE. 4 slots total, always filled, never left vacant — a tier's anchor is only ever changed via an atomic swap (see promotion below), never retired to empty. Anchors exist so every comparison has a stable, same-tier reference point.
- **Open slot**: uncapped and fully opportunistic. Add any trending/notable model to the registry whenever you want — no scheduled review cadence, no concurrent-count limit, no positive tracking of open-slot membership at all. A model stops being "in" the open slot simply by no longer being run; nothing needs cleaning up.

**Roster evolution**:

- New releases are added opportunistically, on no fixed schedule — proportionate to a single-user project, matching the taxonomy/sampling tickets' "proportionate to what one person can maintain" convention.
- An open-slot model can be **promoted** to anchor if it outperforms the current tier anchor. This is the only path an anchor changes.
- A core-suite batch is not required to include any anchor — anchors are reference points you can pull from prior Generation Records when needed, not mandatory participants in every run. Running a batch of pure open-slot models is the normal, everyday workflow.

**Quantization-variant tracking** (isolating quantization effects for one base model):

- Not a standing/default part of the roster — doubling/quadrupling run cost for every roster model isn't proportionate, mirroring ticket 04's rejection of a systematic "as-recommended pass" for the same reason.
- Instead, an occasional, deliberate study, triggered whenever a specific question calls for it (e.g. "how does this one base model behave across quants on this task type"). Reuses the existing Trial Group/Control mechanism from [Sampling / determinism policy](./04-sampling-determinism-policy.md) — `"quantization"` becomes a valid Control key (e.g. `controls: {"quantization": "Q4_K_M"}`), with the variant runs sharing one `trial_group_id`. No material difference from any other Control; a quantization variant is just a different `model_id` under the same `base_model_id`.
- Fully independent of roster status — a quant study can target any registry model (anchor, open-slot, or neither), with no requirement to first "admit" it to the roster.
- These runs are `run_kind: core-suite` — they use a governed task ID, and `deployment_config` must be required and held constant across the variants, since inconsistent offload settings would confound the very effect being isolated.

**Data representation**: a new file, `roster.json`, separate from the model registry (ticket 06) so that schema stays pure per-model metadata. Contains only:
- The current tier→anchor `model_id` mapping (4 entries).
- A history log of past anchor changes (timestamp, tier, old `model_id`, new `model_id`, reason) — needed to later interpret whether a given historical Generation Record's model was the anchor at the time it ran.

No open-slot list is persisted anywhere; open-slot membership is fully derivable from the registry plus `run_kind: core-suite` Generation Records that aren't the current (or a past) anchor for their tier.

**Carried forward**: `roster.json`'s exact file shape/field-level schema isn't fully speced by this ticket — only its purpose and contents are locked in. [Whether/how project-specific agent skills should wrap roster/registry/test-runner operations (vs. deterministic scripts)](./10-agent-skills-vs-scripts-for-tooling.md) is a related but separate open question, deferred to ticket 10.

## Amendment (2026-08-09)

Clarifying, not changing, this ticket's promotion rule: **"outperforms" is deliberately not an algorithmic threshold.** Promotion is a human-confirmed mutation exercised through [Agent skills vs. deterministic scripts for harness tooling](./10-agent-skills-vs-scripts-for-tooling.md)'s confirm-then-run gate — the operator decides an open-slot model has outperformed the current anchor and triggers the promotion script themselves. No comparison rule, evidence threshold, or automated eligibility check is being deferred to a future ticket; there isn't one to write, by design.
