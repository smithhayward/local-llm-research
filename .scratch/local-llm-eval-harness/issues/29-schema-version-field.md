# `schema_version` on the four event record types

Type: grilling
Status: resolved
Blocked by: 06

## Question

Should Generation, Judgment, Check, and Batch records ([Metadata schema](./06-metadata-schema.md)) each carry a `schema_version` field? This was never actually decided: an `AskUserQuestion` was posed on it in an earlier session but rejected before being answered (the user redirected elsewhere), and it was never re-asked.

Scope: this ticket covers only the four event/record types (Generation, Judgment, Check, Batch). `registry.json` and `roster.json` explicitly stay without one, per [roster.json field-level schema](./14-roster-json-field-schema.md)'s existing "stays minimal like `registry.json`" decision — don't reopen that.

If the answer is yes, what shape does the field take (a flat integer per record type? a single harness-wide version? per-field versioning?), and what triggers a bump?

## Answer

**Yes** — Generation, Judgment, Check, and Batch records each gain a `schema_version` field. These four are immutable, accumulating, git-diffable files that make up the sole persistence layer (per ADR-0001), and the schema has already changed shape multiple times in a single day (`deployment_config`, `batch_id`, `failure_modes`, `architecture_type_source`). With no query/index layer to paper over shape drift, future tooling reading old files needs a reliable way to know which shape a given file is. `registry.json`/`roster.json` explicitly stay excluded — that's a mutable, hand-edited singleton, not an accumulating immutable record, and ticket 14's "stays minimal" call for it isn't reopened.

**Shape**: a flat integer, **independent per record type** — Generation Record's `schema_version`, Judgment Record's `schema_version`, Check Record's `schema_version`, Batch Record's `schema_version`, each its own counter starting at `1`. Not a single harness-wide version, and not per-field versioning: the four types have already evolved independently in practice (Judgment Record's `score` shape changed without touching Generation Record), so coupling them would force unrelated bumps; per-field versioning is more precision than this deliberately-minimal spec needs.

**Bump trigger**: breaking changes only — a field removed, renamed, retyped, or made required when it was previously optional. Purely additive optional fields (e.g. today's `architecture_type_source` addition to the registry, or `batch_id`/`trial_group_id`/`controls`/`failure_modes` being added to the four record types over this same day) do **not** bump the version — a reader treats a missing field as "not yet introduced," consistent with the existing convention that an absent/omitted field means "not populated" rather than a schema mismatch (see ticket 06's 2026-08-09 amendment on `performance` passthrough). This keeps bumps rare and meaningful rather than firing on every incremental amendment.

**Starting value**: since no version field existed before this ticket, all four types start at `schema_version: 1`, representing their current shape as of all amendments landed through 2026-08-09 — there's no prior version history to reconstruct retroactively.
