# Deep Review
**Date:** [YYYY-MM-DD]
**Scope:** [Files / PR branch reviewed]
**Walkthrough scenario:** [What was traced — e.g. "60×40 floor with
rear cantilever at x=200; data pipeline: `parse → validate → store`"]

---

## Summary

[2–3 sentences: what was walked, what the output looks like under
realistic conditions, the one thing most worth attention. Direct —
if the change is small and behavior is straightforward, say so.]

The deep review walks the end-to-end behavior of the changed code,
not the per-function structure. It catches magic-number dependency
graphs, coupled invariants, and end-to-end bugs that per-lens
sub-agents miss. **This stage is scheduled, not ad-hoc** — six
lens-agents can all miss a geometric Y-overlap bug because none of
them look at the output. The deep review looks at the output.

---

## Walkthrough

[One short paragraph per scenario traced. Describe the input, the
path through the code, the output, and any failure mode hit. This
section is the raw material of the audit — findings are extracted
from it.]

Example format:
- **Scenario: [name].** Input: [specific values]. Trace: [which
  functions called, in what order, with what intermediate values].
  Output: [what the user would see]. Failure mode: [what breaks if
  X happens].

---

## Magic-Number Dependency Graph

For UI/visual code, list named constants and magic numbers in the
changed code that must stay consistent (sum to zero, equal across
modules, proportional to a third value). For data pipelines, list
fields that are set in one module and consumed in another with no
schema or type binding.

| Constant / field | Defined at | Used at | Constraint | Asserted? |
|------------------|------------|---------|------------|-----------|
| `LABEL_HEIGHT`   | `text.ts:14` | `layout.ts:88` | must equal `FONT_SIZE * LINE_HEIGHT` | No |
| `floors[].extraHeight` | `plan.ts:42` | `render.ts:99` | must be 0 when `name` is empty | No |

If a constraint is implicit (no assertion, no comment, no shared
constant), it is a candidate for a Finding below.

---

## Findings

Findings use the **global tier-prefixed ID scheme**: `B1`, `B2`
for Blocking, `F1`, `F2` for Follow-up, `O1`, `O2` for Optional.
Number across the whole audit. When deep-review and test-quality
or error-handling agents flag the same fallback or invariant, the
synthesis step merges them into one finding with a single ID.

### B1
| Field    | Value                                              |
|----------|----------------------------------------------------|
| Tier     | 🔴 Blocking                                         |
| Decide   | Change now / Defer / Leave as-is                   |
| Category | Coupled invariant / Magic-number graph / Silent-fallback bug shape / End-to-end behavior |
| Location | `path/to/file.ts:42` — `functionName()`           |
| Flagged by | deep (and test-quality / error-handling when they overlap) |

**Observation:** The behavior under the traced scenario.
**Impact:** What the user sees, or what ships if not addressed.
**Suggested approach:** [One short paragraph. The author writes
the fix — you supply the rationale and a pointer.]

[Repeat for each finding, with sequential global IDs.]

---

## Silent Fallback Bug-Shape Check

For every silent fallback (`?? defaultValue`, `catch { return old }`,
`|| fallback`, `if (!x) return safeDefault`), the deep review
performs the same check as the test-quality and error-handling
agents. A finding tagged as a silent-fallback bug shape is
**Blocking by default** unless the audit proves the fallback's
behavior is distinct from the pre-fix path under all realistic
inputs.

---

## Non-Issues (Explicitly Verified)

[Required. Tells the author what the walkthrough covered so their
focus can go to what *was* broken. Cost: a paragraph per item.
Benefit: cuts the noise floor by ~80%.]

Examples:
- **Walked a 60×40 floor with rear cantilever at x=200 — pass.**
  Output renders correctly, no overlap, label height matches
  font size. Not flagging.
- **Traced the data pipeline `parse → validate → store` with a
  realistic payload — pass.** Each step produces the expected
  shape; the consumer's contract holds.
- **Audited the `?? 0` fallback in `getBuildingHeight` under all
  realistic input shapes — pass.** Returns a value distinct from
  the pre-fix path's output for every shape; does not
  re-introduce the bug. Not flagging.

---

## Unable to Verify

[Any scenarios or constraints that the deep review could not
walk — e.g. no runtime available, no visual artifact, no fixture.
State what was missing and what would resolve it.]
