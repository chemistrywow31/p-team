---
name: Context Management
description: Coordinator must include worklog paths in every task dispatch; agents must return structured summaries
---

# Context Management

## Applicability

- Applies to: All agents (coordinator has additional obligations)

## Rule Content

### Coordinator Task Dispatch Requirements

Every Task dispatch must include these six items:
1. **Current worklog path**: The directory where the receiving agent writes outputs
2. **Upstream reference paths**: Paths to upstream phase worklogs the agent must read for context
3. **Task scope summary**: A one-paragraph description of what this specific task must accomplish
4. **Acceptance criteria**: 1–5 mechanically checkable conditions the deliverable must meet — a fresh-context verifier checks exactly these per `execution-contract.md` EC-3
5. **Scope fence**: an explicit IN list and OUT list — the files and directories this agent must and must not touch
6. **BRIEF path**: the task's `.worklog/{yyyymm}/{task-name}/brief.md` per `execution-contract.md` EC-5.1

The coordinator must not pass full upstream content inline. Pass paths; let the agent read what it needs.

### Agent Return Format

Every agent return must use the six-field report schema defined in `execution-contract.md` EC-1.1, in this order:

```
STATUS: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
CONCLUSIONS: (max 10 lines — outcomes and decisions, not narrative)
EVIDENCE: (file:line pointers or command outputs proving each conclusion)
ARTIFACTS: (paths to every file produced or updated, including worklog files; mark new files with (new))
RISKS/UNKNOWNS: (issues the coordinator must know; write "none" when none exist)
NEXT: (exactly one recommendation)
```

The whole return is capped at 40 lines. Any product longer than 30 lines goes to a file, with the path in ARTIFACTS (EC-1.3). Agents must not return full file contents, complete research dumps, or unstructured narratives.

### Completion Status Protocol

- **DONE**: All steps completed. Provide evidence.
- **DONE_WITH_CONCERNS**: Completed, but list each concern with severity and recommended action.
- **BLOCKED**: State what was attempted (up to 3 attempts), what failed, and what is needed to unblock. Do not retry the same approach more than 3 times.
- **NEEDS_CONTEXT**: List each missing item and where it might be found.

### Phase-End Archival

Before any phase transition, the coordinator must verify the phase worklog is complete (all three core files present). Do not proceed to the next phase without this verification.

## Violation Determination

- Coordinator dispatches a Task missing the worklog path, acceptance criteria, scope fence, or BRIEF path (once the task's BRIEF exists) → Violation
- Coordinator passes full upstream content inline instead of worklog paths → Violation
- Agent return omits any of the six EC-1.1 fields, or places them out of order → Violation
- Agent returns unstructured output or exceeds the 40-line report cap without a dispatch-raised cap → Violation
- Agent retries the same failed approach more than 3 times without escalating BLOCKED → Violation
- Phase transition occurs without coordinator verifying worklog completeness → Violation

## Exceptions

- Ad-hoc information requests under 200 words may include inline context when too small to justify a worklog write.
