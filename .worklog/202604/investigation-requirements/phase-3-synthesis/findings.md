# Phase 3 — Synthesis Findings

## F1 — 10-section scaffold balances rigor and operability

**Source:** Phase-2 F10 + first-principles + Asana 4-step reference.

The scaffold (§0 Purpose → §10 References) covers: definitional context, scope (in/out/NOT), research questions, methodology (signal sources / queries / filter pipeline / timebox), candidate criteria, deliverable structure, success conditions, timeline, open questions, handoff. This matches the standard research-brief format that downstream automated research teams (sibling pipelines) can execute against without further clarification.

## F2 — Inversion Check + Second-Order Effects must appear at section level, not document level

**Source:** `.claude/rules/universal-analysis-discipline.md` ("This rule applies at the section level, not the document level").

Sections that constitute analysis (Methodology §3, Candidate Criteria §4, Deliverable Structure §5) include both subsections inline. Documentational sections (Purpose §0, References §10) do not require them.

## F3 — Bilingual layering: section headers English, body Traditional Chinese

**Source:** Phase-1 D6 + observed pattern in 2026-04-19-005 deliverables.

User's language preference is Traditional Chinese; technical / framework terms (JTBD, ODI, ROSS, COSS, Open Core, TAM/SAM/SOM, NPS, G2) remain English. Section headers use English + Chinese gloss to enable both grep-friendliness for downstream automation and reading comfort for the user.

## F4 — Length 3,000 words is appropriate

**Source:** Phase-1 D2 (single-audience, no decision-maker/investor variants) + Phase-2 F10.

Length 1,500-3,000 words was the target. Final 417 lines / ~3,000 words sits at the upper bound; trimming would lose either filter specificity or Inversion/Second-Order substance, both of which are mandatory.

## F5 — File location violation risk avoided

**Source:** `.claude/rules/file-ownership.md` + Phase-1 D7.

Investigation-requirements.md sits in `deliverables/reports/` (Synthesizer's owned path). Quality review will sit in `deliverables/review/` (Reviewer's owned path) with a suffix to disambiguate from prior 2026-04-19-005 quality-review.md.

## F6 — Single-agent fallback caveat must be flagged in delivery

**Source:** Phase-1 D3 + 2026-04-19-005 precedent.

This run's quality review and process retrospective are role-played by the same agent. Independence of evaluation is reduced. The handoff and review documents must explicitly disclose this.
