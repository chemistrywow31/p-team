# Decisions — Technical Architect

## D1: Recommend Option A (incremental improvement) as Phase 1, reserve Option B (Astro) for Phase 3 evaluation

**Rationale**: Option A delivers core blog transformation in 3-5 weeks (side project mode) versus 7-12 weeks for Option B (Finding F10). The solo developer's time is the scarcest resource. Option A improvements (API schema additions, RSS, data model) are reusable when/if migrating to Astro later. The current traffic scale does not require SSG performance benefits (Finding F9).

**Alternatives rejected**:
- Option B (Astro frontend + Go API): Higher quality long-term, but 40-60% more initial effort. Recommended as Phase 3 evaluation target rather than immediate action.
- Option C (Full Hugo migration): Rejected — incompatible templates, loss of MongoDB/API, no dynamic feature support (Finding F3).

**Evidence**: F3, F9, F10
**Impact**: Defines the entire implementation approach. Financial Analyst should use Option A effort estimates for cost modeling.

## D2: Recommend Ko-fi as the primary donation platform

**Rationale**: Zero platform fees, trivially low integration complexity (HTML snippet), proven usage by Taiwan-based creators (Finding F4). ECPay is rejected for Phase 1 due to disproportionate complexity (Finding F7).

**Alternatives rejected**:
- Buy Me a Coffee: 5% fee with no compensating advantage.
- ECPay: Go SDK not production-ready; merchant registration and e-invoice compliance add weeks of work for a donation button.
- GitHub Sponsors: Limited to GitHub audience, not aligned with general readership.

**Evidence**: F4, F7
**Impact**: Donation feature can be implemented in 0.5-1.5 days. Minimal backend changes.

## D3: Recommend Buttondown for newsletter service

**Rationale**: API-first design fits programmatic integration, free tier sufficient for initial growth, Markdown-native, no revenue cut (Finding F5).

**Alternatives rejected**:
- Substack: No API, 10% revenue cut, Substack branding forced.
- Self-hosted SMTP: Maintenance cost (deliverability, bounce handling, spam filtering) prohibitive for solo developer.

**Evidence**: F5
**Impact**: Newsletter integration estimated at 2-6 days depending on automation level.

## D4: Self-build SM-2 algorithm for spaced repetition; do not use SuperMemo API

**Rationale**: SM-2 is public domain, < 50 lines of code, no external runtime dependency. SuperMemo API is in early access, adds dependency risk (Finding F8).

**Evidence**: F8
**Impact**: Vocabulary learning feature keeps all logic client-side (localStorage), reducing backend complexity.

## D5: iframe elimination is the highest priority technical change

**Rationale**: iframe embedding is the single largest blocker for SEO improvement. All other SEO changes (meta tags, structured data, sitemap) have limited effect while articles remain in iframes (Finding F2). This is the critical path item.

**Evidence**: F2
**Impact**: Must be completed before SEO improvements can be measured. 3-8 day effort estimate.

## D6: Phase the implementation into 3 stages with explicit evaluation gates

**Rationale**: Solo developer, side project — must minimize risk of incomplete or abandoned work. Phase 1 (core blog transformation) delivers standalone value. Phase 2 (English learning) starts only after Phase 1 is stable. Phase 3 (architecture upgrade evaluation) at 6 months.

**Falsification trigger for Phase 3**: If SEO metrics show no improvement 3 months after Phase 1 launch, or English learning feature complexity exceeds vanilla JS maintainability, advance Phase 3 evaluation immediately.

**Evidence**: Risk R6 (developer time scarcity), F9, F10
**Impact**: Prevents scope creep and ensures each phase delivers usable value independently.
