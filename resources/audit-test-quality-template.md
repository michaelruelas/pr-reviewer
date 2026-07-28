# Test Quality Audit
**Date:** [YYYY-MM-DD]
**Scope:** [Files / PR branch reviewed]

---

## Summary

[2–3 sentences: overall test-suite signal, highest-risk gap, one
honest positive note. Direct — if the suite is solid, say so.]

The audit covers four things the lens-agents collectively miss:
(1) test assertions against name and intent — catching
"looks-green-but-isn't" tests, (2) test gaps categorized as
Missing / Mis-shaped / Weak-boundary, (3) coupled invariants no
per-function test can catch, and (4) silent fallbacks for
bug-shape re-introduction.

---

## Findings

Findings use the **global tier-prefixed ID scheme**: `B1`, `B2`
for Blocking, `F1`, `F2` for Follow-up, `O1`, `O2` for Optional.
Number across the whole audit. When the test-quality and
deep-review or error-handling agents flag the same fallback, the
synthesis step merges them into one finding with a single ID.

### B1
| Field    | Value                                              |
|----------|----------------------------------------------------|
| Tier     | 🔴 Blocking                                         |
| Decide   | Change now / Defer / Leave as-is                   |
| Category | Mis-shaped / Weak-boundary / Silent-fallback bug shape / Coupled invariant |
| Location | `path/to/file.test.ts:42` — `should reject invalid input` |
| Flagged by | test-quality (and error-handling / deep when they overlap) |

**Observation:** What the test does (or fails to do) — for
mis-shaped tests, name the failure mode the test *claims* to
catch; for silent-fallback findings, name the bug shape the
fallback re-introduces; for coupled invariants, state the
invariant in one sentence.
**Impact:** What ships if this isn't addressed — usually "a real
regression of this failure mode would pass the suite and ship."
**Suggested approach:** [One short paragraph. The author writes
the fix — you supply the rationale and a pointer.]

```language
// sketch of the corrected assertion or fixture
```

[Repeat for each finding, with sequential global IDs.]

---

## Test Gap Categories

When a test-related finding lands, classify it into one of three
categories. The fix differs by category; the default severity is
**Blocking** for Mis-shaped and Weak-boundary because the green
check is misleading.

| Category        | Definition                                                                  | Typical fix          | Default severity |
|-----------------|-----------------------------------------------------------------------------|----------------------|------------------|
| **Missing**     | No test exists for this code path                                           | Write the test       | Often not blocking on its own |
| **Mis-shaped**  | A test exists but the fixture doesn't exercise the failure mode             | Fix the fixture or assertion | Blocking — the green check is a lie |
| **Weak-boundary** | A test exists but exercises a boundary far from where the bug fires       | Retarget the fixture | Blocking if a real regression could ship; otherwise Follow-up |

When a ticket names a real artifact (a specific payload, a
specific fixture size, a specific input), the regression test
should **construct that artifact**, not a synthetic easier
version. If the ticket says "60×40 floor with a rear cantilever
extending past it" and the test uses 60×40 with no cantilever,
that is a mis-shaped fixture even if it is technically exercising
the changed code.

---

## Silent Fallback Bug-Shape Check

For every silent fallback (`?? defaultValue`, `catch { return old }`,
`|| fallback`, `if (!x) return safeDefault`), the audit includes
an explicit check. Findings that result from this check are
**Blocking by default** unless the audit proves the fallback's
behavior is distinct from the pre-fix path under all realistic
inputs. Format them as:

```
**Observation:** The `?? 0` fallback on line N returns the same
value the pre-fix code returned for the input shape the original
bug was about. Under input X, this path quietly hands back the
buggy answer.
**Impact:** If the original bug recurs, this code path does not
catch it.
**Suggested approach:** [One short paragraph — what the fallback
should return, or how to assert it never sees the failing shape.]
```

---

## Non-Issues (Explicitly Verified)

[Required. Tells the author what the audit covered so their
focus can go to what *was* broken. Cost: a paragraph per item.
Benefit: cuts the noise floor by ~80%.]

For each test reviewed, write one line:

- **[Test name] — pass.** [What failure mode the test exercises
  and why the assertion catches it.]

Examples:
- **`should reject invalid input` (`payment.test.ts:42`) — pass.**
  Assertion checks both status code (400) and error body
  (`reason: 'INVALID_AMOUNT'`). Reverting the fix would change
  the error body, so the test fails.
- **`should clamp to bounds` (`geometry.test.ts:88`) — pass.**
  Asserts both upper and lower bounds with separate cases; not
  just the upper bound that the fix touched.
- **Reviewed all tests in `services/payments/` — pass.** No
  missing coverage for the changed code paths. All assertions
  trace back to the code they exercise.

---

## Coverage Notes

[One short paragraph on the test surface area the audit covered:
how many tests, what categories, any tests skipped because the
fixture was missing or the code path couldn't be exercised in
isolation.]
