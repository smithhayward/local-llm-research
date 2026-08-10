# Check-execution errors vs. failed checks

Type: grilling
Status: resolved
Blocked by: 09, 13, 23

## Question

The Check Record's `checks: [{name, passed, detail, failure_mode}]` shape ([Metadata schema](./06-metadata-schema.md), from [Programmatic scoring mechanics](./09-programmatic-scoring-mechanics.md)) doesn't distinguish "the check ran and legitimately failed" (e.g. `word_count_max` exceeded) from "the check itself errored" (e.g. a malformed task declaration, or a check type that can't parse the response at all). Does `passed: false` cover both, or does the record need a distinct status (e.g. `"error"` as a third state alongside pass/fail), and how does that interact with `all_passed`?

## Answer

**Note on scope**: [Minimal normative task-markdown authoring example](./23-task-markdown-authoring-example.md), resolved earlier in this same B-track pass, already moved malformed *task declarations* (unknown check type, missing required params) upstream — those now fail loudly at plan-materialization time, before any batch starts. So the remaining "errored" case this ticket actually covers is narrower than originally framed: an unexpected runtime exception while executing an otherwise-valid, well-declared check (e.g. an encoding issue, a code bug in the check function itself) — not a declaration problem.

**Yes, a distinct status is added.** Each Check Record entry gains an `errored: bool` field (default `false`), sibling to `passed`, rather than restructuring `passed` into a tri-state string:

```json
{
  "name": "...",
  "passed": null,                          // null when errored: true — never false, which would misleadingly claim the check ran to a determination
  "errored": true,
  "detail": { "error_message": "..." },    // replaces {expected, actual} when errored
  "failure_mode": null                      // not set on an error — the controlled failure-mode vocabulary (ticket 07) describes documented task-failure kinds, not code bugs
}
```

The common case (`passed: true | false`, `errored: false`) is unchanged from ticket 09/13's existing shape.

**`all_passed`**: `false` if any check in the record errored — an errored check was never confirmed to pass, so it can't be silently excluded from the aggregate.

**No retry on error.** Unlike generation/judge-call failures (ticket 08/11's retry-then-skip-and-continue, aimed at API/model-call flakiness), a check runs deterministic code against an already-persisted Generation Record — there's no external flakiness a retry would plausibly fix. An errored check is recorded once (`errored: true`) and the judging pass moves on to the next check/record; ticket 08/11's retry machinery isn't invoked here.
