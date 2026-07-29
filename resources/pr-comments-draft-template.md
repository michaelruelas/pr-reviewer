# PR Comment Draft — [PR Title or Branch Name]

> **This is your working copy.** Read through, edit, rewrite, or
> delete comments until they sound like *you*. The tier and decide
> fields are for your reference — don't include them in the posted
> comment.
>
> **Findings use stable tier-prefixed IDs** (`B1`, `F1`, `O1`, ...)
> that the author can reference in commit messages like `fix B1` or
> `address F2`.
>
> **Do not post these comments to GitHub without explicit approval
> from the user.** When the user approves posting, follow the
> instructions in `resources/posting-guide.md` (or use the
> `/attach-review-to-pr` skill) to attach inline comments to the PR.

---

## Comment 1
**ID:** B1
**File:** `path/to/file.ts`
**Line:** 42
**Tier:** 🔴 Blocking — Change now

This loop skips the last element because the condition uses `<`
instead of `<=`. Quick fix:

```ts
for (let i = 0; i <= items.length; i++) {
```

---

## Comment 2
**ID:** B2
**File:** `path/to/file.ts`
**Line:** 88
**Tier:** 🔴 Blocking — Change now

The `?? 0` fallback here returns the same value the pre-fix code
returned for the input the original bug was about. If the bug
recurs along this path, the function quietly hands back the buggy
answer. Worth confirming what this branch is supposed to produce
when `floors` is empty — it might be correct under a different
input shape, but as written it re-introduces the bug.

---

## Comment 3
**ID:** F1
**File:** `path/to/file.ts`
**Line:** 14
**Tier:** 🟡 Follow-up — Defer

The test name says it should reject invalid input, but the
assertion only checks the status code. If the fix were reverted
and the function returned 400 from a different code path, the
test would still pass. Worth tightening the assertion to check
the error body or the specific rejection reason — fine to defer
if this isn't on the critical path.

---

## Comment 4
**ID:** O1
**File:** `path/to/file.ts`
**Line:** 14
**Tier:** 🟢 Optional — Leave as-is

Minor thing: `d` could be `document`, `data`, or `delta` at a
glance. Took me a second to orient. No rush on this one.

---

## Overall PR Comment

[1–3 sentences for the PR-level comment. What's the overall
impression? Is this ready to merge? Keep it conversational — like
you're telling a teammate where things stand.]

---

## Comments I'm NOT Posting (internal reference)

[Any findings from the audit that were valid but not worth a public
comment. Kept here so the reviewer has full context. These should
not appear in commit messages — the author may legitimately ignore
Optional items.]
