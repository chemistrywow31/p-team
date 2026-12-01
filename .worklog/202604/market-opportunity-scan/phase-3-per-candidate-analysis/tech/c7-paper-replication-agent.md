## Candidate C7 — Scientific Paper Replication Agent (ReplicationBench Tooling)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 1 (deep technical analysis).

**Market context absorbed**: Wave 1 classified demand as STRONG — 5 benchmarks in 12 months across 5 sciences; frontier best <25% (PaperBench Claude 3.5 Sonnet 21.0%); Nature reproducibility crisis; swyx AI-for-Science 2026 watch-category; dual Anthropic/OpenAI Science division launches. Technical prioritization therefore emphasizes (1) benchmark-score visibility as the product's credibility lever, (2) long-horizon tool-use robustness (the frontier gap is not reasoning, it is sustained tool orchestration), (3) open benchmarks as the public metric.

### Existing Implementation Inventory

| Player name | Type | License | Architecture summary | Star count | Last release | Governance |
|---|---|---|---|---|---|---|
| [HKUDS/DeepCode](https://github.com/HKUDS/DeepCode) | OSS | MIT (per repo LICENSE) | Multi-agent Paper2Code + Text2Web + Text2Backend; scores 75.9% on PaperBench 3-paper human-eval subset, +3.5pp over human best-of-3 | 15.2k | Very active 2026 | HKU Data Intelligence Lab |
| [HKUDS/AI-Researcher](https://github.com/HKUDS/AI-Researcher) | OSS | Apache/MIT (not verified — check LICENSE) | Autonomous scientific innovation agent; NeurIPS2025; production version at novix.science | 4.8k | Active 2026 | HKU lab |
| [SakanaAI/AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) | OSS | Custom "AI Scientist Source Code License" (derivative of Responsible AI License — NOT OSI-approved, restricts commercial/harmful use) | Agentic tree search for workshop-level research | 1.9k | Active 2026 | Sakana AI |
| [going-doer/Paper2Code](https://github.com/going-doer/Paper2Code) | OSS | Apache-2.0 | PaperCoder research artifact; 3-stage (planning, analysis, generation); Feb 2026 last meaningful commit | ~1-2k | Stalled (research artifact) | Academic authors |
| [PrathamLearnsToCode/paper2code](https://github.com/PrathamLearnsToCode/paper2code) | OSS | MIT | Claude Code skill wrapper: `/paper2code <arxiv-url>` | ~100-500 | Active 2026 | Single maintainer |
| [AgentLaboratory](https://agentlaboratory.github.io/) | OSS / academic | Varies | Academic framework for research agent experiments | N/A | N/A | Academic |
| [ReplicationBench dataset+code](https://arxiv.org/abs/2510.24591) | OSS | Per paper (likely research-use) | 111 expert-written tasks, 20 astrophysics papers; reference scaffolding for evaluation | Dataset | 2025-10 | Academic authors |

**Verification**: HKUDS/DeepCode is the most developed OSS reference — at 15.2k stars and a claimed 75.9% PaperBench 3-paper-subset score, it is substantially ahead of the "frontier model <25%" framing on that narrow subset. This shifts the C7 wedge: rather than "build the first OSS replication agent," the real opportunity is "build a polished indie product layer over DeepCode-class backends." [Source: HKUDS/DeepCode README, retrieved 2026-04-21]

### Gap Analysis

- **End-to-end packaging**: DeepCode is a research repo — needs setup of environment, model keys, and rubric interpretation. No "paste arxiv URL, get a working Docker repo + replication report" UX exists.
- **Replication report format**: The benchmarks (ReplicationBench, PaperBench) define rubrics but no OSS tool emits a human-readable, sign-able "replication certificate" with per-task PASS/FAIL/UNCLEAR attribution that a reviewer could cite in peer review.
- **Environment reproducibility**: Papers fail replication largely from dependency-version mismatch (per Nature 2024 cited findings). No current tool combines LLM scaffold generation with `conda-lock`/`uv`/`pixi` environment capture AND an automated "try three Python minor versions, report which works" sweep.
- **Compute-budget control**: Sakana, HKUDS, and going-doer research repos assume researcher-grade API budgets. No tool caps spend or supports local-fallback mode (use Gemma 3n/DeepSeek-V3 for scaffolding, paid frontier only for final replication check).
- **Interactive rather than autonomous**: Full-auto pipelines fail 75%+ of tasks. A human-in-the-loop "agent proposes, researcher approves per step" UX — the tractable wedge — is not productized.
- **Gap annotation**: No tool auto-marks "couldn't reproduce Table 3 because dataset X is paywalled" in a standardized format that downstream meta-studies can aggregate.

### OS-C Feasibility Verification

Dev environment setup sketch:

1. `git clone && cd paper-replicator`
2. `uv venv && source .venv/bin/activate && uv pip install -e '.[dev]'` (Python 3.11+)
3. `uv pip install anthropic openai google-generativeai` (multi-model support for cost control)
4. `docker pull ghcr.io/<org>/sandbox:latest` (sandboxed exec environment — ~2GB)
5. `export ANTHROPIC_API_KEY=... OPENAI_API_KEY=... HF_TOKEN=...`
6. `./bin/replicate examples/sample-arxiv-id.txt --budget 5` (first run, ~$2-5 API spend)
7. Tests: `pytest tests/` + benchmark self-run `./bin/bench --tasks replicationbench-5paper`

**Verdict: YES — PASS, but BORDERLINE for low-compute contributors.** Environment installable in one day. However, meaningful contribution (e.g., improving task scores) requires running benchmarks that cost $20-200 per full eval sweep — a budget-bounded barrier that should be surfaced in CONTRIBUTING.md. Without compute sponsorship or a subset-benchmark mode (`--tasks 3paper-human-subset` = ~$5), volunteer contributor velocity will be limited.

### Technical Difficulty Assessment

Core technical challenges:

1. **Long-horizon tool-use (HARD)**: The frontier benchmark gap (<25% on full PaperBench) is not reasoning, it is sustained orchestration over hours across {read paper, fetch data, install deps, run experiment, diagnose failure, retry}. Requires robust agent state, checkpointing, retry logic with budget cap, and failure-mode classification. Sakana's tree-search is a viable pattern but expensive.
2. **Sandboxing for arbitrary execution (HARD)**: Running generated code from arxiv papers must be sandboxed (firejail/Docker/gVisor). Network egress control for data downloads, filesystem isolation, and timeout enforcement are required security primitives. gVisor plus a `--net=datasets-only` allowlist is a viable architecture but real engineering.
3. **Dataset retrieval and licensing (MEDIUM-HARD)**: Many papers reference private/gated datasets. Agent must detect "dataset requires Kaggle login" vs "downloadable via HuggingFace" vs "licensed only" and degrade gracefully.
4. **Rubric grading (MEDIUM)**: Emitting a PaperBench-style rubric requires either a PaperBench-trained judge or a human-written rubric per paper. An LLM-judge trained on PaperBench's open grading set is the tractable path.

**Required expertise**: Python, sandboxing/containers, multi-agent orchestration (LangGraph / CrewAI / custom), some MLOps, scientific Python stack fluency. No novel ML research required for MVP.

**Estimated MVP effort ranges** (internal estimate):
- Core agent pipeline (read → scaffold → run → grade): 8 weeks / 14 weeks / 22 weeks
- Sandboxing + budget control: 4 weeks / 7 weeks / 12 weeks
- Replication-report format + UX: 3 weeks / 5 weeks / 8 weeks
- **Total MVP**: ~15 weeks / 26 weeks / 42 weeks — order-of-magnitude: two quarters.

### Model Dependency Tag

**Closed-only for benchmark-competitive performance.** Frontier long-horizon reasoning (Claude 4 Sonnet, GPT-5, Gemini 3) drives the 20-25% baseline score and is load-bearing for the "credible replication report" use case. Open-capable with significant degradation — Gemma 3n / DeepSeek-V3 / Qwen-3 can handle scaffold generation at perhaps 60-70% of frontier quality but fall off sharply on multi-step tool-use and debugging. Load-bearing frontier capability: long-horizon tool-use with sustained context and error recovery. **TECHNICAL BLOCKER candidate on open-only mode** — users insisting on 100% local models will see markedly degraded success rates; feasible only in "scaffold-only" subset.

### Architectural Proposal (sketch)

- **Layered pipeline**: paper-ingest (PDF→structured) → task-decomposition (identify experiments) → scaffold-generation (code skeleton + dep list) → environment-bootstrap (`uv`/`pixi` lock) → sandboxed-execution (gVisor/Docker) → rubric-grading (PaperBench-judge-style) → report-assembly.
- **Budget & checkpointing**: every stage writes a resumable checkpoint; hard-cap `--budget $N` with early-exit and partial-report delivery.
- **Multi-model routing**: scaffold tasks → cheap model (Haiku/Gemma); diagnostic/debug tasks → frontier; grading → mid-tier + human final review.
- **Replication-report standard**: TOML/JSON schema covering `{task_id, claim, attempt, outcome ∈ {PASS, FAIL, UNCLEAR, BLOCKED}, evidence_path, reason_if_failed}` — propose as an open standard aligned with ReplicationBench/PaperBench task definitions.
- **Community integration**: publish all attempted replications (with paper author consent) to a shared dataset that becomes both training signal for future judges and citation-worthy meta-research.

### Confidence Level

**Medium-High.** OSS substrates (HKUDS/DeepCode, ReplicationBench data, sandboxing primitives) exist; the hard engineering (long-horizon tool-use, sandboxing, budget control) is bounded but substantial. Uncertainty on whether the indie-OSS contributor can match institutional actors (HKUDS lab, Sakana) on benchmark scores without their compute subsidy.

### Falsification Condition

The technical gap assessment is wrong if (a) HKUDS/DeepCode ships a polished desktop/web product with one-click arxiv-URL input in the next 12 weeks (they have the technical lead), OR (b) Anthropic or OpenAI ships a first-party "Deep Research — Replicate Paper" feature that absorbs the one-click UX, OR (c) PaperBench v2 introduces benchmark tasks requiring proprietary data (HPC-only, clinical, closed-source instruments) that no indie tool can access, shrinking the accessible task surface below a viable product floor.

### Inversion Check

The gap could be smaller than assessed under three conditions. First, DeepCode's 15.2k stars and 75.9% 3-paper-subset score suggest the technical lead is further along than the "no polished product" narrative implies — if HKUDS packages what they have as a Docker Compose + web UI, the market is closed within one quarter. Second, the sub-25% frontier-model score on full PaperBench may reflect task hardness that no generic agent can solve without original-author cooperation (proprietary dataset, undocumented assumptions); if so, the product ceiling is "scaffold-only human-assisted" and the branding "replication agent" oversells. Third, the open-benchmark scoring game benefits institutions (Sakana, HKUDS, OpenAI) who can throw compute at long-horizon tree search; an indie OSS project competing on PaperBench score may always trail, weakening the credibility lever.

### Second-Order Effects

If the gap assessment is correct and a replication agent ships with credibility, three implementation patterns emerge cross-candidate. First, the replication-report schema becomes reusable infrastructure: C24 (Paper2Code desktop) can emit the same schema, positioning the two as "fast scaffold" vs "full replication" at different tiers — shared file format makes them composable, not competitive. Second, sandboxed-execution primitives (gVisor + budget caps + checkpointing) are directly applicable to C1 (Skill Debugger — running skills in isolation), C3 (Skill Test Harness — same), and even C31 (NPC middleware — sandboxed LLM inference per NPC). This is the highest-leverage synergy in the portfolio. Third, if the tool succeeds, Anthropic and OpenAI will very likely cite it as a use case for their model-capability announcements, which converts GitHub visibility into top-tier narrative placement — a rare outcome in the AI-for-Science category where most projects remain academic-obscure. Ecosystem change: peer-review pipelines may begin requiring replication-report submissions; if any major venue (NeurIPS 2027, ICLR 2027) adopts this as standard, tool adoption becomes structural rather than discretionary.
