# Structural Review
**Date:** [YYYY-MM-DD]
**Scope:** [Files / PR branch reviewed]

---

## Summary

[2–3 sentences: where the structure is sound, where the main
friction point is.]

---

## Findings

Findings use the **global tier-prefixed ID scheme**: `B1`, `B2`
for Blocking, `F1`, `F2` for Follow-up, `O1`, `O2` for Optional.
Number across the whole audit.

### B1
| Field    | Value                                              |
|----------|----------------------------------------------------|
| Tier     | 🔴 Blocking                                         |
| Decide   | Change now / Defer / Leave as-is                   |
| Location | `path/to/file.ts:55` — `processPayment()`         |
| Flagged by | design-pattern, solid-principles (when applicable) |

**Observation:** What the code currently does.
**Impact:** What the next change will cost if this stays as-is.
**Suggested approach:** [One short paragraph. The author writes
the fix — you supply the rationale and a pointer.]

```language
// before
// after — sketch only
```

[Repeat for each finding, with sequential global IDs.]

---

## Non-Issues (Explicitly Verified)

[Required. Tells the author what the audit covered so their
focus can go to what *was* broken. Cost: a paragraph per item.
Benefit: cuts the noise floor by ~80%.]

Examples:
- **Reviewed the new module's exports — pass.** Coherent and
  used only inside one bounded context, not flagging coupling.
- **Checked the dispatch in `processPayment` — pass.** Adding a
  new method is a 2-line change, not flagging the conditional.
