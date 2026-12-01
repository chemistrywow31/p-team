# Decisions — Phase 4: Go-to-Market + Future Roadmap (parallel)

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-04
Namespaces: Marketing MKT-D*, Product Strategist pass-2 PSR-D*.
Inherited directives: PD-CONTRA-1 item 2 (DRT viability-unproven → roadmap), item 3 (algorithm-axis no-go → marketing),
PD-RISK-NOTE-1 (proposer viability — marketing pricing defense), PD-RULE-1/2 (figure conventions).
---
(Specialists append below.)

## PD-DISPATCH-4 — Marketing Strategist + Product Strategist pass-2 dispatched IN PARALLEL (deviation from diagram's sequential order, with rationale)

### Decision
Dispatch Marketing Strategist (go-to-market.md) and Product Strategist pass-2 (future-roadmap.md) in parallel, not sequentially. Both must return before Risk Analyst is dispatched.

### Rationale (first-principles dependency analysis, not reflexive diagram-following)
- They write DIFFERENT owned files (go-to-market.md vs future-roadmap.md) → no file-ownership conflict.
- future-roadmap.md depends on Group 1 + Group 2 + gate conditions C1-C3 (what gets built/validated when). It does NOT materially depend on go-to-market.md — GTM positioning/pricing does not change the build-and-validate sequence; the DRT viability caveat it must carry (PD-CONTRA-1 item 2) originates from the Market Analyst (MA-R7), already available.
- go-to-market.md depends on product-definition + market-analysis + financial-model (positioning, SWITCHING COST RISK, fee-compression defense). It does NOT need future-roadmap.md.
- Therefore the two are mutually independent; both depend only on the now-complete Groups 1-2. The CLAUDE.md pipeline diagram shows Marketing → PS-pass-2 as a default ordering, not a hard data dependency. prompt-engineering-patterns directs coordinators to dispatch independent tasks in the same message. Parallel is strictly better (same depth, less wall-clock, no re-dispatch).
- Risk Analyst remains the join point: it is dispatched only after BOTH return, inheriting all upstream (incl. PD-RISK-NOTE-1 proposer-side cluster, PD-CONTRA-1 items, C1-C3).

### Falsification
If the Product Strategist pass-2 return shows the roadmap's strategic inflection points genuinely required GTM channel/pricing decisions (e.g., a launch-sequence inflection driven by sales-cycle timing in go-to-market.md), I would re-evaluate and, if needed, run a short reconciliation relay. Current evidence does not support that dependency.

---

## PRODUCT STRATEGIST pass-2 — PSR-D* (Future Roadmap decisions, appended 2026-06-04)

> All trace findings PSR-F* -> references PSR-R* + upstream IDs. Owned deliverable: deliverables/future-roadmap.md only (did NOT touch go-to-market.md — Marketing Strategist concurrent).

- **PSR-D1 (Roadmap structured as gate+inflection, NOT a timeline)** — Decision: present Phase 2+ as five independent go/no-go inflections each gated on distinct prior-phase evidence, with arrows = conditional dependency (not time commitment). Rationale: 3 binding constraints (unverified preconditions, draft §3.5 self-labeled as blueprint, D3 conservative stance). Rejected: reproducing draft §3.5's 1–5yr timeline (would breach D3 + over-promise). Evidence: PSR-F1. Downstream: Report Synthesizer must not render a committed 5yr growth roadmap (§0/§7).

- **PSR-D2 (Single root falsification = C1 red voids the whole flywheel)** — Decision: make C1 data-readiness the document-level falsification — if Q1 lands RED (>1.5x, >70–80萬), the entire Phase 2+ flywheel premise is void because every scenario reuses the one-time data investment. Rationale: §1 asset-reuse matrix shows OD model / knowledge base / scheduling engine are all built in POC; no data base = no future scenario. Rejected: treating each scenario's risk as independent (they share the C1 root). Evidence: PSR-F2, technical §3.2. Downstream: Risk Analyst spine; ties roadmap viability to the same C1 the gate verdict hangs on.

- **PSR-D3 (DRT labeled viability-unproven adjacency — PD-CONTRA-1 item 2 EXECUTED)** — Decision: tier DRT (拐點 B) as a viability-unproven adjacency, default-NOT-pursued, gated on a DOUBLE threshold (a density-sweet-spot corridor in 中興's OD model AND a cost model beating fixed-route per trip). Rationale: MA-R7 (Singapore not cost-effective) + PSR-R3 (DRT per-passenger cost typically higher; cost-effective only at low density; Milton Keynes counterexample proves conditional viability). Rejected: presenting DRT as an assured next phase (draft §3.5 omitted MA-R7). Evidence: PSR-F3, MA-R7, PSR-R3. Downstream: Risk register substitute/viability caveat; forbids pitching DRT as 中興's committed next step.

- **PSR-D4 (POC→landing honest dual-viability: 甲方 GO ≠ 乙方 profitable)** — Decision: split the POC→landing inflection into 甲方 GO conditions (L1 conservative KPI + L2 Q1-baseline economic inequality + L3 OPEX-bundling acceptance) and a separate honest disclosure of proposer economics (POC conservative margin NEGATIVE; maintenance margin 20–35%; LTV:CAC 2.4–5:1; durability 2–3yr; 150–235萬 working-capital front). Rationale: PD-RISK-NOTE-1 mandates not conflating the two feasibility questions. Rejected: presenting landing expansion as the proposer's assured revenue. Evidence: PSR-F4, financial §2.2/§4/§6, PD-RISK-NOTE-1. Downstream: Risk verdict must keep the two separate; Report audience-separation (investor sees proposer marginality, 中興 sees risk-capping).

- **PSR-D5 (Moat-defense acceleration inflection on T1 signal)** — Decision: define a time-sensitive inflection — IF 中興's group (MA-R10) sets up shared IT/data within the 2–3yr decay window THEN accelerate 隱性知識萃取 binding + group-internal reference expansion + raise switch cost. Rationale: moat composite 0.40 decaying (MA §2.3); T1 highest-prob long-term threat; proposer recovery needs ≥2yr retention (financial §4) so moat must be built in the first 2 years. Rejected: treating moat construction as optional post-landing polish. Evidence: PSR-F5, MA §2.3, MA-R10, OPS-D5. Downstream: Risk couples moat-underbuilt + group self-build as proposer-solvency risk; Marketing GTM extends to group-internal reference race.

- **PSR-D6 (Inflection priority by viability+reuse, not draft's time order; Focus-as-Subtraction)** — Decision: pursue A (predictive ops) + D (energy scheduling) in early landing; defer B/C/E; exclude 100x cross-operator (product-definition §8 OUT). Rationale: A/D have strongest reuse + highest viability; B viability-unproven (MA-R7/PSR-R3), C/E depend on external maturity (PSR-R2 autonomous 2029+), 100x needs lakehouse re-architecture (technical §6 OUT). Rejected: following draft §3.5's "DRT then MaaS" sequence (would steer resources to unproven-viability scenarios). Evidence: PSR-F6, §1 matrix, §4. Downstream: Report vision narrative must tier near-term-deliverable (A/D) / long-term-optional (B/C/E) / excluded (100x); reinforces Selective Expand pipeline-wide.

### Self-Critique (5-check) result
Evidence: every scenario traces to draft §3.5 + §1 asset mapping; forward-looking claims cited PSR-R1/R2/R3 (dated); no [UNVERIFIED] remains. Position: each scenario takes a clear 追求/預設不追求/俟證據 stance with evidence. Counterexample: each Inversion Check addresses the strongest counter (DRT viable IF low-density corridors; moat window extends IF data dirtier). Completeness: all 4 task-scope items + Focus-as-Subtraction + gate continuity (C1/C2/C3 + Q2/Q3/Q4) covered. Failure mode: skim-risk of reading §4 as a sequence — mitigated structurally by §0 read-the-roadmap + viability-ordered priority table. No contradiction with upstream deliverables found (§7 consistency check).

---

## MARKETING STRATEGIST — MKT-D* (Go-to-Market decisions, appended 2026-06-04)

> All trace findings MKT-F* -> references MKT-R* + upstream IDs. Owned deliverable: deliverables/go-to-market.md only (did NOT touch future-roadmap.md — Product Strategist pass-2 concurrent).

- **MKT-D1 (定位鎖定資料治理+陪跑+風險封頂；演算法軸線硬性禁區)** — Decision: April Dunford 類別 = 「企業 AI 轉型陪跑服務」（非「AI 排班軟體/運輸引擎」）；定位站資料治理+陪跑+風險封頂軸；明列演算法軸線禁區（禁「我們 AI 更強」類宣稱）。Rationale: MA §2.6 Axis-2 僅 10-20% 且收窄、落入軟體類別必輸於 Optibus/Via（§2.5 左上）；MKT-R3 提供白空間外部佐證。Rejected: 演算法強度定位（PD-CONTRA-1 item 3 硬約束；CIO 可拆穿→ SWITCHING COST RISK 致命分支）。Evidence: MKT-F1/F2 ← MKT-R3/R4、MA §2.5/§2.6、product-def §6/§11。Downstream: 禁區為 Report Synthesizer 逐頁品檢硬約束；Risk Analyst 把定位賭注失敗列為與 SWITCHING COST RISK 同源。

- **MKT-D2 (提案以 Challenger de-risk 框架；兩顆 CIO 地雷各配彈藥)** — Decision: 敘事弧（draft §9）× PR/FAQ（product-def §5）對映；真實對手定錨 no-decision（非 Optibus）。地雷一（為何不買 Optibus）正解=誠實承認演算法同級+主打資料治理封裝；地雷二（無回收期）正解=把「無固定回收」轉化為買方保護（達標才付款=JOLT）。Rationale: MKT-R4（40-60% 流失於 no-decision、JOLT）；financial §5.2（固定回收期不可防禦）。Rejected: 給固定 12-18 月回收期（PS-R9 基準線不可得，違 web-search-mandate）。Evidence: MKT-F1/F3 ← MKT-R1/R4、financial §5.2、product-def §5。Downstream: 售前工作坊=地雷一證據生成器；CONDITIONAL GO C1（Q1 資料品質）亦為提案可信度存活條件。

- **MKT-D3 (fee compression 防禦以總價值競爭；floor ~180 萬；利潤重心移維運)** — Decision: 拒絕 headline 工程費比價；三層封裝價值（L1/L2/L3）貨幣化；floor price ~180 萬（成本），CIO 施壓跌破時正解=資料盤點 Phase 0 另計 + 利潤重心移維運訂閱，非接受負毛利。Rationale: financial §7.2（fee 壓向 120-170 萬即負毛利）；MKT-R2（value-based pricing 降感知風險防禦價格）。Rejected: 逐項報價拆解（CIO 要求；資料底座是共用地基，拆開誘導砍工程）。Evidence: MKT-F4 ← MKT-R2、financial §7/§4/§6.2、MA §2.6。Downstream: 維運綁定從財務假設升級為談判不可讓步項；Risk Analyst 把 fee compression 列財務+競爭耦合風險。

- **MKT-D4 (12 月模型改寫為單帳戶里程碑+維運投影；啟動=phased POC+gated expansion)** — Decision: 偏離 go-to-market 技能「月新增/流失/MRR 用戶表」，改以「銷售週期里程碑 + POC 季度交付 + 維運經常性收入啟動」呈現；啟動=phased POC + gated expansion（非 soft/beta/public）；速度校準=中速閘門驅動。Rationale: market-analysis SOM Year 1 = 1 案——多客戶漏斗不適用，捏造漏斗會與 market-analysis 矛盾；12 月現金流對齊 financial §6.1。Rejected: 套用技能標準用戶成長表（與單客戶 SOM 矛盾，捏造不存在 traction）。Evidence: MKT-F3/F5 ← MKT-R1、market-analysis §1.2、financial §6.1/§2.2。Downstream: Report Synthesizer 投資人報告禁 SaaS 包裝；建議 Planning Director CONDITIONAL GO 新增售前驗證「確認中興守門人非具自建量能之 CIO/集團 IT」。

- **MKT-D5 (定位賭注證偽條件明示，dispatch D3 強制)** — Decision: 明示 GTM 定位賭注 = 「中興缺資料就緒度與內部 AI 量能」；證偽條件 = Q1/售前發現中興資料已就緒且買方具自建量能 → 競爭(Axis-2→0)+財務(fee→負)+提案(地雷一失據)三維同時崩解；緩解=售前 Phase 0 先驗證前提，證實乾淨則及早調整定位或退出。Rationale: dispatch 任務 5 強制；product-def §6 Inversion、MA 證偽條件 b、financial §7 Second-Order 三方同指。Evidence: MKT-F6 ← product-def §3/§6 Inversion、MA T1/T2、financial §7。Downstream: Risk Analyst 把「資料就緒度雙向風險帶」（C1 太亂 vs 定位證偽太乾淨）設為與 C1 並列最高權重；確立 Q1 為全案三維共振單一最高槓桿證據節點。

### Self-Critique (5-check) result
Evidence: every claim traces to MKT-R1-R4 (all dated 2026-06-04) or upstream-by-ID; CAC NT$15-40萬 labeled Internal-estimate (financial §4); no [UNVERIFIED] remains. Position: every section has explicit 裁決 with external framing + falsification; no forbidden hedging. Counterexample: strongest counter (positioning bet fails if 中興 data clean / buyer self-sufficient CIO) addressed head-on in §6.4 falsification + §1 Inversion + §6 two-directional risk band. Completeness: all 5 dispatch task-scope items + April Dunford 5 steps + universal-analysis-discipline (6 sections × Inversion+Second-Order ≥3 sentences) covered. Failure mode: 12-month model deviation from skill's user-funnel table — justified (SOM=1 case) and kept consistent with financial §6.1 rather than fabricating funnel; deviation documented (MKT-D4). No contradiction with upstream deliverables found (§7 consistency check).

## PD-RULE-3 — Marketing's recommended condition ADOPTED as C4, and condition set RESTRUCTURED into two tiers

### Ruling: ADOPT as C4 (not folded, not rejected). Restructure the CONDITIONAL GO condition set into PRE-SIGNING vs IN-ENGAGEMENT tiers.

### C4 (new) — PRE-SIGNING due diligence on the real gatekeeper
"售前盡職調查確認中興真正守門人非具自建量能之 CIO / 集團 IT" — Before the proposer commits to the engagement (pre-signing), confirm that 中興's actual decision gatekeeper is the operations/finance layer (the buyer the whole pitch is built for), NOT a CIO or 中興巴士集團 IT function with in-house build capacity.
- **Verification criterion**: a pre-signing discovery conversation / org-mapping establishes the gatekeeper identity and self-build posture. FALSIFIED if the true gatekeeper is a self-sufficient CIO/group-IT → the GTM differentiation, the pricing defense, AND the moat thesis collapse simultaneously (Marketing's positioning-bet falsification), and the proposer should NOT sign at the NT$200-300萬 envelope without re-scoping to a data-audit-only Phase 0.

### Why ADOPT (not fold, not reject)
- Not folded into C1: C1 is about whether 中興's DATA is ready (in-engagement, measured in Q1). C4 is about WHO buys and whether they could build it themselves (a market/competitive premise, established pre-signing). Different object, different timing — folding would blur a real distinction.
- Not rejected: Marketing showed all its defenses share this single premise (MKT-F*), and the Market Analyst independently named group self-build the highest-probability long-term threat (MA-R10, PD-CONTRA-1 item 4). The premise is load-bearing for the proposer-side viability cluster (PD-RISK-NOTE-1). A condition that, if false, collapses three analyses at once is exactly what a gate condition is for.

### Condition set restructured (two tiers — this structure carries into the Risk verdict and final report)
- **PRE-SIGNING conditions (proposer must clear BEFORE committing):**
  - C4 — gatekeeper due diligence (this ruling).
  - [Implicit] floor price ~180萬 respected (Marketing MKT-D*; below it → Phase-0 data-audit separate billing, not negative-margin acceptance).
- **IN-ENGAGEMENT conditions (gated DURING execution, 達標才擴張):**
  - C1 — Q1 資料品質報告通過 (首要; Technical+UX root cause).
  - C2 — named sponsoring manager/SME per surface in 推動小組 charter + commercial terms (note: C2 is documented in commercial terms PRE-SIGNING but VERIFIED per-surface in-engagement; it spans the boundary — treat as in-engagement with a pre-signing contractual hook).
  - C3 — 排班 parallel-run ≥1 full cycle before any go-live.

### Note on the two-directional data-readiness risk band (Marketing MKT-F* + TA)
Marketing surfaced that data-readiness is a TWO-SIDED risk: too dirty → C1 cost overrun (Technical); too clean → differentiation collapse (the buyer could self-serve, C4 falsified). The Risk Analyst must model BOTH tails of this band, not just the overrun tail. Recorded for the Risk package.

---

## PD-PROCESS-NOTE-1 — Concurrent-worklog-append race (LOG for Process Reviewer; NOT fixed mid-flight)

### Observation
During the Phase-4 parallel dispatch (Marketing + PS-pass-2 writing the SHARED phase-4 worklog files concurrently), the Marketing Strategist hit two Edit failures on stale anchors (the file changed under it between read and edit because PSR was appending simultaneously). Both were recovered by re-read-and-retry; integrity check confirms NO data loss (headers intact, all PSR-* and MKT-* entries present, single append-marker per file). Marketing recommends per-agent worklog sub-files or serialized appends for future parallel groups.

### Decision: LOG for Process Reviewer; do NOT change the mechanism mid-flight.
- Rationale: the remaining pipeline is SOLO dispatches (Risk Analyst → Report Synthesizer → Report Reviewer → Process Reviewer) — no further concurrent shared-file writes will occur, so the race cannot recur in this project. Changing the worklog mechanism now adds risk for zero remaining benefit.
- The recommendation (per-agent worklog sub-files OR coordinator-serialized appends for parallel groups) is a valid PROCESS improvement for FUTURE projects with parallel groups (Group 1 had 3 concurrent writers and did NOT report a race — likely timing luck, which strengthens the case). Routed to the Process Reviewer retrospective as a concrete, evidence-backed finding (two Edit failures, Phase 4, Marketing return).
- This is informational, not a defect in any deliverable — no REVISION required.
