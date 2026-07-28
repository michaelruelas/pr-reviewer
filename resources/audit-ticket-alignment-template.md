# Ticket Alignment Audit

## Ticket Context
- **ID**: <TICKET_ID>
- **Title**: <title>
- **Available**: Yes/No

## Scope Alignment

### In Scope Changes
- <change 1>
- <change 2>

### Out of Scope Changes
- <change 1> — <reason why it seems out of scope>

### Findings
- **B1**: <description of scope mismatch, if any>

## Completeness Check

### Acceptance Criteria Mapping
| Criterion | Addressed | Location | Notes |
|-----------|-----------|----------|-------|
| <criterion 1> | Yes/No/Partial | <file:line> | <notes> |
| <criterion 2> | Yes/No/Partial | <file:line> | <notes> |

### Missing Requirements
- <requirement 1> — <why it's missing>
- <requirement 2> — <why it's missing>

### Findings
- **B2**: <description of completeness issue, if any>

## Non-Issues (Explicitly Verified)

[Required. Tells the author what the audit covered so their
focus can go to what *was* broken. Cost: a paragraph per item.
Benefit: cuts the noise floor by ~80%.]

Examples:
- **Verified all changed files map to the source ticket's
  acceptance criteria — pass.** Each modified file implements
  at least one criterion, and no criterion is left without a
  corresponding file.
- **Walked every `- [ ]` checkbox in the ticket description —
  pass.** All are addressed in the diff.

---

## Summary
- **Scope Alignment**: Good / Has issues / Blocking
- **Completeness**: Complete / Partial / Incomplete
- **Recommendation**: Proceed / Address scope issues / Complete
  missing requirements

---

## Detailed Findings

Findings use the **global tier-prefixed ID scheme**: `B1`, `B2`
for Blocking, `F1`, `F2` for Follow-up, `O1`, `O2` for Optional.
Number across the whole audit.

### B1: <Finding Title>
- **Tier**: 🔴 Blocking
- **Decide**: Change now / Defer / Leave as-is
- **Location**: <file:line>
- **Description**: <detailed description>
- **Ticket Context**: <relevant ticket requirement>
- **Suggested approach**: <what should be done — the author writes
  the fix>

### B2: <Finding Title>
- **Tier**: 🔴 Blocking
- **Decide**: Change now / Defer / Leave as-is
- **Location**: <file:line>
- **Description**: <detailed description>
- **Ticket Context**: <relevant ticket requirement>
- **Suggested approach**: <what should be done — the author writes
  the fix>
