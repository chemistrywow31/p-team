## Candidate C2 — Cross-Agent Skill Compiler (Claude / Codex / Cursor / Gemini)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth).

**Market context absorbed**: Wave 1 classified demand as MODERATE-STRONG — alirezarezvani manually ports 232+ skills across 9 hosts (revealed pain); sickn33 curates 1,400+; SKILL.md cross-platform spans 27 tools; skills.sh has publishing but no compilation. Technical prioritization emphasizes (1) host-semantics fidelity per target, (2) preserving author intent under translation, (3) publish-to-all-hosts one-command workflow.

### Existing Implementation Inventory

| Player name | Type | License | Architecture summary | Star count | Last release | Governance |
|---|---|---|---|---|---|---|
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | OSS manual | Per repo | 232+ manually ported skills across 9 hosts — human labor model | Low-medium | Active | Single maintainer |
| [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) | OSS curation | Per repo | 1,400+ skill catalogue | Low-medium | Active | Community |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | OSS runtime | Apache-2.0 | `npx skills` — install to multiple agents, but no compilation layer | ~2-3k | Active | Vercel Labs |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | OSS curation | Per repo | 1,000+ curated cross-compatible skills | Medium | Active | VoltAgent |
| No dedicated compiler exists | — | — | Confirmed 2026-04-21 | — | — | — |

**Verification**: No OSS attempt at description-translation/compilation exists. The wedge is open.

### Gap Analysis

- **Description semantic translation**: Claude Code favors imperative "This skill activates when..."; Cursor Rules favor capability declarations; Codex favors terse task names. No tool translates between these voices automatically.
- **Negative triggers and progressive disclosure**: Skills 2.0 adds negative-triggers and 3-level progressive disclosure; other hosts don't support these natively — a compiler must fallback gracefully.
- **Per-host metadata extension**: A compiler must preserve optional per-host hints (`claude_code.extra: "..."`) in a unified source format.
- **Round-trip fidelity**: Author should be able to edit the canonical source and regenerate all hosts; current manual porting breaks this.
- **CI-integrated publishing**: No `skill-compile && skill-publish --all-hosts` command exists.

### OS-C Feasibility Verification

Dev env: `git clone && pnpm install && pytest`; Node 20+ for CLI; Python for SKILL.md/YAML parsing; optional Anthropic SDK for LLM-assisted description rewrite. 5-7 steps total.

**Verdict: YES — PASS.** Pure parsing + template-emission + optional LLM-assist. No special infrastructure.

### Technical Difficulty Assessment

Core challenges:

1. **Host-semantics tracking (MEDIUM-HARD)**: Each host's triggering rules change over time (Skills 2.0 → 3.0 etc.). Compiler must encode host rules and update quickly. LLM-assisted generation of per-host variants from canonical description is tractable but needs evaluation harness (reuse C3 output).
2. **Intent preservation (MEDIUM)**: An LLM-rewritten description may subtly shift semantics. Compiler needs automated regression tests that verify triggering behavior across hosts matches canonical.
3. **Format diversity (EASY-MEDIUM)**: Each host consumes slightly different frontmatter keys and file layouts. Template pipeline (Mustache/Nunjucks) handles this.
4. **Publishing auth (MEDIUM)**: skills.sh, SkillsMP, per-host registries each need OAuth/API key flows.

**Required expertise**: TypeScript, Markdown/YAML parsing, Anthropic/OpenAI SDKs, CI/CD.

**Estimated MVP effort ranges** (internal estimate):
- Core compiler (4 host targets): 4 weeks / 7 weeks / 12 weeks
- LLM-assisted rewriter + eval harness: 3 weeks / 5 weeks / 9 weeks
- Publishing CLI + auth: 2 weeks / 4 weeks / 7 weeks
- **Total MVP**: ~9 weeks / 16 weeks / 28 weeks.

### Model Dependency Tag

**Open-capable with degradation.** Description translation uses any reasoning-capable model. Gemma 3n / Phi-4 local produces acceptable translations for simple skills; Claude/GPT required for complex intent-preserving rewrites. Load-bearing frontier capability: meta-reasoning about how another model will interpret description — bounded degradation.

### Architectural Proposal (sketch)

- **Canonical source format**: `skill.yaml` with `intent`, `capabilities`, `triggers.positive`, `triggers.negative`, `hosts: { claude_code: { ... }, cursor: { ... } }`.
- **Compiler pipeline**: parse → normalize → per-host template → optional LLM-assisted phrasing → validation against host rules → output `dist/claude-code/SKILL.md`, `dist/cursor/.cursorrules`, etc.
- **Validation layer**: integrate C3 harness to run `expect(skill).toTrigger(prompt)` against each compiled target before publishing.
- **Publish CLI**: `skill-compile build && skill-compile publish --target skills.sh,skillsmp,cursor-registry --dry-run`.
- **Plugin architecture**: each host is an npm package `@skill-compile/target-claude-code`; new hosts add without core changes.

### Confidence Level

**Medium-High.** Core engineering is template + LLM-assist + tests; no fundamental unknowns. Execution risk is host-semantics drift.

### Falsification Condition

Gap assessment is wrong if (a) Vercel's skills.sh adds a "publish to all hosts" compiler within 12 weeks, OR (b) hosts converge on SKILL.md 2.0 semantics removing per-host tuning need, OR (c) Anthropic ships an official multi-host exporter.

### Inversion Check

The gap could be smaller under three conditions. First, if hosts actually converge on description semantics (SKILL.md becomes universal), the compiler becomes a trivial copy operation. Second, the multi-host publishing population may be smaller than it appears — a handful of active repos (alirezarezvani, sickn33) maintain most of the multi-host catalog; the addressable user count could be under 1,000. Third, AI-generated skills (a meta-skill that writes SKILL.md per target) may obsolete the compiler by making single-target generation trivial.

### Second-Order Effects

If the gap assessment is correct, three patterns emerge. First, the canonical source format becomes a richer-than-SKILL.md spec that vendors eventually standardize on — a strong second-mover standards play. Second, cross-host trigger evaluation (which host accepts which description best) produces comparative data that is itself publishable ecosystem research, aligning with Willy's Learning Value motivation. Third, composition with C3 (Test Harness) creates a full CI pipeline: author writes canonical skill → C2 compiles to N hosts → C3 tests each → publisher pushes; a complete toolchain no single-host vendor can match because each would need multi-host awareness.
