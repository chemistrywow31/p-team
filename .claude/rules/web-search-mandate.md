---
name: Web Search Mandate
description: All quantitative claims in analysis outputs must cite web-sourced references with retrieval date
---

# Web Search Mandate

## Applicability

- Applies to: All agents (Report Reviewer has additional verification obligation)

## Rule Content

### No Unsourced Numbers

Every quantitative claim in any analysis output must cite a web-sourced reference with retrieval date. Quantitative claims include: market size figures, growth rates, competitor metrics, financial benchmarks, user adoption statistics, pricing data, and cost estimates.

Format for citations: `[Source name, URL, retrieved YYYY-MM-DD]`

### Verification Flag

Any number that cannot be sourced at time of writing must be flagged inline as `[UNVERIFIED — source needed]`. Flagged numbers must be resolved before the output is passed downstream. Passing an output with unresolved flags to a downstream agent is prohibited.

### Report Reviewer Obligation

Report Reviewer must verify source citations in all deliverables before issuing PASS. Any claim without a citation or with an expired citation (older than 12 months for market data, older than 24 months for structural data) is a blocking defect requiring REVISION.

## Violation Determination

- Analysis output contains a numeric market, financial, or competitor claim with no source citation → Violation
- Agent passes an output with `[UNVERIFIED]` flags to a downstream agent → Violation
- Report Reviewer issues PASS on a report containing uncited quantitative claims → Violation
- Citation contains no retrieval date → Violation

## Exceptions

- Internal cost estimates derived entirely from the team's own analysis (e.g., effort estimates from Technical Architect) do not require external citations, but must state explicitly: "Internal estimate — no external source."
