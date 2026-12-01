## Candidate C35 — Code Archaeology (LLM-Driven Legacy System Understanding Agent)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth).

### Demand Evidence

1. **COBOL processes $3 trillion in daily financial transactions and powers 43% of global banking systems, 95% of US ATM transactions**. Core infrastructure scale. [[metaintro — $3 Trillion Code](https://www.metaintro.com/blog/cobol-developer-shortage-legacy-systems-career-opportunity-2026) + [CAST Software](https://www.castsoftware.com/pulse/why-cobol-still-dominates-banking-and-how-to-modernize), retrieved 2026-04-21]
2. **Legacy modernization market estimated at $98B-$500B**: wide range but both numbers are massive. Average modernization project cost dropped from $9.1M (2024) to $7.2M (2025) due to AI — still multi-million-dollar engagements. [[guvi.in COBOL 2026](https://www.guvi.in/blog/ai-and-cobol-modernization/), retrieved 2026-04-21]
3. **Developer shortage is acute**: only 11.5% of COBOL programmers are under 35; demand growing 15% per decade; "hundreds of open COBOL positions across banking, government, insurance, healthcare" per Indeed/Dice (March 2026). Retiring workforce creates forced-demand. [[metaintro](https://www.metaintro.com/blog/cobol-developer-shortage-legacy-systems-career-opportunity-2026) + [BizTech](https://biztechmagazine.com/article/2025/04/how-financial-services-companies-can-maintain-mainframes-cobol-experts-retire), retrieved 2026-04-21]
4. **Anthropic's Feb 23 2026 COBOL capability announcement caused IBM stock to drop 13% in a single session** — a market-moving signal that AI-driven legacy analysis is recognized by equity markets as a disruptive force. [[domain-b 2026](https://www.domain-b.com/technology/information-technology/ai-cobol-mainframe-modernization-2026), retrieved 2026-04-21]
5. **ICSE 2026 has an entire workshop track (FinanSE) dedicated to AI-assisted legacy documentation**: "LLM-Assisted Retro-Documentation for Legacy COBOL Applications in Banking" — academic validation of the category. [[ICSE 2026 FinanSE](https://conf.researchr.org/details/icse-2026/finanse-2026-papers/4/LLM-Assisted-Retro-Documentation-for-Legacy-COBOL-Applications-in-Banking), retrieved 2026-04-21]

### User Population Order-of-Magnitude

**Ballpark: tens of thousands of enterprise developers**, reaching hundreds of thousands when counting consultants.

Proxies:
- US alone has ~70% of banks running legacy systems → hundreds of enterprise modernization teams, each with 10-50+ engineers
- IBM mainframe COBOL developers average $125,525/year → workforce size in tens of thousands in US alone
- Modernization consulting firms (Accenture, TCS, Infosys, IBM Consulting, Kodesage, Kyndryl) employ hundreds of thousands of engineers working on legacy codebases; all are candidate users
- Adjacent: Delphi, VB6, PowerBuilder, AS/400 codebases are equally legacy and underserved — multi-million-dev total population

### Demand Signal Strength

**Classification: STRONG** (within enterprise segment) / **MODERATE** (for OSS indie audience).

The evidence supports STRONG commercial demand at High confidence, but MODERATE OSS-community attention demand at Medium confidence because: (1) the $3T/day + $500B modernization market is real and validated by equity markets; (2) however, OSS indie projects rarely compete with consulting incumbents (Accenture, Kyndryl, Kodesage already in-market); (3) the community-attention dimension is weaker than C1/C3 — HN and r/programming care about COBOL more academically than emotionally; (4) for Willy's digital-asset motivation, C35 generates strong Learning Value (4.8 per Phase 2 scoring) but modest star trajectory because indie COBOL tooling has a small cheering audience.

### Why Not Dominated Yet (2 hypotheses)

**Hypothesis 1**: Enterprise legacy modernization is dominated by consulting firms (Accenture, IBM Consulting, Kodesage, Kyndryl) with customer access and regulatory credentials that indie OSS cannot replicate. The gap for OSS is at the "pre-consulting" stage — letting a single engineer read and understand a 30-year codebase before making the decision to engage consulting. Evidence: Kodesage (kodesage.ai) ships commercial AI legacy understanding; Microsoft "how we use AI agents for COBOL migration" is an internal Azure play. No community-attention OSS covers this. [[kodesage.ai](https://kodesage.ai/blog/cobol-modernization), retrieved 2026-04-21]

**Hypothesis 2**: COBOL (Delphi/VB6/AS400) codebases are proprietary — they rarely appear on GitHub and cannot be used for model training. An OSS tool that works well needs either (a) synthetic training data (curated example codebases) or (b) works at inference time via long-context reasoning (1M+ context). Evidence: Long-context breakthroughs in Gemini 3 and Claude 4 make (b) tractable only as of 2025-2026. So the category opened in the last 12 months and hasn't yet been claimed. Phase 1 F finding on 1M+ context alignment.

### Adjacent Market Threats (Paranoid Scan)

- **Substitute products**: (1) Kodesage (closed commercial) is the direct competitor in AI legacy understanding. (2) Microsoft's Azure COBOL migration services absorb enterprise demand with ecosystem gravity. (3) Anthropic's own "Claude for Code" COBOL capability (Feb 2026) sets the floor for what Anthropic itself would productize. (4) IBM's Watsonx Code Assistant specifically targets COBOL — first-mover with mainframe credibility.
- **Potential new entrants (12 months)**: (1) Anthropic expands Claude COBOL capability from "analyze code" to "hosted modernization agent." (2) GitHub ships "Copilot for Legacy" targeting mainframe workloads with its enterprise customer base. (3) Accenture or Kyndryl open-sources a lightweight version of their internal tooling to capture developer mindshare. (4) **Non-obvious entrant**: A mainframe-native vendor (BMC, Broadcom/Mainframe Software Division) who already sells to the target enterprises adds AI legacy analysis as a feature.
- **Technology shifts**: (1) If frontier models gain native 10M+ context, a typical legacy system fits in one prompt and the "archaeology" task reduces to prompt engineering — commoditizing the workflow. (2) If legacy-to-modern transpilers (COBOL-to-Java) mature, the "understand first" stage collapses into "translate and re-test." (3) Regulatory pressure on COBOL retirement (FFIEC, OSFI guidance changes) could force mandatory timelines that favor enterprise-grade tools over OSS indie.

### Confidence Level

**Medium-High confidence.** Market size + workforce demographics + Anthropic COBOL announcement + ICSE 2026 workshop track = robust validation. Uncertainty on indie OSS vs. enterprise-consulting dominance.

### Falsification Condition

Demand validation for C35 is wrong if (a) enterprise legacy modernization stays fully captured by consulting firms and OSS never gains enterprise foothold, OR (b) Anthropic/Microsoft ship dominant hosted COBOL-agent services that absorb all practitioner value, OR (c) mainframe retirement accelerates beyond 10-year horizon (regulatory/cost pressure) and "understanding" the legacy becomes moot.

### Inversion Check

Demand could be overestimated under three conditions. First, the indie OSS audience (HN, GitHub stars) is small in the enterprise-modernization niche — most of the target users don't follow GitHub for tooling, they follow Gartner reports and consulting firm RFPs, which means C35's community-attention score may be lower than indicated. Second, the COBOL-as-indicator problem: legacy modernization projects take 2-7 years and involve regulatory sign-off — an indie OSS project is unlikely to be trusted for this scale of engagement, limiting real adoption despite technical validity. Third, the Delphi / VB6 / AS400 adjacency may not convert — those codebase owners are typically small-business IT and could be a different user profile from the COBOL-banking enterprise segment, which means the "legacy in general" target may be two separate markets rather than one.

### Second-Order Effects

If demand is correctly estimated, three downstream effects follow. First, an OSS tool that demonstrably understands a 30-year-old COBOL codebase would be widely covered in fintech / enterprise trade press (American Banker, Finextra), generating outsized attention relative to GitHub stars and driving consulting-firm inquiries — a non-obvious monetization path even for an OSS-motivated author. Second, the tool's output format ("domain model + top 50 things new dev needs to know") could become a standard artifact template for technology due diligence during M&A and divestitures, which is a high-value enterprise use case beyond modernization itself. Third, Anthropic's Claude-for-Code team would likely notice an effective OSS reference implementation and either acquire/hire the author or upstream the capability — either outcome is highly attention-positive, aligning with Willy's digital-asset motivation. Among all 11 candidates, C35 has the highest commercial-adjacent-attention potential despite being OSS-first.
