---
name: Product Discovery
description: Define and validate product concepts using layered strategic frameworks adapted to entry scenario
---

# Product Discovery

## Purpose

Transform a raw product idea, existing product state, or pivot scenario into a structured Product Definition Document with measurable success metrics and clear scope boundaries.

## Process

### Step 1: Classify Entry Scenario

Determine the scenario type from coordinator input:
- **New idea** → Use Lean Canvas + PR/FAQ
- **Existing product roadmap** → Use Business Model Canvas + gap analysis
- **Pivot/transformation** → Use Business Model Canvas + root problem diagnosis

### Step 2: Apply DVF First-Pass Filter

Score the product concept on three dimensions (1-5 each):
- **Desirability**: Do users want this? What evidence exists for demand?
- **Viability**: Can the business sustain this? What is the revenue model?
- **Feasibility**: Can the team build this? What are the major technical unknowns?

If any dimension scores 1/5, flag immediately to coordinator as a potential early kill signal.

### Step 3: Run Forcing Questions

Answer all six questions with specific, evidence-backed answers:
1. **Target customer**: Who exactly is the buyer? Name a specific person or role, not a demographic.
2. **Problem severity**: How painful is this problem? What do they do today without your product?
3. **Current alternatives**: What are the top 3 existing solutions? Why are they insufficient?
4. **Unique insight**: What do you know that competitors do not? What non-obvious truth drives this product?
5. **Distribution advantage**: How will you reach customers cheaper or faster than alternatives?
6. **Defensibility**: What makes this hard to copy in 18 months?

### Step 4: Build Canvas

**New idea → Lean Canvas:**
- Problem (top 3), Customer Segments, Unique Value Proposition, Solution, Channels, Revenue Streams, Cost Structure, Key Metrics, Unfair Advantage

**Existing product / Pivot → Business Model Canvas:**
- Key Partners, Key Activities, Key Resources, Value Propositions, Customer Relationships, Channels, Customer Segments, Cost Structure, Revenue Streams

### Step 5: Working Backwards PR/FAQ (New Ideas Only)

Write a 200-word press release announcing the product as if it already launched:
- Headline: product name and benefit in one sentence
- Problem paragraph: what pain exists today
- Solution paragraph: how the product solves it
- Quote: a fictional customer explaining why they love it
- Call to action: how to get started

Write 5 FAQ entries addressing the most likely objections.

### Step 6: Focus-as-Subtraction

Produce an explicit "What This Product Is NOT" section with at least 3 items:
- Features explicitly excluded from scope
- Customer segments NOT served
- Use cases NOT supported

### Step 7: Regulatory Pre-Screen

Assign a regulatory complexity flag:
- **HIGH**: Fintech, healthcare, medical devices, data-intensive (GDPR/CCPA), government, weapons
- **MEDIUM**: E-commerce, education, general SaaS with user data
- **LOW**: Developer tools, entertainment, content, internal tools

### Step 8: Second Pass — Future Roadmap (After All Specialists Complete)

After receiving all specialist analysis outputs, produce a phased roadmap:
- Phase 1 (MVP): minimum viable scope, timeline, success criteria
- Phase 2 (Growth): expansion features, trigger conditions for launch
- Phase 3 (Scale): full product vision, strategic milestones
- Each phase must include go/no-go criteria for advancing

## Output Contract

### Product Definition Document
```markdown
# Product Definition: {product name}

## DVF Scores
- Desirability: {1-5} — {evidence}
- Viability: {1-5} — {evidence}
- Feasibility: {1-5} — {evidence}

## Forcing Questions
1. Target Customer: {specific answer}
2. Problem Severity: {specific answer}
3. Current Alternatives: {specific answer}
4. Unique Insight: {specific answer}
5. Distribution Advantage: {specific answer}
6. Defensibility: {specific answer}

## Canvas
{Lean Canvas or BMC content}

## PR/FAQ (new ideas only)
{Press release + 5 FAQs}

## What This Product Is NOT
- {exclusion 1}
- {exclusion 2}
- {exclusion 3+}

## Success Metrics
- {metric 1}: {target} by {timeframe}
- {metric 2}: {target} by {timeframe}

## Scope Boundaries
- IN: {list}
- OUT: {list}

## Regulatory Complexity: {HIGH|MEDIUM|LOW}
- {justification}
```

## Examples

### Normal Case

**Input**: "I want to build an AI-powered personal finance app for Gen Z"

**Output excerpt**:
```
DVF Scores:
- Desirability: 4/5 — 73% of Gen Z report financial anxiety (Bank of America 2025)
- Viability: 3/5 — Freemium model with premium advisory, but CAC in fintech is high
- Feasibility: 3/5 — Core tech exists, but regulatory compliance adds 3-6 months

Target Customer: 22-year-old recent graduate with $35k salary, no financial literacy, using Venmo for everything

What This Product Is NOT:
- NOT a trading platform (no stock/crypto trading)
- NOT for users with >$100k investable assets (they have advisors)
- NOT a bank (no deposit-taking, no lending)

Regulatory Complexity: HIGH — Fintech requires SEC/FINRA compliance review
```

### Edge Case (valid but unusual: pivot scenario for an existing product)

**Input**: "Our team-scheduling app is not growing. We want to pivot it toward async standups."

**Handling**: Step 1 routes a pivot to Business Model Canvas + root-problem diagnosis, and Step 5 PR/FAQ is skipped (new-ideas only). The Focus-as-Subtraction section must state what the pivot drops, not just what it adds.

**Output excerpt**:
```
Scenario: Pivot → Business Model Canvas + root-problem diagnosis (PR/FAQ skipped).
Root problem: scheduling was a feature, not a job; async standups are the real JTBD.
DVF: Desirability 4/5 (existing users already async), Feasibility 5/5 (reuse 60% of codebase).
What This Product Is NOT (now): NOT a calendar tool anymore — sunset the scheduling UI;
NOT synchronous meetings; NOT for teams under 5 (no standup pain below that size).
```

### Rejection/Failure Case (insufficient input: one-line idea, no answerable forcing questions)

**Input**: "Build me an app that makes money."

**Handling**: The six forcing questions require a nameable customer and a specific problem. A one-line idea with no customer, problem, or insight cannot be scored on DVF without fabrication. Stop and request the missing inputs.

**Output excerpt**:
```
Forcing Question 1 (target customer): unanswerable — no customer named.
Forcing Question 2 (problem severity): unanswerable — no problem stated.
DVF scoring would require inventing evidence, which is prohibited.
STATUS: NEEDS_CONTEXT — need a target customer, the specific problem they face,
and what they do today, before a Product Definition can be produced.
```
