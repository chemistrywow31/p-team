# Phase 1 — Product Definition: Decisions

## Decision 1: Position as AI-native customer service platform, not marketing automation tool

**Rationale**: ManyChat and Chatfuel dominate marketing automation (lead gen, comment flows, campaign triggers). Competing head-on against ManyChat's $140M funding and 1.5M customer base on their home turf is suicidal. The reference implementation's N-Pass knowledge pipeline and fan memory system are architecturally designed for customer service and relationship management — not drip campaigns. Positioning as "AI customer service for social" avoids direct ManyChat competition while serving an underserved need (Finding #2).

**Alternatives rejected**:
- Full-spectrum competitor to ManyChat (rejected: insufficient resources to match feature breadth)
- Developer API platform (rejected: target users are non-technical SMBs/influencers)

**Evidence**: Finding #2 (ManyChat's marketing DNA), Finding #3 (personalization gap), Finding #1 (AI-native window)

**Downstream impact**: All marketing, positioning, and feature prioritization follow this customer service focus. Marketing automation features are explicitly out of scope for MVP.

## Decision 2: Target segment is IG/FB fan page owners with active customer inquiry volume

**Rationale**: Not all 227M SMB Instagram accounts need chatbots. The target is accounts that receive regular DM inquiries (product questions, order status, FAQ) and currently handle them manually or not at all. This is a subset of SMBs with service-oriented businesses — e-commerce, local services, coaching/consulting, content creators with product lines (Finding #4).

**Alternatives rejected**:
- All Instagram business accounts (rejected: most don't receive enough DMs to justify a chatbot subscription)
- Enterprise only (rejected: reference implementation is designed for SMB simplicity, not enterprise compliance needs)

**Evidence**: Finding #4 (adoption gap), Finding #2 (customer service underserved)

**Downstream impact**: UX must be no-code, onboarding must be fast, pricing must be SMB-friendly.

## Decision 3: AI-driven setup wizard is the primary onboarding mechanism

**Rationale**: 70% of SaaS churn occurs in the first 90 days. Time-to-first-value under 7 days cuts churn by 50% (Finding #5). The reference implementation's AI wizard (choose template, AI generates config, review, apply) can deliver first-value in minutes. This is a structural competitive advantage — ManyChat requires manual flow building, Chatfuel requires manual rule creation. The setup wizard becomes a core product differentiator, not just an onboarding feature.

**Alternatives rejected**:
- Manual configuration with documentation (rejected: high time-to-first-value, high churn risk)
- White-glove onboarding service (rejected: doesn't scale for SMB pricing)

**Evidence**: Finding #5 (onboarding churn data), reference implementation AI wizard capability

**Downstream impact**: Technical architecture must prioritize wizard reliability and template library breadth.

## Decision 4: Tiered SaaS pricing with message volume caps to manage LLM costs

**Rationale**: Market pricing floor is $15-24/month (Finding #6). LLM API costs per message (~$0.01-0.05 depending on model and context length) create a marginal cost that rule-based competitors don't have. Tiered pricing with message volume caps (e.g., 500/2000/10000 messages per month) aligns revenue with cost while matching SMB expectations. Premium tier includes advanced fan memory and multi-account support.

**Alternatives rejected**:
- Flat-rate unlimited (rejected: LLM costs scale linearly with usage, unsustainable)
- Pay-per-message only (rejected: unpredictable costs deter SMB adoption)

**Evidence**: Finding #6 (pricing benchmarks), LLM cost structure from reference implementation

**Downstream impact**: Financial model must validate unit economics at each tier. Technical architecture must include usage metering.

## Decision 5: Regulatory complexity classified as MEDIUM

**Rationale**: The platform stores fan conversation data, fan memory profiles, and processes DM content through external LLM APIs. This triggers GDPR (EU), CCPA (California), and Meta Platform Policy compliance requirements. Not HIGH because no financial/medical data is processed. Not LOW because persistent personal data storage and third-party LLM processing create real compliance obligations (Finding #8).

**Alternatives rejected**:
- LOW (rejected: storing personal conversation data and fan profiles is not developer-tools-level risk)
- HIGH (rejected: no regulated industry data types)

**Evidence**: Finding #8 (regulatory analysis)

**Downstream impact**: Operations plan must include DPA, privacy policy, data retention controls, and Meta platform policy compliance.
