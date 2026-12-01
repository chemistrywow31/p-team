# Decisions — Phase 2: Parallel Analysis

## Market Analyst (MA) Decisions

### MA-D1: MedEdge Market Validation Score — 3.8/5 (Above Gate Threshold)
**Decision**: Assign MedEdge a market validation score of 3.8/5, well above the 2.5 intermediate gate threshold.
**Rationale**: Healthcare digital assistant market is large (USD 2.31B 2025, CAGR 32.84%), growing fast, and the "edge AI + HIPAA + OEM SDK" niche is genuinely unoccupied. HIPAA 2026 mandatory encryption creates structural tailwind. Primary risk is limited addressable customer count in Taiwan (476 hospitals) and long sales cycles (6-18 months).
**Alternatives considered**: Score of 4.0+ rejected because key PMF assumptions (OEM willingness to pay for SDK vs. cloud SaaS) remain unvalidated by customer interviews. Score of 3.0 rejected because the competitive white space and regulatory tailwind are unusually strong.
**Evidence**: MA-F1, MA-F2, MA-F3, MA-F12, MA-F13.
**Downstream impact**: Supports CONDITIONAL GO at intermediate gate for MedEdge.

### MA-D2: HomeEdge Market Validation Score — 2.5/5 (At Gate Threshold, Borderline)
**Decision**: Assign HomeEdge a market validation score of 2.5/5, exactly at the intermediate gate threshold.
**Rationale**: Smart TV market is massive but dominated by free Big Tech platforms (Google TV, Fire TV, Roku). The addressable customer pool (Tier-2/Tier-3 OEMs willing to pay for AI SDK instead of using free platforms) is narrow. Google's CES 2026 Gemini expansion directly compresses the opportunity window. The 10x advantage exists only in Taiwan localization depth, which is a narrow moat.
**Alternatives considered**: Score of 3.0 rejected because the free-vs-paid competitive asymmetry is severe — Google TV offers 70-80% of AI features for free. Score of 2.0 rejected because the Taiwan localization gap is real and 37 STB suppliers in Taiwan represent a nonzero addressable market.
**Evidence**: MA-F4, MA-F5, MA-F10, MA-F11, MA-F14, MA-F15.
**Downstream impact**: HomeEdge sits exactly at the gate threshold. Planning Director must decide whether to proceed with CONDITIONAL GO (requiring OEM interview validation) or HOLD. Market fundamentals alone do not justify strong GO.

### MA-D3: Healthcare Has Structurally Stronger Market Fundamentals Than Smart TV
**Decision**: MedEdge has fundamentally stronger market positioning than HomeEdge across all five assessed dimensions: market growth, competitive white space, moat durability, regulatory tailwind, and willingness-to-pay.
**Rationale**: Healthcare has 32.84% CAGR with unoccupied "edge + HIPAA + SDK" niche, regulatory moat, and premium pricing (USD 30-80K/device model). Smart TV has 11.8% CAGR (or 23.8% for AI TV segment) with free Big Tech competition, shallow moat, and price-sensitive OEMs (USD 8-30K/device model, competing against free).
**Evidence**: Cross-case comparison of MA-F1 vs MA-F4, MA-F13 vs MA-F14, MA-F12 vs MA-F10.
**Downstream impact**: Resource allocation should prioritize MedEdge if forced to choose. HomeEdge should proceed only if OEM interviews validate willingness-to-pay.

---

## Technical Architect (TA) Decisions

### TA-D1: Recommend Hybrid Edge + Cloud Architecture for Both Cases
**Decision**: Adopt Architecture Option B (Hybrid edge + cloud) as the primary architecture for both MedEdge and HomeEdge. Edge handles intent classification, slot filling, PHI-sensitive processing, and offline-capable core functions. Cloud handles complex reasoning, content generation, and knowledge-intensive queries.
**Rationale**: Edge-only (Option A) fails on quality ceiling for complex tasks — quantized 1-3B models cannot match cloud model reasoning on multi-step scheduling or medical information synthesis. Cloud-only (Option C) fails on latency (<10ms edge vs. 200-1000ms cloud), privacy (HIPAA PHI), and offline resilience. Hybrid captures both advantages. Cloud LLM costs have dropped 80% since early 2025 (TA-F7), making the hybrid cost structure viable.
**Alternatives rejected**: Edge-only: quality insufficient for complex queries. Cloud-only: HIPAA violation risk for Case A, latency unacceptable for voice interaction.
**Evidence**: TA-F1, TA-F7, TA-R2, TA-R11.
**Downstream impact**: SDK architecture must include intelligent routing layer (edge vs. cloud decision engine), graceful degradation when cloud unavailable, and PHI classification module for Case A.

### TA-D2: Use llama.cpp as Primary Edge Runtime with NeuroPilot NPU Delegation
**Decision**: Use llama.cpp as the primary edge inference runtime. Add NeuroPilot NPU delegation for MediaTek platforms and ONNX Runtime as compatibility layer for non-MediaTek SoCs (Amlogic, Realtek).
**Rationale**: llama.cpp offers lowest overhead, CPU-first execution, GGUF quantized model support, and minimal dependencies (TA-F8). NeuroPilot provides hardware acceleration on MediaTek NPUs (TA-F2). ONNX Runtime enables broader SoC compatibility (TA-R12). This layered approach maximizes performance on MediaTek while maintaining portability.
**Alternatives rejected**: ONNX-only: heavier runtime, less LLM-optimized. TFLite-only: limited LLM support, no GGUF. Custom runtime: 6+ months development, no ecosystem.
**Evidence**: TA-F2, TA-F3, TA-F8, TA-R12.
**Downstream impact**: SDK HAL (Hardware Abstraction Layer) must abstract runtime backends. Model distribution must use GGUF format with optional ONNX conversion.

### TA-D3: Use Whisper-Based ASR with Fine-Tuned Taiwanese Hokkien Model
**Decision**: Use Whisper tiny/base (INT8 quantized) for on-device Mandarin and English ASR. Invest in fine-tuning a Taiwanese Hokkien model based on CLiFT-ASR/Breeze Taigi research. Cloud ASR as fallback for complex/noisy audio.
**Rationale**: Whisper INT8 is 60MB, RTF=0.20, production-ready for Mandarin/English (TA-F4). Taiwanese Hokkien has no off-the-shelf edge model but research baselines exist (TA-R8). Cloud fallback handles edge cases. This matches the hybrid architecture pattern.
**Alternatives rejected**: Cloud-only ASR: latency + PHI risk (Case A). Google Speech API: vendor lock-in, no edge option. Azure Speech: no Taiwanese Hokkien.
**Evidence**: TA-F4, TA-R7, TA-R8.
**Downstream impact**: 2-3 months dedicated effort for Hokkien model fine-tuning. Model accuracy target: 85% for 200 common commands (MVP), 92%+ for v1.2.

### TA-D4: Case A Technically Riskier but Higher-Value; Case B Technically Easier but Competitively Riskier
**Decision**: Case A (MedEdge) has higher technical complexity (HIPAA, HIS integration, medical-grade reliability) but lower competitive technical risk (no existing edge AI HIPAA SDK). Case B (HomeEdge) has lower technical complexity (no regulatory constraints) but higher competitive risk (Big Tech platforms evolving rapidly).
**Rationale**: Case A's extra 3-4 months for HIPAA compliance (TA-F5) and HIS integration is development effort that creates moat. Case B's faster MVP timeline (TA-F6) is offset by the risk that Google/Amazon close the feature gap before market traction is established.
**Evidence**: TA-F1 through TA-F10, cross-case analysis.
**Downstream impact**: If forced to choose one case, MedEdge has better risk-adjusted technical feasibility. If pursuing both, shared SDK core enables ~40% code reuse.

### TA-D5: Shared SDK Core Architecture — ~40% Reusable Between Cases
**Decision**: Design the SDK with a shared core (edge inference engine, cloud routing, HAL, voice pipeline, Studio tool framework) and vertical-specific modules (HIPAA compliance, HIS Bridge for Case A; Matter integration, local services connector for Case B).
**Rationale**: Both cases use the same edge inference runtime, cloud LLM routing, ASR/TTS pipeline, and OEM white-label framework. The shared core represents ~40% of total development effort. Vertical modules represent ~60% and are case-specific.
**Evidence**: Architecture analysis across both cases.
**Downstream impact**: Shared team of 3-4 core engineers + 2-3 vertical specialists per case. Total team size 6-8 if pursuing both cases simultaneously.

---

## UX Strategist (UX) Decisions

### UX-D1: MedEdge UX Feasibility Score — 3.29/5 (Needs Work, But Viable with Mitigation)
**Decision**: 分配 MedEdge UX 可行性分數 3.29/5，處於「需要改善」區間但不構成 kill signal。
**Rationale**: 醫療場域的語音互動面臨噪音、隱私、高齡者數位素養三重挑戰（UX-F4, UX-F2），但觸控+語音雙通道設計、NHI IC 卡自動驗證、PHI 本地處理可有效緩解。醫療 kiosk 的既有高採用率（90-97%，UX-F1）證明病患接受自助服務。核心 UX 風險需在 MVP 階段透過實地測試驗證。
**Alternatives considered**: 3.5+ 分被拒絕——醫院候診區噪音和公共空間語音輸入 PHI 的隱私問題是實質挑戰，不應被低估。2.5 分被拒絕——語音+觸控雙通道設計和邊緣低延遲提供了足夠的 UX 基礎。
**Evidence**: UX-F1, UX-F2, UX-F3, UX-F4, UX-F9.
**Downstream impact**: MedEdge MVP 必須包含觸控 fallback（語音為加速選項非唯一路徑）。實地 UX 測試為必要投資。

### UX-D2: HomeEdge UX Feasibility Score — 3.57/5 (Strong)
**Decision**: 分配 HomeEdge UX 可行性分數 3.57/5，處於「強」區間的下端。
**Rationale**: 客廳語音互動的行為基礎已由 Google/Alexa 建立（UX-F5），消費場景容錯空間大（UX-F6），消費者語音助理滿意度達 93%（UX-R15）。核心風險是「手機替代效應」（UX-F10）而非技術 UX 問題。
**Alternatives considered**: 4.0 分被拒絕——手機替代效應是實質威脅，且台語 ASR 準確度不足對核心差異化群體（高齡台語使用者）構成障礙。3.0 分被拒絕——客廳場景的語音互動技術和行為基礎已充分成熟。
**Evidence**: UX-F5, UX-F6, UX-F7, UX-F8, UX-F10.
**Downstream impact**: HomeEdge MVP 可在 3-4 個月內交付，先於 MedEdge 驗證 SDK 開發流程和 OEM 整合體驗。

### UX-D3: PHI 觸控/語音分流為 MedEdge 的必要互動設計決策
**Decision**: MedEdge SDK 的互動設計必須將 PHI 資料輸入（姓名、身分證號、病歷號）限制為觸控/IC 卡輸入，語音僅用於非 PHI 互動（科別選擇、候診查詢、衛教提問）。
**Rationale**: 醫院候診區為公共空間，語音輸入 PHI 將暴露病患隱私——其他候診者可聽見姓名和身分證號（UX-F4）。NHI IC 卡自動身份驗證可消除最敏感的輸入需求。此決策影響 SDK 架構——需支援同一對話流程中語音和觸控的交替輸入。
**Evidence**: UX-F4（噪音和隱私雙重挑戰）, UX-R3（WCAG 無障礙要求包含替代互動模式）。
**Downstream impact**: 已向 Technical Architect 發送架構訊號——SDK 需支援「混合輸入模式」。此決策也影響 MedEdge Studio 的對話流程設計工具——需支援「此步驟僅觸控」的節點標記。

### UX-D4: HomeEdge 優先作為 UX 快速驗證案例，MedEdge 為高價值後續案例
**Decision**: 若資源限制下需排序，建議 HomeEdge 先行（3-4 個月 MVP）作為 SDK 開發和 OEM 整合 UX 的快速驗證，再將學習遷移至 MedEdge。
**Rationale**: HomeEdge 的 UX 複雜度為 Medium（消費電子容錯高、無法規壓力），MedEdge 為 High（醫療零容忍+合規確認流程）。先在低風險場景驗證 SDK 的 UX 基礎設施（語音管線、白標化、Studio 工具），再挑戰醫療場域（UX-F8）。但 MedEdge 的 JTBD gap 更大、護城河更深，長期價值更高。
**Evidence**: UX-F8（跨案例 UX 比較）, UX-F9 vs. UX-F10（風險比較）。
**Downstream impact**: 此建議為 UX 視角的排序意見，最終決策權在 Planning Director。若雙案並進，共用核心 UX 元件（語音管線、白標框架、Studio 工具）可加速兩案開發。

### UX-D5: 台語 ASR 為兩案共享的長期 UX 投資，MVP 階段限定高頻指令集
**Decision**: 台語語音辨識在兩案的 MVP 階段均限定為高頻指令集（MedEdge 50 條、HomeEdge 30 條），目標準確率 85%。Full product 階段擴展至 200 條指令，目標 92%+。
**Rationale**: 台語 ASR 是兩案的核心差異化（Big Tech 不投資的在地化深度），但技術成熟度不足以支撐開放式台語對話（UX-F7）。限定指令集可將準確率維持在可接受範圍，同時收集使用數據改善模型。
**Evidence**: UX-F7（台語 ASR 技術現況）, UX-R10, UX-R11.
**Downstream impact**: SDK 的語音管線需支援「指令集模式」（受限詞彙辨識）和「開放式模式」（國語/英語），並可在兩模式間無縫切換。
