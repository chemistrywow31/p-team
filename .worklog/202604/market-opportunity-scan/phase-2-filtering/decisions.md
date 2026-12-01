# Phase 2 Filtering — Decisions

## D1. Scoring Weighting Scheme

**Decision**: Composite score = 0.30·Novelty + 0.25·Community Attention + 0.20·Learning
Value + 0.15·Maintainability + 0.10·Implementation Accessibility

**Rationale**: Weights derived from user motivation vector (Phase 0 D5). Novelty takes
highest weight because user explicitly named "開腦洞 / 驚喜感" as primary criterion.
Community Attention second-highest because "累積帳號聲量" is explicit motivation. Learning
Value and Maintainability together (35%) represent "實作經驗 + 數位資產". Implementation
Accessibility kept at 10% to avoid over-rewarding trivial candidates.

**Alternatives rejected**:
- Equal weights across 5 dimensions (20% each) — ignores user motivation hierarchy.
- Novelty-only ranking — ignores maintainability and attention potential.

**Evidence**: Phase 0 D5 scoring dimensions + user motivation statement.

## D2. Tier Assignment Thresholds and Full Scoring Table

**Decision**:
- **Tier 1** (Top 3): composite >= 4.0 AND Novelty >= 4.0
- **Tier 2** (7 candidates): composite >= 3.4 AND Novelty >= 3.0 (with strategic override — see D3)
- **Wild Card** (1 candidate): Novelty >= 4.5, selected from pool of 4 eligible candidates
- **Cut**: all others

### Full 42-candidate Composite Score Table

| # | Candidate | Nov | Att | Learn | Maint | Acc | Composite | Tier |
|---|---|---|---|---|---|---|---|---|
| C1 | Claude Skill Debugger | 4.2 | 4.5 | 4.2 | 4.0 | 4.5 | 4.27 | T1 |
| C2 | Cross-Agent Skill Compiler | 4.0 | 4.3 | 4.3 | 3.8 | 4.2 | 4.12 | T2 |
| C3 | Skill Test Harness | 4.3 | 4.2 | 4.4 | 4.2 | 4.3 | 4.29 | T1 |
| C4 | Parallel Git-Worktree Orchestrator | 3.8 | 4.3 | 4.5 | 3.2 | 3.5 | 3.87 | Cut |
| C5 | Agent Supply Chain Scanner | 4.1 | 4.0 | 4.0 | 3.5 | 3.3 | 3.85 | T2 |
| C6 | Ambient Literature Rabbit-Hole | 3.9 | 3.8 | 4.0 | 3.3 | 3.8 | 3.80 | Cut |
| C7 | Scientific Paper Replication Agent | 4.4 | 4.2 | 4.8 | 2.8 | 2.5 | 3.86 | T1 (override) |
| C8 | Skill Performance Profiler | 3.6 | 3.8 | 3.5 | 3.8 | 4.2 | 3.72 | Cut |
| C9 | Multi-Agent Code Review Choreo | 3.5 | 3.5 | 3.8 | 3.5 | 3.5 | 3.54 | Cut (N-4) |
| C10 | Voice-First Pairing Partner | 3.7 | 4.2 | 4.0 | 3.2 | 3.4 | 3.74 | Cut |
| C11 | Portable Agent Folder Standard | 3.9 | 4.4 | 3.8 | 4.2 | 4.0 | 4.03 | T2 |
| C12 | OTel Agent Skill Trace Viewer | 3.4 | 3.3 | 3.8 | 3.5 | 3.2 | 3.45 | Cut (N-4) |
| C13 | CommitLens | 3.6 | 4.0 | 3.6 | 3.8 | 4.0 | 3.76 | Cut |
| C14 | SkillRegistry CI | 3.3 | 2.8 | 3.8 | 4.0 | 3.0 | 3.31 | Cut |
| C15 | Agentic Flaky-Test Eliminator | 3.8 | 4.0 | 4.2 | 3.5 | 3.3 | 3.80 | Cut |
| C16 | Local-First Personal MCP | 3.5 | 4.2 | 3.8 | 3.8 | 4.2 | 3.85 | Cut |
| C17 | Skill Marketplace Analytics | 3.4 | 3.5 | 3.5 | 3.5 | 3.5 | 3.47 | Cut |
| C18 | Time-Travel Debugger for Agents | 4.0 | 4.2 | 4.5 | 3.3 | 3.0 | 3.89 | Cut |
| C19 | Archivist (handwriting archive) | 4.3 | 4.0 | 4.2 | 3.5 | 3.5 | 3.97 | T2 |
| C20 | Composer Copilot (DAW plugin) | 4.2 | 4.5 | 4.3 | 3.0 | 2.5 | 3.87 | T2 |
| C21 | Field Biologist (offline mobile) | 3.8 | 4.0 | 3.8 | 3.2 | 2.8 | 3.64 | Cut |
| C22 | Lab Notebook Agent | 3.7 | 3.8 | 4.0 | 3.5 | 4.0 | 3.77 | Cut |
| C23 | Socratic Reading Coach | 3.5 | 3.7 | 3.5 | 3.5 | 4.2 | 3.61 | Cut |
| C24 | Paper2Code Desktop | 4.0 | 4.3 | 4.5 | 3.3 | 3.5 | 3.97 | T2 |
| C25 | Local Email Triage | 3.2 | 3.5 | 3.2 | 3.2 | 3.8 | 3.30 | Cut (N-4) |
| C26 | LiveReadings (accessibility) | 4.0 | 4.0 | 4.0 | 3.2 | 3.0 | 3.70 | Cut |
| C27 | DevDiary | 3.6 | 3.8 | 3.3 | 3.8 | 4.2 | 3.67 | Cut |
| C28 | HomeLLM (HA bundle) | 3.4 | 4.0 | 3.5 | 3.8 | 4.0 | 3.66 | Cut |
| C29 | StoryForge | 3.5 | 3.8 | 3.8 | 3.3 | 3.5 | 3.56 | Cut |
| C30 | WearableOS | 3.8 | 4.0 | 3.8 | 3.3 | 3.2 | 3.67 | Cut |
| C31 | NPC Middleware (Wild) | 4.5 | 4.8 | 4.8 | 2.8 | 2.5 | 4.03 | Wild Card |
| C32 | Kitchen Brain (Wild) | 4.6 | 4.5 | 3.5 | 3.3 | 3.5 | 3.96 | Cut |
| C33 | HistoryLens (museum) | 4.1 | 3.8 | 3.8 | 3.0 | 2.8 | 3.58 | Cut |
| C34 | AgriAgent | 3.7 | 3.5 | 3.8 | 3.0 | 2.8 | 3.40 | Cut |
| C35 | Code Archaeology (Legacy) | 4.0 | 4.3 | 4.8 | 3.2 | 3.0 | 3.92 | T2 |
| C36 | Music Theory Tutor | 3.9 | 4.0 | 4.2 | 3.3 | 3.3 | 3.79 | Cut |
| C37 | Simulated World Engine (Wild) | 4.7 | 4.5 | 4.8 | 2.8 | 2.5 | 4.06 | Cut |
| C38 | Archaeology Field Kit | 4.1 | 3.5 | 3.8 | 2.8 | 2.3 | 3.40 | Cut |
| C39 | Legal Clinic Desktop | 3.7 | 3.3 | 3.8 | 3.3 | 3.0 | 3.43 | Cut |
| C40 | Melody Line (speech therapy) (Wild) | 4.6 | 3.8 | 4.3 | 3.0 | 2.3 | 3.72 | Cut |
| C41 | NarrativeGIS | 4.0 | 3.8 | 4.0 | 3.0 | 3.2 | 3.62 | Cut |
| C42 | LabsBot (wet-lab protocol) | 4.2 | 3.5 | 4.0 | 2.8 | 2.5 | 3.52 | Cut |

**Evidence**: Phase 0 D2 (candidate count 11), D8 (Wild Card definition).

## D3. Strategic Override: C7 Placed in Tier 1 over C2 / C11

**Decision**: Tier 1 = C3, C1, C7. Pure composite order would have been C3, C1, C2.

**Rationale**:
1. Portfolio diversity — three consecutive skill-ecosystem tools in Tier 1 creates mono-theme
2. C7 carries highest Novelty (4.4) and Learning Value (4.8) in entire candidate pool
3. C7 represents AI-for-Science category which swyx named as 2026 watch-category
4. C2 demoted to Tier 2 remains fully available if user prefers composite-ordering

**Alternatives rejected**:
- Pure composite order (C3, C1, C2) — would result in mono-theme Tier 1
- Place two cross-domain (C19, C20) in Tier 1 — would over-weight end-user apps and
  under-serve the developer tools signal user explicitly volunteered

**Evidence**: findings.md F3, Phase 1 findings F4 (AI-for-Science named category).

**Gate B notification**: User must be informed of this override at Gate B. User may
reject and request pure composite ordering.

## D4. Wild Card Selection: C31 NPC Middleware

**Decision**: Wild Card = C31 NPC Middleware (cross-engine LLM NPC runtime).

**Rationale**:
1. Only Wild Card candidate simultaneously satisfying all three digital-asset motivation components
2. Highest Community Attention (4.8) and Learning Value (4.8) among 4 candidates
3. Passes OS-C (Accessibility 2.5 is borderline but workable with Gemma 3n / Phi-4 local models)
4. LLM × game dev × engine-agnostic is true N-1 cross-domain

**Alternatives rejected**:
- **C37 Simulated World Engine** — highest Novelty (4.7) but fails OS-C (Accessibility 2.5)
  and narrow academic audience
- **C32 Kitchen Brain** — Novelty 4.6 but "LLM × cooking" eroded by marketplace recipe skills
- **C40 Melody Line** — Novelty 4.6 and strong social-impact but fails OS-C hardest
  (Accessibility 2.3, requires clinical collaboration)

**Evidence**: findings.md F4, Phase 0 D8 Wild Card definition, Phase 1 long-list C31/C32/C37/C40.

## D5. Cut Rationale for Borderline Candidates

**Decision**: The following borderline candidates cut with documented rationale:
- **C18 Time-Travel Debugger for Agents** (composite 3.89, Novelty 4.0) — Cut because it
  occupies same "agent debugging meta-tool" space as C1; single author shipping two similar
  tools splits attention; Sentrial commercial in same wedge
- **C15 Flaky-Test Eliminator** (composite 3.80, Novelty 3.8) — Cut because Maintainability
  risk (CI/CD ecosystem churn) + commercial competition already entering (ashr YC W26)
- **C10 Voice-First Pairing Partner** (composite 3.74) — Cut because Wispr Flow commercial
  exists; OS-C border risk with Whisper real-time requirements
- **C6 Ambient Literature Rabbit-Hole** (composite 3.80) — Cut because displaced by stronger
  AI-for-Science candidates (C7, C24); Zotero ecosystem incumbency risk
- **C20 Composer Copilot vs C36 Music Theory Tutor** — C20 retained, C36 cut because C20
  has commercial validation (MIDI Agent, OBSIDIAN closed-source) demonstrating demand;
  C36 music-theory-tutor has no validated market signal

**Evidence**: full scoring table + Phase 1 existing-implementation notes.

## D6. All N-4 Borderline Candidates Cut (C9, C12, C25)

**Decision**: C9 Multi-Agent Code Review, C12 OTel Agent Skill Trace Viewer, C25 Local
Email Triage — all cut.

**Rationale**: Each carries Phase 1 explicit borderline N-4 flag. Retaining any would
violate Phase 0 N-4 hard exclusion policy.

**Evidence**: Phase 1 long-list Inversion Check point 4; Phase 0 D2 Novelty Screen.

## D7. Cross-Domain Quota Balance

**Decision**: Cross-domain (bucket c) representation in short-list: C19 Archivist, C20
Composer, C35 Legacy Code Archaeology, C31 NPC Middleware Wild Card. Total 4/11 = 36%,
roughly matching long-list bucket distribution (24%).

**Rationale**: Cross-domain over-represented in short-list relative to long-list because
these candidates have inherent Novelty advantage (4.0-4.7 range) — but balanced by OS-C
filter (C33 HistoryLens, C38 Archaeology Field Kit, C34 AgriAgent, C36 Music Theory,
C39 Legal, C41 NarrativeGIS, C42 LabsBot all cut for OS-C or composite reasons).

**Evidence**: F6 compositional synergy analysis, scoring table Implementation Accessibility
scores.

## D8. Phase 3 Handoff Specification

**Decision**: Phase 3 per-candidate lightweight analysis will be done by:
- **Market Analyst** for demand evidence + "why not dominated yet" analysis
- **Technical Architect** for existing implementation deep inventory + gap analysis + OS-C
  feasibility verification
- **Risk Analyst** for paranoid scan (non-obvious obstacles)
- **UX Strategist** (selective, only for bucket b+c end-user candidates)

Tier 1 candidates receive PR/FAQ draft (Phase 0 strategic-thinking-patterns rule applied
only to Tier 1). Tier 2 and Wild Card do not receive PR/FAQ (budget compression).

**Evidence**: Phase 0 D1 custom pipeline + strategic-thinking-patterns Working Backwards rule.

## D9. Gate B Presentation

**Decision**: Present short-list with:
- Tier 1 / Tier 2 / Wild Card grouping
- Composite scores transparent
- Explicit flag of C7 strategic override (user can reject)
- Explicit flag of Wild Card selection rationale (user can swap to C32/C37/C40)
- Novelty / Attention / Learning composite summary per candidate

**Evidence**: M2 mode requires user confirmation at this gate; transparent presentation
enables meaningful decision.

---

## D10. Gate B Decision: GO (User Authorized Full Short-List)

**Decision**: Proceed from Phase 2 filtering to Phase 3 per-candidate lightweight analysis.

**User verdict**: GO
**User statement**: "都ok"
**Timestamp**: 2026-04-21

**Scope of authorization**:
- Tier 1 composition accepted as presented: C3 Skill Test Harness, C1 Skill Debugger, C7 Scientific Paper Replication Agent
- C7 strategic override (displaced C2 from Tier 1) — accepted
- Tier 2 composition accepted: C11 Portable Agent Folder, C2 Cross-Agent Skill Compiler, C19 Archivist, C24 Paper2Code, C35 Code Archaeology, C20 Composer Copilot, C5 Agent Supply Chain Scanner
- Wild Card accepted: C31 NPC Middleware
- No tier swaps requested
- No candidates added or removed

**Gate documentation per stage-gate-discipline.md**:
- Verdict: **GO**
- Rationale: User explicit authorization; all presented trade-offs accepted without modification

**Downstream effect**:
- Phase 3 per-candidate analysis authorized to proceed
- No mid-phase checkpoints per M2 mode
- Next user checkpoint = Gate C (post-report-synthesis)
- PR/FAQ drafts required for Tier 1 only (C1, C3, C7) per Phase 2 D8
- UX Strategist invoked selectively for C19, C20, C31 per Phase 2 D8

## D11. Phase 3 Execution Strategy: Wave-Wise

**Decision**: Execute Phase 3 in three waves (not pure parallel, not tier-wise):
- **Wave 1**: Market Analyst alone — 11 candidates, provides demand foundation for downstream
- **Wave 2**: Technical Architect + Risk Analyst + UX Strategist (parallel fan-out, reading Wave 1 worklog)
- **Wave 3**: Product Strategist — PR/FAQ drafts for Tier 1 only (C1, C3, C7), reading Wave 1+2

**Rationale**: Market demand context is load-bearing input for Tech gap prioritization, Risk obstacle calibration, UX persona grounding. Parallel-from-start (Strategy A) forces each specialist to improvise demand assumptions, causing cross-agent contradictions that violate narrative coherence rule. Tier-wise (Strategy B) triples dispatch overhead without methodological benefit.

**Cost**: Total Phase 3 time ~2x pure parallel. Output quality difference absorbs the cost.

**Alternatives rejected**:
- Strategy A (all parallel): risk of cross-agent contradiction requiring rework
- Strategy B (tier-wise): 12 dispatches vs 4, coordinator overhead 3x

**Evidence**: context-management.md task-isolation principles; coordinator-cognitive-patterns.md narrative coherence enforcement.
