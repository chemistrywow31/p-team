# Candidate C35 — Code Archaeology (LLM-Driven Legacy System Understanding)

## Non-Obvious Obstacles (paranoid scan)

1. **[Regulatory, HIGH × HIGH = RED]** Financial regulators (FFIEC, OSFI, EU banking authorities) require documentation standards for legacy system understanding that pass formal audit. An OSS tool's output is not automatically audit-acceptable — institutions must either validate the tool's accuracy themselves (~6-12 months of internal review) or rely on vendor attestation. Indie OSS cannot provide vendor attestation. This effectively restricts OSS adoption to pre-audit scoping work by individual engineers, not institutional documentation.

2. **[Ecosystem, HIGH × HIGH = RED]** Enterprise modernization is procurement-gated. Accenture, Kyndryl, IBM Consulting, TCS, Infosys, Kodesage have existing MSAs (Master Service Agreements) with banks and insurance companies. An indie OSS tool cannot enter procurement conversations without vendor-status credentials, insurance, and support-SLA commitments. This is the structural reason why OSS rarely competes in regulated-industry modernization despite technical merit.

3. **[Governance, MED × HIGH = RED]** Bank and insurance legacy codebases are classified as confidential business information. An OSS tool that transmits code to external LLMs (Claude/OpenAI API) triggers data-residency and data-classification concerns — most regulated entities require on-premises or private-cloud inference. This forces the OSS tool into an "air-gap deployment" architecture that solo indie authors cannot support well.

4. **[User behavior, HIGH × MED = RED]** The target users (enterprise COBOL/legacy engineers) follow Gartner, Forrester, and consulting RFPs — not GitHub stars or HN. Community attention accruing to an OSS tool in enterprise-modernization does not translate to procurement. The attention-to-adoption conversion ratio in this market is ~100x worse than in the dev-tool market.

5. **[Scaling, MED × HIGH = RED]** Legacy codebases exceed 10M+ lines of code (typical mainframe banking COBOL). Even 10M-token context windows (projected for Claude 5 / Gemini 4) cannot fit a complete bank codebase. The tool must implement hierarchical summarization, which is a sustained engineering burden that mature commercial tools (Kodesage, Watsonx Code Assistant) have invested years in. An OSS indie project cannot match this depth quickly.

## Probability × Impact Matrix

| # | Obstacle | Probability | Impact | Priority |
|---|----------|-------------|--------|----------|
| 1 | Regulatory audit-acceptability gap | High | High | RED |
| 2 | Enterprise procurement lock | High | High | RED |
| 3 | Data-residency restrictions | Med | High | RED |
| 4 | Attention channel mismatch (Gartner not GitHub) | High | Med | RED |
| 5 | Hierarchical summarization engineering burden | Med | High | RED |

## Adjacent Market / Tech Shift Threats

- **COBOL-to-Java transpilers mature**: If IBM, Microsoft, or an Accenture-sponsored project ships reliable COBOL-to-Java transpilation with behavioral-equivalence guarantees, the "understand first" stage collapses into "translate and retest" — eliminating the archaeology product surface. 2027-2028 plausible.
- **Regulatory forcing retirement**: If FFIEC or EU banking regulators mandate specific COBOL retirement timelines (e.g., "retire all core COBOL by 2032"), the demand shifts from "understand and evolve" to "translate as fast as possible" — which benefits enterprise transpiler vendors over OSS understanding tools.

## Open Governance Risks (C35 is enterprise-ecosystem-dependent)

- **Standards capture via ICSE / Big Four consulting**: The ICSE 2026 FinanSE workshop is Accenture-heavy. If the academic standards for "AI-assisted retro-documentation" become implicitly consulting-firm-shaped, an indie OSS tool operates in a standards ecosystem that prefers vendor tooling.
- **Regulatory-body endorsement**: FFIEC doesn't endorse specific tools, but agency guidance implicitly privileges tools with vendor-support SLAs. OSS tooling is structurally disadvantaged in endorsement-driven markets.

## Confidence Level + Falsification Condition

**Confidence**: High — regulatory compliance dynamics in financial services are well-documented; procurement gating is structural across regulated industries.
**Falsification**: Obstacles overstated if (a) the OSS tool is positioned for individual-engineer pre-consulting reconnaissance (personal-use scope), not institutional documentation — narrower TAM but sidesteps regulatory obstacles; AND (b) the tool does not process confidential code directly but rather processes anonymized test samples for capability demonstration.

## Inversion Check

The obstacles could be overestimated if Anthropic's enterprise partnerships (Claude for Enterprise + Anthropic's Feb 2026 COBOL capability announcement) create an umbrella under which OSS tooling benefits from first-party enterprise-trust transfer. In this scenario, an indie tool built on Claude APIs with enterprise-grade deployment support via Anthropic enterprise channels could inherit the trust, bypassing the pure-OSS procurement obstacle. Additionally, the attention-channel mismatch (Gartner not GitHub) inverts if the tool generates disclosable outputs that journalists can cover in trade press — American Banker, Finextra, and The Banker occasionally cover AI legacy modernization, and a well-executed demo could generate enterprise inbound via earned media rather than procurement push, which resembles some recent AI security tool trajectories.

## Second-Order Effects

If obstacles are correctly identified, the downstream investigation priorities become: (1) Product Strategist must scope C35 for "individual engineer personal-use" vs "institutional documentation" — the former is OSS-feasible and attention-generating, the latter requires enterprise-grade positioning that indie OSS cannot credibly provide. (2) Operations Planner must evaluate whether the tool needs on-premises deployment support (which changes the product from "pip install" to "enterprise onboarding" — 10x complexity) or accepts cloud-only limitation. (3) Competitive strategy must explicitly target the gap between Kodesage (commercial) and Watsonx (IBM) — specifically the "individual engineer trying to understand a codebase before the consulting engagement starts" — because this is the only uncontested segment for OSS.
