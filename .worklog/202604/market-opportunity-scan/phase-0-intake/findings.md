# Phase 0 Intake — Findings

## F1. Task Nature Is Opportunity Scanning, Not Product Evaluation

**Finding**: The user's request is fundamentally different from P-Team's default single-product
feasibility pipeline. The deliverable is a scouting report (candidates + per-candidate
investigation work orders) for a downstream investigation team, not a GO/NO-GO verdict.

**Reference trace**: User's original request explicitly states "給出一份調查需求報告，我會把這份
報告交給調查兵團調查." User is a scout, not a product owner. Downstream consumer is another team.

**Impact**: Pipeline must be adapted. Standard phases do not cleanly map. Custom pipeline needed:
- Phase 1: Landscape Scanning (Market Analyst primary)
- Phase 2: Filtering (long-list → short-list)
- Phase 3: Per-Candidate Lightweight Analysis (parallel specialists)
- Phase 4: Report Synthesis (audience = investigation team)
- Phase 5: Review

Financial Analyst and Operations Planner are NOT applicable for this task.

## F2. Scanning Parameters Are Tightly Coupled with Implicit Interactions

**Finding**: The six selected parameters (scope, scale, time, open-source, candidate count,
novelty) are not independent. Tensions resolved:

- **OS-A × Novelty**: Original OS-A (local inference) conflicts with many high-novelty
  candidates requiring frontier models. Resolved → OS-A' permits cloud LLM backend while
  requiring local product architecture.
- **O4 × S2**: Mid-scale normally requires monetization. Resolution: user's motivation is
  community attention / digital asset / learning, not revenue. Scoring shifts from
  "open-core viability" to "star trajectory + HN/X exposure."
- **Novelty × Candidate Count**: Novelty is low-hit-rate search. Explicit Wild Card slot
  (1 candidate) plus graduated Novelty thresholds across tiers.
- **Scope v2 Late Expansion**: Must not be misinterpreted as staying narrowly in dev tools.

## F3. Claude Code Ecosystem Is a Strong Explicit Signal

**Finding**: User explicitly volunteered "Claude Code 的應用" as a scope example. Not random —
user works in AI R&D with technical depth, so this signals genuine interest in the Anthropic
agent SDK ecosystem.

**Impact on scanning**: Market Analyst must add specific sub-category — Claude Code skills /
hooks / commands / SDK-based agentic applications. Cannot be folded into generic "LLM dev
tools" bucket.

## F4. User Motivation Vector Reframes Scoring Dimensions

**Finding**: User's explicit motivations (learning + attention + digital asset) shift
candidate evaluation from business-centric to reputation-and-learning-centric.

**Derived scoring dimensions**:
- Technical learning value
- Community attention potential
- Long-term maintainability
- Novelty score
- Implementation accessibility

## F5. M2 Semi-Automatic Mode Dictates 3 Hard Gates

**Finding**: Given the custom pipeline structure, the required gates are:
- **Gate A** — Post-Landscape Scanning: long-list review
- **Gate B** — Post-Filtering: short-list review
- **Gate C** — Pre-Report Finalization: report draft review

Mid-stage checkpoints suppressed per M2 definition.

## F6. Stage Gate Threshold Does Not Apply in Standard Form

**Finding**: The 2.5/5 threshold applies to single-product evaluation. For opportunity
scanning, the equivalent gate logic: if Phase 1 produces fewer than 15 candidates meeting
basic Novelty + OS-A' + scope criteria, flag HOLD and consult user.

**Reference trace**: No established reference found for this specific adaptation —
first-principles reasoning applied.
