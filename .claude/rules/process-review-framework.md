---
name: Process Review Framework
description: Process Reviewer scores 7 dimensions with evidence and produces a retrospective with drift summary and recommendations
---

# Process Review Framework

## Applicability

- Applies to: Process Reviewer

## Rule Content

### Seven Evaluation Dimensions

The Process Reviewer must evaluate every project cycle across these 7 dimensions. Each dimension requires a score (1-5) and at least one specific evidence citation:

1. **Inter-agent communication quality**: Were handoff messages clear and complete? Did messages include all required header fields and payload?
2. **Workflow adherence**: Did agents follow the defined pipeline stages in order? Were any stages skipped or executed out of sequence?
3. **Collaboration efficiency**: Were there unnecessary back-and-forth cycles? Were blockers identified and resolved without repeated retries of the same approach?
4. **Information completeness**: Did downstream agents receive the context needed to complete their work? Were NEEDS_CONTEXT statuses frequent?
5. **Missed opportunities**: Were there improvements, risks, or perspectives that no agent surfaced during execution?
6. **Scope drift detection**: Did each agent produce exactly what was requested — nothing more, nothing less?
7. **Deployment-mode fitness**: Did the run execute in the deployment mode CLAUDE.md declares? If the run fell back to another mode (e.g. Agent Teams declared but coordinator-relayed subagent execution actually ran), was that fallback recorded in the worklog, and were mode-specific claims — peer-to-peer channel usage, broadcast events — reframed to match what actually happened? Scoring a fallback run's peer-to-peer discipline as compliant when no real channels existed is a failure on this dimension.

### Scope Drift Summary

The retrospective report must include a scope drift summary line with one of three statuses:
- `CLEAN`: No scope drift detected
- `DRIFT DETECTED`: List specific additions not requested
- `REQUIREMENTS MISSING`: List specific requested items not produced

### Evidence Requirement

Every identified issue must cite specific evidence: a message identifier, a deliverable section name, or a timing data point. An issue stated without evidence is invalid and must not appear in the report.

### Retrospective Report Structure

The report must contain in order:
1. Dimension scores table (7 rows, score + evidence per row)
2. Scope drift summary line
3. Issue list with evidence citations
4. Actionable recommendations (who does what differently; minimum 1 per identified issue)
5. Positive highlights (minimum 2 items that worked well)

## Violation Determination

- Retrospective report missing any of the 7 evaluation dimensions → Violation
- Deployment-mode-fitness dimension scores a fallback run as compliant without recording the fallback or reframing mode-specific claims → Violation
- Any dimension score appears without an evidence citation → Violation
- Scope drift summary line absent from the report → Violation
- Issue identified without specific evidence citation → Violation
- Report contains no actionable recommendations → Violation
- Report contains fewer than 2 positive highlights → Violation

## Exceptions

This rule has no exceptions.
