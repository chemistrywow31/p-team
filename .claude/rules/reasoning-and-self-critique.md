---
name: Reasoning and Self-Critique
description: Every agent must run a Reasoning gate before its workflow and a Self-Critique gate after, before any output crosses an agent boundary
---

# Reasoning and Self-Critique

## Applicability

- Applies to: All agents. Every agent .md must contain a `## Reasoning` section and a `## Self-Critique` section. The Planning Director must additionally contain a `## Pre-Dispatch Reasoning` section.

## Rule Content

### Two Structural Gates Around Every Workflow

Every agent must enforce two structural gates:

1. **`## Reasoning` gate** — runs before `## Workflow`. Forces the agent to think before acting.
2. **`## Self-Critique` gate** — runs after `## Workflow` produces a draft, before submission. Forces the agent to challenge its own output.

Both gates are structural sections in the agent .md, not instructional sentences. Section order is fixed: `## Reasoning` before `## Workflow`, `## Self-Critique` after. Do not place skills or rules between them.

### Canonical Block Text

Copy the block text verbatim from `.claude/templates/reasoning-self-critique-blocks.md`:

- `## Reasoning` block has four labeled slots: `### Knowns`, `### Unknowns`, `### Plan`, `### Risks`. Fill all four before the workflow starts; write them to the worklog or the task return.
- `## Self-Critique` block has five labeled checks: `### Evidence Check`, `### Position Check`, `### Counterexample Check`, `### Completeness Check`, `### Failure Mode Check`. Run all five against the draft before submission. If any check fails, revise and re-run all five; do not submit unrevised output.

### Planning Director Runs a Pre-Dispatch Variant

The Planning Director must additionally run a `## Pre-Dispatch Reasoning` gate before each Task dispatch, with four slots: `### What This Dispatch Must Achieve`, `### Why This Agent`, `### Inputs the Agent Needs`, `### Predicted Failure Modes`. Canonical text lives in the templates file above.

### When the Gates Apply

Both gates apply to every output that crosses an agent boundary: deliverables written to `deliverables/`, decisions written to `decisions.md`, and reports returned to the Planning Director. The gates do not apply to internal scratch work that never leaves the agent.

### Self-Critique Cannot Be Outsourced

The agent that produces the output must run its own Self-Critique. The Risk Analyst, Report Reviewer, Process Reviewer, and any EC-3 fresh-context verifier are additional layers, not replacements. An agent that submits without Self-Critique — expecting a downstream reviewer to catch errors — is in violation regardless of whether the review later catches the issue.

### Failure Recovery

If Self-Critique exposes a gap that revision cannot close after 3 attempts, escalate rather than submit known-flawed output: return `STATUS: NEEDS_CONTEXT` (naming the missing information) when the gap is informational, or `STATUS: BLOCKED` otherwise. These are two of the four `execution-contract.md` EC-1.1 statuses. State the specific gap and what would unblock it.

## Violation Determination

- Agent .md missing `## Reasoning` or `## Self-Critique` section → Violation
- `## Reasoning` placed after `## Workflow`, or `## Self-Critique` placed before `## Workflow` → Violation
- `## Reasoning` block missing any of the four slots (Knowns / Unknowns / Plan / Risks) → Violation
- `## Self-Critique` block missing any of the five checks (Evidence / Position / Counterexample / Completeness / Failure Mode) → Violation
- Planning Director missing `## Pre-Dispatch Reasoning` section → Violation
- Agent submits output with no Knowns/Unknowns/Plan/Risks record in the worklog or task return → Violation

## Exceptions

- During interactive intake, an agent that asks the user a single clarification question may complete that question without running the full Self-Critique. Both gates must run before producing any deliverable, decision, or report.

Tradeoff: both gates add structured reasoning time per dispatch; skipping them produces faster drafts whose downstream failure costs (re-dispatch, rework, retrospective findings) exceed the gate cost.
