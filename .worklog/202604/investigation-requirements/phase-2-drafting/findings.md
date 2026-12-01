# Phase 2 — Drafting Findings

## F1 — Commercially valuable vs. open-source-suitable signals are partially overlapping but distinct axes

**Sources:** Refs 1, 2, 5, 6, 7.

YC RFS (Ref 1) and CB Insights deals (Ref 2) signal capital-attractive commercial categories. ROSS Index (Ref 5) and COSS Index (Ref 6) signal OSS-suitable categories with proven $100M+ scaling possibility. Overlap exists at AI agents / dev tooling / data infra (both axes). Non-overlap: ASIC silicon, defense AI, government fraud infra are commercially attractive but have low OSS fit. Conversely, security tooling and developer infrastructure score high on OSS fit but face slower commercial traction without enterprise upsell.

**Decision impact:** The brief must score candidates on both axes independently, not collapse them into a single score.

## F2 — "In-demand but under-supplied" is best detected by triangulating three signals

**Sources:** Refs 1, 2, 9, 10, 11, 12, 15.

No single source confirms underservedness. The reliable triangulation pattern:

1. **Demand signal**: Reddit/HN complaint frequency (Ref 9, 10) OR YC RFS public ask (Ref 1) OR JTBD ODI score (Ref 12) showing high-importance / low-satisfaction.
2. **Supply gap signal**: <5 funded competitors per category in Crunchbase / CB Insights map (Ref 2, 3) OR no Top-20 ROSS candidate exists (Ref 5) OR existing solutions have NPS / G2 score below threshold.
3. **Adoption-readiness signal**: <12-month payback for buyer OR removal of a previous blocker (regulation, technology cost, distribution channel) within last 18 months.

A category passes the underserved test only if it satisfies all three.

**Decision impact:** Brief specifies these as the three mandatory filters per candidate.

## F3 — Product Hunt and Hacker News show signal but require 2026-specific caveats

**Sources:** Refs 8, 9.

Per Ref 9 commentary: in 2026 Product Hunt rewards a narrow AI-tool slice; the upvote game is saturated. Hacker News Show HN is more meritocratic but volatile (10K-50K spike vs 3K-15K). Reliance on either alone yields a false-positive bias toward AI dev tools.

**Decision impact:** Brief must require at least one validation signal from outside PH/HN per candidate (e.g., Reddit recurrence, Crunchbase deal, ROSS movement, YC RFS match).

## F4 — Open-source fit has a measurable proxy (ROSS-style relative star growth)

**Source:** Ref 5 methodology.

Runa's ROSS Index measures relative GitHub-star growth rate after a repo crosses 1,000 stars. Relative (not absolute) shifts ranking toward newcomers, avoiding network-effect bias. This methodology is directly executable: GitHub API + 1k-star threshold + monthly delta.

**Decision impact:** Brief specifies relative star-growth threshold ≥30% over a rolling 90-day window as the primary OSS-fit indicator. Combined with a license-type filter (must be OSI-approved), this gives a falsifiable test.

## F5 — Open Core remains the dominant successful COSS business model

**Source:** Ref 6 (COSS Index commentary), Ref 7.

The Open Core model — open source core + paid enterprise add-ons — has produced the most $100M+ COSS companies historically. Alternative models (pure SaaS-on-OSS, support contracts, OSS-as-loss-leader for hardware) have weaker track records.

**Decision impact:** Brief instructs the executing research team to specify, for each open-source candidate, what the proposed Open-Core split would be. A candidate without a credible Open-Core split is downgraded.

## F6 — Demand validation cannot rely solely on category-level signals — must descend to JTBD

**Sources:** Refs 11, 12, 15.

Category-level "AI for X" signals are abundant (YC, CB Insights) but produce too many candidates. JTBD/ODI descent — what specific job is being underserved — separates real opportunities from category enthusiasm. ODI's importance × satisfaction matrix is the operationalization.

**Decision impact:** Brief requires every shortlisted candidate to be expressed as a one-sentence JTBD ("When X, I want to Y, so I can Z") before it advances to scoring.

## F7 — Reddit complaint mining has high signal but high noise; thresholding required

**Source:** Ref 10.

Reddit produces "the world's largest focus group" but every problem domain has perpetual complainers. Without thresholds, every active sub generates apparent demand.

**Decision impact:** Brief specifies thresholds: (a) recurring complaint posts ≥3 per month for past 6 months; (b) median post upvotes ≥50; (c) corroborating comment count ≥10 per post. These are first-principles thresholds; pilot calibration recommended after first 20 candidates.

## F8 — Paranoid scan must include adjacent and substitute threats

**Source:** `.claude/rules/strategic-thinking-patterns.md` (Paranoid Scanning) + Ref 1 (YC RFS LLM training tools and AI guidance items).

Adjacent threats: foundation-model providers absorbing functionality (e.g., OpenAI dropping native PM tooling kills "Cursor for PMs"). Regulatory threats: EU AI Act, US executive orders may reclassify a category. Hardware-shift threats: new chip class (transformer ASICs) may obsolete a software workaround.

**Decision impact:** Brief requires each candidate to list 2 non-obvious threats with mechanism and probability.

## F9 — Time-boxing per candidate is necessary to prevent investigation drift

**Source:** First-principles. No external reference establishes a canonical timebox.

Without a per-candidate timebox, investigation team risks deep-diving on the first attractive candidate while ignoring breadth. Recommended timebox: 90 minutes desk research + 30 minutes signal-validation per candidate at first pass; full deep-dive (≥4 hours) only after candidate passes the three-filter test (F2).

**Decision impact:** Brief specifies these timeboxes as defaults; team can adjust based on candidate complexity.

## F10 — Deliverable structure for executing team must be uniform per candidate

**Source:** First-principles + Ref 14 (Asana 4-step gap analysis).

Comparable evaluation requires identical fields. Variable formats prevent ranking and produce reviewer fatigue.

**Decision impact:** Brief specifies a fixed candidate-card schema (12 fields) that the executing team must populate for every shortlisted candidate.
