---
name: UX Evaluation
description: Analyze user experience feasibility using 7-dimension rating framework and JTBD deep-dive
benefits-from:
  - "product-discovery"
---

# UX Evaluation

## Purpose

Assess user experience feasibility across product types (software, hardware, services) using a structured 7-dimension rating and Jobs-to-be-Done analysis. Identify design risks and adoption barriers.

## Process

### Step 1: Product-Type Adaptation

Select the evaluation lens based on product type:
- **Software**: UI/UX patterns, screen flows, interaction complexity, load times
- **Hardware**: Ergonomics, physical interaction, form factor, learning curve, safety
- **Services**: Service blueprint, touchpoints, wait times, failure recovery, human interaction quality

### Step 2: JTBD Deep-Dive

Identify the core job the customer hires this product to do:
- **Functional job**: What task must be completed? (e.g., "Track my spending automatically")
- **Social job**: How does the user want to be perceived? (e.g., "Look financially responsible to peers")
- **Emotional job**: How does the user want to feel? (e.g., "Feel in control, not anxious about money")

Rate current solution satisfaction for each dimension (1-5). Gaps > 3 indicate strong opportunity.

### Step 3: User Journey Mapping

Map at least two journeys:
- **Primary use case**: The core job-to-be-done, end-to-end
- **Secondary use case**: A common adjacent task

For each journey, document:
- Steps (actions the user takes)
- Touchpoints (where user interacts with the product)
- Pain points (friction, confusion, delay)
- Emotional state at each step (frustrated, neutral, delighted)

### Step 4: 7-Dimension Design Rating

Score each dimension 1-5 with specific evidence:

| Dimension | Score | What "5" Looks Like | Current Assessment |
|-----------|-------|--------------------|--------------------|
| Usability | {1-5} | Zero-training task completion | {evidence} |
| Visual Design | {1-5} | Distinctive, consistent, no AI slop | {evidence} |
| Information Architecture | {1-5} | Content findable in 2 clicks | {evidence} |
| Interaction Design | {1-5} | Every action has clear feedback | {evidence} |
| Accessibility | {1-5} | WCAG 2.1 AA compliant | {evidence} |
| Performance Perception | {1-5} | Every action feels instant (<200ms) | {evidence} |
| Emotional Design | {1-5} | Users describe product with positive emotion | {evidence} |

**UX Feasibility Score** = average of 7 dimensions. Score > 3.5 = strong, 2.5-3.5 = needs work, < 2.5 = high risk.

### Step 5: Switching Cost Analysis

Assess what prevents users from adopting this product:
- Data migration effort (how hard to move existing data)
- Learning curve (time to first productive use)
- Ecosystem lock-in (integrations with other tools)
- Social friction (network effects of current solution)
- Financial friction (upfront cost, subscription fatigue)

### Step 6: Complexity Estimate

Differentiate MVP from full product:
- **MVP scope**: minimum features to validate core JTBD
- **Full product scope**: complete feature set for target market
- **Complexity delta**: what separates MVP from full (feature count, integration count, platform count)

## Output Contract

```markdown
# UX Analysis: {product name}

## JTBD Analysis
- Functional: {job} — current satisfaction: {1-5}
- Social: {job} — current satisfaction: {1-5}
- Emotional: {job} — current satisfaction: {1-5}

## User Journey: {primary use case}
{step-by-step journey with touchpoints, pain points, emotions}

## 7-Dimension Scorecard
{table with scores and evidence}
UX Feasibility Score: {X}/5

## Switching Cost Assessment
{barrier analysis with severity ratings}

## Complexity Estimate
- MVP: {scope description}, estimated {timeframe}
- Full product: {scope description}, estimated {timeframe}

## Design Risks
1. {risk}: {severity} — {mitigation}
```

## Examples

### Normal Case

**Input**: Product Definition for "AI personal finance app for Gen Z"

**Output excerpt**:
```
JTBD:
- Functional: "Track spending without manual input" — current satisfaction: 2/5
- Emotional: "Feel in control of finances" — current satisfaction: 1/5

7-Dimension Scorecard:
- Usability: 4/5 — Conversational AI interface requires zero financial literacy
- Accessibility: 3/5 — Voice-first design helps; color-coded charts need contrast review
UX Feasibility Score: 3.7/5 — Strong

Switching Cost: LOW — Gen Z has minimal data in existing finance tools,
low loyalty to current solutions, no ecosystem lock-in.
```

### Edge Case (valid but unusual: hardware product, no screen)

**Input**: A screenless smart-home device where the primary interface is physical and voice.

**Handling**: Step 1 routes hardware to ergonomics, physical interaction, and safety. Reinterpret the screen-centric dimensions (Information Architecture, Visual Design) against the actual modality — voice menu depth and physical affordance — rather than scoring them N/A.

**Output excerpt**:
```
Product-type lens: Hardware — ergonomics + voice, no screen.
Information Architecture: 3/5 — reinterpreted as voice-menu depth; 4-level menus lose users.
Interaction Design: 2/5 — no visual feedback; a single LED must confirm every action (ambiguous).
Accessibility: 2/5 — voice-only excludes deaf users; a physical fallback control is required.
Switching Cost: HIGH — a physical device replaces owned hardware, not just an app.
```

### Rejection/Failure Case (insufficient input: no user, no journey to map)

**Input**: "Evaluate the UX" with no target user, no use case, and no product concept beyond a name.

**Handling**: JTBD needs a named user and a job; journey mapping needs a use case. Do not invent a persona and score dimensions against it. Stop and request the missing inputs.

**Output excerpt**:
```
JTBD deep-dive requires a target user and their functional/social/emotional jobs — none provided.
User journey mapping requires at least one use case — none provided.
Scoring the 7 dimensions now would rate an invented persona.
STATUS: NEEDS_CONTEXT — need a target user, the core job-to-be-done, and one primary
use case before any UX feasibility score can be produced.
```
