# Phase 3 Wave 2 — Technical Architect Findings (Cross-Candidate Patterns)

## F1. OS-C Feasibility Distribution Across 11 Candidates

| Candidate | OS-C Verdict | Primary Blocker (if any) |
|---|---|---|
| C1 Skill Debugger | PASS | — |
| C3 Skill Test Harness | PASS | — |
| C7 Paper Replication | PASS (BORDERLINE for compute) | Benchmarks require $20-200 per full eval; subset-mode mitigates |
| C11 Portable Agent Folder | PASS | — |
| C2 Cross-Agent Skill Compiler | PASS | — |
| C19 Archivist | PASS | — |
| C24 Paper2Code | PASS | — |
| C35 Code Archaeology | PASS (BORDERLINE for validation) | Legal access to real legacy codebases limits contributor testing |
| C20 Composer Copilot | BORDERLINE | C++/JUCE expertise required; contributor-pool mismatch with typical OSS devs |
| C5 Agent Supply Chain Scanner | PASS | — |
| C31 NPC Middleware | BORDERLINE | Multi-engine expertise rare; single-engine contributor PASS, full middleware requires 3+ maintainers |

**Distribution**: 8 PASS, 0 FAIL, 3 BORDERLINE (C7 compute, C35 data access, C20 C++ skill, C31 multi-engine). No candidate is TECHNICAL BLOCKER fully infeasible.

Evidence: Per-candidate OS-C Feasibility Verification sections in c{id}-{shortname}.md files.

## F2. Model Dependency Distribution

| Candidate | Model Tag | Load-Bearing Frontier Capability |
|---|---|---|
| C1 | Open-capable with degradation | Claude's trigger algorithm (object of study) |
| C3 | Open-capable with degradation | Skill runtime being tested |
| C7 | Closed-only for competitive performance | Long-horizon tool-use with sustained context |
| C11 | N/A non-LLM at core | — |
| C2 | Open-capable with degradation | Meta-reasoning about host interpretation |
| C19 | Open-capable with significant degradation | Vision on degraded/unusual scripts |
| C24 | Open-capable with degradation | Multi-step reasoning over paper structure |
| C35 | Closed-only for quality-competitive performance | 1M+ effective context with needle-in-haystack |
| C20 | Open-capable with degradation | Musical-theory structured output reliability |
| C5 | N/A non-LLM core | — |
| C31 | Open-capable with degradation (genuinely local-first viable) | Persona consistency over long dialogue histories |

**Distribution**: 2 Closed-only (C7, C35 — both require frontier long-context/long-horizon), 2 N/A (C11, C5 — non-LLM core), 7 Open-capable-with-degradation. C31 is the only candidate where local-first is first-class rather than fallback, driven by gameplay-privacy/offline requirements.

Evidence: Per-candidate Model Dependency Tag sections.

## F3. Effort Estimate Range Cross-Candidate Summary

All estimates in weeks (optimistic / expected / pessimistic, internal estimate — no external source):

| Candidate | Optimistic | Expected | Pessimistic |
|---|---|---|---|
| C1 | 9 | 16 | 27 |
| C3 | 10 | 17 | 29 |
| C7 | 15 | 26 | 42 |
| C11 | 9 | 16 | 28 |
| C2 | 9 | 16 | 28 |
| C19 | 12 | 21 | 35 |
| C24 | 11 | 20 | 33 |
| C35 | 14 | 26 | 44 |
| C20 | 13 | 24 | 41 |
| C5 | 10 | 17 | 30 |
| C31 (3-engine) | 18 | 32 | 55 |

**Pattern**: Skill-ecosystem tools (C1, C3, C2, C5) cluster at ~16-17 weeks expected — all share same engineering substrate (TypeScript/Python CLI + LLM SDK). Scientific tools (C7, C24) at ~20-26 weeks — driven by sandboxing + pipeline orchestration. Cross-domain cross-engine (C35, C31) at ~26-32 weeks — driven by domain parser breadth (C35) or multi-engine coverage (C31). C19 (desktop + vision + archivist exports) is the cheapest cross-domain at ~21 weeks because substrates (Tauri, multimodal LLM, TEI export) are mature.

Evidence: Per-candidate Technical Difficulty Assessment → Estimated MVP effort ranges.

## F4. Existing-Player Fragmentation Pattern

Three archetypes emerged across the 11 candidates:

1. **Empty or near-empty (no incumbent)**: C2 (compiler), C5 (agent supply chain scanner) — no OSS attempt; genuine first-mover window.
2. **Fragmented pre-incumbent landscape**: C1, C3, C7, C11, C31 — multiple thin/adjacent OSS exist but none has consolidated. sjnims/cc-plugin-eval, MLflow skills, HKUDS/DeepCode, agentic-stack, LLMUnity are all ≤2 years old and not dominant.
3. **Strong commercial incumbent + OSS wedge**: C19 (Transkribus cooperative), C20 (MIDI Agent closed), C35 (IBM Watsonx/Kodesage closed), C24 (HKUDS/DeepCode at 15.2k stars) — incumbents exist but OSS wedge remains viable.

No candidate has a dominant OSS player that would trigger N-4 cut in retrospect. The Phase 1 "no known attempt" claims were validated with updated searches for all 11 candidates on 2026-04-21.

Evidence: Per-candidate Existing Implementation Inventory tables.

## F5. Architectural Synergies Across Portfolio

Cross-candidate shared infrastructure identified:

- **Skill-quality toolchain (C1 + C3 + C2)**: all three operate on SKILL.md, share trace format, could share a single CI pipeline. One author shipping all three creates a unified developer story.
- **Scientific pipeline (C7 + C24)**: share paper-ingestion (Nougat/LaTeX), code-scaffold generation, and replication-report schema. C24 as "fast scaffold for daily use" + C7 as "deep replication for review" is a two-tier architecture with shared backend.
- **Portable state (C11) as universal storage substrate**: C1 diagnostics, C3 test results, C5 security policies, and C31 NPC state can all live under `.agent/` with standardized schemas.
- **Sandboxing primitives (C7 → C1/C3/C31)**: gVisor/Docker execution patterns developed for paper replication transfer directly to skill testing and NPC inference isolation.
- **OpenLLMetry instrumentation (C1 + C3 + C5)**: all three benefit from GenAI trace capture; reusing a single instrumentation layer reduces per-tool cost.

Highest-leverage synergy: C1 + C3 + C11 form a complete "skill quality + portability" stack; one author shipping all three creates ecosystem-infrastructure positioning impossible for any single-candidate effort.

Evidence: Second-Order Effects sections across candidates + cross-reference through common substrates (Anthropic SDK, OpenLLMetry, Tree-sitter, llama.cpp, Rust core with adapters).

## F6. Frontier Capability Dependencies

Four load-bearing capabilities drive Closed-only or heavy-degradation tags:

1. **Long-horizon tool-use (>20 min sustained orchestration)** — C7. Open models collapse after ~5 steps.
2. **1M+ effective context** — C35. Legacy codebases (COBOL banking systems) are 10-100M lines.
3. **Multi-bar musical structured output** — C20 (mild). Frontier substantially better; open sufficient for basic.
4. **Historical-script vision OCR** — C19 (significant). Frontier at 5-7% CER; open at 12-18% CER.

For the broader "open equivalent" question: capabilities 1 and 2 are the true frontier-only cliffs; 3 and 4 are gradient not cliff.

Evidence: arXiv 2411.03340 HTR CER comparison; arXiv 2504.01848 PaperBench 21% frontier score; arXiv 2510.24591 ReplicationBench <20%.

## F7. Contributor-Pool Mismatch Risk

Two candidates have contributor-pool mismatch with typical OSS developer backgrounds:

- **C20 Composer Copilot**: JUCE / C++ / DSP audio programming is a specialized skill intersection. Typical TypeScript/Python OSS contributor faces 2-4 week onboarding before productive contribution.
- **C31 NPC Middleware**: Multi-engine (Unity C#, Unreal C++, Godot GDScript) expertise is rare. Single-engine contribution is tractable but full cross-engine middleware realistically requires a multi-maintainer team.

Recommendation: both candidates should document "how to contribute to just one engine / one layer" as separate onboarding paths.

Evidence: C20 and C31 OS-C Feasibility Verification + Technical Difficulty Assessment.
