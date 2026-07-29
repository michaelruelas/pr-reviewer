# Structural & Dependency Audit
**Date:** [YYYY-MM-DD]
**Scope:** [Files / PR branch reviewed]

---

## Summary

[2–3 sentences: where the structure handles change well, where
the main coupling risk is. Honest and specific.]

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
| Location | `path/to/file.ts:1` — `UserService`               |
| Flagged by | solid-principles (and design-pattern when they overlap) |

**Observation:** What the code currently does structurally.
**Impact:** What the next likely change will cost, or what is
already broken.
**Suggested approach:** [One short paragraph. The author writes
the fix — you supply the rationale and a pointer.]

```language
// minimal sketch of the improved structure
```

[Repeat for each finding, with sequential global IDs.]

---

## Non-Issues (Explicitly Verified)

[Required. Tells the author what the audit covered so their
focus can go to what *was* broken. Cost: a paragraph per item.
Benefit: cuts the noise floor by ~80%.]

Examples:
- **Reviewed the new module's imports — pass.** Depends only on
  the `Logger` interface and the `UserRepository` interface,
  with concrete implementations injected at the composition root.
  Not flagging.
- **Checked the dispatch in `NotificationService` — pass.** Single
  case, unlikely to grow, not flagging the conditional.

---

## Structural Snapshot

[One short paragraph or table describing the overall dependency
flow of the changed code: what depends on what, where the seams
are, what is easy to test vs. hard. Helps the author see the big
picture.]
