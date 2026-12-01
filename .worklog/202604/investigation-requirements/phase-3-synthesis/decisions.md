# Phase 3 — Synthesis Decisions

## D1 — Adopt 10-section scaffold

**Decision:** Investigation-requirements.md uses the 10-section structure (§0 Purpose, §1 Scope, §2 Research Questions, §3 Methodology, §4 Candidate Surfacing Criteria, §5 Deliverable Structure, §6 Success Criteria, §7 Timeline, §8 Open Questions, §9 Pipeline Handoff Notes, §10 References).

**Rationale (traces to F1):** Standard research-brief format; downstream consumers can execute without further clarification.

**Alternatives rejected:**
- 5-section minimal scaffold — Rejected: insufficient to cover signal sources, query taxonomy, filter pipeline, timebox.
- 15-section detailed scaffold — Rejected: pads without proportional information; violates writing-quality-standard length norm.

## D2 — Inversion Check + Second-Order Effects placed inline at §3, §4, §5

**Decision:** Inline subsections in three analysis-bearing sections (Methodology, Candidate Criteria, Deliverable Structure). Each subsection ≥3 sentences with specific propositions referencing the section body.

**Rationale (traces to F2):** Universal-analysis-discipline rule. Skipping = violation.

## D3 — Bilingual layering

**Decision:** Section headers English + Traditional Chinese gloss; body in Traditional Chinese; technical term acronyms preserved in English.

**Rationale (traces to F3):** User language + grep-friendliness for automation.

## D4 — Skip decision-maker / investor / execution audience variants

**Decision:** Single audience: executing research team. No 3-variant report this run.

**Rationale (traces to Phase-1 D2 + report-quality-standard.md audience-separation rule):** This is a scoping artifact, not a feasibility report; multi-audience variants don't apply.

**Alternatives rejected:**
- Produce a one-page exec summary too — Rejected: would duplicate §6.1 confidence-and-falsification block; user can read first 50 lines for that.

## D5 — Cross-reference index integrated inline

**Decision:** §10 References summary points to phase-2 worklog references.md for the full audit trail. Inline citations in §3.1 (signal sources) include URLs.

**Rationale (traces to F2 + report-quality-standard.md cross-reference completeness):** Every quantitative or external claim has a traceable source.

## D6 — Quality review and retrospective files use suffix to disambiguate

**Decision:**
- `deliverables/review/quality-review-investigation-requirements.md` (not overwriting prior `quality-review.md`)
- `deliverables/review/process-retrospective-investigation-requirements.md` (not overwriting prior `process-retrospective.md`)

**Rationale (traces to F5):** File-ownership rule allows write within owned path; prior run's files remain intact for audit.

## D7 — Disclose single-agent fallback in deliverable + handoff

**Decision:** investigation-requirements.md does not disclose fallback explicitly (deliverable should be content-clean for downstream); fallback caveat is disclosed in handoff (§ output.md) and quality-review.md.

**Rationale (traces to F6):** Separation of concerns — the deliverable carries the substance; the meta-review carries the process caveats.
