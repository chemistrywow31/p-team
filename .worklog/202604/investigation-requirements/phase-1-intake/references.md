# Phase 1 — Intake References

**Date:** 2026-04-25
**Project:** investigation-requirements
**Author:** Planning Director (single-agent fallback mode)

## User Statements

- **Today's prompt (`2026-04-25-003/prompt.md`)**: `/boss 根據需求規劃 開立出調查需求` ("Based on requirements/planning, issue/establish investigation requirements"). No upstream `input.md`. Single sentence; no explicit target domain.
- **Prior incomplete prompt (`2026-04-20-003/prompt.md`, no output.md)**: `分析出目前市場上 較缺乏 但是有市場需求的系統 以及有趣的系統 有商業價值或是適合開源的項目都需要調查 / 根據需求規劃 開立出調查需求`. The trailing instruction matches today's prompt verbatim — strong evidence today is a re-run / continuation of 2026-04-20-003.
- **Prior completed run (`2026-04-19-005/output.md`)**: Produced full p-team deliverables for "繁中 AI 實作者付費社群" with CONDITIONAL GO. Read in full.

## Pipeline / Sibling Team References

- `/Users/wow/wrk/side_proj/O-Team-Web/packages/server/data/teams/`: 38 sibling teams. Direct relevance:
  - `market-research-survey-corps/` — likely consumer (primary research)
  - `market-research-team/` — alternate consumer (desk research)
  - `analyst/`, `scout/`, `stock-research-legion-team-wide-instructions/` — secondary consumers

## Internal Project References

- `CLAUDE.md` (project root): p-team scope, Agent Teams + subagent fallback, interaction modes, web-search mandate, anti-sycophancy, confidence calibration, worklog structure.
- `.claude/rules/coordinator-cognitive-patterns.md`: classification at intake — product type / market stage / entry scenario.
- `.claude/rules/strategic-thinking-patterns.md`: Focus-as-Subtraction, 10x Test, Paranoid Scanning.
- `.claude/rules/web-search-mandate.md`: every quantitative claim cites web source with retrieval date.
- `.claude/rules/universal-analysis-discipline.md`: Inversion Check + Second-Order Effects per section.
- `.claude/rules/file-ownership.md`: Synthesizer owns `deliverables/reports/*.md`.
- `.claude/rules/stage-gate-discipline.md`: gate vocabulary.

## External / Web References

To be populated during Phase 2 research. Categories:

- Market gap identification (Jobs-to-be-Done, YC Request-for-Startups, "what's missing" lists)
- Open-source product-fit signals (GitHub trending, OSS funding rounds)
- Commercial-signal databases (Crunchbase, ProductHunt, Hacker News Show HN)
- Underserved-market scanning frameworks (a16z, Bessemer, NfX market maps)
- Funding databases for emerging categories
- Search query taxonomies for trend scanning

Retrieval date for all Phase 2 references: 2026-04-25.

## Sibling-Pipeline Implied Output Format

Two candidate consumers (no consumer prompts available in this run):

- `market-research-survey-corps/`: primary research — sample frames, instrumentation.
- `market-research-team/`: desk research — search taxonomy, source list.

Brief targets BOTH modalities so either consumer can execute against the same artifact.
