# Decisions — Phase 6: Report Synthesis

Project: chung-hsing-bus-ai-proposal
Phase start: 2026-06-04
Namespace: Report Synthesizer SYN-D*.
Inherited: PD-GATE-2 (split CONDITIONAL GO + C1-C4 two-tier + verdict dynamics), PD-RULE-1/2 (figure conventions),
PD-ARB-1 (governing rate 1.3x/NT$30k-pw), Risk handoff (甲方/乙方 separate; vision tiering, no committed roadmap).
---

## Report Synthesizer appends (SYN-D*)

> Evidence chain: every decision traces to SYN-F (findings) / SYN-R (references) / inherited PD-* decisions.

### SYN-D1 — Narrative-coherence gate PASSED before any variant written (no contradiction routed to Director)
- **Decision**: Proceed to write all three variants + project-spec without routing any contradiction to Planning Director.
- **Rationale**: SYN-F1 cross-checked TAM (market §1.2 = financial §0/§10), effort↔timeline↔cost (technical §4 = financial §1 = operations §3 = roadmap §2), moat durability (market §2.3 = financial §4 = roadmap §5), KPI headlines (PD-RULE-1/2), governing rate (PD-ARB-1) — all CLEAN. The specialists had already reconciled (financial §11 RECONCILED with operations; risk §0 found "no new cross-deliverable contradiction"). The only residual (1.3x model-governance vs 1.5x ops display) was pre-arbitrated as display-level/non-headcount; report uses 1.3x throughout, so no contradiction surfaces.
- **Alternatives rejected**: Routing the 1.3x/1.5x delta to Director as a blocking defect — rejected because FIN §11.2 + OPS-D7 already arbitrated it as non-structural; re-routing would be redundant.
- **Evidence**: SYN-F1; financial §11; operations §11; risk §0/§7.

### SYN-D2 — Decision-maker = 甲方-led slide-ready; verdict shown = split CONDITIONAL GO with Q1 dynamic
- **Decision**: Decision-maker variant leads with 甲方-feasibility CONDITIONAL GO + Q1-green→GO / Q1-red→NO-GO decision logic; maps to source §9.1 21-page flow + §9.2 6-stage arc (variant §6).
- **Rationale**: Dispatch + risk §6.1 mandate the decision-maker variant pitches 中興 (甲方 case); the verdict must be the split CONDITIONAL GO, never unconditional GO. Slide structure is an explicit dispatch deliverable (fuse optimized narrative with §9.1/§9.2 + GTM §3.1).
- **Alternatives rejected**: Showing a single blended verdict — rejected (PD-RISK-NOTE-1 forbids merging/averaging 甲方/乙方). Showing GO — rejected (risk §0: unconditional GO not evidence-supported; weighted 2.925 < 3.5).
- **Evidence**: risk §0/§6.1; PD-GATE-2; source draft §9.1/§9.2; GTM §3.1.

### SYN-D3 — Exec summary trimmed to 797 CJK chars to pass 600-800 hard cap under literal reading
- **Decision**: Trim decision-maker §1 from 984 → 797 CJK characters.
- **Rationale**: report-quality-standard caps exec summary at 600-800 "words". Under the strictest interpretation (CJK char = word), 797 ≤ 800 passes; under the 詞 interpretation (~498 詞) it is comfortably inside. Trimming to 797 makes it defensible under either reading without dropping mandated content (verdict + key metrics + risk summary + market-narrative paragraph all retained).
- **Alternatives rejected**: Leaving it at 984 — rejected (fails literal character-as-word count, which the Reviewer may apply). Cutting to <600 — rejected (would drop mandated content; 600 is a floor not just a ceiling).
- **Evidence**: SYN-F4; report-quality-standard "Executive Summary Readability".

### SYN-D4 — 乙方-viability depth lives ONLY in investor variant; absent from decision-maker
- **Decision**: Full 乙方 economics (P&L, LTV:CAC 2.4:1, maintenance margin 20-35%, working-capital front, fee-compression floor) appears only in investor-report.md; decision-maker carries none of it.
- **Rationale**: Audience separation (report-quality-standard) + risk §6.1 (decision-maker主述甲方; investor carries乙方 depth). When pitching 中興, 乙方's thin-margin structure is not the message; it would dilute "達標才付款". Investor (乙方 internal business case) is exactly where viability belongs.
- **Alternatives rejected**: Putting a 乙方-economics summary in decision-maker for "completeness" — rejected (audience-inappropriate; verified 0 乙方-economics terms in decision-maker via SYN-F5).
- **Evidence**: SYN-F5; risk §6.1; report-quality-standard "Audience Separation".

### SYN-D5 — Vision rendered as three-layer gated options, never a committed trajectory
- **Decision**: All variants render Phase 2+ as near-term (A predictive-ops / D EV-energy) + long-term-optional (B DRT viability-unproven / C MaaS / E autonomous) + excluded (100x), never a 5-year growth roadmap.
- **Rationale**: N1 narrative-risk flag (risk §6.2 + roadmap §0): rendering Phase 2+ as a committed trajectory back-fires when viability is unproven (DRT). Investor variant additionally forbidden from SaaS-style 5-year growth packaging.
- **Alternatives rejected**: Reproducing draft §3.5's 1-5yr timeline — rejected (PD-CONTRA-1 item 2 + roadmap §6: DRT must be labeled viability-unproven; trajectory framing forbidden).
- **Evidence**: roadmap §0/§4/§6; risk §6.2; financial §4 Second-Order; MA-R7.

### SYN-D6 — Conservative number is the headline in every variant; draft-optimistic shown as labeled contrast
- **Decision**: Every quantitative headline = conservative value (排班 ↓3-5%, containment 20-30% delivered, 週活躍 40-50%, ROI = gate range), with draft value shown as labeled 〔草案〕contrast (排班 工時↓70%, ≥40%→60-70%, ≥60%, 12-18mo).
- **Rationale**: D3 + PD-RULE-1/2 + dispatch core USER REQUIREMENT. Containment 60-80% rendered only as structural ceiling, never a delivered result (PD-RULE-2). Project-spec Appendix B is the anti-regression baseline for Report Reviewer.
- **Alternatives rejected**: Using draft optimistic values as headlines — rejected (违反 D3 + dispatch). Omitting draft values entirely — rejected (dispatch requires labeled contrast alongside).
- **Evidence**: SYN-F5; PD-RULE-1/2; product-def §9; ux §0/§3; financial §5.2.

### SYN-D7 — Cross-reference index placed in project-spec Appendix A (+ master in worklog SYN-F2)
- **Decision**: Maintain the claim→source index as project-specification.md Appendix A (8 sub-tables) + master copy in worklog SYN-F2.
- **Rationale**: Dispatch + report-quality-standard require every claim traceable; Report Reviewer verifies coverage. Project-spec is the durable doc behind all three variants, so the index belongs there for downstream reference; worklog holds the master per the SYN-* namespace mandate.
- **Alternatives rejected**: Index in each variant footer — rejected (bloats variants, duplicates). Index only in worklog — rejected (Reviewer + downstream need it in a deliverable).
- **Evidence**: SYN-F2; dispatch cross-reference mandate; file-ownership (project-spec is owned).

---

## PD-VERIFY-6 — Planning Director verification of Report Synthesizer output (pre-Reviewer spot-check)

### Verdict: ACCEPTED for forwarding to Report Reviewer (the binding PASS gate is the Reviewer's, not mine — this is a forwarding spot-check, not the PASS)

Phase-6 worklog complete (SYN-R1..R4, SYN-F1..F5 incl. F2 = cross-reference index master, SYN-D1..D7). All four files exist with AOS front-matter. Verified independently (not trusting SYN self-report):

1. **File-ownership integrity — CLEAN**: all 8 specialist deliverables have mtimes 09:33-10:54; reports + project-spec written 12:10+. No specialist file was modified by the Synthesizer. (file-ownership rule held.)

2. **Audience separation — CLEAN (raw grep flags investigated, both benign)**:
   - decision-maker had 5 grep hits on investor/economics terms — ALL are "回收期" used to state NO fixed payback is promised (the conservative discipline), plus the "投資多久回收?" CIO-objection rebuttal which BELONGS in the slide pitch. Zero 乙方-economics figures (no LTV/CAC/margin numbers, no proposer P&L). NOT leakage.
   - execution had 2 grep hits on pitch terms — BOTH are the exclusion declaration ("本報告不含投資人募資框架… 見投資人版" + footer). That ENFORCES the boundary, opposite of leakage. NOT a defect.
   - investor: 0 task-breakdown hits. Confirmed.

3. **Exec summary length — 797 CJK chars (independently counted, §1 body lines 34-52, zero table rows, pure prose)** — matches SYN self-report exactly. Passes the 800 cap even under the STRICTEST char-as-word reading. The count CONVENTION is the one judgment item I route to the Reviewer for the binding ruling (I do not pre-empt the PASS gate); my finding is PASS at 797 under strictest reading.

4. Figure conventions visible in decision-maker §1: governing presentation correct — 排班 ↓3-5% [draft 70%], containment 20-30% [draft 40-70%], 週活躍 40-50% [draft ≥60%], 回收期 not promised. Conservative headlines with labeled draft-contrast throughout. Consistent with PD-RULE-1/2 + D3.

### Forwarding note
My spot-check is NOT the PASS. Per stage-gate-discipline, final sign-off requires the Report Reviewer's independent PASS on all three variants. The Reviewer must re-verify narrative coherence WITHOUT trusting SYN-D1 or my spot-check (separation of concerns). I forward my findings only so the Reviewer can corroborate or challenge them; its verdict governs.
