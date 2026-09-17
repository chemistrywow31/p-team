---
name: Go To Market
description: Develop positioning, channel strategy, and launch plan with acquisition cost modeling
benefits-from:
  - "market-sizing"
  - "competitive-analysis"
  - "financial-modeling"
---

# Go To Market

## Purpose

Develop a complete go-to-market strategy covering positioning, channel selection, launch approach, and 12-month growth model with customer acquisition cost estimates.

## Process

### Step 1: Positioning (April Dunford Framework)

Complete the 5-step positioning exercise:
1. **Competitive alternatives**: What would customers use if your product did not exist?
2. **Unique attributes**: What features or capabilities do you have that alternatives lack?
3. **Value**: What benefit do those unique attributes deliver to customers?
4. **Target customer**: Who cares most about that value? Define the ideal customer profile.
5. **Market category**: What category does the customer place you in? (Existing category, subcategory, or new category)

Produce a one-sentence positioning statement:
"For {target customer} who {need/pain}, {product} is a {category} that {key benefit}. Unlike {alternatives}, {product} {differentiator}."

### Step 2: Channel Strategy

Map channels to customer segments:

| Channel | Segment | Est. CAC | Volume | Rationale |
|---------|---------|----------|--------|-----------|
| {channel} | {segment} | {$} | {High/Med/Low} | {why this channel for this segment} |

Distinguish:
- **Paid channels**: SEM, social ads, influencer, affiliate
- **Organic channels**: SEO, content marketing, community, word-of-mouth, product-led growth

### Step 3: Launch Strategy

Select one approach with justification:
- **Soft launch**: Limited geography/audience, iterate before scaling. Best when product-market fit is unproven.
- **Beta / waitlist**: Build anticipation, gather early feedback. Best for products with network effects.
- **Public launch**: Full marketing push from day one. Best when market window is closing.

Define launch timeline with milestones:
- T-8 weeks: {action}
- T-4 weeks: {action}
- Launch day: {action}
- T+2 weeks: {action}
- T+4 weeks: {evaluation}

### Step 4: Early Adopter Acquisition

Identify the first 100-1000 customers:
- Where do they congregate? (communities, forums, events)
- What message resonates? (pain-first, not feature-first)
- What offer converts? (free trial, freemium, discount, exclusive access)

### Step 5: Retention and Growth Loops

Define:
- **Retention mechanism**: What keeps users coming back? (habit formation, value accumulation, social ties)
- **Growth loop**: How does usage generate new users? (referrals, content creation, network invites)
- **Expansion revenue**: How does per-customer revenue grow? (upsell, cross-sell, usage-based)

### Step 6: 12-Month Growth Model

Project monthly for 12 months:

| Month | New Users | Churned | Active | Paying | MRR |
|-------|----------|---------|--------|--------|-----|
| 1 | {n} | {n} | {n} | {n} | {$} |
| ... | | | | | |
| 12 | {n} | {n} | {n} | {n} | {$} |

State churn rate, conversion rate, and ARPU assumptions explicitly.

### Step 7: Acquisition Cost Modeling

Estimate CAC by channel using comparable benchmarks:
- Search for industry CAC benchmarks via web search
- Adjust for product category and target demographic
- Calculate blended CAC across all channels

## Output Contract

```markdown
# Go-to-Market Plan: {product name}

## Positioning
{5-step exercise + one-sentence statement}

## Channel Strategy
{channel-segment table}

## Launch Strategy: {Soft|Beta|Public} — {rationale}
{timeline with milestones}

## Early Adopter Plan
{first 100-1000 customer acquisition tactics}

## Retention & Growth Loops
{mechanism descriptions}

## 12-Month Growth Model
{monthly projection table}
Assumptions: churn {%}, conversion {%}, ARPU {$}

## Acquisition Costs
- Blended CAC: {$}
- Best channel: {name} at {$/customer}
- Total marketing budget (Year 1): {$}
```

## Examples

### Normal Case

**Input**: Product Definition + Market Analysis + Financial constraints for "AI finance app"

**Output excerpt**:
```
Positioning: "For Gen Z adults who feel anxious about money,
FinBot is an AI financial companion that automates budgeting through conversation.
Unlike Mint or YNAB, FinBot requires zero manual input and speaks your language."

Launch: Beta / waitlist — PMF unproven, need feedback loop before scaling
Early Adopters: TikTok finance creators (3 partnerships), r/personalfinance,
college financial literacy programs. Offer: free premium for 6 months.

Blended CAC: $38 (TikTok $25, Google $55, organic $8, weighted by volume)
```

### Edge Case (valid but unusual: pivot scenario, market window closing)

**Input**: A pivot from a failed consumer app to a B2B tool, competitor about to launch the same capability.

**Handling**: For a closing window, select Public launch over Beta/waitlist and justify it against the timing constraint — a slow beta forfeits the window. Reuse the pivot's existing audience as the early-adopter seed instead of building a channel from zero.

**Output excerpt**:
```
Launch: Public — competitor GA is 8 weeks out; a beta forfeits the first-mover claim.
Positioning reframed for the new buyer (ops lead, not end consumer).
Early Adopters: migrate the 4,100 retained users from the prior product first —
they cost $0 CAC and validate the pivot before paid channels open.
Blended CAC: $61 (paid-heavy by necessity; organic loop unproven for the new segment).
```

### Rejection/Failure Case (insufficient input: no positioning inputs, no CAC benchmarks)

**Input**: Coordinator requests a GTM plan, but Product Definition lacks a target customer and web searches return no CAC benchmarks for the category.

**Handling**: Positioning requires a defined target customer; CAC modeling requires sourced benchmarks. Do not fabricate a persona or a CAC number. Stop and name the gap.

**Output excerpt**:
```
Positioning Step 4 (target customer) is blank in the Product Definition.
Channel CAC estimates: [UNVERIFIED — source needed] for every paid channel.
STATUS: NEEDS_CONTEXT — need a defined ideal customer profile and at least one
sourced category CAC benchmark before the channel table or growth model is defensible.
```
