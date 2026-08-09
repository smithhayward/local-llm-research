# Repo/workspace folder layout

Type: grilling
Status: resolved
Blocked by: 08

## Question

Several prior tickets already fixed *pieces* of the physical layout in passing, but nothing has pinned down the whole directory tree:

- Already fixed: model registry lives at `models/registry.json` (ticket 06); task categories live one-file-per-category under `suite/` plus `suite/index.md` (ticket 03); Generation Record filenames follow `{timestamp}__{model_id}__{task_id}__{run_id_short}.json` (ticket 06).
- Not yet fixed: what directory Generation Records live in; where Judgment Records and Check Records live and what their filenames look like (linked by `run_id` like Generation Records, but their own shape — ticket 06/07/09); where `roster.json` lives (ticket 05 fixed its purpose/contents, not its path); where `batch.json` lives (ticket 07); where the generic judge rubric's anchor text and the failure-mode tag vocabulary live as content files (ticket 07 — described as `rubric.md`/`failure-modes.md`-shaped but not placed); where the test-runner's ephemeral materialized run-plan lives as a "scratch/state location" (ticket 08 named the concept, not the path).

Resolve the whole tree in one pass: top-level layout, and for each of the above, its directory and filename convention. Note the SQLite/query-index layer is now out of scope for this spec (destination redrawn 2026-08-08), so this doesn't need to reserve space for it.

## Answer

**Top-level layout is the repo root itself** — this is a single-purpose repo with no code yet, and every prior ticket already assumed flat top-level paths (`models/registry.json`, `suite/`), so there's no separate `harness/` subdirectory to carve out.

```
models/
  registry.json                                                        # ticket 06, unchanged
  roster.json                                                          # new
suite/
  index.md                                                             # ticket 03, unchanged
  <category>.md ...                                                    # ticket 03, unchanged
judging/
  rubric.md                                                            # new
  failure-modes.md                                                     # new
records/
  generations/
    {timestamp}__{model_id}__{task_id}__{run_id_short}.json            # ticket 06 filename, new directory
  judgments/
    {timestamp}__{model_id}__{task_id}__{run_id_short}__{judge_tier}.json   # new
  checks/
    {timestamp}__{model_id}__{task_id}__{run_id_short}.json            # new
  batches/
    {timestamp}__{batch_id_short}.json                                 # new
.state/
  plans/
    {timestamp}__{plan_id_short}.json                                  # new
```

**`records/` holds every machine-created, immutable, per-event JSON record** — Generation, Judgment, Check, and Batch alike — as sibling subdirectories, one type per folder. This exists so ticket 11's judging pass (content-level scan-and-diff: enumerate Generation Records, separately enumerate existing Judgment/Check Records, diff by `run_id`) is a plain directory listing per type rather than a filename-pattern filter over a mixed folder. Batch records join as a fourth sibling rather than living elsewhere — despite being closer to per-invocation config than a per-Generation-Record output, they're still machine-created and immutable, same storage pattern as the other three.

**Judgment and Check filenames mirror Generation Record's denormalized pattern** (`{timestamp}__{model_id}__{task_id}__{run_id_short}`, ticket 06) rather than a bare `{run_id}` — the "human-browsable/sortable/greppable" goal that motivated Generation Record's filename applies equally to browsing `judgments/` or `checks/` directly. Judgment Records append a `__{judge_tier}` suffix (`local`/`cloud`) to disambiguate the two judgments a single run can have; Check Records need no suffix since there's at most one per Generation Record.

**Batches are one-file-per-batch**, not a single `batch.json` array as earlier tickets' shorthand implied — batches are created per test invocation (machine-created, not hand-curated like the registry/roster), so they get the same immutable-per-event treatment as the other three `records/` subdirectories rather than registry.json/roster.json's hand-edited-array treatment. Filename: `{timestamp}__{batch_id_short}.json`.

**`roster.json` lives alongside `registry.json` in `models/`** — separate schema (ticket 05's explicit reason for splitting them), but co-located since both describe the model universe and it's the natural place to look for "model stuff." (Its field-level schema is still open — see the map's remaining fog.)

**New `judging/` directory** holds the rubric's anchor text (`rubric.md`) and the failure-mode tag vocabulary (`failure-modes.md`) as hand-authored, frictionlessly-growable content files — parallel in spirit to `suite/`'s per-category task files, not process documentation, so they don't go under `docs/` (which is reserved for ADRs and agent-facing meta docs per the existing convention).

**New `.state/` directory** holds the test-runner's ephemeral materialized run-plan (`plans/{timestamp}__{plan_id_short}.json`). Deliberately not reused from the existing `.scratch/` directory — that's the wayfinder skill's own planning-document home (this map lives there), and conflating it with harness runtime state would blur two unrelated concerns. No separate "already-written" resumability tracking file is needed inside `.state/`: ticket 08 already established that resumability comes from scanning `records/generations/` for which `run_id`s already have a written file, not a second bookkeeping artifact.

**Still open** (unchanged by this ticket): `roster.json`'s field-level schema, the check-type library's starter set — this ticket settled *where* things live, not the remaining *shapes*.
