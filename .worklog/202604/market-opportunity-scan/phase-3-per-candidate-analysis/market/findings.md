# Phase 3 Wave 1 — Market Analyst Cross-Candidate Findings

Evidence chain: all findings trace to entries in `references.md` and individual `c{id}-*.md` candidate files.

---

## F-P3.M.1. Claude Code Skill Ecosystem Meta-Tooling Has a Unified Pain Signal Source

**Finding**: All three Claude Code meta-tooling candidates (C1 Debugger, C3 Test Harness, C2 Cross-Agent Compiler) draw demand signal from the same community substrate — r/ClaudeCode (96k members, 4,200+ weekly contributors), r/ClaudeAI (747k members), and the 2026-Q1 cluster of diagnostic blog posts (Scott Spence, Ivan Seleznov, Pere Villega, dev.to Oluwawunmi, fsck.com, Build-to-Launch). This is both a strength (focused, active audience) and a concentration risk.

**Implication**: Portfolio risk if all three Tier 1/Tier 2 candidates ship — single audience serves all three products, so success correlates with platform health, not just product quality. If Anthropic shifts SKILL.md trajectory, all three are affected.

**Reference trace**: R-P3.M.1, R-P3.M.4, R-P3.M.5; candidate files c1, c3, c2.

---

## F-P3.M.2. Quantitative Pain Signal Intensity Ordering

**Finding**: Candidates ranked by explicit quantitative pain signal strength:

| Candidate | Quantitative Pain Signal | Signal Strength |
|-----------|-------------------------|-----------------|
| C1 Skill Debugger | 50% auto-activation rate (coin flip) | STRONG |
| C5 Agent Supply Chain | 96M/mo downloads affected in 40-min LiteLLM blast; 3-stage payload with 50+ secret categories | STRONG |
| C7 Paper Replication | <25% best-model score on PaperBench/ReplicationBench | STRONG |
| C3 Skill Test Harness | 85,000+ public Skills with no quality gate; MLflow shipped first test harness | STRONG |
| C35 Code Archaeology | $3T/day on COBOL; 11.5% of devs under 35; IBM -13% stock on Anthropic announcement | STRONG (enterprise) |
| C2 Cross-Agent Compiler | 232+ manually ported skills across 9 hosts; 1,400+ antigravity skills | MODERATE-STRONG |
| C24 Paper2Code | 16,680 CS papers/month + <25% automation gap | MODERATE-STRONG |
| C19 Archivist | Transkribus 235k users; 14-32% LLM accuracy gain over HTR | MODERATE |
| C20 Composer Copilot | DAW market $1-4.4B; 63% indie musicians use DAWs; 35% YoY AI music growth | MODERATE |
| C31 NPC Middleware | Inworld $500M valuation; 3-in-4 devs excited; Inworld enterprise pivot gap | MODERATE-STRONG |
| C11 Portable Agent Folder | 57k+ AGENTS.md files; 60k+ OSS projects adopted; 82k-star harness | MODERATE |

**Implication**: C11 has the weakest "acute pain today" signal despite strong latent narrative. C7 and C35 sit at opposite ends of audience type (academic vs. enterprise) while sharing the <25%-gap pattern.

**Reference trace**: All candidate files; consolidated from individual demand evidence sections.

---

## F-P3.M.3. Three Distinct Audience Types Across Short-List

**Finding**: The 11 candidates cluster into three audience types, each with different community-attention dynamics:

- **Type A — Claude Code/AI dev meta-tool audience** (C1, C3, C2, C11, C5 partial): shared r/ClaudeCode / r/ClaudeAI / HN substrate; high attention per star; compositional synergy.
- **Type B — Scientific/academic audience** (C7, C24): shared arxiv/Papers With Code / HuggingFace substrate; paper-publication attention channel; swyx AI-for-Science narrative.
- **Type C — Cross-domain/end-user audience** (C19 genealogy, C20 musicians, C35 enterprise, C31 game dev): distinct community substrates per candidate with low mutual overlap; higher "tweet video" visual potential.

**Implication**: Willy's motivation vector (learning + attention + digital asset) maps unevenly. Type A delivers fast attention via Claude Code ecosystem. Type B delivers highest learning value (frontier work). Type C delivers highest "surprise/cross-domain" attention but slower adoption.

**Reference trace**: R-P3.M.4, R-P3.M.5, R-P3.M.12, R-P3.M.13, R-P3.M.14, R-P3.M.15; all candidate files.

---

## F-P3.M.4. Several Candidates Have Emerging OSS or Commercial Incumbents

**Finding**: "No known attempt" claims from Phase 1 required re-verification. Result:

- **C1 Skill Debugger** — still no OSS attempt. Anthropic `/debug` exists but doesn't cover trigger diagnostics. CONFIRMED open.
- **C3 Test Harness** — MLflow shipped early 2026. Not fully "no attempt" but MLflow is enterprise MLOps-heavy, leaving consumer Jest-for-skills open. PARTIAL incumbent.
- **C7 Replication Agent** — academic frameworks (PaperBench, AgentLab, AI-Scientist-v2, HKUDS/DeepCode) exist but are research artifacts, not products. CONFIRMED open for indie OSS product.
- **C11 Portable Agent Folder** — codejunkie99/agentic-stack exists as reference implementation. affaan-m/everything-claude-code has 82k stars. PARTIAL incumbent (unclaimed category but attention-holder exists).
- **C2 Cross-Agent Compiler** — alirezarezvani (232+ manually ported) is the compiling substitute (manual). Tool gap confirmed.
- **C19 Archivist** — Transkribus 235k users dominates. Transcription Pearl CLI-only. Product packaging gap confirmed.
- **C24 Paper2Code** — going-doer, HKUDS, PrathamLearnsToCode all partial implementations. Desktop packaging gap.
- **C35 Code Archaeology** — Kodesage, IBM Watsonx Code Assistant, Microsoft Azure COBOL are commercial incumbents. OSS indie gap confirmed but enterprise adoption challenge.
- **C20 Composer Copilot** — MIDI Agent, OBSIDIAN Neural are closed commercial. OSS gap confirmed.
- **C5 Supply Chain Scanner** — Snyk, Socket, Dependabot are SCA incumbents but not agent-specific. OSS agent-specific defender gap confirmed.
- **C31 NPC Middleware** — Inworld commercial, LLMUnity Unity-only, Nobody Godot-only. Engine-agnostic OSS gap CONFIRMED.

**Implication**: No candidate's "no attempt" claim is fully falsified, but C3 (MLflow) and C11 (agentic-stack) carry partial-incumbent risk that downstream specialists should watch.

**Reference trace**: All candidate files, Phase 1 F1-F9.

---

## F-P3.M.5. Timing Factors Favor Short-Term Execution

**Finding**: Multiple candidates have concrete recent trigger events within the last 90 days making 2026-Q2/Q3 execution timely:

- C1/C3/C2 — Claude Code Skills 2.0 shipped 2026-04-01 (Pere Villega blog). Ecosystem behaviors shifted.
- C5 — LiteLLM supply chain attack March 24-26 2026. Category attention peak.
- C7/C24 — OpenAI/Anthropic AI-for-Science divisions launched in 4 months prior; swyx category naming.
- C35 — Anthropic Feb 23 2026 COBOL capability announcement (IBM -13%).
- C19 — Transkribus "Vision for 2026" published, revealing that incumbent has not yet gone full LLM-native.
- C31 — Inworld's enterprise pivot ending personal accounts creates indie-gap.
- C11 — AGENTS.md + SKILL.md standards consolidating across 27 platforms 2026-Q1.
- C20 — Ableton and FL Studio 2024-2025 shipped AI plugins legitimizing category.

**Implication**: Willy's T2 (12-24 month window) is well-aligned with these trigger events. Waiting 6+ months would risk missing the LiteLLM attention window (C5), the Skills 2.0 diagnostic cluster (C1/C3), and the Inworld indie-gap (C31).

**Reference trace**: R-P3.M.1, R-P3.M.10, R-P3.M.15, R-P3.M.13; candidate files.

---

## F-P3.M.6. Shared Adjacent-Threat Pattern: First-Party Vendor Absorption

**Finding**: The most frequently cited adjacent threat across candidates is "incumbent platform ships first-party version":

- C1, C3, C2, C11 — Anthropic could ship first-party debugger/test/compiler/portable-state (platform owner threat)
- C20 — Ableton / FL Studio could ship first-party AI copilot
- C31 — Unity's 2026 CEO announcement explicitly targets AI game tools
- C19 — Transkribus could add LLM-native models
- C5 — Snyk/Dependabot could add agent-specific coverage
- C35 — Anthropic already announced COBOL capability Feb 2026

**Implication**: "Platform absorption risk" is a universal pattern in Wave 1 demand analysis. Downstream specialists (Risk Analyst, Technical Architect) should explicitly assess defensive moats against this threat per candidate. Candidates with higher OSS-centric community attention (vs. enterprise-dependent) have more resilience.

**Reference trace**: All candidate "Adjacent Market Threats" sections.

---

## F-P3.M.7. Compositional Synergy Between Candidates (Meta-Observation)

**Finding**: Specific candidate pairs/triples form natural composable products:

- **Claude Code Quality Toolchain**: C1 (Debugger) + C3 (Test Harness) + optional C8 (Performance Profiler — cut) ≈ full skill-quality stack. Marketplace badges, trust signals, ecosystem infrastructure.
- **AI-for-Science Stack**: C24 (Paper2Code desktop) + C7 (Replication Agent) = two-tier stack (fast scaffold + deep replication). Shared backend infrastructure possible.
- **Portability Stack**: C2 (Cross-Agent Compiler) + C11 (Portable Agent Folder) = write-once-run-everywhere vision. Standards-adjacent.
- **Cross-domain standalones**: C19, C20, C35, C31, C5 don't naturally compose with each other or the above.

**Implication**: If Willy picks 2+ candidates to ship over 12-24 months, the portfolio trajectory differs dramatically based on composition vs. scattering. Planning Director should surface this in Gate C for explicit decision.

**Reference trace**: Cross-candidate file synthesis.

---

## F-P3.M.8. No Phase 1 Demand Signal Was Contradicted — All Strengthened

**Finding**: Per-candidate Wave 1 re-verification did not overturn any Phase 1 preliminary demand signal. All 11 candidates' demand signals were strengthened or confirmed:
- C1: 50% activation rate is newly quantified (Phase 1 was qualitative "users complain")
- C5: 96M/month + 40-min blast radius is newly quantified
- C7: five distinct benchmarks (ReplicationBench + PaperBench + ReplicatorBench + REPRO-Bench + SciReplicate-Bench) is expanded Phase 1 coverage
- C35: IBM -13% stock drop is a new market-moving data point
- C19: 235k Transkribus users + 250+ institutions is more specific than Phase 1
- C31: Inworld $500M + 3-in-4 dev survey added

**Implication**: Phase 1 scanning was well-calibrated. Gate B authorization (GO) is retrospectively validated by Wave 1. No candidate requires re-evaluation.

**Reference trace**: All candidate files; Phase 1 long-list.

---

## F-P3.M.9. Population Sizing Does Not Discriminate Candidates Cleanly

**Finding**: Order-of-magnitude user populations cluster in three bands:

- **100K+ potential users**: C7 (academic researchers), C19 (genealogy/archives), C24 (PhDs), C35 (enterprise devs globally)
- **Tens of thousands**: C1, C3, C2, C11, C5, C20, C31 (various dev/artisan communities)
- **Niche but motivated**: None in the short-list are truly niche (Wild Card C31 excluded this from selection).

**Implication**: User population is not a strong discriminator among the 11. The differentiator is demand-signal intensity (F2) and adjacent-threat exposure (F6), not population size.

**Reference trace**: All candidate "User Population Order-of-Magnitude" sections.
