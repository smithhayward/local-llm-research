# Judge-invocation mechanics

Type: grilling
Status: resolved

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

## Answer

**Discovery: content-level scan-and-diff, not a filename convention.** The pass reads every existing Judgment Record (extracting `run_id` + `judge.tier`) and every existing Check Record (extracting `run_id`), builds lookup sets from those, then diffs against every Generation Record's `run_id` (and, for Check Records, whether its task declares checks) to find the backlog. This deliberately stays decoupled from the still-undecided filename convention for Judgment/Check Records (part of the map's "repo/workspace folder layout" fog item) — correct regardless of what naming that ticket eventually settles on, and cheap at this project's file-count scale (no premature indexing).

**Pass structure: three independent sub-passes, not one interleaved loop:**
1. **Check sub-pass** — no model load required at all (deterministic code); can run standalone, fast, even without LM Studio running.
2. **Local-judge sub-pass** — loads the single designated Local judge model once, iterates its Judgment-Record backlog, unloads once. Model-outer load-minimization is trivial here (unlike ticket 08's runner, which cycles through many distinct models) because the Local judge is always one designated model at any point in time (per `CONTEXT.md`'s Judge Tier definition) — one load, one unload, for the whole backlog.
3. **Cloud-judge sub-pass** — always runs after the Local-judge sub-pass completes, uniformly across every batch regardless of which `cloud_sampling.strategy` it uses. This is forced by the `boundary` strategy's hard dependency on Local judge scores already existing (it selects on score extremes/inconsistency); rather than branching ordering per-batch-strategy, one invariant order (Cloud always after Local) is simpler to reason about and costs nothing for `random`/`fixed_count` batches that don't strictly need it.

Check and Local-judge sub-passes have **no ordering dependency on each other** — confirms ticket 09's independence decision (no shared context, check never gates or replaces judging) against this concrete loop structure. They can run in either order or independently.

**Cloud-tier selection is a deterministic function of the record**, not a fresh random roll each invocation — e.g. a stable hash of `run_id` salted by `batch_id`, compared against the batch's target percentage (exact algorithm is implementation detail, not specified here). A "not selected" outcome is therefore final and reproducible across re-invocations of a growing batch (e.g. one accumulating records across several runner sessions under the same `batch_id`), without needing to persist any extra "considered but skipped" state — consistent with this map's preference for flat-file, no-extra-index bookkeeping.

**Invocation: deliberate manual step**, its own separately-invoked command — not auto-chained after a test-runner batch finishes. Matches ticket 08's explicit decoupling ("not chained inline after each generation") and this map's "never automatic/implicit" resumption precedent. Within a given invocation, Local-tier and Check sub-passes are unconditional (every eligible backlog record gets processed, no sampling) — that's what `CONTEXT.md`'s "judges every Generation Record" means; it describes coverage within a run, not automatic triggering of the run itself.

**Error handling — ticket 08's policy carries over, plus one new failure category and one new circuit breaker:**
- Per-call-type timeouts and retry-then-skip-and-continue for network/timeout/API failures carry over unchanged from ticket 08.
- **New failure category**: a judge response that fails to parse into the `score`/`rationale`/`failure_modes` shape is treated as just another failure under that *same* retry-then-skip counter (parse failure counts as a failed attempt, same as a timeout) — no distinct handling path, no re-prompt-with-stricter-instructions mechanism, no separate malformed-output log. After retries exhaust, skip and continue; no Judgment Record is written, so the record simply stays "missing" and is picked up again by the next invocation's scan-and-diff.
- **New circuit breaker**: N consecutive parse failures across *different* records (same threshold spirit as ticket 08's 2-3, signaling a systemic prompt/format problem rather than independent flukes) aborts the whole sub-pass rather than grinding through the remaining backlog producing more of the same failure.

**Resumability: no `--resume` flag, unlike ticket 08's runner.** Because discovery is always a live scan-and-diff (never a materialized plan, per the Discovery answer above), every invocation is inherently resumable for free — a crash or interruption mid-pass just leaves some records unjudged, and the next invocation's scan finds exactly those same records again. No plan file, no explicit resume flag needed.

**New fog surfaced**: whether/how invocation of the runner (ticket 08) and this judging pass could later be scheduled/automated (e.g. via something like n8n) rather than run manually each time — deliberately out of scope for this ticket, which settles on manual invocation; added to the map's Not yet specified.

## Amendment (2026-08-09)

Clarifying, not changing, the scope of "implementation detail, not specified here" above: it covers not just the hash-based selection mechanism but the `boundary`/`fixed_count` strategies' own operational parameters too — what exactly counts as a score "extreme," tie-breaking, minimum/maximum selected counts, and behavior when the eligible backlog is smaller than the target. Ticket 07 fixed what each strategy is *for*; this ticket fixes *how* selection is made deterministic and resumable; neither fixes the strategies' internal thresholds, and that's deliberate — consistent with how this map leaves other genuinely arbitrary thresholds (e.g. anchor promotion's "outperforms", ticket 05) to be decided at implementation or invocation time rather than pinned in the spec.
