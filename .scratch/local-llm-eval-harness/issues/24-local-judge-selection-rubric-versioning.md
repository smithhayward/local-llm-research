# Local judge selection + rubric/failure-vocab versioning

Type: grilling
Status: resolved
Blocked by: 05, 07, 11, 29

## Question

[Judge rubric & calibration design](./07-judge-rubric-calibration.md) and [Judge-invocation mechanics](./11-judge-invocation-mechanics.md) both refer to "the designated Local judge" / "strongest locally-available model," but no ticket defines a source of truth or selection algorithm for which model that is (manual designation? derived from [roster.json](./05-model-roster-rotation-policy.md)'s anchors? recomputed each invocation?).

Separately: Judgment Records don't snapshot which version of the rubric or failure-mode vocabulary produced them. If the rubric or vocab is edited later, re-judging the same Generation Record could silently produce incomparable scores against older Judgment Records. Does the Judgment Record need a `rubric_version`/`failure_vocab_version` field, and if so what bumps it?

## Answer

**Local judge selection**: manually designated by a human, changed deliberately — not automatically derived from `roster.json`'s anchors. "Strongest locally-available model" isn't reducible to an algorithmic tier/size comparison (dense vs. MoE tiers don't obviously rank against each other, and reasoning/coherence capability isn't just size), so this stays an explicit human call, matching the pattern [Model roster & rotation policy](./05-model-roster-rotation-policy.md)'s amendment already established for anchor promotion (a human judgment exercised via [ticket 10](./10-agent-skills-vs-scripts-for-tooling.md)'s confirm-gate, not an algorithmic threshold).

**Storage**: a new file in `judging/` (ticket 12's directory, alongside `rubric.md`/`failure-modes.md`) — e.g. `judging/local-judge.json`, holding `{ model_id, designated_at, reason }`. Not a new field on `roster.json`: that would reopen [ticket 14](./14-roster-json-field-schema.md)'s locked two-top-level-key schema for no benefit, and judge-selection state belongs colocated with the other judging-pass config it's used alongside, not the roster.

**Rubric/failure-vocab versioning**: yes — Judgment Record gains two separate flat-integer fields, `rubric_version` and `failure_vocab_version`, mirroring `rubric.md` and `failure-modes.md` being two independently-editable files. Each bumps on **any** edit to its respective file — unlike [ticket 29](./29-schema-version-field.md)'s `schema_version` (which bumps only on breaking structural changes), even a non-structural wording tweak to a rubric anchor point can change how a judge model interprets and scores a dimension, so "structural changes only" would under-flag real comparability breaks here. This lets later analysis honestly distinguish scores produced under different rubric/vocab revisions instead of silently treating them as comparable.
