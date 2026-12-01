# Phase 1 Landscape Scanning — Decisions

All decisions made during the landscape scanning pass. Evidence traces to findings.md.

## D1. Long-List Target Count: 42 (Within 40-50 Range)

**Decision**: Produce exactly 42 candidates in long-list.
**Rationale**: Supply is sufficient (F9). 42 provides Phase 2 genuine selection margin while staying within target 40-50. Below 40 risks forced pruning in Phase 2 short-list; above 50 increases Phase 2 cognitive load without signal gain.
**Alternatives rejected**:
- 30 (minimum) — leaves too little room for diversity across buckets.
- 50 (maximum) — incremental candidates would be duplicative (multiple variations of same category).
**Evidence**: F9.

## D2. Bucket Distribution: ~a18 / b14 / c10

**Decision**: Target approximate distribution across 3 buckets:
- Bucket (a) Developer tools + Claude Code ecosystem: ~18 candidates (18/42 = 43%)
- Bucket (b) End-user AI application software: ~14 candidates (14/42 = 33%)
- Bucket (c) Cross-domain LLM applications: ~10 candidates (10/42 = 24%)
**Rationale**:
- Bucket (a) is weighted heaviest because Claude Code ecosystem is an explicit strong user signal (Phase 0 F3) and has the most tractable supply of high-novelty candidates at the meta-tooling edge (F1, F3).
- Bucket (b) covers the broadest definition and deserves significant share.
- Bucket (c) has highest per-candidate novelty but lowest absolute candidate supply (F2), so quality over quantity.
**Alternatives rejected**:
- Equal distribution (14/14/14) — ignores user's explicit Claude Code interest signal.
- Heavy bucket (c) bias (~20 cross-domain) — supply of genuinely mature cross-domain candidates is thinner; would force inclusion of weak candidates.
**Evidence**: Phase 0 F3, F1-F3 of this phase.

## D3. Include Wild Card Candidate(s) in Long-List

**Decision**: Mark at least 3 candidates as Wild Card-eligible (Novelty Score estimate >= 4.5 with explicit high-risk-high-reward flag).
**Rationale**: Phase 2 filtering should pick 1 Wild Card from a pool of >= 3 candidates. Having only 1 Wild Card-eligible candidate forces the final selection, defeating the evaluation purpose.
**Alternatives rejected**: Mark only 1 (no Phase 2 choice) — removes selection agency.
**Evidence**: Phase 0 D8.

## D4. N-4 Hard Exclusion Policy (Applied Strictly)

**Decision**: Exclude the following categories even if they show demand signal:
- Generic RAG chatbot builders
- Prompt management / prompt version control
- LLM gateway proxies
- Generic agent frameworks (LangChain-style orchestration libraries)
- Generic LLM observability / eval (unless highly differentiated angle)
- Generic "GPT wrapper" apps
**Rationale**: Phase 0 parameters explicitly hard-exclude these. Violation would compromise list integrity.
**Exception clause**: A candidate in these categories can be admitted ONLY if it documents a specific N-1/N-2/N-3 angle that differs from mainstream offerings.
**Evidence**: Phase 0 scanning parameters (N-4 hard exclude), F3 of this phase.

## D5. Decision — Include Agent Supply Chain Defense Category

**Decision**: Include candidates in the "agent supply chain / dependency defense" category despite apparent N-4 overlap with "generic LLM observability."
**Rationale**: LiteLLM March 2026 incident created genuine emergent demand (F3, F7). This is N-2 (new capability unlock — applying dependency-scanning logic to agent execution paths is not solved) rather than generic observability.
**Alternatives rejected**: Exclude entire category as N-4 — would miss time-window demand signal from concrete breach.
**Evidence**: F3, F7 of this phase + Trend Micro / InfoQ / HeroDevs posts in references.md.

## D6. Decision — Include Multiple Claude Code Meta-Tooling Candidates (Not Consolidate)

**Decision**: Include skill debugger, skill cross-host compiler, skill testing harness, skill marketplace analytics, skill semver/versioning, and skill governance as separate candidates (not one consolidated "Claude skill toolbox").
**Rationale**: Each addresses a distinct JTBD. Phase 2 can decide whether to merge; Phase 1 should preserve signal granularity.
**Alternatives rejected**: Consolidate to single "Claude Code meta-toolbox" — loses Phase 2 ability to pick sharpest angle.
**Evidence**: F1 of this phase.

## D7. Exclude Categories — Explicit Rejections with Rationale

The following candidate concepts were considered but excluded:

1. **"Better LangChain replacement"** — Direct N-4 violation (generic agent framework). No novelty angle salvageable.
2. **"Chat with your docs"** — N-4 RAG chatbot. Space saturated (AnythingLLM, PrivateGPT, LocalGPT, DocsGPT dominate).
3. **"LLM prompt A/B testing"** — N-4 eval platform. Braintrust, PromptLayer, Langfuse dominate. No local-first + cross-domain angle novel enough.
4. **"LLM cost dashboard"** — N-4 observability, commodity. Helicone, Langfuse dominate.
5. **"Generic AI sales agent"** — YC W26 has 10+ entries; saturated. No cross-domain angle that isn't arbitrary.
6. **"AI meeting notes summarizer"** — Otter, Fireflies, Granola dominate. N-4 wrapper territory.
7. **"AI calendar scheduler"** — Reclaim, Motion, Cron (Notion) dominate. No novelty.
8. **"AI resume reviewer"** — N-4 wrapper, saturated.
9. **"AI slide-deck generator"** — Gamma, Tome dominate. N-4 wrapper.
10. **"GitHub Copilot clone with local model"** — Tabby, Continue.dev dominate. Not novel enough.

**Evidence**: F6 category density + N-4 hard exclude.

## D8. Web Search Citation Standard Applied

**Decision**: Each candidate in long-list carries 2-3 citations with retrieval date 2026-04-21. No unsourced claims.
**Rationale**: web-search-mandate rule + Phase 0 D9.
**Evidence**: web-search-mandate.md.

## D9. Confidence Calibration at Long-List Stage

**Decision**: Mark candidates with confidence indicator:
- **Strong signal** (High confidence, explicitly flagged) — multiple independent sources, visible velocity.
- **Moderate signal** (Medium, default) — 2-3 sources, plausible but unverified traction.
- **Speculative** (Low) — 1-2 sources, high novelty, unproven demand.

Low-confidence candidates are admissible at long-list stage per Phase 0 confidence calibration. Phase 3 will demote or promote.
**Evidence**: Team CLAUDE.md confidence calibration rules.

## D10. Preliminary Novelty Scoring — 1 Sentence Justification Required

**Decision**: Every candidate carries a preliminary Novelty Score (1-5) with one-sentence justification. This is NOT the final score — Phase 3 will do deeper scoring — but provides Phase 2 initial triage.
**Rationale**: Without preliminary novelty score, Phase 2 has nothing to rank on for Wild Card candidate identification (Novelty >= 4.5).
**Alternatives rejected**: No preliminary score (defer to Phase 3) — forces Phase 2 to redo work.
**Evidence**: Phase 0 D8 (Wild Card definition).

---

## D11. Gate A Decision: GO (User Authorized)

**Decision**: Proceed from Phase 1 to Phase 2 filtering.

**User verdict**: GO
**User statement**: "看了一些 覺得大部分不錯 你繼續吧"
**Timestamp**: 2026-04-21

**Scope of authorization**:
- No bucket reweighting requested
- No novelty bar adjustment requested
- Full 42-candidate long-list preserved
- All 4 Wild Card-eligible candidates (C31, C32, C37, C40) preserved in selection pool
- No candidates explicitly removed or added

**Gate documentation per stage-gate-discipline.md**:
- Intermediate gate threshold (Phase 0 D7): at least 15 candidates meeting basic criteria → MET (42 candidates meet N-1/N-2/N-3, OS-A', scope)
- Verdict: **GO**

**Downstream effect**: Planning Director proceeds to Phase 2 filtering immediately. Next user checkpoint = Gate B (post-filtering).
