---
name: Worklog
description: Every project phase must maintain a worklog with evidence-chained references, findings, and decisions
---

# Worklog

## Applicability

- Applies to: All agents

## Rule Content

### Every Phase Must Have a Worklog

Every project phase must maintain a worklog directory under `.worklog/{yyyymm}/{project-name}/phase-{n}-{label}/`. Create this directory before executing any phase work.

### Required Files Per Phase

Each phase directory must contain exactly three files:

#### references.md
List every information source consulted: web URLs with retrieval date, internal file paths, user statements that informed decisions. Each entry must state what the source contains and how it was used.

#### findings.md
Record key discoveries derived from references: established facts, identified patterns, constraints, comparative analysis results. Every finding must cite at least one entry from `references.md`.

#### decisions.md
Record every decision with: the decision statement, rationale, alternatives rejected and why, supporting evidence tracing to `findings.md`, and downstream impact. A decision with no evidence trace is invalid.

### Evidence Chain

The three files form a mandatory chain: **references → findings → decisions**. Every decision must trace back through findings to at least one reference. When no external reference exists, state explicitly in `references.md`: "No established reference found for {topic}." The `decisions.md` entry must then document first-principles reasoning.

### Write Timing

Write to the worklog during execution, not after. Do not hold findings until phase end. At phase completion, verify all three files are present before reporting DONE.

## Violation Determination

- Phase completes with no corresponding worklog directory → Violation
- Phase worklog missing any of references.md, findings.md, or decisions.md → Violation
- `decisions.md` contains a decision with no traceable evidence in findings or references → Violation
- `findings.md` contains a finding with no source in references → Violation
- Agent reports DONE before verifying worklog completeness → Violation

## Exceptions

- Phases that only collect user input without making design choices may have an empty `decisions.md` with note: "No decisions made — input collection only."
