# Filename-safe encoding for Model ID / Task ID

Type: grilling
Status: resolved
Blocked by: 06, 12, 22

## Question

Every record filename pattern in `spec.md` embeds `model_id` raw (e.g. `spec.md:107`: `{timestamp}__{model_id}__{task_id}__{run_id_short}.json`), but LM Studio model keys commonly look like `publisher/model-name` — a literal `/` is a path separator, not a valid filename component on any OS. This is a concrete implementation blocker, not an edge case. Needs a decided encoding scheme, plus confirmation of whether `task_id` has the same risk.

Surfaced via [spec-review-chatgpt-2.md](./spec-review-chatgpt-2.md) finding #6, against [Metadata schema](./06-metadata-schema.md), [Repo/workspace folder layout](./12-repo-workspace-folder-layout.md), and [Filename short-ID collision policy](./22-filename-short-id-collision-policy.md).

## Answer

**Encoding scheme**: replace `/` with `--`; replace any other character outside `[A-Za-z0-9_.-]` with `_`. Applied to `model_id` wherever it appears in a filename, across all four record types (Generation, Judgment, Check, Batch — Batch filenames don't currently embed `model_id`, so this only actually affects Generation/Judgment/Check).

**Lossy by design, never parsed back**: the encoded filename exists purely for browsability. The exact original `model_id` always lives inside the record's own JSON body (the embedded model-registry snapshot) — same precedent as `run_id_short` (ticket 22): the short/encoded form in a filename is for grepping and recognizing a record at a glance, never the thing code reads to recover identity.

**`task_id` doesn't need encoding** — authors are required to write filesystem-safe slugs (`[a-z0-9_-]+`) when declaring a task, validated at plan-materialization time alongside the other authoring-format checks already established (ticket 23, `spec.md:149`'s "malformed task declarations fail loudly before any model loads"). An unsafe `task_id` is treated the same as any other malformed declaration.
