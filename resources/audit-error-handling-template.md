# Error Handling Audit
**Date:** [YYYY-MM-DD]
**Scope:** [Files / PR branch reviewed]

---

## Summary

[2–3 sentences: overall resilience signal, highest-risk gap, one
honest positive note.]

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
| Location | `path/to/file.ts:99` — `createUser()`             |
| Flagged by | error-handling (and test-quality / deep when they hit the same fallback) |

**Observation:** What the code does (or doesn't do) on failure.
**Impact:** What happens at runtime if this path is hit.
**Suggested approach:** [One short paragraph. The author writes
the fix — you supply the rationale and a pointer.]

```language
// minimal sketch of the approach
```

[Repeat for each finding, with sequential global IDs.]

### Silent Fallback Bug-Shape Check

For every silent fallback (`?? defaultValue`, `catch { return old }`,
`|| fallback`, `if (!x) return safeDefault`), the audit includes an
explicit check. Format findings that result from this check as:

```
**Observation:** The `?? 0` fallback on line N returns the same
value the pre-fix code returned for the input the original bug was
about. Under input shape X (the original failing case), this path
quietly hands back the buggy answer.
**Impact:** If the original bug recurs, this code path does not
catch it.
**Suggested approach:** [One short paragraph — what the fallback
should return, or how to assert it never sees the failing shape.]
```

A finding tagged as a silent-fallback bug-shape is **Blocking by
default** unless the audit can prove the fallback's behavior is
distinct from the pre-fix path under all realistic inputs.

[Repeat for each fallback found.]

---

## Non-Issues (Explicitly Verified)

[Required. Tells the author what the audit covered so their
focus can go to what *was* broken. Cost: a paragraph per item.
Benefit: cuts the noise floor by ~80%.]

Examples:
- **Reviewed the `Promise.all` on line 88 — pass.** Wrapped in
  `try/catch` with structured logging, not flagging.
- **Audited the `?? 0` fallback in `getBuildingHeight` — pass.**
  Under all realistic inputs it returns a value distinct from the
  pre-fix path's output, so it does not re-introduce the bug
  shape. Not flagging.
- **Reviewed the new error category `ValidationError` — pass.**
  Returns 422 in all observed paths, not flagging.
