## Candidate C7 — Scientific Paper Replication Agent (ReplicationBench Tooling)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 1 (deep analysis).

### Demand Evidence

1. **Multiple academic benchmarks emerged in 12 months, all with sub-25% frontier model scores**: ReplicationBench (astrophysics, 2510.24591) 20 papers / 111 tasks, best model <20%; PaperBench (2504.01848) 20 ICML 2024 papers / 8,316 gradable tasks, Claude 3.5 Sonnet best at 21.0%; ReplicatorBench (2602.11354) social/behavioral sciences; REPRO-Bench (2507.18901) social science; SciReplicate-Bench (2504.00255) algorithms. The fact that five distinct benchmarks emerged in ~12 months across five scientific domains is itself the demand signal — the academic community is explicitly asking for this capability. [[arxiv 2510.24591](https://arxiv.org/abs/2510.24591) + [arxiv 2504.01848](https://arxiv.org/abs/2504.01848) + [arxiv 2602.11354](https://arxiv.org/abs/2602.11354), retrieved 2026-04-21]
2. **PaperBench performance gap = huge product space**: Claude 3.5 Sonnet with open-source scaffolding scores 21.0% on PaperBench. ICML 2025 confirms "models do not yet outperform the human baseline" for top ML PhDs [[ICML 2025 PaperBench](https://icml.cc/virtual/2025/poster/43586), retrieved 2026-04-21]. That is an N-2 opportunity — frontier reasoning + tool use could close the gap, and whichever OSS project closes it first captures the category.
3. **Reproducibility crisis explicitly acknowledged by Nature**: "More than two-thirds of researchers have tried and failed to reproduce another scientist's experiment"; Nature published 2024 peer-replication initiative citing the crisis [[Nature d41586-024-00796-0](https://www.nature.com/articles/d41586-024-00796-0), retrieved 2026-04-21]. The community is actively searching for tooling.
4. **swyx named "AI for Science" the 2026 watch-category; Anthropic and OpenAI both launched AI-for-Science divisions** in the 4 months prior to April 2026 (Phase 1 F4). This is top-of-stack category attention.
5. **CS paper volume makes reproducibility manual labor intractable**: arXiv cs alone published 16,680 papers in March 2026; cs.LG (1,789) + cs.AI (2,953) in April 2026 alone [[arxiv cs March 2026](https://arxiv.org/list/cs/2026-03?skip=2600) + [arxiv cs.AI current](https://arxiv.org/list/cs.AI/current), retrieved 2026-04-21]. This volume implies peer-review can no longer reality-check every claim without automated replication support.

### User Population Order-of-Magnitude

**Ballpark: hundreds of thousands of potential users**, ranging from solo PhDs to institutional reviewers.

Proxies:
- arXiv has ~2 million total users with ~16,000+ CS papers monthly → CS-adjacent active researcher population in hundreds of thousands globally
- ICML 2024 had 9,653 submissions accepted at various tracks → ~20,000+ authors annually for that one conference, and ICML is one of ~20 major CS venues
- PaperBench tasks used 20 ICML 2024 Spotlight/Oral papers with author collaboration — authors themselves signaled willingness to participate in replication tooling
- AI-for-Science adjacency adds biomedical, physics, chemistry, materials science researchers → millions of researchers worldwide using modern ML methods

Realistic SAM: 100,000-500,000 researchers who routinely need to reproduce others' papers. Even at 1% active-use rate that is 1,000-5,000 daily users — substantial for an OSS attention-generating project.

### Demand Signal Strength

**Classification: STRONG.**

The evidence supports STRONG demand at High confidence because: (1) five distinct peer-reviewed benchmarks published in ~12 months is an explicit academic-community demand signal, not speculation; (2) the sub-25% frontier model score creates a measurable competitive target that any new replication agent can benchmark against (unusual clarity for an OSS category); (3) swyx's "AI for Science" naming + dual OpenAI/Anthropic divisions creates narrative momentum that drives GitHub stars and HN attention; (4) compared to C1/C3 (meta-tooling for a single ecosystem), C7 addresses a universal scientific-community pain, broadening the attention surface beyond the Claude Code community; (5) the compositional synergy with C6 (Literature Rabbit-Hole) and C24 (Paper2Code) confirms this is the core of the AI-for-Science portfolio.

### Why Not Dominated Yet (2 hypotheses)

**Hypothesis 1**: Replication is a long-horizon, high-compute task that frontier models fail at (<25% on benchmarks), and any OSS agent that doesn't achieve a meaningful score on the benchmarks would be publicly humiliated. Current academic actors (AgentLaboratory, AI-Researcher, AI-Scientist-v2) are research experiments, not products; they publish papers rather than ship production tools. Evidence: PaperBench requires 8,316 gradable sub-tasks to grade a replication properly — that rubric complexity exceeds what a single OSS author would attempt without institutional backing. [[arxiv 2504.01848 PaperBench](https://arxiv.org/abs/2504.01848), retrieved 2026-04-21]

**Hypothesis 2**: The commercial exit is unclear (academics don't pay) and the compute costs are real, so VCs have not funded this category directly. The incumbents are labs (Sakana, HKUDS) who publish research rather than ship products. The OSS wedge — a "replication assistant" that helps a single PhD reproduce one paper without trying to solve the full benchmark — is a more tractable target that hasn't been claimed. Evidence: Paper2Code (going-doer) has a research framework but minimal packaging; PrathamLearnsToCode/paper2code is a skill-wrapper that invokes the model; HKUDS/DeepCode is academic. No OSS project offers "paste an arxiv URL, get a reproducible pipeline in 30 minutes." [[going-doer/Paper2Code](https://github.com/going-doer/Paper2Code) + [HKUDS/DeepCode](https://github.com/HKUDS/DeepCode), retrieved 2026-04-21]

### Adjacent Market Threats (Paranoid Scan)

- **Substitute products**: (1) PaperBench author teams (OpenAI, Epoch AI) could release a reference-implementation replication agent paired with the benchmark. (2) Sakana AI's AI-Scientist-v2 could pivot from "generate new research" to "replicate existing research" by re-wiring its pipeline. (3) Anthropic's own AI-for-Science division could ship a Claude Skill called "paper-replicator" that absorbs the indie use case. (4) HKUDS/DeepCode is closest in positioning and could become the dominant OSS reference.
- **Potential new entrants (12 months)**: (1) A major university (MIT CSAIL, Stanford HAI) could launch an institutional tool with academic credibility that indie projects can't match. (2) Semantic Scholar / Allen AI, which already indexes CS papers, has the data pipeline to plausibly add a "replicate this paper" button. (3) GitHub itself — papers-with-code integration already exists; extending it to "agent-attempted replication status" is a natural next step. (4) **Non-obvious entrant**: Cloud compute providers (Modal, Runpod, Together.ai) who want to sell compute for reproduction runs and could bundle a replication-agent frontend.
- **Technology shifts**: (1) If frontier models reach 60%+ on PaperBench within 12 months, the replication task becomes tractable enough that Anthropic/OpenAI productize it directly, crowding out indie OSS. (2) If scientific publishing norms shift to "mandatory replication-package-with-paper" (journal policy), the demand shifts from reproduction-from-scratch to verification-of-provided-package — a different product. (3) If Claude Skills or MCP tools for scientific compute environments (HPC, data pipelines) commoditize the infrastructure surface, the remaining value is in the reasoning layer, where frontier labs hold the advantage.

### Confidence Level

**High confidence.** Five benchmarks + Nature citation + swyx category naming + dual-lab division launches + demonstrated <25% frontier performance converge on unambiguous demand. Some uncertainty remains on whether indie OSS can compete with institutional actors — flagged in Inversion Check.

### Falsification Condition

Demand validation for C7 is wrong if (a) a major lab (OpenAI Deep Research, Anthropic AI-for-Science) ships a dominant OSS replication agent within 12 months that closes the benchmark gap to 60%+, OR (b) scientific publishing mandates replication packages with paper submissions, converting the task from "reproduction from scratch" to "validation of provided code" (smaller product surface), OR (c) academic culture rejects agent-generated replication reports as non-authoritative, preventing community adoption regardless of technical performance.

### Inversion Check

Demand could be overestimated under three testable conditions. First, the sub-25% benchmark scores might reflect task-hardness rather than model-capability gap — if the benchmarks include papers that no human-or-machine could reproduce without original authors, then frontier models are already at the human baseline and no product improvement is possible, collapsing the product thesis; the PaperBench team's own note that "models do not yet outperform the human baseline" hints at this ceiling. Second, the academic community may adopt tools differently from the startup community — PhDs prefer lab-internal tools + Zotero/Overleaf-style incumbents over novel GitHub projects, which means GitHub stars and HN attention may not translate to actual usage, weakening the "digital asset" motivation alignment for Willy. Third, the reproducibility crisis is real but not evenly distributed — ML papers with public code (~70% of NeurIPS/ICML submissions) are tractable, while the irreproducible population (proprietary datasets, clinical studies, hardware-dependent work) is beyond any generic OSS agent's reach, shrinking the accessible portion of the problem.

### Second-Order Effects

If demand is correctly estimated and a usable OSS replication agent ships, four downstream consequences follow beyond first-order usage. First, peer review pipelines could formally require agent-assisted replication reports as part of conference submissions — NeurIPS/ICLR have discussed this — which would turn the tool from optional to mandatory within 24 months, 10x'ing the usage pool but also raising the stakes on tool accuracy. Second, the tool's output format ("replication report with gap annotation") could become a publication supplement standard, comparable to "conflict of interest statement" today — embedding the tool in academic infrastructure. Third, closing the <25% benchmark gap would generate original research findings about the nature of reproducibility failures (e.g., "most failures are environment-dependency mismatches, not algorithmic errors"), which is itself publishable work and doubles the Learning Value for the author. Fourth, a successful replication agent would shift economic incentives for paper authors toward "ship with a working Dockerfile" because replication agents can mark papers as "green/yellow/red" based on reproduction difficulty — pressuring authors into better practice, which raises the scientific floor overall. The fourth effect is the highest-leverage outcome: one tool shifts community norms.
