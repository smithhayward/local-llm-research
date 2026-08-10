# Flat JSON as canonical storage, with generation and judgment kept as separate linked records

**Status**: accepted

The evaluation harness needs run data that's both git-diffable/auditable and able to support a tiered (local + cloud) judging scheme, where the same Generation Record can be judged more than once and re-judged later without re-running generation.

**Decision**: Generation Records and Judgment Records are stored as flat, immutable JSON files — the canonical source of truth — not in a database first. Judgment Records are separate files linked to their Generation Record by Run ID, not embedded in it. A swappable query/index layer (SQLite to start) is built over these files for analysis; it is derived and rebuildable, never the source of truth, so it can be replaced later (e.g. by Postgres-in-Docker) without touching the underlying records.

**Why**: flat files keep every run self-contained, human-browsable, and free of referential-integrity requirements. Separating generation from judgment fits the one-to-many tiered-judge design without mutating an otherwise-immutable Generation Record on re-judgment. Keeping the query layer swappable avoids committing early to a database technology before the harness's real query patterns are known.

## Considered options

- **Single combined record per run** (generation + judgment together) — rejected: doesn't cleanly support multiple judgments of the same generation without either duplicating generation data per judgment or mutating a file meant to be immutable.
- **Database-first** (e.g. Postgres from day one) — rejected for now: commits to infrastructure before real usage patterns are known. Flat files as the source of truth mean a database can be added or swapped later as a pure indexing change, not a migration of meaning.

## Consequences

Any tooling built on top of these records must treat the flat JSON files as authoritative and the SQLite (or later) index as derived. Aggregation/analysis logic should always be able to rebuild its index from the flat files alone, with no information loss if the index is deleted.

## Amendment (2026-08-09)

The Local LLM Evaluation Harness effort (`.scratch/local-llm-eval-harness/`) redrew its destination on 2026-08-08 to drop the query/index layer described above from that effort's scope entirely — see the map's Notes and Out-of-scope sections. This ADR's core decision (flat files as canonical, immutable source of truth; generation and judgment kept as separate linked records) still stands and is unaffected. Only the "a swappable query/index layer... is built over these files for analysis" clause is superseded for that effort — no index is being built there at all, not even a swappable one. A future effort that does design an index/query layer over the accumulated corpus should still treat flat files as authoritative and the index as derived/rebuildable, per this ADR's original consequences.
