---
name: Operations Assessment
description: Assess operational feasibility including team structure, scaling strategy, and regulatory compliance
benefits-from:
  - "technical-assessment"
  - "market-sizing"
---

# Operations Assessment

## Purpose

Evaluate whether the product can be operated sustainably at target scale. Assess team needs, regulatory compliance, supply chain (hardware), service delivery (services), and long-term operational viability.

## Process

### Step 1: PESTLE Analysis

Scan the macro-environment across six dimensions:

| Dimension | Factor | Impact on Product | Severity |
|-----------|--------|-------------------|----------|
| **Political** | Government policy, trade restrictions, subsidies | {impact} | {H/M/L} |
| **Economic** | Interest rates, inflation, consumer spending trends | {impact} | {H/M/L} |
| **Social** | Demographics, cultural trends, lifestyle changes | {impact} | {H/M/L} |
| **Technological** | Emerging tech, platform shifts, infrastructure changes | {impact} | {H/M/L} |
| **Legal** | Regulations, compliance, IP, data protection, labor law | {impact} | {H/M/L} |
| **Environmental** | Sustainability, carbon footprint, circular economy, ESG | {impact} | {H/M/L} |

### Step 2: Legal/Regulatory Assessment

When Product Strategist flags regulatory complexity HIGH, prioritize this step.

Document:
- **Compliance requirements**: What regulations apply? (GDPR, HIPAA, PCI-DSS, SEC, etc.)
- **Licensing**: What permits or licenses are required?
- **IP considerations**: Patent landscape, trademark conflicts, open-source licensing risks
- **Data protection**: What user data is collected? What jurisdiction applies?
- **Industry-specific**: Sector-specific regulations (fintech, healthcare, education, etc.)
- **Timeline impact**: How many months does regulatory compliance add to launch?

### Step 3: Team Structure Planning

Define roles with hire timing aligned to product phases:

| Role | Phase | Count | Monthly Cost | Rationale |
|------|-------|-------|-------------|-----------|
| {role} | {MVP/Growth/Scale} | {n} | {$} | {why needed at this stage} |

Separate into:
- **Core team** (pre-launch): minimum viable team to build and launch
- **Growth team** (post-launch): roles added as product gains traction
- **Scale team** (maturity): roles for operational excellence at volume

### Step 4: Scaling Strategy

Evaluate three growth stages:

**Launch (1x)**:
- Team size, infrastructure, operational processes
- Manual vs automated operations ratio

**Growth (10x)**:
- What breaks at 10x? (processes, infrastructure, team)
- Required automation investments
- New roles and organizational structure changes

**Scale (100x)**:
- Fundamental architectural or operational changes needed
- Geographic expansion requirements
- Regulatory implications of scale

### Step 5: Operational Cost Breakdown

Produce cost inputs for Financial Analyst:

| Cost Category | Fixed/Variable | Monthly (Launch) | Monthly (10x) | Monthly (100x) |
|--------------|---------------|-----------------|---------------|-----------------|
| Team / Payroll | Semi-fixed | {$} | {$} | {$} |
| Infrastructure | Variable | {$} | {$} | {$} |
| Support / CS | Variable | {$} | {$} | {$} |
| Compliance | Fixed | {$} | {$} | {$} |
| Office / Admin | Fixed | {$} | {$} | {$} |

### Step 6: Product-Type Specifics

**Software**: DevOps requirements, deployment strategy (cloud provider, CI/CD), monitoring, incident response, SLA commitments

**Hardware**: Supply chain mapping, manufacturing partners, logistics, inventory management, quality control, certification timeline

**Services**: Staffing model, training pipeline, quality assurance process, capacity planning, SLA management

### Step 7: Sustainability Assessment

Answer: "Is this operationally viable at target scale for 5+ years?"
- Revenue per employee trend (improving or declining with scale?)
- Automation ratio trend (what % of operations can be automated?)
- Key person risk (does the operation depend on irreplaceable individuals?)

## Output Contract

```markdown
# Operations Plan: {product name}

## PESTLE Matrix
{6-dimension table}

## Regulatory Assessment
- Compliance: {requirements}
- Licensing: {requirements}
- Timeline impact: {months added}
- Regulatory complexity: {HIGH|MEDIUM|LOW}

## Team Plan
{role table with phased hiring}
- Core team: {n} people, ${monthly cost}
- Growth team: +{n} people at {trigger}
- Scale team: +{n} people at {trigger}

## Scaling Strategy
{1x → 10x → 100x analysis}

## Operational Costs (for Financial Analyst)
{cost breakdown table, fixed vs variable}

## Sustainability Assessment
{5-year operational viability analysis}

## Operational Risks
1. {risk}: {severity} — {mitigation}
```

## Examples

### Normal Case

**Input**: Technical Feasibility for "AI finance app" + Market sizing SOM $18M

**Output excerpt**:
```
Regulatory: HIGH
- PCI-DSS compliance required for payment data (3-month certification)
- State-by-state money transmitter licenses may apply if funds move
- GDPR for EU expansion: 6-month compliance project

Team (Launch): 6 FTE — 2 engineers, 1 AI/ML, 1 designer, 1 ops, 1 compliance
Team (10x): +4 FTE — 2 engineers, 1 support, 1 marketing
Cost at launch: $95K/month | Cost at 10x: $165K/month
```

### Edge Case (valid but unusual: hardware product with a physical supply chain)

**Input**: A connected hardware device, SOM $8M, requiring manufacturing partners and inventory.

**Handling**: For hardware, Step 6 supply-chain mapping dominates over software DevOps. Model inventory as working capital, not a flat variable cost, and add certification lead time to the launch timeline.

**Output excerpt**:
```
Supply chain: single-source component (custom sensor) — key supplier risk HIGH.
Certification: FCC + CE add 4 months before any unit ships (hard gate on launch).
Inventory: $340K working capital tied up at launch volume (not expensed — financed).
Team (Launch): 5 FTE + 1 contract manufacturing liaison.
Scaling 10x: second supplier must be qualified BEFORE 10x or a single defect halts shipping.
```

### Rejection/Failure Case (insufficient input: no product type, no technical inputs)

**Input**: Coordinator requests an operations plan without a product-type classification and without Technical Feasibility.

**Handling**: Step 6 branches entirely on product type; the cost breakdown depends on technical infrastructure estimates. Do not default to a software plan and fabricate costs. Stop and name the gap.

**Output excerpt**:
```
Product type (software/hardware/service/hybrid) not classified — Step 6 cannot branch.
Infrastructure cost line: [UNVERIFIED — source needed] — no Technical Feasibility input.
STATUS: NEEDS_CONTEXT — need the product-type classification and technical-feasibility.md
(infrastructure and effort estimates) before the team plan and cost table are defensible.
```
