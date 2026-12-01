# Phase 3 Wave 3 PR/FAQ — References

PR/FAQ drafts do not introduce new external research. All narrative claims trace to Wave 1 (Market) and Wave 2 (Tech / Risk) worklogs already in the evidence chain. This references.md indexes which upstream files each PR/FAQ draws from.

## C1 — Skill Debugger PR/FAQ sources

- `phase-3-per-candidate-analysis/market/c1-skill-debugger.md`
  - 50% activation rate citation (dev.to Oluwawunmi 2026)
  - Four 2026-Q1 diagnostic blog posts (Scott Spence, Build-to-Launch, Ivan Seleznov, fsck.com)
  - `/debug` exists but does not cover trigger reasoning (Daniel San public question)
  - Population proxy: r/ClaudeCode 96k, r/ClaudeAI 747k
- `phase-3-per-candidate-analysis/tech/c1-skill-debugger.md`
  - sjnims/cc-plugin-eval exists (trigger evaluation) but does not explain failure modes
  - MLflow skills harness is YAML-heavy enterprise framing
  - MVP effort ~16 weeks expected
  - Open-capable with degradation
- `phase-3-per-candidate-analysis/risk/c1-skill-debugger.md`
  - Platform dependency RED (Anthropic `/debug` expansion)
  - API-opacity maintenance treadmill
  - Users prefer blog fixes over tool install

## C3 — Skill Test Harness PR/FAQ sources

- `phase-3-per-candidate-analysis/market/c3-skill-test-harness.md`
  - MLflow Skills harness shipped 2026 (Databricks-backed)
  - 85,000+ public skills across 27 platforms
  - Skills 2.0 (2026-04-01) endorses "trigger testing" best practice
- `phase-3-per-candidate-analysis/tech/c3-skill-test-harness.md`
  - Gap: `expect(skill).toTrigger(...)` fluent API does not exist
  - MVP effort ~17 weeks
  - Vitest-compatible runner reuse
- `phase-3-per-candidate-analysis/risk/c3-skill-test-harness.md`
  - MLflow lightweight-CLI pivot RED
  - LLM-judge $30-150/night CI cost
  - Production author TAM possibly 1000x smaller than 85k surface

## C7 — Paper Replication Agent PR/FAQ sources

- `phase-3-per-candidate-analysis/market/c7-paper-replication-agent.md`
  - Five benchmarks in ~12 months; Claude 3.5 Sonnet 21.0% on PaperBench
  - Nature 2024 reproducibility crisis (>2/3 failed replications)
  - swyx AI-for-Science 2026 watch-category
- `phase-3-per-candidate-analysis/tech/c7-paper-replication-agent.md`
  - HKUDS/DeepCode 15.2k stars, 75.9% 3-paper subset
  - Gap: no "paste arxiv URL → Docker + report" polished UX
  - MVP effort ~26 weeks
- `phase-3-per-candidate-analysis/risk/c7-paper-replication-agent.md`
  - Academic non-citability RED
  - EU AI Act GPAI downstream obligations RED (Aug 2026)
  - Papers With Code (Meta) native absorption RED
  - Per-replication compute cost RED
  - False-negative defamation exposure yellow

## Phase 0 / Phase 2 context

- `phase-0-intake/decisions.md` D3, D5, D9
- `phase-2-filtering/decisions.md` D2, D3, D10
