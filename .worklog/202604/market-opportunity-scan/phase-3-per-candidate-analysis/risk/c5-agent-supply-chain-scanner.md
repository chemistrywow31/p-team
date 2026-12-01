# Candidate C5 — Agent Supply Chain Defense Scanner

## Non-Obvious Obstacles (paranoid scan)

1. **[Regulatory, HIGH × HIGH = RED]** Sigstore + PyPI trusted publishers + CISA SBOM mandates are shifting supply chain security from "scan for malicious patterns" to "verify cryptographic signatures." If Sigstore-style signing becomes mandatory for PyPI uploads within 12 months (plausible given US EO 14028 and EU CRA momentum), runtime-scanning becomes redundant — the attack surface is eliminated at publish time. The defender tool would need to pivot to "verify signatures + audit trust anchors" which is a different product.

2. **[Governance, MED × HIGH = RED]** Enterprise security procurement requires vendor attestation (SOC 2, ISO 27001) which indie OSS cannot provide. Enterprise CISOs cannot mandate deployment of an indie OSS tool even if technically superior. This is the same obstacle as C35 in a different industry — OSS captures "indie developer / small team" segment but not enterprise revenue.

3. **[Ecosystem, MED × HIGH = RED]** A security tool that scans agent supply chains becomes a high-value attack target itself — the LiteLLM incident specifically demonstrated that defender tools (Trivy, KICS, Checkmarx) were the compromise vectors. Solo OSS authors cannot credibly defend their own defender against sophisticated supply-chain attackers. The first major compromise of the tool itself destroys trust and ends the project. This is a fundamental sustainability problem for solo-author security tooling.

4. **[Scaling, HIGH × MED = RED]** "Agent runtime behavior anomaly detection" requires baseline-normal behavior profiling, which is non-trivial. Each customer deployment generates different baseline patterns. An indie tool cannot provide a universal rule set; it must either (a) ship with labeled training data (expensive), (b) rely on customer-specific learning periods (friction), or (c) depend on community signature contributions (governance complexity).

5. **[Platform dependency, MED × MED = YELLOW]** PyPI's trusted-publishers infrastructure (expanding in 2026) and npm's provenance attestations shift supply-chain verification upstream to package registries — weakening downstream scanner value. GitHub Advanced Security already offers agent-adjacent scanning for Dependabot customers. The window for a standalone OSS scanner is narrow as upstream defenses compound.

## Probability × Impact Matrix

| # | Obstacle | Probability | Impact | Priority |
|---|----------|-------------|--------|----------|
| 1 | Sigstore + PyPI signing makes scanning redundant | High | High | RED |
| 2 | Enterprise procurement requires vendor attestation | Med | High | RED |
| 3 | Defender tool itself becomes attack target | Med | High | RED |
| 4 | Behavior-anomaly baseline complexity | High | Med | RED |
| 5 | Upstream registry defenses compound | Med | Med | YELLOW |

## Adjacent Market / Tech Shift Threats

- **MCP-over-signed-container distribution**: If agent distribution migrates from PyPI/npm to signed container images (plausible given MCP evolution), the threat surface shifts to container-signing, which is already a mature space (cosign, Notary v2) — the attack pattern the scanner defends against disappears.
- **CISA / NCSC publishing an authoritative OSS tool**: Nation-state CERTs have historically published reference tools (CISA KEV catalog). If CISA publishes an authoritative agent-supply-chain scanner as an OSS reference, it absorbs the "credible neutral party" positioning that is the indie tool's primary differentiation.

## Confidence Level + Falsification Condition

**Confidence**: High — Sigstore adoption trajectory is well-documented; enterprise procurement dynamics are structural; defender-tool-as-attack-surface precedent is recent (LiteLLM).
**Falsification**: Obstacles overstated if (a) Sigstore adoption stalls below 30% PyPI coverage through 2027 (unlikely given CISA mandate); AND (b) the indie scanner positions as a research platform that generates CVE-style disclosures rather than as a production defender (pivots the commercial question).

## Inversion Check

The obstacles could be overestimated if LiteLLM-scale incidents continue at 2026 pace — a second major agent-supply-chain attack by 2026-Q4 or 2027-Q1 would sustain category attention and drive defender-tool adoption regardless of Sigstore progress. The attention-driven commercial dynamic (security tools are bought after incidents, not before) means that a steady drip of agent-supply-chain compromises keeps the tool relevant even as upstream defenses compound. Additionally, the defender-tool-as-attack-target concern inverts if Willy explicitly designs the tool for community-audit transparency (reproducible builds, signed releases, transparent signature-database provenance) — this becomes a distinctive positioning that closed-source commercial tools cannot match, and recent attacks on commercial defenders (Checkmarx compromise) make OSS-transparency newly compelling.

## Second-Order Effects

If obstacles are correctly identified, the downstream investigation priorities become: (1) Product Strategist must decide whether the tool is positioned as "production defender" (enterprise procurement gauntlet) or "security researcher platform" (CVE publication, research credential) — these are different products with different go-to-market. (2) Technical Architect must evaluate the signature-database sustainability model — community-contributed vs Willy-curated — because signature-DB quality determines the tool's actual defensive value and sustainability. (3) Timing monitoring is critical: weekly tracking of Sigstore PyPI adoption progress, because the scanner's core-value thesis depends on the scanning-era lasting at least 18 months; if Sigstore adoption accelerates, the pivot to signature-verification+audit-trail must happen faster than expected.
