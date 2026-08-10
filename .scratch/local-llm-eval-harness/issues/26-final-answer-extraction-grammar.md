# Final-answer extraction core grammar

Type: grilling
Status: resolved
Blocked by: 09, 13

## Question

[Programmatic scoring mechanics](./09-programmatic-scoring-mechanics.md) established the "Answer: `<value>`" prompt suffix for deterministic extraction, and [Check-type library's starter set](./13-check-type-library-starter-set.md) built `final_answer_match` on top of it, but the common-case grammar itself was never pinned down. Needs: case sensitivity of the "Answer:" marker, whether it must be the last line of the response, and whitespace/punctuation trimming rules. Keep already-deferred edge cases (NaN/infinity, fractions, multiple acceptable answers) deferred per ticket 13 — this ticket is scoped to the common-case grammar only, not re-litigating those.

## Answer

The extraction algorithm, applied to a Generation Record's raw `response` text:

1. **Trim trailing blank lines/whitespace** from the response, then take the last remaining non-empty line as "the last line." A trailing newline or blank line from generation doesn't shift which line counts as last.
2. **Match the marker case-insensitively** at the very start of that line (after trimming its leading whitespace) — `Answer:`, `answer:`, `ANSWER:` all match. The marker must *start* the line, not appear mid-sentence (e.g. "So the final Answer: 42" does not match) — this is a controlled, first-party prompt template the model was explicitly told to follow, so requiring it to actually start the line keeps the grammar deterministic; a model that buries the marker mid-line failed to follow that instruction, and "not extractable" is itself a legitimate signal distinct from "extracted but wrong."
3. **Capture everything after the marker** on that line, trimmed of leading/trailing whitespace only — no punctuation stripping (a trailing period, comma, etc. is left as part of the captured value).
4. If no line in the (blank-trimmed) response matches this grammar, the answer is unextractable — `passed: false` with the distinct `failure_mode` ticket 09 already specified (e.g. "answer not extractable"), never a fallback guess.

**Explicitly not touched by this ticket** (stays deferred per ticket 13): NaN/infinity, fraction parsing, multiple acceptable answers, unit/comma normalization, punctuation stripping beyond plain whitespace. `final_answer_match`'s existing numeric-aware epsilon comparison already tolerates a trailing period on numeric values (e.g. `"42."` parses as `42.0`) without this ticket needing to handle it at the extraction layer.
