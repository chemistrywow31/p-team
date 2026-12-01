# Phase 3 Wave 2 — Technical Architect Decisions

## D1. OS-C Verdict Per Candidate

Each verdict references the Technical Architect analysis in the corresponding `c{id}-*.md` file. Verdicts use three states: PASS (contributor productive in ≤1 week), BORDERLINE (≤1 week possible with caveats), FAIL (specific blocker identified).

| Candidate | Verdict | Rationale (one-line) | Evidence (F-ref) |
|---|---|---|---|
| C1 Skill Debugger | PASS | Node/TS + Python; 5-step install; existing cc-plugin-eval substrate | F1, c1-skill-debugger.md |
| C3 Skill Test Harness | PASS | Vitest-compatible framework; Node/TS + Python bridge | F1, c3-skill-test-harness.md |
| C7 Paper Replication | PASS (BORDERLINE for compute) | Env install trivial but meaningful contribution requires $20-200 eval budget; subset-mode mitigates | F1, c7-paper-replication-agent.md |
| C11 Portable Agent Folder | PASS | Pure spec + templating; no special infra | F1, c11-portable-agent-folder.md |
| C2 Cross-Agent Skill Compiler | PASS | Markdown/YAML parsing + LLM-assist; standard toolchain | F1, c2-cross-agent-skill-compiler.md |
| C19 Archivist | PASS | Tauri/Electron + Python backend; multimodal LLM APIs | F1, c19-archivist.md |
| C24 Paper2Code | PASS | Python + desktop shell; Nougat + Anthropic SDK | F1, c24-paper2code.md |
| C35 Code Archaeology | PASS (BORDERLINE for validation) | OSS setup trivial; realistic testing requires legal access to legacy codebases | F1, c35-code-archaeology.md |
| C20 Composer Copilot | BORDERLINE | C++/JUCE onboarding ≥2-4 weeks for general OSS contributors; PASS for C++/audio specialists | F1, F7, c20-composer-copilot.md |
| C5 Agent Supply Chain Scanner | PASS | Python + SBOM + OpenLLMetry primitives; standard security engineering | F1, c5-agent-supply-chain-scanner.md |
| C31 NPC Middleware | BORDERLINE | Single-engine contribution PASS; full cross-engine middleware requires 3+ maintainers | F1, F7, c31-npc-middleware.md |

**Distribution**: 8 PASS, 3 BORDERLINE, 0 FAIL, 0 TECHNICAL BLOCKER.

**Alternatives rejected**:
- Assigning FAIL to C20 or C31: the candidates are implementable for contributors with specialist backgrounds; the ≤1-week criterion is soft, and BORDERLINE with documented mitigation is more honest than a binary FAIL.
- Assigning TECHNICAL BLOCKER to any candidate: no candidate has a fundamental blocker (legal, physical impossibility, or frontier capability that does not exist).

## D2. Model Dependency Tag Assignments

Each tag is derived from whether the load-bearing use case degrades acceptably on open models.

| Candidate | Tag | Decision Rationale |
|---|---|---|
| C1 | Open-capable with degradation | Claude's trigger algorithm is the object of study — open models just as viable as observers |
| C3 | Open-capable with degradation | Skill runtime being tested (not harness itself) drives frontier dependency |
| C7 | Closed-only for competitive performance | Long-horizon tool-use <25% frontier; open collapses after ~5 steps |
| C11 | N/A non-LLM | Spec + schema + adapters; LLM only for optional migration assistance |
| C2 | Open-capable with degradation | Description translation tolerates Gemma/Phi quality for simple skills |
| C19 | Open-capable with significant degradation | Historical-script vision: frontier 5-7% CER vs open 12-18% CER |
| C24 | Open-capable with degradation | Scaffold generation: frontier substantially better for complex architectures |
| C35 | Closed-only for quality-competitive performance | 1M+ effective context needed for legacy codebases; open models saturate below threshold |
| C20 | Open-capable with degradation | Musical-theory structured output: frontier more reliable but open usable |
| C5 | N/A non-LLM | Static + runtime security analysis; LLM only for optional "explain this" feature |
| C31 | Open-capable with degradation (local-first viable) | Gameplay-privacy + offline requirements make local small-model first-class |

**Evidence**: Per-candidate Model Dependency Tag sections; arXiv 2411.03340 (HTR CER); arXiv 2504.01848 (PaperBench); F6 frontier-capability analysis.

**Alternatives rejected**: Tagging C31 as "Closed-only" because Inworld's commercial product uses frontier models — rejected because the academic Gemma3NPC demonstrates local-first viability for role-play dialogue specifically, where frontier advantage is narrower than general reasoning.

## D3. Architecture Approach Per Candidate — At Least Two Options Evaluated

For each candidate the per-file Architectural Proposal sketches a single final recommendation, but the analysis sections implicitly evaluated 2-3 alternatives per candidate. Documented here in summary:

| Candidate | Recommended | Alternatives Considered |
|---|---|---|
| C1 | TS CLI + counterfactual rewrite | (a) local proxy + prompt-injection probe — rejected (API ToS risk); (b) wait for Anthropic `trigger_reason` API — rejected (unbounded wait) |
| C3 | Vitest-compatible + assertion layer | (a) YAML-config like MLflow — rejected (UX friction); (b) Python pytest fork — rejected (ecosystem reach smaller than JS) |
| C7 | Multi-stage pipeline + sandboxing + budget cap | (a) build on HKUDS/DeepCode fork — rejected (licensing + differentiation); (b) Sakana-style tree search — rejected (compute-prohibitive for indie) |
| C11 | Co-opt agentsmd + `.agents/manifest.yaml` extension | (a) ground-up new spec — rejected (duplicates agentsfolder effort); (b) pure reference impl without spec — rejected (misses standard-setting motivation) |
| C2 | Canonical YAML + template emit + LLM-assist | (a) pure templating no LLM — rejected (quality ceiling); (b) LLM-only no templates — rejected (non-deterministic per-build) |
| C19 | Tauri desktop + multimodal BYOK + TEI export | (a) Electron — rejected (binary size); (b) web-app only — rejected (privacy mismatch for archivists) |
| C24 | Tauri + Nougat + notebook export | (a) VS Code extension — feasible but narrower reach; (b) Jupyter-server extension — viable v2 |
| C35 | Rust/Python + Tree-sitter multi-grammar + hierarchical LLM | (a) LLM-only ingestion (no parser) — rejected (fails beyond 1M LOC); (b) graph-DB-first (Neo4j) — rejected (operator burden) |
| C20 | JUCE 8 + async LLM + lock-free MIDI buffer | (a) standalone app not plugin — rejected (doesn't fit DAW workflow); (b) CLAP-only — feasible but VST3/AU market share sacrifice |
| C5 | 3-layer (SBOM + artifact + runtime) + policy-as-code | (a) SBOM-only extending Snyk — rejected (absorbed by incumbent); (b) ML anomaly only — rejected (baseline-definition problem) |
| C31 | Rust core + thin per-engine adapters | (a) C++ core — rejected (FFI complexity for Unity C#); (b) Python core — rejected (runtime packaging hell in Unity/Unreal) |

**Evidence**: Per-candidate Architectural Proposal sections + Technical Difficulty Assessment discussions.

## D4. Cross-Candidate Architectural Synergies Identified

Three compositional bundles emerge from the technical analysis:

1. **Skill-Quality Toolchain**: C1 (debugger) + C3 (test harness) + C2 (compiler) share SKILL.md as primary substrate; share OpenLLMetry instrumentation; share headless Claude Code invocation pattern. Author shipping 2+ of these gains ~30% code reuse + unified developer story.
2. **Scientific Reproduction Stack**: C7 (replication) + C24 (paper2code) share Nougat ingestion, sandboxing primitives, replication-report schema. Two-tier product architecture (daily-use scaffold vs institutional replication).
3. **Portable Infrastructure**: C11 (`.agent/` folder) as storage substrate for C1 diagnostics, C3 test results, C5 security policies, C31 NPC state. The standard-setting value is amplified by immediate consumer projects.

**Alternatives rejected**: treating each candidate as independent — rejected because the shared substrates create material effort reductions and portfolio-level defensibility.

**Evidence**: F5 architectural synergies summary; Second-Order Effects sections per candidate.

## D5. No Candidate Flagged TECHNICAL BLOCKER

Decision: All 11 candidates are technically feasible for the intended scope (S2 scale: 3-10 people, 12-24mo to PMF).

Rationale: Even candidates with BORDERLINE OS-C verdicts (C7 compute, C35 data access, C20 contributor pool, C31 multi-engine) have documented mitigations (subset-mode benchmarks, synthetic-data testing, specialist-contributor documentation, single-engine-first sequencing). No candidate requires a capability that does not exist in 2026-Q2.

**Alternatives rejected**: Flagging C31 TECHNICAL BLOCKER for cross-engine complexity — rejected because single-engine MVP is viable and incremental adapter addition is tractable; the "middleware" branding is a differentiation claim rather than a v1 gating requirement.

**Evidence**: F1 OS-C distribution table; per-candidate Technical Difficulty + Architectural Proposal sections demonstrating viable implementation path for each.

## D6. Build-vs-Buy Summary

For each candidate, major components were assessed as build (author implements) vs buy (reuse OSS or commercial substrate). Full per-candidate tables inline in each c{id}-*.md file; summary here:

- **Broadly buy-heavy** (>60% buy): C11 (agentsfolder/AGENTS.md specs), C5 (OpenSSF Scorecard + Sigstore + Dep-Track), C19 (Transcription Pearl patterns + Tauri)
- **Balanced** (40-60% buy): C1, C3, C2, C24, C35, C20
- **Build-heavy** (>60% build): C7 (sandboxing + agent orchestration + rubric grading have limited reusable substrates), C31 (Rust core + per-engine adapters are bespoke)

No candidate is >80% build — all benefit from substantial OSS substrate reuse.

Evidence: Per-candidate Existing Implementation Inventory + Architectural Proposal sections.
