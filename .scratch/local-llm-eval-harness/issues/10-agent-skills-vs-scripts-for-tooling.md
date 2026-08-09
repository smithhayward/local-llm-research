# Agent skills vs. deterministic scripts for harness tooling

Type: grilling
Status: resolved
Blocked by: 08

## Question

Once the test-runner architecture ([Test-runner architecture & execution design](./08-test-runner-architecture.md)) lands, should day-to-day harness operations — answering questions about current configuration/roster state, adding a model to the registry, kicking off a test run, launching a quantization-variant study ([Model roster & rotation policy](./05-model-roster-rotation-policy.md)) — be exposed as project-specific agent skills (natural-language-driven), or should they stay deterministic scripts/CLI commands invoked directly?

Worth weighing: skills are more discoverable/conversational and can answer "what's the state of X" questions without the user knowing exact file locations or schema, but a harness that's fundamentally about reproducibility and comparability (flat JSON, immutable records, fixed sampling policy) may be better served by deterministic, scriptable, git-diffable invocations than an LLM-mediated layer — especially for anything that writes data (adding models, launching runs). A hybrid (skills for read-only/query operations, scripts for anything that mutates state) is also worth considering.

## Answer

**This is a general policy**, not scoped to only the four operations named above — it applies to any current or future harness operation, including operations not yet built (e.g. a future wrapper around [Judge-invocation mechanics](./11-judge-invocation-mechanics.md)'s judging pass), without needing a fresh ticket each time a new script is added.

**Every script is fully standalone.** Whatever deterministic CLI/script backs an operation (the test-runner from ticket 08, a future add-model script, a future quant-study launcher) must be completely usable by a human typing it directly in a terminal, with full flags, help text, and sane defaults — zero LLM or skill involvement required. Skills are strictly an optional convenience layer on top; nothing about the harness's core operation ever depends on an LLM being in the loop. This is the load-bearing choice underneath everything else below.

**Mutations always go through the deterministic script — never written by a skill directly.** No skill ever writes to a canonical JSON record (registry.json, roster.json, a materialized run-plan, etc.) itself. This holds uniformly for every mutating operation, cheap or expensive — adding a single model to the registry gets exactly the same treatment as launching a 48hr quant-variant study. A skill's role for a mutation is: converse to collect/derive parameters, assemble the exact underlying script invocation, **show it and wait for explicit go-ahead, then execute it itself** (via a shell call) once approved — never auto-executing straight from a natural-language request, since a misinterpreted request could otherwise commit hardware to a multi-day batch or write a bad registry entry before anyone notices. This confirm-then-run gate is the same regardless of cost/risk — no case-by-case judgment call about what counts as "cheap enough" to skip it.

**Reads get no formal skill at all.** Once file locations and schema are documented in `CONTEXT.md` (already ticket 06's plan for the registry/roster/etc.), any Claude Code session in this repo can answer "what's the state of X" questions ad hoc by reading the JSON directly — no dedicated skill artifact needed just to serve a read. This matches the standing "don't over-architect" preference: a skill that adds no behavior beyond "go read this file" isn't worth authoring.

**Mutating skills are one-per-operation, not an umbrella.** Each gets its own focused skill (e.g. add-model, launch-run, launch-quant-study, and later a judge-invocation wrapper) rather than one monolithic "harness-ops" skill routing everything — matches how Claude Code skills are normally scoped, and a new operation later just adds a new skill rather than growing a single large one.

**Net effect:** scripts are the real interface and the reproducibility guarantee (git-diffable, byte-identical whether invoked by hand or via a skill); skills are a thin, optional, per-operation conversational front-end that exists only to make mutations easier to assemble correctly — never a substitute for, or a second code path around, the deterministic layer underneath.
