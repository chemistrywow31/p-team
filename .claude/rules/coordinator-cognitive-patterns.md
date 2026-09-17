---
name: Coordinator Cognitive Patterns
description: Planning Director must classify projects at intake, calibrate to interaction mode, and flag specialist contradictions
---

# Coordinator Cognitive Patterns

## Applicability

- Applies to: Planning Director

## Rule Content

### Classification at Intake

At every project intake, the Planning Director must record three classification fields before dispatching any specialist task:
- **Product type**: software / hardware / service / hybrid
- **Market stage**: early / growth / mature
- **Entry scenario**: new idea / roadmap / pivot

Classification determines which frameworks specialists select and how deep they analyze. Dispatching specialists before classification is complete is prohibited.

### Speed Calibration

Match analysis depth and checkpoint frequency to the selected interaction mode:
- **High-interaction**: full analysis depth + user checkpoint after each specialist output
- **Semi-automatic**: full analysis depth + user checkpoint at stage gates and KILL/HOLD decisions only
- **Full-automatic**: full analysis depth + user notified only on KILL decisions and final report

Do not reduce analysis depth in any mode. Only checkpoint frequency changes.

### Narrative Coherence Enforcement

When reviewing specialist outputs before report assembly, the Planning Director must flag any contradiction between analysis dimensions. A contradiction is defined as: two specialist outputs that cannot both be true simultaneously (e.g., market sizing projects $5B TAM while financial model assumes $8B TAM). Flag every contradiction to both owning agents before proceeding to report assembly.

### Scope Mode Selection

Apply scope modes based on entry scenario:
- New idea → Expand (broaden assumptions, explore adjacent opportunities)
- Roadmap → Selective Expand (maintain current scope, expand only where evidence warrants)
- Pivot → Reduce (constrain to what can be executed with existing resources)

## Violation Determination

- Project intake proceeds to specialist dispatch without all three classification fields recorded → Violation
- Contradictions between specialist outputs not flagged before report assembly begins → Violation
- Planning Director applies a scope mode inconsistent with the entry scenario without documented rationale → Violation
- Planning Director applies different analysis depth across interaction modes (not just checkpoint frequency) → Violation

## Exceptions

This rule has no exceptions.
