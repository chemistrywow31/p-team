# References — Phase 2: Parallel Group 1 (Market / UX / Technical)

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-04
Shared worklog. Each specialist appends entries under its own namespace to avoid collision:
- Market Analyst: MA-R1, MA-R2, ...
- UX Strategist: UX-R1, UX-R2, ...
- Technical Architect: TA-R1, TA-R2, ...

Each entry must record: source identifier, content summary, retrieval date (web-search-mandate format
[Source name, URL, retrieved YYYY-MM-DD]), and how it was used. Upstream references already established
in phase-1 (R1 source draft, R2 user request, R3 team rules, PS-R1..R9) may be cited by ID without repetition.

---
(Specialists append below.)

---

## UX Strategist — Web-sourced references (all retrieved 2026-06-04)

These ground the conservative UX/adoption headline figures in `deliverables/ux-analysis.md`. Upstream PS-R3 (Botpress containment), PS-R4 (Giva FCR), PS-R6 (M365 Copilot RCT), PS-R7 (data-prep effort), PS-R8 (driver shortage), PS-R9 (firm scale unavailable) are reused by ID per phase-1 references.md.

### UX-R1 — Enterprise AI tool abandonment (adoption-failure base rate)
- **Source**: WalkMe (SAP) Digital Adoption report, via Yahoo Finance, "Companies Are Spending Millions On Enterprise AI Tools, But Employees Are Boycotting Them", https://finance.yahoo.com/sectors/technology/articles/companies-spending-millions-enterprise-ai-120104941.html, retrieved 2026-06-04. (Report dated April 2026.)
- **Content**: ">50% of workers abandon enterprise AI tools to perform tasks manually"; "37% do not use AI at all"; ~40% of spend underperformed. Primary cause = "fragmentation across applications" and "AI losing context"; CEO Dan Adika: "Most employees use it to rewrite an email or run a quick summary, then go back to doing things the old way. That's not adoption." Friction costs ~1 working day/week (51 days/yr).
- **How used**: Establishes the conservative base rate that the draft's 辦公室 週活躍 ≥60% target sits ABOVE — i.e., ≥60% sustained weekly active is an above-median outcome, not a default. Drives the 辦公室 adoption-realism downgrade and the "週活躍 is a Q1 gate risk" finding.

### UX-R2 — Containment-vs-deflection bands (UX failure-mode anchor)
- **Source**: Alhena.ai, "Chatbot Containment Rate: 70-90% Is the Target. Here's the Formula", https://alhena.ai/blog/ai-chatbot-containment-vs-deflection-rate/, retrieved 2026-06-04. Confirms PS-R3 (Botpress).
- **Content (verbatim)**: "Most chatbots start at 20–40% containment. Mature implementations reach 70–90%." Tiered: "Beginner bots: 20–40%... Intermediate bots: 40–70%... Advanced bots: 70–90%." Resolution-quality metric = "whether deflected customers return with the same issue."
- **How used**: Independent confirmation that the product-definition §9 conservative band (20-40% containment) is the *beginner/most-bots* band — appropriate for a POC, NOT a stretch. Anchors the containment-realism verdict.

### UX-R3 — Bot handoff quality / post-handover FCR (handoff failure mechanism)
- **Source**: LiveChatAI, "What Customers Really Want: Support Statistics 2025", https://livechatai.com/blog/customer-support-statistics-2025, retrieved 2026-06-04.
- **Content (verbatim)**: "post-handover FCR jumped +12–18% when agents received a bullet summary"; "72% say it's important to know when they're talking to an AI" (Salesforce); "64% will spend more if you resolve issues where they already are (in-channel)" (Zendesk).
- **How used**: Quantifies that handoff-context (the draft's "轉真人並附對話摘要" design) materially affects resolution — a bad/context-less handoff is the dominant 客服 UX failure mode. Supports the design-risk severity rating for handoff.

### UX-R4 — AI self-service trust erosion + CSAT failure cost (brand-risk anchor)
- **Source**: Supp.support summarizing Forrester, "Forrester Says One-Third of Brands Will Erode Trust with AI", https://supp.support/blog/forrester-brand-damage-ai-chatbots-2026, retrieved 2026-06-04. (Forrester 2026 B2C Marketing, CX & Digital Business Predictions.)
- **Content (verbatim)**: "one-third of brands will erode customer trust through poorly implemented AI self-service" in 2026; when failures occur "CSAT drops 8-15 points".
- **How used**: External anchor for the rider-facing (secondary user) risk: hallucinated 退改票/票價 answers crater CSAT. Sets the magnitude (8-15 pt CSAT drop) for the客服 hallucination design-risk. NOTE: the search-snippet "bot-only CSAT 87.6%" and a "Forrester +40-60% cost-per-ticket" figure could NOT be confirmed at a fetchable primary source and are therefore NOT cited (web-search-mandate compliance).

### UX-R5 — Employee resistance base rate (adoption-resistance anchor)
- **Source**: HR Dive summarizing Kyndryl, "Nearly half of CEOs say employees are resistant or even hostile to AI", https://www.hrdive.com/news/employers-employees-resistant-hostile-to-AI/749730/, retrieved 2026-06-04. (Kyndryl report, May 29, 2025.)
- **Content (verbatim)**: "45% of CEOs said most of their employees are resistant or even openly hostile to AI"; AI "pacesetters" (14% of companies, aligned workforces) were "29% less likely to cite fears about AI affecting employee engagement".
- **How used**: Quantifies that staff resistance to AI 排班/客服 is the modal case (45%), not a tail risk — directly validates draft §7 同仁抗拒 as a real, high-probability adoption barrier. The 14%-pacesetter gap shows alignment is achievable but uncommon.

### UX-R6 — Manager-support leverage on adoption (mitigation-efficacy anchor)
- **Source**: Gallup, "Manager Support Drives Employee AI Adoption", https://www.gallup.com/workplace/694682/manager-support-drives-employee-adoption.aspx, retrieved 2026-06-04. (Gallup, November 8, 2025.)
- **Content (verbatim)**: employees whose managers actively support AI are "2.1x more likely to use AI several times weekly", "8.8x more likely to agree AI helps them do their best work daily"; only "28% of employees... strongly agree their manager actively supports their team's use"; among non-users "44% believe AI cannot assist with their specific work".
- **How used**: Evidence that the draft's mitigations (種子用戶, 速贏-first) work ONLY if manager/SME sponsorship is secured — quantifies why "manager-led, role-specific value" is the decisive adoption lever, and why 44% role-fit skepticism must be pre-empted per surface.

---

## Technical Architect — Web-sourced references (Parallel Group 1, technical-feasibility)

Author: Technical Architect. All retrieved 2026-06-04. These ground the technical-feasibility assessment in `deliverables/technical-feasibility.md`. Phase-1 anchors PS-R1 (Optibus NLB), PS-R5 (MDPI route), PS-R6 (M365 Copilot), PS-R7 (data-prep >60%) reused by ID, not repeated.

### TA-R1 — TDX 運輸資料流通服務 access model and rate limits
- **Source**: TDX 運輸資料流通服務官網 + 新手指引, https://tdx.transportdata.tw/ and https://motc-ptx.gitbook.io/tdx-xin-shou-zhi-yin/ and https://noob.tw/tdx-api/, retrieved 2026-06-04.
- **Content**: TDX is 交通部's single-entry Open API portal covering 公路/軌道/航空/航運/自行車/路況/停車/圖資/觀光 static + dynamic data. Membership is free across three tiers; 一般會員 gets ~20,000 API calls/day; 非會員 limited to 50 trials/day on Swagger. OAuth2 (Client Id + Secret) auth. Covers 公車動態、站牌、班表 open data.
- **How used**: Confirms draft §1.3 claim that TDX provides a free public data substrate. Used to establish that *external* reference data (routes, stops, schedules, real-time vehicle position) is genuinely AI-Ready and low-cost to ingest — this is the part of the data foundation that is LOW risk. Distinguished sharply from 中興 *internal* operational data (票證/差勤/客服), which TDX does NOT provide and which is the actual risk.

### TA-R2 — 電子票證 OD-reconstruction accuracy and 上下車刷卡 policy (urban vs intercity)
- **Source**: 天下雜誌 "為何雙北要推『公車上下車刷卡』？實施後發生了什麼改變？", https://www.cw.com.tw/article/5102710 (article body 403-paywalled; figures from indexed search snippet) + 臺北市公車聯營管理委員會 https://www.busgroup.org.tw/tiro + 高雄市里程段次收費Q&A https://www.tbkc.gov.tw/, retrieved 2026-06-04.
- **Content**: Before 上下車雙刷, OD was inferred from boarding-tap timestamp + GPS dynamic data + transfer-point overlay; cross-referencing hundreds of millions of records reached **only ~70–80% accuracy**. After both-tap (前後門驗票機連線 + GPS), station-level passenger counts reach ~100% accuracy. Critically: **公路客運 / 國道客運 (4-digit route codes) uses 里程計費 (distance-based fare), so BOTH boarding AND alighting taps are mandatory** — passengers who miss a tap get card-locked. Urban flat-fare buses historically tap once.
- **How used**: Dual-edged, load-bearing finding for the 路線 module (TA-F3). GOOD news for an intercity operator like 中興: distance-based fare means OD is structurally captured at ~100% (both-tap), far better than the ~70–80% single-tap urban case — this lowers the 路線 OD-estimation technical risk relative to a city-bus assumption. Conditional on 中興 actually operating 里程計費 routes and being able to extract the alighting-tap field. Used to qualify the draft §3.3 "OD 推估" feasibility.

### TA-R3 — Optibus / commercial OR-engine licensing model (no public POC price)
- **Source**: Optibus product + third-party listings (Capterra, SoftwareAdvice, SoftwareFinder), https://optibus.com/product/scheduling/ , https://www.capterra.com/p/156197/Optibus-OnSchedule/ , https://softwarefinder.com/.../optibus, retrieved 2026-06-04.
- **Content**: Optibus uses "simple monthly pricing" bundling product + updates + support, **quoted per business need, NOT publicly listed**; no per-vehicle list price published; vendor directs to sales contact. Draft §5.2 independently estimates engine licensing at NT$30–80萬/yr scaled by fleet/driver count.
- **How used**: Establishes that commercial scheduling-engine licensing is a **negotiated, non-public cost** — a material unknown for the build-vs-buy matrix. Conservative stance: a POC-grade commercial license could consume a large fraction of the 排班 module's basic-version 50萬 line, OR be unavailable at POC scale, which is the trigger to consider an open-source OR engine (TA-R4) for the POC and defer commercial licensing to the post-POC 落地 phase.

### TA-R4 — Open-source OR engine viability (Google OR-Tools, Apache-2.0)
- **Source**: Google OR-Tools docs + GitHub + Wikipedia, https://developers.google.com/optimization , https://github.com/google/or-tools , https://en.wikipedia.org/wiki/OR-Tools , retrieved 2026-06-04.
- **Content**: OR-Tools is free/open-source under **Apache License 2.0 (free commercial use, no licensing fee)**; provides LP/MIP/CP/VRP solvers including the CP-SAT solver (repeatedly gold-medal in MiniZinc Challenge, competitive with or superior to commercial MIP solvers on many problems). Can plug commercial solvers (Gurobi/CPLEX/Xpress) or stay fully open (SCIP/GLPK/CP-SAT). Production-promotable via CI/CD.
- **How used**: Provides the POC-stage build-vs-buy alternative for the 排班 OR engine: at POC scale, an OR-Tools-based localized model removes the licensing-cost unknown entirely (zero license fee) at the cost of more in-house OR-engineering effort. This is the lever that lets the 排班 module fit the budget if commercial licensing proves prohibitive at POC.

### TA-R5 — Vehicle/crew scheduling computational complexity (NP-hard)
- **Source**: Aggregated peer-reviewed sources via search — Springer J. Heuristics, ScienceDirect, ACM, ResearchGate (bus driver scheduling / rostering / integrated vehicle-crew scheduling), retrieved 2026-06-04. Representative: link.springer.com/article/10.1007/s10732-010-9141-3 ; sciencedirect.com/science/article/abs/pii/S0305054821000605.
- **Content**: Vehicle-and-crew scheduling and bus-driver rostering are **NP-hard combinatorial optimization problems**; exact branch-and-bound (Gurobi) can be computationally intractable at real-world scale; column generation + metaheuristics (tabu search, simulated annealing, GRASP, LNS) are standard for large instances. Confirms draft §0.4 (OR: MILP/metaheuristics) and §3.1 (組合爆炸).
- **How used**: Establishes that the 排班 problem is well-understood mathematically (TRL-high as a problem class) but solution *quality and runtime are sensitive to constraint encoding and instance size* — the real technical risk is constraint modeling (隱性規則萃取) and convergence on 中興's specific 法規+工會+偏好 constraints, not algorithmic novelty. Supports rating 排班 engine as buy/localize (mature) but flagging constraint-modeling effort as the dominant 排班 cost.

### TA-R6 — LLM API token pricing (客服 + 辦公室 cost basis)
- **Source**: OpenAI API pricing + aggregators, https://openai.com/api/pricing/ , https://pricepertoken.com/pricing-page/model/openai-gpt-4.1 , https://www.cloudzero.com/blog/openai-pricing/ , retrieved 2026-06-04.
- **Content**: GPT-4o = US$2.50/M input, US$10/M output; GPT-4.1 (recommended production model) = **US$2.00/M input, US$8.00/M output**, 1M-token context. Prompt-prefix caching bills cached input at 50% off. RAG inflates token count via retrieved context + history; caching mitigates shared prefixes.
- **How used**: Grounds the LLM-token cost line for 客服 (§5.1 basic 35萬) and 辦公室. Used to compute an order-of-magnitude POC token budget and to argue token cost is a *small, variable, controllable* line vs. the dominant *fixed* cost of knowledge-base curation + dialogue QA — i.e., LLM tokens are NOT the budget risk; data/KB prep is.

### TA-R7 — RAG / chatbot build-vs-buy benchmarks + open-source RAG stack
- **Source**: Aggregated — sitegpt.ai enterprise chatbot cost guide, botpress pricing, AWS/ZenML/PingCAP vector-DB guides, https://sitegpt.ai/blog/enterprise-ai-chatbot-platforms-cost-guide , https://www.zenml.io/blog/vector-databases-for-rag , retrieved 2026-06-04.
- **Content**: Off-the-shelf live-chat/FAQ platforms US$50–300/seat/mo; custom build justified when the bot must search internal docs, call CRM/ERP/booking APIs, run multi-step workflows (中興's exact case). High-volume custom (5,000+ conv/mo) ≈ US$2,000–10,000 upfront + US$160–375/mo + US$7,500–10,000/yr maintenance + US$200–1,000/mo infra. Botpress: free sandbox, self-hostable Node.js, US$50/editor/mo, built-in RAG. pgvector (Apache/PostgreSQL ext), Chroma, Qdrant, Milvus = free/open-source vector stores; LangChain/LlamaIndex/Dify orchestration. KB ingestion (chunking, tables, dedup, retrieval-quality testing) is routinely underestimated.
- **How used**: Grounds 客服 build-vs-buy: BUY the platform/framework layer (Botpress or LangChain/LlamaIndex + pgvector), BUILD the 中興-specific RAG knowledge base + tool-calling + guardrails. Confirms the dominant 客服 cost and risk is KB ingestion + dialogue QA, not platform license — directly reinforces PS-R7 (data prep >60%) at the module level.

---

## Market Analyst — Web-sourced references (Phase 2, Market Analysis)

Author: Market Analyst. All retrieved 2026-06-04. Phase-1 PS-R1..R9 reused by ID where applicable.

### MA-R1 — Optibus platform scale (UPDATE to PS-R2; supersedes draft "1,000+ cities")
- **Source**: Optibus, "Santiago becomes the 1000th city…" + homepage, https://blog.optibus.com/announcements/santiago-becomes-the-1000th-city-to-plan-public-transportation-using-optibus and https://optibus.com/, retrieved 2026-06-04.
- **Content**: Santiago was the 1,000th city in **Feb 2022**. Optibus is now used in **7,000+ cities across 35 countries** (cloud-native planning/scheduling/rostering/ops). One million optimizations milestone reached.
- **How used**: The draft's "1,000+ cities/業者" (§1.2) is outdated ~4 years; actual scale 7,000+/35 countries. Strengthens international validation (Desirability) but sharpens SWITCHING COST RISK — direct-buy alternative is a globally entrenched vendor.

### MA-R2 — Optibus NLB roster savings, precise band (corroborates PS-R1)
- **Source**: Optibus, "Saving $130K and Maintaining 100% Compliance", https://optibus.com/case/saving-130k-and-maintaining-100-compliance-with-regulations/, retrieved 2026-06-04.
- **Content**: NLB ~US$130K/yr savings, **~5% reduction in paid time** for a given service level, 100% compliance, schedule update 4 days→1 day. Roster optimization saves **2-5% of all labor-related operating expenses**; the draft's 15% figure is **NOT present** in the NLB case.
- **How used**: Confirms product-definition AI 排班 conservative headline (cost down 3-5%) is correctly anchored; draft's down-70%/down-10-20%/up-15% unsupported at case level. Locks conservative cost band 2-5%.

### MA-R3 — Taiwan bus driver shortage, latest (UPDATE to PS-R8 — shortage WORSENED)
- **Source**: Yahoo/TVBS "客運大缺工2215名"; PTS 726334, https://tw.news.yahoo.com/客運大缺工2215名-月薪9萬-1-3靠加班-駕駛年齡上限擬放寬-070717322.html and https://news.pts.org.tw/article/726334, retrieved 2026-06-04. Supporting: 知新聞, UDN.
- **Content**: Driver shortage now **2,215 vacancies (772 公路客運 + 1,443 市區客運)** — UP from Dec-2025's 2,028 (661 公路客運) in PS-R8. Salary NT$6-10萬/月 (~1/3 from overtime); 駕駛年齡上限擬放寬.
- **How used**: Structural demand driver INTENSIFYING, not easing. Strengthens Desirability + timing. "1/3 of pay is overtime" supports AI 排班 cost-reduction thesis (overtime = squeezable cost).

### MA-R4 — Taiwan 2030 bus electrification policy (verifies draft §1.3/§3.5)
- **Source**: 行政院 "2030年客運車輛電動化推動計畫"; 環境資訊中心; 大紀元; 成運汽車, https://www.ey.gov.tw/Page/5A8A0CB5B41DA11E/fbaa04ca-a430-48e7-8ba1-0b35d1dc4879 and https://e-info.org.tw/node/235523, retrieved 2026-06-04.
- **Content**: **NT$643億 program (交通部 451億 + 環境部 192億)**; target 14,500 電動大客車 by 2030 (市區 11,700 + 一般公路/國道 2,800). Behind schedule: ~1,906-1,926 電動公車 end-2024 vs 3,300 target; 市區普及率 25% (2024). Electric bus ≈ NT$1,100萬 vs diesel ≈ NT$300萬.
- **How used**: Confirms 2030 電動化 as real, funded tailwind creating a future energy/charging-scheduling need (draft §3.5). Behind-schedule reality (18% vs target) tempers timing — electrification adjacency is a 3-5yr option, not imminent.

### MA-R5 — Global public-transit software market size (top-down anchor)
- **Source**: Maximize Market Research; market.us; Spherical Insights; Dataintelo, https://www.maximizemarketresearch.com/market-report/global-public-transportation-software-market/97294/ and https://market.us/report/smart-public-transportation-market/, retrieved 2026-06-04.
- **Content**: Pure public-transport **software**: US$0.852B (2025) CAGR 6.23% → US$1.3B (2032) [narrow]; alts US$5.67B (2024) CAGR 8.2% and US$10B (2024) CAGR 9.6% [broader]. **Dispatch-software segment**: US$2.5B (2023) → US$5.8B (2032) CAGR 9.5%. **Smart public transportation** (broad, incl. hardware): US$130.9B (2025) CAGR 14.2%.
- **How used**: Top-down TAM anchor. Narrow software figure (US$0.85-2.5B, CAGR 6-10%) is the relevant universe for scheduling/route/dispatch+data-engine engagements. CAGR 6-14% confirms GROWTH-stage. Used to derive Taiwan-filtered TAM.

### MA-R6 — Via Transportation contract value + scale (bottom-up ARPU anchor)
- **Source**: Civic IQ "Via Government Contracts: Microtransit Market Analysis 2025"; Sacra; CB Insights; AInvest, https://blogs.civiciq.com/2026/01/28/via-transportation-government-contracts-microtransit-market-analysis-2025/ and https://sacra.com/c/via-transportation/, retrieved 2026-06-04.
- **Content**: Via valued **US$3.65B** (IPO Sept-2025, raised $493M); **689+ government clients**; **24% global microtransit share**; 2024 revenue **US$337.6M** (+35.6% YoY); **average contract value US$500K-2.5M** (software-only → turnkey-with-drivers). Remix acquired US$100M (Mar-2025) = fixed-route planning + scheduling + rostering + street planning.
- **How used**: Best bottom-up ARPU anchor for a transit-tech B2B engagement. US$500K-2.5M (≈NT$16M-80M) is turnkey band; software-only/POC engagements (like 中興 NT$2-3M) sit at/below the low end. Confirms Via/Remix bundles the exact route+scheduling capability this proposal localizes.

### MA-R7 — Singapore LTA on-demand bus trial result (case verification + conservative caveat)
- **Source**: LTA "Conclusion of Trial for On-Demand Public Buses", https://www.lta.gov.sg/content/ltagov/en/newsroom/2019/5/2/conclusion-of-trial-for-on-demand-public-buses.html; Trapeze "Leveraging AI to future-proof Singapore's bus network", retrieved 2026-06-04.
- **Content**: ODPB trial (Dec-2018-Jun-2019): **operated mileage 18% lower** vs fixed services, BUT **"currently less cost effective compared to regular bus services due to high software development costs"**.
- **How used**: Verifies draft 新加坡 LTA claim (§1.2) AND surfaces a conservative caveat the draft omits: DRT/on-demand NOT cost-effective at trial despite mileage savings. Tempers 未來場景 DRT narrative (§3.5).

### MA-R8 — 深圳巴士集團 + 云天励飞 route-optimization result (case verification)
- **Source**: 云天励飞 "AI助力深圳巴士集团公交线网优化", https://www.intellif.com/int/news/233.html, retrieved 2026-06-04.
- **Content**: OD analysis on **5,800+ buses**; 客流採集準確率 96%; **綜合運營成本降低 7%**; 線路車輛平均周轉率 +20%; 21% travel-time saving for 70% of passengers; fully electrified since 2017.
- **How used**: Verifies 深圳巴士 claim (§1.2); independent route-optimization cost anchor (**~7% operating cost reduction**) bracketing the conservative 5% headline (PS-R5 German ~11% upper; 深圳 7% middle). Confirms 5% floor is defensible.

### MA-R9 — Taiwan bus operator landscape (bottom-up SAM denominator)
- **Source**: 維基百科 "臺灣汽車客運", https://zh.wikipedia.org/zh-tw/臺灣汽車客運; 公路局統計查詢網 (家數 tracked since ROC100, exact count portal-gated), https://stat.thb.gov.tw/, retrieved 2026-06-04.
- **Content**: 國道客運: 國光、統聯、和欣 (3 widest) + 首都、日統 + smaller → ~15-20 operators. 一般公路客運: every county/city has operators → ~30-40. 市區客運: 22 regions → ~40-50. Exact aggregate count behind 公路局 portal.
- **How used**: Bottom-up SAM denominator. Conservatively **~40-60 operators** have scale to be candidate buyers; a smaller subset (~10-15 mid-large operators/groups) realistically have budget+data maturity in a 3-yr window. Exact count flagged portal-gated — sized as a range.

### MA-R10 — 中興客運 is part of 中興巴士集團 (buyer-context; load-bearing for SAM/SOM + paranoid scan)
- **Source**: 維基百科 "中興巴士"; csgroup-bus.com.tw, https://zh.wikipedia.org/zh-tw/中興巴士, retrieved 2026-06-04.
- **Content**: 中興大業巴士 operates 台北市聯營公車 + 新北市公車 + 公路客運 + 國道客運. Part of **中興巴士集團** alongside 基隆客運、指南客運、光華巴士、淡水客運、新北客運、**統聯客運**、亞捷租賃.
- **How used**: Reshapes SAM/SOM + paranoid scan. (a) Buyer is a multi-operator GROUP — successful POC could expand group-wide (raises SOM ceiling); (b) sister company 統聯客運 is a major 國道客運 operator — group standardization is either the expansion prize OR a reason the group builds shared in-house capability (paranoid scan #1). 中興's firm scale still private (PS-R9 stands).

### MA-R11 — Taiwan smart-transport policy + digital-transformation subsidy (channel/timing)
- **Source**: 行政院 "智慧運輸系統發展建設計畫"; 經濟部商業發展署數位轉型補助, https://www.ey.gov.tw/Page/5A8A0CB5B41DA11E/2ae9fc87-fd14-424b-97ab-c71e6440410d, retrieved 2026-06-04.
- **Content**: 智慧運輸系統發展建設計畫 ~NT$43億 (110-113年 phase 2), now 114-117年 phase. 數位轉型補助 (商業服務業): AI 普及應用 category, subsidy ≤50% of cost, max **NT$800萬/case**.
- **How used**: Confirms policy tailwind + financing channel (subsidy could offset part of NT$200-300萬). Strengthens timing. Double-edge: subsidized programs can invite SI competition (paranoid scan).
