# Decisions — Phase 5: Risk Synthesis

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-04
Namespace: Risk Analyst RISK-D*.
Inherited: PD-GATE-1 (CONDITIONAL GO + C1-C3), PD-RULE-3 (C4 + two-tier condition set), PD-RISK-NOTE-1
(proposer-side viability cluster), PD-CONTRA-1, PD-ARB-1, PD-RULE-1/2.
Risk Analyst produces the weighted feasibility verdict (GO / CONDITIONAL GO / NO-GO), 甲方 and 乙方 kept DISTINCT.
---

## Risk Analyst decisions (RISK-D*) — appended 2026-06-04

> Each decision traces RISK-F* → RISK-R*/upstream-by-ID. Conservative stance (D3): conservative-case verdict is PRIMARY; upgrade/downgrade evidence stated. 甲方-feasibility and 乙方-viability kept DISTINCT (PD-RISK-NOTE-1 mandate). I do NOT change upstream conclusions; I synthesize them.

### RISK-D1 — Feasibility verdict = CONDITIONAL GO, SPLIT into two distinct components (甲方-feasible / 乙方-marginal-but-conditionally-viable)
- **Decision**: Issue **CONDITIONAL GO** as the composite verdict, but state it as TWO non-conflated components: **(a) 甲方-feasibility = CONDITIONAL GO** (sound risk-capped investment for 中興 IF C1-C4 hold); **(b) 乙方-viability = CONDITIONAL GO at the margin / "proceed only with pricing-floor + scope-discipline guardrails"** (commercially thin; viable only if floor price ≥180萬 holds AND maintenance retention ≥2yr AND C1 lands ≤1.5x). Combined recommendation: proceed to report assembly as CONDITIONAL GO with the two-tier condition set (PRE-SIGNING C4 + floor; IN-ENGAGEMENT C1-C3).
- **Rationale**: RISK-F1 establishes the two questions have opposite signs and must not be averaged. 甲方 downside is structurally capped (達標才付款/擴張 + 資產歸甲方) → CONDITIONAL GO once preconditions bind. 乙方 carries the real exposure: conservative POC margin NEGATIVE (financial §2.2), LTV:CAC 2.4:1 below 3:1 (financial §4), 150-235萬 working-capital front (financial §6) — this is NOT a NO-GO (base/optimistic scenarios are positive; floor-price + Phase-0 + maintenance-retention guardrails make it viable) but it is materially weaker than the 甲方 verdict and conditional on commercial guardrails the 甲方 verdict does not need. Conservative-case 5-dimension weighted score ~2.9-3.0/5 (RISK-F5) sits in the CONDITIONAL band (2.5-3.5) → not GO, not NO-GO.
- **Alternatives rejected**: (i) single blended verdict — REJECTED, conflates two opposite-sign questions, violates PD-RISK-NOTE-1; (ii) NO-GO — REJECTED, both 甲方 (capped) and 乙方 (positive in base/optimistic, viable with guardrails) clear the 2.5 floor; demand is verified & worsening (MA-R3), all engines TRL 8-9 (technical §0), white-space exists (MA §2.5) — no KILL grounds; (iii) plain GO — REJECTED, conservative POC margin negative + four failure conditions share Q1 root unmanaged (financial §9) + two-directional data band (RISK-F2) means proceeding without C1-C4 binding is reckless; (iv) HOLD — REJECTED, no external condition must change first (the gating conditions are internally verifiable in Q1/pre-signing, not external like regulation/market timing).
- **Falsification (what upgrades/downgrades)**: UPGRADE to GO if Q1 lands GREEN (data ≤1.0x, AI-ready, technical §3.2 optimistic) AND pre-signing confirms gatekeeper is ops/finance (not self-sufficient CIO) → 乙方 margin turns positive, both components clear 3.5. DOWNGRADE to NO-GO/RECYCLE if Q1 lands RED (>1.5x, >70-80萬) → whole Phase 2+ flywheel voids (PSR-D2), 乙方 margin confirmed negative, 甲方 ROI fails the §5.2 inequality. Evidence: RISK-F1/F5, financial §2.2/§4/§9, technical §3.2, PD-GATE-1.

### RISK-D2 — Two-directional data-readiness band modeled as TWO DISTINCT pre-mortem paths (not one overrun risk)
- **Decision**: In the pre-mortem inversion, model data-readiness as TWO separate failure paths: **Path 1 (too-dirty)** → C1 overrun >1.5x → POC margin negative + Phase 2+ flywheel voided; **Path 2 (too-clean)** → C4/positioning-bet falsified → differentiation→0, fee compressed to 120-170萬 negative-margin, 乙方 has no defensible value. Both trace to the same Q1 evidence node but pull in opposite directions.
- **Rationale**: PD-RULE-3 explicitly instructs the Risk Analyst to model BOTH tails, not just overrun. GTM §6.4 + §6 Second-Order names the clean tail as the positioning-bet falsification (three-way simultaneous collapse: competitive + financial + pitch). RISK-F2 establishes the sweet-spot middle band. Collapsing both into "data risk" would hide that the proposer's defensible value requires a SPECIFIC data state (messy-but-fixable), not just "ready data."
- **Alternatives rejected**: Single "data-readiness overrun" risk — REJECTED, omits the clean tail (C4) which PD-RULE-3 + GTM mandate; would understate that data being too clean is ALSO fatal (to differentiation). Evidence: RISK-F2, PD-RULE-3, GTM §6.4, technical §3.2.

### RISK-D3 — Paranoid scan adds ≥2 non-obvious threats beyond specialist reports; group self-build re-framed via in-house-failure data
- **Decision**: Beyond the specialist-reported risks, add non-obvious threats: (T-NEW-1) the proposer's own value prop is the group-self-build rationale (self-cannibalizing pitch), re-framed with RISK-R2 (in-house AI 33% vs buy 67% success) — the threat is the ATTEMPT terminating maintenance revenue, not build success; (T-NEW-2) 2030 電動化 NT$643億 as a regulatory-clock that could convert energy-scheduling (roadmap inflection D) from optional to a COMPELLED milestone procured from a competitor if 乙方 has not built the relationship by then (future-roadmap §0 Inversion); (T-NEW-3) PDPA evolution / cross-subject data-governance becoming a new legal vector at 100x that also raises the group-self-build legal bar (OPS §8.1 100x row). Plus carry adjacent-market substitution (DRT viability-unproven MA-R7, LLM-commoditized 客服 T4).
- **Rationale**: strategic-thinking-patterns mandates Paranoid Scanning for the Risk Analyst (≥2 non-obvious threats with mechanism + probability). RISK-F3 shows the self-cannibalizing dynamic is non-obvious (direct-competitor analysis misses "the customer's parent group + our own pitch"). The regulatory-clock and PDPA-evolution threats are non-obvious because they convert future OPTIONS into FORCED events on external timelines.
- **Alternatives rejected**: Listing only direct competitors / specialist-named risks — REJECTED, violates Paranoid Scanning rule. Evidence: RISK-F3, MA-R7, MA §2.7, RISK-R2, future-roadmap §0/§4, OPS §8.1.

### RISK-D4 — Narrative-risk flag formally carried to Report Synthesizer (do not render Phase 2+ as committed roadmap)
- **Decision**: Record as an explicit verdict-framing item for the (later, coordinator-relayed) Report Synthesizer handoff: the report must NOT render Phase 2+ as a committed growth roadmap; render gated inflections with their fuse conditions and low confidence; DRT labeled viability-unproven adjacency.
- **Rationale**: RISK-F6 — future-roadmap §0 Second-Order + PSR-D1/D3 route this presentation risk to the Risk Analyst; report-quality-standard narrative-coherence forbids a downstream report contradicting the gated-inflection structure or the DRT caveat. This is one-directional verdict framing (communication-protocol P2P channel 3), relayed by Planning Director.
- **Alternatives rejected**: Treating roadmap presentation as purely Report Synthesizer's concern — REJECTED, PSR explicitly routed it to Risk as a risk-register item. Evidence: RISK-F6, future-roadmap §0, PSR-D1/D3, PD-CONTRA-1 item 2.

### RISK-D5 — NO new cross-deliverable contradiction to flag; verdict synthesizes without overriding any upstream number
- **Decision**: Confirm NO new contradiction discovered (RISK-F7); do not silently resolve any divergence; the only residual (PD-ARB-1 multiplier display) is already arbitrated. Use governing figures per PD-ARB-1 (1.3x base, 1.5x = labeled adverse-labor sensitivity within 乙方 cluster) and PD-RULE-1/2 conventions throughout.
- **Rationale**: dispatch forbids picking a number when two sources differ without evidence, and requires flagging NEW contradictions rather than silently resolving. RISK-F7 verifies numeric coherence across all eight. No flag needed.
- **Alternatives rejected**: Re-deriving any contested figure — REJECTED, none is contested post-arbitration; synthesis layer respects file-ownership and PD arbitration. Evidence: RISK-F7, PD-ARB-1, PD-RULE-1/2.

---

## PD-GATE-2 — FEASIBILITY VERDICT RECORDED (Planning Director, after Risk Analyst)

### This is the feasibility verdict the final reports carry. VERDICT: CONDITIONAL GO (split).

| Component | Verdict | Weighted score | Basis |
|---|---|---|---|
| (甲) 甲方-feasibility — sound investment FOR 中興? | **CONDITIONAL GO** | 2.925/5 | Converges with PD-GATE-1 (3.0). Risk-capped sound investment: 達標才付款 / 達標才擴張 + 資產歸甲方 bound the downside. Gated on IN-ENGAGEMENT C1-C3. [risk-assessment.md, RISK-D*] |
| (乙) 乙方-viability — commercially sound FOR the proposer? | **CONDITIONAL GO AT THE MARGIN** | NOT averaged into 甲方 | Conservative POC margin negative; LTV:CAC 2.4:1 below 3:1; 150-235萬 working-capital front. Viable ONLY with the three commercial guardrails (PRE-SIGNING C4 + floor price ~180萬; plus the maintenance-retention dependency). [risk-assessment.md, PD-RISK-NOTE-1] |

### Verdict acceptance (Planning Director)
ACCEPTED. The split verdict correctly keeps 甲方-feasibility and 乙方-viability DISTINCT (mandate honored — not conflated, not averaged). The 甲方 2.925 converges with the intermediate gate 3.0, confirming consistency across the pipeline. No NO-GO component → full-automatic mode proceeds WITHOUT a user checkpoint (the 乙方 marginality was disclosed to the user via the main session's progress reporting; that disclosure is informational, not a KILL/HOLD gate).

### Conditions carried into the final reports (two-tier, per PD-RULE-3)
- PRE-SIGNING: C4 gatekeeper due diligence; floor price ~180萬 (below → Phase-0 data-audit separate billing, not negative margin).
- IN-ENGAGEMENT: C1 (Q1 資料品質報告通過, ≤1.5x, 首要); C2 (named sponsor per surface); C3 (排班 parallel-run ≥1 cycle + union procedure before go-live).

### Verdict dynamics (must be represented in reports as the headline decision logic)
- Q1 資料品質報告 GREEN (data messy-but-fixable, ≤1.5x) → upgrade to GO.
- Q1 RED (data fails AI-Ready bar OR remediation >70-80萬, or C4 falsified) → downgrade to NO-GO / RECYCLE.
- The "sweet spot" is the messy-but-fixable middle band (RISK pre-mortem P1/P2 opposite tails of the same Q1 node).

### Top weighted risks (for report risk section)
K1 data-too-dirty/C1 overrun (25, Critical); A1 staff non-adoption (20, Critical); V1/V2 乙方 cluster (16, High). Plus 3 non-obvious paranoid threats (in-house self-build 33% success rate; 2030 電動化 policy-clock; PDPA-evolution double-edge).

### No new contradiction
RISK-D5 confirms: the Risk Analyst, as the first agent to read all 8 deliverables together, found NO new cross-deliverable contradiction. Combined with my PD-CONTRA-1 routings (all dispositioned) and PD-RULE-1/2 figure conventions, the deliverable set is narrative-coherent going into synthesis.

### Two one-directional handoff items from Risk → Report Synthesizer (relay in Synthesizer package)
1. Keep 甲方/乙方 verdict components SEPARATE in ALL three report variants.
2. Honor the narrative-risk flag: NO committed Phase 2+ roadmap rendering; DRT = viability-unproven adjacency; vision tiered (near-term A predictive-ops + D EV-energy; long-term-optional B DRT / C MaaS / E autonomous; 100x cross-operator EXCLUDED).
