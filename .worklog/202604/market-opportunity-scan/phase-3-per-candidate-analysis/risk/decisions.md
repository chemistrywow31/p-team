# Phase 3 Wave 2 Risk Analyst — Decisions

## DR-P3.R.1 Per-Candidate Risk Priority Verdict

| ID | Candidate | Top Risk Color | One-Line Verdict |
|----|-----------|----------------|------------------|
| C1 | Skill Debugger | RED | Anthropic `/debug` expansion is the dominant risk; platform absorption probability high within 12 months |
| C3 | Skill Test Harness | RED | MLflow lightweight pivot + Anthropic server-side linting double-absorb; LLM-judge cost structure is a hidden tax |
| C7 | Paper Replication | RED | Academic non-citability + EU AI Act + Papers With Code Meta absorption; requires explicit audience scoping |
| C11 | Portable Agent Folder | RED | Governance capture by Anthropic/GitHub is near-certain without Linux Foundation engagement |
| C2 | Cross-Agent Compiler | RED | Vendor-divergence treadmill + skills.sh absorption + AI-generated-skills commoditization |
| C19 | Archivist | RED (narrow) | GDPR/Indigenous data + archival-conference adoption channel mismatch |
| C24 | Paper2Code Desktop | RED | PhDs prefer Jupyter + paper2code namespace noise; requires form-factor pivot |
| C35 | Code Archaeology | RED (structural) | Enterprise procurement gate is irreducible for OSS indie |
| C20 | Composer Copilot | RED | VST3 licensing gauntlet + macOS notarization + DAW update maintenance |
| C5 | Supply Chain Scanner | YELLOW-RED | Sigstore shift removes category within 18 months; defender-tool-as-attack-target risk |
| C31 | NPC Middleware (Wild) | RED | Unity first-party capture + multi-platform disclosure + cross-engine maintenance |

## DR-P3.R.2 No Candidate is Fully Risk-Free — Relative Ordering

Expected sustained-execution risk, lowest to highest:
1. **C19 Archivist** (domain specificity insulates from tech-sector absorption; conference-adoption slow but stable)
2. **C7 Paper Replication** (if scoped to pre-submission author self-check)
3. **C24 Paper2Code** (if form-factor-pivoted)
4. **C11 Portable Agent Folder** (if governance engagement proactive; otherwise very high)
5. **C5 Supply Chain Scanner** (if reframed as research platform rather than production defender)
6. **C1 Skill Debugger** (if scoped to multi-host SKILL.md ecosystem)
7. **C3 Skill Test Harness** (if cost-structure addressed with local-judge default)
8. **C2 Cross-Agent Compiler** (vendor-treadmill exposure high)
9. **C35 Code Archaeology** (if scoped to individual-engineer personal-use)
10. **C20 Composer Copilot** (if scoped to standalone app + MIDI routing, bypassing VST3)
11. **C31 NPC Middleware** (Wild Card — high variance, requires explicit 2-engine scope)

## DR-P3.R.3 Decisions Supporting Downstream Specialists

- **For Technical Architect**: Each candidate's risks suggest specific technical-feasibility questions (detailed in each candidate's Second-Order Effects).
- **For Product Strategist (Tier 1 PR/FAQ)**: C1, C3, C7 Tier 1 PR/FAQs should explicitly address the dominant platform-absorption or ecosystem risk. Ignoring it produces a PR/FAQ that reads naively.
- **For UX Strategist (C19, C20, C31)**: Each requires user-research targeted at the non-obvious risk — archival user generation gap for C19, content-creator distribution for C20, Asset Store buyer persona for C31.
- **For Report Synthesizer (later phase)**: Narrative-coherence enforcement must check that Market Analyst's demand strength claims are not contradicted by Risk Analyst's obstacle priorities — there are no direct contradictions in this Wave 2, but the product-strategy scoping questions (e.g., C7 pre-submission vs peer-review-supplement) must flow through to downstream recommendations consistently.

## DR-P3.R.4 Recommendation to Planning Director (Informational, not authoritative)

Given Willy's motivation vector (novelty + attention + digital asset) and 12-24 month window, the short-list risk profile suggests:

- **Low-risk, high-attention path**: C1 + C3 (Claude Code Quality Toolchain) — high platform-absorption risk but short path to attention; acceptable if Willy prioritizes speed-to-attention over multi-year asset.
- **Medium-risk, high-learning path**: C7 scoped as pre-submission author tool — good learning, acceptable risk, but requires academic community engagement.
- **High-risk, high-upside path**: C31 + C5 (cross-domain + security) — maximum novelty and distinctiveness, highest execution risk.

Final portfolio decision is Planning Director + user prerogative, not Risk Analyst's. This input is for Gate C consideration.
