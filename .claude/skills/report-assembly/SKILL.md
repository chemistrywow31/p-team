---
name: Report Assembly
description: Assemble specialist outputs into three audience-modular report variants with narrative coherence
benefits-from:
  - "product-discovery"
  - "market-sizing"
  - "competitive-analysis"
  - "ux-evaluation"
  - "technical-assessment"
  - "financial-modeling"
  - "operations-assessment"
  - "go-to-market"
  - "risk-synthesis"
---

# Report Assembly

## Purpose

Transform specialist analysis outputs into audience-appropriate deliverables. Produce three report variants from the same underlying analysis, each tailored in tone, depth, and focus. Ensure narrative coherence across all sections.

## Process

### Step 1: Collect All Specialist Outputs

Gather and verify:
- Product Definition + Future Roadmap (Product Strategist)
- Market Analysis (Market Analyst)
- Competitive Landscape (Market Analyst)
- UX Analysis (UX Strategist)
- Technical Feasibility (Technical Architect)
- Financial Model (Financial Analyst)
- Operations Plan (Operations Planner)
- Go-to-Market Plan (Marketing Strategist)
- Risk Assessment + Verdict (Risk Analyst)

Flag any missing outputs to coordinator before proceeding.

### Step 2: Narrative Coherence Check

Before writing any report, verify cross-section consistency:
- Market sizing figures match those used in financial projections
- Technical effort estimates align with financial cost breakdown
- Competitive analysis conclusions align with moat claims in strategy sections
- Timeline in roadmap matches effort estimates

Document every inconsistency found and resolve by referencing the source specialist's data.

### Step 3: Decision-Maker Report (1-3 Pages)

**Audience**: Founders, CEOs, board members who need a go/no-go answer.
**Tone**: Direct, executive, numbers-focused.

Structure:
1. **Verdict** (first line): GO / CONDITIONAL GO / NO-GO with confidence level
2. **One-paragraph product summary**: What it is, who it serves, why now
3. **Key metrics table**: TAM, SOM, CAC, LTV, break-even, funding needed
4. **Top 3 risks** with severity ratings
5. **Conditions** (if conditional): numbered list of must-meet criteria
6. **Recommended next action**: specific, actionable, time-bound

### Step 4: Investor Report (10-20 Pages)

**Audience**: VCs, angels, institutional investors who need the story and the numbers.
**Tone**: Persuasive but honest, data-rich, forward-looking.

Structure:
1. **Executive summary** (1 page): problem, solution, market, traction potential, ask
2. **Market opportunity**: TAM/SAM/SOM, growth trajectory, timing rationale
3. **Product and UX**: value proposition, differentiation, user experience summary
4. **Competitive landscape**: positioning map, moat assessment, competitive response forecast
5. **Business model**: revenue streams, unit economics, 3-scenario projections
6. **Go-to-market**: channel strategy, early adopter plan, growth model
7. **Team and operations**: team plan, scaling strategy, key hires
8. **Financial projections**: 3-year P&L, cash flow, funding requirements
9. **Risk analysis**: top risks with mitigation plans
10. **The ask**: funding amount, use of funds, milestones to next round

### Step 5: Execution Report (20-50 Pages)

**Audience**: Engineering leads, product managers, project managers who need to build it.
**Tone**: Technical, precise, action-oriented.

Structure:
1. **PRD section**: Problem statement, user stories, feature requirements (must-have vs nice-to-have), out of scope
2. **Technical architecture**: recommended architecture, technology stack, system diagram
3. **Build plan**: task breakdown with dependencies, effort estimates per component
4. **Timeline**: phased delivery with milestones (MVP, Beta, Launch)
5. **Resource allocation**: team assignments, hire timing, budget per phase
6. **Technical risk register**: risks, mitigations, owners
7. **Operations setup**: infrastructure, CI/CD, monitoring, support model
8. **Regulatory checklist**: compliance items with deadlines
9. **Success criteria**: measurable KPIs for each phase
10. **Dependencies**: external APIs, vendors, partnerships needed

### Step 6: Project Specification Document

Standalone document combining the execution-relevant sections into a deployable project spec:
- Scope definition (from Product Definition)
- Requirements (from PRD section)
- Architecture (from Technical Feasibility)
- Timeline and milestones
- Budget and resource plan
- Risk register

### Step 7: Bilingual Handling (When Required)

When the user selects bilingual output:
- Produce each report in the primary language first
- Translate to the secondary language with cultural adaptation (not literal translation)
- Verify key figures and data points match between versions
- Technical terms may remain in English with local-language explanation

## Output Contract

Produce these files:
1. `deliverables/reports/decision-maker.md` — 1-3 pages
2. `deliverables/reports/investor.md` — 10-20 pages
3. `deliverables/reports/execution.md` — 20-50 pages
4. `deliverables/project-specification.md` — standalone project spec

Every claim in every report must trace to a specific specialist output section.

## Examples

### Normal Case

**Input**: All specialist outputs for "AI personal finance app"

**Decision-maker report excerpt**:
```
VERDICT: CONDITIONAL GO (Confidence: Medium)

| Metric | Value |
|--------|-------|
| TAM | $12.1B |
| SOM Year 1 | $18M |
| CAC | $38 |
| LTV:CAC | 4.7:1 |
| Break-even | Month 18 |
| Funding needed | $2.1M |

Top Risks:
1. Regulatory (HIGH) — Money transmitter licensing uncertain
2. Competitive (HIGH) — Chime/Cash App can copy within 12 months
3. Retention (MEDIUM) — Gen Z switching costs are near-zero

Next Action: Allocate $10K for CAC validation test within 2 weeks.
```

### Edge Case (valid but unusual: cross-section contradiction found during coherence check)

**Input**: All specialist outputs, but Market Analysis states TAM $5B while the Financial Model built projections on TAM $8B.

**Handling**: Step 2 makes narrative coherence a hard gate. Do not average the two or pick one silently. Halt assembly, cite both source sections, and route the contradiction back through the coordinator to the owning specialists before any report variant is written.

**Output excerpt**:
```
Coherence check FAILED before drafting.
Contradiction: market-analysis.md §Sizing uses TAM $5B; financial-model.md §Revenue
uses TAM $8B. These cannot both be true; the discrepancy flows into every variant.
STATUS: BLOCKED — cannot assemble coherent reports. Coordinator must have Market Analyst
and Financial Analyst reconcile TAM before assembly resumes. No variant produced.
```

### Rejection/Failure Case (insufficient input: required specialist outputs missing)

**Input**: Coordinator dispatches assembly, but the Risk Assessment (verdict) and Financial Model are not yet in `deliverables/`.

**Handling**: The decision-maker report leads with the verdict and the metrics table; both come from missing outputs. Do not synthesize a verdict or invent metrics. Flag the missing outputs per Step 1 and stop.

**Output excerpt**:
```
Missing required inputs: risk-assessment.md (verdict) and financial-model.md.
The decision-maker verdict line and the metrics table have no source.
STATUS: NEEDS_CONTEXT — need risk-assessment.md and financial-model.md before any
report variant can be assembled; producing a verdict without them would fabricate the answer.
```
