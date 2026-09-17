---
name: Report Quality Standard
description: Report Synthesizer enforces narrative coherence and audience separation; Reviewer verifies cross-references before PASS
---

# Report Quality Standard

## Applicability

- Applies to: Report Synthesizer, Report Reviewer

## Rule Content

### Narrative Coherence

No contradiction may exist between report sections. A contradiction is a blocking defect. Examples of blocking defects:
- Market Analysis states TAM = $5B; Financial Model uses TAM = $8B
- Technical Feasibility rates effort as 18 months; Execution report timeline shows 9 months
- Risk Assessment verdict is CONDITIONAL GO; Decision-maker report states GO without conditions

Report Synthesizer must resolve all contradictions before finalizing any report variant. Report Reviewer must re-check narrative coherence independently.

### Audience Separation

Each report variant must contain only information relevant to its audience:
- **Decision-maker (1-3 pages)**: verdict, key metrics, risk summary, one-paragraph market narrative. No technical architecture. No investor pitch language.
- **Investor (10-20 pages)**: market narrative, financials, competitive moat, growth potential, risk matrix. No granular implementation task breakdown.
- **Execution (20-50 pages)**: technical specification, task breakdown, timeline, resource plan. No investor pitch framing.

Content from one variant must not be copied into another without adaptation.

### Cross-Reference Completeness

Every claim in any report variant must trace to a specific section in a specialist output. Report Synthesizer must maintain a cross-reference index. Report Reviewer must verify the index covers all claims.

### Bilingual Consistency

When bilingual versions are produced, verify content equivalence — not literal translation. Equivalent meaning, culturally adapted phrasing. A bilingual report with literal translation that loses meaning is a blocking defect.

### Executive Summary Readability

The decision-maker report executive summary must be 600-800 words maximum.

## Violation Determination

- Contradiction found between two report sections → Violation (blocking defect, REVISION required)
- Audience-inappropriate content appears in a report variant → Violation
- Report claim has no traceable specialist source in the cross-reference index → Violation
- Executive summary exceeds 800 words → Violation
- Report Reviewer issues PASS without independently verifying narrative coherence → Violation

## Exceptions

This rule has no exceptions.
