---
name: Competitive Analysis
description: Assess competitive landscape using Porter's Five Forces with moat sustainability scoring
benefits-from:
  - "product-discovery"
---

# Competitive Analysis

## Purpose

Map the competitive landscape, score industry forces, evaluate moat sustainability, and identify non-obvious threats. Produce a standalone competitive report separate from market sizing.

## Process

### Step 1: Web Search for Competitors

Execute web searches to identify:
- Direct competitors (same product category, same customer segment)
- Indirect competitors (different product, same job-to-be-done)
- Adjacent market entrants (companies that could enter this market)
- Minimum 5 competitors with verifiable data (funding, revenue, user count, features)

### Step 2: Porter's Five Forces Assessment

Score each force 1-5 (1 = weak threat, 5 = strong threat):

| Force | Score | Evidence |
|-------|-------|----------|
| Threat of New Entrants | {1-5} | {barriers to entry, capital requirements, regulatory hurdles} |
| Supplier Power | {1-5} | {dependency on key suppliers, switching costs} |
| Buyer Power | {1-5} | {switching costs, price sensitivity, alternatives available} |
| Threat of Substitutes | {1-5} | {alternative solutions, price-performance of substitutes} |
| Competitive Rivalry | {1-5} | {number of competitors, differentiation, exit barriers} |

**Industry Attractiveness Score** = 25 minus sum of forces. Score > 15 = attractive, 10-15 = moderate, < 10 = unattractive.

### Step 3: Competitor Profiling

For each competitor (minimum 5), document:
- Company name, funding stage, estimated revenue/users
- Core value proposition (one sentence)
- Key strengths and weaknesses
- Pricing model
- Target customer overlap with your product

### Step 4: Moat Sustainability Scoring

Rate each moat type 0-3 (0 = absent, 1 = weak, 2 = moderate, 3 = strong):

| Moat Type | Score | Evidence | Durability |
|-----------|-------|----------|------------|
| Network Effects | {0-3} | {description} | {years} |
| Switching Costs | {0-3} | {description} | {years} |
| Brand / Trust | {0-3} | {description} | {years} |
| Regulatory / IP | {0-3} | {description} | {years} |
| Technology / Data | {0-3} | {description} | {years} |

**Composite Moat Score** = sum / 15. Score > 0.6 = strong moat, 0.3-0.6 = moderate, < 0.3 = weak.

### Step 5: Substitute Threat Map

List all alternatives customers use instead of a purpose-built solution:
- Manual processes (spreadsheets, pen-and-paper)
- General-purpose tools (Excel, Notion, email)
- Adjacent products that partially solve the problem
- Doing nothing (tolerance of the status quo)

### Step 6: Competitive Positioning Map

Define two axes that differentiate the competitive space (e.g., price vs. feature depth, simplicity vs. power). Place your product and all identified competitors on the map. Identify the "white space" — underserved positioning.

### Step 7: Second-Order Competitive Dynamics

Answer: "What will competitors do within 18 months of our market entry?"
- Price matching or undercutting
- Feature copying
- Acquisition of smaller players
- Platform bundling (e.g., big tech adding this as a feature)

## Output Contract

```markdown
# Competitive Landscape: {product name}

## Porter's Five Forces
{table with scores and evidence}
Industry Attractiveness Score: {X}/25

## Competitor Profiles
{5+ competitor profiles}

## Moat Assessment
{table with scores}
Composite Moat Score: {X} — {Strong|Moderate|Weak}

## Substitute Threat Map
{list of alternatives}

## Positioning Map
{2D positioning with axes defined}
White space identified: {description}

## Competitive Response Forecast
{18-month competitor reaction analysis}
```

## Examples

### Normal Case

**Input**: Product Definition for "AI personal finance app for Gen Z"

**Output excerpt**:
```
Threat of Substitutes: 4/5 — Gen Z currently uses free banking apps (Chime),
spreadsheets (Google Sheets), or nothing. High substitution risk from "good enough" free tools.

Moat Assessment:
- Network Effects: 0/3 — Personal finance is single-player
- Technology/Data: 2/3 — AI personalization improves with usage data
Composite Moat Score: 0.27 — Weak. Product must build switching costs fast.

Competitive Response: Expect Chime or Cash App to add AI budgeting within 12 months
of proven traction. First-mover advantage window is narrow.
```

### Edge Case (valid but unusual: new-category product with no direct competitors)

**Input**: Product Definition for a category-defining B2B tool with no direct competitor.

**Handling**: When Step 1 finds zero direct competitors, do not report an empty landscape. Widen the scan to indirect competitors and substitutes (the "do nothing" and manual-process alternatives), and score Competitive Rivalry against those.

**Output excerpt**:
```
Direct competitors: 0 found (verified across 3 searches, retrieved 2026-05-11).
Indirect: teams solve this with spreadsheets + Slack today (manual substitute).
Competitive Rivalry: 2/5 — no incumbents, but the status quo is free and entrenched.
Threat of New Entrants: 5/5 — no barriers; a funded fast-follower can copy in 6 months.
White space is real, but the moat must be built BEFORE entrants arrive, not after.
```

### Rejection/Failure Case (insufficient input: no verifiable competitor data)

**Input**: Coordinator requests a competitive report, but web searches return only marketing blogs — no funding, revenue, or user figures for any competitor.

**Handling**: Do not fabricate competitor metrics to fill the profile table. Score only forces backed by verifiable evidence; flag the rest and stop.

**Output excerpt**:
```
Competitor Profiles: 2 of 5 minimum have verifiable data. The other 3 have
no sourced funding/revenue/user figures.
Estimated market share for CompetitorX: [UNVERIFIED — source needed]
STATUS: NEEDS_CONTEXT — need verifiable data (funding round, revenue estimate,
or user count) for at least 3 more competitors before Porter scoring is defensible.
```
