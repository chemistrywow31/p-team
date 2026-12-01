## Candidate C24 — Paper2Code Desktop Research Tool

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth).

### Demand Evidence

1. **Paper2Code academic framework exists but is research, not product**: arxiv 2504.17192 "Paper2Code: Automating Code Generation from Scientific Papers in ML" — PaperCoder multi-agent framework, 88% rated best by human judges, 92% find helpful. Most recent version Feb 27 2026. [[arxiv 2504.17192](https://arxiv.org/abs/2504.17192), retrieved 2026-04-21]
2. **Two competing GitHub implementations, both minimal packaging**: going-doer/Paper2Code (official) is the research repo; PrathamLearnsToCode/paper2code is a Claude Code Skill wrapper (invoked via `/paper2code https://arxiv.org/abs/XXXX.XXXXX`). HKUDS/DeepCode is adjacent ("Paper2Code & Text2Web & Text2Backend"). No polished desktop product. [[going-doer/Paper2Code](https://github.com/going-doer/Paper2Code) + [PrathamLearnsToCode](https://github.com/PrathamLearnsToCode/paper2code) + [HKUDS/DeepCode](https://github.com/HKUDS/DeepCode), retrieved 2026-04-21]
3. **PaperBench best model scores 21.0%** — evidence that automatic paper-to-code is only partially solved, which paradoxically strengthens the case for a human-in-the-loop desktop tool where the user reviews the scaffold rather than expecting end-to-end automation. [[arxiv 2504.01848 PaperBench](https://arxiv.org/abs/2504.01848), retrieved 2026-04-21]
4. **arXiv CS paper volume: 16,680 papers in March 2026 alone**; cs.LG 1,789 + cs.AI 2,953 in April 2026. The PhD population faces paper overload and needs acceleration for paper-to-working-code workflows. [[arxiv cs March 2026](https://arxiv.org/list/cs/2026-03?skip=2600), retrieved 2026-04-21]
5. **skillsllm.com and VirtusLab both feature Paper2Code as a trending category**: skillsllm lists paper2code as a skill; VirtusLab writes "Paper2Agent Transforms Research into Code" as a featured blog — community interest is active. [[skillsllm paper2code](https://skillsllm.com/skill/paper2code) + [VirtusLab Paper2Agent](https://virtuslab.com/blog/ai/paper2-agent-transforms-research-into-a-code), retrieved 2026-04-21]

### User Population Order-of-Magnitude

**Ballpark: tens of thousands of potential users (PhDs, ML engineers)**, scaling to hundreds of thousands with cross-discipline adoption.

Proxies:
- ICML 2024 had ~9,653 accepted submissions → ~20,000+ author-year interactions at that one conference
- cs.LG + cs.AI combined: ~5,000+ papers/month = 60,000+ papers/year being published or referenced
- PhD students in ML globally: estimates range 30,000-80,000 active
- Weekend paper-replicators and industry ML engineers expand the base to hundreds of thousands

### Demand Signal Strength

**Classification: MODERATE-STRONG.**

The evidence supports MODERATE-STRONG demand at Medium-High confidence because: (1) paper volume × PhD replication need × current <25% automation rate = quantified demand for human-in-the-loop tooling; (2) multiple competing implementations exist but none are packaged as desktop products; (3) the Claude Code skill wrapper (PrathamLearnsToCode) proves the use case is viable as a skill; (4) compared to C7 (full benchmark replication), C24 is the lighter "human-assisted" cousin with lower technical bar and potentially broader appeal; (5) HN and r/MachineLearning frequently feature paper-to-code tools when they ship — attention is available.

### Why Not Dominated Yet (2 hypotheses)

**Hypothesis 1**: The existing implementations (going-doer, HKUDS) are research artifacts whose authors' incentive is to publish papers, not ship products. Academic authors typically release code repos alongside publications and stop maintaining them — leaving packaging/polish unattended. Evidence: going-doer/Paper2Code has minimal commit activity post-publication, typical of research repos. [[going-doer/Paper2Code](https://github.com/going-doer/Paper2Code), retrieved 2026-04-21]

**Hypothesis 2**: Building a robust "arxiv PDF → working Python scaffold" pipeline requires solving many edge cases (LaTeX equations → code, dataset retrieval, library version compatibility) and each edge case requires domain judgment. This is tedious product work, less attractive than research contribution. The PaperCoder multi-agent framework in the paper is 3-stage (planning, analysis, generation) — executing all three stages reliably in a desktop product requires sustained engineering effort that academic authors rarely invest.

### Adjacent Market Threats (Paranoid Scan)

- **Substitute products**: (1) GitHub Copilot / Cursor can generate paper-like scaffolds from natural language — a power user workflow that partially addresses the need. (2) Claude Code Skills with paper2code (PrathamLearnsToCode) offers CLI access; upgrading that skill to be production-grade absorbs C24. (3) Jupyter + ChatGPT pasting is the DIY substitute today.
- **Potential new entrants (12 months)**: (1) HKUDS/DeepCode is well-positioned to ship a polished product version — they already have "Paper2Code & Text2Web & Text2Backend" scope. (2) OpenAI Deep Research could ship paper-to-code as a first-party capability (Claude's adversary). (3) Papers With Code (now part of Meta) has the indexing infrastructure and could add a "reproduce" button. (4) **Non-obvious entrant**: arxiv itself could ship an "AI-assisted reproduction" feature as part of its 2026 roadmap, given academic pressure.
- **Technology shifts**: (1) If frontier models reach 60%+ on PaperBench, end-to-end automation replaces human-in-the-loop and shifts the product from "desktop tool" to "server service." (2) If papers standardize on reproducibility packages (Docker, Nix, Code Ocean), the conversion task becomes trivial and this product becomes unnecessary. (3) If LaTeX-to-executable-notebook becomes a solved academic typesetting capability (likely within 24 months given Overleaf + AI integration), the scaffold-generation work happens upstream.

### Confidence Level

**Medium-High confidence.** Paper volume + PhD population + current automation gap all align on demand. Uncertainty on whether the product differentiates adequately from Claude Code skill variants already in circulation.

### Falsification Condition

Demand validation for C24 is wrong if (a) Papers With Code / arxiv adds first-party reproduction tooling, absorbing the user base, OR (b) frontier models reach 60%+ PaperBench score, collapsing the "human-in-the-loop needed" premise, OR (c) indie skill wrappers like PrathamLearnsToCode/paper2code reach production-grade quality and absorb the desktop user case.

### Inversion Check

Demand could be overestimated under three conditions. First, the existing Claude Code skill (PrathamLearnsToCode/paper2code) may already satisfy ~70% of the use case for r/ClaudeCode users — a desktop tool has to offer substantial UX advantage over CLI to justify itself, which is not yet demonstrated. Second, PhD workflow preferences skew toward reproducible notebooks in Jupyter / Google Colab, not standalone desktop applications — an Electron desktop app may mismatch user expectation. Third, the "paper2code" keyword is already noisy (three competing GitHub repos), which means attention dilution is a real risk for any new entrant; branding and positioning become harder than the technical work.

### Second-Order Effects

If demand is correctly estimated and a polished desktop tool ships, three downstream effects follow. First, junior PhD students gain a meaningful productivity boost (days saved per paper reviewed), which compounds over their degree and could measurably shift PhD paper-review volume — a minor but real academic productivity intervention. Second, papers that are hard to reproduce will become visible (the tool flags "cannot scaffold" papers), creating community pressure on authors to provide better code disclosure — this reputation dynamic mirrors what C7 (replication agent) predicts but at a lighter-touch level. Third, compositional synergy with C7 (full replication) creates a two-layer stack: C24 as the fast-scaffold tool for daily use and C7 as the deep-replication tool for institutional review — occupying adjacent product tiers with shared backend infrastructure. This two-layer strategy is the highest-leverage outcome and aligns with Willy's "compose products" option.
