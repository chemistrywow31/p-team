## Candidate C3 — Claude Code Skill Test Harness (Jest-for-skills)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 1 (deep technical analysis).

**Market context absorbed**: Wave 1 classified demand as STRONG with three concrete signals: MLflow shipped enterprise harness (direct first-mover validation), 85,000+ public skills × 27 platforms (scale-driven quality need), Skills 2.0 2026-04-01 documentation endorses "trigger testing" as best practice without shipping a framework. Technical prioritization therefore focuses on (1) developer-first ergonomics vs. MLflow's YAML-heavy config, (2) LLM-judge-lite for cost control, (3) snapshot testing for deterministic regressions.

### Existing Implementation Inventory

| Player name | Type | License | Architecture summary | Star count | Last release | Governance |
|---|---|---|---|---|---|---|
| [MLflow skills](https://github.com/mlflow/skills) | OSS | Apache-2.0 | Python + YAML config; headless Claude Code; LLM-judge + rule-based judge; MLflow tracing backend | ~18-20k (parent) | Active 2026 | Databricks-backed |
| [sjnims/cc-plugin-eval](https://github.com/sjnims/cc-plugin-eval) | OSS | MIT | TypeScript 4-stage; positive/negative test generation via LLM; Agent-SDK runner | ~100-200 | Active 2026-Q1 | Single maintainer |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | OSS | MIT (OpenAI-owned) | CLI + library; YAML test suites; regex / contains / schema / cost / latency assertions; 50+ red-team vulnerability scans | 8-10k | Very active | OpenAI/promptfoo team |
| [DeepEval (confident-ai)](https://github.com/confident-ai/deepeval) | OSS | Apache-2.0 | Python pytest-based; 50+ scored metrics (G-Eval, hallucination, relevancy); test-case objects | 3-4k | Very active | Commercial-OSS hybrid |
| [LambdaTest agent-skills](https://github.com/LambdaTest/agent-skills) | OSS | MIT | Skill library that GENERATES unit tests for user code; does NOT test skills themselves — wrong-target pattern | Low | Recent | LambdaTest |
| Anthropic first-party | Closed | Proprietary | `/debug` exists; no `/test-skill` as of 2026-04-21 | N/A | N/A | Anthropic |

**Verification**: MLflow is a genuine first-mover but framed as enterprise MLOps (YAML config, MLflow tracking-server dependency). promptfoo solves the *string-output* test problem but is skill-unaware. The Jest-for-skills wedge — lightweight CLI, snapshot testing, skill-aware assertions (trigger, reference-load, tool-use) — is empirically open.

### Gap Analysis

- **Skill-aware assertions**: `expect(skill).toTrigger(prompt)`, `expect(skill).toReadReferences(['ref1.md'])`, `expect(skill).toCallTool('Read')` do not exist in any current framework. promptfoo operates on string I/O; MLflow operates on traces but only reports via dashboards. None provide a Jest-like fluent assertion API.
- **Snapshot testing for skill output**: `toMatchSnapshot()` with auto-regenerate-on-diff for stable prompts — not implemented anywhere.
- **Negative-trigger assertions**: Skills 2.0 introduces negative triggers but no test framework supports `expect(skill).not.toTriggerOn(prompt)` systematically.
- **Cost-aware test runners**: MLflow ignores cost; promptfoo tracks cost but doesn't budget-limit a test suite. Indie authors need `--max-cost $5` hard stop.
- **Regression caching**: A skill's prompts stay stable across model versions but model outputs drift — no framework caches "last-seen judgment: PASS" to avoid re-running every prompt on every commit.
- **Marketplace integration**: No framework emits a badge-ready output (`has-tests: 97% pass on 50 prompts`) that skills.sh or SkillsMP could render.

### OS-C Feasibility Verification

Dev environment setup sketch:

1. `git clone && cd skill-test`
2. `pnpm install` (Node 20+, TypeScript)
3. `uv pip install anthropic claude-agent-sdk tiktoken` (Python parser + tokenizer)
4. Install Claude Code CLI + `export ANTHROPIC_API_KEY=...`
5. Scaffold: `npx skill-test init my-skill/` creates `skill.test.ts` + example
6. Run: `npx skill-test run` (parallelizable with `--workers 4`)
7. Snapshot review: `npx skill-test review` diff UI
8. CI template: GitHub Actions matrix runs on PR per MLflow-blog pattern

**Verdict: YES — PASS.** This is identical to onboarding any modern JS test runner (Vitest, Jest). Zero hardware, no proprietary data, standard SDK dependencies.

### Technical Difficulty Assessment

Core technical challenges:

1. **LLM-judge economics (MEDIUM-HARD)**: To assert "skill produced the right output," you need either deterministic assertions (regex/schema/contains — promptfoo pattern) or LLM-judge (MLflow pattern). A Jest-for-skills that makes the deterministic path first-class (and LLM-judge an explicit opt-in `expect(skill).toMatchIntent(...)`) controls cost. Determinism hacks (temperature=0, fixed seed when supported, snapshot matching) reduce judge calls to rare regressions.
2. **Skill mounting orchestration (MEDIUM)**: Running headless Claude Code per test requires clean skill-install/uninstall between tests or isolation via temporary project directories. MLflow solves this by copying the skill into a template project per run — viable pattern.
3. **Trigger observation without first-party API (MEDIUM)**: Like C1, detecting whether a skill triggered requires either (a) reading the agent's tool-call trace for the skill's characteristic operations, (b) matching output fingerprint to skill template, or (c) injecting a marker prompt the skill is instructed to echo. Approach (a) is most reliable and aligns with OpenLLMetry instrumentation.
4. **Parallel test execution (MEDIUM)**: API rate limits + cost fairness require token-bucket concurrency control. promptfoo has a reference implementation.

**Required expertise**: TypeScript, Vitest/Jest internals (for familiar API feel), Anthropic SDK, subprocess + file-system isolation, basic prompt engineering.

**Estimated MVP effort ranges** (internal estimate — no external source):
- Core runner + assertion library: 5 weeks / 8 weeks / 14 weeks
- Snapshot testing + review UX: 3 weeks / 5 weeks / 9 weeks
- CI integration + documentation: 2 weeks / 4 weeks / 6 weeks
- **Total MVP**: ~10 weeks / 17 weeks / 29 weeks — order-of-magnitude: one quarter.

### Model Dependency Tag

**Open-capable with degradation.** Default runtime is Claude Code (closed frontier), but the test framework is host-agnostic at the assertion layer. Support for Codex CLI, Cursor, Gemini CLI is additive. LLM-judge can downgrade to Gemma 3n or Phi-4 locally when rule-based assertions cover ≥80% of cases. Load-bearing frontier capability: the skill runtime being tested (Claude Code's auto-trigger), which is a property of the test target, not the harness itself.

### Architectural Proposal (sketch)

- **Layered assertions**: `expect(skill)` fluent API → `.toTrigger(prompt)`, `.not.toTrigger(prompt)`, `.toProduce(matcher)`, `.toMatchSnapshot()`, `.toCallTool(name)`, `.toBeUnder(cost)`.
- **Test runner**: Vitest-compatible (reuse Vitest's config, worker pool, reporter plumbing — save engineering weeks). Tests authored as `.skill.test.ts` files.
- **Judge strategy pipeline**: (1) try deterministic assertion → (2) try snapshot → (3) fall back to LLM-judge. Each step is explicit in the assertion chain.
- **Headless Claude Code bridge**: spawn Claude Code CLI with skill mounted in isolated tempdir; capture structured tool-call trace via OpenLLMetry instrumentation; close session.
- **Output**: JUnit XML for CI, human terminal report, JSON for marketplace badge — emit `skill-quality.json` that skills.sh/SkillsMP can auto-render.
- **Ecosystem hook**: plugin interface so C1 (Skill Debugger) can contribute "trigger-explanation" assertions, and C2 (Compiler) can run the test matrix against N host variants.

### Confidence Level

**High.** OSS substrates (promptfoo, Vitest, OpenLLMetry, MLflow patterns) are battle-tested; the novel work is the skill-aware assertion layer and the Jest-like developer UX — both bounded engineering tasks.

### Falsification Condition

The technical gap assessment is wrong if (a) MLflow ships a lightweight `mlflow skills test` CLI with no MLflow-tracking-server dependency in the next 12 weeks, OR (b) Vercel adds a test layer to `npx skills` that absorbs the indie use case, OR (c) Anthropic ships first-party `/test-skill` in a Claude Code Skills 3.0 release with trigger-assertion primitives.

### Inversion Check

The gap could be smaller than assessed under three conditions. First, the indie developer culture may be satisfied with `curl $ANTHROPIC_API -d ...` ad-hoc snapshot scripts rather than a framework — Jest only won when the React component-test pattern made it unavoidable, and no analogous "forcing function" is visible for skills yet. Second, MLflow's harness is already in-market and the community's network-effects gravity may consolidate there despite UX friction; an enterprise-backed tool can absorb user gaps by adding a CLI wrapper faster than an indie entrant can build brand. Third, if skill-authoring becomes AI-generated (Claude writes SKILL.md for users), the author population shrinks and per-author test-authoring declines — shifting the value from "framework" to "auto-tested skills at publish time."

### Second-Order Effects

If the gap assessment is correct and a Jest-for-skills ships, three implementation patterns emerge. First, the assertion vocabulary becomes a de facto spec: `toTrigger / toProduce / toCallTool / toMatchSnapshot` is simple enough that Anthropic, Cursor, Codex, Gemini CLI will either adopt it natively or be pressured to support it — similar to how `expect().toBe()` crossed JS runtimes. Second, marketplaces can render a "test-coverage score" per skill, converting test authoring from developer hygiene into marketplace-ranking signal, which raises publishing-quality pressure ecosystem-wide and eventually pushes Anthropic's discovery algorithm to factor test presence. Third, compositional synergy with C1 and C2 creates a skill-quality toolchain (debug → test → compile) sharing the same trace format and CI pipeline — each tool amplifies the others' value and makes the stack harder for first-party incumbents to displace piecemeal because a single-vendor solution would need to replace three tools simultaneously.
