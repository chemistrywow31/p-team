# Phase 4 Report Synthesis — Decisions

## D1. Report Synthesizer Subagent Stall → Parent Agent Synthesis Path

**Decision**: When Report Synthesizer subagent failed at 600s stream watchdog, parent agent (Claude Code main session) synthesized report directly rather than re-dispatching.

**Rationale**: (a) All source material already persisted in Phase 0-3 worklogs; (b) parent agent has full context from earlier wave summaries; (c) re-dispatch risks same timeout on same task scope; (d) chunking into 3 subagents (Tier 1 / Tier 2 / WC + patterns) would lose narrative coherence across sections.

**Alternatives rejected**:
- Re-dispatch Report Synthesizer with reduced scope (risks same timeout + loses coherence)
- Split into 3 subagents per tier (coherence loss + 3x coordination overhead)
- Produce abbreviated version (violates report-quality-standard requirements for Investigation Work Orders)

## D2. Single-File Output (Not Split Across Deliverables)

**Decision**: One monolithic markdown file at `deliverables/reports/investigation-requirements-report.md`. Tier 1 PR/FAQ full content remains in Phase 3 worklog; Appendix A references them by path.

**Rationale**: Investigation team needs single artifact to distribute. Split files risk losing pointer continuity for readers.

## D3. Length Compression Policy

**Decision**: Compressed from target 45-70 pages to ~35-45 pages. Each section hit lower end of its word budget, not upper.

**Rationale**: Investigation team reads for triage not for comprehensive depth. Concise narrative + pointers to full Phase 3 worklog (where full depth lives) serves audience better than inflated report body. Every Work Order retains all 10 mandatory fields.

**Alternatives rejected**: Full 28,000-word report (excess length violates readability principle for triage audience).

## D4. C7 Scope Discipline Enforcement

**Decision**: "self-contained ML papers with public code+data, ~30-40% of arxiv cs.AI/CL" phrase reused verbatim in Executive Summary, Work Order header, Opportunity Narrative, Investigation Hypotheses, Go/No-Go Criteria.

**Rationale**: Narrative coherence Blocking Defect item #1 from Planning Director dispatch prompt. Scope drift = blocking. Verbatim reuse prevents accidental broadening.

## D5. C20 Risk Banner Placement

**Decision**: C20 Work Order first visible content after title is the warning banner. Banner text exactly matches dispatch prompt specification.

**Rationale**: Blocking Defect item #2. Investigation team must see the 10x FAIL before reading demand evidence to avoid misreading MODERATE demand as positive signal.

## D6. C35 Dual Market Preservation

**Decision**: C35 demand signal written as "STRONG (enterprise) / MODERATE (OSS/individual)" everywhere. Risk Matrix marks enterprise gate separately from other risks.

**Rationale**: Blocking Defect item #3. Single synthesized signal would mislead investigation team into either over-investing (using STRONG enterprise demand) or under-investing (using MODERATE individual demand).

## D7. C31 Wild Card Framing — 3 Markers Strategy

**Decision**: C31 section begins with 3 distinct markers: (a) 🃏 HIGH-RISK/HIGH-REWARD, (b) PLAYER-SIDE UX UNKNOWN, (c) Execution Risk Rank 11/11. 3 failure modes listed as dedicated subsection with probability + mitigation.

**Rationale**: Blocking Defect item #4. Wild Card framing must be visually distinct from other Work Orders because downstream investigation workflow differs (higher evidence bar, explicit failure-mode tracking).

## D8. Cross-Candidate Patterns — 6 Patterns Not Fewer

**Decision**: Section 5 contains 6 patterns: Platform Absorption, Compositional Synergies, Portfolio Diversification Axes, Single-Maintainer Sustainability Tension, EU AI Act Downstream, Batch/Declarative UI.

**Rationale**: Required pattern list from dispatch prompt = 6. Cutting any would violate narrative-coherence spec. Single-Maintainer Tension is the most important (honesty requirement) and received explicit "**最關鍵的誠實揭露**" flag.

## D9. Decision Aid — 3 Mental Models with Falsification

**Decision**: Section 7 contains exactly 3 triage models (Model A: 1-candidate, Model B: 3-candidate diversity, Model C: fastest-to-action), each with Position + Evidence + Falsification.

**Rationale**: Matches dispatch prompt spec. Adding 4th model (e.g., "if budget-constrained") would dilute signal; fewer than 3 would remove useful triage flexibility.

## D10. Appendix A as Pointer, Not Reprint

**Decision**: Appendix A references Phase 3 Wave 3 PR/FAQ files by path rather than reprinting full 2700-word content.

**Rationale**: Length discipline + single-source-of-truth (if PR/FAQ updates post-report, reference path still resolves to current version). Appendix A summarizes 3 measurable outcomes (C1 2hr→15min, C3 $8/night, C7 30-min Dockerfile) for quick reference.

## D11. Language Discipline — Traditional Chinese Throughout

**Decision**: Report body in Traditional Chinese per Phase 0 decision. English used only for: citation source titles, technical terms (SKILL.md, MCP, VST3, etc.), table column headers, and direct quotes from Phase 3 analysis.

**Rationale**: Per Phase 0 D2 (communication language); per Willy's preference; preserves technical precision without translation loss.

## D12. Gate C Handoff Preparation

**Decision**: Report ends with status marker pointing to next steps (pre-Gate-C self-check → Gate C → Report Reviewer → Final sign-off). This signals to parent agent and user that report is in review phase, not final.

**Rationale**: M2 mode requires explicit Gate C checkpoint. Report must not be presented as "done" until Report Reviewer (Phase 5) issues PASS.
