# References — Phase 1: Intake & Product Definition

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-03
Coordinator: Planning Director

## Internal Sources

### R1 — User v1.0 planning draft
- **Source**: `/Users/wow/wrk/side_proj/A-Team/teams/p-team/中興客運_AI合作提案_規劃分析.md` (v1.0, dated 2026-06-03)
- **Content**: Full AI cooperation proposal draft to 中興客運 (Chung Hsing Bus). Contains §0 strategy/requirement analysis, §1 trend research with international case studies, §2 AI Ready Data five-stage flywheel methodology, §3 five-topic detailed plans (AI 排班 / AI 客服 / AI 路線分析 / 辦公室效率 / 未來場景), §4 one-year four-quarter roadmap, §5 cost tables (基礎版 ~200萬 / 完整版 ~300萬, plus annual maintenance ~150–280萬), §6 KPI acceptance targets, §7 risk register, §8 cooperation model, §9 slide outline (18–22 pages).
- **How used**: Primary input for intake classification and the basis for the conservative re-estimation. Every benefit claim in this document is treated as an optimistic upper bound to be challenged against web-sourced evidence.

### R2 — User request / project parameters (this run)
- **Source**: Main-session dispatch instructions, 2026-06-03.
- **Content**: Proposer (乙方) instruction — "完整評估報告內容，用比較保守的方式估算可行性，再優化規劃，給出完整規劃報告" for a pitch deck to 中興客運 management. Specifies: conservative stance (mandatory, not preference), budget NT$200–300萬/1yr as 甲方命題 (client-stated premise, must work within it), full-automatic interaction mode, Traditional Chinese deliverables, preserve "five topics covered / depth tiered" strategy unless evidence shows it wrong, decision-maker report must map to a slide narrative.
- **How used**: Defines analysis stance, budget constraint, interaction mode, language, and end-use. Drives classification of entry scenario from the proposer's standpoint.

### R3 — Team CLAUDE.md + rules
- **Source**: `/Users/wow/wrk/side_proj/A-Team/teams/p-team/CLAUDE.md` and `.claude/rules/*`
- **Content**: Pipeline definition, interaction mode behaviors, web-search-mandate, stage-gate-discipline, coordinator-cognitive-patterns, communication-protocol, file-ownership, analysis-output-standard, strategic-thinking-patterns, universal-analysis-discipline, report-quality-standard, process-review-framework.
- **How used**: Governs the entire orchestration — classification fields, gate vocabulary and thresholds, dispatch format, conservative-evidence requirements.

## Claims in R1 flagged for web-sourced verification (handed to specialists, not verified by coordinator)

The following quantitative claims from R1 are recorded here as items requiring web-sourced verification per web-search-mandate. The Planning Director does NOT verify these — they are passed to the relevant specialists. Listed so the evidence chain is explicit:

- 排班工時 ↓70%; 加班/空班成本 ↓10–20% (§3.1, §6) — Operations / Financial / Technical
- 客服自動分流率 ≥40% → 成熟 60–70%; 高重複問題佔話務 60–80% (§3.2, §6) — UX / Operations / Market
- 路線效率 ↑5–15%; 空車里程 ↓ (§3.3, §6) — Market / Financial
- 辦公室人時 ↓30–50%; 週活躍 ≥60% (§3.4, §6) — Operations / UX
- 回收期 12–18 個月; 維運費為 POC 的 60–80%; 第2–3年維運降 15–25% (§5.2, §5.3) — Financial
- Optibus 1,000+ cities, 5–15% cost savings (§1.2, §3.1) — Market / Technical
- Via / Remix / 新加坡 LTA / TfL / 深圳巴士 case-study claims (§1.2) — Market
- TDX / 電子票證 data-availability claims (§1.3) — Technical
- 2030 公車全面電動化政策 (§1.3, §3.5) — Market / Risk

Retrieval dates to be recorded by each specialist at time of search.

---

## Product Strategist — Web-sourced references (first pass, Product Definition)

Author: Product Strategist. All retrieved 2026-06-04. These ground the conservative headline numbers in `deliverables/product-definition.md`.

### PS-R1 — Optibus New Lantao Bus (NLB) case study
- **Source**: Optibus, "Saving $130K and Maintaining 100% Compliance With Regulations", https://optibus.com/case/saving-130k-and-maintaining-100-compliance-with-regulations/, retrieved 2026-06-04.
- **Content**: NLB (subsidiary of Kwoon Chung Bus Holdings) achieved ~US$130,000/yr savings, **~5% reduction in paid time to operate a given service level**, **100% regulatory compliance**, and schedule-update turnaround cut from 4 days to 1 day (4x faster).
- **How used**: This is the single most defensible international anchor for the AI 排班 module. The ~5% paid-time/operating-cost reduction replaces the draft's "排班工時 ↓70%" as the conservative headline. Note: 5% is *paid operating time* (a cost base), whereas 70% in the draft is *scheduler clerical hours* (a different, smaller base) — both are reported, but the cost-relevant figure is anchored to 5%.

### PS-R2 — Optibus platform scale + savings ranges
- **Source**: Optibus blog, "AI-Powered Public Transportation Gains Momentum as Optibus Platform hits One Million Optimizations", https://blog.optibus.com/ai-powered-public-transportation-gains-momentum-as-optibus-platform-hits-one-million-optimizations, retrieved 2026-06-04. Supporting: search-aggregated ranges (AI scheduling cuts overtime 15-30%; operational efficiency 8-12% from reduced deadhead/fuel; West Coast Motors automated 60% of scheduling work).
- **How used**: Supports the draft's "加班/空班成本 ↓10-20%" as plausible (overtime 15-30% range brackets it) and the "5-15% 營運成本" range. Conservative headline anchored to the low end (overtime ↓10%, operating cost ↓5%).

### PS-R3 — AI customer-service containment/deflection benchmarks
- **Source**: Botpress, "Complete Guide to Chatbot Containment Rates [2025]", https://botpress.com/en/blog/containment-rate, retrieved 2026-06-04. Supporting: Alhena.ai containment-vs-deflection definitions, same retrieval date.
- **Content**: Most chatbots contain **20-40%** of conversations; industry standard ~50%; leaders reach 70-90%. Containment (resolved bot-only) ≠ deflection (total contacts avoided). LLM-powered bots outperform intent classifiers. Customer-facing hallucination rate target <5%; accuracy target ≥80%. Recontact within 24-72h is the truest "unresolved" signal even when containment looks good.
- **How used**: Conservative headline for AI 客服 = **20-40% containment in POC** (most-bots band), not the draft's ≥40%→60-70%. The 60-70% figure is reframed as a *mature-state ceiling reached only by leaders*, with explicit separation of containment vs deflection per the draft's own F4 critique.

### PS-R4 — Call-center repetitive-inquiry share + first-call resolution
- **Source**: Giva, "List of 24 Top Call Center Statistics for 2026", https://www.givainc.com/blog/call-center-statistics/, retrieved 2026-06-04. Supporting: search-aggregated FCR benchmarks.
- **Content**: Customer-service roles have ~80% automation *potential*; routine/transactional inquiries are a substantial share; first-call resolution benchmarks land at **70-79%** (i.e., 20-30% need follow-up/repeat contact).
- **How used**: Validates the draft's "高重複問題佔話務 60-80%" as within range for the *automatable-potential* framing, but distinguishes potential from realised containment. Conservative stance: high-repetition share is an opportunity ceiling, not a guaranteed deflection rate.

### PS-R5 — Public-transit route optimization efficiency gains
- **Source**: MDPI Mathematics, "AI-Driven Optimization for Efficient Public Bus Operations", https://doi.org/10.3390/math13203249, retrieved 2026-06-04. Supporting: aggregated German fleet study (~11% fleet-expense reduction), wait-time/bunching reduction ~30%.
- **Content**: AI route/load optimization reduced fleet expenses ~11% (German study); minute-level departure adjustment cuts bunching and wait times ~30% without fleet increase. (These are operational, not pure ridership-revenue, gains.)
- **How used**: Brackets the draft's "路線效率 ↑5-15%". Conservative headline = **load/operating-efficiency ↑5%** (low end), with ~11% as the upper observed case. Wait-time 30% is noted as a service-quality (not direct revenue) effect, kept out of the headline ROI to avoid conflation.

### PS-R6 — Generative-AI office/document productivity (RCT-grade)
- **Source**: Microsoft Research / arXiv 2504.11443, "Early Impacts of M365 Copilot" (56-firm randomized license allocation, 6,000+ workers, 6+ months telemetry), https://arxiv.org/pdf/2504.11443, retrieved 2026-06-04. Supporting: arXiv 2504.11436 "Shifting Work Patterns with Generative AI" (25% email-processing-time reduction; ~2 fewer email-hours/week).
- **Content**: When a worker is primary editor, documents completed ~half a day faster on average (nearly a full day for regular Copilot users) against a 7-day average completion time. Email processing time ↓~25%. **Meeting time did NOT fall** — efficiency was reabsorbed into more meetings.
- **How used**: Conservative headline for 辦公室效率 = **document/admin task time ↓20-25%** (RCT-anchored), not the draft's 30-50%. Critically, the "meeting time saved" sub-claim is flagged: the strongest RCT found NO net meeting-time reduction, so any 會議 Agent benefit must be measured as output quality, not hours saved.

### PS-R7 — Data preparation share of ML effort
- **Source**: BigDATAwire/HPCwire, "Data Prep Still Dominates Data Scientists' Time, Survey Finds" (Anaconda 2020 survey), https://www.hpcwire.com/bigdatawire/2020/07/06/data-prep-still-dominates-data-scientists-time-survey-finds/, retrieved 2026-06-04.
- **Content**: Data preparation/cleaning historically cited at ~80% of data-scientist time; modern assessments place it at **>60%** of total ML project effort.
- **How used**: Confirms the draft's "資料整理通常佔全案 50-60% 工時" is, if anything, slightly conservative. Used to justify the schedule/cost risk: the data-foundation phase (Q1) is the dominant cost driver and the most likely overrun source within a fixed NT$200-300萬 envelope.

### PS-R8 — Taiwan bus driver shortage (industry driver)
- **Source**: PTS News, "大客車駕駛缺工5千人 交部研議僑外、移工任駕駛", https://news.pts.org.tw/article/721050, retrieved 2026-06-04. Supporting: 104職場力 blog (交通部 NT$7.3億 運價補貼); UDN (僑外生駕駛起薪5萬).
- **Content**: As of Dec 2025, **2,028 vacant bus-driver positions** nationwide (1,367 municipal + **661 intercity/公路客運**); 交通部 provides ~NT$7.3億/yr service-rate subsidy; foreign-graduate drivers opened at min NT$50,000/month; female-driver share rose 2.19%→3.48% over a decade.
- **How used**: Quantifies the demand driver behind AI 排班 (driver scarcity makes every scheduled hour precious → optimization value is real, not speculative). 中興客運 as an intercity/國道 operator sits in the 661-vacancy intercity segment. This is a verified, dated market-pull signal.

### PS-R9 — 中興客運 firm-specific scale (NEGATIVE finding)
- **Source**: Web search across taiwanbus.tw, tourism.gov, Wikipedia, 2026-06-04 — no usable public English/aggregated data on 中興客運's fleet size, route count, driver headcount, or call volume.
- **Content**: 中興客運's operating scale is **not retrievable from public secondary sources**. (It is a real Taiwan operator but under-documented in indexed English sources.)
- **How used**: This negative result is itself load-bearing: every firm-specific ROI number (年加班費, 月話務量, 車輛數, 駕駛數) MUST be obtained from the client at the Q1 資料盤點工作坊. No defensible payback figure can be stated pre-engagement. Directly supports flagging the draft's "回收期 12-18 個月" as [UNVERIFIED at firm level] and reframing it as a method, not a promise.
