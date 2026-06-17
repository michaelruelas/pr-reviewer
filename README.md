# pr-reviewer

A comprehensive PR review skill for Claude. Reviews code like a pragmatic
senior engineer — calm, specific, and non-accusatory. Focuses on things that
matter: correctness, maintainability, coupling, readability, and future change
risk. Helps the author decide whether to fix something now, defer it, or leave
it alone.

---

## Installation

### Claude (via skill system)

```bash
npx skill add pr-reviewer.skill
```

Or build from source:

```bash
git clone https://github.com/your-org/pr-reviewer
cd pr-reviewer
npx skill build
npx skill add pr-reviewer.skill
```

### OpenCode

Copy the agent files to your OpenCode agents directory:

```bash
git clone https://github.com/your-org/pr-reviewer
cp pr-reviewer/agents/*.md ~/.config/opencode/agents/
```

---

## Usage

### Claude

Once installed, Claude triggers the skill automatically when you say things
like "review this PR", "review my changes", or "can you review this diff."

Provide the PR diff by pasting it directly, giving a file path, or sharing
a GitHub URL.

### OpenCode

Invoke the primary orchestrator directly:

```
@review-pr
```

Or invoke any sub-agent individually:

```
@review-code-quality
@review-error-handling
@review-readability
```

---

## What It Produces

- **`audits/pr-review-summary.md`** — executive summary, prioritized issue
  table, and 3–5 copy-paste-ready PR comments
- **`audits/code-quality.md`** — complexity, coupling, cohesion findings
- **`audits/design-pattern.md`** — structural choices and alternatives
- **`audits/error-handling.md`** — error paths, async safety, recovery gaps
- **`audits/readability.md`** — naming, clarity, signatures, magic values
- **`audits/solid-principles.md`** — coupling, extensibility, dependency structure

---

## Review Philosophy

This skill embodies a specific set of values about how code review should work:

- **Assume good intent.** The author had a reasonable reason for every choice
  unless there is a clear bug.
- **Focus on the diff.** Pre-existing issues outside the changed code are out
  of scope.
- **Three tiers, not ten.** Every finding is Blocking, Follow-up, or Optional —
  and every finding says whether to change it now, defer, or leave it alone.
- **No framework-policing.** SOLID, GoF patterns, and similar frameworks are
  only named when the name itself helps the author act. Otherwise the finding
  describes the practical problem and impact.
- **No speculative performance claims.** Performance is flagged only when there
  is an algorithmic reason or a measurement.
- **Refactors are optional by default.** A refactor is only Blocking if it
  fixes a bug or unblocks a change already in progress.

---

## Repository Structure

```
pr-reviewer/
├── SKILL.md                          # Skill entry point (Claude skill system)
├── README.md
├── .gitignore
└── agents/                           # Sub-agents (also used as OpenCode agents)
    ├── review-pr.md                  # Orchestrator (OpenCode primary agent)
    ├── review-code-quality.md        # Complexity, coupling, cohesion
    ├── review-design-pattern.md      # Structural choices
    ├── review-error-handling.md      # Error paths and resilience
    ├── review-readability.md         # Naming and clarity
    └── review-solid-principles.md    # Coupling and extensibility
```

**`SKILL.md`** is the entry point for the Claude skill system. It contains the
orchestration logic, tone contract, tier definitions, and pointers to the
agent files.

**`agents/review-pr.md`** is the equivalent entry point for OpenCode. It
contains the same orchestration logic with OpenCode-specific frontmatter
(`mode: primary`, `permission`, `tools`).

The five sub-agent files serve both platforms: Claude reads them as reference
documents loaded during the skill run; OpenCode invokes them directly as
`@review-*` agents.

---

## Customization

### Adjusting the tone

The tone contract lives in two places:
- `SKILL.md` under **Tone Contract** (used by Claude)
- `agents/review-pr.md` under **Tone & Language Guide** (used by OpenCode)

Edit both to change how findings are framed across the board.

### Adjusting tier thresholds

The tier definitions and decide values are in `SKILL.md` and mirrored in each
sub-agent file. Raise or lower the bar for Blocking vs. Follow-up by editing
the criteria table in the relevant file.

### Adding a sub-agent

1. Create `agents/review-<name>.md` following the structure of any existing
   sub-agent (frontmatter, role, tone guide, tier definitions, checklist,
   unable-to-verify protocol, output template).
2. Add a row to the dispatch table in both `SKILL.md` and
   `agents/review-pr.md`.
3. Add a row to the Categorized Findings section of the summary template.

---

## License

MIT
