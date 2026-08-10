# Minimal normative task-markdown authoring example

Type: grilling
Status: resolved
Blocked by: 03, 09, 13, 21

## Question

[Core task suite taxonomy](./03-core-task-suite-taxonomy.md), [Programmatic scoring mechanics](./09-programmatic-scoring-mechanics.md), and [Check-type library's starter set](./13-check-type-library-starter-set.md) all describe pieces of the task-markdown authoring format (category files, `checks:` blocks, check-type params) but no ticket shows a complete, concrete worked example. Produce a minimal normative example: one category file plus one checkable task with a `checks:` block using at least one starter check type. Also: what's the validation behavior when a task declaration is malformed (e.g. references a check type that doesn't exist, or a `checks:` block with missing required params) — does the runner/judging pass fail loudly before a batch starts, or skip just that task?

## Answer

**Validation behavior**: task declarations are validated when the run-plan is materialized ([Materialized run-plan schema](./21-materialized-run-plan-schema.md)), *before* any model is loaded or generation begins. A malformed `checks:` block (unknown check-type `name`, missing required `params`) fails plan materialization loudly for the whole invocation, rather than being caught later and silently skipped. This is treated as an authoring bug, not a runtime failure — [Test-runner architecture](./08-test-runner-architecture.md)'s skip-and-continue policy exists for generation-time failures (a model call that fails for reasons unrelated to the task's own correctness); a malformed declaration will fail identically on every retry, so catching it upfront avoids burning GPU time on a batch that was always going to produce broken results for that task, and surfaces the bug immediately instead of shipping quietly-incomplete data.

**Worked example**: a category file plus one checkable task, using [Core task suite taxonomy](./03-core-task-suite-taxonomy.md)'s authoring format and [Check-type library's starter set](./13-check-type-library-starter-set.md)'s declaration shape.

`suite/constrained-instruction-following.md`:

````markdown
# Constrained instruction-following

Primarily exercises: Intent Adherence, Reasoning (about constraints)
Programmatically checkable: yes
suite_version: 1

## Task: cover-letter-word-limit (medium)

Write a cover letter for a junior data analyst position at a mid-size logistics company. The letter must be no more than 150 words and must mention the word "data" at least once. Do not mention any specific company name.

checks:
  - name: word_count_max
    params: { count: 150 }
  - name: must_contain
    params: { text: "data" }
  - name: must_not_contain
    params: { text: "Acme" }
````

A Multi-step reasoning task's `checks:` block, for contrast (single `final_answer_match` entry, per ticket 09/13):

````markdown
## Task: three-tank-fill (easy)

Tank A fills at 4 liters/minute, Tank B at 7 liters/minute. Both start empty and fill simultaneously. How many liters are in Tank B when Tank A reaches 60 liters?

State your final answer on the last line as `Answer: <value>`.

checks:
  - name: final_answer_match
    params: { expected: "105" }
````

Each `checks:` entry's `name` matches a starter check type exactly (ticket 13's table); reusing an existing type is a pure markdown append, per ticket 09's "extend the vocabulary, don't restructure" rule — no code changes required for either example above.
