# LM Studio API/CLI capabilities

Type: research
Status: resolved

## Question

What do LM Studio's local OpenAI-compatible API and its `lms` CLI actually support for automation on this machine? Specifically:

- Can models be listed, loaded, unloaded, and switched programmatically/headlessly (no GUI interaction required)?
- What metadata does the API/CLI expose per model (parameter count, quantization level, architecture family, context length, license, file size)? Which of these are available automatically vs. must be recorded manually?
- Are there concurrency limits (can more than one model be loaded at once given 10GB VRAM), and what happens on load/unload failures?
- What does a minimal scripted request/response round-trip look like (endpoint shapes, auth, streaming vs. non-streaming)?

This feeds the metadata schema ([Metadata schema](../issues/06-metadata-schema.md)) and the test-runner architecture ([Test-runner architecture & execution design](../issues/08-test-runner-architecture.md)).

## Answer

A deeper primary-source pass (LM Studio's own docs + `lmstudio-ai` GitHub repos, 60 tool calls) superseded the initial summary below. Key findings:

- **Lifecycle**: fully headless via `lms` CLI or REST, no GUI required. LM Studio 0.4.0 added an official **v1 REST API** (`/api/v1/models`, `/models/load`, `/models/unload`) that's now recommended over the older `/api/v0/*` (which has no load/unload endpoints at all — v0 only supports JIT loading). There's no dedicated "switch" op — it's either an explicit unload+load pair, or implicit via JIT loading + Auto-Evict (on by default, keeps at most 1 JIT-loaded model resident). True GUI-free headless operation is the `llmster` daemon (`lms daemon up`); "desktop app minimized to tray" is a second, GUI-dependent headless mode.
- **Metadata**: `/api/v1/models` is the richest surface — auto-exposes `key`, `publisher`, `architecture`, `quantization.{name,bits_per_weight}`, `size_bytes`, `params_string` (e.g. `"7B"`), `max_context_length`, `capabilities`. **License is exposed nowhere** (confirmed absent from every surface checked — `lms ls`, v0, v1) and must be recorded manually. Param count *is* auto-exposed (as a human-readable string, not a precise integer) — correcting the initial finding that it wasn't.
- **Concurrency**: manually-loaded models (`lms load`/`/api/v1/models/load`) can coexist with no documented numeric cap, gated only by an under-documented "resource guardrails" setting and available VRAM/RAM. JIT-loaded models are capped at 1 by default via Auto-Evict. A separate "Max Concurrent Predictions" setting (default 4) governs parallel *requests* to one loaded instance, but has no documented REST field to set it at load time (GUI-only).
- **Failure modes — the weakest-documented area**: LM Studio's own "Errors" doc page is unpublished placeholder text. The only concrete documented error schema is the `/api/v1/chat` SSE `error` event; there's no documented error shape or HTTP status for load/unload failures (e.g. OOM), and no documented server-side timeouts anywhere (only a client-side Python SDK default of 60s).
- **Round-trip**: auth is off by default (optional bearer token, LM Studio ≥0.4.0). Concrete, fully-documented request/response examples exist for `/api/v1/chat` (including full SSE event sequence) and the legacy `/api/v0/chat/completions` (the only endpoint with a complete documented response body, including `stats`/`model_info`/`runtime`). The OpenAI-compatible `/v1/chat/completions` layer is documented for requests but not a full response body.
- 10 explicit documentation gaps are cataloged in the findings file (e.g. no `lms ls --json` schema, an undocumented `--yes` flag used in one example, no v0/v1 agreement on whether `arch` covers embedding models).

Full findings with citations: [research/01-lm-studio-api-capabilities.md](../research/01-lm-studio-api-capabilities.md)
