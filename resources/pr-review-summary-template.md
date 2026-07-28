# PR Review: [PR Title or Branch Name]
**Date:** [YYYY-MM-DD]
**Files reviewed:** [N files, +N -N]
**Reviewer:** [name or initials]

---

## Executive Summary

[2–4 sentences. What does this PR do? Is the approach sound? What is
the one area most worth the author's attention? End with a
merge-readiness signal: ready / ready with minor changes / needs
discussion on X first. Write this like you're telling a teammate
where things stand — not like a status report.]

**Surface concerns, don't solve them.** The findings below carry
rationale and a suggested approach. The author writes the fix.

---

## Priority Issue Table

Findings use stable tier-prefixed IDs the author can reference in
commit messages: `B1`, `B2` (Blocking/Bug), `F1`, `F2` (Follow-up),
`O1`, `O2` (Optional). IDs are global across this audit.

| ID  | Tier          | File : Line         | Summary                                              | Decide       |
|-----|---------------|---------------------|------------------------------------------------------|--------------|
| B1  | 🔴 Blocking    | `src/foo.ts:42`     | Test claims to verify the failure mode but doesn't  | Change now   |
| B2  | 🔴 Blocking    | `src/bar.ts:88`     | Silent `?? 0` returns pre-fix value for original bug | Change now   |
| F1  | 🟡 Follow-up   | `src/baz.ts:14`     | Coupled invariant `f + g === 0` not asserted anywhere| Defer        |
| O1  | 🟢 Optional    | `src/qux.ts:99`     | `d` → `document` for clarity                        | Leave as-is  |

---

## Non-Issues (Explicitly Verified)

[This section is the highest-leverage part of the report. Tells the
author what the audit covered so their focus can go to what *was*
broken. Cost: a paragraph per item. Benefit: cuts the noise floor
by ~80%.]

Format each item as:
- **[Category] — [what was checked] — [result].** [One sentence of
  detail if needed.]

Examples:
- **[Test quality] — verified all tests in `payment.test.ts` would
  fail if their respective fixes were reverted — pass.** Each
  assertion exercises the specific failure mode its name claims.
- **[Deep review / visual output] — walked a 60×40 floor with rear
  cantilever at x=200 — pass.** Output renders correctly, no
  overlap.
- **[Coupling] — reviewed the new `NotificationService` dispatch
  — pass.** Adding a new channel is a 2-line change, not flagging.
- **[Error handling] — audited the `?? 0` fallback in
  `getBuildingHeight` — pass.** Under all realistic inputs it
  returns a value distinct from the pre-fix path's output, so it
  does not re-introduce the bug shape.
- **[Ticket alignment] — verified all changed files map to the
  source ticket's acceptance criteria — pass.**

If the audit found nothing for a category, the section can be
shorter. If a category had findings, the Non-Issues section tells
the author *which nearby things were checked and were clean* — so
they don't have to guess.

---

## Ticket Alignment (if ticket context available)

### Ticket Context
- **ID**: [TICKET_ID or "Not available"]
- **Title**: [ticket title or "N/A"]
- **State**: [ticket state or "N/A"]

### Scope Alignment
[Summary of whether changes are related to the ticket. List any
out-of-scope changes.]

### Completeness
[Summary of whether changes complete the ticket requirements. List
any missing acceptance criteria.]

### Ticket Alignment Findings
[List any TA-style findings, but using the global B/F/O ID scheme
(e.g. `B3 — out-of-scope dependency upgrade`).]

---

## Categorized Findings

### Code Quality
### Structural Choices
### Error Handling
### Readability
### Test Quality
### Deep Review
### Ticket Alignment

[Each section lists findings that fall into that lens. Use the
global B/F/O ID. Where multiple lenses flagged the same concern,
cite all contributing lenses in the finding body.]

---

## Suggested PR Comments

These are starting points — the reviewer should rewrite them in
their own voice before posting. The full draft with file/line
mapping for inline comments is in `audits/pr-comments-draft.md`.

[3–5 comments in natural prose. No formula. Vary the length and
style. Some can be one line, some a short paragraph. Write them
like you'd actually say them to the author.]

---

## What This PR Does Well

[Short, specific, name actual behaviors. Cite file and line.
Authors don't get enough of this. Don't pad to balance findings
1:1; if there is little to praise, say so honestly or omit.]

Examples of specific, motivating observations:
- "The error categorization in `errors.ts:42` is clean — each
  error type carries an explicit category, which makes the
  upstream handler simple."
- "The new `validateAddress` test constructs an actual address
  with the new field populated, instead of an empty stub. Easy
  to read what it's verifying."
- "The fallback chain in `pricing.ts:88` is explicit about why
  each fallback exists — the comment earns its keep."

End here. Optional items should not appear in commit messages; if
they appear in the audit, make clear the author may legitimately
ignore them.
