# Decisions — Phase 2: Parallel Group 1 (Market / UX / Technical)

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-04
Namespaces: Market Analyst MA-D*, UX Strategist UX-D*, Technical Architect TA-D*.
Every decision must trace to findings -> references. Planning Director records the INTERMEDIATE GATE
verdict here after all three specialists return.

---
(Specialists append below; Planning Director appends the intermediate gate verdict.)

---

## UX Strategist decisions (Parallel Group 1)

Author: UX Strategist. Each decision traces to UX-F#/UX-R#. Conservative stance: conservative figure = headline, draft optimism shown for contrast, falsification condition stated.

### UX-D1 — UX/adoption sub-score = 3/5 ("needs work / conditionally feasible")
- **Decision**: Assign the UX-adoption feasibility sub-score = **3/5** (the Planning Director weights this 20% of the market-validation gate).
- **Rationale**: The 7-dimension average lands ~3.0 once weighted toward adoption-determining dimensions (UX-F1). The design is structurally sound (human-in-loop, guardrails, speed-win sequencing are textbook-correct mitigations — UX-F3, UX-F5), which prevents a sub-2.5 high-risk score. But the external base rates are sobering: >50% enterprise-AI abandonment (UX-R1), 45% staff resistance (UX-R5), and only 28% manager-sponsorship (UX-R6) mean adoption is the modal failure mode, which prevents a >3.5 strong score. 3/5 = "feasible IF the change-management mitigations are executed, not assumed."
- **Alternatives rejected**: 4/5 rejected — would imply adoption is likely by default, contradicted by UX-R1/UX-R5. 2/5 rejected — would imply a design flaw, but the human-in-loop architecture is correct; the risk is execution, not design.
- **Falsification**: If 中興 commits a sponsoring SME/manager per surface and runs the 排班 parallel-run before go-live, the score rises to 3.5-4; if 中興 treats this as a tool drop-in without change management, it falls to 2-2.5.

### UX-D2 — Containment-realism verdict: 20-40% is ACHIEVABLE for the POC, headline 20-30%
- **Decision**: Affirm product-definition §9's 20-40% containment band as UX-feasible on LINE Top-30 with the "轉真人" guardrail; set the conservative headline at **20-30%** containment for the POC, 40% as the clean-KB upper case.
- **Rationale**: UX-R2 confirms 20-40% is the most-bots/beginner band — appropriate, not aspirational, for a POC. The safety guardrail caps containment by design (UX-F2). Achievability gates on KB quality (Q1 data work), not the model.
- **Alternatives rejected**: Endorsing the draft's original ≥40%→60-70% rejected — 60-70% is the leaders' mature-state ceiling (UX-R2), unreachable in a safety-capped POC. Sub-20% would imply the channel is wrong, contradicted by LINE familiarity (UX-F7).
- **Falsification**: If Top-30 KB coverage is thin or queries are less standardized than assumed, containment falls below 20% (matches PS-F1 falsification); if recontact(24-72h) is high, containment is "false resolution" and the verdict downgrades.

### UX-D3 — 辦公室 週活躍 ≥60% reframed: conservative headline 40-50%, ≥60% as well-executed upper case
- **Decision**: Do NOT endorse ≥60% sustained weekly active as the conservative headline. Headline = **40-50%** sustained weekly active for a 1-2 部門 pilot; ≥60% only under manager-sponsored, narrow-use-case execution.
- **Rationale**: UX-R1 shows >50% of enterprise AI users abandon tools — ≥60% sustained is above that base rate (UX-F4). Gallup (UX-R6) shows the 2.1x weekly-use multiplier requires active manager support, present in only 28% of orgs. A small self-selected pilot cohort makes ≥60% reachable, but it is not the default outcome.
- **Alternatives rejected**: Accepting ≥60% as conservative headline rejected — contradicts UX-R1 base rate. Setting headline <40% rejected — RAG-over-SOP is a strong-fit, high-frequency use case (PS-R6) that should beat the abandonment base rate in a sponsored pilot.
- **Falsification**: If the Q1 pilot achieves ≥60% weekly active for 2 consecutive months in 1-2 sponsored departments, the conservative reframe is too pessimistic and ≥60% becomes the defensible target.

### UX-D4 — Adoption-resistance is REAL and high-probability; draft §7 mitigations are correct but insufficient as stated
- **Decision**: Rate 同仁抗拒 + 勞資疑慮 as a HIGH-probability adoption risk (not a tail risk). The draft's four mitigations (human-in-loop, 速贏-first, 種子用戶, 班表規則透明化) are structurally correct but require one addition: a named sponsoring manager/SME per surface with explicit role-preservation messaging.
- **Rationale**: 45% baseline resistance (UX-R5) makes resistance the modal case. The mitigations map to evidence: 速贏-first builds trust (UX-R1 cause = no perceived value), human-in-loop + 規則透明化 addresses 排班員 existential fear (UX-F5), 種子用戶 leverages peer proof. BUT Gallup (UX-R6) shows manager sponsorship is the decisive multiplier (2.1x-8.8x) and is missing from the draft's list — without it the other three under-deliver.
- **Alternatives rejected**: Rating resistance LOW rejected — contradicts UX-R5. Declaring mitigations sufficient as-is rejected — UX-R6 shows the manager-sponsorship gap is decisive.
- **Falsification**: If 中興 leadership visibly sponsors and assigns SMEs who co-design (排班 規則, 客服 KB), resistance is manageable; if leadership delegates adoption to the vendor, resistance craters adoption regardless of tool quality.

### UX-D5 — Optional one-direction signal to Technical Architect (relayed by Planning Director)
- **Decision**: Record two UX-derived complexity signals for the Technical Architect (permitted one-direction channel; Planning Director relays — no direct message sent).
- **Content**: (a) The 排班 "AI proposes / scheduler approves + learns from manual edits" UX implies the engine must support **constraint-relaxation + preference-weight learning from approval/override events** (not a one-shot solver) — this is an interaction-pattern-driven architecture requirement. (b) The 客服 "轉真人並附對話摘要" UX implies a **conversation-state/summary handoff contract** between the bot and the human-agent console (UX-R3 shows summary completeness drives +12-18% post-handover FCR) — handoff payload is an architecture surface, not a UI afterthought.
- **Rationale/trace**: UX-F5 (approval-learning loop), UX-F3/UX-R3 (handoff payload). These are interaction patterns that materially affect the engine/integration design, qualifying for the optional UX→Technical signal per communication-protocol.

---

## Technical Architect decisions (Parallel Group 1)

Author: Technical Architect. Each decision traces to TA-F#/TA-R#/PS-R#/PD. Conservative stance (D3): realistic-overrun case = primary; draft figures shown for contrast; falsification condition stated. UX-D5 complexity signals incorporated (non-blocking, received via shared worklog).

### TA-D1 — Technical-feasibility sub-score = 3/5 ("feasible, gated on data-readiness")
- **Decision**: Assign the technical-feasibility sub-score = **3/5** (Planning Director weights it 30% of the market-validation gate).
- **Rationale**: Two opposing forces net to 3/5. UPWARD: every core engine is TRL 8-9 mature COTS/open-source (TA-F1) — there is no algorithmic invention risk, no component below TRL 4, and a free open-source fallback (OR-Tools Apache-2.0, TA-R4) removes the licensing-cost unknown; this floors the score at 3 and prevents a high-risk sub-2.5. DOWNWARD: the entire build rests on 中興 internal data clearing the AI-Ready bar (TA-F4/TA-F5), data prep is >60% of effort (PS-R7), the 資料底座 budget line is the most likely overrun with a HIGH-probability adverse branch that breaches it (TA-F5), and that single root cause also gates 客服 containment (UX-F2) and 辦公室 active-use (UX-F4) — concentrated, cross-module data risk caps the score at 3 and prevents a >3.5. 3/5 = "technically buildable with mature parts; feasibility is decided by Q1 data-readiness, not by technology."
- **Alternatives rejected**: 4/5 rejected — would imply technology + data are both low-risk, but data-readiness is an unverified HIGH-stakes pre-engagement unknown (PD Falsification Condition). 2/5 rejected — would imply a technology gap, but no component is novel or sub-TRL-4 (TA-F1); the risk is data, not tech, and data risk is mitigable by Q1 sequencing + stop-loss.
- **Falsification**: If the Q1 資料盤點 finds a consistent join key across 駕駛/車輛/路線/班次/票證 AND clean export paths for 票證+差勤, the score rises to 4 (data risk retired). If Q1 finds ≥1 core source with no clean export (vendor-locked 票證, Excel-only 差勤) or a missing cross-entity join key, the score falls to 2 and forces HOLD/RECYCLE per PD Falsification Condition.

### TA-D2 — DATA-READINESS overrun verdict: realistic-overrun is the PRIMARY case; 資料底座 line (45/55萬) breaches at 1.5-2.5x under named conditions
- **Decision**: Model the 資料底座 as a realistic-overrun PRIMARY case, not a fixed cost. Conservative effort = **1.5-2.5x the draft's line under adverse data conditions** (基礎 45萬 → 70-110萬+; 完整 55萬 → 85-135萬+). State explicitly what blows it.
- **Rationale**: TA-F5 assesses the AI-Ready bar (PD §2.2) against typical operator data: the missing cross-entity join key (可關聯) and vendor-mediated/manual extraction of 票證 or 差勤 (可取得) are the two breach triggers; de-identification-before-analysis (可治理, PD §10) adds non-optional pipeline work. PS-R7 (>60% effort) and R1 §2.1 (低估資料整理 = the named trap) make the draft's line the optimistic end, not the expected value.
- **Alternatives rejected**: Treating 45/55萬 as a reliable fixed cost rejected — contradicts PS-R7 and R1's own warning. Assuming clean data (the draft's implicit base case) rejected per dispatch D3 (do NOT assume data is clean).
- **Falsification (what would make this wrong / what blows it)**: WRONG if Q1 finds extractable + joinable data (then the draft's line holds). BLOWS THE LINE if any of: (a) no consistent join key across ≥2 core entities; (b) 票證明細 only available via the 票證公司/legacy vendor as non-API flat files needing reconstruction; (c) 差勤/班表 Excel-only with no stable schema; (d) GPS gaps/drift require heavy cleansing; (e) de-identification rework after a late 個資 finding.

### TA-D3 — Build-vs-buy: strong buy/localize prior UPHELD for every module; self-built engine remains OUT; POC-stage 排班 uses open-source OR engine to neutralize the licensing unknown
- **Decision**: BUY/LOCALIZE every module's engine layer; BUILD only the 中興-specific data foundation, constraint models, knowledge bases, integrations, and guardrails. For 排班 specifically, default the POC to an **open-source OR engine (OR-Tools, Apache-2.0, zero license fee, TA-R4)** and defer commercial-engine licensing (Optibus-class) to the post-POC 落地 phase. This upholds PD §6/§7-3 with no contradiction.
- **Rationale**: TA-F1 (all engines TRL 8-9, no self-build advantage) + PD §6 軸二 (algorithmic edge ≈10-20%) make BUY/LOCALIZE correct. Commercial scheduling-engine licensing is a non-public negotiated cost (TA-R3) that could consume much of the 排班 50萬 POC line or be unavailable at POC scale; OR-Tools removes that unknown for the POC (TA-R4) at the cost of more in-house OR-engineering (which is unavoidable anyway for constraint modeling, TA-F2). 客服: BUY platform/framework + open-source vector store (Botpress or LangChain/LlamaIndex + pgvector, TA-R7), BUILD KB + tool-calling + guardrails. 辦公室: BUY M365 Copilot / platform subscription, BUILD the RAG corpus + 1 report-automation line. 路線: BUILD analysis (data-science deliverable), BUY nothing beyond TDX (free, TA-R1).
- **Alternatives rejected**: Self-built optimization engine rejected (PD §7-3; no 10x beyond 軸一; budget + model risk). Committing to a commercial engine license at POC rejected — non-public cost (TA-R3) + budget risk; license belongs in the 落地 phase when fleet-scale pricing is negotiated against proven value.
- **Licensing-cost implication**: POC engine-licensing cost ≈ **NT$0** if OR-Tools is used for 排班 POC (Apache-2.0). LLM token cost is small/variable (TA-F6: low hundreds US$/mo at POC volume, GPT-4.1 $2/$8 per M with caching, TA-R6). Vector store / orchestration = open-source (TA-R7). The post-落地 commercial-engine license (NT$30-80萬/yr, draft §5.2) is an OPEX item outside the POC envelope and is consumed by the Financial Analyst, not booked against the 200-300萬 POC.

### TA-D4 — Architecture recommendation: shared 資料底座 (medallion ETL + relational+vector store) + 4 localized modules; reject the per-module-silo alternative
- **Decision**: Recommend a **single shared data foundation** (source-extraction → de-identified medallion-layer ETL → unified feature store [relational, e.g. PostgreSQL/pgvector] + knowledge base [vector store]) feeding all four modules, OVER the alternative of four independent per-module data pipelines.
- **Rationale**: The shared-foundation architecture is the structural reason five topics fit NT$200-300萬 (R1 §2.3, PD §4) — the join-key + de-identification + 票證/GPS/班表 cleansing is done ONCE and reused. The per-silo alternative re-does extraction/cleansing 4x, multiplies the dominant cost (TA-F5), and is rejected on cost. De-identification + 最小權限 are designed into the medallion bronze→silver boundary as DEFAULT architecture (PD §10), not bolted on. UX-D5(a) is incorporated: the 排班 module is specified as an iterative constraint-relaxation + preference-weight-learning loop (consumes approval/override events as feedback), not a one-shot solver — this is an architecture requirement, not a UI detail. UX-D5(b) is incorporated: the 客服 module exposes a conversation-state/summary handoff contract (structured payload to the human-agent console) as a first-class integration surface.
- **Alternatives rejected**: Four independent per-module pipelines rejected (4x cost on the dominant line, no feature reuse, breaks the budget premise). A heavyweight commercial data-platform (e.g. enterprise lakehouse license) rejected for a POC — over-scoped vs the 45-55萬 line; open-source ETL + PostgreSQL/pgvector suffices at POC volume.
- **Trace/impact**: TA-F4, TA-F5, R1 §2.3, PD §4, PD §10, UX-D5. Impacts Financial (feature-reuse is the cost-control mechanism) and Operations (Q1 data-foundation is the critical path + stop-loss point).

### TA-D5 — 12-month deliverability: 基礎版 YES (conservative case, with buffer); 完整版 conditional on Q2 gate confirming TA-F5 favorable branch
- **Decision**: 基礎版 (~200萬, 路線 demo 1-2 lines) is deliverable in 12 months at conservative effort with the ~30萬 sub-ceiling buffer absorbing a ≤1.5x data overrun. 完整版 (~300萬, 路線 full 3-5 lines + 1 corridor) is NOT safely deliverable in 12 months at conservative effort unless the Q2 intermediate gate confirms (i) data-foundation came in at/under budget AND (ii) 排班/客服 hit POC KPIs — i.e., the TA-F5 favorable branch. UPHOLDS PD §8 (基礎版 primary, 路線 full as Q2-gated upgrade).
- **Rationale**: TA-F7 — 基礎版's four streams parallelize under the Q1-Q4 gate roadmap (§4.1); the buffer below 200萬 survives the moderate-overrun case. 完整版 at ≈265-300萬 has ~0 buffer (PD DVF Viability 3/5, R1 §5.1); adding the data-science-heavy 路線 full stream on the same clock means a Q1 data slip (TA-F5) or 排班 constraint-modeling overrun (TA-F2) makes it undeliverable in 12 months. Gating 完整版 to Q2 evidence is the schedule-risk-controlled choice and matches "達標才擴張."
- **Alternatives rejected**: Committing to 完整版 at signing rejected — equivalent to pushing to the 300萬 ceiling with no buffer against the highest-probability risk (TA-F5). Cutting a core module to fit 完整版 in 12 months rejected — breaks the "five topics covered" premise (PD §8 IN-scope).
- **Falsification**: If Q1 retires the data risk (TA-D1 favorable) and 排班 constraint modeling converges fast, 完整版 becomes deliverable and the Q2 upgrade should be triggered. If data overrun exceeds 1.5x, even 基礎版 needs a scope/timeline RECYCLE (drop 路線 demo, extend 資料底座).

---

## Market Analyst decisions (Phase 2, Market Analysis)

Author: Market Analyst. Each decision traces MA-F* -> MA-R*/PS-R*. Conservative low-end is the PRIMARY headline (D3 mandate); draft optimistic value shown for contrast.

### MA-D1 — Size the engagement market, not the farebox; primary headline = conservative bottom-up
- Decision: TAM ≈ **NT$100-150M/yr** (Taiwan transit-optimization + data-engineering services), SAM ≈ **NT$20M/yr** (single-proposer reach), SOM Year 1 = **1 engagement NT$2-3M** (中興, basic 版), SOM Year 3 ≈ **NT$20M cumulative**.
- Rationale: bottom-up (~NT$80M) and top-down (~NT$150M) reconciled toward bottom-up because the top-down "services = 1.5-2x software" multiplier is the soft assumption (MA-F2). SOM is deliberately ~1 logo Year 1 — anti-pattern "SOM=SAM" avoided.
- Alternatives rejected: (a) sizing 中興's farebox/operating budget — rejected, that is not the product market and inflates TAM by an order of magnitude; (b) treating all 五題 as five separate annual markets — rejected as the draft-implied optimistic framing (would give NT$500M+); the engagement is ONE bundled sale, not five.
- Evidence: MA-R5, MA-R6, MA-R9, MA-R10, R1§5. Impact: feeds Financial Analyst's TAM input (must use NT$100-150M, NOT a farebox-derived figure — flagged for narrative-coherence) and the intermediate gate.

### MA-D2 — All five drivers verified; carry the Singapore DRT cost caveat forward as a contradiction-flag
- Decision: Record all five draft drivers as VERIFIED (two updated: driver shortage worsened, Optibus scale understated), but FLAG that the draft's 未來場景 DRT narrative (§3.5) omits the Singapore finding that on-demand was NOT cost-effective at trial (MA-R7).
- Rationale: web-search-mandate satisfied for every driver; the DRT caveat is material to the 未來場景 blueprint and must be reconciled by Risk Analyst / Product Strategist (second pass) so the roadmap does not over-promise DRT viability.
- Alternatives rejected: silently accepting the draft's DRT optimism — rejected per conservative stance (D3) and Paranoid Scanning rule.
- Evidence: MA-R3, MA-R4, MA-R7, MA-R8. Impact: Risk Analyst gets a new substitute/viability caveat; Product Strategist (future-roadmap) must tier DRT as "viability-unproven adjacency."

### MA-D3 — Carry SWITCHING COST RISK (mandatory) — independent market evidence strengthens it
- Decision: Re-affirm and CARRY the "SWITCHING COST RISK: marginal improvement insufficient to overcome inertia" flag from product-definition §6, with the addition that Via/Remix's now-bundled end-to-end suite (MA-R6) NARROWS the wrapper's differentiation vs phase-1.
- Rationale: independent 2026 market evidence (case-verified savings 5-7% achievable by any engine licensee; Via/Remix bundling route+scheduling+rostering) confirms Axis-2 is ~10-20%, not a数量級 advantage (MA-F4). Per strategic-thinking-patterns, this MUST be flagged.
- Alternatives rejected: upgrading the proposal to a 10x claim on the engine axis — rejected, contradicted by MA-R1/R2/R6 evidence and product-definition §6 (do not change PD conclusions).
- Evidence: MA-R1, MA-R2, MA-R6, MA-R8. Impact: hard constraint on Marketing positioning (must avoid the algorithm axis); Risk Analyst competitive-risk input.

### MA-D4 — Moat = MODERATE and DECAYING (~0.4 band), durable 2-3 yr; do not claim a durable moat
- Decision: Rate composite moat MODERATE-decaying. The data-foundation switching cost is real only post-build and is undercut by the client-owned-asset model (lowers lock-in) and by engine-vendor bundling (MA-R6).
- Rationale: a sophisticated-buyer challenge partially survives via cross-module synergy + accumulated trust, but both decay (vendor bundling erodes synergy; staff churn erodes trust) — MA-F5.
- Alternatives rejected: claiming a strong/durable moat on "資產歸甲方" — rejected, that argument cuts both ways (client can re-platform with owned data).
- Evidence: MA-R6, MA-R10, PS§6, PS-R7. Impact: Risk Analyst (defensibility risk); Financial Analyst (recurring-revenue durability assumption must be conservative, ~2-3yr not perpetual).

### MA-D5 — Market-validation sub-score = 3/5; proceed on demand strength, not differentiation
- Decision: Issue **3/5** market-validation sub-score to the intermediate gate (above the 2.5 floor → no market-grounds KILL/HOLD).
- Rationale: verified, intensifying demand (MA-F3) would support 4/5; SWITCHING COST RISK + decaying moat + two high-probability non-obvious threats (group in-house build, engine-vendor direct) cap it at 3/5 (MA-F4/F5/F6/F7).
- Alternatives rejected: 4/5 (over-weights demand, ignores differentiation fragility); 2/5 (under-weights the verified, funded, intensifying pull and the milestone/gate risk-capping that makes the engagement saleable).
- Evidence: MA-F1..F7. Impact: Planning Director weights this with UX + Technical sub-scores at the intermediate gate; the "proceed on demand, not differentiation" framing should shape the GO/CONDITIONAL-GO conditions.

---

## PD-GATE-1 — INTERMEDIATE GATE VERDICT (Planning Director, after Parallel Group 1)

### VERDICT: CONDITIONAL GO

### Scores table (each sub-score evidence-backed by the owning specialist's deliverable; weights per stage-gate-discipline market-validation gate)

| Dimension | Weight | Sub-score | Evidence basis (from specialist return + deliverable) |
|---|---|---|---|
| Market validation (Market Analyst) | 50% | 3/5 | Demand verified and worsening (駕駛缺工 2,215; NT$643億 電動化; 3 intl cases 5-7%) would support 4/5, BUT SWITCHING COST RISK carried + moat moderate-and-decaying (composite 0.40, 2-3yr window) + ≥2 high-probability non-obvious threats cap differentiation. Case passes on DEMAND strength, not differentiation. [market-analysis.md, MA-D*] |
| Technical feasibility (Technical Architect) | 30% | 3/5 | All four engines TRL 8-9 mature COTS/open-source; POC licensing ≈NT$0 (OR-Tools, pgvector, free TDX) → would support higher, BUT entire build gated on 中興 internal data clearing the AI-Ready bar; realistic data-prep overrun (1.5-2.5x on the 45/55萬 line) is the PRIMARY case. Data-readiness collapse alone forces score→2. [technical-feasibility.md, TA-D*] |
| UX / adoption feasibility (UX Strategist) | 20% | 3/5 | Structure textbook-correct (human-in-loop, guardrails, quick-win-first) floors at 3, but external base rates cap below 3.5 (>50% enterprise-AI abandonment; 45% staff resistance modal; 28% manager sponsorship). Emotional-design dimension lowest (2/5 — staff start from fear). [ux-analysis.md, UX-D*] |
| **Weighted total** | 100% | **3.0/5** | 0.50×3 + 0.30×3 + 0.20×3 = 3.0. Above the 2.5 threshold → does NOT trigger KILL/HOLD. |

### Why CONDITIONAL GO and not plain GO
The weighted 3.0 clears the bar, but the case passes on demand strength while three independent failure vectors share TWO root causes that, if unmanaged, would each retroactively pull the score below 2.5: (i) 中興 data-readiness (Technical TA-F5 + UX-F2 + UX-F4 — explicitly flagged by both as the same root cause), and (ii) adoption sponsorship (UX-F* — 45% resistance modal, sponsorship the decisive 2.1-8.8x lever, currently absent from the draft's commercial terms). A plain GO would advance to cost/operations analysis while ignoring the two preconditions on which the conservative feasibility verdict depends. CONDITIONAL GO advances the pipeline (correct — score>2.5) while binding the two preconditions as falsifiable conditions, which is the rule's intended use of the verdict.

### Conditions (each specific and falsifiable, per stage-gate-discipline)
- **C1 — Q1 資料品質報告通過 (首要條件; dual-dimension: Technical + UX root cause).**
  Verification criterion: Q1 (M1-M3) 資料盤點工作坊 produces a 資料品質報告 confirming 中興 core data (票證 / GPS / 班表 / 差勤) meets the AI-Ready bar (product-definition §10 可取得/可關聯/可信賴/可更新/可治理 — esp. consistent join keys + API/DB export, not flat-file/Excel-only) AND the readiness-remediation effort fits within the 資料底座 budget line (基礎 45萬) plus the ≤1.5x contingency the 基礎版 buffer (~30萬) can absorb. FALSIFIED if data fails the bar OR remediation exceeds ~70-80萬 (the 1.5-2.5x overrun zone TA named) → triggers RECYCLE to scope reduction or HOLD pending data remediation.
- **C2 — 中興 commits a named sponsoring manager/SME per adoption surface (排班 / 客服 / 辦公室).**
  Verification criterion: before each module's POC go-live, a named 中興 manager (not just a 業務窗口) owns adoption for that surface and is documented in the joint AI 推動小組 charter / 商務條件. FALSIFIED if any surface enters POC without a named sponsor → that surface's adoption score drops to 2-2.5 (UX binary switch) and its go-live is held.
- **C3 — AI 排班 parallel-run (AI 排 vs 人排 A/B) for ≥1 full scheduling cycle BEFORE any go-live decision.**
  Verification criterion: 排班 module must demonstrate the conservative KPI (cost ↓3-5%, compliance 100%, 人工修改率 <20%) in parallel running against the measured pre-baseline before it is allowed to replace human scheduling for live operations. FALSIFIED if parallel-run is skipped or KPI unmet → no go-live; module enters 調整 or 止損 per the Q2 Gate.

### Downstream binding
Conditions C1-C3 are carried into the Parallel Group 2 dispatch: Financial Analyst models the C1 overrun as a primary risk and treats 完整版 as Q2-gated; Operations Planner builds C1 (Q1 data stop-loss), C2 (sponsorship structure in commercial terms), and C3 (parallel-run discipline) into the delivery plan and change-management. Risk Analyst (later) inherits C1-C3 as the spine of the risk register. Report Synthesizer (later) must ensure the decision-maker variant presents this as CONDITIONAL GO with C1-C3 explicit — narrative-coherence rule forbids a downstream report stating unconditional GO.

### Interaction-mode handling
Full-automatic mode: CONDITIONAL GO proceeds automatically with NO user checkpoint (stage-gate-discipline interaction-mode behavior — only KILL/HOLD surface to the user in full-automatic). Proceeding to Parallel Group 2 dispatch.

---

## PD-RULE-1 — Reconciliation ruling: 辦公室 週活躍 headline figure
- **Ruling**: The **UX conservative headline (40-50% 週活躍) LEADS** in all downstream analysis and final reports; product-definition §9's ≥60% is retained ONLY as the labeled "upper / target case" for contrast.
- **Rationale**: D3 makes the conservative figure the PRIMARY headline by mandate, not preference. UX-F* anchors 40-50% to external base rates (sponsorship/abandonment data); ≥60% is the draft's target. Per D3 the defensible low-end is the headline and the optimistic value is shown alongside. This is a deliberate conservative refinement, not a contradiction — both figures coexist with correct labeling (the draft's own §3.4 used ≥60% as a target, which becomes the upper case).
- **Routing**: Recorded here for Report Synthesizer and Product Strategist pass-2. Owning agents (Product Strategist owns product-definition.md; UX owns ux-analysis.md) are NOT required to rewrite — the ruling governs the SYNTHESIS layer's headline selection. No agent edits another's file (file-ownership). Product Strategist pass-2 may note the refinement when producing future-roadmap.md.

## PD-RULE-2 — Reconciliation ruling: containment vs automatable-ceiling labeling convention
- **Ruling**: Synthesis MUST label these as two distinct, non-contradictory quantities:
  - "話務可自動化上限 (automatable ceiling) 60-80%" = Market Analyst's structural finding (share of contacts that are repetitive/automatable in principle) — a CEILING, not a delivered result.
  - "POC containment (safety-capped actual) 20-30%" = UX Strategist's conservative POC headline (share actually resolved by the bot under the '不確定就轉真人' guardrail; 40% = clean-KB upper case).
  These are NOT in contradiction: the safety-capped delivered number is intentionally far below the structural ceiling because of the hallucination guardrail. Any report that cites 60-80% must label it "ceiling/structural", and any containment KPI must use 20-30% (40% upper). Stating 60-80% as a deliverable containment result is a narrative-coherence blocking defect.
- **Rationale**: report-quality-standard narrative-coherence forbids contradictory figures; UX-F* + Market MA-F* explicitly flagged this as non-contradictory-if-labeled. Recorded for Report Synthesizer.

## PD-CONTRA-1 — Cross-agent contradiction flags routed (coordinator-cognitive-patterns narrative-coherence enforcement)
Market Analyst surfaced 4 routing items; logged here with disposition before report assembly:
1. **TAM input → Financial Analyst (BINDING)**: Financial model MUST use TAM ≈ NT$100-150M/yr SERVICE market — NOT farebox, NOT 五題相加. Carried into Group 2 Financial package as a hard input constraint. (Else narrative-coherence blocking defect.)
2. **DRT viability → Risk Analyst + Product Strategist pass-2**: draft §3.5 DRT narrative omits Singapore on-demand trial cost-ineffectiveness (MA-R7). DRT must be labeled "viability-unproven adjacency" in future-roadmap + risk register. Deferred to those agents; recorded now.
3. **Positioning → Marketing Strategist**: algorithm-axis positioning is a hard NO-GO; data-governance + 陪跑 axis only (reinforces product-definition §6). Carried to Marketing dispatch (later stage).
4. **Group self-build (Paranoid T1) → Risk + Operations**: 中興巴士集團自建共用資料底座 (MA-R10) = highest-probability long-term competitive threat; 隱性知識萃取 depth is the corresponding moat construction. Carried into Group 2 Operations package + Risk register (later).

No UNRESOLVED contradiction remains that would block advancing to Group 2: items 1-4 are routed to the agents who can act on them, and the two figure-reconciliation rulings (PD-RULE-1/2) are decided. Per coordinator-cognitive-patterns, all contradictions are flagged before report assembly (which has not begun).
