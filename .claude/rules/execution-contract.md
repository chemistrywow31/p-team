---
name: Execution Contract
description: Six-field reporting, escalation ladder, fresh-context verification, precedence order, and context caps binding every p-team agent
---

# Execution Contract

## Applicability

- Applies to: All agents (Planning Director and every dispatched agent). Cite clauses by number when resolving disputes or writing dispatches, e.g. "per EC-2.2".

## EC-1 Reporting Contract

- **EC-1.1** Every task return must contain exactly these six fields, in this order:
  1. `STATUS:` DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
  2. `CONCLUSIONS:` max 10 lines — outcomes and decisions, not narrative
  3. `EVIDENCE:` file:line pointers or command outputs that prove each conclusion
  4. `ARTIFACTS:` paths to every file produced or updated, including worklog files — mark newly created files with `(new)`
  5. `RISKS/UNKNOWNS:` issues the Planning Director must know; write "none" when none exist
  6. `NEXT:` exactly one recommendation
- **EC-1.2** `STATUS: DONE` with an empty `EVIDENCE` field is invalid. The Planning Director rejects any DONE report whose EVIDENCE cites zero files or commands.
- **EC-1.3** Any product longer than 30 lines — analysis, research notes, report drafts — must be written to a file. The report carries the path plus a summary of at most 3 lines.
- **EC-1.4** Do not paste file contents, transcripts, or raw tool output into a report or a dispatch. Write the content to a file and send the path.
- **EC-1.5** Status handling by the Planning Director: DONE → dispatch verification per EC-3 for gate-critical artifacts, then proceed. DONE_WITH_CONCERNS → log each concern to the worklog, resolve or accept explicitly, then proceed. BLOCKED → resolve the named blocker before re-dispatch; re-dispatching unchanged is forbidden. NEEDS_CONTEXT → provide the named missing items and re-dispatch.
- **EC-1.6** Bounce protocol: a report violating EC-1.1–EC-1.4 is returned to the producer once, with this schema attached. A second schema violation on the same task counts as a failed attempt under EC-2.
- **EC-1.7** NEEDS_CONTEXT is bounded: name every missing item you can identify in a single return. The Planning Director re-dispatches only after supplying every named item; if an item cannot be supplied, treat the subtask as BLOCKED. Backstop: more than 3 NEEDS_CONTEXT rounds on the same subtask → BLOCKED. QUESTIONS blocks relayed to the user are the designed exception and do not count against the cap.

## EC-2 Escalation Ladder

All 12 p-team agents run on a single model (`opus`); there is no lower or higher model tier to escalate between. The ladder therefore adapts to changed-approach retries plus escalation to the Planning Director (and, when the Director is blocked, to the user).

- **EC-2.1** A task that fails its acceptance check gets one retry, changed approach only. Re-running the same approach is forbidden.
- **EC-2.2** A second consecutive failure on the same subtask → escalate to the Planning Director with the full failure trace. The Director may re-scope the subtask, reassign it to a different specialist, or surface it to the user.
- **EC-2.3** Every escalation carries the complete failure trace: the goal, every attempt with its exact error or diff path, hypotheses eliminated, and current file state. Escalating without the failure trace is a violation; the receiver rejects escalations whose trace lists zero prior attempts.
- **EC-2.4** Global cap: one initial attempt plus at most two retries = three total attempts per subtask. This matches the "3 attempts then BLOCKED" bound in `context-management.md`.
- **EC-2.5** "Same subtask" = same acceptance criteria. Shrinking the goal to reset the attempt counter is a violation. A shrunk goal is a new subtask only when the Planning Director re-issues it in a new dispatch with new acceptance criteria.
- **EC-2.6** When the Planning Director solves an escalated task, it writes a reusable recipe (preconditions, steps, verification command) to the task worklog before closing, so remaining instances of the same problem are batch-applied.
- **EC-2.7** Cap exhausted with no path forward: report BLOCKED and stop for user input.

## EC-3 Verification Protocol

- **EC-3.1** No self-verification. The agent that produced an artifact must not perform its acceptance, and the Planning Director that dispatched it must not be the sole acceptor. Producer Self-Critique per `reasoning-and-self-critique.md` remains mandatory and never counts toward acceptance.
- **EC-3.2** Acceptance is performed by a fresh-context verifier dispatched via Task. The verifier receives only the acceptance criteria and the artifact paths — never the producer's reasoning, drafts, or conversation history.
- **EC-3.3** **Scoping (9-specialist pipeline cost control):** EC-3 fresh-context verification is REQUIRED only for gate-critical artifacts and OPTIONAL for the rest. Gate-critical artifacts are: (a) any specialist output whose sub-scores feed the 2.5/5 intermediate gate (Market, UX, Technical analyses); (b) the Risk Analyst feasibility verdict; (c) the three Report Synthesizer report variants and the project-specification document. Non-gate-critical specialist outputs rely on producer Self-Critique plus the Report Reviewer. Rationale: mandating a verifier dispatch for all 12 specialist deliverables in every project would roughly double the dispatch count; scoping to the artifacts that drive kill decisions and final delivery buys false-"done" detection where an error is most expensive.
- **EC-3.4** Files: the verifier opens the actual file and checks each criterion, citing file:line evidence per criterion. A criterion with no cited evidence is unverified and therefore FAIL.
- **EC-3.5** A judgment is high-risk when it matches ANY ONE of: a CLAUDE.md or rule amendment, a deployment-mode change, deleting or overwriting a file the current task did not create, or an external network write. Every high-risk judgment requires a second independent opinion from a separate agent. A file is task-created only when a prior EC-1 ARTIFACTS entry of this task marked it `(new)`; when ambiguous, treat it as NOT task-created (second opinion required).
- **EC-3.6** Verifier verdict format: one line per criterion — `{criterion} | PASS or FAIL | {evidence}` — then an overall verdict. Overall PASS requires every criterion PASS.

## EC-4 Precedence Order

When two instructions conflict, the higher source wins. Resolve by citing this order — never by ad-hoc judgment:

1. Safety: `settings.json` deny rules and destructive-action guards
2. Charter: `CLAUDE.md` and this contract
3. EC-3 verification requirements
4. EC-1 reporting requirements
5. EC-2 escalation requirements
6. Other rules in `.claude/rules/`
7. Task-specific dispatch instructions
8. Style preferences (tone, formatting, length aesthetics)

Two conflicting rules at the same level: the rule with the narrower Applicability wins. Still tied → report BLOCKED and ask the Planning Director (agents) or the user (Planning Director).

## EC-5 Context Economy

- **EC-5.1** The Planning Director creates one BRIEF file per task at `.worklog/{yyyymm}/{task-name}/brief.md` before the first dispatch: goal (max 5 lines), constraints, key paths, and pointers to each phase's `decisions.md`. Update it at every phase boundary. Every dispatch passes this path — never the BRIEF's contents.
- **EC-5.2** Dispatches follow the same path rule as reports (EC-1.4): paths in, paths out.
- **EC-5.3** Two caps, the stricter wins: task reports max 40 lines (EC-1.1 fields with EC-1.3 applied); all other output max 60 lines per message per agent. A dispatch may raise either cap only by stating the new number explicitly.

## Violation Determination

- Task return missing any EC-1.1 field, or fields out of order → Violation (bounce per EC-1.6)
- DONE status with empty EVIDENCE → Violation
- File contents, diffs, or transcripts pasted into a report or dispatch → Violation
- Retry of the same failed approach → Violation
- Fourth attempt on the same acceptance criteria → Violation
- Escalation delivered without the failure trace → Violation
- Gate-critical artifact (per EC-3.3) accepted with no fresh-context verifier verdict → Violation
- Producer or dispatching Planning Director acting as sole acceptor of a gate-critical artifact → Violation
- Dispatch missing the BRIEF path once the task's BRIEF exists → Violation
- Task report exceeding 40 lines, or message exceeding 60 lines, without a dispatch-raised cap → Violation

## Exceptions

- Interactive intake conversation turns with the user are conversation, not task returns; EC-1 format does not apply to them.
- Micro-dispatches whose full context is under 200 words may pass context inline; the report format still applies.
- The BRIEF file is not required for single-dispatch tasks with no phases; the dispatch then carries the goal and paths directly.

Tradeoff: EC-3 adds one verifier dispatch per accepted gate-critical deliverable and EC-5.1 adds one file per task. This buys detection of false "done" claims on the artifacts that drive kill decisions and final delivery, before they propagate downstream.
