# Programmatic scoring mechanics for checkable categories

Type: grilling
Status: open

## Question

Given the core task suite taxonomy ([Core task suite taxonomy](./03-core-task-suite-taxonomy.md)), which flags **Constrained instruction-following** as usually programmatically checkable (format/constraint compliance) and **Multi-step reasoning** as sometimes having a checkable final answer even though its path still needs judging — what are the actual scoring mechanics for these checkable cases?

Specifically: how is "did it follow the format" verified mechanically (schema validation, regex, structured parsing)? How is a final answer extracted from free-form model output and compared for correctness? Should a checkable category still also get a judged score for the four dimensions (reasoning/coherence/semantic capability/intent adherence, per ticket 07's amended dimension set), or does passing the check substitute for judging on that task? How do programmatic and judged scores coexist in a single task's evaluation without one contradicting the other?

This was fog on the map until the taxonomy ticket landed with concrete categories to design against. Related to, but distinct from, [Judge rubric & calibration design](./07-judge-rubric-calibration.md) — that ticket covers the judged dimensions; this one covers the exact-match/checkable path.
