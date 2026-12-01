# C3 — Claude Code Skill Test Harness (Jest-for-skills): PR/FAQ Draft

**Status**: Draft, written 2026-04-21. Customer perspective, fictional launch.

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 1 candidate. Scoring composite 4.29, Novelty 4.3.

---

## Press Release (fictional launch announcement)

### Headline
**`skill-test` ships v1.0 — the Jest-for-skills framework that lets any developer write, run, and badge skill tests with the fluent API they already know.**

### Subhead
Claude Code skill authors manage 85,000-plus public skills across 27 platforms with no standard quality signal. `skill-test` introduces a Jest-compatible fluent assertion layer (`expect(skill).toTrigger(prompt)`, `.toCallTool('Read')`, `.toMatchSnapshot()`), a cost-capped test runner, and a marketplace-ready JSON badge — turning skill testing from a bespoke chore into a one-line assertion. Users go from zero to first-passing-test in under 10 minutes, with a nightly CI budget cap as low as $5 for a 100-case suite.

### Opening — the customer story

Jordan Okonkwo is CTO of a 12-person B2B SaaS. The engineering team maintains five internal Claude Code skills used daily — a PR-description writer, a commit-message linter, a migration generator, a test-scaffolder, and a customer-support-reply drafter. When Claude Opus 4.7 shipped, three of the five skills produced subtly different output on the same prompts. The team did not find out for two weeks, after a support-draft skill started suggesting refund amounts that exceeded customer-plan caps. Jordan spent three weekends building a home-grown curl-plus-diff script to catch regressions; the script broke every time Anthropic shipped a model update. He had no testing primitives designed for skills.

### Customer quote

"We have been shipping skills for six months with no net. The first time `skill-test` caught a regression for us, it paid for itself twice over — a support-reply skill started suggesting refund logic outside our policy after a model update, and the snapshot assertion blocked the merge. Before, my team wrote shell scripts we did not trust. Now we run `skill-test` in CI and our skills ship on Mondays instead of Fridays-and-fingers-crossed."
— Jordan Okonkwo, CTO, 12-person B2B SaaS, 5 production Claude Code skills

### Body — what the tool does in plain language

`skill-test` is a developer-first test framework for Claude Code skills, modeled on Jest's ergonomics. You write test files in TypeScript (`skill.test.ts`), use a fluent assertion API you already know (`expect(skill).toTrigger(prompt)`, `.toProduce(matcher)`, `.toCallTool('Read')`, `.toMatchSnapshot()`), and run them with `npx skill-test run`. The runner ships with a Vitest-compatible worker pool, parallelizable execution, strict per-run cost caps (`--max-cost 5`), layered assertions (deterministic first, LLM-judge as explicit opt-in), snapshot testing with a review UI, and JUnit XML plus a marketplace-ready `skill-quality.json` badge output. No YAML config, no tracking server, no enterprise scaffold. Zero to first-passing test in under 10 minutes.

### Creator quote

"MLflow Skills proved the category is real and shipped enterprise-first. promptfoo proved the assertion pattern works for string I/O. The missing piece is a test framework that speaks fluent Jest to skill authors and controls cost like a CI tool, not a research harness. That is what `skill-test` is."
— the creator

### Call to action

```bash
pnpm add -D skill-test
npx skill-test init ./my-skill
npx skill-test run
```

Repo: github.com/{org}/skill-test — MIT licensed, Vitest-compatible runner, first badge-ready test report in under 10 minutes.

---

## FAQ

### Q1. Why build this instead of waiting for Anthropic, MLflow, or Vercel to ship a native skill testing tool?

MLflow already shipped — in 2026, with a full test harness using YAML config and an MLflow tracking-server backend. Waiting for Anthropic is incompatible with the fact that a non-Anthropic vendor has already validated the category. The right question is "why not wait for MLflow to ship a lightweight CLI?" MLflow's revenue motive is enterprise MLOps; they will prioritize enterprise features (RBAC, lineage, governance dashboards) for the next 12-18 months before optimizing for hobbyist ergonomics — that is their roadmap trajectory, not a guess. Similarly, Vercel's `skills.sh` CLI is a publishing and registry tool; adding a test runner would duplicate promptfoo, which Vercel has no strategic reason to absorb. The developer-first test-framework wedge — Jest ergonomics, cost caps, badge output — sits in a gap none of them will fill for a year. We fill it now.

### Q2. Why open source and not commercial?

Because the framework's value compounds when marketplaces adopt our badge format as a discovery-algorithm input — "tested skills surface first" — which cannot happen if the tool is paywalled. Commercial revenue, if and when we add it, will come from a cloud-execution tier (run the test suite on our hardware with pre-cached skills to save API budget) that is explicitly opt-in. The core runner and assertion library remain MIT forever. This is the pattern promptfoo and Vitest follow successfully.

### Q3. Who is this NOT for?

This is not for one-off personal skills that no one else ever runs — if your skill is a bash-alias-replacement you wrote for your own laptop, writing a test is overkill. It is also not for enterprise ML-platform teams who already operate MLflow, since MLflow's governance features (RBAC, lineage, model registry) are out of our scope. And it is not for researchers who evaluate model outputs for capability benchmarking — that is DeepEval or PaperBench territory, and the assertions we provide are skill-workflow assertions, not capability-benchmark rubrics.

### Q4. What is the minimum setup to get value?

Three commands: `pnpm add -D skill-test`, `npx skill-test init ./my-skill`, `npx skill-test run`. The `init` scaffold drops a `skill.test.ts` with three example assertions. You edit in prompts that should trigger your skill, run, and within 10 minutes you have a passing test and a `skill-quality.json` you can attach to your marketplace listing. No YAML, no tracking server, no environment variables beyond `ANTHROPIC_API_KEY`.

### Q5. How is this different from MLflow Skills or promptfoo?

MLflow Skills is YAML-config first, requires an MLflow tracking-server for result persistence, and is framed as enterprise MLOps. `skill-test` is TypeScript-first, ships as a standalone binary with no backend dependency, and optimizes for the indie-to-small-team developer workflow. promptfoo tests string-level prompt output but has no skill-awareness — it cannot assert `expect(skill).toTrigger(prompt)` or `.toCallTool('Read')` because those primitives require a skill-runtime bridge to Claude Code. We built that bridge as the core differentiator.

### Q6. What is my honest cost risk?

LLM-judge assertions are expensive. A naive test suite of 100 cases running full LLM-judge per case on Claude Opus 4.7 costs roughly $30-$150 per CI run at 2026-Q2 pricing — we know, because we modeled this in our Wave 2 analysis. `skill-test` manages this with a layered assertion strategy: deterministic (regex, schema, `toCallTool`) runs first, snapshots catch stable regressions at near-zero cost, and LLM-judge is an explicit opt-in for the 10-20 percent of cases where output shape is inherently non-deterministic. Plus `--max-cost 5` is a hard cap — the runner exits before exceeding your budget. Our target: a 100-case nightly CI at $3-$8.

---

## What This Product Is NOT

- **NOT a capability benchmark.** We do not test "can Claude Code solve HumanEval-style coding tasks." We test "does your specific skill behave consistently across inputs." Rationale: strategic choice — capability benchmarks are a different product category already served by DeepEval, promptfoo, and academic frameworks.

- **NOT a replacement for MLflow Skills in enterprise environments.** We do not ship RBAC, lineage tracking, or a centralized tracking server. Enterprise teams who need those stay on MLflow; we do not compete on that axis. Rationale: focus — indie developer ergonomics is our wedge.

- **NOT a skill generator or code-generation tool.** We do not auto-write tests from your SKILL.md. You author the tests; we run them with great ergonomics. Rationale: strategic choice — auto-generated tests are low-quality signal, and the Jest pattern succeeded precisely because tests are human-intent expressions.

- **NOT a Claude-Code-only framework long-term.** Version 1 targets Claude Code only because that is where the skill runtime is most mature. Version 2 adds Cursor, Codex CLI, Gemini CLI support — but we deliberately launch single-host to avoid the cross-host complexity tax at v1. Rationale: technical constraint on v1 only; cross-host is roadmap.

- **NOT a cloud SaaS on day one.** The runner runs entirely on your machine using your API key. A future opt-in cloud-execution tier (to save API budget and share cache) is roadmap, not launch. Rationale: cost — cloud SaaS revenue motive would pull us toward enterprise features and away from the indie-developer wedge.

---

## Measurable Outcome (with falsification)

**Claim**: `skill-test` delivers time-to-first-passing-test under 10 minutes on a cold developer machine, with a 100-case nightly CI cost under $8 using the default layered assertion strategy.

**Falsification**: The claim is wrong if, in a 30-developer beta program measuring clock-time from `npm install` to first green CI run, median time exceeds 20 minutes OR if default-strategy 100-case CI cost exceeds $15 on Claude Opus 4.7 pricing. Both are externally measurable.

---

## 10x Test

**Verdict: 10x improvement.** Before-state baseline is home-grown curl-plus-diff scripts (Jordan's story) or MLflow YAML setup (~2-hour onboarding with tracking-server dependency per MLflow blog). After-state is 10-minute Jest-like onboarding with badge-ready output. Setup time compression ~12x, ergonomic compression from "unfamiliar infrastructure" to "API you already know" is categorical. Plus the badge integration converts testing into a marketplace-visible signal, which no alternative offers. SWITCHING COST RISK not flagged.
