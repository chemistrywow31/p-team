# Decisions — Phase 1: Intake & Product Definition

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-03
Decider: Planning Director

---

## D1 — INTAKE CLASSIFICATION (recorded before any specialist dispatch, per coordinator-cognitive-patterns)

### Product type: SERVICE (hybrid-leaning; service-dominant with embedded software)
- **Decision**: Classify as **service**, with an explicit note that it is service-dominant hybrid — the engagement bundles consulting + data engineering + ongoing operations (service) around licensed/localized software components (排班/路線 OR engines, LLM+RAG 客服 agent, 辦公室 tools).
- **Rationale**: R1 §0.3 positions the offering as "AI 轉型陪跑夥伴（非系統商）" and "陪跑式導入" — an accompanied transformation engagement for one named client, not a packaged product sold to many. Revenue model is milestone-paid project + annual subscription maintenance (R1 §8.2), which is a service/consulting model. (Evidence: findings F1.)
- **Alternatives rejected**: 
  - *Software* — rejected: the draft explicitly refuses the system-vendor framing; software is a means, not the product.
  - *Pure hybrid (50/50)* — considered, recorded as the secondary label; rejected as primary because the binding decision in the engagement (who buys, on what terms, what risk) is governed by the service/consulting relationship, not by a product SKU. Specialists should treat embedded-software economics (engine licensing, LLM token cost) as cost drivers within a service engagement.
- **Downstream impact**: Financial Analyst models a project + recurring-service P&L (not SaaS unit economics). Operations Planner assesses delivery-team structure and 陪跑 capacity, not product-ops at scale. Technical Architect applies build-vs-buy with a strong "buy/localize mature engines" prior (R1 §0.4).

### Market stage: GROWTH
- **Decision**: Classify market stage as **growth**.
- **Rationale**: The technology is internationally validated (Optibus/Via/深圳 — proven engines exist, R1 §1.2, §0.4) but domestic adoption among Taiwan bus operators is early-to-growth (only pilots cited, R1 §1.3). "Growth" forces specialists to size a real-but-emerging market and demand adoption evidence rather than treating it as greenfield or saturated. (Evidence: findings F2.)
- **Alternatives rejected**: 
  - *Early* — rejected: would license over-speculative TAM and ignore that proven international engines de-risk the technology.
  - *Mature* — rejected: would assume saturated competition and understate the first-mover opportunity the draft claims for Taiwan (R1 §1.3 先行者優勢).
- **Downstream impact**: Market Analyst sizes an emerging-but-evidenced TAM/SAM/SOM and applies the 10x Test and Paranoid Scanning (adjacent threats: in-house IT, system integrators, the engines' own direct-sales arms). Marketing Strategist positions against an early-adopter buyer with a long enterprise sales cycle.

### Entry scenario: NEW IDEA (well-developed new-engagement validation, from the proposer's standpoint)
- **Decision**: Classify entry scenario as **new idea**.
- **Rationale**: Judged from the proposer (乙方) standpoint per R2. The pitch has not been delivered; there is no live engagement with 中興客運 to iterate (rules out roadmap) and no existing direction to change (rules out pivot). A detailed v1.0 draft exists, making it a *well-developed* new idea, but the user's core ask — "evaluate feasibility conservatively, then optimize" — is new-idea validation. (Evidence: findings F3.)
- **Alternatives rejected**:
  - *Roadmap* — rejected: no shipped product/engagement exists; a draft document is not a live product.
  - *Pivot* — rejected: nothing exists to pivot from.
- **Downstream impact**: Triggers the **Working Backwards PR/FAQ** requirement for the Product Strategist (strategic-thinking-patterns rule) — a customer press release from 中興客運's perspective is mandatory and must NOT be skipped (skip applies to roadmap/pivot only). Also triggers the full 10x Test and "What This Product Is NOT" (>=3 exclusions) requirements.

---

## D2 — SCOPE MODE: SELECTIVE EXPAND (documented deviation from literal rule mapping)
- **Decision**: Apply **Selective Expand** scope mode (not the literal "Expand" that coordinator-cognitive-patterns maps to new-idea).
- **Rationale**: The entry scenario (new idea) biases toward Expand, but two binding constraints from R2 override a naive broaden-everything posture: (a) NT$200–300萬/1yr is a fixed client premise (甲方命題) the plan must fit, and (b) a mandatory conservative stance. Expansion is therefore permitted only where evidence warrants and only where it strengthens the existing five-topic structure (e.g., 未來場景 adjacencies already present in R1 §3.5) — not where it would inflate cost or scope. (Evidence: findings F7.)
- **Alternatives rejected**: *Expand* (literal) — rejected because broadening assumptions and exploring adjacent opportunities conflicts with a fixed budget and conservative re-estimation; *Reduce* — rejected because the user explicitly wants the five-topic-covered/depth-tiered strategy preserved unless evidence disproves it.
- **Downstream impact**: Specialists hold scope to the five topics; the optimization adjusts depth/phasing/cost within the budget rather than adding topics. Documented per the rule's Violation Determination, which permits a scope mode inconsistent with the literal scenario mapping when rationale is recorded.

---

## D3 — CONSERVATIVE STANCE OPERATIONALIZED FOR ALL SPECIALISTS
- **Decision**: Every specialist must present the conservative (defensible low-end) number as the PRIMARY headline figure, with the draft's original claim shown alongside for contrast, and a stated falsification condition. All quantitative claims require web-sourced citations with retrieval date (web-search-mandate); any number that cannot be sourced is flagged [UNVERIFIED — source needed] and must be resolved before passing downstream.
- **Rationale**: R2 makes conservative estimation an explicit requirement, not a preference; analysis-output-standard requires confidence level + falsification condition + data sources on every output. The specific optimism to challenge is enumerated in findings F4. (Evidence: findings F4, R2, R3 web-search-mandate + analysis-output-standard.)
- **Alternatives rejected**: Using the draft's ranges as primary with a disclaimer — rejected: R2 requires the conservative case to be the primary number, not a footnote.
- **Downstream impact**: Carried into every dispatch as a standing directive. The intermediate gate (>=2.5/5 weighted market validation) will be evaluated against conservatively re-estimated figures, not the draft's optimistic claims.

---

## D4 — INTERACTION MODE & CHECKPOINTS
- **Decision**: Full-automatic mode. User checkpoints limited to: (a) Product Definition confirmation (required), (b) any KILL or HOLD gate verdict. All other verdicts (GO / CONDITIONAL GO / RECYCLE) proceed automatically. Coordinator runs in subagent fallback (no direct user reach) — at each mandated checkpoint, STOP and return Status: NEEDS_CONTEXT with the exact question.
- **Rationale**: R2 + team CLAUDE.md interaction-modes table + stage-gate-discipline interaction-mode behavior + execution-notes. Analysis depth is NOT reduced in full-automatic mode — only checkpoint frequency changes (coordinator-cognitive-patterns speed calibration).
- **Downstream impact**: This run stops after Product Definition for user confirmation before dispatching Parallel Group 1.

---

## D5 — DELIVERABLES ARCHIVAL (housekeeping, completed this run)
- **Decision**: Archived all prior-project (April 2026, 繁中 AI 實作者付費社群) deliverables into `deliverables/archive/pre-2026-06-03/`, preserving `reports/` and `review/` substructure to avoid filename collisions.
- **Rationale**: R2 deliverables_housekeeping instruction; follows existing `pre-YYYY-MM-DD/` archive convention (cf. `pre-2026-04-19/`). Used `git mv` with `mv` fallback to retain history.
- **Evidence**: Verified `deliverables/` root and `reports/`/`review/` subfolders are clean (no loose .md); 12 root files + 5 reports + 5 review files relocated. (Bash output, this run.)
- **Downstream impact**: file-ownership rule paths now apply to the new project's fresh outputs; no stale content contaminates narrative-coherence checks.

---

## D6 — PRODUCT DEFINITION DISPATCH (Product Strategist, first pass)
- **Decision**: Dispatch Product Strategist to produce `deliverables/product-definition.md` reflecting the conservative stance, new-idea scenario (PR/FAQ required), and Selective Expand scope mode.
- **Rationale**: Pipeline requires Product Definition before Parallel Group 1 (CLAUDE.md pipeline; coordinator responsibilities). (Evidence: R3 pipeline definition.)
- **Downstream impact**: Output gates the parallel dispatch of Market Analyst / UX Strategist / Technical Architect, which will NOT occur this run (user confirmation of Product Definition required first, per D4).

---

## D7 — PRE-DISPATCH REASONING: Product Strategist (first pass, Product Definition)

### What this dispatch must achieve
A single concrete output: `deliverables/product-definition.md` for the 中興客運 AI 合作提案, written in Traditional Chinese, reflecting (a) the conservative stance with the draft's optimistic claims shown alongside for contrast, (b) new-idea entry scenario — mandatory Working Backwards PR/FAQ from 中興客運's perspective, (c) Selective Expand scope mode — hold to the five topics, depth-tiered, within NT$200–300萬/1yr, (d) "What This Product Is NOT" with >=3 exclusions, (e) 10x Test, (f) analysis-output-standard header (Confidence Level + Falsification Condition + Data Sources), and its own phase worklog under the same phase folder.

### Why this agent
Product Strategist is the sole owner of `deliverables/product-definition.md` (file-ownership rule) and the only agent equipped with the layered strategic frameworks (DVF, Lean Canvas/BMC, Working Backwards, Focus-as-Subtraction) the Product Definition requires. Pipeline mandates it runs first, gating Parallel Group 1.

### Inputs the agent needs (all ready)
- Source draft: `/Users/wow/wrk/side_proj/A-Team/teams/p-team/中興客運_AI合作提案_規劃分析.md`
- Phase-1 worklog (classification + stance): `.worklog/202606/chung-hsing-bus-ai-proposal/phase-1-intake-product-definition/{references,findings,decisions}.md`
- Output path: `deliverables/product-definition.md` + worklog writes to the phase-1 folder
- Standing directives: conservative-stance (D3), Selective Expand (D2), web-search-mandate, Traditional Chinese.

### Predicted failure modes (what to check on return)
- Treats the draft's optimistic % as primary instead of presenting conservative headline + draft-for-contrast.
- Skips the PR/FAQ (would violate strategic-thinking-patterns for a new-idea scenario).
- Lets scope drift beyond the five topics (Selective Expand violation) or silently assumes >300萬 budget.
- Fewer than 3 entries in "What This Product Is NOT", or 10x Test stated without evidence.
- Missing analysis-output-standard header fields.

---

## D8 — BLOCKER: Agent dispatch primitive unavailable in this runtime (escalation, not failure)

### Decision
HALT before the Product Strategist dispatch and escalate to the main session. Do NOT self-author the Product Definition.

### What was attempted (3 distinct approaches, per anti-sycophancy escalation rule)
1. `ToolSearch select:Task` — no match (no Task tool in this harness).
2. `ToolSearch` for "+Agent dispatch subagent spawn delegate" and "select:Agent,RunAgent,SpawnAgent,Dispatch,Delegate" — no Agent spawn tool returned; only `TeamCreate`, `SendMessage`, `Task*`, `Monitor`, `Cron*`, `RemoteTrigger` surfaced.
3. `ToolSearch` for "spawn teammate launch agent subagent_type run worker" — same result. The `TeamCreate` and `SendMessage` tool docs both state teammates are spawned "using the Agent tool", but that Agent tool is not present in this environment's toolset and is not retrievable via ToolSearch.

### Why this blocks
- The execution notes instruct dispatch "via the Agent tool with subagent_type set to their registered names." That primitive is not callable here.
- `SendMessage` can only reach an already-existing teammate; the team has no members and there is no Agent tool to create one.
- Self-authoring `deliverables/product-definition.md` is prohibited by my Boundaries ("must not perform analysis or produce deliverables") and by file-ownership (that file belongs to Product Strategist). Fabricating it would also defeat the conservative-evidence and web-search mandates.

### What is needed to unblock
The main session must either (a) expose/enable the Agent dispatch tool (subagent_type = "Product Strategist") so I can dispatch with the prepared D7 scope, or (b) itself relay the D7 task package to the Product Strategist and return its structured completion summary to me. The full dispatch package (scope, inputs, directives, failure-mode checks) is recorded in D7 and is ready to hand off verbatim.

### Status carried to main session
Milestone items 1–3 COMPLETE (source read; worklog + intake classification recorded with rationale; old deliverables archived). Item 4 (Product Strategist dispatch) BLOCKED on tooling. Returning Status: NEEDS_CONTEXT.

---

# Product Strategist Decisions (first pass — Product Definition)

Decider: Product Strategist. Dispatched (relayed) by Planning Director per D6/D7. All decisions trace to PS-F# findings and PS-R# references appended above.

## PS-D1 — Framework variant: Lean Canvas + Working Backwards PR/FAQ (new-idea path)
- **Decision**: Use the product-discovery skill's **new-idea path** — Lean Canvas (not BMC) + mandatory PR/FAQ + DVF first-pass filter + six forcing questions + Focus-as-Subtraction + regulatory pre-screen. Confirmed in the deliverable header.
- **Rationale**: Entry scenario is new idea (D1/F3). Skill Step 1 maps new idea → Lean Canvas + PR/FAQ; strategic-thinking-patterns rule makes PR/FAQ mandatory for new-idea and skippable only for roadmap/pivot. (Evidence: F3, product-discovery SKILL.md Step 1/5.)
- **Alternatives rejected**: BMC — rejected; BMC is for existing-product/pivot, which D1 ruled out. Skipping PR/FAQ — rejected; would violate strategic-thinking-patterns for a new-idea scenario.
- **Adaptation note**: "Customer" in the Lean Canvas/PR/FAQ = 中興客運 (the B2B buyer), not the bus-riding public. The end-user (passenger) appears only where 客服/路線 outcomes touch them. This B2B framing is the one deliberate adaptation of the consumer-oriented skill template.

## PS-D2 — Conservative headline numbers committed (the core conservative-stance deliverable)
- **Decision**: Lead every quantitative claim with the defensible low-end primary figure from PS-F1, showing the draft's optimistic value alongside for contrast and a falsification condition. Specifically: 排班 ↓3-5% cost (not ↓70% hours as headline); 客服 20-40% containment (not ≥40%→60-70%); 路線 ↑5% efficiency (not ↑5-15%); 辦公室 ↓20-25% doc time (not ↓30-50%, and drop the meeting-hours promise); ROI = method-not-promise (firm baseline unknown).
- **Rationale**: Director standing directive D3 + R2 require the conservative number as the *primary headline*, not a footnote. Each is web-anchored (PS-R1..R6) or explicitly flagged unverifiable at firm level (PS-R9). (Evidence: PS-F1, D3, web-search-mandate.)
- **Alternatives rejected**: Draft ranges as primary with a disclaimer — rejected by D3. Dropping the draft figures entirely — rejected; the contrast is required so the user sees the gap between pitch optimism and defensible floor.

## PS-D3 — DVF scores 4/3/3, no early-kill; binding constraint = Viability budget buffer
- **Decision**: Desirability 4, Viability 3, Feasibility 3. No dimension at 1/5 → no early-kill signal. Name the single binding constraint as Viability's near-zero contingency buffer against NT$200-300萬, driven by data-prep effort dominance.
- **Rationale**: Each score is evidence-backed in PS-F2 (PS-R8 demand pull; F5 budget thinness; PS-R7 data-prep >60%; R1 §0.4 buy-not-build). analysis-output-standard requires evidence per score. (Evidence: PS-F2.)
- **Alternatives rejected**: Desirability 5 — rejected; 中興 has shown no stated procurement intent (not-yet-pitched). Feasibility 4 — rejected; gated on unknown client data readiness, historically the failure point.

## PS-D4 — 10x Test: dual-axis verdict with mandatory SWITCHING COST RISK flag
- **Decision**: State the 10x result on two axes: ~10x vs. status quo (turnaround 4d→1d, optimal-vs-feasible); ~10-20% vs. sophisticated direct alternatives (buying Optibus directly / SI / in-house). Raise **SWITCHING COST RISK** on the second axis explicitly.
- **Rationale**: strategic-thinking-patterns 10x Test requires evidence and a SWITCHING COST RISK flag when improvement is marginal. The offering localizes Optibus-class engines, so vs. a buyer who could license those engines directly the delta is the 資料底座/飛輪/陪跑 wrapper, not the algorithm. (Evidence: PS-F3, PS-R1, PS-R5.)
- **Alternatives rejected**: Single "10x — yes" verdict — rejected as misleading; it hides the direct-alternative switching risk the buyer's CIO will raise.

## PS-D5 — Regulatory complexity = MEDIUM (PDPA + 勞基法/工會 vectors), with HIGH-leaning justification
- **Decision**: Flag **MEDIUM**, one-sentence justification naming 個資法 (票證/客服/差勤 personal data) and 勞基法/工會 (AI 排班 工時 + labor relations) as the elevating vectors.
- **Rationale**: product-discovery Step 7 + the data-intensive + labor-regulated nature. Not HIGH because no medical/securities/government-weapons surface; the two regulated surfaces are manageable with standard controls (去識別化, human-in-the-loop, transparent rules). (Evidence: PS-F4, R1 §7.)
- **Alternatives rejected**: LOW — rejected; personal-data + labor-law exposure exceeds an internal-tool baseline. HIGH — rejected; overstates relative to fintech/health where licensing gates market entry.

## PS-D6 — Scope held to five topics, depth-tiered, within NT$200-300萬 (Selective Expand honored)
- **Decision**: No sixth topic added. Depth tiers preserved exactly as the draft (排班/客服 → trial-ops; 路線 → report+model; 辦公室 → quick-win; 未來場景 → blueprint). Recommend the 基礎版 (~200萬) as the conservative-default anchor and 完整版 (~300萬) as the upside, reversing the draft's "推完整版" lean on conservative grounds.
- **Rationale**: D2 Selective Expand + F5 (完整版 ≈265-300萬 leaves ~zero buffer; data-prep overrun risk PS-R7). The draft recommends 完整版; the conservative stance flips the default to 基礎版-first with 路線 full-module as a gated upgrade, because that preserves contingency. (Evidence: PS-F1, PS-F5, F5, D2.)
- **Alternatives rejected**: Following the draft's 完整版 recommendation as default — rejected on conservative grounds (no buffer). Adding adjacent opportunities (literal Expand) — rejected per D2.

## PS-D7 — Success metrics: measurable + time-bound + baseline-gated
- **Decision**: Every success metric is stated as {conservative target} by {phase/month} measured against {a POC pre-baseline}, never as an absolute promise. ROI is expressed as "達標才擴張" gate logic, not a payback guarantee.
- **Rationale**: Quality criteria require measurable, time-bound metrics and reject vague ones; PS-R9 makes any firm-level absolute unverifiable pre-engagement. (Evidence: PS-F1 ROI row, PS-R9, R1 §6.)
- **Alternatives rejected**: Carrying the draft's 回收期 12-18 個月 as a success metric — rejected; unverifiable at firm level, would breach web-search-mandate as an unsourced firm claim.

---

## D9 — VERIFICATION OF PRODUCT DEFINITION (Planning Director, against D7 failure modes)

### Verdict: ACCEPTED (DONE_WITH_CONCERNS acknowledged; concerns are correctly surfaced, not defects)

Checked `deliverables/product-definition.md` (269 lines) against the five D7 predicted failure modes + analysis-output-standard + universal-analysis-discipline + worklog evidence chain. Result: all pass.

| D7 failure mode | Check result |
|---|---|
| Treats draft optimism as primary | PASS — every metric in §9 leads with conservative headline, draft value in a parallel "對照" column. 排班 cost ↓3-5% (PS-R1 anchored) replaces ↓70%; 客服 containment 20-40% with containment/deflection separated; 辦公室 meeting-hours promise REMOVED (PS-R6 RCT: no meeting-time drop); 路線 ↑5% low-end. |
| Skips PR/FAQ (new-idea mandatory) | PASS — §5 full customer Press Release + 5-question FAQ from 中興's perspective. |
| Scope drift / assumes >300萬 | PASS — §8 holds to five topics, depth-tiered; OUT list explicitly excludes 6th topic, production-grade全量, self-built engine, >NT$300萬. |
| <3 NOT-list entries / 10x without evidence | PASS — 5 NOT entries (§7); 10x Test dual-axis with PS-R1/R5 evidence + SWITCHING COST RISK flagged (§6). |
| Missing AOS header fields | PASS — Framework variant + Confidence (Medium, with basis) + Falsification condition + Data Sources (24 dated citations, PS-R1..R9) all present. |

Additional checks: Inversion Check ×8 + Second-Order Effects ×8 (one pair per analysis section, satisfies universal-analysis-discipline). Worklog evidence chain complete and attributed: references PS-R1..R9, findings PS-F1..F5, decisions PS-D1..D7. The single "我認為/我相信" string is the external-framing declaration quoting the prohibited phrases to state they are not used — not a leak. Spot-checked PS-R6 (M365 RCT) and PS-R1 (Optibus NLB): both genuinely support the conservative re-anchors attributed to them.

Two flagged concerns are correctly raised, NOT defects:
- Concern 1 (PS-D6 基礎版-first reversal) — addressed in D10 below.
- Concern 2 (回收期 unresolvable pre-engagement, PS-R9 negative finding) — RATIFIED. Reframing payback as "達標才擴張" gate logic is the correct conservative move; a firm-level payback number is unsourceable pre-engagement and would breach web-search-mandate. Financial Analyst will model ranges from POC-measured baselines, not promise a fixed payback.

---

## D10 — COORDINATION POSITION ON PS-D6 (基礎版-first reversal): RATIFIED

### Position: I RATIFY the Product Strategist's reversal — 基礎版 (~200萬) is the conservative DEFAULT anchor; 路線 full-module (完整版, ~300萬) becomes a Q2-Gate-conditioned upgrade, NOT the simultaneous-pitch default the draft recommended.

### Rationale (evidence-backed)
1. The draft's own §5.1 puts 完整版 at ≈265-300萬 — at or above the ceiling with effectively zero contingency. Under a mandatory conservative stance (D3), defaulting to a zero-buffer plan is indefensible.
2. The single largest cost-overrun driver is independently sourced: ML data preparation is >60% of effort [PS-R7, BigDATAwire, 2026-06-04], and 中興's data readiness is an unknown pre-engagement (PS-R9). A zero-buffer plan has no absorption capacity for the most probable overrun.
3. 基礎版-first + 路線-as-Q2-gated-upgrade is structurally aligned with the engagement's core methodology "達標才擴張" (R1 §4.3, §8.2). It converts the version choice from a pre-signature gamble into a gate decision backed by Q2-measured evidence — which is exactly the risk-capping logic the proposal sells to the client.
4. This is an optimization permitted under Selective Expand (an upward refinement of phasing, not a new topic and not a budget-inflating expansion).

### Falsification condition (what would flip me back to 完整版-default)
If the Market Analyst establishes that the 路線 module is the single most decision-maker-persuasive lever AND its omission from the opening pitch materially lowers win-probability (a revenue-credibility argument the draft makes in §3.3/§5.1), then the default could revert to 完整版 — but only if Financial Analyst simultaneously shows the buffer risk is tolerable (e.g., 中興 data is unusually clean, lowering the >60% data-prep burden). Both conditions must hold. This is exactly why the Group 1 dispatch instructs analysis of BOTH versions.

### Downstream impact (binding instruction to specialists)
- Primary analysis target = 基礎版 (~200萬). 完整版 (~300萬, 路線 full-module) analyzed as a Q2-gated UPGRADE variant.
- Financial Analyst: two P&Ls (基礎/完整) with sensitivity on data-prep overrun.
- Operations Planner: flexible team structure allowing 路線 full-module to be added post-Q2-Gate.
- Report Synthesizer (later): decision-maker variant must carry BOTH narratives ("先求穩" vs "交完整答卷") so the user can choose the on-stage framing.
- This dual-version instruction makes Group 1 robust to EITHER user answer on the 基礎/完整 checkpoint — no re-dispatch needed regardless of which version the user prefers.

### Note on the pending user checkpoint
The user is being asked (in parallel by the main session) to confirm the Product Definition including this 基礎版-first reversal. My ratification is the coordinator position; the user confirmation is a separate gate. Group 1 packages are prepared to work under either user answer, so package prep does not block on the user's response — but the actual Group 1 LAUNCH waits for the relayed user confirmation per full-automatic mode.
