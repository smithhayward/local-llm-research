# LM Studio API & CLI Capabilities — Research Notes

**Scope**: Primary-source research (lmstudio.ai/docs and github.com/lmstudio-ai/* only) into LM Studio's local OpenAI-compatible API, its native REST API, and the `lms` CLI, for the purpose of designing a hybrid local-LLM evaluation harness. Target hardware: Ryzen 9 5900XT, 128GB RAM, RTX 3080 10GB VRAM.

**Important context discovered mid-research**: LM Studio 0.4.0 introduced an official **native v1 REST API** at `/api/v1/*`, which is now the officially recommended API and supersedes the older `/api/v0/*` REST API ([REST API overview](https://lmstudio.ai/docs/developer/rest), [API changelog](https://lmstudio.ai/docs/developer/api-changelog)). The docs explicitly say: *"Previously, there was a v0 REST API. With LM Studio 0.4.0, we have officially released our native v1 REST API at `/api/v1/*` endpoints and recommend using it."* ([source](https://lmstudio.ai/docs/developer/rest)). Both `/api/v0/*` and `/api/v1/*` are documented as currently working; the OpenAI-compatible surface (`/v1/*`, no `/api` prefix) is a third, separate compatibility layer that also still exists. This report documents all three where relevant, since the harness may target any of them.

---

## 1. Programmatic model lifecycle

**Short answer: yes — model listing, loading, unloading, and (indirectly) switching are all scriptable/headless, via both the `lms` CLI and REST endpoints. No GUI interaction is required**, provided either `lms server start` (server) and/or `lms daemon up` (llmster headless daemon) has been run.

### `lms` CLI subcommands

All flags below are taken verbatim from the flag tables in LM Studio's own docs.

- **List models on disk**: `lms ls`
  Flags: `--llm` (show only LLMs), `--embedding` (show only embedding models), `--json` (output as JSON), `--detailed` (show detailed info), `--host <host>` (target a remote LM Studio instance). ([lms ls](https://lmstudio.ai/docs/cli/local-models/ls))
  Docs do **not** publish an example of the `--json` or `--detailed` output structure — field names for those modes are not documented (gap, see below).

- **List currently loaded models**: `lms ps`
  Flags: `--json` (machine-readable output), `--host <host>`. Example plain-text output shows `Identifier`, `Type`, `Path`, `Size`, `Architecture` per loaded model. ([lms ps](https://lmstudio.ai/docs/cli/local-models/ps)) As of LM Studio 0.3.27, `lms ps --json` also reports "each model's generation status and the number of queued prediction requests" ([API changelog](https://lmstudio.ai/docs/developer/api-changelog)) — exact JSON field names for these are not shown.

- **Load a model**: `lms load <model_key> [options]`
  Documented flags: `[path]` (optional, positional — prompts interactively if omitted), `--ttl <seconds>` (auto-unload after N seconds idle), `--gpu <0-1|off|max>` (GPU offload fraction), `--context-length <N>`, `--identifier "<name>"` (custom identifier used in the `model` field of subsequent API calls), `--estimate-only` (print a memory estimate and exit without loading), `--host <host>`. ([lms load](https://lmstudio.ai/docs/cli/local-models/load))
  Example: `lms load --estimate-only gpt-oss-120b` prints `Estimated GPU Memory`, `Estimated Total Memory`, and a note *"This model may be loaded based on your resource guardrails settings"* — the docs reference "resource guardrails settings" here but do not further document what those settings are or how to configure them ([lms load](https://lmstudio.ai/docs/cli/local-models/load)).
  Note: a `--yes`/`-y` flag is *used* in one docs example (`lms load openai/gpt-oss-20b --yes` in a systemd unit file) but is **not listed** in the documented flags table for `lms load` — this is an inconsistency in the docs themselves ([Linux Startup Task](https://lmstudio.ai/docs/developer/core/headless_llmster)) vs. ([lms load flags](https://lmstudio.ai/docs/cli/local-models/load)).

- **Unload a model**: `lms unload [model_key]`
  Flags: `[model_key]` (optional — prompts interactively if omitted), `--all` (unload every loaded model), `--host <host>`. ([lms load/unload doc](https://lmstudio.ai/docs/cli/local-models/load) — unload is documented on the same page as load)

- **Server control** (exposes the HTTP API): `lms server start [--port <N>] [--cors] [--bind <address>]`, `lms server status [--json] [--verbose|--quiet|--log-level <level>]`, `lms server stop`. Default bind is `127.0.0.1` (localhost-only); `--bind 0.0.0.0` exposes it on the network and the docs explicitly warn to enable authentication if you do this. `--bind` can also be set via the `LMS_SERVER_HOST` environment variable. ([lms server start](https://lmstudio.ai/docs/cli/serve/server-start), [lms server status](https://lmstudio.ai/docs/cli/serve/server-status), [lms server stop](https://lmstudio.ai/docs/cli/serve/server-stop))

- **Headless daemon control** ("llmster"): `lms daemon up [--json]`, `lms daemon status [--json]`, `lms daemon down`. `lms daemon up --json` example output: `{ "status": "running", "pid": 26754, "isDaemon": true, "version": "0.4.4+1" }`. `lms daemon status --json` example: `{ "status": "running", "pid": 12345, "isDaemon": true }` or `{ "status": "not-running" }`. ([lms daemon up](https://lmstudio.ai/docs/cli/daemon/daemon-up), [lms daemon status](https://lmstudio.ai/docs/cli/daemon/daemon-status))

### REST endpoints for lifecycle management

**Native v1 API (recommended, requires LM Studio ≥ 0.4.0):**
- `GET /api/v1/models` — list models ([docs](https://lmstudio.ai/docs/developer/rest/list))
- `POST /api/v1/models/load` — load a model. Request body: `model` (required), plus optional `context_length`, `eval_batch_size`, `flash_attention`, `num_experts`, `offload_kv_cache_to_gpu`, `echo_load_config`. Response: `type`, `instance_id`, `load_time_seconds`, `status: "loaded"`, optional `load_config`. ([docs](https://lmstudio.ai/docs/developer/rest/load))
- `POST /api/v1/models/unload` — unload a model. Request body: `instance_id` (required). Response: `{ "instance_id": "..." }`. ([docs](https://lmstudio.ai/docs/developer/rest/unload))
- `POST /api/v1/models/download` / `GET /api/v1/models/download/status/:job_id` — download models by catalog id or Hugging Face URL ([docs](https://lmstudio.ai/docs/developer/rest/download), [docs](https://lmstudio.ai/docs/developer/rest/download-status))

**Legacy v0 API** (still working, docs carry a "we recommend v1" warning banner): `GET /api/v0/models`, `GET /api/v0/models/{model}`, `POST /api/v0/chat/completions`, `POST /api/v0/completions`, `POST /api/v0/embeddings`. **The v0 API has no dedicated load/unload endpoints** — model loading for v0 happens only via JIT-on-first-request or via `lms`/the GUI. ([v0 endpoints](https://lmstudio.ai/docs/developer/rest/endpoints))

**OpenAI-compatible layer**: `GET /v1/models` (list only — no load/unload endpoints exist in this compatibility layer) ([docs](https://lmstudio.ai/docs/developer/openai-compat/models)).

### Is "switch" a dedicated operation?

**No — the docs describe no dedicated "switch model" operation.** Switching is achieved by one of:
1. Explicitly calling `POST /api/v1/models/unload` for the old instance and `POST /api/v1/models/load` for the new one (or the `lms unload` / `lms load` CLI equivalents) — two separate calls.
2. Relying on JIT loading + **Auto-Evict**: when Auto-Evict is on (default), a new JIT load automatically unloads the previously JIT-loaded model first, so simply calling the inference endpoint with a different `model` value acts as an implicit switch. ([Idle TTL and Auto-Evict](https://lmstudio.ai/docs/developer/core/ttl-and-auto-evict))

### Headless / no-GUI operation

Confirmed as fully headless-capable, with **two distinct headless modes** documented at [Run LM Studio as a service (headless)](https://lmstudio.ai/docs/developer/core/headless):

1. **llmster (recommended)** — *"a standalone daemon, no GUI required... It can run on Linux boxes, cloud servers, GPU rigs, or your local machine without the GUI."* Installed via `curl -fsSL https://lmstudio.ai/install.sh | bash` (Linux/Mac) or `irm https://lmstudio.ai/install.ps1 | iex` (Windows), started with `lms daemon up`. This is genuinely GUI-free.
2. **Desktop app in headless mode** — requires the full desktop app to be installed (it *"works on Mac, Windows, and Linux machines with a graphical user interface"*), but can be configured (Settings → check "run the LLM server on login") to minimize to the system tray and keep the server running in the background without the window open. This is "backgrounded," not truly GUI-independent, since it needs the GUI-capable app installed.

A worked example of a fully headless systemd unit (`llmster` + `lms load` + `lms server start`, no desktop app at all) is given in [Setup llmster as a Startup Task on Linux](https://lmstudio.ai/docs/developer/core/headless_llmster).

Regardless of mode, the HTTP API itself only comes up once `lms server start` has been run (or the "Start server" toggle in the Developer tab has been used) — the daemon/app process alone does not open the HTTP port ([LM Studio as a Local LLM API Server](https://lmstudio.ai/docs/developer/core/server)).

---

## 2. Per-model metadata

Three different surfaces expose different amounts of metadata. None of the surfaces expose **license** or **Hugging Face model-card text** — those are not returned anywhere in the documented API/CLI and would have to be recorded manually.

### `lms ls` (plain text)

Documented output columns: **PARAMS** (parameter count, e.g. `8B`), **ARCHITECTURE** (e.g. `Llama`, `Mistral`, `Qwen2`), **SIZE** (disk size, e.g. `4.92 GB`) — plus the model name/path. Quantization, context length, and license are **not** shown in the plain `lms ls` table. `--json` and `--detailed` flags exist but their exact output schemas are not shown anywhere in the docs (gap). ([lms ls](https://lmstudio.ai/docs/cli/local-models/ls))

### REST `/api/v0/models` and `/api/v0/models/{model}`

Documented response fields per model: `id`, `object: "model"`, `type` (`"llm"`/`"vlm"`/`"embeddings"`), `publisher`, `arch` (architecture family, e.g. `"llama"`, `"qwen2_vl"`, `"nomic-bert"`), `compatibility_type` (`"gguf"`/`"mlx"`), `quantization` (a plain string, e.g. `"Q4_K_M"`, `"4bit"`, `"Q4_0"`), `state` (`"not-loaded"`/loaded), `max_context_length`. **No `size_bytes` field is present in the v0 example response** — file size is not exposed via v0. ([v0 endpoints](https://lmstudio.ai/docs/developer/rest/endpoints)) As of 0.3.16, v0's `GET /models` also returns a `capabilities` array (e.g. `"tool_use"`) per model ([API changelog](https://lmstudio.ai/docs/developer/api-changelog)).

### REST `/api/v1/models` (recommended)

This is the richest documented surface. Per the field table and example response in [List your models](https://lmstudio.ai/docs/developer/rest/list):

| Field | Auto-returned? | Notes |
|---|---|---|
| `type` (`"llm"`\|`"embedding"`) | Yes | |
| `publisher` | Yes | |
| `key` (unique id) | Yes | |
| `display_name` | Yes | |
| `architecture` | Yes (LLMs); the doc says "absent for embedding models" — but the v0 example elsewhere shows an `arch` value for an embedding model, so treat this v1 "absent" rule with some caution | |
| `quantization.name`, `quantization.bits_per_weight` | Yes | structured object, not a bare string as in v0 |
| `size_bytes` | Yes | file size on disk — **only exposed here**, not in v0 or plain `lms ls` |
| `params_string` | Yes | human-readable parameter count, e.g. `"7B"`, `"26B-A4B"`; `null` for some embedding models |
| `max_context_length` | Yes | model's max supported context |
| `loaded_instances[].config.context_length` | Yes, but only for models currently loaded | the *configured* (in-use) context length of a running instance, distinct from `max_context_length` |
| `loaded_instances[].config.{eval_batch_size, parallel, flash_attention, num_experts, offload_kv_cache_to_gpu}` | Yes, only for loaded LLM instances | `parallel` = max concurrent predictions for that instance |
| `format` (`"gguf"`\|`"mlx"`) | Yes | |
| `capabilities.{vision, trained_for_tool_use, reasoning}` | Yes (LLMs); absent for embedding models | |
| `description` | Yes, but frequently `null` in examples | |
| `variants` / `selected_variant` | Yes, only present for multi-quantization-variant models | |
| **License** | **No** | not present anywhere in the schema — must be looked up manually (e.g. Hugging Face model card) |

### Summary of "must be recorded manually"

- **License**: not exposed by any documented endpoint or `lms` output — confirmed absent from every schema fetched (v0 model object, v1 model object, `lms ls` columns). Must be sourced from the Hugging Face model card by a human.
- **Parameter count**: exposed automatically (`params_string` in v1, `PARAMS` column in `lms ls`), though as a human-readable string like `"7B"`, not a precise integer.
- **Quantization**: exposed automatically in both v0 (`quantization` string) and v1 (`quantization.name`/`quantization.bits_per_weight` object).
- **Architecture family**: exposed automatically (`arch`/`architecture`), with the caveat above about embedding-model coverage being possibly inconsistent between v0/v1 docs.
- **Context length**: `max_context_length` is exposed automatically; the *loaded* effective context length is also exposed automatically for currently-loaded instances (`loaded_instances[].config.context_length`).
- **File size**: exposed automatically via v1 (`size_bytes`) and `lms ls` (`SIZE` column), but **not** via v0.

---

## 3. Concurrency and failure modes

### Can more than one model be loaded at once?

**Yes — LM Studio explicitly supports multiple models loaded simultaneously**, but the rules differ for manually-loaded vs. JIT-loaded models:

- **Manually loaded models** (via `lms load`, the REST `/api/v1/models/load` endpoint, the GUI, or the Python SDK's `.load_new_instance()`) are **not** subject to Auto-Evict and can coexist: *"Non-JIT loaded models are not affected"* by Auto-Evict ([Idle TTL and Auto-Evict](https://lmstudio.ai/docs/developer/core/ttl-and-auto-evict)). The Python SDK docs state directly: *"Use `load_new_instance()` to load a new instance of a model, even if one already exists. This allows you to have multiple instances of the same or different models loaded at the same time."* ([Manage Models in Memory](https://lmstudio.ai/docs/python/manage-models/loading)). There is **no documented numeric cap** on how many manually-loaded models/instances can coexist — the only constraint mentioned is available system resources, gated by an under-documented "resource guardrails" setting referenced (but not explained in detail) in the `lms load --estimate-only` example output ([lms load](https://lmstudio.ai/docs/cli/local-models/load)).
- **JIT-loaded models** (auto-loaded on first inference request) are subject to **Auto-Evict**, which is **on by default**: *"At most 1 model is kept loaded in memory at a time (when loaded via JIT)."* This can be toggled off in Developer tab → Server Settings, in which case JIT-loaded models accumulate in memory until their TTL expires or they're manually unloaded. There's also a separate documented toggle, **"Only Keep Last JIT Loaded Model"**, described as minimizing RAM usage by keeping only the most recently used JIT-loaded model — this and Auto-Evict are both binary on/off switches, not a configurable numeric "max N models" setting. ([Server Settings](https://lmstudio.ai/docs/developer/core/server/settings), [Idle TTL and Auto-Evict](https://lmstudio.ai/docs/developer/core/ttl-and-auto-evict))
- **Per-model request concurrency** (distinct from "how many models are loaded") is controlled separately by a **"Max Concurrent Predictions"** setting, defaulting to **4**, configurable at load time via the GUI's advanced load settings; it enables continuous-batching-style parallel request handling for a single loaded model instance (llama.cpp engine; MLX support "coming soon" per this doc). ([Parallel Requests](https://lmstudio.ai/docs/app/advanced/parallel-requests)) This setting surfaces read-only in the v1 API as `loaded_instances[].config.parallel` ([List your models](https://lmstudio.ai/docs/developer/rest/list)), but **the `POST /api/v1/models/load` request body does not document a field to set it** — only GUI configuration is documented for this setting (gap).

### Idle TTL / auto-unload

Default Idle TTL for JIT-loaded models is **60 minutes**; models loaded via `lms load` have **no TTL by default** and stay loaded until manually unloaded, unless `--ttl <seconds>` is passed. TTL can also be set per-request via a `"ttl"` field in the request payload for both `/api/v0/chat/completions` and `/api/v1/chat`. The idle timer resets on every request to that model. ([Idle TTL and Auto-Evict](https://lmstudio.ai/docs/developer/core/ttl-and-auto-evict))

### Failure modes / error shapes

**This is the area where the official docs are the most sparse.** Findings:

- LM Studio's own docs repository contains a page literally titled "Errors" at `0_app/5_advanced/_errors.md`, intended to describe *"Common errors, what they mean, and how to fix them"* — but as fetched, its body is **placeholder "Lorem ipsum" text**, and the page is not even published on the live site (the leading underscore in the filename hides it from the build; `https://lmstudio.ai/docs/app/advanced/errors` returns 404). This confirms LM Studio does not currently ship a documented error-code/troubleshooting reference for the API. ([source file on GitHub](https://github.com/lmstudio-ai/docs/blob/main/0_app/5_advanced/_errors.md))
- The **only concrete, documented error schema** found anywhere is the SSE `error` event for the streaming `/api/v1/chat` endpoint:
  ```json
  {
    "type": "error",
    "error": {
      "type": "invalid_request",
      "message": "\"model\" is required",
      "code": "missing_required_parameter",
      "param": "model"
    }
  }
  ```
  with `error.type` documented as one of: `invalid_request | unknown | mcp_connection_error | plugin_connection_error | not_implemented | model_not_found | job_not_found | internal_error`. ([Streaming events](https://lmstudio.ai/docs/developer/rest/streaming-events)) This is scoped to `/api/v1/chat` streaming; **no equivalent documented error object exists for `/api/v1/models/load` or `/api/v1/models/unload` failures** (e.g., what an OOM/insufficient-VRAM load failure returns is not documented anywhere in the fetched pages).
  Also note: this event's payload nests `error` *inside* a `{"type": "error", ...}` wrapper — not the bare OpenAI-style `{"error": {...}}` top-level shape.
- The API changelog notes, for LM Studio 0.3.18: *"Errors returned from streaming endpoints now follow the correct format expected by OpenAI clients"* ([API changelog](https://lmstudio.ai/docs/developer/api-changelog)) — this implies OpenAI-compatible-endpoint errors follow OpenAI's `{"error": {"message": ..., "type": ...}}` convention, but no explicit schema/example is shown in any fetched doc page.
- **HTTP status codes for load failures (e.g. OOM), unload failures, or general request errors are not documented anywhere found.** LM Studio docs are silent on this.
- **"Resource guardrails"** (the mechanism presumably meant to prevent OOM loads) is referenced only once, in passing, in the `lms load --estimate-only` example output text — *"This model may be loaded based on your resource guardrails settings"* — with no further documentation of the setting's name, location, thresholds, or behavior on rejection. ([lms load](https://lmstudio.ai/docs/cli/local-models/load)) LM Studio docs are silent on what happens (response shape, exit code) when a load is actually rejected by guardrails or fails from OOM.
- **Timeouts**: no documented server-side timeout for the load, unload, or inference HTTP calls themselves. The only documented timeout behavior found is **client-side**, in the Python SDK: as of SDK version 1.5.0, *"the synchronous API defaults to timing out after 60 seconds with no activity when waiting for a response or streaming event notification from the API server,"* adjustable via `lmstudio.set_sync_api_timeout()` / queryable via `lmstudio.get_sync_api_timeout()`; the asynchronous Python API has no built-in timeout and expects the caller to use `asyncio.wait_for()`/`anyio.move_on_after()`. ([Python SDK docs](https://lmstudio.ai/docs/python)) LM Studio docs are silent on any REST-level (server-enforced) timeout for `/api/v1/models/load`, `/api/v1/models/unload`, or inference calls.

---

## 4. Minimal round-trip example

### Authentication

Confirmed explicitly and unambiguously: *"By default, the LM Studio API server does **not** require authentication. You can configure the server to require authentication by API token in the server settings for added security."* ([Quickstart](https://lmstudio.ai/docs/developer/rest/quickstart)) An optional bearer-token scheme (`Authorization: Bearer $LM_API_TOKEN`) can be turned on via a "Require Authentication" switch in Developer tab → Server Settings (requires LM Studio ≥ 0.4.0), with tokens created/managed via a "Manage Tokens" modal in that same settings panel. ([Authentication](https://lmstudio.ai/docs/developer/core/authentication), [Server Settings](https://lmstudio.ai/docs/developer/core/server/settings)) All example curl commands in the current v1/v0 docs include the `Authorization: Bearer $LM_API_TOKEN` header defensively, even though it is optional unless auth has been explicitly enabled.

### Native v1 API round-trip (recommended by LM Studio)

Non-streaming request/response, exactly as documented ([Chat with a model](https://lmstudio.ai/docs/developer/rest/chat), [Quickstart](https://lmstudio.ai/docs/developer/rest/quickstart)):

```bash
curl http://localhost:1234/api/v1/chat \
  -H "Authorization: Bearer $LM_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "ibm/granite-4-micro",
    "input": "Write a short haiku about sunrise."
  }'
```

Non-streaming response shape (fields per [Chat with a model](https://lmstudio.ai/docs/developer/rest/chat)):

```json
{
  "model_instance_id": "ibm/granite-4-micro",
  "output": [
    { "type": "message", "content": "..." }
  ],
  "stats": {
    "input_tokens": 24,
    "total_output_tokens": 53,
    "reasoning_output_tokens": 0,
    "tokens_per_second": 51.4,
    "time_to_first_token_seconds": 0.111,
    "model_load_time_seconds": 2.656
  },
  "response_id": "resp_..."
}
```
Note `input` accepts either a plain string or a structured array of `{"type":"message"|"image", ...}` objects, and the endpoint is **stateful by default** (`store: true`), returning a `response_id` that can be passed back as `previous_response_id` to continue a conversation without resending history — set `"store": false` for one-off stateless calls. ([Stateful Chats](https://lmstudio.ai/docs/developer/rest/stateful-chats))

Streaming (`"stream": true`) is SSE with named events in this exact raw wire format ([Streaming events](https://lmstudio.ai/docs/developer/rest/streaming-events)):
```
event: <event type>
data: <JSON event data>
```
Event sequence: `chat.start` → optional `model_load.start`/`model_load.progress`/`model_load.end` → optional `prompt_processing.start`/`.progress`/`.end` → optional `reasoning.start`/`.delta`(×N)/`.end` → optional `tool_call.start`/`.arguments`/`.success`|`.failure` → `message.start`/`.delta`(×N)/`.end` → optional `error` → `chat.end` (which carries the full aggregated response equivalent to the non-streaming body).

Python example (not shown as an OpenAI-SDK snippet for this endpoint — LM Studio's own docs use plain `requests` for `/api/v1/chat`, since it's not an OpenAI-compatible route):
```python
import os, requests, json
response = requests.post(
  "http://localhost:1234/api/v1/chat",
  headers={
    "Authorization": f"Bearer {os.environ['LM_API_TOKEN']}",
    "Content-Type": "application/json"
  },
  json={"model": "ibm/granite-4-micro", "input": "Write a short haiku about sunrise."}
)
print(json.dumps(response.json(), indent=2))
```
(verbatim from [Quickstart](https://lmstudio.ai/docs/developer/rest/quickstart))

### OpenAI-compatible round-trip (documented alternative, for reusing the OpenAI SDK)

LM Studio's own docs show pointing the official `openai` Python package at the local server ([Chat Completions](https://lmstudio.ai/docs/developer/openai-compat/chat-completions), [OpenAI Compatibility Endpoints overview](https://lmstudio.ai/docs/developer/openai-compat)):

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:1234/v1", api_key="lm-studio")

completion = client.chat.completions.create(
  model="model-identifier",
  messages=[
    {"role": "system", "content": "Always answer in rhymes."},
    {"role": "user", "content": "Introduce yourself."}
  ],
  temperature=0.7,
)

print(completion.choices[0].message)
```
Note the docs use the literal placeholder string `api_key="lm-studio"` — since auth is off by default, this value is not checked; it exists only because the OpenAI SDK requires *some* non-empty `api_key` string to be set client-side.

Equivalent curl, per [endpoints.mdx](https://lmstudio.ai/docs/developer/openai-compat) (path adapted; base example shown is for chat completions):
```bash
curl http://localhost:1234/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "use the model identifier from LM Studio here",
    "messages": [{"role": "user", "content": "Say this is a test!"}],
    "temperature": 0.7
  }'
```
Documented supported payload parameters for this endpoint: `model, top_p, top_k, messages, temperature, max_tokens, stream, stop, presence_penalty, frequency_penalty, logit_bias, repeat_penalty, seed` ([Chat Completions](https://lmstudio.ai/docs/developer/openai-compat/chat-completions)) — the docs do not show a full response-body example for this endpoint on this page and instead point to OpenAI's own API reference for full response semantics; the harness should not assume any field beyond what's independently confirmed via the v0 example below.

### Legacy v0 round-trip (fully documented request AND response shape, useful as the most concrete example found)

```bash
curl http://localhost:1234/api/v0/chat/completions \
  -H "Authorization: Bearer $LM_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "granite-3.0-2b-instruct",
    "messages": [
      { "role": "system", "content": "Always answer in rhymes." },
      { "role": "user", "content": "Introduce yourself." }
    ],
    "temperature": 0.7,
    "max_tokens": -1,
    "stream": false
  }'
```
Documented response (non-streaming), verbatim shape from [v0 endpoints](https://lmstudio.ai/docs/developer/rest/endpoints):
```json
{
  "id": "chatcmpl-i3gkjwthhw96whukek9tz",
  "object": "chat.completion",
  "created": 1731990317,
  "model": "granite-3.0-2b-instruct",
  "choices": [
    {
      "index": 0,
      "logprobs": null,
      "finish_reason": "stop",
      "message": { "role": "assistant", "content": "..." }
    }
  ],
  "usage": { "prompt_tokens": 24, "completion_tokens": 53, "total_tokens": 77 },
  "stats": {
    "tokens_per_second": 51.43709529007664,
    "time_to_first_token": 0.111,
    "generation_time": 0.954,
    "stop_reason": "eosFound"
  },
  "model_info": { "arch": "granite", "quant": "Q4_K_M", "format": "gguf", "context_length": 4096 },
  "runtime": { "name": "llama.cpp-mac-arm64-apple-metal-advsimd", "version": "1.3.0", "supported_formats": ["gguf"] }
}
```
This v0 shape is the only place in the fetched docs where a full chat-completion **response** body — including the `stats`, `model_info`, and `runtime` blocks — is shown verbatim end-to-end, which is why it's included here even though v1 is now recommended for new integrations. Streaming-mode SSE framing for v0/`/v1/chat/completions` (as opposed to `/api/v1/chat`) is **not shown as an explicit example** in any fetched page — I did not find a documented raw SSE payload example for the OpenAI-compatible or v0 chat-completions endpoints, only for `/api/v1/chat` (covered above). This is inferred to likely follow the standard OpenAI `data: {...chunk...}` / `data: [DONE]` convention given the changelog note that "Errors returned from streaming endpoints now follow the correct format expected by OpenAI clients," but **I could not confirm this with a directly quoted doc example**, so treat it as inferred, not documented.

---

## Open questions / gaps

LM Studio's own docs did not answer, or only partially answered, the following — noted explicitly rather than filled with assumptions:

1. **Exact JSON schema for `lms ls --json` and `lms ls --detailed`** — flags are documented to exist, but no example output/field names are shown anywhere in the fetched docs.
2. **Exact JSON schema for `lms ps --json`** beyond the changelog's prose mention that it includes "generation status" and "number of queued prediction requests" — no field names given.
3. **"Resource guardrails" mechanics** — referenced by name in one `lms load --estimate-only` example line, but never documented: no page explains the setting's location, thresholds, units, or default value, nor what response/exit code results when a load is blocked by it.
4. **HTTP status codes and error-body shape for model load/unload failures** (e.g., OOM, invalid model id, model already loaded) — not documented anywhere found; the one dedicated "Errors" page in the docs repo is unpublished placeholder text.
5. **Server-enforced timeouts** for `/api/v1/models/load`, `/api/v1/models/unload`, or any inference call — not documented; only a client-side Python SDK synchronous-call timeout (default 60s, configurable) is documented, and that is a client behavior, not a server contract.
6. **Whether `architecture`/`arch` is reliably present for embedding models** — the v1 docs say the field is "absent for embedding models," but the v0 example response shows an embedding model (`nomic-bert`) with an `arch` value populated. This is an apparent inconsistency between the v0 and v1 doc pages that I could not resolve from the docs alone.
7. **No documented request field to set "Max Concurrent Predictions"** via `POST /api/v1/models/load` — the setting is described as GUI-only ("advanced load settings"), even though its resulting value is exposed read-only via the API (`loaded_instances[].config.parallel`).
8. **Streaming SSE payload shape for `/v1/chat/completions` (OpenAI-compatible) and `/api/v0/chat/completions`** — not shown as a concrete example anywhere in the fetched docs, unlike `/api/v1/chat`, whose streaming events are fully documented. Only inferable from a changelog note that its error formatting matches "what OpenAI clients expect."
9. **`--yes`/`-y` flag on `lms load`** — used in one docs example (headless/systemd setup guide) but absent from the documented flags table for `lms load`; unclear if this is a real, stable flag or a documentation oversight.
10. **License field** — confirmed absent from every model-metadata surface checked (`lms ls`, `/api/v0/models`, `/api/v1/models`); LM Studio docs are silent on any way to retrieve license info programmatically. This will need to be a manually-recorded field in the harness's model registry.
