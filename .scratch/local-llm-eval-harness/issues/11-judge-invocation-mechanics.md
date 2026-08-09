# Judge-invocation mechanics

Type: grilling
Status: open

## Question

Ticket 08 (test-runner architecture) locked in that judging is entirely decoupled from generation — the test-runner is generation-only, and judge invocation runs as a fully separate pass over Generation Records, not chained inline after each generation. That separate pass's own mechanics are still unspecified:

- How does it find Generation Records that don't yet have a Judgment Record — a scan-and-diff over the flat files (per ADR-0001), or something else?
- Does it also loop model-outer to minimize judge-model load/unload swaps, the same way ticket 08 does for generation (relevant since the Local judge is a different, and likely large, model)?
- Does the Local judge tier run automatically/unconditionally for every Generation Record (per `CONTEXT.md`'s Judge Tier definition — "judges every Generation Record"), or is invocation still a deliberate/manual step?
- How does Cloud-tier judging (spot-check calibration) get triggered, given a Batch record's sampling strategy (ticket 07) determines *which* records get cloud-judged?
- What are this pass's own error-handling/retry/resumability rules — do ticket 08's answers (skip-and-continue per task, circuit-breaker on repeated failure, atomic-write-as-completion-signal) just carry over unchanged, or does judging have different failure characteristics (e.g. judge-model output that fails to parse into the `score`/`rationale`/`failure_modes` shape) that warrant their own policy?

This was carried forward from ticket 08, which decoupled judging from generation but explicitly punted its own execution mechanics here.

## Amendment (2026-08-08, from ticket 09)

Resolving [Programmatic scoring mechanics for checkable categories](./09-programmatic-scoring-mechanics.md) established that Check Records are also produced in this same separate pass, alongside Judgment Records — not in the test-runner, and not in some third pass. That ticket decided the check/judge relationship (independent, no shared context, check never gates or replaces judging) and the Check Record shape, but left this pass's own mechanics for *finding and producing* Check Records to this ticket, symmetric with the Generation-Record-needing-a-Judgment-Record question already listed above:

- How does this pass find Generation Records that don't yet have a Check Record (for tasks whose category declares checks) — same scan-and-diff question as above, now for two record types instead of one?
- Check Records are unconditional (ticket 09) wherever checks are declared — no sampling question analogous to Cloud-tier judging applies to them.
- Do Check Record production and Judgment Record production need to be ordered relative to each other within a pass over the same Generation Record, or can they happen in either order / in parallel (ticket 09's independence decision suggests no ordering dependency, but this ticket should confirm it explicitly against whatever loop structure it settles on)?
