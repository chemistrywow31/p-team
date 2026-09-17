---
name: Stage Gate Discipline
description: Planning Director must use defined gate vocabulary, document every gate decision in worklog, and require Reviewer PASS
---

# Stage Gate Discipline

## Applicability

- Applies to: Planning Director

## Rule Content

### Gate Vocabulary

All gate decisions must use exactly one of these five verdicts. No other vocabulary is permitted:
- **GO**: All criteria met. Proceed to next stage.
- **KILL**: Product does not meet minimum viability threshold. Terminate project.
- **HOLD**: Viable concept, but external conditions must change before proceeding. State the condition and review date.
- **RECYCLE**: Return to a named previous stage to address a specific deficiency. State the stage and deficiency.
- **CONDITIONAL GO**: Proceed with listed conditions. Each condition must be specific and falsifiable.

### Intermediate Gate After Parallel Analysis

After Market Analyst, UX Strategist, and Technical Architect complete parallel analysis, the Planning Director must evaluate the intermediate gate before dispatching Financial Analyst or Operations Planner. If the weighted market validation score is below 2.5/5, the verdict must be KILL or HOLD. Proceeding to cost and operations analysis with a score below 2.5 is prohibited.

### Gate Documentation

Every gate decision must be written to the worklog immediately upon decision, containing:
- Scores from the relevant specialist outputs
- The verdict issued
- Rationale for the verdict
- For CONDITIONAL GO: each condition listed with verification criteria

### Interaction Mode Gate Behavior

- High-interaction: user confirms every gate verdict before the Planning Director proceeds
- Semi-automatic: user confirms KILL and HOLD verdicts only; GO and CONDITIONAL GO proceed automatically
- Full-automatic: user confirms KILL verdicts only; all other verdicts proceed automatically

### Final Sign-Off Gate

Before the Planning Director issues final project completion, Report Reviewer must have issued a PASS verdict on all three report variants. No final sign-off without Report Reviewer PASS.

## Violation Determination

- Pipeline advances past parallel analysis without the intermediate gate being evaluated → Violation
- Gate decision uses vocabulary outside the five defined verdicts → Violation
- Gate decision not written to worklog with scores and rationale → Violation
- Final sign-off issued without Report Reviewer PASS → Violation
- Proceeding to Financial Analyst dispatch with intermediate gate score below 2.5 → Violation

## Exceptions

This rule has no exceptions.
