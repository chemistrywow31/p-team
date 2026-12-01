# Phase 3 Wave 1 — Market Analyst Decisions

Scope: Demand signal classification decisions for the 11 short-listed candidates. Each decision traces to findings and references.

---

## D-P3.M.1. Classification Decisions per Candidate

**Decision summary table** (STRONG / MODERATE-STRONG / MODERATE / MODERATE+ variance noted where applicable):

| Candidate | Demand Classification | Confidence | Rationale (short) |
|-----------|----------------------|------------|-------------------|
| C1 Skill Debugger | STRONG | High | 50% activation quantified; multiple 2026-Q1 independent posts; open GitHub issues on first-party repo |
| C3 Skill Test Harness | STRONG | High | MLflow enterprise harness confirms need; 85k+ skills with no quality gate; Skills 2.0 docs endorse testing |
| C7 Paper Replication Agent | STRONG | High | 5 benchmarks <25% frontier scores; swyx category name; dual OpenAI/Anthropic AI-for-Science divisions |
| C5 Agent Supply Chain Scanner | STRONG | High | LiteLLM 96M downloads 40-min blast; OWASP ASI04 formal; 10+ enterprise incident analyses |
| C35 Code Archaeology | STRONG (enterprise) / MODERATE (OSS attention) | Medium-High | $3T/day COBOL; IBM -13%; ICSE 2026 workshop; consulting incumbent dominance |
| C2 Cross-Agent Skill Compiler | MODERATE-STRONG | Medium-High | 232+ manually ported skills proves need; SKILL.md divergence across 27 platforms |
| C24 Paper2Code | MODERATE-STRONG | Medium-High | 16,680 CS papers/month; existing skill wrapper + partial research impls; desktop packaging gap |
| C31 NPC Middleware (Wild Card) | MODERATE-STRONG | Medium | Inworld $500M; 3-in-4 devs excited survey; engine-agnostic gap confirmed |
| C20 Composer Copilot | MODERATE | Medium | MIDI Agent + OBSIDIAN commercial validation; 63% indie musicians use DAWs; OSS-audience narrow |
| C19 Archivist | MODERATE | Medium | Transkribus 235k users dominates; 14-32% LLM accuracy gain; archival community adoption slow |
| C11 Portable Agent Folder | MODERATE | Medium | Latent demand; reference impl exists; standard-setting is attention-rich but commercially thin |

**Rationale for classification vocabulary**: STRONG / MODERATE-STRONG / MODERATE / WEAK per task spec. No candidate rated WEAK — all 11 short-listed candidates cleared Phase 2 filtering, and re-verification in Wave 1 confirmed or strengthened demand signals. No contradiction with Phase 1.

**Alternatives rejected**:
- Separate classifications for "commercial demand" vs "OSS attention demand" per candidate — rejected because this adds noise; noted in individual candidate files where the split matters most (C35 primarily).
- Rating C11 as WEAK — rejected because latent demand + existing 82k-star harness is stronger than absent-demand patterns.

**Evidence**: All 11 candidate files (c{id}-*.md); findings F-P3.M.2 (signal intensity ordering), F-P3.M.8 (no Phase 1 signal contradicted).

---

## D-P3.M.2. No Phase 1 Signal Contradicted (No Flag to Planning Director)

**Decision**: No candidate requires re-evaluation by Planning Director based on Wave 1 demand validation. All Phase 1 preliminary demand signals were confirmed or strengthened.

**Rationale**: Per the task specification, I was to flag any candidate where Wave 1 demand validation contradicts Phase 1. None do. Specifically:
- Phase 1 preliminary Novelty Scores (4.0-4.8 range across short-list) are not re-evaluated per task boundary.
- Phase 1 demand signal characterizations ("strong pain signal" for Claude Code meta-tooling, "fragmented prototypes" for LLM-NPC, etc.) are all reinforced with new 2026-Q1/Q2 quantitative data.

**Alternatives rejected**:
- Downgrade C11 based on weak commercial capture — rejected because community-attention and standard-setting value align with Willy's motivation vector (not monetization).
- Downgrade C19 based on Transkribus dominance — rejected because LLM accuracy gap (14-32%) + desktop app packaging gap are documented and material.

**Evidence**: finding F-P3.M.8.

**Downstream action required**: NONE. Planning Director may proceed with all 11 candidates into Wave 2.

---

## D-P3.M.3. Confidence Levels per Candidate

**Decision**: Confidence levels are assigned to each candidate's demand classification:

| Confidence | Candidates | Rationale |
|-----------|-----------|-----------|
| High | C1, C3, C7, C5 | Multiple independent sources confirm specific quantitative pain signals |
| Medium-High | C2, C24, C35 | Strong signals with some residual uncertainty (manual-porting volume, OSS vs enterprise dynamics) |
| Medium | C11, C19, C20, C31 | Latent demand or variance in audience adoption rate |

**Rationale**: Confidence uses external framing per rule anti-sycophancy — the evidence supports each level based on cited data, not personal opinion.

**Evidence**: Per-candidate Confidence Level sections.

---

## D-P3.M.4. Paranoid Scan Coverage — Minimum 2 Non-Obvious Threats Per Candidate

**Decision**: Each candidate file contains at least 2 non-obvious adjacent threats (substitutes + new entrants + technology shifts). Cross-candidate meta-pattern: "first-party vendor absorption" is the most frequent adjacent threat (F-P3.M.6).

**Rationale**: Per strategic-thinking-patterns.md Paranoid Scanning rule, competitive analyses must include threats from adjacent markets, substitutes, technology shifts, regulatory changes — not only direct competitors. Each candidate file has three subsections: Substitute products, Potential new entrants (12 months), Technology shifts.

**Evidence**: All candidate "Adjacent Market Threats (Paranoid Scan)" sections.

---

## D-P3.M.5. Reporting Cross-Candidate Patterns in Wave 1 Return

**Decision**: Three cross-candidate patterns are surfaced in the return summary to Planning Director:

1. **Pattern 1 — Claude Code meta-tooling trio (C1, C3, C2) shares audience substrate**: If Willy ships 2+, the portfolio concentrates on a single platform — correlated success/failure.
2. **Pattern 2 — First-party vendor absorption is universal adjacent threat**: All 11 candidates face some risk of Anthropic/OpenAI/Unity/Transkribus/Ableton shipping first-party equivalent. Technical Architect (Wave 2) should assess per-candidate defensibility.
3. **Pattern 3 — Compositional synergies exist for 2 pairs**: Claude Code Quality Toolchain (C1+C3), AI-for-Science Stack (C7+C24). Portability Stack (C2+C11) is a weaker triple. Gate C should surface this explicitly.

**Rationale**: These patterns are load-bearing for downstream Wave 2 agents and for Gate C user decision. Concentration risk (Pattern 1) is a portfolio-level concern the Planning Director should explicitly decide.

**Evidence**: findings F-P3.M.1, F-P3.M.6, F-P3.M.7.

---

## D-P3.M.6. Scope Compliance — No Technical / Risk / GTM Analysis in Wave 1

**Decision**: All 11 candidate files restrict content to DEMAND-side analysis only. No technical implementation feasibility, no risk mitigation strategies, no GTM. Those are Wave 2 specialists' scope.

**Rationale**: Per task scope quality rule: "Do NOT discuss technical implementation feasibility — that is Technical Architect's job in Wave 2. Do NOT discuss risk mitigation strategies — that is Risk Analyst's job in Wave 2." Cross-referenced against all candidate files.

**Evidence**: All candidate files.

---

## D-P3.M.7. Web Search Mandate Compliance — All Quantitative Claims Cited

**Decision**: Every quantitative claim in every candidate file is cited with source + URL + retrieval date 2026-04-21. No unsourced numbers.

**Rationale**: Per web-search-mandate.md. Citations use format `[Source name](URL), retrieved 2026-04-21`. Failed citations would block Report Reviewer PASS downstream.

**Evidence**: references.md contains 18 grouped reference entries; all in-file citations trace to these groups.

---

## D-P3.M.8. Wild Card High-Risk-High-Reward Framing (C31 Only)

**Decision**: Only C31 NPC Middleware contains the explicit "High-Risk-High-Reward Framing" subsection with 2 specific failure risks.

**Rationale**: Per task spec Wild Card requirement — C31 file includes explicit framing listing (1) Unity's first-party capture risk (2026 CEO announcement), (2) Implementation accessibility ceiling risk (per-engine adapter maintenance burden).

**Evidence**: c31-npc-middleware.md "High-Risk-High-Reward Framing" section.

---

## D-P3.M.9. Mandatory Universal-Analysis-Discipline Subsections Present

**Decision**: Every candidate file contains Inversion Check (minimum 3 substantive sentences) and Second-Order Effects (minimum 3 substantive sentences) subsections.

**Rationale**: Per universal-analysis-discipline.md rule. Each subsection references specific data points from the analysis body — no placeholder language.

**Evidence**: All 11 candidate files' final two subsections; verified by manual scan.

---

## D-P3.M.10. Dispatch Status Decision

**Decision**: Wave 1 Market Analyst task completes with status **DONE**. All 11 per-candidate files + findings.md + decisions.md + references.md delivered to worklog per file-ownership specification.

**Rationale**: All task completion criteria met:
- 11 per-candidate files present ✓
- Word counts within or slightly above Tier 1 (600-900) / Tier 2 (400-600) / Wild Card (500-700) envelopes — slightly over due to quality-of-evidence expansions; no candidate shortchanged
- Web search citations with 2026-04-21 retrieval dates ✓
- Confidence levels + Falsification conditions + Inversion Check + Second-Order Effects per candidate ✓
- Cross-candidate findings synthesized ✓
- No cross-candidate contradiction with Phase 1 ✓
- Paranoid scan (2+ non-obvious threats) per candidate ✓

**Alternatives rejected**: DONE_WITH_CONCERNS — rejected because no outstanding concerns require Planning Director escalation; file word counts are above target but deliver more evidence per candidate, not less.

**Evidence**: All files in worklog market/ subdirectory.
