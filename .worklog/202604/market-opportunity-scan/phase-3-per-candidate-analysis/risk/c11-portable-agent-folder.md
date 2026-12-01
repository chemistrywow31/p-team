# Candidate C11 — Portable Agent Folder Standard + Reference Implementation

## Non-Obvious Obstacles (paranoid scan)

1. **[Governance, HIGH × HIGH = RED]** Standards governance is the core risk. SKILL.md is currently steered by Anthropic directly (no neutral foundation); AGENTS.md has no governance body as of Q2 2026. If Anthropic or GitHub decides to formalize `.agent/` as a spec and puts it under Anthropic-stewardship or GitHub Spec repositories, the indie reference implementation is routed around — not competitively beaten, simply ignored by tools that follow the branded spec. Linux Foundation / OCI governance took ~18 months to establish for containers; no equivalent framework exists for agents. Whoever moves first to publish a formal spec with institutional credibility owns the category.

2. **[Platform dependency, HIGH × HIGH = RED]** Every host (Claude Code, Cursor, Codex) has commercial incentive to keep agent state proprietary — state captures user switching cost, which translates to retention and LTV. Portability directly opposes vendor business models. The historical precedent is damning: OCI containers took vendor consensus to emerge (Docker, CoreOS, Red Hat cooperating under Linux Foundation umbrella); no equivalent cooperative dynamic exists among Anthropic/OpenAI/Cursor today.

3. **[Ecosystem, MED × HIGH = RED]** The existing reference implementation (codejunkie99/agentic-stack) has low star count despite strong conceptual fit. The 82k-star "everything-claude-code" is attention-rich but describes itself as "dividing the developer community" — which signals controversy rather than standardization. Standard-setting requires uncontroversial buy-in; a polarizing reference implementation generates attention but undermines the standardization goal. An indie OSS that aims to be "the standard" in a controversial space is structurally handicapped.

4. **[Scaling, MED × MED = YELLOW]** Semantic preservation across hosts requires per-host adapters. Each host (Claude Code, Cursor, Codex, Gemini, Windsurf, OpenCode, Hermes) has distinct skill-triggering, memory-format, and protocol semantics. Maintaining adapters against continuously-evolving host APIs is a ≥4 engineer-month/year ongoing cost for each host supported. A solo or 3-person OSS team can realistically maintain 2-3 hosts well; the portable promise fails when adapters go stale.

5. **[Social, LOW × HIGH = YELLOW]** "Great Agent Platform Consolidation" dev.to narrative suggests developers are actively dropping multi-tool setups. If the community trend is toward picking one primary tool (Claude Code OR Cursor, not both), the addressable "tool-hopping" user population shrinks — the portability tool solves a problem fewer people have as time passes. This is a countervailing trend to the 2023-2025 "fragmentation" narrative.

## Probability × Impact Matrix

| # | Obstacle | Probability | Impact | Priority |
|---|----------|-------------|--------|----------|
| 1 | Governance capture by Anthropic or GitHub | High | High | RED |
| 2 | Host vendor incentives oppose portability | High | High | RED |
| 3 | Existing 82k-star project polarizes standard | Med | High | RED |
| 4 | Per-host adapter maintenance burden | Med | Med | YELLOW |
| 5 | Tool-hopping user population shrinks | Low | High | YELLOW |

## Adjacent Market / Tech Shift Threats

- **LLM-native long-term memory replaces external state**: If Claude 5 or GPT-6 ships durable native memory (not the limited current "memory" features but genuine multi-session persistence with controllable scope), the external `.agent/` folder becomes vestigial for personal state. The portability problem reduces to skill-catalog-portability, which is already covered by SKILL.md.
- **Containerization subsumes portable-folder concept**: Docker-based agent environments with pre-packed skills and memory could become the dominant portability pattern — a container image is more reliably portable than a spec-compliant folder. This shifts the "portability" primitive from directory structure to OCI image, changing the whole competitive surface.

## Open Governance Risks (REQUIRED for standard-creation candidate)

C11 explicitly aims to be a standard-setter, which triggers governance-capture analysis:

- **Anthropic capture**: Most likely scenario. Anthropic already controls SKILL.md trajectory; extending to `.agent/` is a natural expansion. The risk is that Anthropic sponsors a "community-owned" standard that is actually Anthropic-steered (common pattern in cloud-vendor-run OSS foundations — see AWS OpenSearch fork of Elasticsearch). A community project positions itself as the reference implementation but has no governance seat.
- **GitHub capture**: Second most likely. GitHub owns the substrate (git + repos + AGENTS.md hosting) and owns Copilot, giving them natural authority to publish a GitHub Spec. Benefits: credibility and distribution. Costs: standard direction becomes subject to Microsoft/GitHub business interests.
- **OpenAI capture**: Less likely near-term (they adopted SKILL.md rather than forked it, suggesting collaborative posture), but if OpenAI ships "Codex Agent Export" format it could de-facto fork the standard.
- **Community OSS retention path**: Would require convening a neutral foundation (Linux Foundation Agent WG, or a new nonprofit) with seats for at least 3 vendors + community reps — this is a 12-18 month governance-setup project that runs parallel to technical work. Without foundation-level governance, community control is a nominal status rather than a defensible one.

## Confidence Level + Falsification Condition

**Confidence**: High — governance-capture dynamics follow precedent (OpenSearch, Docker/OCI, Kubernetes/CNCF); the host-vendor economic incentive is structural.
**Falsification**: Obstacles overstated if (a) Anthropic, OpenAI, and GitHub publicly commit to neutral stewardship of `.agent/` spec within 6 months (extremely unlikely given current posture); OR (b) the indie project recruits a critical mass of early adopters such that vendor standards must track its conventions (possible but requires 10x the reach of codejunkie99/agentic-stack's current footprint).

## Inversion Check

The obstacles could be overestimated if the "Great Agent Platform Consolidation" narrative is short-lived — a counter-trend of re-fragmentation (driven by specialization: Claude for refactoring, Cursor for UI, Codex for batch jobs) could emerge by 2027, restoring the portability need. Similarly, if one host experiences a catastrophic trust event (privacy breach, usage-policy change that alienates developers), mass-migration could force portability into the center of community concern — a crisis-driven standardization dynamic that benefits existing OSS reference implementations. Additionally, the governance-capture risk assumes Anthropic/GitHub are strategic and intentional; in practice, large organizations often fail to execute on standards moves, leaving community-standards windows open longer than expected.

## Second-Order Effects

If obstacles are correctly identified, the downstream investigation priorities become: (1) Product Strategist must determine whether C11 is structured as "standard-proposal with reference implementation" (governance-heavy, requires foundation partnership) or "best-in-class tool that happens to define its own format" (tool-first, governance-later) — these are fundamentally different 12-month execution plans. (2) Technical Architect should assess cross-host adapter complexity concretely for the top 3 target hosts (Claude Code, Cursor, Codex), because maintenance burden determines sustainability without external funding. (3) Risk of governance capture suggests early engagement with Linux Foundation or similar neutral bodies — this is a strategic-relationship task distinct from technical work, and deserves its own owner (likely Willy himself via OSS foundation introductions).
