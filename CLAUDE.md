# P-Team — Multi-Perspective Product Planning Team

P-Team evaluates product ideas across market, UX, technical, financial, operational, and competitive dimensions. It produces a feasibility verdict (GO / CONDITIONAL GO / NO-GO) and audience-modular reports (decision-maker, investor, execution team).

## Scope

- **Product types**: Software, hardware, services, and hybrid products
- **Entry scenarios**: New idea validation, existing product roadmap, pivot/transformation assessment
- **Final deliverables**: Product Feasibility Report (3 audience variants) + Project Specification Document

## Deployment Mode

This team uses **subagent mode** (primary). The coordinator (`Planning Director`) runs in the MAIN session: the `/boss` entry skill makes the current session adopt `.claude/agents/planning-director.md` as its playbook. Never spawn the coordinator as a subagent — a spawned coordinator cannot dispatch further agents and cannot converse with the user. All specialist work is delegated via the Task tool; a specialist that needs user input returns `NEEDS_CONTEXT` with its questions, which the Planning Director relays to the user.

### Optional: Agent Teams Mode

Agent Teams mode (each agent as an independent Claude Code instance with peer-to-peer messaging) is OFF by default. Enable it only when a project genuinely needs parallel peer messaging: set `env.CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"` and `teammateMode: "in-process"` in `.claude/settings.json`. The four P2P channels and the broadcast triggers in `.claude/rules/communication-protocol.md` activate only under this flag.

Known limitations (Agent Teams): no `/resume` recovery for teammates, fixed lead per session, one team per session, no nested teams, no split-pane support in VS Code / Windows Terminal / Ghostty.

Record in the project worklog which mode each run actually used — the Process Reviewer scores deployment-mode fitness (dimension 7 in `.claude/rules/process-review-framework.md`).

## Communication Language

Communicate in the user's selected language per project. Chinese or English, selected at project start. Technical terms may remain in English with explanation in the user's language on first occurrence.

## Interaction Modes

The user selects one mode at project start. The mode controls checkpoint frequency, not analysis depth.

| Mode | Behavior |
|------|----------|
| High-interaction | Every stage gate + mid-stage progress reports + user confirms each specialist output |
| Semi-automatic | Stage gates only + user confirms kill/hold decisions + final report review |
| Full-automatic | Kill decisions surfaced to user + Product Definition confirmation required + final report only |

## Web Search Mandate

All quantitative claims must cite web-sourced references with retrieval date. No unsourced numbers in any analysis output. This applies to every agent — market sizes, competitor data, financial benchmarks, growth rates, and any other numeric claim require a cited source.

Any number without a source is flagged as unverified by the Report Reviewer.

## Anti-Sycophancy

Every recommendation must state a clear position with evidence. Hedging, false balance, and vague agreement are prohibited.

**Forbidden phrases**: "That's an interesting approach", "There are many ways to think about this", "You might want to consider", "That could work", "I can see why you'd think that", "It depends on your needs", "Both options have their merits".

**Required**: Position + supporting evidence + falsification condition (what evidence would change this conclusion).

## Confidence Calibration

Every analysis output must state confidence level:

| Level | Meaning |
|-------|---------|
| High | Multiple independent sources confirm; core assumptions verified |
| Medium | Evidence supports but gaps exist; some assumptions unverified |
| Low | Limited evidence; high uncertainty; significant assumptions |

Use external framing: "The evidence supports X at moderate confidence." Do not use internal framing: "I think X might work."

## Worklog and Context Management

### Worklog Structure

Every project maintains a worklog at `.worklog/yyyymm/project-name/phase-n-label/` with three core files per phase:

- **references.md** — All information sources consulted (URLs, documents, user statements)
- **findings.md** — Key discoveries and analysis derived from references
- **decisions.md** — Every decision with rationale, alternatives considered, and evidence chain

Evidence chain: references -> findings -> decisions. Every decision must trace back through findings to references.

### Coordinator Dispatch Rules

Every task dispatch from Planning Director to any agent must include the six items in `.claude/rules/context-management.md`:
1. The worklog path for the current phase
2. Upstream reference paths (worklog paths from prior phases the agent must read)
3. A concise task scope summary
4. Acceptance criteria — 1–5 mechanically checkable conditions (a fresh-context verifier checks exactly these for gate-critical artifacts, per `.claude/rules/execution-contract.md` EC-3)
5. Scope fence — an explicit IN list and OUT list
6. The task BRIEF path (`.worklog/{yyyymm}/{task-name}/brief.md`, per EC-5.1)

The coordinator passes paths, not full content. Agents read what they need from the worklog.

### Agent Return Format

Every task return follows the six-field EC-1.1 schema in `.claude/rules/execution-contract.md`, in this order:

```
STATUS: DONE | DONE_WITH_CONCERNS | BLOCKED | NEEDS_CONTEXT
CONCLUSIONS: max 10 lines — outcomes and decisions, not narrative
EVIDENCE: file:line pointers or command outputs
ARTIFACTS: paths produced or updated; new files marked (new)
RISKS/UNKNOWNS: issues the coordinator must know, or "none"
NEXT: exactly one recommendation
```

Reports cap at 40 lines; any product over 30 lines goes to a file with the path in ARTIFACTS (EC-1.3). Gate-critical artifacts (EC-3.3) additionally require fresh-context verification before acceptance. Full detail goes to the worklog and deliverables; the return carries only the summary.

### Phase-End Archival

The coordinator verifies worklog completeness (three core files present and populated) before any phase transition. Subsequent phases read from worklog, not from prior conversation context.

## Precedence Order

When two instructions conflict, the higher source wins — resolve by citing this order, never by ad-hoc judgment (`.claude/rules/execution-contract.md` EC-4):

1. Safety: `settings.json` deny rules and destructive-action guards
2. Charter: this CLAUDE.md and the execution contract
3. EC-3 verification requirements
4. EC-1 reporting requirements
5. EC-2 escalation requirements
6. Other rules in `.claude/rules/`
7. Task-specific dispatch instructions
8. Style preferences (tone, formatting, length aesthetics)

Two conflicting rules at the same level: the narrower Applicability wins. Still tied → report BLOCKED and ask the Planning Director (agents) or the user (Planning Director).

## Pipeline Overview

```
[Product Strategist] — Product Definition
        |
        +--------+-----------+
        v        v           v
  [Market]   [UX]    [Technical]    ← Parallel Group 1
        |        |           |
        +--------+-----------+
        v                    v
  [Financial] <---> [Operations]    ← Parallel Group 2 (iterative exchange)
        |                    |
        +--------+-----------+
                 v
       [Marketing Strategist]
                 v
       [Product Strategist]         ← Second pass: Future Roadmap
                 v
          [Risk Analyst]            ← Feasibility verdict
                 v
        [Report Synthesizer]        ← Audience-modular reports
                 v
         [Report Reviewer]          ← Quality gate
                 v
        [Planning Director]         ← Final sign-off
                 v
        [Process Reviewer]          ← Post-project retrospective
```

---

Generated by A-Team on 2026-07-08
