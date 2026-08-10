# Check-type library's starter set

Type: grilling
Status: resolved
Blocked by: 09

## Question

[Programmatic scoring mechanics for checkable categories](./09-programmatic-scoring-mechanics.md) established that checks are declared as structured data in task markdown and interpreted by "a small fixed library of generic check-type functions," naming `word_count_max`/`min`, `must_contain`, `must_not_contain`, `regex_match`, `json_valid`, `final_answer_match` only illustratively — none of these were actually locked in as the real starter set.

This needs to be enumerated concretely enough to implement against:

- What is the actual starter list of check-type names, and what does each one check?
- What parameters does each take (declared in task markdown alongside the prompt), and what's the declaration shape — is it uniform across check types (e.g. `{type, params}`) or does each type get its own bespoke block?
- What does each type's `detail: {expected, actual}` look like concretely (per ticket 09's shape, numeric wherever the check itself is numeric)?
- Coverage: does the starter set need to cover both categories ticket 03 flagged as checkable (Constrained instruction-following's format/constraint compliance; Multi-step reasoning's `final_answer_match`) with room to grow, or is it deliberately minimal for just what's needed now?
- Extension path: ticket 09 already established that a genuinely new *kind* of check requires touching code (vs. reusing an existing type is a pure markdown append) — does this ticket need to say anything about how that extension happens (e.g. where the library lives in the repo layout from ticket 12), or is that already fully answered?
- Relationship to `final_answer_match` specifically: ticket 09 already specified its extraction mechanism (standard "Answer: <value>" prompt suffix, last-line regex extraction, distinct failure_mode when unextractable) — does this ticket just adopt that as one of the starter types, or refine it further?

This was left as explicit fog by both the map ("The small fixed check-type library's actual starter set... not yet enumerated/implemented") and ticket 12 ("the check-type library's starter set remain[s] open").

## Answer

**Scope: derived from plausible representative task needs, not from real `suite/` files (which don't exist yet — this whole effort is spec-only) and not from ticket 09's full illustrative list.** `suite/` hasn't been authored yet (ticket 03 planned the category files; none are written), so "needs-driven" can't literally mean scanning existing tasks. Instead the starter set is reasoned out from what a handful of representative tasks in the two checkable categories (per ticket 03) would plausibly require — deliberately not the complete illustrative list ticket 09 threw out (`json_valid` was considered and dropped; see below).

**Declaration shape: uniform across every check type**, one list entry per constraint on a task:

```
checks:
  - name: "<check-type-name>"
    params: { ... type-specific ... }
```

`name` (not `type`) was chosen deliberately to match the identity field ticket 09 already fixed on the Check Record's output side (`checks: [{name, passed, detail, failure_mode}]`) — the same field carries a check's identity from declaration through to the produced record, no synonym drift between input and output. One list entry per declared constraint (a task can declare several), per ticket 09's existing per-category mechanics.

**Starter set: six types.**

| `name` | `params` | Match logic | `detail.actual` |
|---|---|---|---|
| `word_count_max` | `{count: <int>}` | naive whitespace-split token count (`len(text.split())`) ≤ `count` — no punctuation/markdown stripping | actual word count (int) |
| `word_count_min` | `{count: <int>}` | same tokenization, count ≥ `count` | actual word count (int) |
| `must_contain` | `{text: "<phrase>"}` | case-insensitive substring search | the matched substring in its original casing, or `null` if not found |
| `must_not_contain` | `{text: "<phrase>"}` | case-insensitive substring search, inverted (`passed` iff not found) | the matched forbidden substring (original casing) if found, else `null` |
| `regex_match` | `{pattern: "<regex>"}` | `re.search` (matches anywhere, not anchored) with **no forced case-insensitivity** — plain Python `re` semantics; an author who wants case-insensitivity uses an inline `(?i)` flag themselves | the matched substring (`match.group(0)`), or `null` if no match |
| `final_answer_match` | `{expected: "<value>"}` | numeric-aware: if both `expected` and the extracted answer parse as numbers, compare with epsilon tolerance (`abs(a-b) < 1e-9`) to absorb float-representation noise; otherwise fall back to trim + case-fold string equality. Extraction is ticket 09's existing mechanism (standard "Answer: `<value>`" prompt suffix, last-line regex extraction — not fuzzy parsing) | the extracted value, or `null` if unextractable (a distinct `failure_mode`, e.g. "answer not extractable", per ticket 09) |

`must_contain`/`must_not_contain`/`regex_match` share one rule: `detail.actual` is always "the matched substring, or `null`" rather than a bare boolean — `passed` is derivable from whether `actual` is `null`, and the non-null case doubles as debugging context (what exactly matched) for free, since locating a match and testing for one are the same underlying operation.

**Coverage**: `final_answer_match` serves Multi-step reasoning (its only check type, per ticket 09). The other five serve Constrained instruction-following — four named types (`word_count_max/min`, `must_contain`/`must_not_contain`) covering the common cases directly, plus `regex_match` as a deliberate generic escape hatch for format constraints that don't fit a named type (e.g. "start every line with X", "respond as a numbered list") rather than growing a new named type for each one. This was a real tradeoff (named-only keeps every check self-describing in task markdown and analysis; adding regex trades some of that legibility for covering realistic constraint tasks without waiting on new code each time) — resolved in favor of including the regex escape hatch.

**JSON checks (`json_valid` and schema conformance) are excluded from the starter set entirely, not deferred as a future check-type addition but flagged as needing its own future ticket if ever pursued.** Bare `json_valid` was considered (it was one of ticket 09's illustrative names) and dropped: it's a weak check on its own (`{}` or `"x"` both pass) and doesn't match what "structured response" tasks actually test in practice, which is schema conformance (required keys, types, enum values) — a materially bigger feature (a small validation subsystem, not a single parse-and-check) that doesn't belong in a "small fixed library" starter set and would deserve its own scoping ticket if a real task ever motivates it.

**Other extras explicitly considered and deferred** (not part of this starter set, no ticket yet, noted here so they aren't re-litigated from scratch later):
- `final_answer_match` numeric comparison: comma/thousands-separator normalization, currency/unit stripping, fraction parsing (`"1/2"` vs `"0.5"`), rounding/precision tolerance beyond float noise, multiple acceptable answers.

**Extension path and code location: unchanged from prior tickets, nothing new to add.** Ticket 09 already fixed the extension rule (reusing an existing type is a pure markdown append; a genuinely new *kind* of check requires touching code). Where the check-type library's code itself lives isn't specified here because it isn't in scope yet — per the map's Destination, this whole effort is a spec, with implementation (including this library's actual code) happening in a later effort; ticket 12's repo-layout tree accordingly has no entry for it.

## Amendment (2026-08-09)

Resolving [Final-answer extraction core grammar](./26-final-answer-extraction-grammar.md) pins down `final_answer_match`'s extraction mechanism precisely: trailing blank lines are stripped first, then the last non-empty line must start (case-insensitively) with the `Answer:` marker; everything after it on that line, trimmed of surrounding whitespace only (no punctuation stripping), is the captured value. See ticket 26 for the full grammar and rationale.
