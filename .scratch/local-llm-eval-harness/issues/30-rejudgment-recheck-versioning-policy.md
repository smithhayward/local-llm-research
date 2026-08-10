# Re-judgment & check re-run versioning policy

Type: grilling
Status: resolved
Blocked by: 06, 07, 09, 11, 13, 24

## Question

`spec.md` promises checker logic can be "fixed/extended and re-run against existing Generation Records for free" (`spec.md:203`, verbatim in ticket 09: "same as re-judging"), and that rubric edits are trackable via `rubric_version` so re-judging "never silently looks comparable" to pre-edit scores (`spec.md:196`). But the actual design contradicts both promises: a Check Record is capped at one-per-`run_id` (`spec.md:109`), and discovery (`spec.md:266`) treats any existing Judgment Record (keyed by `run_id`+`judge.tier`) or Check Record (keyed by `run_id`) as "already done," permanently, with no version-awareness at all. There is no defined path to actually re-judge or re-check a record once one exists — an external spec review (`spec-review-chatgpt-2.md`, findings #1/#2) flagged this as the most concrete self-contradiction in the spec.

Surfaced via [spec-review-chatgpt-2.md](./spec-review-chatgpt-2.md) findings #1 and #2, against [Metadata schema](./06-metadata-schema.md), [Judge rubric & calibration design](./07-judge-rubric-calibration.md), [Programmatic scoring mechanics](./09-programmatic-scoring-mechanics.md), [Judge-invocation mechanics](./11-judge-invocation-mechanics.md), [Check-type library's starter set](./13-check-type-library-starter-set.md), and [Local judge selection + rubric versioning](./24-local-judge-selection-rubric-versioning.md).

## Answer

**Versioned records, nothing ever overwritten.** Check Records are no longer capped at one-per-`run_id`, and Judgment Records are no longer capped at one-per-`run_id`+`judge.tier` — a stale-policy record gets a **new** record written alongside the old one; the old one is never touched, deleted, or mutated. This was chosen over the alternative (narrow the "re-run for free" promise to only cover new Generation Records, requiring manual deletion of an old record to re-score an existing one) because that alternative makes re-scoring a destructive act, directly cutting against the "immutable... without ever being mutated" guarantee (story 62) the rest of the design protects everywhere else.

**New `check_library_version`**: a flat integer in a new `judging/check-library-version.json` (same shape/spirit as `judging/local-judge.json`), bumped by hand whenever a check type's behavior changes (bug fix, tightened semantics) — the check-type-library equivalent of `rubric_version`/`failure_vocab_version`'s "bumped on any edit" discipline (ticket 24). Every Check Record stamps the `check_library_version` live when it ran, alongside its existing `schema_version`.

**Filenames gain a unique-ID suffix**, extending ticket 22's short-ID/collision convention (now load-bearing, not just an edge-case fallback, since multiple records per identity are normal):
- Judgment: `{timestamp}__{model_id}__{task_id}__{run_id_short}__{judge_tier}__{judgment_id_short}.json`
- Check: `{timestamp}__{model_id}__{task_id}__{run_id_short}__{check_id_short}.json`

**Staleness is opt-in, not automatic.** A rubric/failure-vocab/check-library edit — even a small wording tweak, per the existing "bumped on any edit" policy — instantly makes every previously-scored record in the whole corpus look stale under a naive "latest version matches live policy?" test. Letting that flow automatically into every ordinary judging-pass invocation's unconditional backlog scan would silently turn an incidental edit into a full-corpus re-score. Instead: one shared `--rescore-stale` CLI flag, honored uniformly by whichever sub-passes actually run in that invocation (Check sub-pass includes stale Check Records if it runs; Local-judge sub-pass includes stale Local Judgment Records if it runs; Cloud-judge sub-pass includes stale Cloud Judgment Records within its existing sampling strategy if it runs). Without the flag, the default scan only ever picks up genuinely unscored records, exactly as today.

**No superseded-marker field.** "Current" is simply the max-`timestamp` record sharing a `run_id`(+`judge.tier` for judgments) — no `superseded_by`/`supersedes` pointer is added to either schema. Adding one to the *old* record after the fact would itself be a mutation of an immutable file, and richer supersession semantics belong with the future query/analysis layer, which is already explicitly out of scope for this spec.
