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
