# Phase 3 Wave 3 PR/FAQ — Findings

## F1. C1 + C3 Narrative Differentiation Test (no cannibalization)

**Finding**: C1 and C3 target the same persona (Claude Code skill author) but occupy different moments in the author's workflow:

- **C1 (Skill Debugger)** is reactive: "my skill didn't trigger, why?" Activation is a post-failure diagnostic loop. Primary user action: run `skill-debug <prompt>` after observing a miss.
- **C3 (Test Harness)** is proactive: "I'm about to ship this skill — prove it won't regress." Activation is a pre-publish gate or CI step. Primary user action: `npx skill-test run` in CI on every commit.

**Evidence**: Wave 2 tech/c1-skill-debugger.md gap analysis lists "trigger **explanation**" as the wedge; tech/c3-skill-test-harness.md lists "skill-aware **assertion** vocabulary" as the wedge. Different artifact shapes (diagnostic report vs. JUnit XML + snapshot files), different invocation timing, different failure-mode remediation surfaces.

**Implication for PR/FAQ**: Each press release leads with the distinctive use-case moment. The C1 customer quote is about a debugging session ("three days of re-reading my SKILL.md"); the C3 customer quote is about CI discipline ("shipped v2.0 without breaking any of the 12 downstream users"). The FAQs do NOT cross-reference each other as primary competitors — they cross-reference each other as **composable** pieces of a quality toolchain.

## F2. 10x Test Verdicts

- **C1: 10x**. Before-state = manual inspection + blog-post lookup + 2 hours of trial-and-error rewriting. After-state = `skill-debug <prompt>` returns failure mode + proposed rewrite in ~90 seconds. Time compression factor is 80x on the specific diagnostic task; pain severity shift (coin-flip to deterministic) is categorical. NOT a 10% switching-cost situation.
- **C3: 10x**. Before-state = ad-hoc curl scripts or MLflow YAML setup (per MLflow-blog setup has ~2-hour onboarding with tracking-server dep). After-state = `npx skill-test init && npx skill-test run` with fluent Jest-like assertions. Not only faster setup but fundamentally different ergonomic category — "Jest vs. Mocha" level of familiarity leverage.
- **C7: 10x for ~30% of papers; 10% for the rest**. For self-contained ML papers with public code+data (~30-40% of arxiv cs.LG per Risk analysis), the product compresses 4-8 hours of manual reproduction setup into ~30 minutes. For non-self-contained papers (proprietary data, HPC-only, undocumented assumptions), the product delivers at-best 10-20% improvement because original-author cooperation remains the bottleneck. **SWITCHING COST RISK flagged for the non-self-contained segment** — indie OSS replication agent cannot overcome institutional barriers alone. This is handled in the PR/FAQ by scoping the "customer" narrowly to the self-contained segment.

## F3. Anti-Sycophancy Pressure Test — "Why not wait for Anthropic"

Each PR/FAQ's first FAQ question is the sharpest: why not wait for Anthropic/OpenAI/X to build this natively? Blind optimism ("because we will be faster") fails anti-sycophancy. Evidence-backed answers:

- **C1**: Anthropic `/debug` shipped in 2026-Q1 and explicitly does NOT cover trigger reasoning (Daniel San public question, Market Wave 1 evidence 4). Anthropic has already made the product choice to defer this. Historical precedent: it takes 6-12 months after community demand signal for Anthropic to ship diagnostic features. The window is real. FAQ answer also acknowledges the end-state: if Anthropic ships first-party trigger diagnostics, this tool transitions to cross-host SKILL.md support (Cursor, Codex, Gemini) — which Anthropic will never build because it is cross-vendor.
- **C3**: MLflow already shipped (direct existence proof of category need) — waiting-for-Anthropic makes no sense when a non-Anthropic vendor already validated the demand. The real question is "why not wait for MLflow to ship a lightweight CLI?" Answer: MLflow's revenue motive is enterprise — they will not prioritize a free hobbyist-friendly CLI before their enterprise features stabilize, which per MLflow roadmap is 12-18 months out.
- **C7**: OpenAI / Anthropic have AI-for-Science divisions but have not committed to replication-specific products. Anthropic is focused on research generation, not reproduction. The academic community itself is building the benchmarks (ReplicationBench, PaperBench are academic) — the tool ecosystem is underbuilt and unfunded. FAQ answer also concedes honestly: Papers With Code (Meta) has distribution advantage and could absorb the category; the indie wedge is the pre-submission author self-check use case, which PWC has no motivation to serve because their product is reader-facing.

## F4. Focus-as-Subtraction Calibration

Each PR/FAQ lists 4+ NOT items rather than minimum 3. Rationale: all three are early-stage OSS with real scope-creep risk. Subtraction is the main product design lever. Recurring NOT themes:

- NOT a platform replacement (each tool complements Claude Code, does not replace it)
- NOT a paid SaaS on day one (open-core; cloud-replay service is explicit opt-in tier)
- NOT an enterprise governance platform (we stay developer-first; MLflow already serves enterprise MLOps)
- NOT cross-model optimization (we optimize for the Claude-Code-default case; multi-host is additive later)
- C7-specific NOT: not a tool for peer reviewers (scope = author pre-submission QA, per Risk Inversion Check reframing)

## F5. Measurable Outcome Falsifiability

All three measurable outcomes are stated with falsification conditions:

- C1: "From ~50% activation to ≥90%" — falsifiable because the baseline is publicly measured and the target is specific.
- C3: "Time-to-first-passing-test < 10 minutes on a cold machine" — falsifiable on any reviewer's laptop.
- C7: "Paste arxiv URL → Dockerfile + replication report in 30 minutes for self-contained papers" — falsifiable by running against ReplicationBench's 20-paper dataset; explicitly scoped to self-contained subset.
