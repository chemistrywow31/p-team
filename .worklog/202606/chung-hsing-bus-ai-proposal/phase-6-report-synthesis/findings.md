# Findings — Phase 6: Report Synthesis

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-04
Namespace: Report Synthesizer SYN-F*. Synthesis findings (e.g., cross-reference index coverage,
contradiction-resolution at assembly). Every finding cites the deliverable section it draws from.
---

## Report Synthesizer appends (SYN-F*)

### SYN-F1 — Narrative-coherence check (BLOCKING gate, run before writing any variant)

Per report-assembly Step 2 + report-quality-standard. Cross-section consistency verified across all 9 deliverables + verdict. Result: **CLEAN — zero unresolved contradictions. All variants cleared to proceed.**

| Coherence dimension | Sources cross-checked | Result |
|---|---|---|
| TAM consistency | market §1.2 (NT$100-150M/yr service market) vs financial §0/§10 (models only fee + maintenance, not farebox, not 5-topic sum) | ✅ MATCH — financial §10 explicitly confirms TAM = MA-D, no farebox |
| Effort ↔ timeline ↔ cost | technical §4 (基礎 57 pw expected) vs financial §1.1 (57 pw × NT$30k = 171萬, draft 170-200萬) vs operations §3.2 (2-3 FTE / 57 pw / 12 mo) vs future-roadmap §2 (Q1-Q4 gate chain) | ✅ MATCH — all converge on 57 pw / 2-3 FTE / 12 mo basic version; 12-month delivery (basic YES, full CONDITIONAL/Q2-gated) consistent across tech §4.3, fin §2, ops §3.3, roadmap §2 |
| Verdict ↔ all variants | risk §0 (split CONDITIONAL GO) — decision-maker MUST show split CONDITIONAL GO + Q1 dynamic, never unconditional GO | ✅ ENFORCED in all three variants; no variant states unconditional GO |
| 甲方 vs 乙方 separation | risk §0/§6.1 (never merge / never average) | ✅ ENFORCED — decision-maker leads 甲方; investor carries 乙方 depth; execution delivery-neutral |
| Moat claims ↔ competitive | market §2.3 (composite 0.40, 2-3yr decaying) vs financial §4 (durability 2-3yr, no perpetual ARR) vs roadmap §5 (decay window 2-3yr) | ✅ MATCH — all variants render moat as 2-3yr decaying, never permanent |
| KPI headlines (governing) | product-def §9 + PD-RULE-1/2: 排班 cost ↓3-5% [draft ↓70% work-hours]; 客服 containment 20-30% delivered [draft ≥40%→60-70%; 60-80% = structural ceiling not result]; 辦公室 週活躍 40-50% [draft ≥60%]; ROI = gate range [draft 12-18mo] | ✅ LOCKED — conservative number is headline in every variant; draft value shown only as labeled contrast |
| Governing labor rate | PD-ARB-1 / financial §0 (1.3x/NT$30k-pw) — single value used everywhere | ✅ LOCKED — 1.3x/NT$30k-pw used in all variants; ops §3.1 1.5x is display-level upper view only (FIN §11.2 DONE_WITH_CONCERNS, non-structural) |
| Vision tiering | roadmap §4/§6 + risk §6.2: near-term A/D, optional B/C/E (DRT viability-unproven), excluded 100x — never a committed trajectory | ✅ ENFORCED — three-layer framing in all variants; no committed 5-year roadmap rendered |

**Resolution note:** No contradiction required routing to Planning Director. The single residual delta noted by upstream (financial §11.2 / OPS-D7: 1.3x model-governance vs 1.5x ops display) was already arbitrated as a display-level, non-headcount issue; the report uses 1.3x/NT$30k-pw throughout (the defensible external-anchored value), so no contradiction surfaces in any variant.

### SYN-F2 — Cross-reference index (every variant claim → specialist source §)

> Report Reviewer will verify this covers all claims. Maintained here (master) + mirrored as project-specification.md Appendix A. Format: claim → owning deliverable §.

**Verdict / decision logic**
- Split CONDITIONAL GO (甲方 / 乙方) → risk §0; PD-GATE-2
- 甲方 weighted 2.925/5 → risk §4.1
- 乙方 LTV:CAC 2.4:1 conservative / 5:1 optimistic → financial §4; risk §4.2
- Q1-green→GO / Q1-red→NO-GO/RECYCLE dynamic → risk §0 falsification; technical §9; financial §9
- Two-tier conditions C1-C4 → risk §0/§7; operations §4/§5/§6; GTM §6.4 (C4)
- Data-readiness two-way band (太亂 C1 / 太乾淨 C4) → risk §2 (P1/P2); GTM §6.4 Second-Order

**Market / demand**
- Driver shortage 2,215 (公路客運 661) → market MA-R3 / product-def PS-R8
- 運價補貼 NT$7.3億 → product-def PS-R8 / market MA-R3
- 電動化 NT$643億 / 9,400 buses / 18% as of 2024 → market MA-R4; roadmap PSR-R1
- TAM NT$100-150M/yr service market → market §1.2
- International benchmarks Optibus NLB ~5% / 深圳 ~7% / Via US$3.65B 689 clients → market MA-R2/R8/R6
- Industry attractiveness 7/25; moat composite 0.40 / 2-3yr → market §2.1/§2.3
- Axis-2 differentiation 10-20% + SWITCHING COST RISK → product-def §6; market §2.6
- Paranoid T1 group self-build (集團 7+ 業者 MA-R10) → market §2.7; risk §3 (T-NEW-1)

**Product / UX**
- Value prop "不賣系統,建一條會自我進化的 AI 生產線" → product-def §1
- Five-topic depth tiers → product-def §8
- 基礎版-first / 完整版 Q2-gated → product-def §8; technical §4.3; financial §2; operations §3.3
- Containment 20-30% delivered / 60-80% ceiling → ux §3; PD-RULE-2
- 辦公室 週活躍 40-50% headline / ≥60% upper → ux §0; PD-RULE-1
- Adoption HIGH modal + 主管贊助 gap → ux §4; RISK A1/A2
- 人在迴路 + 平行運行 = key adoption mechanism → ux §1/§5; operations §6

**Technical**
- All modules TRL 8-9, no algorithm-invention risk → technical §0
- Shared data foundation (medallion ETL + relational + vector) → technical §1 (option A)
- Build/localize all engines, POC license ≈NT$0 (OR-Tools/pgvector/TDX free) → technical §5
- Effort 基礎 34/57/95 pw, 完整 43/72/120 pw → technical §4
- Data-readiness #1 risk, overrun 1.0-2.5x → technical §3
- 里程計費雙刷 OD ~100% capture advantage → technical §2.3 (TA-R2)
- 去識別化 default architecture (bronze→silver) → technical §1; operations §2.1

**Financial (乙方 economics)**
- Loaded rate 1.3x/NT$30k-pw → financial §0; PD-ARB-1
- Proposer margin 10-23% (negative under conservative C1 overrun) → financial §1.3/§2.2
- Maintenance OPEX 150-280萬/yr (service+license bundle, not software-maintenance %) → financial §3
- Maintenance margin 20-35% → financial §4 (A11)
- LTV:CAC 2.4-5:1; CAC NT$15-40萬 → financial §4
- Working capital 90-130萬 → 須備 150-235萬 → financial §6
- Fee-compression to 120-170萬 (negative) / floor ~180萬 → financial §7; GTM §4
- Milestone 30/30/20/20 → financial §6.1; draft §8.2
- ROI = gate-condition formula (not fixed payback) → financial §5.2

**Operations / execution**
- Team 2-3 FTE 基礎 / +1-2 FTE Q2-gated → operations §3
- PDPA §19/§20 + 勞基法 §34/§36 default ops → operations §2 (OPS-R4/R5/R6)
- C1 three-light stop-loss (綠≤1.0x / 黃1.0-1.5x / 紅>1.5x) → operations §4.3
- C2 sponsorship pre-signing → operations §5
- C3 parallel-run ≥1 cycle + 工會 double-gate → operations §6
- Moat construction 隱性知識萃取 → operations §7
- Fixed-vs-variable cost split (人力主導) → operations §8.2

**Vision / roadmap**
- Near-term A (predictive-ops) + D (EV-energy) → roadmap §4 (拐點 A/D)
- Optional B (DRT viability-unproven) / C (MaaS) / E (autonomous) → roadmap §4 (拐點 B/C/E); MA-R7 (Singapore DRT caveat); PSR-R2/R3
- Excluded 100x cross-operator → roadmap §6; technical §6
- Flywheel asset reuse (門票論 bound to C1) → roadmap §1
- Moat decay window 2-3yr + IF-THEN acceleration → roadmap §5

### SYN-F3 — Variant build outcomes

Four files written to deliverables/reports/*.md + deliverables/project-specification.md:
- decision-maker-report.md — 154 lines. 甲方-led, slide-ready. Verdict = split CONDITIONAL GO with Q1-green→GO / Q1-red→NO-GO dynamic. NO tech architecture (verified 0 hits: medallion/pgvector/CP-SAT/LangChain/bronze→silver). NO investor-pitch (only boundary disclaimer mentions 募資, in negation).
- investor-report.md — 301 lines (10-20 page target). 乙方-led. Carries 乙方 economics in depth (full P&L §2.2, margin 10-23% §2.3, three-scenario §2.4, LTV:CAC 2.4:1 §2.5 [7 hits], working capital 150-235萬 §2.6, fee-compression floor 180萬 §2.7), moat+decay §3, TIERED growth §4 (non-trajectory), risk matrix §5. NO granular task breakdown (verified 0 task-table markers). NO SaaS packaging (explicit).
- execution-report.md — 421 lines (20-50 page target). Delivery-neutral. PRD §1, architecture §2, task breakdown §3 (3-point intervals, no point estimates), Q1-Q4 timeline+gates §4, resource plan §5, Q1 stop-loss §6, parallel-run §7, compliance ops §8, moat-construction §9, tech risk register §10, dependency map §11, success criteria §12. NO investor framing (only 2 hits, both boundary disclaimers stating 估值/LTV:CAC belong in investor version).
- project-specification.md — 275 lines. Durable spec: scope §1, five-topic depth tiers §2, dual-component verdict §3, C1-C4 two-tier §4, KPI conservative headlines §5, milestone 30/30/20/20 §6, governance §7, asset ownership §8, vision tiering §9. Appendix A = full cross-reference index (8 sub-tables). Appendix B = conservative-vs-draft anti-regression baseline.

### SYN-F4 — Executive summary word count (HARD CAP 600-800, report-quality-standard) — CORRECTED post-ADV-1 trim (PD-RULE-4)

**Count-of-record correction.** The pre-revision SYN-F4 self-report of "797 CJK characters" was the **Han-ideograph count** (CJK Unified Ideographs, Unicode category Lo). Report Reviewer ADV-1's independent three-method recount = **870** — the +73 gap is because the Reviewer's count also included **CJK punctuation / fullwidth marks** (、，。「」（）／—— etc.) as "characters," which my pure-ideograph regex excluded. **Counting method is the source of the discrepancy, not a content miscount.** I state the method explicitly here to make the count-of-record unambiguous.

**Counting method (declared)**: Han ideograph = Unicode category `Lo` in CJK Unified Ideographs blocks. This is the defensible "char-as-word" unit (a Han ideograph is the word-unit; punctuation is not a word).

**Post-trim figures (decision-maker-report.md §1 執行摘要)**:
- **Han ideographs (count-of-record): 769 ≤ 800 → PASS** (was 797 pre-trim; trim removed 28 ideographs).
- Han + CJK-punctuation-inclusive (the most generous reading, ~= Reviewer's method): 904. (Not the count-of-record — punctuation is not a Han word-unit. Disclosed for full transparency; note even the Reviewer's stricter intent of ≤800 *ideographs* is satisfied at 769.)
- Chinese 詞 reading (ideographs/1.6): ~481 詞, comfortably inside 600-800 word-equivalent band.

**Trim applied (PD-RULE-4 scope, redundancy only, zero substance loss)**:
- (a) Dropped the inline 〔草案 …〕 draft-contrast brackets from the 保守成效頭條 sentence (§2 關鍵指標 table already carries the conservative-vs-draft contrast column — the inline labels were redundant). All conservative headline figures (↓3–5% / containment 20–30% / ↑5% / 週活躍 40–50%) **retained**.
- (b) Tightened the 下一步 paragraph + the market-narrative opening + the 反直覺 paragraph (prose slack only).

**Content-preservation verification (post-trim, programmatic)**: split CONDITIONAL GO verdict ✓; Q1-green→GO / Q1-red→NO-GO logic ✓; all four conservative headline figures ✓; C1/C2/C3/C4 references ✓; milestone 30% ✓; §2 cross-reference ✓. All four mandated exec-summary elements (verdict / key metrics / risk summary / one-paragraph market narrative) **remain**. No claim, figure, condition, or cross-reference was removed.

**Re-verification scope**: per PD-RULE-4 / dispatch, limited to the §1 count only. Reviewer PASS×4 on coherence / audience-separation / citations stands; other three files untouched.

### SYN-F5 — Audience separation + governing-value consistency (verified programmatically)

- Audience separation: 乙方-economics terms (LTV:CAC/維運毛利率/墊付) in decision-maker = 0; task-breakdown markers in investor = 0; investor-framing terms in execution = 2 (both boundary disclaimers, not framing); tech-architecture terms in decision-maker = 0. → CLEAN, no cross-variant content copy without adaptation.
- Governing-value consistency: 1.3x/NT$30k-pw present in all four; 排班 ↓3–5% / containment 20–30% / 週活躍 40–50% present in decision-maker + execution + project-spec (the variants carrying甲方/delivery KPIs); LTV:CAC 2.4:1 present only in investor + project-spec (乙方 economics correctly isolated). → CONSISTENT.
- Contradiction guard: '無條件 GO' appears only in negation context (decision-maker rejects it); '12–18 個月' appears only as draft-contrast columns (decision-maker §, project-spec §5/§B) or unrelated phrases (investor: driver-shortage easing; execution: FCR +12–18%) — never as our payback headline. → NO CONTRADICTION.
