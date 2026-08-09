# Core task suite taxonomy

Type: grilling
Status: resolved

## Question

Which capability categories belong in the fixed, comparable core suite (e.g. coding, reasoning, math, writing/summarization, tool-use/agentic, long-context, instruction-following, vision), and how much coverage does each get (how many tasks, what difficulty spread)? What makes a task belong in the fixed core suite vs. the lightweight ad-hoc logging convention?

This feeds the judge rubric ([Judge rubric & calibration design](../issues/07-judge-rubric-calibration.md)) and the programmatic-scoring fog noted on the map.

## Answer

**Core-suite vs. ad-hoc boundary**: comparability-driven, not category-driven. A task belongs in the core suite if the same prompt + rubric should run identically across every model in the roster for a comparable score; anything you're only curious about for one model, or that needs bespoke per-model framing, stays ad-hoc — even if it probes the same underlying capability. Tasks can be **promoted** from ad-hoc into the core suite once informal use proves them worth making permanent and comparable; there's no other path in (nothing starts in the core suite without having earned it, except this initial set).

**Reasoning, coherence, cohesion, and semantic capability are cross-cutting judged *dimensions*, not task categories.** They don't get dedicated "coherence tasks" — a judge applies all four as a shared rubric to the output of every task, regardless of category. This is what ticket 07 (judge rubric & calibration design) will build on.

**Five starter task categories** (activity types), each authored as its own markdown file under `suite/`:

1. **Multi-step reasoning** — logic puzzles, word problems, multi-step deduction. Primarily exercises Reasoning; often has a checkable final answer even though the path still needs judging.
2. **Long-form generation** — essay/story-length output. Exercises Coherence and Cohesion under length.
3. **Summarization / compression** — condense a longer text while preserving meaning. Exercises Semantic Capability and Coherence.
4. **Constrained instruction-following** — multi-part/format/negative constraints. Exercises precision and reasoning-about-constraints; usually programmatically checkable (did it follow the format).
5. **Ambiguity & nuance resolution** — disambiguation, figurative language, subtext. Exercises Semantic Capability most directly.

**Explicitly deferred, not banned**: code reasoning (explaining/debugging code logic) and multi-turn dialogue consistency. Both are reasoning-heavy and fit the project's priorities, but each needs infrastructure the map hasn't resolved yet (checkable-code mechanics; a multi-turn Generation Record shape, since the metadata schema currently assumes single-turn). Usable as ad-hoc probes now; candidates for future promotion once their prerequisites land.

**Authoring format**: one markdown file per category (e.g. `suite/reasoning.md`), each with a short header (category name, which dimensions it primarily exercises, whether it's programmatically checkable) followed by task entries (prompt + difficulty tag). A `suite/index.md` lists categories, one line each. Adding a category is "new file + one index line"; adding a task is "append an entry to that file" — no code changes, no schema migration.

**Coverage**: starting convention of **3 difficulty tiers (easy/medium/hard) × 2-3 tasks per tier per category** (~6-9 tasks/category, ~30-45 total across the five). This is a convention to begin with, not a structural limit — nothing stops adding more tiers or tasks later; the markdown-per-category format was chosen specifically so expansion is frictionless.

**Versioning**: `suite_version` (required on every core-suite Generation Record per the metadata schema) is tracked **per-category, not globally** — each category file carries its own version, bumped only when that file changes. Editing Reasoning doesn't invalidate comparability of already-collected Long-form-generation runs.

**Feeds ticket 07** (judge rubric): the four dimensions are the rubric's shared shape across all categories; category headers flag which categories are programmatically checkable vs. purely judged.
**Feeds the "programmatic scoring mechanics" fog item**: now specifiable given concrete categories — graduated into [Programmatic scoring mechanics for checkable categories](./09-programmatic-scoring-mechanics.md).

## Amendment (2026-08-08)

Resolving [Judge rubric & calibration design](./07-judge-rubric-calibration.md) revisited the four cross-cutting dimensions above, since they'd been picked informally rather than pressure-tested against what a judge model can reliably apply. **Cohesion is retired**, its local-flow sense folded into **Coherence** (the two were too easy for a judge model, especially the weaker local tier, to reliably distinguish). **Intent Adherence is added**: whether a response actually addressed what was asked, distinct from this ticket's programmatically-checkable format compliance. The dimension set is now **Reasoning, Coherence, Semantic Capability, Intent Adherence**, still four, still cross-cutting, still applied uniformly to every category as ticket 07 confirmed. Every other decision in this ticket (category list, coverage convention, authoring format, `suite_version` scoping, core-suite/ad-hoc boundary) stands unchanged.

## Amendment (2026-08-08, from ticket 09)

Resolving [Programmatic scoring mechanics for checkable categories](./09-programmatic-scoring-mechanics.md) extended this ticket's **authoring format**: a task entry in a programmatically-checkable category (Constrained instruction-following; Multi-step reasoning) now carries a structured check-declaration block alongside its prompt/difficulty tag — one entry per constraint for Constrained instruction-following, a single `final_answer_match` entry for Multi-step reasoning. This stays a pure markdown append (no code changes) as long as the task reuses an existing check type from ticket 09's small fixed check-type library; only a genuinely new kind of check requires touching code. Everything else about this ticket's authoring format (one file per category under `suite/`, `suite/index.md`, difficulty-tier coverage convention, `suite_version` scoping) stands unchanged.
