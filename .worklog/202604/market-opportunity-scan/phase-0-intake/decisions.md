# Phase 0 Intake — Decisions

## D1. Task Classified as Opportunity Scanning (Custom Pipeline)
**Decision**: Custom 5-phase pipeline, not standard single-product pipeline.
**Rationale**: User framing + downstream consumer + multi-candidate output.
**Alternatives rejected**: Force-fit standard pipeline (would produce fictional outputs);
running only 3 specialists (would lose Technical Architect signal).
**Evidence**: findings.md F1.

## D2. Scanning Parameters Locked
| Parameter | Value |
|-----------|-------|
| Task type | Opportunity Scanning |
| Product type | Software / Service hybrid |
| Market stage | Growth |
| Entry scenario | New idea |
| Scope | AI/LLM app layer (global), three buckets |
| Scale | S2 (3-10 people, 12-24mo to PMF) |
| Time | T2 (12-24mo window) |
| OSS main | O4 Pure OSS |
| OSS sub | OS-A' + OS-C |
| Novelty Screen | N-1/2/3 + avoid N-4 |
| Count | 11 (Top 3 + 7 + 1 Wild Card) |
| Mode | M2 Semi-automatic |
| Language | Traditional Chinese |
**Evidence**: findings.md F2, F4.

## D3. OS-A Redefined to OS-A'
**Decision**: Local product architecture + cloud LLM permitted.
**Rationale**: User explicit clarification in Q4 response.
**Downstream**: Each candidate tagged with "Open Model Optionality" (informational only).
**Evidence**: findings.md F2.

## D4. Scope v2 Expansion (Beyond Dev Tools)
**Decision**: Scan three buckets (dev tools / end-user apps / cross-domain).
**Rationale**: User late clarification.
**Evidence**: findings.md F3.

## D5. Scoring Dimensions Reframed
**Decision**: Five dimensions — Novelty, Community Attention, Learning Value,
Maintainability, Implementation Accessibility.
**Rationale**: User motivations don't map to business-viability scoring.
**Evidence**: findings.md F4.

## D6. M2 Mode = 3 Hard Gates
**Decision**: Gate A (post-landscape), Gate B (post-filtering), Gate C (pre-finalization).
**Evidence**: findings.md F5.

## D7. Adapted Intermediate Gate Threshold
**Decision**: Replace "2.5/5 market validation" with "long-list must contain ≥15 candidates
meeting basic criteria." Below threshold → HOLD and consult user.
**Evidence**: findings.md F6.

## D8. Wild Card Slot Definition
**Decision**: 1 Wild Card with Novelty ≥ 4.5, explicit high-risk/high-reward flag.
**Rationale**: Prevents self-censorship toward stable candidates.

## D9. Web Search Mandate per Candidate
**Decision**: Every candidate needs 2-3 web source citations per demand signal.
**Evidence**: `.claude/rules/web-search-mandate.md` + team CLAUDE.md.
