# C7 — Scientific Paper Replication Agent: PR/FAQ Draft

**Status**: Draft, written 2026-04-21. Customer perspective, fictional launch.

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 1 candidate (strategic override). Scoring composite 3.86, Novelty 4.4, Learning Value 4.8.

---

## Press Release (fictional launch announcement)

### Headline
**`replicate` ships v1.0 — the open-source replication agent that turns a self-contained ML paper URL into a working Dockerfile, environment lock, and pre-submission quality report in 30 minutes.**

### Subhead
Reproducibility tooling has exploded into five academic benchmarks in 12 months, but no tool packages the pattern for the individual researcher. `replicate` takes an arxiv URL, identifies whether the paper is self-contained, generates a scaffold repository with locked dependencies, runs the primary experiment in a sandboxed environment with a hard compute budget, and emits a replication report in the open schema adopted by ReplicationBench and PaperBench. Users trim 4-8 hours of dependency archaeology into a single 30-minute command — for papers with public code and public data.

### Opening — the customer story

Dr. Priya Raman is a second-year CS PhD. Her lit review requires reproducing 3-4 papers per quarter to decide which methods to build on. Last quarter she spent 22 hours across three afternoons trying to reproduce a 2024 NeurIPS paper — the code ran only on Python 3.9, one dataset required a Kaggle login the authors did not mention, and Table 3 reported metrics computed with a function the repository did not export. By the time she got a partial reproduction, she had no energy left to write her lit review comparison section. She needed a tool that compressed the environment-archaeology into minutes.

### Customer quote

"I am not trying to publish a replication paper — I am trying to decide if this method is worth building on top of, before I commit a semester to it. `replicate` tells me within 30 minutes: 'paper passes primary experiment, Table 3 metric differs 4.2 percent, likely because scoring function `compute_f1` not exported — see line 47.' That is exactly the information I was brute-forcing by hand. It does not replace peer review. It replaces my first-week triage."
— Dr. Priya Raman, 2nd-year CS PhD, replicates 3-4 papers per quarter

### Body — what the tool does in plain language

`replicate` is a command-line agent that takes one input: an arxiv URL for a self-contained ML paper with public code and public data. It ingests the PDF, identifies the primary experiment and evaluation tasks, generates a working repository scaffold with a `uv`-locked Python environment, runs the experiment inside a gVisor sandbox with network egress restricted to allow-listed dataset hosts and a hard budget cap (`--budget 5` USD default), and emits a replication report in the open schema aligned with ReplicationBench and PaperBench rubrics. The report marks each task PASS / FAIL / UNCLEAR / BLOCKED with evidence citations and — most importantly — states honestly when the paper is NOT self-contained and falls outside the tool's scope. Frontier models (Claude, GPT-5, Gemini 3) drive the long-horizon reasoning; cheaper models handle scaffold generation; all API calls respect the budget cap. The binary ships as a Python package, installs with `uv pip install replicate`, and produces a first report in 30 minutes on a 2-core laptop connected to a dataset-host allow list.

### Creator quote

"Five academic benchmarks were published in 12 months, frontier models score under 25 percent on the hardest of them, and not one of them ships as a tool a PhD can actually use. We are building the indie OSS layer over that research — scoped honestly to self-contained papers, built to fail loud when outside scope, designed to help the individual researcher, not to replace peer review."
— the creator

### Call to action

```bash
uv pip install replicate
replicate https://arxiv.org/abs/2406.12345 --budget 5
```

Repo: github.com/{org}/replicate — MIT licensed, sandboxed execution, report schema interoperable with ReplicationBench and PaperBench.

---

## FAQ

### Q1. Why build this instead of waiting for Anthropic, OpenAI, or Papers With Code to ship a native replication agent?

Anthropic launched an AI-for-Science division in the four months before 2026-04 but has not announced a replication product; OpenAI Deep Research is focused on research generation, not reproduction. Neither has committed publicly to replication tooling. Papers With Code, now Meta-owned, has the distribution advantage (every paper-download event on their index) — they could ship a "replicate this paper" button, but their product is reader-facing and has no motivation to serve the pre-submission author-QA use case we target. The indie OSS wedge is: (a) self-contained ML papers, (b) researcher-facing interactive use rather than reader-facing index integration, (c) open replication-report schema that benchmarks adopt. If Anthropic or Meta enters, they will almost certainly compete on a different axis — reader-facing reproducibility badges — not on our pre-submission author workflow. We are betting on scope discipline, not time to market.

### Q2. Why open source and not commercial?

Because the replication-report schema needs to be adopted by ReplicationBench, PaperBench, and future academic benchmarks to become standard — and zero academic adoption happens for a paid tool. The compute cost (a self-contained paper reproduction runs $0.50-$5 per attempt at 2026-Q2 model pricing) is the user's own API spend, not ours. A future commercial tier, if any, is a sponsored-compute layer for researchers without API budgets — but that is a grant-funded or donation model, not subscription SaaS. The core stays MIT.

### Q3. Who is this NOT for?

This is not for peer reviewers writing replication reports for citation — our output is explicitly pre-submission QA, not authoritative replication. Academic publishing norms (NeurIPS, ICML, ICLR 2025-2026 policies) restrict agent-generated artifacts from peer review roles, and we do not pretend otherwise. This is also not for clinical, HPC-only, or proprietary-dataset papers — if your paper requires institutional access that the tool cannot acquire, we mark it BLOCKED and stop, which is a deliberate design choice, not a failure mode to fix. And it is not for authors who want to automate their own paper writing — that is a different product category (Sakana AI-Scientist-v2, AI-Researcher), and we explicitly do NOT generate new research.

### Q4. What is the minimum setup to get value?

Two commands: `uv pip install replicate`, then `replicate <arxiv-url> --budget 5`. The default budget caps API spend at $5. The tool self-classifies the paper into "self-contained / partially self-contained / requires author input" in the first minute, so you know whether to proceed before committing compute. For a fully self-contained ML paper with public code+data, you get a Dockerfile, a `uv.lock`, a primary experiment run log, and a replication report in 30 minutes on a modern laptop.

### Q5. How is this different from HKUDS/DeepCode or going-doer/Paper2Code?

HKUDS/DeepCode is the technical leader — 15.2k stars, 75.9 percent on the PaperBench 3-paper subset — but it is a research repo: you install model keys, configure rubrics, interpret raw outputs. There is no one-command researcher UX. going-doer/Paper2Code is a research artifact with minimal packaging. `replicate` is the productized layer over these research backends: arxiv URL in, report out, sandbox by default, budget cap mandatory. We interoperate with DeepCode's benchmark scoring where that matters (we publish DeepCode scores alongside our own) — this is complementary, not competitive.

### Q6. What is my honest risk exposure, specifically around false negatives?

A replication tool that says "paper does not reproduce" when the paper actually does reproduce damages the original author's reputation, and in some jurisdictions exposes the tool operator to defamation claims. We mitigate this three ways: (1) the report schema has a distinct UNCLEAR status — if our attempt was inconclusive, we mark UNCLEAR, never FAIL; (2) our default mode requires explicit human confirmation before a FAIL is written to the output; (3) we position the tool as pre-submission author QA and discourage citation of `replicate` output in critical venues. None of these fully eliminate false-negative risk, and we document the exposure clearly in the README. Use the tool for personal triage; do not cite it in critical contexts.

### Q7. How do you handle the EU AI Act GPAI downstream obligation if the tool becomes widely used?

Credibly: we monitor cumulative Claude/GPT API calls routed through the tool and ship model-card disclosures, training-data provenance, and classification-decision explanations proportional to usage. If usage approaches the Article 55 threshold and legal ambiguity remains, we will add geographic filters or seek institutional sponsorship that can carry the GPAI-downstream-provider obligations. We do NOT pretend the regulation does not apply — it may, and we have a plan.

---

## What This Product Is NOT

- **NOT a replication service for all arxiv papers.** We explicitly scope to self-contained ML papers with public code+data (~30-40 percent of arxiv cs.LG per our Wave 2 Risk analysis). Papers outside that scope are marked BLOCKED and the tool stops. Rationale: technical constraint and honesty — an indie OSS agent cannot acquire proprietary datasets, HPC access, or author clarifications.

- **NOT a peer-review grade artifact.** Our output is pre-submission QA and personal triage, not citable replication reports. Rationale: strategic choice — academic citation norms reject agent-generated artifacts, and pretending otherwise invites liability and non-adoption.

- **NOT a research paper generator.** We do not write new papers, propose new experiments, or explore the research idea space. That is Sakana AI-Scientist-v2 territory. Rationale: scope — combining replication with generation dilutes both tools and multiplies sandboxing complexity.

- **NOT a cloud-hosted replication-as-a-service.** Users run the tool locally with their own API key. A sponsored-compute tier for budget-constrained researchers is a future possibility via grant funding. Rationale: cost — hosted compute per replication is prohibitive and creates the ethical problem of differential access.

- **NOT compatible with all model providers for benchmark-competitive runs.** Frontier long-horizon reasoning drives the replication success rate; open models (Gemma 3n, DeepSeek-V3, Qwen-3) at current capability degrade to ~60-70 percent of frontier quality on multi-step tool use. We ship with open-model support for scaffold-only mode, but the full replication path requires a frontier model. Rationale: technical constraint — the load-bearing frontier capability is sustained tool orchestration across hours.

---

## Measurable Outcome (with falsification)

**Claim**: For self-contained ML papers with public code and public data (~30-40 percent of arxiv cs.LG), `replicate` produces a Dockerfile, environment lock, primary-experiment run log, and replication report in under 30 minutes of user clock time for ≤$5 of API spend.

**Falsification**: The claim is wrong if, on the 20-paper ReplicationBench self-contained subset, median end-to-end time exceeds 60 minutes OR median API spend exceeds $10 OR the report accuracy (judged against ReplicationBench ground truth) falls below 70 percent. Each falsifier is externally measurable.

---

## 10x Test

**Verdict: 10x improvement on self-contained papers; 10 percent improvement on non-self-contained papers — SWITCHING COST RISK flagged for the non-self-contained segment.**

For self-contained papers, the before-state baseline is 4-8 hours of manual dependency archaeology, environment setup, and experiment attempt (Priya's story typical). After-state is under 30 minutes. Time compression ~10-16x; cognitive-load shift from "dependency archaeology" to "report review" is categorical. For non-self-contained papers (HPC, clinical, proprietary data), the product delivers at-best 10-20 percent improvement because original-author cooperation remains the bottleneck — the tool cannot acquire access that does not exist. We handle this by scoping the customer story narrowly to self-contained papers and marking the rest BLOCKED, which sacrifices addressable market share for honesty and liability protection.
