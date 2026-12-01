# Findings — Phase 5: Risk Synthesis

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-04
Namespace: Risk Analyst RISK-F*. Every finding cites >=1 reference.
---

## Risk Analyst findings (RISK-F*) — appended 2026-06-04

> Every finding cites ≥1 reference (RISK-R* new, or upstream-by-ID). Synthesis findings — they integrate the eight deliverables; they do NOT introduce new upstream conclusions.

### RISK-F1 — The case has TWO distinct feasibility questions that must NOT be conflated (the central synthesis finding)
PD-RISK-NOTE-1 + financial §2.2/§4/§9 + future-roadmap §3.1/§3.2 jointly establish that "is this feasible?" has two answers with opposite signs: (a) 甲方-feasibility (sound investment FOR 中興) — risk-capped by 達標才付款 + 達標才擴張 + 資產歸甲方, so 中興 carries bounded downside; (b) 乙方-viability (commercially sound FOR the proposer) — conservative POC margin NEGATIVE (−5~−45萬, financial §2.2), maintenance margin 20-35% (Round-2 down-revised), LTV:CAC conservative 2.4:1 BELOW 3:1 health line (financial §4), working capital 90-130萬 + reserve to 150-235萬 (financial §6). The engagement can be 甲方-feasible while 乙方-marginal. [financial §2.2/§4/§6/§9, PD-RISK-NOTE-1, future-roadmap §3.2]

### RISK-F2 — The two-directional data-readiness band is the single highest-leverage risk structure (Q1 = the fulcrum)
PD-RULE-3 + GTM §6.4/§6 Second-Order + technical §3 + financial §9 establish data-readiness as a TWO-SIDED risk with opposite tails sharing one evidence node (Q1): TOO DIRTY → C1 cost overrun (1.5-2.5x, basaltic margin negative, technical §3.2 + financial §2.2); TOO CLEAN → C4 differentiation collapse (buyer self-serves, Axis-2→0, fee→120-170萬 negative, positioning-bet falsified, GTM §6.4). Only the MIDDLE band ("dirty enough to need 陪跑, but engineering-fixable") is the sweet spot. External base rates make the dirty tail the modal case: Gartner 60% of AI projects lacking AI-ready data abandoned through 2026; 85% of failed AI cite data quality; only 12% have AI-ready data [RISK-R1]. [PD-RULE-3, GTM §6.4, technical §3.2, financial §9, RISK-R1]

### RISK-F3 — Group self-build (paranoid T1) is high-probability-to-ATTEMPT but the attempt has high failure odds — a double-edged finding
MA-R10/§2.7 T1 + OPS §7 name 中興巴士集團 self-build (7+ operators) the highest-probability LONG-TERM competitive threat — and the proposer's own "build once, share across modules" pitch is the attempt's business rationale (self-cannibalizing). NEW anchor: in-house AI builds succeed ~33% vs ~67% buy/partner; 49% never pass pilot; 2.7x over budget [RISK-R2]. Synthesis: the THREAT to 乙方 is not that the group builds SUCCESSFULLY — it is that the group ATTEMPTS to internalize (terminating 乙方 maintenance revenue) regardless of whether the build itself succeeds. Maintenance retention <2yr (financial §9 condition 2) collapses LTV toward POC (negative). [MA-R10, MA §2.7, OPS §7, financial §9, RISK-R2]

### RISK-F4 — Every category has ≥1 cited risk; the SIX categories collapse onto a SMALL set of shared roots
Market (SWITCHING COST RISK Axis-2 10-20% + decaying moat 0.40 + T1/T2, MA §2.6/§2.3/§2.7); Technical (data-readiness 1.5-2.5x, TR-1 prob HIGH, technical §3/§7); Financial (negative POC margin + thin maintenance + working-capital + fee-compression, financial §2.2/§4/§6/§7); Operational (key-person risk HIGH on merged senior engineer + adoption execution, OPS §3.2/§9/§10); Regulatory (PDPA de-id-before-analysis timing TR-5 + 勞基法 §34/§36 + union consent, OPS §2 + product-def §10); Competitive (group self-build T1 + engine-vendor forward-integration T2 + subsidy-distorted SI T3 + LLM-commoditized 客服 T4, MA §2.7). Shared roots: (i) Q1 data-readiness drives technical sub-score + UX sub-score + financial conditions 1/4 (technical §9, financial §9) — one node, triple leverage; (ii) adoption sponsorship (C2) drives all effect realization (UX §0, OPS §5). [all six deliverables by §]

### RISK-F5 — Weighted feasibility scoring (5 dimensions) lands at the CONDITIONAL boundary, consistent with inherited PD-GATE-1 3.0/5
Synthesis re-runs the 5-dimension weighted score (risk-synthesis skill Step 5) over the COMPLETE deliverable set (PD-GATE-1 only had the 3-dimension market-validation intermediate gate). Strategic Fit, Technical Feasibility, Customer Acceptance, Market Opportunity, Financial Performance — each evidence-scored 1-5. Conservative-case weighted total lands ~2.9-3.0/5 → CONDITIONAL GO band (2.5-3.5). This is the 甲方 lens; the 乙方 lens (LTV:CAC 2.4:1, negative POC margin) is materially weaker and is scored separately, NOT averaged in. [risk-synthesis skill, PD-GATE-1, financial §4]

### RISK-F6 — Narrative-risk: Phase 2+ must NOT be rendered as a committed growth roadmap (PSR flag inherited)
Future-roadmap §0 Second-Order + PSR-D1 explicitly route to Risk Analyst that "Phase 2+ scenarios presented as commitment rather than gated options" is itself a risk: pitching DRT/MaaS as 中興's committed next steps reneges on the MA-R7 DRT-viability-unproven caveat (PD-CONTRA-1 item 2) and re-opens the §5 PR/FAQ Q5 weakness (cannot promise). This is a PRESENTATION risk the Report Synthesizer must honor (do not render committed 5yr trajectory; render gated inflections). [future-roadmap §0, PSR-D1, PSR-D3, MA-R7, PD-CONTRA-1 item 2]

### RISK-F7 — NO new cross-deliverable contradiction found; all eight deliverables self-declare consistency
Each deliverable's §-consistency check reports "no contradiction with upstream." The only flagged residual (PD-ARB-1 multiplier display: 1.3x governs vs 1.5x labeled sensitivity) is already arbitrated and is NOT a substantive disagreement. Synthesis confirms numeric coherence: TAM NT$100-150M/yr (MA=FIN), governing rate 1.3x/NT$30k-pw (FIN=OPS per OPS-D7=GTM), containment 20-30% delivered vs 60-80% ceiling (PD-RULE-2 honored by UX+MA), 週活躍 40-50% leads (PD-RULE-1 honored). No NEW contradiction to flag to Planning Director. [all eight deliverables, PD-ARB-1, PD-RULE-1/2]
