## Candidate C5 — Agent Supply Chain Defense Scanner (post-LiteLLM)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth).

### Demand Evidence

1. **LiteLLM supply chain attack March 24-26 2026 had 40-minute blast radius on PyPI and 96M monthly downloads at attack time**: The compromised packages (litellm 1.82.7 / 1.82.8) were published from March 24 10:39 UTC for ~40 minutes. Malicious .pth file auto-executes on every Python startup. 3-stage payload: credential harvester (50+ secret categories), Kubernetes lateral movement, persistent backdoor. [[Trend Micro](https://www.trendmicro.com/en_us/research/26/c/inside-litellm-supply-chain-compromise.html) + [FutureSearch](https://futuresearch.ai/blog/litellm-pypi-supply-chain-attack/), retrieved 2026-04-21]
2. **TeamPCP campaign also compromised Trivy, KICS, Checkmarx, Telnyx** — traditional SCA tools were the compromise vectors, not just targets. "Poisoned Security Scanner Became the Key to Backdooring LiteLLM" (Snyk). Defender tools themselves are exploitable, which creates demand for agent-specific defense. [[Snyk](https://snyk.io/blog/poisoned-security-scanner-backdooring-litellm/) + [Kaspersky](https://www.kaspersky.com/blog/critical-supply-chain-attack-trivy-litellm-checkmarx-teampcp/55510/), retrieved 2026-04-21]
3. **OWASP Top 10 for Agentic Applications 2026 lists ASI04 "Agentic Supply Chain Vulnerabilities" as a top risk**: "Malicious or tampered tools, descriptors, models, or agent personas compromise execution." Formal recognition from OWASP with 100+ industry experts. [[OWASP Top 10 Agentic 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/), retrieved 2026-04-21]
4. **Enterprise incident response is scrambling**: HeroDevs, Cycode, Arthur AI, Okta, Trend Micro all published incident analyses within weeks of the attack, indicating enterprise customer urgency. Mozilla.ai issued hardening guidance (pin versions with hash verification, audit .pth files, adopt PyPI trusted publishers). [[HeroDevs](https://www.herodevs.com/blog-posts/the-litellm-supply-chain-attack-what-happened-why-it-matters-and-what-to-do-next) + [Cycode](https://cycode.com/blog/lite-llm-supply-chain-attack/), retrieved 2026-04-21]
5. **Commercial platforms entering (Prisma AIRS, Gravitee, DeepTeam) but OSS agent-specific defender is absent**: "Unlike static dependencies in traditional supply chains, agentic systems often compose capabilities dynamically, making runtime sources a new attack surface" (OWASP). Traditional SCA doesn't cover agent tool-chain runtime. [[Palo Alto Networks OWASP](https://www.paloaltonetworks.com/blog/cloud-security/owasp-agentic-ai-security/), retrieved 2026-04-21]

### User Population Order-of-Magnitude

**Ballpark: tens of thousands of LLM-app developers/security engineers** scaling to hundreds of thousands with enterprise adoption.

Proxies:
- LiteLLM alone had 96M monthly downloads at attack time, implying tens of thousands of active integrating developers
- OpenAI + Anthropic + Gemini API customers: global Python/Node LLM-app developer population in millions
- 40% of enterprise apps will include AI agents in 2026 (codewave) — each needs a security story
- Security engineer population in tech orgs with LLM workloads: tens of thousands globally

### Demand Signal Strength

**Classification: STRONG.**

The evidence supports STRONG demand at High confidence because: (1) the LiteLLM attack is a named, recent, globally covered incident with specific technical details (40 min, 3-stage payload, 50+ secret categories) — not abstract threat modeling; (2) OWASP's formal Top 10 listing creates audit-framework pressure that every enterprise security team must address; (3) 10+ independent enterprise security vendors published analyses within 30 days, indicating acute customer demand; (4) traditional SCA tools were themselves compromised, meaning incumbents can't credibly defend — a clean OSS entrant wedge; (5) the 12-24 month time window (Willy's T2) aligns with regulatory catch-up (NIS2, EU AI Act enforcement) that will drive procurement.

### Why Not Dominated Yet (2 hypotheses)

**Hypothesis 1**: The attack surface was invisible until it was exploited — security tooling follows incidents, not precedes them. March 2026 was essentially the category's birth event. An OSS defender built in April-June 2026 is first-mover in a legitimately-new category. Evidence: All 10 incident analyses were published after March 24; no pre-incident OSS agent-supply-chain defender existed. [[Zscaler supply chain surge](https://www.zscaler.com/blogs/security-research/supply-chain-attacks-surge-march-2026), retrieved 2026-04-21]

**Hypothesis 2**: Enterprise security tooling is dominated by commercial vendors (Snyk, Checkmarx, Palo Alto, CrowdStrike) with procurement relationships that OSS projects cannot access. The OSS gap is at the "indie developer / small team" segment — developers building Claude Code skills or agent startups who can't afford enterprise tools. This segment has 5-10x more people than enterprise SOC teams. Evidence: Snyk and Trend Micro wrote analyses but target enterprise CISO readership; no tool targets r/LocalLLaMA-style indie developers. [[Snyk](https://snyk.io/blog/poisoned-security-scanner-backdooring-litellm/), retrieved 2026-04-21]

### Adjacent Market Threats (Paranoid Scan)

- **Substitute products**: (1) Snyk / Socket / Dependabot existing tools could add agent-specific rules, absorbing the basic defense use case. (2) PyPI itself is adding trusted-publishers and hash-verification, which reduces the raw attack surface and weakens the tool's value proposition over time. (3) Mozilla.ai hardening guidance and similar public recipes offer DIY remediation.
- **Potential new entrants (12 months)**: (1) Snyk, Socket, and Dependabot (incumbents) — highest probability, strong distribution. (2) Prisma AIRS (Palo Alto), Gravitee, and other commercial agent-runtime-control platforms. (3) Anthropic/OpenAI could build first-party "Claude Shield / GPT Shield" that verifies skill/tool supply chain before installation. (4) **Non-obvious entrant**: GitHub itself via Advanced Security features could layer agent-supply-chain scanning onto Dependabot. (5) **Non-obvious**: A nation-state CERT (CISA, NCSC) publishes an authoritative OSS tool — absorbs the "credible neutral party" positioning.
- **Technology shifts**: (1) Sigstore and model-cards standardization could make supply chain verification cryptographically enforceable, shifting demand from "scanner" to "policy enforcer." (2) If agent distribution migrates from PyPI/npm to signed container images (MCP-over-container), the threat surface shifts completely. (3) Regulation (EU AI Act, NIS2, FDA-for-AI) could mandate specific tooling, either benefiting OSS certified tools or requiring commercial-only compliance frameworks.

### Confidence Level

**High confidence.** The LiteLLM incident + OWASP formalization + active enterprise incident response coverage converge on acute demand. Some uncertainty on whether OSS indie tools can compete with commercial incumbents for enterprise revenue (though attention and learning value are strong regardless).

### Falsification Condition

Demand validation for C5 is wrong if (a) existing SCA incumbents (Snyk, Socket, Dependabot) add agent-specific coverage within 6 months, absorbing the need, OR (b) Sigstore-style cryptographic supply-chain verification becomes mandatory and commoditizes the category, OR (c) a second major attack never materializes and LiteLLM remains a one-off incident — reducing attention momentum.

### Inversion Check

Demand could be overestimated under three conditions. First, enterprise security procurement prefers commercial-grade tools with support SLAs — indie OSS projects rarely cross this threshold, limiting commercial revenue despite attention. Second, the "agent runtime behavior anomaly detection" concept is ambitious — it requires defining baseline-normal agent behavior, which is non-trivial and may not work without months of training data per deployment. Third, the attention cycle for a single incident (LiteLLM) decays quickly — if no comparable attack occurs by 2026-Q4, community interest shifts elsewhere and the window closes.

### Second-Order Effects

If demand is correctly estimated and an OSS defender ships with clear value, three downstream effects follow. First, Claude Code skill marketplaces (skills.sh, SkillsMP, Build with Claude) would likely integrate the tool's signature database for pre-publish verification, elevating the author into ecosystem infrastructure. Second, an effective indie OSS defender generates CVE-style disclosures as a byproduct (finding new malicious skills), which creates a citation trail in security blogs and positions the author as a recognized AppSec researcher. Third, commercial acquisition by Snyk / Socket / GitHub / Palo Alto is a realistic exit scenario — the tool's codebase and signature database are commercially valuable, and Willy's OSS motivation is compatible with a donate-or-sell path that doesn't feel like selling out. Among the 11 candidates, C5 has the clearest "security researcher credential" outcome, which is distinct from other candidates' developer-tool positioning.
