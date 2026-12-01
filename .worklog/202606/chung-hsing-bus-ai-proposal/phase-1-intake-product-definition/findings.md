# Findings — Phase 1: Intake & Product Definition

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-03

## F1 — The "product" being evaluated is a B2B engagement/service offering, not a packaged software product
- Source: R1 §0.3 (角色定位: "AI 轉型陪跑夥伴（非系統商）"), §8 (合作模式與分工), R2 (proposal to a single named client).
- The deliverable is a one-year, milestone-paid consulting + data-engineering + model-development engagement for ONE named client (中興客運). R1 §0.3 explicitly positions it as "陪跑式導入" (accompanying transformation) not "交鑰匙工程" (turnkey engineering), and the memorable line is "我們不是賣系統，是幫中興建一條會自我進化的 AI 生產線".
- Therefore the offering is dominated by **service** (consulting, data engineering, training, ongoing ops), with embedded **software** components (排班/路線 optimization engines licensed and localized, LLM+RAG 客服 agent, 辦公室 tools). The five topics span both: 排班/客服/辦公室 ship working software; 路線 ships reports+models; 未來場景 ships a roadmap only.

## F2 — Market stage is mature on the buyer side, early-but-validated on the AI-adoption side
- Source: R1 §1.1 (industry drivers), §1.2 (international case studies), §1.3 (Taiwan context).
- The bus-transit industry itself is **mature** (established operators, regulated fares, slow capital cycles). But the specific thing being sold — AI Agent adoption in Taiwanese intercity/city bus operations — is **early adopter** stage domestically: R1 §1.3 cites only "智能客服試點" (pilots) and TDX open-data availability, not widespread production AI deployment among Taiwan bus operators. Internationally the pattern is validated (Optibus 1,000+ cities claimed, Via, 深圳巴士) but in Taiwan it is early.
- Net classification for analysis depth: **growth** is the most defensible single label — the technology is past the experimental phase internationally (proven engines exist, R1 §0.4 "成熟引擎在地化調校，不從零自研") but adoption among the target buyer segment (Taiwan bus operators) is still in the early-to-growth transition. "Growth" forces specialists to size a real-but-emerging market and validate adoption evidence, rather than treating it as either pure greenfield (early) or saturated (mature).

## F3 — Entry scenario from the PROPOSER's standpoint is "new idea / new-engagement validation," NOT roadmap or pivot
- Source: R2 (entry scenario judged from proposer standpoint — "a not-yet-pitched B2B engagement proposal with an existing detailed draft").
- Reasoning chain:
  - This is NOT **roadmap**: a roadmap scenario presupposes an existing, live product/engagement whose next iteration is being planned. Here there is no existing engagement with 中興客運 — the pitch has not yet been delivered. There is a detailed *draft document*, but a draft is not a shipped product.
  - This is NOT **pivot**: pivot presupposes an existing direction being changed. Nothing exists to pivot from.
  - It IS **new idea**: a not-yet-validated, not-yet-sold engagement concept. The existence of a detailed v1.0 draft (R1) makes it a *well-developed* new idea, but it is still pre-validation from the proposer's standpoint — the central question the user asks is "is this plan feasible, conservatively estimated?" which is exactly new-idea validation.
- Implication for strategic-thinking-patterns rule: the new-idea scenario triggers the **Working Backwards PR/FAQ** requirement for the Product Strategist (customer press release from 中興客運's perspective: problem solved, solution, target customer, one measurable outcome). This step is skipped only for roadmap/pivot, which this is not.

## F4 — Conservative stance has specific, identifiable optimism in the draft to challenge
- Source: R1 §3, §5, §6; R2 conservative directive.
- The draft's own §5.3 and §9.3 already concede the percentages are "國際同業導入後常見實證區間" and must be re-based on 中興's actual baseline. This is honest, but for a conservative *primary* estimate the specialists must go further: present a defensible low-end number as the headline, with the draft's original claim shown alongside for contrast (per R2). Identifiable optimism:
  - 排班工時 ↓70% is an outlier-high figure (it measures scheduler *labor hours*, not cost; even so 70% is aggressive vs. typical optimization-tool labor reductions).
  - 客服自動分流 ≥40%→60–70% conflates deflection with resolution; conservative case must separate "contained without human" from "first-response automation."
  - 回收期 12–18 個月 against POC 250萬 + 年維運 ~200萬 is optimistic given that maintenance (~150–280萬/yr) is itself 60–80% of POC — the payback math must net out recurring cost, not just one-time.
  - Maintenance = 60–80% of POC is a very high recurring burden; if accurate it materially changes the ROI story and must be stress-tested.

## F5 — Budget feasibility is the central honest question, and the draft already anticipates it
- Source: R1 §0.2 ("預算屬中小型專案規模，不可能五題全部做到生產級"), §5.1 (two-version cost table), R2 (must work within NT$200–300萬; re-scope rather than assume more budget).
- The draft's resolution is "five topics all covered, depth tiered" — 排班/客服 to trial-operations grade, 路線 to report+model, 辦公室 quick-win, 未來場景 blueprint only. This is the strategy the optimization must preserve unless evidence shows it wrong (R2). The honest test the specialists must run: does even this *tiered* scope fit NT$200–300萬/1yr? The draft's own §5.1 totals (基礎 ≈170–200, 完整 ≈265–300) leave almost no contingency buffer — a conservative estimate that adds realistic data-engineering overrun (the draft itself says data prep is 50–60% of effort, §2.1) could push the 完整版 over 300萬. This is the single highest-stakes finding for the intermediate gate.

## F6 — End-use constrains the deliverable shape
- Source: R2 (final report is foundation for a pitch deck to 中興客運 management; decision-maker variant must map to a slide narrative), R1 §9 (existing 18–22 page slide outline + narrative arc).
- The decision-maker report variant must map cleanly onto R1 §9's slide flow so the user can build slides directly. The investor variant maps to 中興's management as a capital/commitment decision (this is a B2B sell, so "investor" = the client's decision-makers committing budget). The execution variant maps to the joint AI 推動小組 (乙方 PM/engineering + 甲方 SME). This audience mapping must be carried through to the Report Synthesizer.

## F7 — Scope mode selection (per coordinator-cognitive-patterns)
- Source: R2 + coordinator-cognitive-patterns rule (New idea -> Expand; Roadmap -> Selective Expand; Pivot -> Reduce).
- The rule maps new idea -> **Expand**. BUT R2 imposes a hard budget ceiling (NT$200–300萬, work within it) and a conservative stance. A naive "Expand" (broaden assumptions, explore adjacent opportunities) conflicts with a fixed-budget, conservative re-estimation.
- Resolution: apply **Selective Expand**, documented with rationale in decisions.md. Justification: the entry scenario is new-idea (which biases toward Expand), but the binding constraints (fixed client budget as 甲方命題 + mandatory conservative stance) require constraining exploration to evidence-warranted areas rather than broadening assumptions. Expansion is permitted only where it strengthens the existing five-topic structure (e.g., 未來場景 adjacencies already in §3.5), not where it would inflate scope or cost. This is a documented deviation from the literal rule mapping, which the rule's Violation Determination explicitly permits when rationale is recorded.

---

## Product Strategist findings (first pass, Product Definition) — conservative re-estimation

Author: Product Strategist. Each finding traces to PS-R# references above and to the draft (R1). These drive the conservative headline figures and the DVF / 10x / strategic-pattern conclusions in `deliverables/product-definition.md`.

### PS-F1 — The conservative re-anchoring of all five headline benefit claims
Each draft claim is re-based to a defensible low-end primary figure with the draft figure shown for contrast (trace: F4, PS-R1..R6):

| 模組 | 草案樂觀值 (R1) | 保守頭條值 (PS, web-anchored) | 錨點 | 證偽條件 |
|---|---|---|---|---|
| AI 排班 | 排班工時↓70%；加班/空班成本↓10-20% | 排班作業工時↓30-40%；可量測營運/加班成本↓3-5% | PS-R1 (NLB 5% paid-time, 100% compliance), PS-R2 (overtime 15-30%) | POC 平行運行一個排班週期，成本基準線未降≥3% |
| AI 客服 | 自動分流≥40%→成熟60-70% | POC containment 20-40%（多數機器人帶）；deflection 另計、更低 | PS-R3, PS-R4 | Top-30 場景 containment <20%，或 recontact(24-72h) 偏高顯示「假性解決」 |
| AI 路線 | 效率↑5-15% | 載客/營運效率↑5%（低端）；報告交付為主，非系統 | PS-R5 (German ~11% upper) | 3-5 路線體檢後無≥3 條可執行且具正 ROI 的優化建議 |
| 辦公室效率 | 文書人時↓30-50% | 文件/行政任務時間↓20-25%（RCT 錨定）；會議時數「不保證下降」 | PS-R6 (M365 Copilot RCT) | 試點部門週活躍<60% 或抽樣計時未見≥20% 任務時間改善 |
| ROI | 回收期12-18 個月 | [客戶基準線未知 — 無法承諾]；以「達標才擴張」方法替代承諾 | PS-R9 (firm scale unavailable) | 取得中興實際年加班費/話務量/車隊數後試算，淨回收期>30 個月 |

- Key reframe: the draft's biggest single optimism — 排班工時↓70% — survives only as a *clerical-hours* claim on a small base; the *cost-relevant* anchor (NLB) is ~5% of paid operating time. Headline must lead with the cost figure (3-5%), not the clerical figure.
- Customer-service: separate **containment** (bot-resolved) from **deflection** (total contacts avoided) per F4 and PS-R3. The draft conflates them. Conservative POC headline = 20-40% containment.
- Office tools: the strongest RCT (PS-R6) found document time ↓ but **meeting time NOT reduced** — so the draft's "會議 Agent → 文書人時↓30-50%" must drop the meeting-hours promise and lead with 20-25% document/admin reduction.

### PS-F2 — DVF first-pass filter result
Scores (1-5), each evidence-backed (trace shown):
- **Desirability = 4/5** — Strong, verified demand pull. Driver shortage is quantified (PS-R8: 2,028 vacancies, 661 intercity) and 交通部 subsidises NT$7.3億/yr, so scheduling/efficiency value is concrete. International adoption (PS-R1, PS-R2, Optibus 1,000+ operators claim) confirms operators want this. Not 5/5 because 中興 itself has shown no stated procurement intent (this is a not-yet-pitched proposal, F3).
- **Viability = 3/5** — Defensible but pressured. The five-topics-tiered scope fits NT$200-300萬 only with near-zero contingency (F5: 完整版 ≈265-300萬), and data-prep dominates effort (PS-R7: >60%), the prime overrun risk. Milestone-payment + gate structure (R1 §8.2) contains 甲方 risk, which props viability up to 3; absence of buffer keeps it off 4.
- **Feasibility = 3/5** — Achievable with the "buy/localize mature engines, don't self-build" prior (R1 §0.4), de-risked by proven engines (PS-R1, PS-R5). Held to 3 (not 4) because feasibility is gated on client data readiness (PS-R7, PS-R9) which is unknown pre-工作坊 and historically the failure point (R1 §1.4 "失敗案例多死於資料餵不進去").
- No dimension scores 1/5 → no early-kill signal. The binding constraint is Viability's budget-buffer thinness, not desirability or technical possibility.

### PS-F3 — 10x Test result: differentiated by module, not uniform
The 10x question ("10x better than alternatives, or only 10%?") resolves differently per module, so a single verdict would be misleading:
- **vs. status quo (manual scheduling / human-only 客服 / experience-based routing)**: For AI 排班 and 路線, the result is **near-10x on a specific axis** — schedule-update turnaround 4 days→1 day (PS-R1, 4x) and the ability to compute near-optimal vs. merely-feasible solutions (combinatorial problem human cannot optimise, R1 §3.1). This is a capability the status quo cannot reach at any effort, so it clears the 10x bar on turnaround/solution-quality.
- **vs. direct alternatives (buying Optibus directly, hiring a system integrator, in-house IT)**: The offering is **only ~10-20% better** — same underlying engines (the offering localizes Optibus-class engines, not a proprietary 10x engine). The differentiation is the **資料底座 + 飛輪 + 陪跑** wrapper and the cross-module data reuse (R1 §2.3), not the algorithm. → **SWITCHING COST RISK applies on the direct-alternative axis**: a client could buy Optibus directly. The defensible counter is that 中興 lacks AI-ready data (PS-R7, R1 §1.4) and in-house capacity, so the wrapper is the value — but this must be argued, not assumed.
- Net: the proposal is 10x vs. doing nothing, ~10-20% vs. a sophisticated buyer's alternatives. Both must be stated; the SWITCHING COST RISK flag is mandatory on the second axis.

### PS-F4 — Regulatory complexity = MEDIUM (verging HIGH on one vector)
- **MEDIUM overall**: This is an internal B2B operations engagement, not a consumer fintech/health product. But two vectors raise it toward HIGH: (a) **個資法 (PDPA)** exposure from 票證/客服/差勤 personal data (R1 §7) requires de-identification, access control, retention policy; (b) **勞基法 + 工會** exposure on AI 排班 — 工時 (11-hour rest, weekly limits), 例假, and labor-relations sensitivity (R1 §3.1, §7) make scheduling a regulated, industrial-relations-sensitive domain, not a free optimization. Driver-shortage policy context (PS-R8) means scheduling changes intersect public subsidy and labor policy.
- Not HIGH overall because there is no medical-device/securities-license/government-weapons dimension; the regulated surfaces are data-privacy and labor-law, both manageable with standard controls (去識別化, human-in-the-loop approval, transparent rules). The 客服 LLM hallucination risk (PS-R3, <5% target) is a brand/quality risk, partly regulatory if it gives wrong refund/fare info.

### PS-F5 — Focus boundary candidates ("What This Product Is NOT") grounded in budget + evidence
At least three exclusions, each with an evidence/strategy reason (trace: F5, PS-R7, R1 §0.2, §3.3, §3.5):
1. **NOT a turnkey/black-box system sale** — reason: strategic positioning (R1 §0.3) AND structural (data-prep >60% of effort, PS-R7, means the value is the data foundation + 陪跑, not a shipped SKU).
2. **NOT production-grade deployment of all five topics within the POC** — reason: budget (F5; NT$200-300萬 cannot fund 5 production systems; 路線 ships report+model, 未來場景 ships a blueprint only, R1 §3.3 §3.5).
3. **NOT a proprietary/self-built optimization engine** — reason: cost + risk (R1 §0.4 mandates localizing mature engines; self-building blows the budget and adds model risk). This also bounds the 10x claim (PS-F3).
4. **NOT a driver-replacement or headcount-elimination program** — reason: labor-relations + adoption (R1 §3.1 §7 human-in-the-loop; PS-R8 driver shortage means the goal is to cope with scarcity, not cut drivers). Politically and operationally load-bearing.
5. **NOT a guaranteed-ROI / fixed-savings contract** — reason: firm baseline unknown (PS-R9); savings are measured against a POC baseline, not promised. Protects 乙方 from over-promising and aligns with milestone/gate model.
