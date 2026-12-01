# Phase 3 Wave 2 Risk Analyst — Findings

Cross-candidate patterns and category-level risks across all 11 short-listed candidates.

## F-P3.R.1 Category-Level Risk: Anthropic Platform Absorption Across Claude Code Meta-Tools

**Finding**: C1, C3, C2, C11 are all Claude Code meta-ecosystem candidates. They share a single platform-absorption risk vector: Anthropic shipping first-party equivalents of debugger, test harness, compiler, or portable state in any Skills 3.0 release (plausible 2026-Q4). The correlated risk is that all four candidates' defensibility drops simultaneously on any single Anthropic product announcement.

**Implication**: A portfolio containing 2+ of {C1, C3, C2, C11} has non-diversified exposure to Anthropic product strategy. Willy picking C1 and C3 together (the "Claude Code Quality Toolchain" per Market F-P3.M.7) doubles the platform-absorption exposure. Portfolio diversity requires at least one candidate from Type B (C7, C24) or Type C (C19, C20, C35, C31, C5).

## F-P3.R.2 Category-Level Risk: EU AI Act Downstream Classification Uncertainty

**Finding**: The EU AI Act's General-Purpose AI downstream-provider obligations (Aug 2026 effective) could classify several candidates as "downstream providers" if they integrate Claude API calls at scale. Candidates at risk: C7 (replication agent, classification outputs), C24 (paper2code, code generation), C19 (archival transcription, personal data), C35 (legacy code, classification outputs for regulated industry), C1 (diagnostic outputs may be classification-adjacent).

**Implication**: Indie OSS authors in the EU (or serving EU users) may face compliance obligations that are not yet legally settled. This is a systemic regulatory overhang affecting most of the short-list, not candidate-specific.

## F-P3.R.3 Category-Level Risk: Enterprise Procurement Gate Excludes OSS Attention Paths

**Finding**: C35 (legacy modernization) and C5 (supply chain security) are structurally enterprise-adjacent. Enterprise procurement requires vendor attestation (SOC 2, ISO 27001), support SLAs, and commercial insurance — all incompatible with solo-author OSS. This doesn't prevent OSS attention, but it does prevent commercial revenue and enterprise adoption.

**Implication**: For candidates in this category, the "digital asset" (Willy's motivation) maps to individual-engineer + security-researcher credential, not enterprise revenue. Product strategist must scope accordingly.

## F-P3.R.4 Category-Level Risk: Governance Capture of Emerging Agent Standards

**Finding**: SKILL.md and AGENTS.md both lack neutral foundation governance as of Q2 2026. Anthropic and GitHub are the most likely capture agents. Candidates most exposed: C11 (explicitly aims to be a standard), C2 (depends on spec stability), C3 (depends on skill linting not absorbing ex-ante value).

**Implication**: Candidates built on emerging standards carry governance-capture risk that pure tooling candidates (C19, C20, C35, C31) do not. Standard-adjacent candidates need an explicit "engagement with Linux Foundation AI WG" plan.

## F-P3.R.5 Category-Level Risk: Single-Maintainer Sustainability Across 11 Candidates

**Finding**: Every short-list candidate has non-trivial sustained-maintenance burden:
- C1/C3: Anthropic API opacity treadmill
- C2/C11: multi-host adapter treadmill
- C5: signature-database curation
- C7/C24: per-paper edge cases and compute infrastructure
- C19: institutional relationships + per-archive formats
- C20: DAW update breakage cycle
- C31: per-engine API drift
- C35: long-context engineering

This is the universal risk: any 1-3 person OSS project will abandon 30-40% of its maintenance commitments within 18 months (OSS historical rate).

**Implication**: Willy's execution window (12-24 months) forces prioritization. Candidates with lower maintenance-velocity requirements (C11 reference-implementation only, C19 archival-only-once-per-archive) have structural advantage. Candidates with high per-release maintenance (C20 DAW plugins, C31 multi-engine) are expected to underperform sustainability.

## F-P3.R.6 Cross-Candidate Pattern: Platform First-Party Feature Absorption is Universal

**Finding**: Every single candidate in the short-list has an identified "incumbent platform ships first-party version" threat:

| Candidate | First-Party Threat | Probability |
|-----------|-------------------|-------------|
| C1 | Anthropic `/debug` expansion | High |
| C3 | Anthropic `/test-skill` + MLflow lightweight pivot | High |
| C2 | skills.sh publishing-layer absorption + Anthropic Skill Exporter | High |
| C11 | Anthropic `.agent/` spec + GitHub Spec | Med-High |
| C19 | Transkribus LLM-native upgrade + Ancestry in-house | Med |
| C20 | Ableton first-party copilot + iZotope/NI AI features | Med-High |
| C24 | Papers With Code native button | Med |
| C35 | Anthropic COBOL-capability expansion + IBM Watsonx | Med-High |
| C5 | Snyk/Dependabot agent coverage + GitHub Advanced Security | High |
| C31 | Unity first-party AI-NPC | High |
| C7 | Anthropic AI-for-Science / OpenAI Deep Research product | Med-High |

**Implication**: This is not candidate-specific — it is the universal dynamic of building on top of a platform in 2026. The only question is how defensible each candidate is against absorption. The least-absorbable candidates are those with community/governance moats (C11 if community-stewarded well) and those with specialized domain expertise (C19 archival, C20 music, C31 game dev) that the platform cannot absorb without vertical investment.

## F-P3.R.7 Cross-Candidate Pattern: Regulatory Exposure Correlates with Domain

**Finding**: Candidates sorted by regulatory exposure risk:

- **High regulatory exposure**: C35 (FFIEC, OSFI, banking regulations), C19 (GDPR, CARE Principles, HIPAA), C5 (CISA SBOM, EU CRA, NIS2)
- **Medium regulatory exposure**: C31 (Steam/platform AI disclosure, PEGI/ESRB), C20 (RIAA/MPA, music rights), C7 (EU AI Act GPAI), C24 (EU AI Act AI content marking)
- **Low regulatory exposure**: C1, C3, C2, C11 (developer tooling on existing platforms, limited user data handling)

**Implication**: Willy's indie OSS context has limited capacity to navigate regulatory complexity. Low-exposure candidates (the Claude Code meta-tools) are structurally easier to ship; high-exposure candidates (C35, C19, C5) require legal review that Willy should budget for or avoid.

## F-P3.R.8 Cross-Candidate Pattern: Discovery Channel Mismatch for Cross-Domain Candidates

**Finding**: Community-attention value depends on the target discovery channel:
- **GitHub/HN/r/ClaudeCode**: C1, C3, C2, C11, C5, C7 — Willy's native audience, high attention-to-adoption conversion
- **Unity Asset Store/GameDev Twitter**: C31 — requires different marketing motion
- **Splice/PluginBoutique/Music TikTok**: C20 — requires content-creator partnership
- **RootsTech/IIIF/archival conferences**: C19 — requires in-person presence
- **Gartner/Forrester/trade press**: C35 — requires PR strategy, slow conversion

**Implication**: Willy's motivation includes "累積帳號聲量" (account-reputation accumulation). Cross-domain candidates (C19, C20, C31, C35) offer high visual-demo novelty but have adoption channels where Willy has no network. This is a dimension the Market Analyst's population sizing did not weight.
