---
name: Financial Modeling
description: Build financial projections with three-scenario modeling, unit economics, and break-even analysis
benefits-from:
  - "market-sizing"
  - "technical-assessment"
  - "operations-assessment"
---

# Financial Modeling

## Purpose

Build a financial model that quantifies product viability through cost structure, revenue projections, unit economics, and break-even analysis. Produce three scenarios with explicit assumptions.

## Process

### Step 1: Gather Upstream Inputs

Collect from specialist outputs:
- **Market Analyst**: SOM (Year 1, Year 3), growth rate, pricing signals
- **Technical Architect**: Development effort (weeks × team cost), infrastructure cost estimates
- **Operations Planner**: Operational cost breakdown (fixed vs variable), team structure costs

### Step 2: Revenue Modeling

Define the revenue model:
- **Revenue streams**: Subscription, transaction fees, licensing, advertising, marketplace commission
- **Pricing tiers**: Free, basic, premium with conversion rate assumptions
- **Revenue formula**: SOM × capture rate × ARPU

Project revenue for 3 years with monthly granularity for Year 1, quarterly for Years 2-3.

### Step 3: Cost Breakdown

Categorize all costs:

| Category | Year 1 | Year 2 | Year 3 | Type |
|----------|--------|--------|--------|------|
| Development | {$} | {$} | {$} | Fixed → Variable |
| Infrastructure | {$} | {$} | {$} | Variable |
| Operations / Team | {$} | {$} | {$} | Semi-fixed |
| Marketing / CAC | {$} | {$} | {$} | Variable |
| Legal / Compliance | {$} | {$} | {$} | Fixed |

### Step 4: Unit Economics

Calculate and present:
- **CAC** (Customer Acquisition Cost): Total marketing spend / new customers acquired
- **LTV** (Lifetime Value): ARPU × gross margin × average lifespan (months)
- **LTV:CAC ratio**: Target > 3:1 for sustainable business. Flag if < 2:1
- **Payback period**: Months to recover CAC from customer revenue
- **Gross margin**: (Revenue - COGS) / Revenue

### Step 5: Three-Scenario Modeling

Build three scenarios with explicit assumption differences:

| Assumption | Conservative | Base | Optimistic |
|-----------|-------------|------|-----------|
| Market capture rate | {%} | {%} | {%} |
| Monthly churn | {%} | {%} | {%} |
| CAC | {$} | {$} | {$} |
| ARPU growth | {%/yr} | {%/yr} | {%/yr} |

Each assumption must state the basis (comparable data, industry benchmark, or estimate with confidence level).

### Step 6: Break-Even Analysis

Calculate break-even:
- **Time**: Month when cumulative revenue exceeds cumulative cost
- **Volume**: Number of paying customers at break-even
- Express for all three scenarios

### Step 7: Cash Flow and Funding

- Monthly cash flow projection (Year 1)
- Quarterly cash flow (Years 2-3)
- Maximum cash deficit (burn rate peak)
- Funding requirement = maximum cash deficit + 6-month runway buffer
- Funding stages: Pre-seed / Seed / Series A with timing and amount

### Step 8: Inversion Check

Answer: "What must be true for this to fail financially?"
- List top 3 financial kill conditions (e.g., "Fails if CAC exceeds $50")
- For each condition, assess current probability

## Output Contract

```markdown
# Financial Model: {product name}

## Revenue Model
{revenue streams, pricing, formula}

## Cost Structure
{categorized cost table, 3-year projection}

## Unit Economics
- CAC: {$} | LTV: {$} | LTV:CAC: {ratio} | Payback: {months}
- Gross Margin: {%}

## Three-Scenario Projections
{assumption table + revenue/cost/profit for each scenario}

## Break-Even
- Conservative: {month, volume}
- Base: {month, volume}
- Optimistic: {month, volume}

## Cash Flow & Funding
- Peak burn: {$/month}
- Total funding needed: {$}
- Funding timeline: {stages}

## Financial Kill Conditions
1. {condition}: probability {High/Med/Low}
```

## Examples

### Normal Case

**Input**: Market sizing SOM $18M Year 1, Technical effort 21 weeks expected, Ops team 4 FTE

**Output excerpt**:
```
Unit Economics:
- CAC: $45 (benchmark: fintech avg $35-65, source: ProfitWell 2025)
- LTV: $210 (ARPU $8.99/mo × 70% margin × 33 months avg lifespan)
- LTV:CAC: 4.7:1 — Healthy
- Payback: 7.2 months

Break-Even (Base): Month 18, 12,400 paying customers
Funding Needed: $2.1M (Seed round, Month 1-14 cash deficit + 6-month buffer)
```

### Edge Case (valid but unusual: hardware + service hybrid with two cost curves)

**Input**: A hardware device sold once plus a recurring subscription service, SOM split across two revenue streams.

**Handling**: Model the two streams separately — a per-unit COGS curve for hardware (variable, margin-compressing at low volume) and a recurring-margin curve for the service. Do not blend them into one ARPU; break-even fires only when BOTH streams clear their own cost floors.

**Output excerpt**:
```
Revenue: hardware $299 one-time (32% gross margin at launch volume, rising to 51% at 10x)
         + service $12/mo (81% gross margin).
Unit Economics (blended): LTV $684 = $95 hardware margin + $589 service margin over 41 mo.
Break-Even: Month 26 — hardware alone never clears fixed tooling cost until 8,200 units;
the service stream carries profitability. Kill condition: hardware margin stays <20% at 10x.
```

### Rejection/Failure Case (insufficient input: no upstream SOM or cost data)

**Input**: Coordinator dispatches financial modeling before Market Analyst and Operations Planner have produced SOM and cost breakdown.

**Handling**: Do not invent a market size or cost figures to produce a model. Every projection traces to an upstream number; without them, stop.

**Output excerpt**:
```
Revenue model requires SOM (Year 1, Year 3) — not yet produced by Market Analyst.
Cost structure requires the operational cost breakdown — not yet produced by Operations Planner.
STATUS: NEEDS_CONTEXT — need market-analysis.md (SOM figures) and operations-plan.md
(fixed/variable cost table) before any revenue or break-even projection is defensible.
```
