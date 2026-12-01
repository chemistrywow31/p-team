## Candidate C5 — Agent Supply Chain Defense Scanner (post-LiteLLM)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth).

**Market context absorbed**: Wave 1 STRONG — LiteLLM Mar 2026 attack 40min blast / 96M monthly downloads; TeamPCP campaign also compromised Trivy/KICS/Checkmarx; OWASP Top 10 Agentic 2026 ASI04; Snyk/Socket/Dependabot do NOT cover agent-specific runtime. Technical prioritization emphasizes (1) agent-runtime behavior anomaly detection (the new surface), (2) MCP / SKILL.md lockfile + signature verification, (3) alignment with evolving OWASP ASI04 controls.

### Existing Implementation Inventory

| Player name | Type | License | Architecture summary | Star count | Last release | Governance |
|---|---|---|---|---|---|---|
| [Snyk](https://snyk.io/) | Closed commercial | Proprietary | SCA + SAST + container; Gartner MQ Leader 2025 | N/A | Active | Snyk |
| [Socket](https://socket.dev/) | Closed commercial | Proprietary | Behavior-level package analysis (not just CVE); typosquat detection | N/A | Active | Socket |
| [Dependabot (GitHub)](https://github.com/dependabot) | Free | Proprietary-integrated | Dependency updates + CVE alerts; default GitHub feature | N/A | Active | GitHub |
| [OWASP Dependency-Track](https://dependencytrack.org/) | OSS | Apache-2.0 | SBOM-driven vuln management; CycloneDX | 3-5k | Active | OWASP |
| [OpenSSF Scorecard](https://github.com/ossf/scorecard) | OSS | Apache-2.0 | Repo security posture scoring | 4-5k | Active | OpenSSF |
| [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | OSS | MIT | Red-teaming / scan 50+ LLM vuln types; adjacent | 8-10k | Very active | OpenAI-owned |
| [DeepTeam](https://www.trydeepteam.com/) | OSS | Per repo | OWASP LLM framework implementation | Low-medium | Active 2026 | DeepTeam |
| [Sigstore](https://www.sigstore.dev/) | OSS | Apache-2.0 | Cryptographic artifact signing; OpenSSF project | Very high (industry) | Active | OpenSSF |

**Verification**: No OSS agent-runtime behavior anomaly detector exists as of 2026-04-21. Traditional SCA tools (Snyk, Socket, Dependabot) cover dependency snapshot, not runtime tool invocation. OWASP ASI04 is formalized but un-implemented in OSS. Genuine open wedge.

### Gap Analysis

- **Agent runtime behavior baseline**: No OSS tool profiles "this agent normally invokes Read/Write/Bash in pattern X" and flags deviations.
- **MCP tool-call auditing**: MCP servers are dynamically loaded; no OSS inspects "which tools does this MCP server expose; which have been invoked; which are anomalous."
- **SKILL.md signature verification**: Skills from skills.sh / VoltAgent are markdown + scripts installed with no signature check.
- **`.pth` / auto-execute file detection**: LiteLLM attack used `.pth` hook; no OSS scans Python environments for suspicious `.pth` files specifically.
- **Dependency-tree agent focus**: `litellm` pulls many transitives; no OSS tool emits an "agent-specific dependency risk score" factoring model-API-call-surface.
- **Response-time anomaly detection**: Model calls normally 500ms-5s; sudden shift to 10s or tool-invocation explosion is a possible indicator not surfaced by any current tool.

### OS-C Feasibility Verification

Dev env sketch:

1. `git clone && uv venv && uv pip install -e '.[dev]'`
2. `uv pip install aiohttp sigstore cyclonedx-python-lib packaging` (SBOM, signing, HTTP)
3. Optional: `docker pull ossf/scorecard` for comparative baseline
4. `./bin/agent-scan init <project-dir>` produces initial SBOM + baseline
5. `./bin/agent-scan monitor <agent-config.yaml>` starts runtime observer
6. CI: GitHub Actions template running scan on every PR
7. Tests: `pytest tests/` + replay of LiteLLM attack malicious payload in sandbox

**Verdict: YES — PASS.** Dev env setup trivial. Runtime observer adds OpenLLMetry-adjacent complexity but well-bounded.

### Technical Difficulty Assessment

Core challenges:

1. **Baseline definition for agent behavior (HARD)**: Defining "normal" tool-invocation patterns requires either ML anomaly detection (isolation forest / one-class SVM on tool-call sequences) or explicit policy declarations ("this agent should only call Read in `./src/**`"). Declarative policy is tractable MVP; ML anomaly is v2.
2. **MCP server discovery & introspection (MEDIUM)**: MCP SDK provides `list_tools()` per server; scanner can enumerate and fingerprint. Policy-as-code for allow/deny per server.
3. **`.pth` auto-execute scan (EASY-MEDIUM)**: Walk `site-packages`, parse each `.pth`, flag those with `import` side effects (the LiteLLM attack vector).
4. **Signature verification (MEDIUM)**: Integrate Sigstore for SKILL.md / MCP server signing; UX for establishing trust roots.
5. **OWASP ASI04 coverage matrix (MEDIUM)**: Each ASI sub-item mapped to specific detection logic.

**Required expertise**: Python, security engineering (threat modeling), Sigstore basics, OpenTelemetry/OpenLLMetry, MCP SDK.

**Estimated MVP effort ranges** (internal estimate):
- Core SBOM scanner + `.pth` detection: 3 weeks / 5 weeks / 9 weeks
- Runtime observer + MCP introspection: 4 weeks / 7 weeks / 12 weeks
- Signature verification + policy engine: 3 weeks / 5 weeks / 9 weeks
- **Total MVP**: ~10 weeks / 17 weeks / 30 weeks.

### Model Dependency Tag

**N/A (non-LLM core).** The tool itself is static/runtime analysis — no LLM load-bearing. Optional LLM-assisted "explain this anomaly" feature is commodity-model quality; Gemma 3n / Phi-4 fully sufficient. No frontier dependency.

### Architectural Proposal (sketch)

- **Three-layer scan**: (1) dependency SBOM with agent-risk scoring; (2) installed-artifact audit (`.pth`, PyPI trusted-publisher state); (3) runtime behavior observer via OpenLLMetry + policy engine.
- **Policy-as-code**: `agent-policy.yaml` declarative with `allow`, `deny`, `anomaly_threshold` per agent; engine matches OWASP ASI04 taxonomy.
- **Signature ecosystem**: cosign-compatible SKILL.md signing; signed-by-author verification at install.
- **CI integration**: GitHub Action that fails PR on policy violations + optional auto-PR with remediation suggestions.
- **Intel feed**: optional opt-in CVE/IOC feed specific to agent-supply-chain incidents (future-proof for "next LiteLLM").
- **IDE plugin later**: VS Code / Cursor integration for inline warnings.

### Confidence Level

**High.** Technical substrates are mature (SBOM standards, Sigstore, OpenLLMetry), threat model is well-documented (OWASP ASI04 + LiteLLM post-mortems), and the wedge is empirically empty.

### Falsification Condition

Gap assessment is wrong if (a) Snyk / Socket / Dependabot adds agent-runtime behavior monitoring within 6 months, OR (b) Sigstore + PyPI trusted-publishers mandates make signature verification automatic and commoditize the scanner, OR (c) a nation-state CERT (CISA, NCSC) publishes a canonical OSS tool with authoritative positioning.

### Inversion Check

The gap could be smaller under three conditions. First, enterprise security teams favor commercial tools with SLAs and may ignore OSS indie projects regardless of technical quality. Second, the "agent runtime behavior baseline" problem may be unsolvable generically — each deployment has its own normal, meaning the tool ships as a framework that each user must configure per-agent, reducing out-of-the-box value. Third, a single major second attack could either amplify demand (good for the tool) or trigger vendor consolidation where incumbents bolt on features faster than OSS can organize.

### Second-Order Effects

If the gap assessment is correct, three patterns emerge. First, the agent-policy-as-code format becomes an ecosystem primitive that C11 (portable folder) can store under `.agent/security/policy.yaml`, creating natural compositional integration. Second, CVE-style disclosures about compromised skills/MCP servers discovered by the tool create citation credentials for the author — an AppSec researcher reputation that is distinct from all other candidates. Third, commercial acquisition by Snyk / Socket / GitHub / Palo Alto is a realistic exit scenario where the tool's codebase + signature database + disclosure history are acquirable IP while the OSS project continues.
