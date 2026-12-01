## Candidate C11 — Portable Agent Folder Standard + Reference Implementation

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth).

### Demand Evidence

1. **Reference implementation already exists on GitHub**: codejunkie99/agentic-stack describes itself as "One brain, many harnesses. Portable .agent/ folder (memory + skills + protocols) that plugs into Claude Code, Cursor, Windsurf, OpenCode, OpenClaw, Hermes, or DIY Python — and keeps its knowledge when you switch." This is direct pre-existence proof of the concept, though not yet widely adopted. [[codejunkie99/agentic-stack](https://github.com/codejunkie99/agentic-stack), retrieved 2026-04-21]
2. **AGENTS.md standard has 57,000+ files across GitHub and 60,000+ OSS projects adopting it**: Cross-tool portability of configuration is a solved-ish problem at the config-file layer, leaving the gap at the stateful-context layer (memory + skills + protocols). [[Ry Walker Research](https://rywalker.com/research/agentic-skills-frameworks) + [articsledge](https://www.articsledge.com/post/agent-skills), retrieved 2026-04-21]
3. **SKILL.md cross-platform standard spans 27 major platforms** (Claude Code, Cursor, Copilot, Codex, Gemini CLI, Kiro, Amp, Manus, OpenCode, Goose, Roo Code, Windsurf, Antigravity, GitHub Copilot, 35+ other platforms per VoltAgent). The portability need at the skill layer is met; the state layer is not. [[The Prompt Index](https://www.thepromptindex.com/how-to-use-ai-agent-skills-the-complete-guide.html), retrieved 2026-04-21]
4. **affaan-m/everything-claude-code has 82k stars** as a cross-harness agent system (Medium 2026 calls it "the 82K-Star Agent Harness That's Dividing the Developer Community"). Attention is high; standardization is not yet locked. [[Medium — Everything Claude Code](https://medium.com/@tentenco/everything-claude-code-inside-the-82k-star-agent-harness-thats-dividing-the-developer-community-4fe54feccbc1), retrieved 2026-04-21]
5. **OSS Insight characterizes Agent Skills as "a transitional layer"** — explicitly signaling that the current standard is provisional and a more portable abstraction is expected. This is the market expectation that C11 addresses. [[OSS Insight](https://ossinsight.io/blog/agent-skills-explosion-2026), retrieved 2026-04-21]

### User Population Order-of-Magnitude

**Ballpark: tens of thousands, scaling to 100K+**. Proxies:
- 96k r/ClaudeCode + 747k r/ClaudeAI members indicate the Claude Code developer pool alone is tens of thousands active
- 85,000+ public Skills × 27 platforms represents overlap pain — any developer using 2+ tools faces this problem
- 40% of enterprise applications projected to include task-specific AI agents in 2026 (codewave) → enterprise teams bouncing between Codex/Claude/Cursor are the natural buyers of portability
- "Great Agent Platform Consolidation" dev.to 2026 article explicitly discusses developers consolidating agent setups — demand for unified state is observable [[dev.to practiceoverflow](https://dev.to/practiceoverflow/the-great-agent-platform-consolidation-why-im-rethinking-my-9-side-project-agent-4mba), retrieved 2026-04-21]

### Demand Signal Strength

**Classification: MODERATE.**

The evidence supports MODERATE demand at Medium confidence because: (1) the need is explicitly articulated by ecosystem commentators (OSS Insight, latent.space, benjamincrozat); (2) a reference implementation already exists (agentic-stack) and the "everything-claude-code" 82k-star project shows attention; (3) however, the demand is not yet quantitatively measurable as urgent pain — developers tolerate per-tool state duplication because tool-switching happens at project boundaries, not hourly; (4) the standard-setting opportunity is attention-rich but commercially thin — standards are rarely commercialized successfully; (5) compared to C1 (explicit 50% activation pain) C11 is a latent demand not yet at the "I need this today" stage.

### Why Not Dominated Yet (2 hypotheses)

**Hypothesis 1**: Each host (Claude Code, Cursor, Codex) has incentive to keep state proprietary to retain users. Portability standards emerge either from vendor consensus (unlikely — competitive) or from community pressure forcing convergence (possible — AGENTS.md is an early example). Evidence: AGENTS.md standard took 6+ months to consolidate despite obvious benefit; `.agent/` portable folder would need similar grassroots mobilization. [[benjamincrozat AGENTS.md](https://benjamincrozat.com/agents-md), retrieved 2026-04-21]

**Hypothesis 2**: The technical challenge is not the file format but semantic preservation across hosts with different capabilities (e.g., Claude Code skill auto-triggering semantics differ from Cursor Rules' explicit invocation). Evidence: Agensi article "Claude Code Skills vs Cursor Rules vs Codex Skills" explicitly discusses behavioral divergence; an adapter layer requires per-host shims, which is ongoing maintenance burden most OSS projects don't sustain. [[Agensi](https://www.agensi.io/learn/claude-code-skills-vs-cursor-rules-vs-codex-skills), retrieved 2026-04-21]

### Adjacent Market Threats (Paranoid Scan)

- **Substitute products**: (1) AGENTS.md + SKILL.md together already cover ~70% of portability need; the incremental `.agent/` value is state-preservation (memory, history). (2) OpenCode / Goose / Roo Code already position as "bring your own stack" with partial portability. (3) Hermes, Pi Coding Agent, DIY Python loops — each has a competing portability approach.
- **Potential new entrants (12 months)**: (1) Anthropic could ship first-party "memory export" that dominates because of vendor lock-in reduction promise. (2) OpenAI/Cursor could agree on a "schema.agent" spec forcing convergence upstream of any indie standard. (3) GitHub — which owns Copilot, hosts 57k AGENTS.md files, and owns the git substrate — is the highest-probability standard-setter. (4) **Non-obvious entrant**: LangChain / LlamaIndex, which already have memory abstractions and could productize their storage schema as the portable standard.
- **Technology shifts**: (1) If MCP becomes the primary agent-to-tool protocol and skills become MCP-served, the portable folder becomes a `.mcp/` folder managed differently — changing the surface area. (2) If LLMs develop long-term memory natively (Claude 5, GPT-6), external memory files become less necessary and the portability value shrinks. (3) Containerization (Docker-based agent environments) could subsume the portable-folder concept as a full sandboxed image rather than a directory.

### Confidence Level

**Medium confidence.** Evidence of latent demand is strong (82k-star harness, OSS Insight commentary, existing reference impl), but "active pain" signals are weaker than C1/C3. Standard-setting opportunities are attention-rich but commercially uncertain.

### Falsification Condition

Demand validation for C11 is wrong if GitHub, Anthropic, or OpenAI ships a de-facto portability standard (e.g., `.agent/` folder schema) within 6 months, absorbing the reference-implementation role; OR if MCP-first skill distribution replaces file-based skill bundling entirely, changing the portability surface.

### Inversion Check

Demand could be overestimated under three conditions. First, developers may not actually switch between Claude Code / Cursor / Codex as often as forum discussion implies — the pain of migration is concentrated at job-change or new-project events, not routine workflow, which could mean the actual "tool-hopping" population is smaller than it appears online. Second, the standard-setting nature of this project means commercial capture is inherently limited; if Willy's motivation includes monetization adjacency, C11 is weaker than C1/C3. Third, the existing reference implementation (codejunkie99/agentic-stack) may already occupy the mindshare space — its <100 GitHub stars suggests the audience is not yet mobilized, which either means the category is emergent (opportunity) or that no real demand exists yet (overestimation risk).

### Second-Order Effects

If demand is correctly estimated and a good portable-folder standard emerges, three downstream consequences follow. First, tool-vendor lock-in softens, which increases platform churn and benefits whichever tool ships the best adapter layer — accelerating market competition on UX rather than on proprietary state. Second, team-onboarding (handing a new developer the `.agent/` folder) becomes an atomic operation analogous to `git clone + npm install`, which standardizes knowledge transfer and raises team-productivity norms ecosystem-wide. Third, the standard's file schema becomes a marketplace input — skill-testing tools, analytics platforms, and skill-discovery tools can all anchor on the standard, creating an ecosystem above the standard rather than parallel to it. This compositional leverage is the highest-value second-order effect and partially offsets the low commercial capture of standard-setting.
