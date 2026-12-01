# Phase 2 Filtering — Findings

Evidence chain: findings below trace to Phase 1 long-list scores and Phase 0 scoring dimensions.

## F1. Composite Score Distribution Reveals Clear Tier Boundaries

**Finding**: The 42 candidates cluster into three natural bands when scored on 5 dimensions with
the motivation-vector weighting (Novelty 30% / Attention 25% / Learning 20% / Maintainability
15% / Accessibility 10%):
- **Top band** (composite >= 4.0): 5 candidates
- **Middle band** (composite 3.7-3.99): ~15 candidates
- **Lower band** (composite < 3.7): ~22 candidates

**Implication**: Short-list 11 has genuine selection margin. No candidate was forced.

**Reference trace**: full scoring table in decisions.md D2.

## F2. Novelty >= 4.0 Achievable for All 11 Short-Listed Candidates

**Finding**: All 11 short-listed candidates achieve Novelty >= 4.0, except Tier 2 C11 Portable
Agent Folder at 3.9 (which is saved by its composite 4.03 and standard-creation upside).

**Implication**: "Mind-expanding" user requirement is structurally met by the short-list,
not just by 1-2 anchor candidates. The portfolio as a whole satisfies the novelty mandate.

**Reference trace**: decisions.md D2.

## F3. Tier 1 Selection Has One Strategic Override (C7 Over Composite Order)

**Finding**: By pure composite ranking, Tier 1 should be C3 (4.29) + C1 (4.27) + C2 (4.12).
By my final selection it is C3 + C1 + C7 (3.86), with C7 displacing C2.

**Rationale for override**: C2 is already covered by "Claude Code tool chain" theme shared
with C1+C3. Placing three consecutive skill-ecosystem tools in Tier 1 would make the
portfolio mono-themed. C7 (Scientific Paper Replication) adds AI-for-Science category
representation and carries highest Novelty (4.4) and Learning Value (4.8) in the candidate
pool. C2 is moved to Tier 2 where it remains fully accessible.

**Implication**: This is a scope / diversity override, not a mis-scoring. User should be
informed of this choice at Gate B so they can reject if preferring pure composite-ordered
Tier 1.

**Reference trace**: decisions.md D3.

## F4. Wild Card Selection Faces Explicit Trade-Off

**Finding**: Four Wild Card-eligible candidates (C31 Novelty 4.5, C32 Novelty 4.6, C37
Novelty 4.7, C40 Novelty 4.6) present distinct trade-offs:

- **C37** has highest Novelty (4.7) and highest composite (4.06) but **fails OS-C**
  (Accessibility 2.5) and narrow audience (academic/sim researchers + creative writers).
- **C40** has high Novelty (4.6) and strongest social-impact narrative but **fails OS-C
  hardest** (Accessibility 2.3 — requires speech-pathology domain expert and clinical dataset).
- **C32** has high Novelty (4.6) but the "LLM × cooking" space already has Claude Code
  skills approaching same territory (recipe skills on marketplace), eroding novelty advantage.
- **C31** has Novelty 4.5 (lowest of the 4 Wild Cards) but **highest Community Attention
  (4.8)** and **highest Learning Value (4.8)**, and is architecturally accessible via
  existing Gemma 3n / Phi-4 local model breakthroughs.

**Implication**: C31 selected because it is the only Wild Card simultaneously satisfying all
three "digital asset" motivation components. Pure-novelty Wild Card (C37) would fail the
Implementation Accessibility threshold the user agreed to at intake.

**Reference trace**: Phase 0 D8 Wild Card definition, long-list Wild Card analysis.

## F5. Me-Too (N-4) Risk Fully Mitigated in Short-List

**Finding**: No candidate in the final 11 lies in N-4 exclusion categories. Borderline
N-4 candidates in long-list (C9 multi-agent code review, C12 OTel observability, C25 email
triage) were all cut.

**Reference trace**: Phase 1 D4 N-4 hard exclusion policy.

## F6. Compositional Synergy Observed Across Short-List

**Finding**: The short-list contains multiple compositional pairs that can reinforce one
another if the user builds more than one:

- **Claude Code Skill Toolchain**: C1 (Debugger) + C3 (Test Harness) + C2 (Cross-Agent
  Compiler) — completed suite
- **AI-for-Science Pair**: C7 (Replication Agent) + C24 (Paper2Code Desktop) — input/output
  complementary
- **Standards Plays**: C11 (Portable Agent Folder) is a standard-creation play that
  naturally composes with any Claude Code tool the user ships

**Implication**: User's "digital asset" motivation is amplified by compositional choices.
This was considered in Tier-1 placement: selecting C1+C3 together (rather than C1+C18
which also debugging-themed) is deliberate.

**Reference trace**: Phase 1 long-list Second-Order Effects point 4.
