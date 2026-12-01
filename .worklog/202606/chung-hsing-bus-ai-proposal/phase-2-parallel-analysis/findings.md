# Findings — Phase 2: Parallel Group 1 (Market / UX / Technical)

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-04
Namespaces: Market Analyst MA-F*, UX Strategist UX-F*, Technical Architect TA-F*.
Every finding must cite at least one reference entry (MA-R*/UX-R*/TA-R*/PS-R*/R1..R3).

---
(Specialists append below.)

---

## UX Strategist findings (Parallel Group 1) — conservative adoption-feasibility

Author: UX Strategist. Product type = service (B2B); primary users = 中興 internal staff under human-in-the-loop; riders are secondary. Each finding traces to UX-R#/PS-R#/R1.

### UX-F1 — The dominant UX risk is organizational adoption, not interface usability
- Source: UX-R1 (WalkMe >50% abandon), UX-R5 (Kyndryl 45% CEOs report resistance), UX-R6 (Gallup manager-support), R1 §7.
- For staff-facing AI tools the failure point is not screen design — it is sustained adoption. >50% of enterprise AI users revert to manual work (UX-R1) and 45% of CEOs report employees resistant/hostile (UX-R5). The 7-dimension scores must therefore weight Usability/Emotional/Performance-perception (adoption-determining) above Visual/IA/Accessibility (polish). A high interface score with low adoption = failed UX in this context.

### UX-F2 — Containment 20-40% on LINE Top-30 with "不確定就轉真人" is REALISTIC for a POC (verdict: achievable)
- Source: UX-R2 (most bots 20-40% containment, verbatim), PS-R3, PS-R4, R1 §3.2.
- The product-definition §9 conservative band (20-40% containment) is exactly the "beginner/most-bots" band (UX-R2). A Top-30-scenario LINE bot with RAG + tool-calling on bounded, high-repetition queries (班次/票價/路線 — PS-R4 high-repetition share) can hit the LOWER end (20-25%) with high confidence; the upper end (40%) requires a clean knowledge base and well-tuned escalation. The "不確定就轉真人" guardrail intentionally CAPS containment (trades resolution for safety) — so 20-40% is the right design target, not a stretch. Achievability is gated on knowledge-base quality (the Q1 數位化 work), not on the conversational model.
- Conservative refinement: headline the 20-30% sub-band for the POC, with 40% as the "clean-KB upper case." Anything claiming >40% POC containment on a safety-capped channel is over-optimistic.

### UX-F3 — Hallucinated 退改票/票價 answers are the CSAT-cratering failure mode; bad handoff is second
- Source: UX-R4 (Forrester: 1/3 brands erode trust; CSAT -8-15 pts on failure), UX-R3 (post-handover FCR +12-18% with summary; 72% want to know it's AI), R1 §3.2, §7, PS-R3 (<5% hallucination target).
- Two rider-facing UX failure modes dominate: (a) a hallucinated transaction-class answer (wrong refund rule, wrong fare) — Forrester sizes the hit at CSAT -8-15 pts (UX-R4); (b) a context-less human handoff forcing the rider to repeat themselves — UX-R3 shows context summaries move post-handover FCR +12-18%. The draft's design (answer-with-source, knowledge-domain limiting, transfer-with-summary, 100% human spot-check in POC) directly addresses both. Conclusion: the guardrails are correctly specified; the residual risk is execution discipline (KB accuracy + summary completeness), not design gaps.

### UX-F4 — 辦公室 週活躍 ≥60% is ABOVE the enterprise base rate — a stretch target, not a default
- Source: UX-R1 (>50% abandon, 37% non-use), UX-R6 (only 28% strongly agree manager supports AI; 2.1x weekly use when supported), PS-R6 (M365 Copilot RCT), R1 §3.4.
- The draft's "週活躍 ≥60%" Q1 gate sits ABOVE the observed enterprise reality where >50% abandon tools (UX-R1). It is achievable but ONLY under conditions the draft's mitigations must guarantee: manager-sponsored rollout (Gallup: 2.1x weekly use, UX-R6), narrow high-value use cases (RAG over internal SOP — a strong fit per PS-R6 document-task gains), and seed users. Conservative reframe: present 40-50% sustained weekly active as the conservative headline, ≥60% as the well-executed upper case. A 1-2 部門 pilot makes ≥60% more reachable (small, self-selected cohort) than a full rollout would.

### UX-F5 — 排班員 adoption hinges on role-preservation framing, not tool quality
- Source: UX-R5 (45% resistance; 14% pacesetters 29% less fear), UX-R6 (44% non-users believe AI can't help their work), R1 §3.1 (human-in-loop, 規則透明化), §7-4 (NOT headcount elimination).
- The 排班員's adoption blocker is existential (fear the AI erodes their expertise/role), not functional. Evidence: 44% of non-users believe AI can't help their specific work (UX-R6) and 45% baseline resistance (UX-R5). The human-in-the-loop design (AI proposes / scheduler approves, 駕駛偏好 in the objective function, 規則透明化) is the correct structural mitigation because it reframes the 排班員 from "replaced" to "elevated to decision-maker." This must be lived in the rollout (scheduler co-designs constraints, gets credit for the accepted roster), not just stated. The "用更少人撐住服務" framing (driver shortage, PS-R8) is the honest non-headcount-cut story that defuses the existential fear.

### UX-F6 — JTBD: the two highest-stakes surfaces resolve on emotional/social jobs, where the AI must protect, not threaten, identity
- Source: ux-evaluation skill Step 2, UX-R5, UX-R6, R1 §3.1, §3.2.
- 排班員 — Functional job: "produce a compliant, accepted roster fast." Social job: "be seen as the indispensable expert who keeps the depot running." Emotional job: "feel in control and trusted, not surveilled or deskilled." Current (manual) satisfaction: Functional 2/5 (slow, only feasible solutions), Social 4/5 (high — they ARE the expert today), Emotional 3/5. The AI raises Functional to ~4/5 but THREATENS Social/Emotional — adoption fails if the design lowers their Social/Emotional jobs. Human-in-loop + 規則透明化 + credit-for-approval keeps Social/Emotional ≥ current.
- 客服專員 — Functional job: "resolve rider issues correctly and fast." Social job: "be the trusted human who handles the hard cases." Emotional job: "feel protected from blame for AI mistakes." Current satisfaction: Functional 3/5, Social 3/5, Emotional 2/5 (peak overload, night gaps). The AI raises Functional (deflects repetitive load, 24/7) and Emotional (less peak stress) IF the "不確定就轉真人 + 附摘要" design protects them from inheriting AI errors blind. Adoption fails if reps are handed broken AI conversations without context (UX-R3) or blamed for hallucinations.

### UX-F7 — Switching cost (internal adoption friction), not external lock-in, is the binding UX barrier
- Source: ux-evaluation Step 5, UX-R1, UX-R5, R1 §3.1, §3.4.
- Because users are internal staff (not external buyers), "switching cost" = friction to change established work habits. Learning curve is LOW for 辦公室 RAG/客服 (LINE is familiar, natural-language) but HIGH for 排班 (workflow change + trust transfer to a constraint engine). Social friction is HIGH for 排班 (union/peer dynamics, UX-R5) and LOW-MEDIUM for 辦公室. The binding barrier is habit + identity (排班員 trusting an engine's roster), addressed by parallel-run (AI vs human, R1 §3.1) so the scheduler sees the AI match/beat their own work before relying on it — this is the single most important adoption mechanic in the engagement.

---

## Technical Architect findings (Parallel Group 1) — conservative technical-feasibility

Author: Technical Architect. Product type = service-dominant hybrid (consulting + data engineering + localized COTS engines); core technical asset = the shared 資料底座 + four localized application modules. Buy/localize prior binding (PD §6/§7-3). De-identification = default architecture (PD §10). Each finding traces to TA-R#/PS-R#/PD/R1.

### TA-F1 — No module's core algorithm is novel; every engine is at TRL 8-9 as a problem class — technical risk is NOT algorithmic
- Source: TA-R3 (Optibus mature COTS), TA-R4 (OR-Tools production-grade), TA-R5 (scheduling NP-hard but standard solution methods exist), TA-R6/TA-R7 (LLM+RAG mature), PS-R1, PS-R5, PS-R6, PD §6 軸一/軸二.
- Every core technology is operational-grade off-the-shelf: OR scheduling (Optibus deployed 1,000+ operators per PS-R2; OR-Tools CP-SAT gold-medal solver per TA-R4), LLM+RAG customer service (commodity per TA-R6/R7), OD estimation + simulation (established academic + commercial practice per PS-R5), RAG office assistant (M365 Copilot RCT-validated per PS-R6). TRL is 8-9 for all four. This DIRECTLY confirms PD §6 軸二 (algorithmic advantage ≈ 10-20%, not 10x) and §7-3 (self-built engine is OUT). The binding technical risk is therefore NOT "can the algorithm work" — it is "can 中興's data feed the algorithm" (TA-F5) and "can the 中興-specific constraints/knowledge be modeled" (TA-F2).

### TA-F2 — 排班 constraint-modeling (隱性規則萃取), not solver choice, is the dominant 排班 effort and risk
- Source: TA-R5 (solution quality sensitive to constraint encoding), R1 §3.1 (規則形式化 = 最花工的隱性知識萃取), PD §10 (勞基法+工會 constraints), UX-F5/UX-F7 (排班員 trust transfer is the binding adoption barrier).
- The scheduling problem class is solved (TA-R5), but every operator's value depends on correctly encoding ITS 法規 (工時11小時休息/例假/單日上限) + 工會協約 + 駕駛資格矩陣 + 駕駛偏好 into the objective/constraints. This is iterative, interview-driven, and the single largest 排班 work item (R1 §3.1 self-identifies it as "最花工"). It also couples to adoption (UX-F5: scheduler must co-design constraints to trust the output). Conservative consequence: the 排班 effort range must be wide and skewed pessimistic because constraint discovery uncovers exceptions late; commercial-vs-open-source solver choice (TA-F-buildbuy) is a SECOND-order cost next to this.

### TA-F3 — 路線 OD-estimation is STRUCTURALLY EASIER for an intercity operator than the urban-bus default assumption
- Source: TA-R2 (公路客運 4-digit = 里程計費 = mandatory both-tap → ~100% OD vs ~70-80% single-tap urban), PS-R5 (route gains 5-11%), R1 §3.3, PD §8.
- Key correction to a naive read: 路線 OD reconstruction is the technical heart of the 路線 module, and the draft worries about OD 推估 difficulty. But TA-R2 establishes that 公路客運/國道 (中興's segment) uses 里程計費, which REQUIRES both boarding AND alighting taps — yielding ~100%-accuracy true OD, far better than the ~70-80% inferred accuracy on single-tap urban flat-fare buses. IF 中興 operates distance-based-fare routes and can export the alighting-tap field, the 路線 module's data input is unusually clean and the OD model is lower-risk than the draft implies. This is a genuine technical TAILWIND, conditional on verification at Q1. (Caveat: if 中興 runs flat-fare 市區 routes, the ~70-80% inference case applies and the model is noisier.)

### TA-F4 — TDX external data is genuinely AI-Ready and near-free; the risk is 100% on 中興 INTERNAL data
- Source: TA-R1 (TDX free, ~20k calls/day, OAuth2, covers routes/stops/schedules/real-time), R1 §1.3, PD §2.2 (AI-Ready 5 criteria), PS-R7.
- The data foundation splits into two halves with opposite risk profiles. EXTERNAL substrate (TDX 公車動態/站牌/班表, plus 人口/土地使用/POI open data) is API-accessible, free, auto-updatable — it MEETS the AI-Ready bar (可取得/可更新) out of the box (TA-R1). INTERNAL operational data (票證刷卡明細, 車機GPS軌跡, 歷史班表, 差勤/請假/加班, 客服紀錄, 內部文件) is where every AI-Ready criterion is at risk: 可取得 (散落 Excel / 無 API?), 可關聯 (一致主鍵 across 駕駛/車輛/路線/班次/票證?), 可信賴 (缺值/異常?), 可治理 (個資去識別化). The draft's "TDX 已備" claim is TRUE but addresses the EASY half; it does not de-risk the HARD half. This sharpens the data-readiness verdict (TA-F5): the overrun risk lives entirely in 中興 internal source-system extraction and 串接.

### TA-F5 — DATA-READINESS is the single highest-stakes technical risk; the 資料底座 budget line (45/55萬) is the most likely overrun, and a HIGH-probability adverse case can breach it
- Source: PS-R7 (data prep >60% ML effort), PD §2.2 (AI-Ready 5 criteria), PD Falsification Condition, TA-R1/TA-R2 (external easy, internal at risk), R1 §2.1 (低估資料整理工作量 = the named trap), UX-F2 (客服 containment gated on KB quality), UX-F4 (辦公室 active-use gated on KB), §5.1.
- Independent assessment of the AI-Ready bar (PD §2.2) against a typical Taiwan bus operator's data: (1) 可取得 — 票證明細 often sits with the 票證公司 (悠遊卡/一卡通) or a legacy AVL/票務 vendor, exported as periodic flat files, NOT a live API; 差勤/班表 frequently in Excel + a legacy HR/排班 system. (2) 可關聯 — the make-or-break: a consistent join key linking 駕駛 ↔ 車輛 ↔ 路線 ↔ 班次 ↔ 票證刷卡 is the norm to be ABSENT in operators that grew system-by-system; building/repairing it is open-ended. (3) 可信賴 — 缺值/異常 in GPS (gaps, drift) and 差勤 (manual entry) is expected. (4) 可治理 — 票證/客服/差勤 carry personal data → de-identification + 最小權限 must be built BEFORE analysis (PD §10), adding pipeline work. Conservative quantification: the 資料底座 line (基礎 45萬 / 完整 55萬) assumes a "moderately messy but extractable + joinable" baseline. If the join-key is absent across ≥2 core entities, OR ≥1 core source (票證 or 差勤) has no clean export path and requires vendor-mediated extraction or manual reconstruction, data-foundation effort can rise 1.5-2.5x → 70-110萬+, directly breaching the line and cascading into 排班/客服/路線 schedule slip. This is the realistic-overrun PRIMARY case (per dispatch D3), and it is exactly PD's document-level Falsification Condition made concrete at the engineering layer. It is corroborated cross-dimension by UX-F2 (containment gated on KB) and UX-F4 (週活躍 gated on KB) — the same root cause (internal data/KB readiness) is the binding constraint for THREE modules.

### TA-F6 — LLM token cost is a small controllable variable line; it is NOT a budget risk — KB curation + dialogue QA is
- Source: TA-R6 (GPT-4.1 $2/$8 per M tokens, caching 50% off), TA-R7 (KB ingestion underestimated; platform layer cheap), PS-R3 (人工抽檢), §5.1 (客服 basic 35萬).
- Order-of-magnitude POC token budget: a LINE 客服 POC at, say, a few thousand conversations/month, ~2-5k tokens/conversation round-trip with RAG context, at GPT-4.1 rates (TA-R6) with prefix caching, lands in the low hundreds of US$/month — a trivial fraction of the 客服 35萬 line. The dominant 客服 cost is FIXED human work: knowledge-base ingestion (Top-30 場景 SOP/票價/退改規則 digitization + chunking + retrieval-quality testing — underestimated per TA-R7) and POC-period 全量人工抽檢 dialogue QA (PS-R3). Conclusion: any framing that treats "LLM 費用" as the 客服 risk is misdirected; the risk is the same data/KB-prep root cause as TA-F5.

### TA-F7 — Both versions are technically deliverable in 12 months under the CONSERVATIVE case ONLY IF Q1 data-readiness clears; 完整版 has near-zero schedule buffer and is conditional on the TA-F5 favorable branch
- Source: §4.1 (Q1-Q4 roadmap), §5.1 (基礎 ~170-200 / 完整 ~265-300萬), PS-R7, PD §8 (基礎版 primary, 路線 Q2-gated), TA-F2/TA-F5, internal effort estimate.
- 基礎版 (排班+客服+辦公室+資料底座, 路線 demo 1-2 lines): the four work streams parallelize across Q1-Q4 with the roadmap's gate structure; 12-month delivery is achievable at EXPECTED effort and survives the realistic-overrun case with the existing ~30萬 buffer below the 200萬 ceiling IF data-foundation overrun stays ≤1.5x. 完整版 (+ 路線 full 3-5 lines + 1 corridor): at ≈265-300萬 the buffer is ~0; adding the full 路線 stream (data-science-heavy, OD + simulation + report) on the same 12-month clock means a Q1 data slip OR a 排班 constraint-modeling overrun (TA-F2) makes 完整版 NOT deliverable in 12 months at conservative effort. This validates PD §8's gating decision: 完整版 must be a Q2-gated upgrade triggered ONLY if the Q2 intermediate gate confirms data-foundation came in at/under budget (TA-F5 favorable branch) and 排班/客服 hit POC KPIs. Committing to 完整版 at signing is the schedule-risk equivalent of pushing to the 300萬 ceiling with no buffer.

---

## Market Analyst findings (Phase 2, Market Analysis) — conservative

Author: Market Analyst. Each finding traces to MA-R*/PS-R*/R1. These drive the TAM/SAM/SOM, 10x verdict, paranoid scan, moat score, and market-validation sub-score in `deliverables/market-analysis.md`.

### MA-F1 — The buyer market is a B2B engagement market, sized as emerging-but-evidenced (GROWTH stage confirmed)
- Trace: MA-R5 (transit-software CAGR 6-14%), MA-R1 (Optibus 7,000+ cities), MA-R6 (Via +35.6% YoY), PS-R8/MA-R3 (driver shortage).
- The market being sized is NOT 中興's farebox and NOT a consumer market. It is the market of Taiwan intercity/city bus + adjacent fleet operators that could buy a 資料治理+陪跑 AI engagement. Global transit-software CAGR (6-14%) sits in the GROWTH band (10-20%) per market-sizing skill; international adoption is proven (Optibus 7,000+ cities, Via 689+ gov clients) but Taiwan adoption is early (only pilots, draft §1.3). Net: emerging-but-evidenced, GROWTH stage — confirms phase-1 F2 classification with fresh 2026 data.

### MA-F2 — TAM/SAM/SOM (dual-method, conservative headline)
- Trace: MA-R5 (top-down), MA-R6/MA-R9/R1§5 (bottom-up), MA-R10 (group expansion).
- **TAM (Taiwan transit-optimization+data-engineering services, addressable annual spend)**:
  - Top-down: global pure transit-software US$0.852B (2025, MA-R5) × Taiwan share. Taiwan ≈ 0.3-0.5% of global transit-software demand (proxy: Taiwan ~0.3% world GDP, transit-software under-penetrated locally) → US$2.5-4.3M/yr ≈ **NT$80-140M/yr** pure-software; services layer (engagement, the actual product) is ~1.5-2x software → **NT$120-280M/yr** TAM headline (conservative primary **~NT$150M/yr**). Draft-implied optimistic framing (treating all 五題 as new annual markets) would inflate to NT$500M+; rejected.
  - Bottom-up: ~40-60 candidate operators (MA-R9) × realistic annual engagement value. Most are small; a one-off transformation engagement is NT$2-3M (中興's own price, R1§5) and recurring ops NT$1.5-2.8M/yr (R1§5.2). Treating ~10-15 mid-large operators/groups as the realistic annual buyers × NT$3-8M blended (engagement + ramp to recurring) → **NT$45-120M/yr**, primary **~NT$80M/yr**. Cross-check: top-down (~NT$150M) and bottom-up (~NT$80M) differ ~2x → reconciled toward the lower bottom-up (~NT$100-150M) because top-down "services 1.5-2x" multiplier is the soft assumption; documented per market-sizing Step 2.
- **SAM (a single proposer can realistically serve)**: operators reachable via "演講+提案" channel + with data maturity + budget. ~10-15 operators/groups in 3yr (MA-R9) × NT$3-8M → **NT$30-90M cumulative 3yr**, annualized **~NT$15-30M/yr**, primary **~NT$20M/yr**.
- **SOM Year 1**: realistically 中興 only (the one named target) = **1 engagement, NT$2-3M** (basic 版 spine, ~200萬 per user decision). SOM Year 3 (if 中興 succeeds + group expansion MA-R10 + 1-2 reference-driven new logos): **NT$15-40M cumulative** (中興 group recurring + 2-3 new engagements), primary **~NT$20M cumulative 3yr**. SOM << SAM (anti-pattern avoided: not equal).

### MA-F3 — All five draft demand drivers VERIFIED, two with material updates
- Trace: MA-R3, MA-R4, MA-R1, MA-R6, MA-R7, MA-R8, PS-R8.
- (1) 駕駛荒/缺工: VERIFIED + WORSENED — 2,215 vacancies (772 公路客運) latest vs 2,028 (661) Dec-2025 (MA-R3, PS-R8). Driver scarcity is the strongest, intensifying pull.
- (2) Cost pressure under regulated fares: VERIFIED — ~1/3 of driver pay is overtime (MA-R3); regulated fares + NT$7.3億 subsidy (PS-R8) confirm operators can only find margin in efficiency.
- (3) 2030 電動化: VERIFIED but TEMPERED — NT$643億 funded program (MA-R4), but 18% actual vs 100% target; an energy-scheduling adjacency on a 3-5yr horizon, not an imminent 2026 driver.
- (4) International cases: VERIFIED — Optibus 7,000+ cities (MA-R1, draft's "1,000+" outdated/understated); 深圳 ~7% operating-cost cut on 5,800 buses (MA-R8); Via US$3.65B/689 clients/US$500K-2.5M contracts (MA-R6). **Singapore DRT: 18% mileage cut BUT NOT cost-effective at trial (MA-R7) — draft omits this caveat; flagged for Risk/Product reconciliation.**
- (5) Optibus savings: the conservative 3-5% cost band is confirmed (MA-R2: roster saves 2-5% of labor opex); draft's 5-15%/↓70% sit above the case-verified band.

### MA-F4 — 10x Test re-run on independent market evidence: dual-axis HOLDS; SWITCHING COST RISK CARRIED
- Trace: MA-R1, MA-R2, MA-R6, MA-R8, PS-F3, product-definition §6.
- Axis 1 (vs status quo / manual): near-10x on turnaround/solution-quality — schedule update 4 days→1 day (MA-R2, 4x), combinatorial optimization beyond human reach. Confirmed.
- Axis 2 (vs sophisticated buyer's direct alternative): the proposal localizes Optibus/Via-class engines (MA-R1, MA-R6), NOT a proprietary 10x algorithm. The case-verified savings (NLB ~5%, 深圳 ~7%) are achievable by ANY buyer who licenses the same class of engine. The increment is the 資料底座+飛輪+陪跑 wrapper ≈ 10-20%. **SWITCHING COST RISK confirmed and CARRIED** — a sophisticated 中興 CIO can argue "buy Optibus/Via directly." Independent market evidence (Via/Remix now bundle route+scheduling+rostering+street-planning as one product, MA-R6) actually STRENGTHENS the risk vs phase-1: the direct alternative is now a more complete, IPO-funded, end-to-end suite, narrowing the wrapper's differentiation.

### MA-F5 — Moat survives a sophisticated-buyer challenge only PARTIALLY (moderate, decaying)
- Trace: PS§6 defensibility, MA-R6 (Via/Remix bundling), MA-R7, MA-R10, PS-R7.
- The "資料底座 + 陪跑 + 跨模組綜效" moat: (a) Data foundation + flywheel = moderate switching cost ONCE built (client-owned data asset with embedded 中興 know-how, raises re-platforming cost) — but pre-build it is zero, and a sophisticated buyer can replicate it via an SI. (b) 陪跑 trust/tacit-knowledge = real but person-dependent, decays if 乙方 staff churn (PS§6 second-order). (c) Cross-module synergy = genuine structural advantage (one data layer, five modules, R1§2.3) that point-vendors (Optibus = scheduling-only) cannot match — BUT Via/Remix now bundle multiple modules (MA-R6), eroding this. Net composite moat = MODERATE and DECAYING (~0.4 band), durable ~2-3 yr, not 5+. The asset-to-client model (R1§8.2) is double-edged: it raises switching cost but lowers vendor lock-in (client can re-platform with the data they own).

### MA-F6 — Paranoid scan: 4 non-obvious threats, two HIGH-probability
- Trace: MA-R10, MA-R6, MA-R1, MA-R11, MA-R7, PS-R7.
- (T1, HIGH) 中興巴士集團 in-house/shared-services build: the group has 7+ operators (MA-R10) incl. 統聯; a group IT/shared-services unit could build the data foundation once and reuse it across the group, internalizing exactly the proposal's "一次投資、五模組共用" logic. Mechanism: the proposal's own cross-module-reuse thesis is the business case for the group to do it in-house. Probability MEDIUM-HIGH over 18-24mo (depends on group IT maturity — unknown, PS-R9).
- (T2, HIGH) Optibus/Via direct-sales arm + local SI partner: Via is IPO-funded (US$3.65B, MA-R6), expanding gov clients (689+), and Remix gives it the full planning stack; a Via/Optibus + Taiwan SI bundle could undercut the wrapper by selling the engine direct + a thin local data-integration SOW. Mechanism: the engine vendors capture the high-margin software and commoditize the data layer. Probability MEDIUM over 18-36mo (Taiwan is a small market for them, lowering near-term priority).
- (T3, MEDIUM) Subsidized SI packaging via government program: 智慧運輸 + 數位轉型補助 (≤50%, max NT$800萬, MA-R11) can fund a system integrator to package data+engine as a subsidized turnkey, beating "達標才付款" on headline price. Mechanism: subsidy distorts the buyer's price comparison. Probability MEDIUM.
- (T4, MEDIUM-LOW) TDX-based open tooling + generic LLM commoditization: TDX open data (draft §1.3) + falling LLM costs + generic agent frameworks let a smaller/cheaper vendor (or 中興's own IT) assemble "good-enough" 客服/route tooling, collapsing the 客服 module's differentiation. Mechanism: the 客服 module (LLM+RAG) is the least defensible — generic tech. Probability MEDIUM-LOW but rising as LLM tooling commoditizes.

### MA-F7 — Market-validation sub-score = 3 / 5 (intermediate gate input)
- Trace: MA-F1..F6.
- Score **3/5 (GROWTH-stage, real demand, but differentiation-constrained)**. Evidence basis (one sentence): demand is verified and intensifying (driver shortage 2,215 and worsening, MA-R3; funded electrification NT$643億, MA-R4; three independent international cost-saving cases 5-7%, MA-R2/R8) which alone would support 4/5, but the SWITCHING COST RISK (Axis-2 ~10-20%, MA-F4), the decaying moat (MA-F5), and ≥2 high-probability non-obvious threats (group in-house build + engine-vendor direct, MA-F6) cap differentiation and pull it to 3/5. Above the 2.5 intermediate-gate floor (stage-gate-discipline) → does NOT trigger KILL/HOLD on market grounds, but the case proceeds on demand strength, NOT on defensible differentiation.
