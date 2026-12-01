# Findings — Phase 7: Report Review

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-04
Namespace: Report Reviewer REV-F*. Coherence/separation/citation/convention findings per variant.
---

## Report Reviewer appends (REV-F*)

### REV-F1 — Narrative coherence: INDEPENDENTLY VERIFIED CLEAN across the four documents
Built a coherence matrix for every shared figure; checked each appears identically wherever it appears (REV-R1/R2):
- **Verdict**: 甲方 CONDITIONAL GO 2.9-3.0/5 (dm §0/§1; spec §3 "2.9-3.0"; Appendix A "2.925") — consistent. 乙方 CONDITIONAL GO at margin, LTV:CAC 2.4:1 (investor §0/§6/§2.5; spec §3) — consistent. Investor §6 cross-references 甲方 "~2.9/5" — consistent, not conflated. Q1-green→GO/Q1-red→NO-GO identical in all four. NO verdict mismatch.
- **Governing rate**: 1.3x/NT$30k-pw in investor §2.1, execution header+§5, spec Appendix A — identical. 1.5x appears ONLY in investor §2.1 L83 labeled "conservative-upper operational sensitivity" per PD-ARB-1; dm correctly omits (no 乙方 economics). NO rate mismatch.
- **Effort/timeline**: 34/57/95 (basic), 43/72/120 (full) in execution §3 = spec Appendix A. Investor §2.1 uses 57 expected (consistent). 12-month basic / Q2-gated full identical in dm, execution, spec. NO effort↔timeline mismatch (the exact class the dispatch flagged).
- **TAM/SAM/SOM**: TAM 100-150M, SAM 15-30M, SOM-Y1 2-3M, SOM-Y3 ~20M in investor §1.2 = spec Appendix A. TAM lives ONLY in investor+spec (audience-correct) and they match. NO TAM mismatch.
- **Milestone 30/30/20/20**: identical all four, all cite financial §6.1/draft §8.2.
- **KPI headlines**: 排班↓3-5%, containment 20-30%, 路線↑5%, 辦公室 40-50% identical in dm + execution + spec (the variants carrying 甲方/delivery KPIs). NO KPI mismatch.
- Verdict: SYN-D1 coherence claim CORROBORATED by independent check — but the PASS is mine, not inherited.

### REV-F2 — Figure conventions PD-RULE-1/2 + PD-ARB-1: HELD IDENTICALLY everywhere
- 辦公室 週活躍 **40-50% leads** in dm §1/§2, execution Q1-gate/§12, spec §5/Appendix A/B; **≥60% labeled "upper/target/良好執行上限"** every occurrence — PD-RULE-1 satisfied.
- 客服 **containment 20-30% delivered** in dm §2, execution §12/§4, spec §5; **60-80% appears ONLY as "機會上限/結構天花板, 不是交付結果"** (execution §12 explicit note; spec §5 note) — never as a result. PD-RULE-2 satisfied. (dm L66 "60-80%" = maintenance OPEX-as-%-of-POC, a different metric, correctly used — NOT a containment leak.)
- Governing rate 1.3x/NT$30k-pw per PD-ARB-1 — see REV-F1.

### REV-F3 — Citation freshness + sourcing: ALL FRESH, no uncited numbers (REV-R3/R4/R5/R6)
- All 9 specialist deliverables: every dated citation resolves to 2026-06 (88 occurrences; zero before 2025-06). Market data ≤12mo (✓ ~0 days old) and structural ≤24mo (✓) both satisfied. NO stale citation.
- Reports introduce NO native numbers — every quantitative headline carries a 〔specialist §〕 trace and ultimately a dated external source (or "Internal estimate — no external source" per web-search-mandate exception for effort/cost). NO uncited quantitative claim in any variant.

### REV-F4 — Cross-reference completeness (Appendix A): COMPLETE; spot-checks trace cleanly (REV-R2/R3/R4/R5)
- Appendix A covers A.1 verdict → A.8 presentation constraints; every claim class in all three variants maps to an owning specialist §.
- Spot-checks: moat 0.40 → market §138 ✓; Porter 7/25 → market §111 ✓; OD ~100% → technical §2.3/TA-R2 ✓; POC negative margin/LTV:CAC 2.4:1 → financial §2.2/§4 ✓; 駕駛 661/2,215 + NT$7.3億 → market MA-R3/product-def PS-R8 ✓. No claim found without a traceable specialist source.

### REV-F5 — Audience separation: ALL THREE CLEAN, judged by content not keyword (REV-R1)
- **Decision-maker**: ZERO technical-architecture terms (no medallion/pgvector/OR-Tools/CP-SAT/ETL/bronze-silver-gold). ZERO 乙方-economics leakage — the only 毛利/乙方 hits are (a) L4/L5 boundary notes explicitly excluding 乙方 economics with a "see investor version" pointer (boundary enforcement, dispatch-sanctioned), (b) L35 "向效率要毛利" = 中興's OWN operating-margin pressure (甲方 content), (c) L150 Second-Order stating 乙方 economics is carried by investor version. NO LTV/CAC/墊付/SaaS/valuation. Carries all 4 required exec-summary elements (verdict+metrics+risk+market-narrative).
- **Investor**: ZERO granular task breakdown (no 甘特/TR-/工作流-樂觀-悲觀 table); 2 hits are self-referential exclusion notes. NO SaaS-pitch packaging (explicitly disclaims SaaS valuation, L5/§4/§6).
- **Execution**: ZERO investor-pitch framing; 2 hits are exclusion notes ("估值/LTV:CAC 見投資人版" + footer) — boundary enforcement, opposite of leakage.

### REV-F6 — Convention compliance D3 + 甲乙 separation + vision tiering: HELD (REV-R7)
- Conservative-headline D3: every variant LEADS with the conservative number and shows draft optimism as labeled 〔草案 ...〕 contrast. Verified against the ACTUAL draft (REV-R7): draft ↓70%/12-18mo/≥60%/↑5-15% are exactly the labeled-contrast values — faithful, not fabricated.
- 甲方/乙方 kept SEPARATE in all three (never conflated/averaged): dm主述甲方, investor載乙方, execution交付中立. spec §3 explicit "不得平均."
- Vision TIERED: near-term A/D優先, optional B/C/E預設不追求, 100x明確排除; DRT labeled "viability-unproven adjacency" in dm §5, investor §4.2, spec §9; NO committed 5-year roadmap rendering (all three explicitly state "非已承諾的五年成長軌跡"). N1 satisfied.

### REV-F7 — Exec-summary count: INDEPENDENT RECOUNT = 870 Han, CHALLENGES SYN-F4's 797 (REV-R9)
- decision-maker §1 body (lines 35-49, pure prose, zero table rows): **870 Han ideographs** by three independent methods (not 797). SYN-F4 under-counted by 73 (likely excluded the L43 metric-headline paragraph at 143 chars, or applied a 34-52 boundary differently).
- Convention ruling (binding, per dispatch): the report-quality-standard cap is "600-800 **words**." For mixed CJK prose the defensible readability-equivalent unit is the Chinese 詞 (token), not the raw Han character — 870 Han ≈ 544-580 詞 (at 1.5-1.6 chars/詞), which sits inside the 600-800 band only loosely and actually dips below 600 on the 詞 reading. Under the STRICTEST char-as-word reading, 870 > 800 → would FAIL by 70. The §1 fits the 1-3 page decision-maker spec and reads in ~2-3 min (raw 1,211 chars ≈ one dense page). RULING: PASS as readability-appropriate, but FLAG ADVISORY — the Synthesizer's self-reported 797 is inaccurate (actual 870), and under the strictest char-as-word convention the summary is 70 chars over the literal ceiling. This is ADVISORY (readability is met; content-completeness is met), NOT a blocking defect. An optional trim of ~70+ Han (e.g., compress L43 bracketed contrasts or L49 next-step) would make it pass even the strictest literal reading and correct the count-of-record.

### REV-F8 — Standing rules on quality-review.md
- AOS header (Framework variant + Confidence + Falsification + Data Sources) applied. External framing throughout. universal-analysis-discipline (Inversion + Second-Order) applied to the analytical verdict section; labeled exception taken for the pure defect-list/index sections (per dispatch).
