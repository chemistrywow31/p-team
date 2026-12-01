## Candidate C1 — Claude Code Skill Debugger / Trigger Analyzer

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 1 (deep technical analysis).

**Market context absorbed**: Wave 1 established STRONG demand with quantified 50% activation rate, four independent 2026-Q1 diagnostic posts, and Anthropic `/debug` explicitly not covering trigger reasoning. Technical prioritization therefore emphasizes (1) trigger-reason reconstruction as load-bearing differentiation, (2) non-invasive local observation, and (3) a path that survives Anthropic shipping first-party trigger diagnostics.

### Existing Implementation Inventory

| Player name | Type | License | Architecture summary | Star count | Last release | Governance |
|---|---|---|---|---|---|---|
| [sjnims/cc-plugin-eval](https://github.com/sjnims/cc-plugin-eval) | OSS | MIT (per repo) | 4-stage pipeline (Analysis→Generation→Execution→Evaluation); parses SKILL.md, generates positive/negative prompts, runs headless Claude Code via Agent SDK, LLM-judge classifies trigger result | ~100-200 (new repo) | Active 2026-Q1 | Single maintainer (sjnims) |
| [imbflool/cc-plugin-eval](https://github.com/imbflool/cc-plugin-eval) | OSS fork | MIT | Fork of sjnims — evidence the wedge is being replicated but not yet consolidated | Fork | Recent | Single maintainer |
| [MLflow skills](https://github.com/mlflow/skills) | OSS | Apache-2.0 | YAML-config test harness; headless Claude Code + LLM-judge + rule-based judge; MLflow tracing backend | ~18-20k (parent mlflow) | Active 2026 | Databricks-backed org |
| [traceloop/openllmetry](https://github.com/traceloop/openllmetry) | OSS | Apache-2.0 | OpenTelemetry GenAI instrumentation; captures prompt/completion pairs in Python/TS/Go/Ruby | 6.6k+ | Active monthly releases | Traceloop (commercial-OSS hybrid) |
| Anthropic `/debug` | Closed | Proprietary | First-party session-state inspector; does NOT cover skill-trigger reasoning per Daniel San public question | N/A | Shipping 2026-Q1 | Anthropic |
| [Sentrial (YC W26)](https://www.ycombinator.com/companies/sentrial) | Closed | Commercial | Datadog-for-agents production monitoring; anomaly + auto-rollback | N/A | Launch 2026-Q1 | YC-funded company |

**Verification**: sjnims/cc-plugin-eval is the most direct competitor — it solves trigger **evaluation** (given a skill and a prompt, does it trigger?) but NOT trigger **explanation** (why didn't it trigger when it should have?). That gap is the real C1 wedge. [Source: sjnims/cc-plugin-eval README, retrieved 2026-04-21]

### Gap Analysis

- **Diagnostic explanation**: cc-plugin-eval reports PASS/FAIL but does not surface specific failure mode (description truncation at 250 chars, system-prompt overflow, overly narrative description, task-complexity threshold). The Ivan Seleznov failure taxonomy is published but not automated anywhere.
- **Counterfactual rewrite**: No existing tool proposes "rewrite your description to this — we predict 85% activation on similar prompts." This is the productized value layer above raw evaluation.
- **System-prompt budget auditing**: No tool reports "your 28 skills collectively consume 18.4k tokens of system prompt — skill X is the lowest-priority and gets truncated on prompts above token N." This is measurable from local observation.
- **Multi-skill collision diagnostics**: When two skills both match a prompt but only one triggers, no tool explains the ranking — authors rely on guesswork.
- **Replay in sandbox**: MLflow offers headless replay but is enterprise YAML-heavy; no lightweight `skill-debug <prompt>` CLI exists for interactive use.

### OS-C Feasibility Verification

Dev environment setup sketch (target ≤1 week for new contributor):

1. `git clone && cd <repo>`
2. `nvm use 20 && npm install` (TypeScript, Node 20+)
3. `uv pip install anthropic claude-agent-sdk mcp` (Python bridge for SKILL.md parsing)
4. Install Claude Code CLI + ensure `claude --version` ≥ 2026-Q1 build
5. `export ANTHROPIC_API_KEY=...` (sandbox key, rate-limited)
6. `npm run dev` to start CLI in watch mode
7. Run first diagnostic: `./bin/skill-debug examples/sample-prompt.txt examples/sample-skill/SKILL.md`
8. Unit tests: `npm test` (Vitest) + Python portion with `pytest`

**Verdict: YES — PASS.** No special hardware, no proprietary data, no model-weight access required. Existing cc-plugin-eval README already demonstrates a similar install path in under an hour.

### Technical Difficulty Assessment

Core technical challenges:

1. **Trigger reasoning reconstruction (HARD)**: Anthropic does not expose the server-side reasoning trace for skill selection. The debugger must either (a) run a local proxy + prompt-injection probe to observe which skills the model considers, (b) rebuild Anthropic's trigger algorithm heuristically via offline evaluation on a prompt set, or (c) construct a counterfactual model by running the same prompt with N skill-description variants and comparing activation. Approach (c) is tractable with 20-50 calls per diagnostic but API-budget-sensitive.
2. **Skill-ecosystem parsing (MEDIUM)**: SKILL.md + per-host extension parsing. Claude Code, Codex, Cursor each interpret description differently (per Agensi comparison). The parser must handle frontmatter variants without breaking.
3. **System-prompt budget auditing (EASY)**: Count tokens of all installed skills' descriptions via tiktoken/anthropic-tokenizer. Static analysis.
4. **LLM-judge robustness (MEDIUM)**: Categorizing failure mode ("truncation" vs "narrative-description") from model output requires a small rubric plus regression-test set. MLflow's judge pattern is a usable reference.

**Required expertise**: TypeScript + Python, Anthropic SDK fluency, prompt engineering, some tokenizer internals. No ML research, no infra ops.

**Estimated MVP effort ranges** (optimistic / expected / pessimistic, internal estimate — no external source):
- Core diagnostic engine: 4 weeks / 7 weeks / 12 weeks
- Counterfactual rewriter: 3 weeks / 6 weeks / 10 weeks
- CLI polish + docs: 2 weeks / 3 weeks / 5 weeks
- **Total MVP**: ~9 weeks / 16 weeks / 27 weeks — order-of-magnitude: one quarter.

### Model Dependency Tag

**Open-capable with degradation.** Primary use case targets Claude Code (so closed frontier by default), but the core technique — counterfactual description rewriting + system-prompt budget auditing — works for any host that uses description-matching skill triggering. Gemma 3n / Phi-4 can serve the LLM-judge role at reduced quality (≈15-25% judge disagreement with Claude-judge, acceptable for indie use). Load-bearing frontier capability: Claude's specific trigger algorithm, which is the object of study; this is opaque regardless of model choice.

### Architectural Proposal (sketch)

- **Core**: Node.js CLI + TypeScript with Python subprocess for SKILL.md parsing and token counting. Keep binary ≤50MB for `npm install -g`.
- **Diagnostic engine**: `skill-debug <prompt> [--skill <path>|--all-installed]` runs the prompt twice (with and without each candidate skill), diffs activation, infers failure mode from a rubric.
- **Counterfactual rewriter**: Given a failed skill, generate 3-5 description variants using a meta-skill prompt, re-evaluate activation on each, return ranked alternatives with "predicted activation delta: +42%" framing.
- **Output formats**: human-readable terminal report + JSON for CI integration + Markdown for posting to GitHub issues.
- **Open core + optional cloud replay**: keep CLI fully local; offer optional opt-in cloud service for long-tail prompt collection that improves the failure-mode rubric (similar to how ESLint's preset ecosystem evolved).

### Confidence Level

**High.** Dev environment is trivial, existing adjacent tools (cc-plugin-eval, MLflow skills) prove the category is implementable, and the specific wedge (trigger explanation vs. trigger evaluation) is empirically open as of 2026-04-21.

### Falsification Condition

The technical gap assessment is wrong if (a) sjnims/cc-plugin-eval adds trigger-explanation (not just evaluation) within the next 8 weeks, OR (b) Anthropic exposes a `trigger_reason` field on the API within 12 weeks, making heuristic reconstruction unnecessary, OR (c) Skills 3.0 switches to explicit tool-routing (removing the auto-trigger problem entirely), which would invalidate the product premise.

### Inversion Check

The gap could be smaller than assessed under three conditions. First, if Anthropic's internal telemetry already drives a `/debug` expansion that covers trigger reasoning, then the 6-12 month product window closes before this product reaches critical mass — observable by watching Claude Code release notes. Second, if the 50% activation rate cited by dev.to reflects poorly-written skills rather than a systemic trigger ambiguity, the diagnostic surface shrinks to "rewrite these bad descriptions," which can be solved by a single reference article rather than a tool. Third, MLflow skills could ship a lightweight CLI wrapper that repackages their existing harness with prettier output — absorbing 70% of indie-author diagnostic need despite being enterprise-framed.

### Second-Order Effects

If the gap assessment is correct and this product ships, three implementation patterns emerge that matter beyond C1 itself. First, counterfactual-rewrite becomes a reusable pattern for any skill-quality tool: C3 (test harness) can adopt it to suggest "your skill fails on prompt X — try description variant Y," and C2 (cross-host compiler) can use it to auto-tune per-host description variants, creating a shared primitive. Second, the failure-mode rubric becomes an ecosystem standard that marketplaces (skills.sh, SkillsMP) could adopt as a pre-publish lint, shifting quality enforcement upstream to discovery. Third, open-source diagnostic tools following this pattern will produce CVE-style "skill vulnerability" reports (e.g., "Skill X is chronically truncated on Claude Code Skills 2.0"), which positions the author as an ecosystem quality researcher — a credential that no closed-source incumbent (Sentrial, Anthropic internal) can match at the same credibility level because Anthropic cannot publicly criticize first-party ecosystem quality.
