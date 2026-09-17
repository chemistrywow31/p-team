---
name: File Ownership
description: Each agent holds exclusive write access to its assigned deliverable files; no agent may write to another agent's files
---

# File Ownership

## Applicability

- Applies to: All agents

## Rule Content

### Exclusive Write Access

Each agent may write only to files explicitly listed in its ownership below. Writing to any other agent's file is prohibited, regardless of content correctness or intent to help.

### Ownership Table

Deliverable paths are task-scoped: `{task-name}` is the kebab-case name of the current project, matching the `.worklog/{yyyymm}/{task-name}/` name. This prevents one project overwriting a prior project's deliverables.

| Agent | Owned Files |
|-------|-------------|
| Planning Director | `.worklog/` (all subdirectories), project config files |
| Product Strategist | `deliverables/{task-name}/product-definition.md`, `deliverables/{task-name}/future-roadmap.md` |
| Market Analyst | `deliverables/{task-name}/market-analysis.md` |
| UX Strategist | `deliverables/{task-name}/ux-analysis.md` |
| Technical Architect | `deliverables/{task-name}/technical-feasibility.md` |
| Financial Analyst | `deliverables/{task-name}/financial-model.md` |
| Operations Planner | `deliverables/{task-name}/operations-plan.md` |
| Marketing Strategist | `deliverables/{task-name}/go-to-market.md` |
| Risk Analyst | `deliverables/{task-name}/risk-assessment.md` |
| Report Synthesizer | `deliverables/{task-name}/reports/*.md`, `deliverables/{task-name}/project-specification.md` |
| Report Reviewer | `deliverables/{task-name}/review/quality-review.md` |
| Process Reviewer | `deliverables/{task-name}/review/process-retrospective.md` |

Existing flat deliverable files (`deliverables/{file}.md`) generated before this convention are grandfathered — leave them in place; do not migrate them. The task-scoped pattern applies to all new projects going forward.

### Read Access

All agents may read any file. Read access is unrestricted.

### Conflict Resolution

If an agent discovers an error in another agent's file, it must notify the Planning Director via a REQUEST message. The owning agent makes all corrections to its own file.

## Violation Determination

- Agent writes to a file not listed in its ownership row → Violation
- Agent directly edits another agent's deliverable file (even to fix an error) → Violation
- Agent creates a new deliverable file outside the path pattern assigned to it → Violation

## Exceptions

This rule has no exceptions.
