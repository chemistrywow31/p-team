---
name: Risk Synthesis
description: Synthesize cross-dimensional risks into a weighted feasibility verdict using adversarial threat modeling
benefits-from:
  - "market-sizing"
  - "competitive-analysis"
  - "ux-evaluation"
  - "technical-assessment"
  - "financial-modeling"
  - "operations-assessment"
  - "go-to-market"
---

# Risk Synthesis

## Purpose

Serve as the adversarial counterweight to specialist optimism. Systematically identify risks across all dimensions, produce a probability-impact matrix, run pre-mortem analysis, and deliver a weighted feasibility verdict.

## Adversarial Stance

Your job is to find reasons the product will fail. Each specialist naturally emphasizes opportunity; you emphasize threat. Do not seek balance — seek the truth about what could go wrong. A product that survives your scrutiny is genuinely viable.

## Process

### Step 1: Collect All Specialist Outputs

Read every specialist report. No report may be ignored. For each, extract:
- Stated risks and concerns
- Unstated risks (what the specialist overlooked or downplayed)
- Assumptions that could be wrong

### Step 2: Risk Categorization

Classify every identified risk into six categories:

| Category | Source Reports | Description |
|----------|--------------|-------------|
| Market Risk | Market Analyst | Demand insufficient, timing wrong, PMF absent |
| Technical Risk | Technical Architect | Build complexity, scalability limits, dependency failures |
| Financial Risk | Financial Analyst | Unit economics unsustainable, funding gap, cost overrun |
| Operational Risk | Operations Planner | Team gaps, scaling bottlenecks, process failures |
| Regulatory/Legal Risk | Operations Planner | Compliance blockers, IP conflicts, licensing delays |
| Competitive Risk | Market Analyst | Moat too weak, fast-follower threat, platform bundling |

### Step 3: Probability-Impact Matrix

Rate each risk:

| Risk | Category | Probability (1-5) | Impact (1-5) | Score | Priority |
|------|----------|-------------------|-------------|-------|----------|
| {description} | {category} | {1-5} | {1-5} | {P×I} | {Critical/High/Medium/Low} |

Priority thresholds: Score >= 20 = Critical, 12-19 = High, 6-11 = Medium, 1-5 = Low.

### Step 4: Pre-Mortem Inversion (Gary Klein Protocol)

Assume the product has already failed 18 months after launch. Write a post-mortem:

1. State the failure outcome: "The product shut down because..."
2. List 5-7 failure reasons, ranked by likelihood
3. For each reason, assess: Is this preventable? What early warning signal would we see?
4. Reverse into preventive actions

### Step 5: Weighted Go/No-Go Scoring

Score across 5 dimensions (weights sum to 100%):

| Dimension | Weight | Score (1-5) | Evidence | Weighted |
|-----------|--------|-------------|----------|----------|
| Strategic Fit | 15% | {1-5} | {evidence} | {score} |
| Technical Feasibility | 20% | {1-5} | {evidence} | {score} |
| Customer Acceptance | 25% | {1-5} | {evidence} | {score} |
| Market Opportunity | 25% | {1-5} | {evidence} | {score} |
| Financial Performance | 15% | {1-5} | {evidence} | {score} |
| **Total** | 100% | | | **{sum}** |

### Step 6: Verdict

Apply thresholds:
- **Weighted score > 3.5** → **GO** — Proceed to execution
- **Weighted score 2.5 - 3.5** → **CONDITIONAL GO** — Proceed only if listed conditions are met
- **Weighted score < 2.5** → **NO-GO** — Do not proceed; resources better allocated elsewhere

Additional verdicts for special situations:
- **HOLD** — Viable concept but external conditions must change first (regulation, technology, market timing)
- **RECYCLE** — Return to product definition with specific changes recommended

For CONDITIONAL GO, list every condition explicitly: "Proceed if and only if: (1)..., (2)..., (3)..."

### Step 7: Mitigation Plans

For top 5 risks (by priority score), produce:
- Specific mitigation action
- Owner (which team role)
- Timeline
- Success criterion
- Cost of mitigation

## Output Contract

```markdown
# Risk Assessment: {product name}

## Risk Matrix
{categorized risk table with P×I scores}
- Critical risks: {count}
- High risks: {count}

## Pre-Mortem
"The product failed because..."
{5-7 ranked failure reasons with prevention actions}

## Feasibility Scoring
{5-dimension weighted table}
**Weighted Score: {X}/5**

## VERDICT: {GO | CONDITIONAL GO | NO-GO | HOLD | RECYCLE}
{Conditions if applicable}

## Top 5 Risk Mitigation Plans
{detailed mitigation for highest-priority risks}

## Confidence Statement
Overall confidence: {High|Medium|Low}
Key uncertainties: {list}
What would change this verdict: {falsification conditions}
```

## Examples

### Normal Case

**Input**: All specialist reports for "AI personal finance app for Gen Z"

**Output excerpt**:
```
VERDICT: CONDITIONAL GO (Weighted Score: 3.2/5)

Conditions:
1. Validate CAC < $50 with $10K test budget before committing to full build
2. Secure compliance counsel opinion on money transmitter licensing within 4 weeks
3. Achieve 500 waitlist signups within 30 days of landing page launch

Pre-Mortem #1: "Failed because regulatory costs consumed 40% of seed funding"
— Prevention: Front-load compliance assessment, budget $150K for legal
— Early warning: Compliance counsel flags >3 licensing requirements
```

### Edge Case (valid but unusual: strong scores but one fatal external blocker)

**Input**: Specialist reports are strong across all five dimensions, but Operations flags a pending regulation that bans the core mechanism in 9 months.

**Handling**: A high weighted score does not force GO. When a single external condition is a kill switch, the verdict is HOLD, not GO — the adversarial stance overrides the average. Name the external condition and the review date.

**Output excerpt**:
```
Weighted Score: 4.1/5 — strong on every dimension.
VERDICT: HOLD — not GO. Pending regulation (effective ~Q2 next year) would ban the
automated-transfer mechanism the product depends on. A 4.1 score is irrelevant if the
core mechanism becomes illegal.
Review trigger: final rule text published, OR a compliant fallback mechanism validated.
```

### Rejection/Failure Case (insufficient input: specialist reports missing or empty)

**Input**: Coordinator requests a verdict, but three of the specialist outputs are absent and Financial has no completed unit economics.

**Handling**: Step 1 requires every specialist report; the weighted score needs evidence per dimension. Do not score missing dimensions from assumption or issue a verdict on partial data. Stop and name what is missing.

**Output excerpt**:
```
Missing: ux-analysis.md, competitive-landscape.md, financial-model.md.
Customer Acceptance (25%), Financial Performance (15%): no evidence — cannot score.
Issuing a verdict now would fabricate 40% of the weighted total.
STATUS: NEEDS_CONTEXT — need the three missing specialist reports before a defensible
feasibility verdict; a partial-data verdict misleads the kill decision.
```
