# Code Quality Audit
**Date:** [YYYY-MM-DD]
**Scope:** [Files / PR branch reviewed]

---

## Summary

[2–3 sentences: overall signal, highest-risk area, one honest
positive note. Be direct — if the code is clean, say so.]

---

## Findings

Findings use the **global tier-prefixed ID scheme**: `B1`, `B2`
for Blocking, `F1`, `F2` for Follow-up, `O1`, `O2` for Optional.
Number across the whole audit (not per-agent and not per-PR).

### B1
| Field    | Value                                              |
|----------|----------------------------------------------------|
| Tier     | 🔴 Blocking                                         |
| Decide   | Change now / Defer / Leave as-is                   |
| Location | `path/to/file.ts:42` — `functionName()`           |
| Flagged by | code-quality, error-handling (when multiple lenses cite) |

**Observation:** What the code does.
**Impact:** What this makes harder or riskier.
**Suggested approach:** [One short paragraph. The author writes
the fix — you supply the rationale and a pointer to the approach.]

```language
// minimal sketch of the approach, not a finished implementation
```

[Repeat for each finding, with sequential global IDs.]

---

## Non-Issues (Explicitly Verified)

[This section is required. Tells the author what the audit
covered so their focus can go to what *was* broken. Cost: a
paragraph per item. Benefit: cuts the noise floor by ~80%.]

Format each item as:
- **[What was checked] — pass/fail.** [One sentence of detail if
  needed.]

Examples:
- **Reviewed function `getPlan` for CC — pass.** Sits at 4,
  branching is straightforward, not flagging.
- **Checked file length on `bar.ts` (220 LOC) — pass.** Within
  range, single concern, not flagging.
- **Reviewed imports in `services/payments/` — pass.** No direct
  infrastructure instantiation, not flagging coupling.

---

## Metrics at a Glance

| File | Function | CC | LOC | Notable coupling |
|------|----------|----|-----|-----------------|
