# pr-reviewer

A comprehensive PR review skill. Reviews code like a pragmatic senior
engineer — calm, specific, and non-accusatory. Surfaces concerns
without solving them. Focuses on things that matter: correctness,
maintainability, coupling, readability, test quality, end-to-end
behavior, and future change risk. Helps the author decide whether to
fix something now, defer it, or leave it alone.

---

## Installation (One Command)

**Via agentskill.sh (all platforms):**
```bash
npx @agentskill.sh/cli@latest setup
```
Then in any session: `/learn @michaelruelas/pr-reviewer`

**Manual install for OpenCode:**
```bash
mkdir -p ~/.config/opencode/skills && \
git clone https://github.com/michaelruelas/pr-reviewer && \
cp -r pr-reviewer ~/.config/opencode/skills/pr-reviewer
```
Restart OpenCode and invoke `@pr-reviewer`.

---

## Usage

### Claude Code / Cowork

Provide the PR diff by pasting it, giving a file path, or sharing
a GitHub URL. Say "review this PR" and the skill activates
automatically.

### OpenCode

After installing, invoke `@pr-reviewer` in any session.

---

## What It Produces

- **`audits/pr-review-summary.md`** — executive summary, prioritized
  issue table with stable tier-prefixed IDs (`B1`, `F1`, `O1`, etc.),
  a "Non-Issues (explicitly verified)" section, suggested PR
  comments, and a "What this PR does well" section.
- **`audits/code-quality.md`** — complexity, coupling, cohesion
  findings.
- **`audits/design-pattern.md`** — structural choices and
  alternatives.
- **`audits/error-handling.md`** — error paths, async safety,
  recovery, and silent-fallback bug-shape checks.
- **`audits/readability.md`** — naming, clarity, signatures, magic
  values.
- **`audits/solid-principles.md`** — coupling, extensibility,
  dependency structure.
- **`audits/test-quality.md`** — test assertions vs. name and
  intent, fixture quality (Missing / Mis-shaped / Weak-boundary),
  coupled invariants, silent-fallback bug shapes.
- **`audits/deep.md`** — end-to-end walkthrough, magic-number
  dependency graphs, visual / output behavior.
- **`audits/ticket-alignment.md`** — ticket scope alignment and
  completeness (when Linear context is available).

---

## Sub-Agents

The skill runs **seven specialized sub-agents in parallel**: six
lens-agents plus one deep-review stage. The deep-review stage is
**scheduled, not ad-hoc** — it runs alongside the lens-agents and
walks the end-to-end behavior (visual output, data pipeline,
magic-number dependency graphs) the way a debugger would.

| Agent | Focus |
|-------|-------|
| `review-code-quality` | Complexity, coupling, cohesion, LOC |
| `review-design-pattern` | Structural choices and practical alternatives |
| `review-error-handling` | Error paths, async safety, recovery, silent-fallback bug shapes |
| `review-readability` | Naming, clarity, signatures, magic values |
| `review-solid-principles` | Coupling, extensibility, dependency structure |
| `review-test-quality` | Test assertions, fixture quality, coupled invariants, fallback shapes |
| `review-deep` | End-to-end walkthrough, magic-number graphs, coupled invariants |

(Plus `review-ticket-alignment` when Linear ticket context is
available.)

---

## Review Philosophy

This skill embodies a specific set of values about how code review
should work:

- **Surface concerns, don't solve them.** Findings carry rationale
  and a suggested approach. The author writes the fix. They have
  context the reviewer doesn't.
- **Audit tests as well as code.** A test that *claims* to verify
  the failure mode but doesn't is worse than no test — it erodes
  trust in the suite. Read every test's assertions against its
  name and intent.
- **Make deep review systematic.** Six lens-agents can all miss a
  geometric Y-overlap bug. The deep-review stage walks the visual
  output, not the per-function structure.
- **Verify what isn't broken.** Every summary includes a
  "Non-Issues (explicitly verified)" section. Tells the author
  what the audit covered so their focus goes to what *was*
  broken.
- **Audit function composition.** Coupled invariants
  (`f + g === 0` across two functions) cannot be caught by
  per-function tests. Always ask: "what does this function *not*
  test that the next caller assumes?"
- **Audit silent fallbacks for bug shape.** A `?? defaultValue`
  that returns the same value as the pre-fix path is the
  highest-priority finding — it means if the original bug
  recurs, this code path quietly hands back the buggy answer.
- **Use stable, tier-prefixed IDs.** Findings are numbered
  `B1`, `B2` (Blocking/Bug), `F1`, `F2` (Follow-up), `O1`, `O2`
  (Optional) — globally across the audit. The author can write
  commit messages like `fix B1` and trace them back.
- **Distinguish three categories of test gap.** Missing /
  Mis-shaped / Weak-boundary have different fixes (write, fix
  fixture, retarget) and different default severities.
- **End with "What this PR does well."** Short, specific, name
  actual behaviors. Authors don't get enough of this.
- **Bound your authority.** Findings carry rationale and a
  suggested approach, not "you must." [Optional] means "consider
  this"; [Blocking] means "I think this is wrong." Reserve
  [Blocking] for findings that would survive an honest
  "I disagree" from the author.
- **Assume good intent.** The author had a reasonable reason for
  every choice unless there is a clear bug.
- **Focus on the diff.** Pre-existing issues outside the changed
  code are out of scope.
- **Three tiers, not ten.** Every finding is Blocking,
  Follow-up, or Optional — and every finding says whether to
  change it now, defer, or leave it alone.
- **No framework-policing.** SOLID, GoF patterns, and similar
  frameworks are only named when the name itself helps the
  author act.
- **No speculative performance claims.** Performance is flagged
  only when there is an algorithmic reason or a measurement.
- **Refactors are optional by default.** A refactor is only
  Blocking if it fixes a bug or unblocks a change already in
  progress.
- **Don't overclaim certainty.** "Probably re-introduces the
  same bug shape" is right; "definitely will break" is rarely
  true and erodes trust when wrong.

---

## Repository Structure

```
pr-reviewer/
├── SKILL.md                          # Skill entry point (all platforms)
├── README.md
├── .gitignore
├── agents/                           # Sub-agents (dispatched by orchestrator)
│   ├── review-pr.md                  # OpenCode orchestrator
│   ├── review-code-quality.md        # Complexity, coupling, cohesion
│   ├── review-design-pattern.md      # Structural choices
│   ├── review-error-handling.md      # Error paths and silent-fallback shapes
│   ├── review-readability.md         # Naming and clarity
│   ├── review-solid-principles.md    # Coupling and extensibility
│   ├── review-test-quality.md        # Test assertions, fixtures, composition
│   ├── review-deep.md                # End-to-end walkthrough
│   └── review-ticket-alignment.md    # Ticket scope alignment
└── resources/                        # Templates and guides
    ├── audit-*-template.md           # Per-agent audit output templates
    ├── pr-review-summary-template.md
    ├── pr-comments-draft-template.md
    ├── linear-ticket-pattern.md
    └── posting-guide.md
```

**`SKILL.md`** is the entry point for all platforms. It contains
the orchestration logic, tone contract, tier definitions, finding
ID scheme, and pointers to the agent files.

**`agents/review-pr.md`** is the OpenCode orchestrator — it
contains the same orchestration logic with OpenCode-specific
frontmatter (`mode: primary`, `permission`, `tools`). OpenCode
loads it via the `@pr-reviewer` mention.

The sub-agent files are read as reference documents by the
orchestrator during the review run.

---

## Customization

### Adjusting the tone

The tone contract lives in two places:
- `SKILL.md` under **Tone Contract** (used by Claude)
- `agents/review-pr.md` under **Tone & Language Guide** (used by
  OpenCode)

Edit both to change how findings are framed across the board.

### Adjusting tier thresholds

The tier definitions and decide values are in `SKILL.md` and
mirrored in each sub-agent file. Raise or lower the bar for
Blocking vs. Follow-up by editing the criteria table in the
relevant file.

### Adding a sub-agent

1. Create `agents/review-<name>.md` following the structure of any
   existing sub-agent (frontmatter, role, tone guide, tier
   definitions, checklist, unable-to-verify protocol, output
   template).
2. Add a row to the dispatch table in `SKILL.md` and
   `agents/review-pr.md`.
3. Add a row to the Categorized Findings section of the summary
   template.
4. Add a new `resources/audit-<name>-template.md` if the agent
   produces a new audit file.

---

## License

MIT
