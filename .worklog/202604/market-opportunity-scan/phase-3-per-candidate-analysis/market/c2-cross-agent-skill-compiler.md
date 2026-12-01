## Candidate C2 — Cross-Agent Skill Compiler (Claude / Codex / Cursor / Gemini)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth).

### Demand Evidence

1. **alirezarezvani/claude-skills manually ports 232+ skills across 9 hosts** (Claude Code, Codex, Gemini CLI, Cursor + 8 more). Manual maintenance is the revealed pain signal — if cross-compilation were unnecessary, the repo wouldn't exist. [[alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills), retrieved 2026-04-21]
2. **sickn33/antigravity-awesome-skills curates 1,400+ skills for Claude Code, Cursor, Codex CLI, Gemini CLI, Antigravity** — the scale alone demonstrates the per-host artifact duplication problem. [[sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills), retrieved 2026-04-21]
3. **SKILL.md formalized as open standard Dec 2025, now supported by 11+ tools** including Claude Code, Cursor, Copilot, Codex, Gemini CLI, Kiro, Amp, Manus, OpenCode, Goose, Roo Code — but each tool interprets description-triggering differently per Agensi's comparison, forcing per-host tuning. [[The Prompt Index](https://www.thepromptindex.com/how-to-use-ai-agent-skills-the-complete-guide.html) + [Agensi](https://www.agensi.io/learn/claude-code-skills-vs-cursor-rules-vs-codex-skills), retrieved 2026-04-21]
4. **85,000+ public Agent Skills across 27 platforms** → compounding artifact proliferation. [[codewave](https://codewave.com/insights/understanding-ai-agent-skills-guide/), retrieved 2026-04-21]
5. **skills.sh Vercel launched Jan 2026 with publishing infrastructure but no compilation layer** — meaning authors publish once but tune per-host manually. Find-skills by Vercel Labs alone has 579,000+ installs, indicating the scale of affected authors. [[skills.sh](https://skills.sh/docs) + [virtualuncle](https://virtualuncle.com/agent-skills-marketplace-skills-sh-2026/), retrieved 2026-04-21]

### User Population Order-of-Magnitude

**Ballpark: tens of thousands of active skill authors** across the ecosystem. If 10% of the 85,000+ public-skill author pool maintains skills for multiple hosts, that's 8,500+ direct users today. Enterprise adoption (40% of enterprise apps with AI agents in 2026 per codewave) expands this to 50,000+ in 24 months.

### Demand Signal Strength

**Classification: MODERATE-STRONG.**

The evidence supports MODERATE-STRONG demand at Medium-High confidence because: (1) manual porting repos (alirezarezvani 232+, sickn33 1,400+) are direct pre-existence proof of the need; (2) the cross-platform SKILL.md standard has widened the surface of the pain rather than resolving it — each platform interprets triggers differently; (3) however, unlike C1 (50% activation pain is acute), cross-compilation is tolerable — authors do it once per release rather than daily. Demand is real but not emergency-grade.

### Why Not Dominated Yet (2 hypotheses)

**Hypothesis 1**: Hosts optimize for their own skill ecosystems and intentionally diverge on triggering semantics to differentiate — which makes "compile once, run everywhere" a moving target rather than a stable spec. Evidence: Agensi comparison shows Claude Code, Cursor Rules, and Codex Skills each apply different description-matching algorithms, and Skills 2.0 (Apr 2026) added negative-triggers + progressive-disclosure that didn't propagate to other hosts. A compiler must track every host's semantic changes in near-real-time.

**Hypothesis 2**: The compilation problem requires both (a) source-format richer than any single host's SKILL.md (extra metadata: per-host hints, fallback phrasing) and (b) per-host heuristics for triggering language. No indie author has simultaneously acquired host-semantics expertise + compiler engineering + taste-for-prompt-rewriting. Evidence: alirezarezvani chose manual porting (a human author's call per skill) rather than building a compiler, implying the human-judgment density is high.

### Adjacent Market Threats (Paranoid Scan)

- **Substitute products**: (1) The SKILL.md standard itself may converge enough that per-host tuning becomes unnecessary — if trigger behavior standardizes across hosts, the compilation value drops. (2) AI-generated skills (one model writes SKILL.md for each target) could become the norm via a Claude Skill called "port-my-skill" — commoditizing the work this tool would do. (3) Manual porting with AI assistance is already the dominant workflow.
- **Potential new entrants (12 months)**: (1) skills.sh / Vercel has publishing infrastructure and could add a "publish to all hosts" compiler as an extension to their CLI — high probability. (2) Anthropic ships "Claude Skill Exporter" officially. (3) VoltAgent, which already curates 1,000+ cross-compatible skills, could release an in-house compilation tool. (4) **Non-obvious entrant**: OpenAI, which adopted SKILL.md in Dec 2025, has incentive to lock skill portability to its own tooling.
- **Technology shifts**: (1) If MCP replaces SKILL.md as the primary skill-distribution protocol, skills become MCP servers rather than markdown + scripts, changing the compilation surface. (2) If Anthropic adds trigger-explanation APIs (cf. C1), compilation could become purely mechanical and trivializable. (3) A "skill LSP" (Language Server Protocol-style) with per-host semantic linting would reduce compilation to a style-check operation.

### Confidence Level

**Medium-High confidence.** The manual-porting repos are a strong revealed-preference signal. Some uncertainty on whether SKILL.md convergence will make compilation redundant in 12-24 months.

### Falsification Condition

Demand validation for C2 is wrong if (a) the SKILL.md triggering semantics converge across hosts, eliminating per-host tuning, OR (b) Vercel/Anthropic ships first-party cross-host compilation at skills.sh level within 12 months, OR (c) MCP replaces SKILL.md as the standard and the compilation problem shifts to a different substrate.

### Inversion Check

Demand could be overestimated under three conditions. First, the 232+ skill manual-port repo may represent a single author's side project rather than community-validated need — if other skill authors aren't also maintaining multi-host versions of their skills, the addressable population could be 10x smaller than the ecosystem scale suggests. Second, the quality gap between manually ported skills and auto-compiled skills may be large — if trigger quality matters more than trigger existence, authors may prefer to maintain one host's skill well rather than four hosts poorly. Third, the recent consolidation narrative (dev.to "Agent Platform Consolidation") suggests developers are picking one primary agent and dropping the others, which would shrink the multi-host user population over time rather than growing it.

### Second-Order Effects

If demand is correctly estimated, three downstream effects follow. First, the compiler's canonical source format becomes the de-facto "richer SKILL.md" that outlasts any single host — potentially becoming the spec that Anthropic/OpenAI eventually standardize on. Second, the compiler's output quality will drive marketplace install rankings — compiled skills will cluster at the top of skills.sh or skillsmp if they consistently trigger, creating author incentive to adopt the tool. Third, cross-host compilation feedback (where one host accepts a skill but another rejects it) becomes a diagnostic data source for ecosystem-level quality trends, which is publishable research about agent behavior differences. This third effect is the highest-leverage: it turns the tool into a research platform, aligning directly with Willy's Learning Value motivation.
