# Readability Audit
**Date:** [YYYY-MM-DD]
**Scope:** [Files / PR branch reviewed]

---

## Summary

[2–3 sentences: overall clarity signal, top pattern of concern,
one genuine positive observation.]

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
| Location | `path/to/file.ts:14` — `processData()`            |
| Flagged by | readability (and others when they cite the same line) |

**Observation:** What the current name or value looks like to a
reader.
**Impact:** What misread or slowdown it causes.
**Suggested approach:** [One short paragraph. The author writes
the fix — you supply the rationale and a pointer.]

```language
// before → after
```

[Repeat for each finding, with sequential global IDs.]

**Reminder:** Readability findings are usually **Optional** unless
a name is actively misleading in a way that could cause a bug.

---

## Non-Issues (Explicitly Verified)

[Required. Tells the author what the audit covered so their
focus can go to what *was* broken. Cost: a paragraph per item.
Benefit: cuts the noise floor by ~80%.]

Examples:
- **Reviewed naming across `services/payments/` — pass.** Domain
  terminology (`payment`, `intent`, `charge`) is consistent, not
  flagging.
- **Checked magic values in `pricing.ts` — pass.** All literals
  are wrapped in named constants or are obvious from context
  (e.g. `0`, `100` for percentages), not flagging.

---

## Naming Conventions Observed

Derived from this codebase — use as a reference for new
contributors.

| Element         | Convention                  | Example                    |
|-----------------|-----------------------------|----------------------------|
| Variables       | [camelCase / snake_case]    | `userId`, `requestPayload` |
| Booleans        | `is` / `has` / `should` prefix | `isActive`, `hasPermission` |
| Functions       | verb + noun                 | `getUser`, `validateToken` |
| Event handlers  | `on` + event                | `onUserCreated`            |
| Classes         | PascalCase singular noun    | `UserRepository`           |
| Constants       | UPPER_SNAKE_CASE            | `MAX_RETRY_COUNT`          |
| Files           | [kebab-case / camelCase]    | `user-service.ts`          |

[Adjust each row to match what was actually found in the codebase.]
