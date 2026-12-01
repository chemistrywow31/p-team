# Findings — Phase 1: Product Definition

## F1: Edge AI Market is Large and Growing Rapidly (References R1-R4)

The global edge AI market is estimated between USD 23.3B and USD 35.81B in 2025 depending on source, with CAGR projections of 23-33%. This is a large, high-growth market. The variance in estimates reflects different scope definitions (hardware-only vs. hardware+software+services). The market is projected to reach USD 143-386B by 2034. This growth is driven by IoT expansion, real-time processing demand, and data privacy requirements.

## F2: Smart TV Manufacturers Already Integrating AI Assistants (References R5-R8)

Samsung, TCL, LG, and Sony are building AI assistants directly into TVs. Samsung's Vision AI Companion and multi-AI agent platform (integrating Copilot and Perplexity) represents the state of the art. 55% of new smart TVs in 2025 integrate generative AI features. This means Tier-1 TV manufacturers are building in-house — they are NOT looking for third-party SDK solutions. The opportunity for an SDK play exists primarily with Tier-2/Tier-3 manufacturers who lack AI R&D capability.

## F3: Taiwan Smart TV Market is Small but Growing (Reference R9)

Taiwan's smart TV market was USD 2.23B in 2024 with 12.07% CAGR. It accounts for only 0.88% of the global smart TV market. This is a niche starting market — viable for initial validation but insufficient for venture-scale returns alone. The US market is necessary for growth.

## F4: Healthcare Kiosk/AI Assistant Market Has Strong Growth (References R10-R13)

Medical kiosk market: USD 1.5B (2025) → USD 6.7B (2037). Healthcare virtual assistants: USD 1.7B (2025) → USD 19.5B (2035), CAGR 30.1%. The healthcare vertical is the highest-growth opportunity among the three device categories (TV, hospital, POS). The virtual assistant sub-market's 30.1% CAGR is the strongest growth signal.

## F5: POS Market is Mature with Dominant Incumbents (References R14-R15)

Restaurant POS market: USD 25.1B (2025). Square (28.10%), Toast (23.52%), Clover (6.65%) dominate. These incumbents are already integrating AI features (Toast Intelligence launched March 2025). Penetrating this market as an AI middleware layer faces entrenched competitors who own the full stack. The opportunity here is in advanced/specialized POS (hospital billing, high-end retail) where incumbents are weaker.

## F6: MediaTek Provides Potential Platform Partnership in Taiwan (References R16-R17)

MediaTek's Genio platform (Genio Pro, Genio 420, Genio 360) targets IoT and smart home. MediaTek demonstrated a fully connected smart home at Computex 2025 with on-device AI agents. MediaTek is a chipmaker, not an application-layer AI assistant provider — this creates a partnership opportunity where this product provides the AI assistant software running on MediaTek's hardware platform.

## F7: Amazon and Google Control the Consumer Voice Assistant Ecosystem (Reference R18)

Amazon's Alexa+ (2025) and Google's Gemini for Home represent massive platform investments from Big Tech. Competing directly with Alexa or Google Assistant on general-purpose consumer voice assistance is not viable. The defensible position must be in vertical-specific intelligence (healthcare, hospitality) or in markets where Big Tech has weak distribution (Taiwan B2B).

## F8: Regulatory Complexity is HIGH for Healthcare Use Cases (References R21-R23)

Taiwan TFDA implemented AI medical device guidelines (Aug 2025) requiring local clinical data. US FDA requires TPLC approach for AI-enabled device software. HIPAA compliance requires AES-256 encryption, role-based access, audit logs, BAAs. An AI assistant that handles medical appointment scheduling or provides any health-related information triggers both TFDA and FDA regulatory requirements. This significantly increases time-to-market and compliance cost for healthcare deployments.

## F9: Edge AI Has Genuine Technical Advantages Over Cloud-Only (References R24-R25)

Quantized 4-7B parameter models achieve 90-95% of cloud model accuracy with 50-80% less inference energy. Edge inference delivers <10ms latency for small model blocks vs. 200-1000ms for cloud API round-trips. Privacy advantage: no PHI or personal data leaves the device. The hybrid architecture (edge for fast/private inference + cloud API for complex reasoning) provides a genuine technical differentiation over pure-cloud solutions.

## F10: SDK/Middleware Model is the Right Entry Strategy (References R16-R19, R28)

User identified two models: (A) SDK/middleware to OEMs, or (B) complete solution with hardware partners. Finding: Model A (SDK) has lower capital requirements, faster iteration cycles, and scales across device categories. Model B requires hardware partnerships that take 12-18 months to establish. Recommendation: Start with SDK/middleware, evolve to reference designs (a bridge between A and B) once market fit is validated.

## F11: Tier-1 OEMs Self-Build; Tier-2/Tier-3 OEMs are the Target (References R5-R8, R16)

Samsung, LG, Sony, and TCL are building their own AI platforms. They will not adopt a third-party SDK. The target customer segment is Tier-2/Tier-3 device manufacturers in Taiwan and Southeast Asia who lack AI R&D teams but need to compete with AI-enabled features. Examples: Taiwan's ODM/OEM TV manufacturers, regional hospital equipment vendors, specialized POS hardware makers.

## F12: The "Family Secretary" Use Case Overlaps with Big Tech Territory (References R7, R18)

Samsung Vision AI Companion and Google Gemini for Home already provide family-oriented AI assistant features on TVs. Competing head-to-head on this use case is inadvisable. The family secretary use case should be reframed: instead of competing with Big Tech on general Q&A, focus on localized services (Taiwan-specific service integrations: NHI system, local restaurant booking, Mandarin/Taiwanese language optimization) that Big Tech assistants handle poorly.

## F13: Healthcare and Smart TV Verticals Require Independent Evaluation (References R28, R47, F2, F4, F5, F8)

The combined EdgeMind product definition conflated two verticals with fundamentally different profiles. Healthcare: HIGH regulatory (HIPAA, TFDA, potential FDA), strong moat via compliance, CAGR 30-33%, smaller initial TAM, long sales cycle (6-18 months), zero Big Tech competition in embedded edge AI. Smart TV: LOW-MEDIUM regulatory (privacy only), weak moat (in-local services replicable in 6-12 months), large TAM but Big Tech dominates with free platforms (Google TV, Fire TV), shorter sales cycle but intense price competition. Evaluating as one product obscured these structural differences and prevented accurate risk scoring.

## F14: HIPAA 2026 Security Rule Strengthens Edge Deployment Value Proposition (References R30, R31)

The 2026 HIPAA Security Rule update changed encryption from "addressable" to "mandatory" for all ePHI processed by AI systems. This strengthens the case for edge-based PHI processing — local processing is the most direct compliance path because PHI never leaves the device. Cloud-based alternatives (Hyro, Aisera, CompliantChatGPT) must now demonstrate end-to-end encryption for all data in transit and at rest, increasing their compliance burden. Edge deployment's privacy advantage has shifted from "nice-to-have" to "compliance-simplifier."

## F15: Taiwan Digital Health Investment Creates Tailwind for Healthcare Case (References R34, R35, R36)

Taiwan's "Healthy Taiwan Deepening Project" (2025-2029) invests USD 1.63B in NHI sustainability and digital transformation. Multiple Taiwan hospitals achieved HIMSS Stage 7 certification in 2025. MOHW is driving FHIR standardization. Taiwan healthcare IT software market: USD 12.8B (2025), CAGR 13.7%. This creates a government-funded tailwind for healthcare digitalization, including AI-enabled patient services. However, the draft AI Fundamental Law (Aug 2025) adds regulatory uncertainty.

## F16: Smart TV Market Has Free Platform Alternatives That Compress SDK Pricing (References R37, R38, R40, R41, R42)

Global smart TV market USD 278B (2026). But Google TV and Amazon Fire TV offer free platforms with built-in AI (Gemini, Alexa+). Tier-2/Tier-3 OEMs have a "free but constrained" option that satisfies 70-80% of AI feature needs. The set-top box market CAGR is only 3.25%, indicating slow growth. 65% of 25-49 year olds use voice assistants daily, but TV-specific AI usage rates are lower. The competitive pressure from free platforms means a paid SDK must demonstrate clear, high-value differentiation (localization, brand sovereignty, data ownership) to justify its cost.

## F17: Healthcare Competitors Are Cloud-Only — No Edge SDK Exists (References R31, R32)

Current HIPAA-compliant AI assistants in healthcare (Hyro, Aisera, CompliantChatGPT) are exclusively cloud-based SaaS platforms. None offers an embeddable edge SDK for medical device OEMs. This represents a genuine market gap — "HIPAA-compliant embedded edge AI for medical kiosks/terminals" is an unoccupied product category. The gap exists because cloud SaaS is technically simpler and serves hospital IT directly, but does not address OEMs who need to embed AI in their devices.

## F18: Set-Top Box NPU Hardware Enables Edge AI Without Premium Components (References R44, R45)

2026 set-top box standards now include NPU (Neural Processing Unit) as standard — Amlogic S928X with AI-SR, Qualcomm Dragonwing QCS8550 with advanced AI capabilities. This means the hardware for edge AI in consumer entertainment devices is already available and cost-competitive. The SDK does not need to convince OEMs to upgrade hardware — edge AI runs on existing chipset roadmaps. This is a significant feasibility advantage for the smart TV case.
