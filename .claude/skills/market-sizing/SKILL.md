---
name: Market Sizing
description: Validate market opportunity through TAM/SAM/SOM sizing with mandatory web-sourced data
benefits-from:
  - "product-discovery"
---

# Market Sizing

## Purpose

Quantify the market opportunity using dual methodology (bottom-up + top-down) with web-verified data. Estimate product-market fit potential using pre-launch proxy indicators.

## Process

### Step 1: Web Search for Market Data

Execute web searches for:
- Industry reports on the target market (Statista, Gartner, IBISWorld, Grand View Research)
- Market growth rates and forecasts
- Comparable product revenue data
- Target demographic size and spending patterns

Every figure must cite its source with retrieval date. No unsourced numbers.

### Step 2: TAM Calculation (Dual Method)

**Top-down**: Start from industry total, narrow by geography, segment, and relevance.
```
TAM = Industry Revenue × Geographic Filter × Segment Filter
```

**Bottom-up**: Start from individual customer value, multiply by reachable count.
```
TAM = Target Customer Count × Annual Revenue Per Customer
```

Cross-verify: if top-down and bottom-up differ by >50%, investigate the discrepancy and document the reason.

### Step 3: SAM and SOM

**SAM** = TAM filtered by your distribution reach, product capability, and geographic presence.
**SOM** = SAM filtered by realistic market share in year 1-3, accounting for competition and go-to-market constraints.

### Step 4: PMF Estimation (Pre-Launch)

Since the product does not exist yet, estimate PMF using proxies:
- **Comparable products**: What retention/NPS/growth did similar products achieve?
- **Demand signals**: Search volume trends, waitlist conversion rates, Reddit/forum discussion frequency
- **JTBD gap score**: How well do current alternatives satisfy the target job? Rate 1-5. Gap > 3 indicates strong PMF potential.

### Step 5: Market Timing Assessment

Evaluate:
- **Growth stage**: Early (< $1B TAM growth >20%/yr), Growth ($1-10B, 10-20%/yr), Mature (>$10B, <10%/yr)
- **Window of opportunity**: Is there a regulatory change, technology shift, or behavioral trend creating an opening?
- **Adoption curve position**: Are you targeting innovators, early adopters, or early majority?

### Anti-Patterns (Reject These)

- TAM figure cited without source → invalid
- SOM equals SAM → unrealistic; SOM must account for competition and GTM constraints
- No population estimates → bottom-up method incomplete
- Static assumptions → all projections must state growth rate assumptions
- Ignoring GTM constraints → SOM must reflect actual distribution capability

## Output Contract

```markdown
# Market Analysis: {product name}

## Market Sizing
| Metric | Top-Down | Bottom-Up | Used |
|--------|----------|-----------|------|
| TAM | ${amount} | ${amount} | ${reconciled} |
| SAM | ${amount} | — | ${amount} |
| SOM (Year 1) | — | — | ${amount} |
| SOM (Year 3) | — | — | ${amount} |

Sources: {list with dates}

## Growth Trajectory
- Current growth rate: {%/yr} (source)
- Projected 3-year CAGR: {%}
- Growth stage: {Early|Growth|Mature}

## PMF Estimation
- Comparable product signals: {evidence}
- Demand signals: {search volume, community activity}
- JTBD gap score: {1-5} — {justification}
- PMF confidence: {High|Medium|Low}

## Timing Assessment
- Window of opportunity: {description}
- Adoption curve target: {Innovators|Early Adopters|Early Majority}

## Market Risks
1. {risk}: {probability} × {impact} — {mitigation}
```

## Examples

### Normal Case

**Input**: Product Definition for "AI personal finance app for Gen Z"

**Output excerpt**:
```
TAM: $12.4B (top-down: US fintech market $28B × 44% Gen Z share)
     $11.8B (bottom-up: 68M US Gen Z × $174/yr avg fintech spend)
     Used: $12.1B (average, <5% discrepancy)

SAM: $3.6B (US-only, mobile-first, non-investing segment)
SOM Year 1: $18M (0.5% SAM, based on comparable app launches)

JTBD Gap Score: 4/5 — Current solutions (Mint, YNAB) require manual input;
Gen Z wants automated, conversational, no spreadsheets.
```

### Edge Case (valid but unusual: no direct report for the market, proxy sources available)

**Input**: A novel category with no Statista/Gartner report, but adjacent-market data and a comparable-product revenue figure exist.

**Handling**: When no direct market report exists, build TAM bottom-up from a sourced adjacent market and a sourced comparable, and lower PMF confidence to reflect the proxy. Do not skip sizing; do not claim direct-source confidence.

**Output excerpt**:
```
No direct market report found for this category (searched Statista, Gartner, IBISWorld).
TAM (bottom-up only): 2.1M target businesses (US Census NAICS 5415, 2026-04)
     × $1,200/yr comparable ACV (from CompA's disclosed ARPU) = $2.5B.
Top-down cross-check: not possible — no industry total published. Discrepancy check waived.
PMF confidence: Low — sizing rests on one comparable and an adjacent-market proxy.
```

### Rejection/Failure Case (insufficient input: no sourceable numbers at all)

**Input**: A market so new that no industry report, no adjacent proxy, and no comparable revenue figure can be sourced.

**Handling**: The Web Search Mandate forbids unsourced numbers. Do not estimate TAM from intuition. Flag every figure and stop.

**Output excerpt**:
```
TAM: [UNVERIFIED — source needed] — no industry report, adjacent proxy,
or comparable ARPU could be sourced after 4 searches.
STATUS: NEEDS_CONTEXT — need at least one sourceable anchor (an adjacent-market
size, a comparable product's revenue, or a target-population count) before any
TAM/SAM/SOM figure can be produced. Passing unsourced numbers downstream is prohibited.
```
