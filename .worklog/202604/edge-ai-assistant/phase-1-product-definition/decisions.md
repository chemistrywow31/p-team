# Decisions — Phase 1: Product Definition

## D1: Entry Strategy — SDK/Middleware First, Reference Design Second

**Decision**: Pursue Model A (SDK/middleware to OEMs) as the primary entry strategy. Do not pursue Model B (complete solution with hardware partner) in Phase 1.

**Rationale**: SDK/middleware has lower capital requirements (~USD 500K-1M for MVP vs. USD 3-5M for hardware partnership), faster iteration cycles (weeks vs. months), and horizontal scalability across device categories. Based on Finding F10.

**Alternatives rejected**:
- Complete solution (Model B): Requires 12-18 months hardware partnership establishment before first revenue. Capital-intensive. Rejected for Phase 1 but viable for Phase 2.
- Platform model: User explicitly excluded this. Confirmed in R28.

**Evidence**: F10 (entry strategy analysis), F6 (MediaTek as potential platform partner for future reference designs).

**Downstream impact**: Shapes target customer definition (OEM engineers and product managers, not end consumers), pricing model (per-device license + cloud API usage fees), and go-to-market (B2B sales, not consumer marketing).

## D2: Target Customer — Tier-2/Tier-3 Device OEMs in Taiwan, Then US

**Decision**: Primary target is Tier-2/Tier-3 device manufacturers in Taiwan who lack in-house AI R&D capability. US market as Phase 2 expansion.

**Rationale**: Tier-1 OEMs (Samsung, LG, Sony) build their own AI platforms and will not adopt third-party SDKs (Finding F2, F11). Tier-2/Tier-3 OEMs in Taiwan are the founder's home market with existing industry connections, and they face competitive pressure to add AI features without the R&D budget to build in-house.

**Alternatives rejected**:
- Targeting Tier-1 OEMs: They self-build (F2). Would be a dead-end sales effort.
- Starting with US market: No established network. Higher CAC. Rejected for Phase 1, planned for Phase 2.

**Evidence**: F2 (Tier-1 self-build), F3 (Taiwan market context), F11 (Tier-2/3 opportunity).

**Downstream impact**: Product must be easy to integrate (low friction SDK), documentation must support Mandarin and English, pricing must be accessible to mid-market OEMs.

## D3: Vertical Prioritization — Healthcare First, Then Smart Home, POS Last

**Decision**: Prioritize healthcare (hospital kiosk/terminal) as the first vertical, smart home/TV second, advanced POS third.

**Rationale**: Healthcare virtual assistant market has the highest CAGR (30.1% per F4) and the strongest differentiation potential (Big Tech voice assistants are weak in healthcare-specific workflows). Healthcare also commands the highest per-device pricing due to compliance value. Despite higher regulatory complexity (F8), the barriers create a moat against casual competitors.

**Alternatives rejected**:
- TV-first: Big Tech dominates (F2, F12). Differentiation is difficult.
- POS-first: Mature market with entrenched incumbents (F5). Low margin.

**Evidence**: F4 (healthcare growth), F7 (Big Tech weakness in verticals), F8 (regulatory barrier as moat).

**Downstream impact**: Regulatory compliance (HIPAA, TFDA) becomes a mandatory capability, not optional. Increases MVP timeline by 2-3 months but creates defensibility.

## D4: Architecture — Hybrid Edge + Cloud

**Decision**: Use a hybrid architecture with edge inference for low-latency/privacy-sensitive tasks and cloud LLM API for complex reasoning.

**Rationale**: Edge-only cannot match cloud model quality for complex tasks. Cloud-only fails on latency (<10ms edge vs. 200-1000ms cloud) and privacy (PHI must not leave device in healthcare). Hybrid captures both advantages. Based on Finding F9.

**Alternatives rejected**:
- Edge-only: Quality ceiling too low for complex medical or scheduling tasks.
- Cloud-only: Latency and privacy issues, especially in healthcare with PHI requirements (F8).

**Evidence**: F9 (technical performance comparison), F8 (PHI privacy requirements).

**Downstream impact**: SDK must support both on-device inference engine and cloud API routing. Architecture complexity increases but creates genuine differentiation.

## D5: DVF Assessment — Proceed with CONDITIONAL GO

**Decision**: DVF scores are Desirability 4/5, Viability 3/5, Feasibility 3/5. No dimension scores 1. Proceed with full analysis — no early kill signal.

**Rationale**: Desirability is strong (large growing market, OEMs need AI features). Viability is moderate (B2B SDK model is proven but customer acquisition in hardware OEM space is slow). Feasibility is moderate (hybrid architecture is complex but founder has deep AI/NLP expertise).

**Alternatives rejected**:
- Early kill: No dimension scores below 2. Market signals are positive.

**Evidence**: F1-F5 (market data), F9-F10 (technical feasibility), R28 (founder capability).

**Downstream impact**: All specialist analyses should proceed. Viability and Feasibility warrant deeper investigation by Financial Analyst and Technical Architect respectively.

## D6: Regulatory Complexity — HIGH

**Decision**: Flag regulatory complexity as HIGH due to healthcare vertical prioritization.

**Rationale**: Healthcare use cases trigger FDA SaMD (Software as a Medical Device) oversight, TFDA AI medical device guidelines, and HIPAA compliance requirements. Even if the AI assistant only schedules appointments (not diagnoses), the integration with hospital systems and handling of PHI triggers HIPAA. The TFDA requirement for local clinical data adds Taiwan-specific burden.

**Alternatives rejected**:
- MEDIUM: Would be appropriate only if healthcare were deprioritized to Phase 2+. Since healthcare is the lead vertical (D3), HIGH is mandatory.

**Evidence**: F8 (regulatory analysis), R21-R23 (regulatory sources).

**Downstream impact**: Legal and compliance costs must be factored into financial model. MVP timeline extends. But this creates a regulatory moat.

## D7: Split Combined Product Definition into Two Independent Cases

**Decision**: Split the single EdgeMind product definition into two independent cases: Case A (MedEdge — 醫療院所 AI 助理) and Case B (HomeEdge — 個人電視 AI 助理). Each case receives its own product definition document, independent analysis, and separate pipeline evaluation.

**Rationale**: Planning Director determined (per user request) that the healthcare and smart TV verticals have fundamentally different competitive landscapes, customer behaviors, regulatory environments, and value propositions. Evaluating them as a single product conflates two distinct risk profiles — healthcare is HIGH regulatory / strong moat / smaller initial TAM, while smart TV is LOW-MEDIUM regulatory / weaker moat / larger TAM but intense Big Tech competition. Combined evaluation obscured the fact that each vertical requires different go-to-market strategies, pricing models, and success metrics.

**Alternatives rejected**:
- Keep combined document with vertical sections: Rejected because downstream specialists (Market Analyst, Financial Analyst) need clean, single-vertical inputs to produce accurate analyses. A combined document forces artificial averaging of risk scores and muddled competitive positioning.
- Split into three cases (add POS): Rejected because POS was already deprioritized in D3 (mature market with dominant incumbents). Two cases cover the viable verticals.

**Evidence**: D3 (vertical prioritization analysis), F2 (Tier-1 self-build in TV), F4 (healthcare growth), F5 (POS incumbents), F8 (regulatory divergence between verticals).

**Downstream impact**: All specialist agents (Market Analyst, UX Strategist, Technical Architect, Financial Analyst, Operations Planner, Marketing Strategist) must now produce separate analyses for each case. Risk Analyst produces separate risk assessments. Report Synthesizer produces separate reports. Pipeline runs in parallel for both cases or sequentially per coordinator decision.

## D8: Case A (Healthcare) — Rebranded as MedEdge, DVF: 4/3/3

**Decision**: Healthcare AI assistant case rebranded as "MedEdge" with DVF scores Desirability 4/5, Viability 3/5, Feasibility 3/5. CONDITIONAL GO with three conditions: (1) 3+ OEM/hospital IT interviews; (2) TFDA non-SaMD confirmation; (3) HIPAA BAA cost estimation.

**Rationale**: Healthcare vertical has the strongest growth signals (CAGR 30-33% for healthcare virtual assistants per Mordor Intelligence and Research Nester). Edge deployment provides genuine differentiation (PHI local processing) that cloud-only competitors cannot match. Regulatory complexity is HIGH but creates moat. Primary risk is long sales cycle and limited Taiwan medical OEM pool.

**Evidence**: Mordor Intelligence healthcare digital assistants market (USD 2.31B → 12.7B, CAGR 32.84%), Research Nester healthcare virtual assistants (CAGR 30.1%), HIPAA 2026 Security Rule mandatory encryption update (Medcurity), TFDA 2025 AI guidelines (CISEMA).

## D9: Case B (Smart TV) — Rebranded as HomeEdge, DVF: 3/2.5/4

**Decision**: Smart TV AI assistant case rebranded as "HomeEdge" with DVF scores Desirability 3/5, Viability 2.5/5, Feasibility 4/5. CONDITIONAL GO with two conditions: (1) 5+ Tier-2/Tier-3 OEM interviews validating willingness to pay; (2) clear differentiation list vs. Google TV free AI.

**Rationale**: Smart TV market is large (USD 278B globally) but dominated by Big Tech platforms offering free AI. Viability scored 2.5 (lowest among the two cases) because Tier-2/Tier-3 OEMs have a free alternative (Google TV/Fire TV) that satisfies 70-80% of AI feature needs. The unique value is Taiwan localization depth (NHI, Taiwanese ASR, local services) and brand/data sovereignty — but these may not justify paid SDK fees for price-sensitive OEMs. Feasibility is highest at 4/5 because no regulatory barriers exist beyond basic privacy law.

**Evidence**: Market.us AI TV CAGR 23.8%, Fact.MR smart TV market USD 278B (2026), Fortune Business Insights STB market CAGR 3.25%, Consumer Reports Gemini replacing Google Assistant (2025), Samsung Vision AI multi-agent platform (2025).

## D10: Pricing Differentiation Between Cases

**Decision**: Healthcare SDK (MedEdge) priced at USD 30K-80K per device model (premium for compliance value); Smart TV SDK (HomeEdge) priced at USD 8K-30K per device model (competitive with consumer electronics margins).

**Rationale**: Healthcare OEMs accept higher per-unit costs because HIPAA/TFDA compliance has independent value — the SDK saves 3-6 months of compliance building. Consumer electronics OEMs operate on thin margins (3-8%) and have free alternatives (Google TV), requiring aggressive pricing. HomeEdge compensates with higher volume and in-service commission revenue model.

**Alternatives rejected**:
- Uniform pricing across verticals: Rejected because willingness-to-pay is structurally different between healthcare and consumer electronics.

**Evidence**: F8 (regulatory compliance cost savings), F5 (consumer electronics margin pressure), market pricing analogies from Twilio/Agora B2B SDK models.
