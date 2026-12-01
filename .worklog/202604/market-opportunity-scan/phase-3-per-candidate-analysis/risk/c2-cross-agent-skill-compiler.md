# Candidate C2 — Cross-Agent Skill Compiler

## Non-Obvious Obstacles (paranoid scan)

1. **[Ecosystem, HIGH × HIGH = RED]** SKILL.md triggering semantics are a moving target set by vendor incentives to differentiate. Claude Code Skills 2.0 added negative-triggers and progressive-disclosure in 2026-04; Cursor and Codex did not adopt these. Skills 3.0 will add more Anthropic-specific features. Compiling across hosts requires the tool to track vendor-specific semantic changes in near-real-time — this is a sustained, high-friction engineering activity that no indie OSS project has historically sustained for >24 months across 4+ platforms.

2. **[Platform dependency, HIGH × MED = RED]** skills.sh (Vercel) owns the publishing pipeline for a significant fraction of the ecosystem. If Vercel adds a "publish-to-all-hosts" feature on skills.sh — a near-zero-engineering-cost move given they already have the publishing infrastructure — the compiler's primary use case is absorbed at the publishing layer. The 579,000+ installs of Vercel's find-skills indicates the scale of their distribution leverage.

3. **[User behavior, MED × HIGH = RED]** The 232+ manually-ported alirezarezvani repo is a single author's labor-of-love. Most skill authors are not maintaining multi-host versions of their skills — they pick one host and stay. The revealed-preference signal from alirezarezvani is evidence of one author's commitment, not of widespread multi-host authoring practice. If the true multi-host skill author population is 10x smaller than implied by the ecosystem size, the tool's commercial/attention ceiling is correspondingly lower.

4. **[Scaling, HIGH × MED = RED]** AI-generated skills (one Claude skill that generates SKILL.md for all four target hosts) could be the dominant porting workflow within 12 months. An indie OSS "port-my-skill" skill — built as a 2-day weekend project — could absorb 60-70% of the manual porting use case via prompt engineering. This commoditizes the "compilation" work by routing it through the tool that needs to be ported to.

5. **[Governance, MED × MED = YELLOW]** As SKILL.md standardizes across 27 platforms, the per-host differentiation may converge via spec-writing consensus. If a neutral body (Anthropic-initiated, GitHub-initiated) publishes a formal SKILL.md v2 spec with mandated triggering behavior, the compilation work collapses to style checking rather than semantic translation. This is the "rise-of-POSIX" dynamic — compilers become much easier when the target diverges less.

## Probability × Impact Matrix

| # | Obstacle | Probability | Impact | Priority |
|---|----------|-------------|--------|----------|
| 1 | Vendor-divergence semantic tracking | High | High | RED |
| 2 | skills.sh publishing-layer absorption | High | Med | RED |
| 3 | Single-author revealed preference overweighted | Med | High | RED |
| 4 | AI-generated skills commoditize porting | High | Med | RED |
| 5 | SKILL.md convergence removes compilation need | Med | Med | YELLOW |

## Adjacent Market / Tech Shift Threats

- **Skill-LSP (Language Server Protocol-style) would commoditize the surface**: A per-host LSP with standardized diagnostics would turn compilation into "style-check + lint" which is a much smaller product surface. Plausible 2026-Q4/2027-Q1 given how similar LSP emergence happened for code editors in 2016-2018.
- **MCP-first skill distribution changes the target**: If skills migrate from SKILL.md to MCP-served tools, compilation becomes "convert Python-MCP server" rather than "re-tune description prose" — a different technical problem with different competitive landscape.

## Open Governance Risks

C2 depends on SKILL.md standard evolution across 4+ hosts:

- **Anthropic-led SKILL.md spec**: Anthropic added Skills 2.0 features (negative triggers, progressive disclosure) unilaterally. If Anthropic continues to define SKILL.md spec evolution without neutral body input, the compiler is perpetually reactive to Anthropic's roadmap. Community OSS has no voice in spec direction.
- **Vendor consortium capture**: A hypothetical SKILL.md Working Group could form with Anthropic/OpenAI/Cursor/Google seats — commercial body governance tends to prioritize vendor feature differentiation over portability. The compiler's interest (convergence) may be opposite to the working group's interest (differentiation).
- **Community-steered retention**: Would require a neutral foundation (Linux Foundation AI WG, or equivalent) — not currently existing for SKILL.md.

## Confidence Level + Falsification Condition

**Confidence**: Medium-High — vendor-divergence economics are well-understood; skills.sh absorption risk is structurally obvious; AI-generation commoditization is plausible but not yet demonstrated.
**Falsification**: Obstacles overstated if (a) vendors converge on SKILL.md spec formalization with mandated triggering semantics within 12 months (possible but unlikely); OR (b) skills.sh deliberately stays host-neutral and does not build compilation (uncertain — depends on Vercel's product strategy).

## Inversion Check

The obstacles could be overestimated if the "Great Agent Platform Consolidation" narrative oversells vendor convergence — in practice, vendors continue diverging at the feature layer (Claude's negative triggers, Cursor's rules-first model, Codex's CLI-centric design) even while the file format stays the same. If divergence remains structural but format stays stable, the compiler becomes more valuable over time, not less. Additionally, the Vercel skills.sh absorption assumes Vercel has strategic interest in cross-host publishing — if Vercel's business model prefers host-specific lock-in (their own Vercel platform), they may not build the absorbing feature, leaving the compiler window open longer than feared.

## Second-Order Effects

If obstacles are correctly identified, the downstream investigation priorities become: (1) Technical Architect must evaluate whether the compiler is engineered as a semantic-translation engine or as a simpler style-adapter — these have 10x different engineering complexity and correspondingly different sustainability profiles. (2) Product Strategist should explicitly consider pairing C2 with C11 (portable agent folder) as a combined "write-once-run-everywhere" product, because a pure compiler may be too narrow to sustain attention versus a full portability stack. (3) Market monitoring must track Vercel skills.sh feature roadmap weekly, because Vercel's decision to build or not build cross-host publishing determines ~60% of C2's competitive viability.
