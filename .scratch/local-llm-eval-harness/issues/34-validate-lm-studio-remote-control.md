# Validate LM Studio remote control

Type: task
Status: ready-for-agent
Blocked by: (none — this is the root blocker for all implementation work)

## Goal

Prove, empirically and against a real running LM Studio instance, that the assumptions [spec.md](../spec.md)'s Test-runner architecture and Storage & Records sections are built on actually hold — before writing any code that depends on them. This is Phase 0 of implementation: a standalone validation script, not yet the reusable LM Studio client module itself (that's the follow-on ticket once this one closes out its findings).

## Why this is the first ticket, blocking everything else

Two load-bearing assumptions in the spec are explicitly flagged as unverified:

- **Ticket 01** found LM Studio's own error/failure-shape documentation "largely undocumented... need empirical verification later." [spec.md:338](../spec.md) repeats this as a standing caveat: "should expect to be hardened empirically once real implementation begins."
- **Ticket 08** decided `gpu_offload`/`moe_expert_offload` are "recorded from what the runner requested via CLI flags, not read back from the API — read-back support is unconfirmed" ([spec.md:242](../spec.md)).

Every downstream piece — the test-runner's model-outer/task-inner loop, `deployment_config` capture on every Generation Record, the Local-judge sub-pass's model load/unload, even the "LM Studio client" test seam itself (Testing Decisions, [spec.md:304](../spec.md)) — is built on top of these two assumptions being true. If either turns out wrong, it's cheap to fix now and expensive to discover after the runner is built on top of it.

## What to validate

Using `lms` CLI (subprocess) and LM Studio's REST v1 API directly — no project code yet, just a scratch script and written-up findings:

1. **Offload settings actually take effect.** Load a model via `lms load` with an explicit `gpu_offload` fraction and (for a MoE model, if one's available) `moe_expert_offload`. Confirm the setting was honored via an observable signal — VRAM usage (`nvidia-smi`), tok/s relative to [spec.md:330](../spec.md)'s measured baselines, or any other reliable signal. Repeat for at least: `gpu_offload: max`, `gpu_offload: off`, and one fractional value.
2. **What `/api/v1/models` actually exposes for a loaded instance.** Does it echo back the deployment settings the model was loaded with (`context_length_used`, `eval_batch_size`, `parallel`, `flash_attention`, `offload_kv_cache_to_gpu`, `num_experts_per_token`, or the offload settings themselves)? This directly resolves whether ticket 08's "unconfirmed" read-back caveat is a real, permanent constraint or was overcautious — record the actual answer either way.
3. **Failure/error shapes for common failure modes.** Deliberately trigger: an invalid/nonexistent model ID on load, an out-of-memory condition (load something too large for the 10GB VRAM budget without CPU offload), and a generation timeout or dropped connection. Record the actual HTTP status/response shape and `lms` CLI exit code/stderr for each — this is the empirical basis the runner's error-handling (retry-then-skip, circuit breaker) needs and currently doesn't have.
4. **Basic generation round-trip**, to confirm the `performance` fields spec.md:114 expects (tokens/sec, TTFT, generation time, output tokens, stop reason) are actually present in a real `/api/v1/chat` response, and note which (if any) are absent so the "recorded as absent/null, never fabricated" rule has real cases to handle.

## Deliverable

A short written findings doc (new file, e.g. `.scratch/local-llm-eval-harness/lm-studio-empirical-findings.md`) covering all four points above, plus the scratch validation script itself (doesn't need to be production code — this ticket's job is proving the assumptions, not building the client). If any finding contradicts what `spec.md` currently states, flag it explicitly rather than silently working around it — that's a signal the spec may need a follow-up amendment before the client module gets built on top of it.

## Acceptance criteria

- All four validation points above have a recorded, empirical answer (not "assumed" or "should work").
- Any contradiction between actual LM Studio behavior and `spec.md`'s current text is called out by name (which line/section, what's actually true instead).
- Findings doc exists and is linked from this ticket's `## Answer` on close.

## Note for future tickets

Every implementation ticket that needs a live LM Studio instance (the LM Studio client module itself, the test-runner, the Local-judge sub-pass) must declare `Blocked by: 34` until this resolves.
