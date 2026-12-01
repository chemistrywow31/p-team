# Findings — Technical Architect

## F1: Go + Gin remains the dominant Go web framework in 2025-2026

Gin is used by 48% of Go developers (2025), up from 41% in 2020 (Ref #1). Framework is production-proven, well-maintained, and has extensive documentation. No migration urgency exists from a technology vitality standpoint.

## F2: iframe embedding is the single largest SEO blocker

Google explicitly recommends against using iframes for primary content (Ref #6). Content within iframes is attributed to the iframe source URL, not the parent page (Ref #7). This means Chemistry Times articles may not be indexed under the main domain, or may not be indexed at all. Eliminating iframes is a prerequisite for any SEO improvement.

## F3: Astro is the strongest SSG option for bilingual content blogs

Astro provides zero-JS-by-default (Ref #4), built-in i18n routing (Ref #17), and Content Collections for type-safe multilingual content management. Next.js carries unnecessary React runtime (~85-120KB) for content-only sites. Hugo's Go template syntax is difficult to learn and incompatible with existing Go templates (Ref #5). Astro is the recommended option if SSG migration becomes necessary.

## F4: Ko-fi is the best donation platform for this use case

Ko-fi charges zero platform fees (only payment processing fees), compared to Buy Me a Coffee's 5% (Ref #8). Multiple Taiwan-based creators already use Ko-fi successfully (Ref #20). Integration is trivial — HTML widget snippet, no backend changes required.

## F5: Buttondown is the optimal newsletter service for developer/technical blogs

API-first design, Markdown native support, free tier for 100 subscribers, no revenue cut (Ref #9). Substack lacks API access and takes 10% revenue cut. Self-hosted SMTP has prohibitive maintenance cost for solo developer.

## F6: gorilla/feeds is a mature, stable RSS generation library

814 GitHub stars, v1.2.0 released 2024-06-17, supports RSS 2.0, Atom, and JSON Feed 1.1 (Ref #10). Compile-time dependency only — no runtime external calls. Integration requires minimal code.

## F7: ECPay Go SDK is not production-ready

The go-ecpay-sdk is marked "work in progress" with stability concerns (Ref #11). ECPay integration requires merchant registration, callback handling, and e-invoice compliance (Ref #12). Complexity is disproportionate to the donation use case for a side project blog.

## F8: SM-2 spaced repetition algorithm is simple to self-implement

SuperMemo API is in early access and adds external dependency (Ref #15). SM-2 algorithm is public domain and can be implemented in under 50 lines of code. Self-implementation is the clear choice for this use case.

## F9: Current architecture scale headroom is substantial

Go + Gin single binary handles low-to-medium traffic (100-5,000 daily PV) without any optimization. MongoDB queries under this load are sub-10ms. SSG advantages only materialize at 100x scale (10,000-50,000 daily PV), which is unlikely for a niche academic science blog in the 1-3 year horizon.

## F10: Incremental improvement (Option A) costs 40-60% less than Astro migration (Option B)

Option A estimated at 18 expected days; Option B would add ~7-12 additional days for Astro learning, setup, migration, and dual deployment. For a solo developer on a side project, this difference represents 3-5 additional calendar weeks.
