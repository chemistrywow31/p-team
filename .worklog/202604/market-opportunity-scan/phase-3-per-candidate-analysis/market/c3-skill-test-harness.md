## Candidate C3 — Claude Code Skill Test Harness (Jest-for-skills)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 1 (deep analysis).

### Demand Evidence

1. **MLflow shipped an early skill test harness in 2026**: "Testing and Refining Claude Code Skills with MLflow" describes a "test harness [that] orchestrates environment setup, headless Claude Code execution, and judge evaluation in a single reproducible run." This is concrete first-mover validation that skill testing is a needed capability — but MLflow's framing is enterprise MLOps-heavy and requires YAML config + MLflow install. [[MLflow Skills](https://mlflow.org/blog/evaluating-skills-mlflow), retrieved 2026-04-21]
2. **Community-authored testing skills proliferating, but all are language-test wrappers not skill-test frameworks**: LambdaTest/agent-skills, ThamJiaHe/claude-code-handbook vitest-unit-testing-skill, clear-solutions/unit-tests-skills all target generating unit tests for user code. None of them test the skill itself. This is the inversion of the real gap. [[LambdaTest agent-skills](https://github.com/LambdaTest/agent-skills) + [ThamJiaHe vitest skill](https://github.com/ThamJiaHe/claude-code-handbook/blob/main/skills/examples/vitest-unit-testing-skill.md), retrieved 2026-04-21]
3. **Search for "claude skill unit test" returns only user-code test generators, not skill-testing frameworks** (Phase 1 F1). No public OSS "Jest-for-skills" equivalent exists, confirmed again in Wave 1 web search.
4. **Claude Code Skills 2.0 release (2026-04-01) explicitly recommends "trigger testing" as a best practice** per Pere Villega's 2026 breakdown: "WHAT+WHEN descriptions, trigger testing, capability vs preference classification, negative triggers, and 3-level progressive disclosure" — putting trigger testing in the canon without providing a framework for it. [[perevillega.com](https://perevillega.com/posts/2026-04-01-claude-code-skills-2-what-changed-what-works-what-to-watch-out-for/), retrieved 2026-04-21]
5. **Marketplace-scale without quality signal = demand for test-based trust**: Build with Claude lists 500+ extensions, VoltAgent curates 1,000+, total Skills ecosystem exceeds 85,000 public Agent Skills across 27 platforms (IPFoxy 2026 guide). With no standardized quality gate, author self-testing is the only path to building trust. [[IPFoxy](https://www.ipfoxy.com/blog/ideas-inspiration/5874) + [buildwithclaude.com](https://buildwithclaude.com/), retrieved 2026-04-21]

### User Population Order-of-Magnitude

**Ballpark: tens of thousands of potential users**, broadening toward 100K+ with enterprise adoption.

Primary users are skill authors with any reliability requirement. Proxies:
- 85,000+ public Agent Skills across 27 platforms (2026-Q1) → at least 5,000-20,000 distinct authors [[The Prompt Index](https://www.thepromptindex.com/how-to-use-ai-agent-skills-the-complete-guide.html), retrieved 2026-04-21]
- 60,000+ OSS projects adopting AGENTS.md standard per Ry Walker research [[Ry Walker Research](https://rywalker.com/research/agentic-skills-frameworks), retrieved 2026-04-21]
- 40% of enterprise applications will include task-specific AI agents in 2026 (up from 5% year prior) → enterprise skill authors become mandatory [[codewave](https://codewave.com/insights/understanding-ai-agent-skills-guide/), retrieved 2026-04-21]
- Anthropic's 2026 Agentic Coding Trends Report: 95% of professional developers use AI coding tools weekly → total addressable pool is millions, with ~1-5% authoring skills

Realistic SAM for an OSS skill-testing framework: 10,000 active authors today scaling to 50,000-100,000 by 2027.

### Demand Signal Strength

**Classification: STRONG.**

The evidence supports STRONG demand at High confidence because: (1) MLflow's enterprise skill test harness is a direct existence proof of the need, validated by an established MLOps vendor; (2) the absence of a consumer-grade equivalent (Jest-for-skills rather than MLflow-for-skills) is a clear white space between the DIY-testing-yourself baseline and MLflow's heavyweight offering; (3) the marketplace scale (85,000+ skills) has reached the point where quality signal becomes a market need, not a nice-to-have; (4) Anthropic's own Skills 2.0 documentation endorses "trigger testing" as a best practice, legitimizing the category; (5) the compositional synergy with C1 (Skill Debugger) — Debugger finds why skills fail, Test Harness prevents regressions — gives this candidate a natural dual-product thesis.

### Why Not Dominated Yet (2 hypotheses)

**Hypothesis 1**: The category emerged only after Skills 2.0 (2026-04-01) introduced negative-triggers and progressive disclosure; prior to this, skill behavior was too simple to warrant a test framework. The 2-3 month window since Skills 2.0 is too short for multiple entrants. Evidence: Per Pere Villega, Skills 2.0 added "WHAT+WHEN descriptions, negative triggers, 3-level progressive disclosure" — these are all complexity surfaces that justify test frameworks, and none existed in earlier versions. The MLflow harness emerged within 4-6 weeks of Skills 2.0, suggesting the category opened in early 2026. [[perevillega.com](https://perevillega.com/posts/2026-04-01-claude-code-skills-2-what-changed-what-works-what-to-watch-out-for/) + [MLflow Skills](https://mlflow.org/blog/evaluating-skills-mlflow), retrieved 2026-04-21]

**Hypothesis 2**: Building a proper skill test harness requires solving the LLM-judge problem — i.e., how do you assert "the skill produced the right output" when "right" is non-deterministic? MLflow's answer is "use an LLM-based judge with a rubric" which is expensive and requires prompt engineering expertise. An OSS Jest-for-skills that pairs regex/schema assertions with optional LLM-judge fallback, plus snapshot testing for stable outputs, requires a deliberate design choice that most OSS authors have not yet attempted. Evidence: all 1,000+ VoltAgent skills are publish-only; none include an embedded test matrix. [[VoltAgent awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills), retrieved 2026-04-21]

### Adjacent Market Threats (Paranoid Scan)

- **Substitute products**: (1) MLflow Skills is the direct enterprise substitute — if it adds a lightweight CLI and grows community mindshare, it absorbs the same users. (2) Promptfoo and deepeval already test prompts/evals at the string level; they could pivot into skill-testing by adding skill-awareness hooks. (3) Snapshot-testing patterns ("record Claude's output, diff on future runs") are a cheap DIY substitute adopted by ad-hoc script authors.
- **Potential new entrants (12 months)**: (1) Anthropic itself is the #1 threat — they ship `/debug` (2026) and could ship `/test-skill` next quarter; probability moderate-to-high given the trajectory. (2) Vercel's skills.sh already collects usage telemetry and could bolt test-validation onto their CLI to become a one-stop author tool [[vercel-labs/skills](https://github.com/vercel-labs/skills), retrieved 2026-04-21]. (3) DeepTeam (OWASP LLM red-teaming framework) could expand from safety evals into skill-correctness evals [[trydeepteam](https://www.trydeepteam.com/docs/frameworks-owasp-top-10-for-agentic-applications), retrieved 2026-04-21]. (4) **Non-obvious entrant**: Cursor, which has already aligned with AGENTS.md/SKILL.md standard and could ship a native "test your skill across Claude + Cursor + Codex" matrix tool [[Agensi](https://www.agensi.io/learn/claude-code-skills-vs-cursor-rules-vs-codex-skills), retrieved 2026-04-21].
- **Technology shifts**: (1) If LLM determinism improves (e.g., thinking-mode full determinism under fixed seeds in 2026-H2), the testing problem becomes straightforward diff-testing and obviates LLM-judge complexity — commoditizing the category. (2) If Anthropic introduces server-side skill linting (static analysis of SKILL.md before publish), the ex-ante verification absorbs most test-harness value. (3) If SKILL.md gets replaced by MCP-first skill distribution, the test surface shifts from description-triggering to tool-calling, changing what the harness must validate.

### Confidence Level

**High confidence.** The MLflow first-mover, the Skills 2.0 documentation explicitly endorsing trigger testing, and the demonstrated compositional gap (no Jest-for-skills exists despite 85k+ public skills) all align. Plus the community has adjacent tooling (vitest skill, LambdaTest agent-skills) that addresses the wrong target — proving the right target is open.

### Falsification Condition

Demand validation for C3 is wrong if MLflow rebrands its enterprise skill harness as a lightweight developer-first tool and captures mindshare, OR if Anthropic ships a first-party "skill snapshot test" capability in Claude Code Skills 3.0, OR if skill authoring becomes automated (AI generates skills, humans don't author) reducing the author-testing audience to near-zero.

### Inversion Check

Demand could be overestimated under three conditions. First, the 85,000-skills population proxy includes many one-off personal skills that will never be published or tested — if the true "production skill author" population is an order of magnitude smaller (say 2,000 rather than 20,000), the product has a weaker commercial grounding, though open-source attention value remains. Second, developer communities have a strong preference for ad-hoc snapshot testing scripts rather than dedicated frameworks until the framework friction crosses a threshold; Jest itself only dominated JS testing after React made component-testing a standard pattern — no equivalent "forcing function" exists yet for skills. Third, if MLflow's existing harness meets 80% of enterprise need, the remaining 20% (indie authors) may be willing to accept "good enough" hand-rolled tests rather than adopting a new framework, shrinking the competitive wedge.

### Second-Order Effects

If demand is correctly estimated and a proper Jest-for-skills ships, three downstream consequences follow that the first-order demand analysis does not directly capture. First, marketplaces (skills.sh, SkillsMP, BuildWithClaude) can add a "has tests" badge using the framework's output format, turning testing from an author convenience into a marketplace-level quality signal — this raises the publishing bar ecosystem-wide. Second, the tool's assertion vocabulary (regex, schema, LLM-judge, snapshot) will become a reference standard that Anthropic/Vercel/OpenAI feel pressure to either support natively or cede mindshare on. Third, skills with comprehensive tests will demonstrate measurably higher install velocity on skills.sh because users trust tested skills more — creating a feedback loop where testing adoption correlates with commercial success, which brings more authors into the testing camp. This compounds with C1 (Debugger) to create a "skill quality toolchain" category that could anchor the author's platform reputation if both ship.
