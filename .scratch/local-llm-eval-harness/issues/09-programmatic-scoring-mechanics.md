# Programmatic scoring mechanics for checkable categories

Type: grilling
Status: resolved

## Question

Given the core task suite taxonomy ([Core task suite taxonomy](./03-core-task-suite-taxonomy.md)), which flags **Constrained instruction-following** as usually programmatically checkable (format/constraint compliance) and **Multi-step reasoning** as sometimes having a checkable final answer even though its path still needs judging — what are the actual scoring mechanics for these checkable cases?

Specifically: how is "did it follow the format" verified mechanically (schema validation, regex, structured parsing)? How is a final answer extracted from free-form model output and compared for correctness? Should a checkable category still also get a judged score for the four dimensions (reasoning/coherence/semantic capability/intent adherence, per ticket 07's amended dimension set), or does passing the check substitute for judging on that task? How do programmatic and judged scores coexist in a single task's evaluation without one contradicting the other?

This was fog on the map until the taxonomy ticket landed with concrete categories to design against. Related to, but distinct from, [Judge rubric & calibration design](./07-judge-rubric-calibration.md) — that ticket covers the judged dimensions; this one covers the exact-match/checkable path.

## Answer

**Relationship to LLM judging: supplement, not gate or replace, and fully independent.** Every checkable Generation Record still gets its full four-dimension judge rubric (Reasoning, Coherence, Semantic Capability, Intent Adherence) regardless of check outcome — the check is an additional, cheap, deterministic signal, not a substitute for any judged dimension. The check and the judge run with **no shared context**: the judge never sees the check's result before scoring, and the check never consults the judge. This keeps the two signals uncontaminated (e.g. lets later analysis compare "did the judge's Intent Adherence score track a format failure" as a genuine cross-check) and means the two can be produced in either order, or in parallel, within the judging pass.

**When it runs: in the judging pass, not the test-runner.** Consistent with ticket 08's decoupling of generation from all scoring — the runner (ticket 08) stays generation-only. Programmatic checking is deterministic code, not an LLM call, but it's produced during the same separate pass as Judgment Records ([Judge-invocation mechanics](./11-judge-invocation-mechanics.md), amended below) rather than inline in the runner, so checker logic can be fixed or extended later and re-run against existing Generation Records for free, same as re-judging.

**New record type: Check Record**, one per Generation Record whose task declares at least one check, linked by `run_id`, judge-agnostic (unlike a Judgment Record, which is one-per-judge — a deterministic check has no judge identity to attach to, so it isn't a field on Judgment Record):

```json
{
  "check_id": "<uuid>",
  "run_id": "<links to the generation record>",
  "timestamp": "<ISO 8601>",
  "checks": [
    {
      "name": "...",                 // e.g. "word_count_max", "final_answer_match"
      "passed": true,
      "detail": { "expected": "...", "actual": "..." },
      "failure_mode": "..."          // present only when passed: false; drawn from the same controlled vocabulary as Judgment Record's failure_modes (ticket 07) — no separate list
    }
  ],
  "all_passed": true                  // materialized aggregate (true iff every check passed), same derived-field pattern as Judgment Record's `overall`
}
```

Each check entry is a **boolean `passed`**, not a graded/partial score — many checks are inherently binary (valid JSON? contains required phrase?) and forcing a degree onto those is meaningless. Degree-of-miss instead lives in the structured `detail` object (`expected` vs. `actual`), which is numeric wherever the check itself is numeric (e.g. word-count-over-limit-by-N is derivable from `detail`, not baked into a forced score field). This is what actually serves the "understand the failure mode and how far it missed" goal driving this ticket, without forcing every check into a fake numeric shape.

**Declaration mechanism: structured data in the task markdown, interpreted by a small fixed library of generic check-type functions** (e.g. `word_count_max`/`min`, `must_contain`, `must_not_contain`, `regex_match`, `json_valid`, `final_answer_match`). This preserves ticket 03's "adding a task is a markdown append, no code changes" property as long as the task reuses an existing check type; only a genuinely new *kind* of check requires touching code — same "extend the vocabulary, don't restructure" pattern ticket 07 used for `failure_modes`.

**Per-category mechanics:**
- **Constrained instruction-following**: one `checks` entry per constraint declared on that task (one task may declare several).
- **Multi-step reasoning**: one `checks` entry (`final_answer_match`). Extraction is made deterministic by a standard prompt-template suffix applied uniformly across the category (e.g. "State your final answer on the last line as `Answer: <value>`"), parsed by simple regex/last-line extraction — not fuzzy/heuristic parsing of freeform text. An answer that can't be extracted at all is itself `passed: false` with a distinct `failure_mode` (e.g. "answer not extractable"), never a silent fallback guess.

**Invocation: unconditional**, no sampling. Every Generation Record whose task declares checks gets a Check Record, every time — unlike Cloud-tier judging (which is deliberately sampled because it costs money), a programmatic check is free code with no cost reason to skip records. A task in a "checkable" category that happens to declare zero checks simply produces no Check Record; presence is driven by declared checks, not a category-level toggle.

**Failure vocabulary**: shared with Judgment Record's `failure_modes` controlled vocabulary (ticket 07) — no separate vocabulary for checkable failures. Exact starter tag names (for either judged or checkable failures) stay deferred fog, unchanged from ticket 07's status.

**Amendments made elsewhere while resolving this ticket**: [Core task suite taxonomy](./03-core-task-suite-taxonomy.md) (task-authoring format gains a structured check-declaration block for checkable categories), [Metadata schema](./06-metadata-schema.md) (Check Record added as a fifth record type), [Judge-invocation mechanics](./11-judge-invocation-mechanics.md) (its separate-pass scope now also covers finding/producing Check Records, not just Judgment Records) — see those tickets for the amendment text.
