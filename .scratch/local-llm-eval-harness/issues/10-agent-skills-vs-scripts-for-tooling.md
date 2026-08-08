# Agent skills vs. deterministic scripts for harness tooling

Type: grilling
Status: open
Blocked by: 08

## Question

Once the test-runner architecture ([Test-runner architecture & execution design](./08-test-runner-architecture.md)) lands, should day-to-day harness operations — answering questions about current configuration/roster state, adding a model to the registry, kicking off a test run, launching a quantization-variant study ([Model roster & rotation policy](./05-model-roster-rotation-policy.md)) — be exposed as project-specific agent skills (natural-language-driven), or should they stay deterministic scripts/CLI commands invoked directly?

Worth weighing: skills are more discoverable/conversational and can answer "what's the state of X" questions without the user knowing exact file locations or schema, but a harness that's fundamentally about reproducibility and comparability (flat JSON, immutable records, fixed sampling policy) may be better served by deterministic, scriptable, git-diffable invocations than an LLM-mediated layer — especially for anything that writes data (adding models, launching runs). A hybrid (skills for read-only/query operations, scripts for anything that mutates state) is also worth considering.
