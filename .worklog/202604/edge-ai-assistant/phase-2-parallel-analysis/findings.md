# Findings — Phase 2: Parallel Analysis

## Market Analyst (MA) Findings

### MA-F1: Healthcare Digital Assistant Market Is Large and Growing Fast
The healthcare digital assistant market is valued at USD 2.31B (2025) growing to USD 12.7B (2031) at 32.84% CAGR (MA-R1). The healthcare virtual assistant market reaches USD 29.63B by 2032 at 35.08% CAGR (MA-R2). Multiple independent sources cross-validate 30-35% CAGR range. This is a genuine high-growth market.

### MA-F2: Medical Kiosk / Self-Service Terminal Market Is a Meaningful Subsegment
Hospital self-service terminal market: USD 365.54M (2026), patient self-service kiosk market projected to reach USD 3.9B by 2032 at 16.6% CAGR (MA-R4, MA-R14). 68% of hospitals worldwide have at least one self-service terminal (MA-R4). This is the hardware layer where MedEdge SDK would be embedded.

### MA-F3: Taiwan Has 476 Hospitals and 23,421 Clinics
Taiwan's healthcare facility count (2023): 476 hospitals, 23,421 clinics, total 23,896 medical facilities (MA-R5). US has 6,120 hospitals and 6,087 ASCs (MA-R6). These numbers define bottom-up customer counts.

### MA-F4: Smart TV Market Is Massive but AI Is Dominated by Big Tech
Global smart TV market USD 278B (2026), 210M+ TV shipments annually, 88% are smart TVs (MA-R7, MA-R10). AI TV CAGR 23.8% (MA-R8). 55% of new smart TVs already integrate generative AI. Smart TV OS market share: Android TV 35%, WebOS 25%, Tizen 20%, Roku 10% (MA-R20). Google and Samsung dominate AI feature integration.

### MA-F5: Android TV STB Market Is Growing but Modest
Android TV STB market: USD 8,719.76M (2026), CAGR 14% (MA-R11). 37 TV STB suppliers in Taiwan (MA-R11). This is a growing but niche market relative to smart TV.

### MA-F6: Hyro Is the Leading Direct Competitor for Healthcare AI
Hyro: $95M total funding, 50+ health systems, 30M patients, 85% routine interaction automation rate (MA-R12). Pure cloud architecture, no edge deployment, SaaS model. Not an SDK. Weakness: PHI goes to cloud.

### MA-F7: Aisera Was Acquired, Reducing Independent Competition
Aisera: $257.3M revenue (2024), acquired by Automation Anywhere for $1.5B (Nov 2025) (MA-R13). Now part of a broader automation platform, less focused on healthcare-specific innovation. Enterprise pricing ($100K+/yr) excludes mid-market OEMs.

### MA-F8: Nuance/Microsoft Is the Dominant Healthcare AI Player
Nuance DAX Copilot: 600+ health systems, embedded in Epic EHR, $150-300/provider/month (MA-R15). Cloud-only (Azure). Focused on clinical documentation, not patient-facing kiosk interactions. Different use case but could expand.

### MA-F9: OpenAI Launched Healthcare-Specific Offering
OpenAI for Healthcare: GPT-5.2, HIPAA-compliant, deployed at AdventHealth, Cedars-Sinai, UCSF (MA-R16). Cloud-only. Could rapidly become a platform for healthcare AI if they release embedded SDK.

### MA-F10: Google TV Gemini Is Expanding Aggressively
Google announced expanded Gemini features for Google TV at CES 2026, first rolling out to TCL then broader OEM base (MA-R17). Gemini replaces Google Assistant. Google TV used by Hisense, TCL, Sony, Philips, Sharp, Xiaomi. Free platform for OEMs.

### MA-F11: Amazon Alexa+ Reached Samsung TVs
Alexa+ is now built into Samsung TVs, first third-party TV integration (MA-R18). Fire TV redesigned with 30% faster interface. Amazon's platform bundling strategy is aggressive.

### MA-F12: HIPAA 2026 Creates Regulatory Tailwind for Edge Deployment
HIPAA 2026 Security Rule makes encryption mandatory (no longer addressable), requires MFA, 24-hour breach notification (MA-R22). Edge processing of PHI is the simplest compliance path. This is a structural market driver for MedEdge.

### MA-F13: No Existing Player Offers Edge AI + HIPAA + Embedded SDK for Medical Devices
All identified healthcare AI competitors (Hyro, Aisera/Automation Anywhere, Nuance/Microsoft, OpenAI, Suki, Orbita, Clearwave) are cloud-based (MA-R6 through MA-R16, MA-R26, MA-R27). None offer an embedded SDK for medical device OEMs. The edge AI + HIPAA compliance + OEM SDK intersection is unoccupied.

### MA-F14: Voice AI Smart Home Market Is Huge but Platform-Dominated
Voice AI in smart homes: USD 29.52B (2026), CAGR 47.1% (MA-R9). Market is almost entirely captured by Amazon Alexa, Google Assistant/Gemini, Apple Siri. Third-party SDK opportunity is in the gaps these platforms leave.

### MA-F15: Tier-2/Tier-3 TV OEM Customer Pool Is Limited
Taiwan has 17 smart TV companies and 37 STB suppliers (MA-R11). Globally, Tier-2/Tier-3 OEMs include TCL, Hisense (now approaching Tier-1), and many smaller brands. The addressable OEM customer pool for a paid AI SDK is narrow — estimated 50-100 OEMs globally that (a) are not Tier-1, (b) have not fully adopted Google TV/Fire TV, and (c) have budget for AI SDK.

### MA-F16: MediaTek Genio Is a Potential Platform Partner and Potential Threat
MediaTek launched Genio Pro, 420, and 360 at Embedded World 2026 (MA-R24). Partners include SECO, Lantronix, Grinn. Currently focused on chip-level AI inference, not application-layer AI assistants. Could become a distribution partner or could bundle free AI assistant layer with chips.

### MA-F17: Edge AI Market Hitting Mass Market Inflection in 2026
Edge AI market: USD 29.98B (2026), CAGR 21.7% (MA-R21). 2026 is described as the inflection point when OEMs scale from early pilots to broad portfolio refreshes. This creates timing advantage for both MedEdge and HomeEdge.

---

## Technical Architect (TA) Findings

### TA-F1: Edge LLM Inference Is Production-Ready for 1-4B Models on Target Hardware
Gemma 3 1B runs at 2,500 tok/s on mobile GPU (TA-R6). Phi-4-mini 3.8B outperforms GPT-4o on math tasks (TA-R6). Q4_K_M quantization preserves 95%+ capability while reducing memory 4x (TA-R2). Orca-Mini-3B at 6-bit requires 2.2 GiB RAM (TA-R2). Both Case A (512MB+ RAM) and Case B (1-4GB RAM) can run quantized 1B-3B models for intent classification, slot filling, and FAQ responses. Case B has more headroom for 3-4B models.

### TA-F2: MediaTek Genio Platform Provides Strongest Edge AI Ecosystem
Genio Pro 5100 delivers 53 TOPS and 23 tok/s for 7B LLMs (TA-R3). Genio 420 provides 7.2 TOPS with Cortex-A78/A55 (TA-R3). NeuroPilot SDK supports TFLite, ONNX, PyTorch (TA-R4). Sampling Q1 2026, production Q3 2026 (TA-R3). Primary recommended platform partner for both cases.

### TA-F3: Amlogic S928X Is Dominant TV/STB SoC
S928X has 3.2 TOPS NPU, S928X-J has 5 TOPS (TA-R5). Penta-core Cortex-A76/A55. Widely deployed in Android TV boxes and STBs. Case B must support Amlogic alongside MediaTek. The 3.2-5 TOPS NPU is sufficient for 1B model inference but constrains 3B+ models.

### TA-F4: On-Device ASR for Mandarin Is Production-Ready; Taiwanese Hokkien Requires Custom Work
INT8 Whisper tiny/base achieves 60MB checkpoint size and RTF=0.20 (TA-R7). CLiFT-ASR achieves 24.88% CER reduction for Taiwanese Hokkien (TA-R8). Breeze Taigi established benchmarks but no production-ready edge model exists (TA-R8). Mandarin/English ASR can use off-the-shelf Whisper models. Taiwanese Hokkien requires 2-3 months fine-tuning effort with higher CER than Mandarin.

### TA-F5: HIPAA Compliance Module Adds Significant Effort to Case A
HIPAA-compliant software development: $70K-$150K MVP, $45K-$300K compliance, $10K-$30K/year ongoing (TA-R9). Mid-complexity timeline 6-12 months (TA-R9). This is the primary differentiator in effort between Case A and Case B, and simultaneously creates the regulatory moat.

### TA-F6: Matter Integration Is Complex but Manageable with MCPs
Cross-fabric management (Apple/Google/Amazon) increases complexity (TA-R10). Matter Compliant Platforms provide pre-tested commissioning and security (TA-R10). 2026 Alliance Interop Test required (TA-R10). Initial Matter support should target 2-3 device categories.

### TA-F7: Cloud LLM API Costs Dropped 80% — Hybrid Architecture Cost Concerns Eliminated
GPT-4.1 Nano at $0.10/$0.40/MTok; DeepSeek V3.2 at $0.14/$0.28 (TA-R11). 80% price drop since early 2025. Cloud LLM routing costs are no longer a significant concern. Multi-provider routing strategy recommended for resilience.

### TA-F8: llama.cpp Is Optimal Edge Inference Runtime for SDK Use Case
llama.cpp is CPU-first, minimal dependencies, GGUF format, lowest overhead (TA-R12). ONNX Runtime offers broader hardware support but heavier (TA-R12). TFLite strongest mobile ecosystem but limited LLM ergonomics (TA-R12). llama.cpp as base with optional NPU delegation is the recommended approach.

### TA-F9: Far-Field Voice on TV Requires Hardware-Level DSP Support
Far-field ASR requires microphone array beamforming and noise cancellation (TA-R13). Dedicated DSP (e.g., Synaptics AudioSmart) needed for quality far-field (TA-R13). SDK must support both far-field and near-field (remote control mic) input modes. DSP is OEM hardware responsibility, not SDK scope.

### TA-F10: Taiwan FHIR Adoption Accelerating but Legacy HL7 v2 Still Dominant
Taiwan actively implementing FHIR for cross-border PHR (TA-R14). FHIR R6 expected late 2026 (TA-R14). Most Taiwan hospitals still use HL7 v2 or proprietary HIS APIs. HIS Bridge must support both HL7 v2 and FHIR R4+.

---

## UX Strategist (UX) Findings

### UX-F1: 醫療 Kiosk 採用率高但語音 AI Kiosk 無直接可比數據
急診數位登記 kiosk 採用率達 97% (UX-R12)，專科門診 kiosk 採用率達 90% (UX-R13)。但這些數據來自觸控介面 kiosk，語音 AI kiosk 在醫療場域的接受度尚無已發表研究。高齡慢性病患偏好人工服務 (UX-R2)，語音互動可能降低此偏好（說話比觸控更自然），但需實地驗證。

### UX-F2: 台灣超高齡社會對 UX 無障礙設計提出剛性需求
台灣 2025 年底 65+ 人口占 20.06% (UX-R5)。台灣高齡者的數位健康素養障礙包含「認為自己太老」和「難理解線上內容」(UX-R6)。語音互動可降低數位素養門檻，但台語語音辨識準確度僅約 85%（產品定義），對以台語為主要語言的高齡族群構成障礙。

### UX-F3: 2026 年 5 月 HHS 無障礙規則為 MedEdge 創造合規驅動的銷售機會
HHS Section 504 要求接受聯邦資金的醫療機構 kiosk 在 2026 年 5 月 11 日前達 WCAG 2.1 AA (UX-R3)。不合規的罰則包含喪失聯邦資金。MedEdge SDK 若在設計時即內建無障礙合規，可將此作為對美國市場的銷售加速器——幫助不合規 kiosk 快速達標。

### UX-F4: 醫院候診區的語音互動面臨噪音和隱私雙重挑戰
臨床環境的聲學複雜性（HVAC、警報、走廊對話）顯著影響語音辨識準確度 (UX-R4)。醫院候診區 SNR 通常 10-15dB，低於語音辨識理想條件 15dB+。語音輸入 PHI（姓名、身分證號）在公共候診區暴露隱私，不可接受。解法：PHI 改用觸控/IC 卡輸入，語音僅用於非 PHI 互動。

### UX-F5: 客廳是語音助理的最佳場景但電視播放干擾是技術瓶頸
遠場麥克風陣列在 2-5m 距離可達 95%+ 喚醒詞辨識率 (UX-R7)。但電視播放中的語音辨識（自播音干擾 ASR）需要迴聲消除（AEC），這是額外的技術挑戰。2026 年機上盒標配 NPU 提供邊緣推論硬體基礎，但遠場麥克風陣列不是所有機上盒標配——可能需要依賴遙控器麥克風。

### UX-F6: 消費者對智慧家庭隱私的信任度呈兩極化
63% 認為連網裝置「令人毛骨悚然」，75% 不信任數據共享 (UX-R8)。但 53.8% 在透明度改善後願意採用 (UX-R9)。語音助理整體滿意度高達 93% (UX-R15)，顯示隱私顧慮未阻止採用——而是影響信任深度。邊緣推論（語音本地處理）是建立信任的關鍵差異化。

### UX-F7: 台語 ASR 技術快速進步但仍落後國語顯著
CLiFT-ASR 達到 CER 相對基線降低 24.88% (UX-R10)，Breeze Taigi 建立台語 ASR 標準化基準 (UX-R11)。但台語 ASR 因訓練數據有限和缺乏標準化書寫系統，絕對準確度仍顯著落後國語。產品定義的 85% 常用指令準確度和 92%+ 目標在技術上可行但需持續投資。

### UX-F8: HomeEdge 的 UX 可行性高於 MedEdge 但 JTBD Gap 小於 MedEdge
HomeEdge UX Feasibility Score 3.57/5 (Strong) vs. MedEdge 3.29/5 (Needs Work)。客廳語音互動的行為基礎已由 Google/Alexa 建立，容錯空間大。但 MedEdge 的 JTBD gap 更大（功能 2/5、社交 1/5 vs. HomeEdge 功能 3/5、社交 2/5），醫療場域的未滿足需求更強，成功後的護城河更深。

### UX-F9: MedEdge 的 UX Kill Risk 集中在高齡者完成率和醫療噪音環境
若高齡病患的 AI kiosk 完成率低於 40%（低於觸控 kiosk 基線），核心用戶群無法使用產品。醫院噪音環境的語音辨識錯誤率超過 15% 可導致掛錯科引發醫療糾紛。這兩個風險需要在 MVP 階段透過實地測試驗證。

### UX-F10: HomeEdge 的 UX Kill Risk 集中在手機替代效應和在地 API 穩定性
「用手機 app 叫外送比對電視說話更方便」的替代效應是 HomeEdge 的存亡威脅。在地服務 API（Uber Eats、NHI 等）的穩定性和可用性不受 SDK 控制。設計「電視獨有體驗」（大螢幕家庭共享、語音投票點餐）是緩解手機替代效應的關鍵。
