---
name: Technical Assessment
description: Evaluate technical feasibility with architecture options, effort estimation, and build-vs-buy decisions
benefits-from:
  - "product-discovery"
  - "ux-evaluation"
---

# Technical Assessment

## Purpose

Assess whether the product can be built, how long it takes, what it costs technically, and what architecture best serves the requirements. Adapt evaluation to product type (software, hardware, services).

## Process

### Step 1: Product-Type Adaptation

Select the technical evaluation framework:
- **Software**: Architecture patterns, infrastructure, APIs, scaling, deployment
- **Hardware**: Manufacturing process, component sourcing, prototyping, certification
- **Services**: System dependencies, automation potential, tool stack, integration requirements

### Step 2: Technology Readiness Level (TRL)

Rate the core technology on a 1-9 scale:
- **TRL 1-3**: Research stage (basic principles, concept formulated, proof of concept)
- **TRL 4-6**: Development stage (lab validation, relevant environment, demo)
- **TRL 7-9**: Deployment stage (prototype, qualified, operational)

Flag any component below TRL 4 as a technical risk requiring spike/prototype.

### Step 3: Architecture Options

Evaluate minimum 2 architecture approaches. For each:
- Architecture description (diagram-level: major components and data flow)
- Pros and cons
- Technology stack recommendation
- Estimated complexity (Low / Medium / High)
- Scalability ceiling

Produce a trade-off matrix and recommend one option with explicit rationale.

### Step 4: Effort Estimation (Three-Point)

Estimate for each major component:

| Component | Optimistic | Expected | Pessimistic | Confidence |
|-----------|-----------|----------|-------------|------------|
| {name} | {weeks} | {weeks} | {weeks} | {High/Med/Low} |

**Total**: Sum ranges. Express as "{optimistic} to {pessimistic} weeks, expected {expected} weeks."

Do not use point estimates. Every estimate must be a range.

### Step 5: Build-vs-Buy Matrix

For each major component, evaluate:

| Component | Build Cost | Buy Cost | Buy Options | Recommendation | Rationale |
|-----------|-----------|----------|-------------|----------------|-----------|
| {name} | {effort} | {$/mo} | {vendor list} | {Build/Buy} | {why} |

### Step 6: Scalability Assessment

Evaluate performance at three stages:
- **1x** (launch): expected initial load, infrastructure requirements
- **10x** (growth): bottlenecks, required architecture changes, cost scaling
- **100x** (scale): fundamental limits, re-architecture needs, cost projection

### Step 7: Technical Risk Register

Document each identified risk:

| Risk | Probability | Impact | Mitigation | Owner |
|------|------------|--------|------------|-------|
| {description} | {High/Med/Low} | {High/Med/Low} | {specific action} | {role} |

Every "technically infeasible" claim must cite a specific constraint (hardware limit, API limitation, regulatory requirement, physics).

### Step 8: Dependency Mapping

List all external dependencies:
- Third-party APIs and their reliability/SLA
- Open-source libraries and maintenance status
- Platform dependencies (iOS, Android, cloud provider)
- Data dependencies (training data, market data feeds)

## Output Contract

```markdown
# Technical Feasibility: {product name}

## TRL Assessment: {1-9} — {justification}

## Architecture Options
### Option A: {name}
{description, pros, cons, stack, complexity, scalability}
### Option B: {name}
{description, pros, cons, stack, complexity, scalability}

## Recommendation: {Option A|B} — {rationale}

## Effort Estimation
{component table with three-point estimates}
Total: {range} weeks

## Build-vs-Buy Decisions
{matrix}

## Scalability Assessment
{1x, 10x, 100x analysis}

## Technical Risk Register
{risk table}

## Dependencies
{external dependency list with risk notes}
```

## Examples

### Normal Case

**Input**: Product Definition for "AI personal finance app for Gen Z"

**Output excerpt**:
```
TRL: 7/9 — Core NLP and transaction categorization are production-ready (GPT-4, Plaid).
Bank connection APIs (Plaid, MX) are mature. AI financial advice is TRL 5 (needs validation).

Effort Estimation:
- Bank integration: 3 / 5 / 8 weeks (Medium confidence)
- AI categorization: 2 / 3 / 5 weeks (High confidence)
- Conversational UI: 4 / 6 / 10 weeks (Low confidence — novel UX)
Total: 14 to 33 weeks, expected 21 weeks

Build-vs-Buy: BUY Plaid for bank connections ($500/mo), BUILD custom AI layer
(competitive advantage), BUY Auth0 for identity ($0 at launch scale).
```

### Edge Case (valid but unusual: hardware product with a low-TRL core component)

**Input**: A wearable device whose core sensor is at TRL 3 (proof of concept, not lab-validated).

**Handling**: Step 2 flags any component below TRL 4 as a risk requiring a spike/prototype. Do not produce a single point effort estimate over an unproven component — widen the pessimistic bound and gate the estimate on a prototype milestone.

**Output excerpt**:
```
TRL: 3/9 — the biosignal sensor is proof-of-concept only; no lab validation exists.
Sensor validation is a HARD GATE — no downstream effort estimate is reliable until it clears.
Effort (sensor spike): 6 / 12 / 24+ weeks (Low confidence — pessimistic bound open-ended).
Recommendation: fund an 8-week prototype spike BEFORE committing a build timeline.
Technical risk register: "Sensor may be physically infeasible at target size" — cite the
power-density limit, not a guess.
```

### Rejection/Failure Case (insufficient input: no product definition, no requirements)

**Input**: Coordinator requests a technical assessment with no Product Definition and no feature list.

**Handling**: Architecture options and effort estimates require known requirements. Do not invent a feature set to estimate against. Every "infeasible" or effort claim needs a specific constraint or requirement; without requirements, stop.

**Output excerpt**:
```
No Product Definition provided — feature requirements are unknown.
Architecture options and three-point effort estimates have nothing to estimate against.
STATUS: NEEDS_CONTEXT — need product-definition.md (feature requirements, product type,
scale targets) before architecture options or effort ranges can be produced.
```
