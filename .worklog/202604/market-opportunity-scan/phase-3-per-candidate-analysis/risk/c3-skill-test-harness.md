# Candidate C3 — Claude Code Skill Test Harness (Jest-for-skills)

## Non-Obvious Obstacles (paranoid scan)

1. **[Platform dependency, HIGH × HIGH = RED]** MLflow has already shipped and is backed by Databricks marketing + enterprise sales; their lightweight-CLI pivot is a near-zero-engineering-cost move that could be executed within one sprint. Databricks customers are instructed by internal champions to adopt MLflow tooling by default — which means the enterprise skill-author population is already routing to MLflow, not OSS Jest-for-skills. The consumer-grade gap is wider than it looks because enterprise authors are the ones who most need testing discipline.

2. **[Ecosystem, HIGH × MED = RED]** The LLM-judge testing pattern requires paying per-test-case inference costs. For a skill test harness to be useful, a realistic test suite has 50-500 test cases, each running a full Claude Code session and then an LLM judge evaluation — at 2026 Claude Opus pricing, a full nightly CI run for 10 skills with 100 cases each is roughly $30-150/night. Indie skill authors will not pay this; enterprise authors will either (a) use MLflow's cost-optimized eval infrastructure or (b) demand deterministic non-LLM assertions that have much weaker generalization. The cost structure of honest skill testing is a hidden tax that makes adoption structurally difficult.

3. **[Governance, MED × HIGH = RED]** If Anthropic ships server-side skill linting or pre-publish trigger-test APIs (plausible given the trajectory of `/debug` and Skills 2.0 best practices), the test harness's ex-ante value is absorbed at the platform layer. Authors won't run CI against tests that the skill marketplace already ran for them. This is the "PyPI added automatic malware scanning so local scanners became optional" dynamic.

4. **[User behavior, HIGH × MED = RED]** The 85,000+ public Skills population includes an overwhelming majority (best-estimate 90%+) of one-off personal skills that will never be published, shared, or used past week two. The addressable "production skill author" population is plausibly 2,000-5,000 globally, not 85,000. Jest for JavaScript has millions of user-libraries; Jest for skills has, optimistically, 5,000 — this is a 1000x smaller TAM than the surface reading suggests, which constrains GitHub star potential and sustainability funding.

5. **[Scaling, MED × MED = YELLOW]** Skill behavior is non-deterministic even under fixed seeds — LLM outputs drift across Claude Opus model versions (Opus 4.6 vs 4.7 give meaningfully different outputs for the same prompt per internal observation). A snapshot-based test suite becomes brittle after every Anthropic model upgrade. Test authors must either (a) accept continuous "re-snapshot" churn or (b) maintain LLM-judge criteria that abstract over model changes — option (b) requires judge-prompt engineering that most authors lack.

## Probability × Impact Matrix

| # | Obstacle | Probability | Impact | Priority |
|---|----------|-------------|--------|----------|
| 1 | MLflow lightweight-CLI pivot absorbs consumer gap | High | High | RED |
| 2 | LLM-judge testing cost structure | High | Med | RED |
| 3 | Anthropic server-side linting absorbs ex-ante value | Med | High | RED |
| 4 | Production-skill-author TAM 1000x smaller than surface | High | Med | RED |
| 5 | Model-drift snapshot churn | Med | Med | YELLOW |

## Adjacent Market / Tech Shift Threats

- **Snapshot determinism via thinking-mode full-deterministic seeds**: If Anthropic ships fully deterministic inference for thinking mode in 2026-H2 (similar to OpenAI's seed parameter), the LLM-judge pattern becomes unnecessary for many test cases — cheap regex/schema testing suffices. This commoditizes the harness's differentiation.
- **MCP-first skill distribution shifts test surface**: If MCP replaces SKILL.md as the primary distribution protocol (likely within 18 months for enterprise), the test target shifts from description-triggering to tool-call correctness. Existing harness becomes the wrong abstraction.

## Confidence Level + Falsification Condition

**Confidence**: High — MLflow existence, platform-dependency precedent, and LLM-judge cost economics are independently verifiable and converge.
**Falsification**: Obstacles overstated if (a) MLflow commits to remaining enterprise-MLOps-only and publicly cedes consumer testing; AND (b) deterministic-seeded inference never ships across frontier models within 24 months; AND (c) the 85,000+ skill population contains a demonstrable 20%+ production-testing-appetite segment (would need survey data).

## Inversion Check

These obstacles could be overestimated if skill-author professionalization accelerates faster than assumed — if enterprise adoption compounds aggressively (codewave 40% 2026 projection materializes early), the "production skill author" population could reach 20,000-50,000 by end-2027, which would sustain a credible OSS test ecosystem even at low adoption percentages. The Jest analogy would then hold: Jest dominated JS testing only after the production-React population crossed a threshold, and skills could follow the same curve if enterprise compliance requirements force testing adoption. Additionally, the LLM-judge cost concern could be neutralized if the harness supports local-model judges (running a smaller judge model for offline CI), which would align with the OS-A' Open Model Optionality frame established in Phase 0 and would make the cost obstacle a solvable engineering choice rather than a structural block.

## Second-Order Effects

If the obstacle set is correctly identified, the downstream investigation priorities become: (1) the UX Strategist must specifically examine the "2,000-5,000 production author" hypothesis versus the "85,000+ total skill" population — this requires a persona exercise that distinguishes hobby skills from production skills and quantifies the gap, because the product definition hinges on which population is truly addressable. (2) Technical Architect must evaluate whether the harness can ship as a cross-host tool (MLflow, Anthropic, Cursor, Codex) instead of Claude-Code-only to expand the addressable population — this is a build-vs-scope tradeoff the market analysis did not surface. (3) Financial Analyst (if invoked) must model the LLM-judge cost structure explicitly, because sustainability is not about user willingness-to-pay but about whether the tool's operating cost exceeds any plausible OSS donation rate — a $30-150/night CI cost becomes a structural problem for donation-sustained projects. Among these three, question (2) is the pivot that most strongly affects whether C3 competes with MLflow or sits in a different category.
