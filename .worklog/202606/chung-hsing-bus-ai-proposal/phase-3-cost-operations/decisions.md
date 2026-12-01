# Decisions — Phase 3: Parallel Group 2 (Financial / Operations)

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-04
Namespaces: Financial Analyst FIN-D*, Operations Planner OPS-D*.
Gate conditions inherited from PD-GATE-1: C1 (Q1 data-readiness), C2 (sponsorship per surface), C3 (排班 parallel-run).
Every decision traces findings -> references.
---
(Specialists append below.)

## FINANCIAL ANALYST — FIN-D* (appended 2026-06-04, Round 1)

- **FIN-D1 (Model "revenue" = engagement economics to 乙方, NOT farebox/TAM-sum)**: Modeled revenue = POC project fee (NT$200/250/300萬 price points) + post-落地 annual maintenance subscription. Rationale: binding input constraint + MA TAM = NT$100–150M/yr SERVICE market (MA-D, PD-CONTRA-1). Rejected: farebox revenue, five-topics-as-five-markets (would breach narrative coherence). Evidence: FIN-F2/F3. Downstream: financial model TAM input matches MA; no contradiction flag.
- **FIN-D2 (CONSERVATIVE scenario = HEADLINE; draft §5.1/§5.2 as CONTRAST)**: Three scenarios built with DIFFERENT assumption sets (conservative embeds C1 overrun 2.0–2.5x + thin price NT$200萬 + maintenance at 70–80% high end; base = expected effort + NT$250萬 + maintenance mid; optimistic = data clean 0.8–1.0x + NT$300萬 完整 + maintenance 48–60%). Headline = conservative per D3. Rationale: D3 + PS conservative stance. Evidence: FIN-F2/F4/F5. Rejected: same model with tweaked numbers (violates quality criterion).
- **FIN-D3 (基礎版 PRIMARY, 完整版 Q2-gated UPGRADE — financial proof of C1)**: 基礎版 modeled as primary engagement; 完整版 as Q2-gated. Rationale: FIN-F5 shows 完整版 at NT$300萬 commits proposer to ceiling with data-prep tail risk un-hedged; product-definition D10 + C1. Evidence: FIN-F5. Downstream: reflects gate condition C1 (overrun as primary risk → 完整版 stays Q2-gated).
- **FIN-D4 (Maintenance "60–80% of POC" claim DEFENSIBLE-but-relabeled)**: Accept draft 維運 NT$150–280萬/yr as the OPEX band, but RELABEL as "service+license bundle" not "software-maintenance %", because 60–80% exceeds SaaS norm 40–60% (FIN-R4). Net the FULL OPEX into client ROI (not one-time savings only), per dispatch task 3. Rationale: FIN-F4. Rejected: accepting 60–80% as a software-maintenance benchmark (would be unsourceable/misleading).
- **FIN-D5 (ROI as gate-contingent RANGE, never fixed payback)**: Express client ROI as a range contingent on Q1 baselines (X/Y/Z/W) + 達標才擴張 gate logic. Rationale: 回收期 NOT promised (PD ratified PS concern 2); firm baselines unsourceable (PS-R9) → fixed payback breaches web-search-mandate. Evidence: FIN-F6. Downstream: Risk Analyst + Report Synthesizer must carry ROI as range, not point.
- **FIN-D6 (Loaded labor rate PROVISIONAL → reconcile with Operations Round 2)**: NT$30k/pw (band 26–34k) is the Round-1 working rate (FIN-F1). Flagged for mandatory match with operations-plan.md headcount→cost in Round 2. Rationale: dispatch requires loaded rate + data-prep overrun + maintenance OPEX to MATCH between the two deliverables. No third round; residual delta → DONE_WITH_CONCERNS.

## OPERATIONS PLANNER — OPS-D* (appended 2026-06-04, Round 1)

- **OPS-D1 (Team = 2–3 FTE 基礎版 PRIMARY, derived from effort not headcount-first)**: Sized team bottom-up from TA §4.1 person-weeks (57 expected / 95 pessimistic) → 2–3 FTE core (flex 3–4 on overrun). Rationale: effort is the binding driver (PS-R7 data-prep >60%); headcount-first would risk over/under-staffing. Rejected: fixed 4–5 FTE team (over-provisions 基礎版, breaches buffer). Evidence: OPS-F1. Downstream: financial P&L uses loaded × 2–3 FTE × 12mo as 基礎版 labor spine.
- **OPS-D2 (完整版 路線 flex-up Q2-GATED, NOT signing-locked — upholds D10)**: 完整版 +1–2 FTE triggered ONLY on Q2 gate pass (data ≤1.5x + 排班/客服 KPI). Rationale: locking 完整版 at signing puts proposer at NT$300萬 ceiling with un-hedged data-prep tail risk. Rejected: draft §5.1 "建議推完整版" at signing (un-hedged). Evidence: OPS-F2, CONVERGES FIN-F5/FIN-D3 (independent margin proof). Downstream: version choice = Q2 gate decision (matches Financial's gate logic).
- **OPS-D3 (C2 sponsorship = PRE-SIGNING commercial term,補草案 §7 缺失)**: Each adoption surface (排班/客服/辦公室) requires a named 中興 sponsoring manager in 推動小組 charter + commercial terms BEFORE signing; no sponsor → that surface go-live held. Rationale: UX §4.3 + Gallup 2.1–8.8x (UX-R6); 45% resistance modal (UX-R5); draft §7 MISSES manager sponsorship. Rejected: treating sponsorship as 乙方 execution task (UX §4.3: must be 甲方 commitment). Evidence: OPS-F3. Downstream: Report Synthesizer must show C2 as CONDITIONAL GO term; Risk inherits.
- **OPS-D4 (Q1 data stop-loss = HARD gate, 3-tier rule)**: C1 operationalized as green/yellow/RED stop-loss; RED (>1.5x, >70–80萬) → RECYCLE scope-cut OR 模組降級資料治理優先 OR HOLD; Planning Director decides; team NOT expanded onto un-ready data. Rationale: data-base is critical-path single point (TA §1); soft checkpoint → double bleed in Q2 (TA §3). Rejected: soft checkpoint / push-through. Evidence: OPS-F3, FIN-F5 (overrun turns 基礎版 margin-negative — financial reinforcement of hard gate). Downstream: Risk register OR-1 spine.
- **OPS-D5 (Moat construction = operations responsibility, not marketing — Paranoid T1 defense)**: Delivery process deliberately builds 隱性知識萃取 depth (排班規則形式化 + cross-module know-how + 中興-specific schema/主鍵 + 知識庫語料) bound INTO 中興 assets to raise switch/self-build cost. Rationale: MA-R10 group self-build = highest-prob long-term threat (PD-CONTRA-1 item 4); moat people-dependent leaks at handoff (product-definition §6). Rejected: treating moat as a marketing claim (Market routed it to Operations as construction). Evidence: OPS-F4, §7. Downstream: Risk OR-4 monitoring; Financial recurring-revenue durability conservative (2–3yr, not perpetual).
- **OPS-D6 (Legal/regulatory = DEFAULT operating procedure)**: PDPA de-identify-before-analyze + least-privilege + purpose-limit + retention (OPS-R6); 勞基法 §34/§36 hard-coded as engine constraints + 合規率100% gate + union front-loaded to Q1 (OPS-R4/R5). Rationale: time-order violation = PDPA breach (TR-5); union consent legally required (§34 但書) AND adoption precondition (UX). Rejected: retrofit compliance (Technical §1 + TR-5 forbid). Evidence: OPS-F5. Downstream: Risk treats PDPA + 勞基法/工會 as independent coupled risks (product-definition §10).

## OPERATIONS PLANNER — OPS-D7 (ROUND 2 reconciliation with Financial, 2026-06-04)

- **OPS-D7 (Round-2 cost reconciliation — loaded multiplier delta RESOLVED + convergences logged)**: Read Financial's Round-1 block (FIN-F1..F7, FIN-D1..D6) from shared worklog.
  - **DELTA — loaded multiplier**: Operations plan §3.1 used **1.5x** (Internal estimate); Financial FIN-F1/FIN-D6 used **1.3x** (mid of FIN-R3 1.25–1.4x external benchmark) → **NT$30k/person-week**. **Resolution**: Financial's 1.3x is anchored to an EXTERNAL benchmark (FIN-R3 HiBob fully-burdened 1.25–1.4x), whereas my 1.5x was an internal estimate including richer 管銷/設備/培訓. Per web-search-mandate, the external-anchored figure is preferred for the SHARED financial model. **I defer to Financial's NT$30k/pw (band 26–34k) as the reconciled rate for financial-model.md.** My §3.1 per-role monthly bands (using 1.5x) are RETAINED in operations-plan.md as the conservative-upper operational planning view, but flagged: for cross-deliverable cost consistency, financial-model.md's NT$30k/pw governs. Net effect on 基礎版: my ~36–52萬/月 (1.5x) vs Financial's effective ~30–39萬/月 (1.3x on same 2–3 FTE) — both inside draft 基礎 170–200萬; the spread is the multiplier, not headcount disagreement.
  - **CONVERGENCE 1 — 完整版 Q2-gated**: OPS-D2 (effort/risk logic) and FIN-D3/FIN-F5 (margin-negative-under-overrun logic) independently reached "完整版 must stay Q2-gated." No conflict; mutually reinforcing.
  - **CONVERGENCE 2 — fixed-cost/labor dominance**: OPS-F6 and FIN-F2/F4 agree POC cost ≈ all labor; single risk driver = data-prep overrun effort; token not an OPEX driver (FIN-R6). No conflict.
  - **CONVERGENCE 3 — data-prep as probability-distributed effort (C1)**: OPS-D4 (hard stop-loss) and FIN-F5 (overrun turns margin negative) align; Financial models 1.0–2.5x as I requested.
  - **CONVERGENCE 4 — maintenance OPEX**: Financial FIN-F4/FIN-D4 accepts draft 150–280萬/yr but RELABELS as "service+license bundle" not software-maintenance %. My §8.2 落地 staffing (~1–2 FTE維運) is consistent with this; I adopt Financial's relabeling for the维運 line.
  - **RESIDUAL DELTA (minor, → DONE_WITH_CONCERNS)**: My operations-plan.md §3.1 displays 1.5x per-role bands; financial-model.md uses 1.3x/NT$30k-pw. Both are internally consistent and reconciled in intent (Financial's external-anchored rate governs the shared model). Flagged to Director: if a single multiplier must appear identically in both deliverables, Operations §3.1 should annotate "financial-model.md governs at 1.3x/NT$30k-pw" (already noted in this decision). No third round needed; no material conflict — the deltas are a multiplier-display difference, not a structural disagreement.

## FINANCIAL ANALYST — FIN-D* Round 2 (appended 2026-06-04, reconciled)

- **FIN-D7 (Round-2 reconciliation result — RECONCILED, one minor residual)**: All four MUST-MATCH assumptions reconciled with operations-plan.md. A1/A2: shared model adopts my 1.3x/NT$30k-pw (Ops OPS-D7 defers; external anchor FIN-R3 > internal estimate, web-search-mandate). A5: aligned to Ops 3-tier stop-loss bands (FIN-F8). A8: Ops adopts my "service+license bundle" relabel; ~1–2 FTE维运 staffing consistent. A11: DOWN-revised 35–45%→20–35% per Ops §8.2 maintenance staffing (FIN-F9). Rationale: Round-2 single-revision per protocol; convergences 1–4 (per OPS decisions) confirmed. Evidence: FIN-F8/F9, operations-plan.md §3.1/§4.3/§8.2/§8.2, OPS-D7. Downstream: financial-model.md §0/§3.3/§4/§11 + assumptions A1/A2/A5/A8/A11 updated; status banner → Round 2 RECONCILED.
- **FIN-D8 (Residual delta → DONE_WITH_CONCERNS for Director)**: Delta-1 (multiplier display layer) — financial-model.md uses 1.3x/NT$30k-pw throughout; operations-plan.md §3.1 displays 1.5x as conservative-upper operational view. Both internally consistent; intent aligned (Ops OPS-D7 confirms my external-anchored rate governs shared model). NOT a headcount disagreement. Escalated to Director: if a single multiplier must display identically across both deliverables, unify on 1.3x/NT$30k-pw (defensible external anchor) and Ops §3.1 annotates "financial-model.md governs." No third round (protocol cap reached). Symmetric with OPS RESIDUAL DELTA entry — both specialists flagged the same display-layer item identically. Evidence: §11.2, OPS-D7.

---

## PD-ARB-1 — ARBITRATION of Round-2 RESIDUAL DELTA-1 (loaded-rate display multiplier)

### Nature of the delta
NOT a substantive disagreement. Both files agree on headcount (基礎版 2-3 FTE core; 完整版 +1-2 Q2-gated) and on the 維運 150-280萬/yr band. They differ ONLY on which loaded-labor-rate multiplier to DISPLAY: financial-model.md uses 1.3x / NT$30k-per-person-week throughout; operations-plan.md §3.1 shows 1.5x as a conservative-upper operational view. Both are internally consistent; neither overturns any headline.

### Ruling: the externally-anchored 1.3x / NT$30k-pw GOVERNS as the primary display; the 1.5x operational-upper view is RETAINED in operations-plan.md §3.1 only as a labeled conservative-upper sensitivity, not as the headline rate.

### Rationale (evidence-based, not side-picking)
Per my boundary I do not choose one agent's number over another without evidence. Here the evidence is decisive and the agents already concur:
- 1.3x / NT$30k-pw is **externally anchored** to public salary sources (104 / Glassdoor / PayScale, FIN-R* + OPS rate refs) — web-search-mandate prizes the externally-sourced figure over an internal judgment multiplier.
- 1.5x is an internal conservative-upper operational view (no external anchor distinct from the same salary base — it is a loading judgment).
- Financial recommends unifying on 1.3x; Operations concurs via OPS-D7. There is no live dispute — only a display convention to settle.

### Disposition (no forced file edit; file-ownership respected)
- The SYNTHESIS layer (Report Synthesizer) and any cross-file headline MUST use 1.3x / NT$30k-pw as the governing labor rate so the two files reconcile numerically (narrative-coherence: report-quality-standard forbids two report sections showing different governing rates).
- operations-plan.md §3.1 may KEEP its 1.5x figure provided it is labeled "conservative-upper operational sensitivity (not the governing rate; governing rate = 1.3x/NT$30k-pw per PD-ARB-1)". This is a labeled dual-display, which is acceptable — both numbers are correct and consistent, and forcing Operations to rewrite a correctly-labeled sensitivity adds churn without changing any conclusion.
- I do NOT edit either deliverable (file-ownership). If the Report Synthesizer finds the §3.1 label insufficient at assembly time, it routes a REVISION request to the Operations Planner via me; the owning agent makes the change. No edit is required now.

### Downstream impact
Report Synthesizer cross-reference index pins governing rate = 1.3x/NT$30k-pw. Risk Analyst uses 1.3x as base, 1.5x as the labeled adverse-labor sensitivity within the proposer-side viability risk cluster (PD-RISK-NOTE-1 below).

---

## PD-RISK-NOTE-1 — NEW RISK DIMENSION for Risk Analyst + final report: PROPOSER-SIDE (乙方) VIABILITY RISK CLUSTER

The draft (R1 §7) analyzed only 甲方-side (中興) risks. Group 2 surfaced a 乙方-side (proposer) commercial-viability risk cluster the draft never considered. Recorded here so the Risk Analyst inherits it as a first-class risk category (not buried in cost notes):

1. **Thin/negative POC margin under condition C1**: at NT$200萬 price, 基礎版 base margin is ~10% (NT$20萬), below a 35% healthy floor; under a C1 data-prep overrun of 2.0-2.5x (+45~65萬), POC margin goes NEGATIVE (−5 to −45萬). Proposer profit then depends entirely on 2-3yr maintenance retention. [FIN-F*, financial-model.md]
2. **Maintenance margin down-revised**: Round-2 reconciliation moved maintenance margin 35-45% → 20-35% (維運 1-2 FTE ≈ 180-360萬/yr consumes the majority of the fee). Conservative 年維運毛利 50-85萬/yr; LTV 保守 95-165萬; **LTV:CAC conservative bound 2.4:1, BELOW the 3:1 health line**. [FIN-F*, OPS §8.2]
3. **Fee-compression sensitivity (SWITCHING COST RISK monetized)**: if a sophisticated 中興 CIO anchors on direct Optibus licensing, engagement fee compresses toward 120-170萬 → negative margin. This links the Market Analyst's axis-2 SWITCHING COST RISK directly to proposer solvency. [FIN-F*, MA axis-2]
4. **Working-capital exposure**: 30/30/20/20 milestones → max working-capital gap NT$90-130萬; proposer fronts ~150-235萬 before recovery. [FIN-F*]

Risk Analyst MUST treat this cluster as a distinct risk axis with probability/impact, alongside the 甲方-side risks (C1 data-readiness, C2 adoption, C3 prematurity, PDPA, 勞基法/工會, supplier lock-in, model drift) and the competitive risks (SWITCHING COST RISK, group self-build PD-CONTRA-1 item 4). The final feasibility verdict must reflect that this engagement can be feasible FOR 中興 while being commercially marginal FOR the proposer — these are two different feasibility questions and the report must not conflate them.
