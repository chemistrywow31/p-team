# Phase 2 — Drafting Decisions

## D1 — Triple-filter as the gating mechanism for "underserved"

**Decision:** A candidate qualifies as "market-lacking but in-demand" only if it passes all three filters:
- (1) Demand signal — Reddit/HN complaint frequency ≥ thresholds OR YC RFS match OR ODI underserved score
- (2) Supply gap signal — <5 funded competitors OR no Top-20 ROSS candidate OR existing-solution NPS/G2 below threshold
- (3) Adoption-readiness — <12-month buyer payback OR recent blocker removal

**Rationale (traces to F2):** No single signal is reliable; triangulation across independent sources minimizes false positives.

**Alternatives rejected:**
- Single-signal qualification (e.g., YC RFS match alone) — Rejected: F3 shows source-specific bias.
- Weighted-sum scoring — Rejected: requires calibrated weights that the executing team does not yet have; binary AND-gate is more rigorous at first pass.

**Falsification:** If after 30 candidates the AND-gate passes <2, gate is too tight; relax to "≥2 of 3 filters." If passes >15, too loose; tighten thresholds.

## D2 — Two independent axes for value scoring: Commercial × OSS-fit

**Decision:** Score each shortlisted candidate on two 1-5 axes:
- Commercial-value axis (revenue potential, defensibility, willingness-to-pay)
- OSS-fit axis (relative star-growth proxy, license fit, Open-Core split feasibility)

A candidate is "primary commercial" (commercial≥4, OSS-fit≤2), "primary OSS" (OSS-fit≥4, commercial≤2), or "dual" (both≥3).

**Rationale (traces to F1, F4, F5):** The two axes are partially independent; collapsing to a single score loses information.

**Alternatives rejected:**
- Single composite score — Rejected: F1 shows distinct populations.
- Three axes (commercial, OSS, "interesting") — Rejected: "interesting" is not directly measurable; better captured as a tiebreaker note.

**Falsification:** If post-investigation review shows the dual-axis scoring did not change ranking from a single-axis composite, axes are functionally collinear and one can be dropped.

## D3 — JTBD descent is mandatory before candidate advancement

**Decision:** Every candidate that passes the triple-filter must produce a one-sentence JTBD ("When X, I want to Y, so I can Z") before it advances to scoring.

**Rationale (traces to F6):** Category-level signals over-produce candidates; JTBD descent separates category enthusiasm from real opportunity.

**Alternatives rejected:**
- Optional JTBD — Rejected: F6 shows volume problem requires mandatory descent.
- Full ODI scoring per candidate — Rejected: too expensive for first pass; reserve for top 10-15 finalists.

**Falsification:** If JTBD authoring takes <5 min per candidate and all candidates trivially produce one, the descent is not gating effectively; require quantitative outcome statements.

## D4 — ROSS-style relative star-growth as primary OSS-fit metric

**Decision:** Use relative GitHub-star growth rate (≥30% over rolling 90-day window after crossing 1,000 stars) as the primary OSS-fit indicator. Combine with OSI-approved license filter.

**Rationale (traces to F4):** Ref 5 methodology is published, executable, and falsifiable. License filter is a deterministic filter.

**Alternatives rejected:**
- Absolute star count — Rejected: Ref 5 shows network-effect bias toward incumbents.
- Contributor count — Rejected: noisy and easy to manipulate.

**Falsification:** If post-pilot the 30%/90-day threshold yields too few candidates, lower to 20%; if too many, raise to 50%.

## D5 — Reddit thresholds: ≥3 posts/mo for 6 months, median ≥50 upvotes, ≥10 corroborating comments

**Decision:** Use these thresholds for Reddit-complaint signal qualification.

**Rationale (traces to F7):** First-principles defaults; calibrated against typical "begging for solution" pattern in active subs (≥10K subscribers).

**Alternatives rejected:**
- Absolute post counts (e.g., 20 posts ever) — Rejected: distinguishes active from dormant pain poorly.
- No threshold — Rejected: produces unbounded candidate volume.

**Falsification:** If pilot pass produces zero qualifying complaints across 5 active subs, thresholds are too tight; halve them and re-run.

## D6 — Per-candidate timebox: 90 min desk + 30 min signal validation at first pass

**Decision:** First-pass timebox per candidate = 2 hours total. Deep-dive (≥4 hours) only after triple-filter pass.

**Rationale (traces to F9):** Prevents drift; enables breadth.

**Alternatives rejected:**
- No timebox — Rejected: F9 risk.
- 30-minute box — Rejected: too short to populate 12-field card with citations.

**Falsification:** If 80% of first-pass cards exceed 2 hours, timebox is too tight; raise to 3 hours.

## D7 — 12-field candidate card schema as fixed deliverable structure

**Decision:** Define a fixed 12-field schema for every shortlisted candidate (see investigation-requirements.md Section 5).

**Rationale (traces to F10):** Comparable evaluation requires identical fields.

**Alternatives rejected:**
- Free-form per candidate — Rejected: F10.
- 6-field minimal schema — Rejected: insufficient to score on dual axes.
- 20-field schema — Rejected: pad cost without proportional information gain.

**Falsification:** If reviewers consistently reference fewer than 8 of 12 fields when ranking, fields can be dropped.

## D8 — Paranoid scan: 2 non-obvious threats per candidate mandatory

**Decision:** Each candidate card requires 2 non-obvious threats (adjacent / substitute / regulatory / hardware-shift) with mechanism and probability estimate.

**Rationale (traces to F8):** Strategic-thinking-patterns rule + F8 specifics.

**Alternatives rejected:**
- 1 threat — Rejected: rule mandate is ≥2.
- 5 threats — Rejected: diminishing return; team will pad.

**Falsification:** If post-investigation review finds the listed threats had probability <5% in retrospect, threat-listing is performative; tighten guidance.

## D9 — Source breadth requirement: ≥3 distinct source types per shortlist candidate

**Decision:** Each shortlisted candidate must have evidence from ≥3 of these source types: (1) curated leaderboards (YC RFS / CB Insights / a16z maps / ROSS / COSS); (2) public community signal (Reddit / HN / Discord / X); (3) launch platforms (PH / Show HN / BetaList); (4) deal databases (Crunchbase / Tracxn / PitchBook public summaries); (5) primary research (interviews / surveys with ≥5 buyers).

**Rationale (traces to F3):** PH/HN alone is insufficient; breadth across source types catches false positives.

**Alternatives rejected:**
- 2 source types — Rejected: insufficient triangulation per F3.
- 5 source types mandatory — Rejected: too costly at first pass.

**Falsification:** If post-investigation review shows source #4 (deal databases) was the most predictive, downweight others; if all 5 contribute equally, rule stands.

## D10 — Output target: 30-50 first-pass candidates → 10-15 deep-dive candidates → 3-5 finalists

**Decision:** Funnel ratios for the executing team: scan 30-50 first-pass candidates, deep-dive 10-15 of them, surface 3-5 finalists with full p-team-style feasibility material.

**Rationale (traces to F2 + first-principles):** Funnel ratios derived from typical YC-batch scanning practice (~3-5% surviving rate from initial scan to deeper evaluation).

**Alternatives rejected:**
- Single-pass with 5 candidates — Rejected: too narrow to claim "market lacking" coverage.
- 100-candidate scan — Rejected: timebox math (200+ hours) infeasible.

**Falsification:** If executing team finds the 30-50 first-pass set lacks any candidate that survives to deep-dive, scan was too narrow.
