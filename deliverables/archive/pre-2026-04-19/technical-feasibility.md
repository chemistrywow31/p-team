# 技術可行性評估：MedEdge (Case A) + HomeEdge (Case B)

---

**Confidence Level（信賴度）**: Medium — 核心結論建立在多個已驗證的技術基準之上：邊緣 LLM 推論性能數據來自 ARM 官方基準測試和學術論文（ACM、arXiv），SoC 規格來自 MediaTek 和 Amlogic 官方發佈，ASR 性能數據來自 MLCommons 和量化研究。主要不確定性在於：(1) 量化 1-3B 模型在醫療場域特定任務（掛號意圖辨識、PHI 實體提取）的實際準確度尚未在目標硬體上驗證；(2) 台灣主流 HIS 系統的 API 整合複雜度需實際 POC 確認；(3) 台語 ASR 邊緣模型的可用性和準確度處於研究階段。

**Falsification Condition（否證條件）**: 若量化 1B 模型在 ARM Cortex-A55 + 512MB RAM 硬體上無法達到 5 tok/s 以上的推論速度（導致語音互動回應延遲超過 3 秒），或若 HIPAA 2026 安全規則的「邊緣處理」合規路徑被 HHS 裁定不適用於嵌入式醫療裝置場景，則混合式邊緣+雲端架構的核心前提將被否證。

**Data Sources（資料來源）**:
- [ARM Newsroom — Llama 3.3 70B on Arm Neoverse](https://newsroom.arm.com/blog/arm-neoverse-llama-3-3-70b-model) [retrieved 2026-04-05]
- [ACM — Sustainable LLM Inference for Edge AI](https://dl.acm.org/doi/10.1145/3767742) [retrieved 2026-04-05]
- [CNX Software — MediaTek Genio Pro 5100 and Genio 420](https://www.cnx-software.com/2026/03/12/mediatek-50-tops-genio-pro-5100-cortex-x925-x4-a720-soc-7-2-tops-genio-420-cortex-a78-a55-soc-for-aiot-applications/) [retrieved 2026-04-05]
- [CNX Software — Amlogic S928X specifications](https://www.cnx-software.com/2023/02/28/amlogic-s928x-specifications-a-penta-core-arm-cortex-a76-a55-soc-with-mali-g57-gpu-3-2-tops-npu/) [retrieved 2026-04-05]
- [Local AI Master — Best SLMs March 2026](https://localaimaster.com/blog/small-language-models-guide-2026) [retrieved 2026-04-05]
- [arXiv — Quantization for Whisper Models](https://arxiv.org/html/2503.09905v1) [retrieved 2026-04-05]
- [arXiv — CLiFT-ASR for Taiwanese Hokkien](https://arxiv.org/html/2511.06860) [retrieved 2026-04-05]
- [arXiv — Breeze Taigi: Taiwanese Hokkien Speech](https://arxiv.org/html/2603.19259) [retrieved 2026-04-05]
- [Arkenea — HIPAA-Compliant App Development 2026](https://arkenea.com/blog/guide-hipaa-compliance/) [retrieved 2026-04-05]
- [FortnexShield — HIPAA Compliance Cost 2026](https://fortnexshield.com/hipaa-compliance-cost/) [retrieved 2026-04-05]
- [matter-smarthome.de — Matter Standard 2026 Status Review](https://matter-smarthome.de/en/development/the-matter-standard-in-2026-a-status-review/) [retrieved 2026-04-05]
- [CloudIDR — LLM API Pricing 2026](https://www.cloudidr.com/llm-pricing) [retrieved 2026-04-05]
- [DZone — TFLite vs ONNX Runtime vs PyTorch Mobile](https://dzone.com/articles/edge-ai-tensorflow-lite-vs-onnx-runtime-vs-pytorch) [retrieved 2026-04-05]
- [Synaptics — AudioSmart Far-Field Voice DSP](https://www.synaptics.com/products/far-field-voice-dsp) [retrieved 2026-04-05]
- [JMIR — Cross-Border PHR in Philippines and Taiwan Using FHIR](https://formative.jmir.org/2025/1/e56272) [retrieved 2026-04-05]
- [MediaTek NeuroPilot](https://neuropilot.mediatek.com/) [retrieved 2026-04-05]
- [Finout — OpenAI vs Anthropic API Pricing 2026](https://www.finout.io/blog/openai-vs-anthropic-api-pricing-comparison) [retrieved 2026-04-05]
- [Promwad — Embedded AI Hardware Platforms 2026](https://promwad.com/news/embedded-ai-hardware-platforms-2026) [retrieved 2026-04-05]
- 完整引用見 `.worklog/202604/edge-ai-assistant/phase-2-parallel-analysis/references.md`（TA-R1 至 TA-R15）

**Framework Variant（分析框架）**: Hybrid（Software + Hardware Integration）/ Early Market / New Idea Validation — 評估架構選項、邊緣推論可行性、硬體相容性、合規模組複雜度。因產品為嵌入式 SDK（非獨立應用程式），額外評估 HAL（Hardware Abstraction Layer）設計和跨 SoC 移植性。

---

## 目錄

1. [TRL 技術成熟度評估](#1-trl-技術成熟度評估)
2. [Case A: MedEdge 醫療院所 AI 助理](#2-case-a-mededge-醫療院所-ai-助理)
3. [Case B: HomeEdge 個人電視 AI 助理](#3-case-b-homeedge-個人電視-ai-助理)
4. [Cross-Case Comparison 跨案比較](#4-cross-case-comparison-跨案比較)

---

## 1. TRL 技術成熟度評估

### 核心技術：邊緣 LLM 推論引擎

| 技術成分 | TRL | 依據 |
|----------|-----|------|
| 量化 LLM 邊緣推論（llama.cpp） | **7 — System Prototype Demonstrated** | llama.cpp 在 ARM 平台上已有大量生產部署案例（手機、嵌入式裝置）。Gemma 3 1B 在 mobile GPU 達 2,500 tok/s [Local AI Master, retrieved 2026-04-05]。Q4_K_M 量化保留 95%+ 能力 [ACM, retrieved 2026-04-05]。但在醫療級和電視 SoC 特定平台上的系統整合尚需驗證。 |
| 混合式邊緣+雲端路由 | **6 — Technology Demonstrated** | 邊緣推論和雲端 LLM API 各自成熟，但「根據查詢內容自動路由」的決策引擎是自定義開發項目。類似架構在手機 AI 助理（Samsung Galaxy AI）中已商用。 |
| 華語 ASR 邊緣部署 | **8 — System Complete and Qualified** | Whisper INT8 量化後 60MB，RTF=0.20 [arXiv, retrieved 2026-04-05]。已在多個商用產品中部署。華語辨識準確度 96%+。 |
| 台語 ASR 邊緣部署 | **4 — Technology Validated in Lab** | CLiFT-ASR 和 Breeze Taigi 提供研究基準 [arXiv, retrieved 2026-04-05]，但無生產就緒的邊緣模型。需要 2-3 個月微調工作。CER 仍顯著高於華語。 |
| HIPAA 合規軟體模組 | **7 — System Prototype Demonstrated** | AES-256 加密、RBAC、審計日誌是成熟技術。HIPAA 合規應用程式開發有完整的產業實踐 [Arkenea, retrieved 2026-04-05]。但嵌入式邊緣裝置的 HIPAA 合規是較新場景。 |
| Matter 智慧家庭整合 | **6 — Technology Demonstrated** | Matter 標準已發佈，MCP（Matter Compliant Platform）可用 [CSA-IOT, retrieved 2026-04-05]。但跨 fabric（Apple/Google/Amazon）整合的複雜度高，且 2026 年起需通過 Alliance Interop Test。 |
| HIS/EMR 系統整合 | **5 — Technology Validated in Relevant Environment** | HL7 v2 和 FHIR R4 標準成熟，但台灣 HIS 系統（研華、仁寶等）多為封閉 API。每家 HIS 的整合需個別 POC 驗證。台灣正推動 FHIR 但尚未普及 [JMIR, retrieved 2026-04-05]。 |

#### Inversion Check（逆向驗證）

此 TRL 評估在以下情況需向下修正：(1) llama.cpp 在 512MB RAM ARM Cortex-A55 裝置上的實際推論速度遠低於 benchmark 數據（benchmark 通常在較高規格硬體上測試），導致 1B 模型的交互回應時間超過可接受閾值（3 秒）。(2) HIPAA 2026 安全規則的「邊緣處理」合規解釋被 HHS Office for Civil Rights 裁定不適用於未經 FDA 認證的嵌入式裝置，則 HIPAA 合規模組的 TRL 需從 7 降至 4（需要全新的合規架構設計）。(3) MediaTek Genio 420/Pro 5100 的 NeuroPilot SDK 在 LLM 推論場景下存在重大 bug 或性能瓶頸（2026 Q1 才開始 sampling），實際可用性未知。

#### Second-Order Effects（二階效應）

若 TRL 評估正確（多數核心技術處於 TRL 6-8），第一階效應是 MVP 開發風險可控 — 主要工作是系統整合而非基礎技術研發。第二階效應包括：(1) TRL 7-8 的技術（llama.cpp、Whisper）意味著競爭者同樣可以快速建構類似系統，差異化必須來自垂直整合深度（醫療合規、在地化服務）而非基礎推論能力。(2) TRL 4 的台語 ASR 是雙面刃 — 技術門檻本身構成短期護城河，但也意味著產品功能可能因技術限制而無法滿足用戶期望。(3) HIS 整合的 TRL 5 意味著每個新客戶的整合工作都帶有不確定性，影響可預測的交付時間和客戶承諾。

---

## 2. Case A: MedEdge 醫療院所 AI 助理

### 2.1 架構選項分析

#### Option A: 純邊緣架構（Edge-Only）

```
[醫療裝置] → [邊緣推論引擎 (1-3B 量化模型)] → [本地 ASR/TTS]
                         ↓
                  [本地知識庫 + HIS API]
```

| 維度 | 評估 |
|------|------|
| 優勢 | PHI 完全不離開裝置，最簡單的 HIPAA 合規路徑；零雲端依賴，100% 離線可用；延遲 <10ms |
| 劣勢 | 1-3B 模型的推理能力上限低 — 複雜衛教內容摘要、多條件排班最佳化品質不足；模型更新需要 OTA 推送至每台裝置；無法利用最新雲端模型能力 |
| 技術風險 | 512MB RAM 裝置上 1B 模型的品質可能不足以處理醫療場域的多樣化查詢 |
| 資源需求 | 3-4 人工程團隊，10-12 個月 MVP |

#### Option B: 混合式邊緣+雲端架構（Hybrid — 推薦）

```
[醫療裝置] → [邊緣推論引擎] → PHI 查詢 → [本地處理 (1-3B 模型)]
                  ↓
            非 PHI 查詢 → [雲端 LLM API Router] → [OpenAI / Anthropic / DeepSeek]
                  ↓
            [PHI Classifier] — 決定查詢是否涉及 PHI
```

| 維度 | 評估 |
|------|------|
| 優勢 | PHI 在本地處理（HIPAA 合規）；複雜非 PHI 查詢由雲端高品質模型處理；邊緣處理核心功能保證離線可用；可漸進式升級雲端模型而不需觸碰裝置 |
| 劣勢 | 需要 PHI 分類器（判斷查詢是否涉及 PHI）— 此分類器本身需要高準確度；雲端依賴引入網路延遲和成本；架構複雜度高於純邊緣 |
| 技術風險 | PHI 分類器誤判（將 PHI 查詢誤送到雲端）是 HIPAA 違規事件；需要嚴格的分類器驗證 |
| 資源需求 | 4-5 人工程團隊，12-14 個月 MVP |

#### Option C: 純雲端架構（Cloud-Only）

```
[醫療裝置] → [語音前端處理] → [雲端 ASR] → [雲端 LLM] → [雲端 TTS] → [裝置播放]
```

| 維度 | 評估 |
|------|------|
| 優勢 | 最高品質的 AI 回應（使用最新雲端模型）；開發最快（無邊緣推論優化）；易於更新 |
| 劣勢 | **PHI 必須離開裝置送到雲端 — 這在 HIPAA 2026 mandatory encryption 規則下需要完整的 BAA（Business Associate Agreement）鏈、端到端加密、雲端基礎設施稽核**。延遲 200-1000ms（語音互動體驗差）；離線無法使用（醫療場域的網路可靠性需求） |
| 技術風險 | HIPAA 合規路徑複雜且成本高（雲端基礎設施需通過 SOC 2 Type II + HIPAA 稽核）；與 Hyro/Aisera 正面競爭，無差異化 |
| 資源需求 | 3 人工程團隊，8-10 個月 MVP — 但 HIPAA 雲端合規另需 4-6 個月 |

**架構推薦：Option B（混合式）**。理由：Option B 是唯一同時滿足 (a) PHI 本地處理（HIPAA 最簡路徑）、(b) 複雜查詢品質（雲端模型）、(c) 離線核心功能可用 的架構。Option A 的品質上限太低，Option C 的 HIPAA 合規路徑與 MedEdge 的核心差異化（「PHI 不離開裝置」）直接矛盾。

##### Inversion Check（逆向驗證）

此架構推薦在以下情況被推翻：(1) 若 HHS 在 HIPAA 2026 安全規則的執行指南中明確表示「加密端到端傳輸即滿足 PHI 保護要求，邊緣處理非必要」，則 Cloud-Only 架構的合規路徑與 Hybrid 等同，MedEdge 失去「PHI 不離開裝置」的差異化賣點。(2) 若 1-3B 量化模型在 2026-2027 年間快速進步到能處理醫療場域 90%+ 查詢（含複雜衛教摘要），則 Edge-Only 架構變得可行，混合式的複雜度不再必要。(3) 若 PHI 分類器在實際部署中無法達到 99.5%+ 準確度（導致 HIPAA 違規風險不可接受），則需要退回 Edge-Only 架構。

##### Second-Order Effects（二階效應）

選擇混合式架構的第二階效應：(1) PHI 分類器成為整個系統最關鍵的安全元件 — 其準確度直接決定 HIPAA 合規風險等級，這將驅動大量測試和驗證資源投入，佔比可能超過總開發 effort 的 15%。(2) 雲端 LLM 路由引入了供應商依賴 — 若某雲端供應商變更定價或服務條款，SDK 需要具備多供應商切換能力，增加維護複雜度。(3) 混合式架構要求 OEM 客戶的裝置既有本地計算能力又有網路連線能力，這可能排除部分僅有 Wi-Fi 連線（不穩定）的偏遠醫療院所。

---

### 2.2 技術堆疊評估

#### 邊緣推論引擎

| 元件 | 推薦方案 | 替代方案 | 依據 |
|------|---------|---------|------|
| LLM 推論 Runtime | llama.cpp (GGUF) | ONNX Runtime + NeuroPilot | llama.cpp 是 CPU-first 最佳方案，最小依賴，GGUF 量化生態最完整 [DZone, retrieved 2026-04-05]。ONNX Runtime 作為 non-MediaTek SoC 的備用路徑。 |
| 邊緣 LLM 模型 | Qwen 3.5 0.8B (Q4_K_M) — 主要；Gemma 3 1B (Q4_K_M) — 備用 | Phi-4-mini 3.8B（高規格裝置） | 0.8B 模型在 512MB RAM 限制下最可行（Q4_K_M 約需 400-500MB RAM）。Qwen 系列的中文能力優於其他同尺寸模型 [DataCamp, retrieved 2026-04-05]。1GB+ RAM 裝置可升級至 1B-3B。 |
| NPU 加速 | MediaTek NeuroPilot（MediaTek 平台） | Amlogic NPU SDK（Amlogic 平台） | NeuroPilot 支援 TFLite/ONNX/PyTorch，提供 MDLA 加速 [MediaTek NeuroPilot, retrieved 2026-04-05]。Genio 420 的 7.2 TOPS 足以加速 INT4/INT8 推論。 |

#### ASR / TTS

| 元件 | 推薦方案 | 替代方案 | 依據 |
|------|---------|---------|------|
| 華語 ASR | Whisper base (INT8) — 邊緣 | Azure Speech / Google Speech — 雲端 fallback | Whisper base INT8 約 60MB，RTF=0.20，華語準確度 96%+ [arXiv, retrieved 2026-04-05]。邊緣優先，雲端僅在嘈雜環境或辨識失敗時 fallback。 |
| 台語 ASR | 自建微調模型（CLiFT-ASR 基礎） | 僅雲端支援 | 無現成邊緣模型 [arXiv — CLiFT-ASR, retrieved 2026-04-05]。MVP 階段以 200 條常用指令為目標，準確度 85%。 |
| TTS | Piper TTS (邊緣) + Azure Neural TTS (雲端) | Google Cloud TTS | Piper TTS 是輕量邊緣 TTS，支持中文。複雜回應使用雲端 Neural TTS。 |

#### 雲端 LLM API

| 元件 | 推薦方案 | 依據 |
|------|---------|------|
| 主要供應商 | DeepSeek V3.2 ($0.14/$0.28 per MTok) | 成本最低的高品質選項，中文表現佳 [CloudIDR, retrieved 2026-04-05]。 |
| 備用供應商 | OpenAI GPT-4.1 Nano ($0.10/$0.40 per MTok) | 超低成本，適合簡單查詢路由 [CloudIDR, retrieved 2026-04-05]。 |
| 高品質供應商 | Claude Sonnet 4.5 ($3/$15 per MTok) | 複雜醫療衛教內容摘要使用，品質最高 [Finout, retrieved 2026-04-05]。 |
| 路由策略 | 三級路由：簡單→Nano / 中等→DeepSeek / 複雜→Sonnet | 根據查詢複雜度和成本最佳化自動路由。 |

#### 安全與合規層

| 元件 | 推薦方案 | 依據 |
|------|---------|------|
| PHI 加密 | AES-256-GCM at rest + TLS 1.3 in transit | HIPAA 2026 mandatory encryption 要求 [Arkenea, retrieved 2026-04-05]。 |
| 存取控制 | RBAC with JWT tokens | 醫療場域需角色區分（病患、護理、管理員）。 |
| 審計日誌 | Append-only log with tamper detection | HIPAA 要求所有 PHI 存取可稽核。 |
| PHI 分類器 | 規則引擎 + 輕量 NER 模型 | 規則引擎處理結構化 PHI（身分證號、病歷號格式），NER 處理非結構化 PHI（姓名、地址在自然語言中）。 |

##### Inversion Check（逆向驗證）

技術堆疊選擇在以下情況需要調整：(1) 若 Qwen 3.5 0.8B 的醫療中文理解能力不足（如無法正確辨識台灣醫療專有名詞「健保卡」、「掛號」、「候診」），需切換至 Gemma 3 1B 或投入領域微調。(2) 若 llama.cpp 在 ARM Cortex-A55 上的性能顯著低於 benchmark（因 benchmark 多在 A76+ 測試），需要改用 NeuroPilot 原生 SDK 作為主要 runtime。(3) 若 DeepSeek 的資料隱私政策（中國伺服器）引起醫療客戶疑慮，需切換至 OpenAI 或 Anthropic 作為主要雲端供應商。

##### Second-Order Effects（二階效應）

選擇 llama.cpp + GGUF 作為邊緣推論標準的效應：(1) 鎖定了 GGUF 模型格式生態，未來若 ONNX 或其他格式成為主流，需要維護模型轉換 pipeline。(2) 依賴 llama.cpp 開源社區的持續更新 — 若社區活躍度下降或分裂，需準備自行 fork 和維護。(3) 三級雲端路由增加了系統的可觀察性需求 — 需要建立路由決策日誌和成本監控儀表板，否則無法追蹤和最佳化雲端成本。

---

### 2.3 工作量估算

所有估算使用範圍值（樂觀 / 預期 / 悲觀），不使用點估算。團隊基礎假設：4-5 名全職工程師 + 1 名合規顧問（兼職）。[Internal estimate — no external source]

| 工作項目 | 樂觀 | 預期 | 悲觀 | 前置依賴 |
|----------|------|------|------|----------|
| **Phase 1: Core SDK** | | | | |
| 邊緣推論引擎（llama.cpp 整合 + HAL） | 6 週 | 8 週 | 12 週 | 無 |
| 混合路由引擎（PHI 分類 + 雲端路由） | 4 週 | 6 週 | 10 週 | 邊緣推論引擎 |
| ASR 管線（Whisper INT8 + 語音前端處理） | 4 週 | 6 週 | 8 週 | 無（可平行） |
| TTS 管線（Piper + 雲端 fallback） | 2 週 | 3 週 | 5 週 | 無（可平行） |
| **Phase 2: 醫療垂直模組** | | | | |
| HIPAA 合規模組（加密 + RBAC + 審計日誌） | 8 週 | 12 週 | 18 週 | Core SDK |
| 醫療場域模板（掛號、排班、候診、衛教、藥物查詢） | 6 週 | 8 週 | 12 週 | Core SDK + 路由引擎 |
| HIS Bridge（首批 2 家 HIS 連接器） | 8 週 | 12 週 | 20 週 | Core SDK + 至少 1 家 HIS 合作夥伴 |
| **Phase 3: 品質與合規** | | | | |
| PHI 分類器驗證與壓力測試 | 3 週 | 4 週 | 6 週 | HIPAA 模組 |
| TFDA 非 SaMD 確認文件準備 | 4 週 | 6 週 | 10 週 | 合規模組 |
| OEM 整合文件與 SDK 範例 | 3 週 | 4 週 | 6 週 | 全部模組 |
| 台語 ASR 微調 | 8 週 | 12 週 | 16 週 | ASR 管線（可平行於 Phase 2） |
| **總計（含平行作業）** | **10 個月** | **14 個月** | **20 個月** | |

**關鍵里程碑**:
1. M3：邊緣推論引擎 + ASR 在目標硬體上 demo（技術可行性 spike 完成）
2. M6：混合路由 + 基本醫療模板 working prototype
3. M9：HIPAA 合規模組通過內部安全審查
4. M12：首家 HIS 整合完成，SDK beta 交付 POC 客戶
5. M14：TFDA 非 SaMD 確認函提交

##### Inversion Check（逆向驗證）

工作量估算在以下情況需向上修正：(1) HIS 整合的實際複雜度遠超預期 — 台灣 HIS 系統若無公開 API 文件且需要反向工程，每家 HIS 的整合時間可能從 6-10 週增加到 12-20 週。(2) HIPAA 合規審查過程中發現嵌入式裝置場景需要額外的安全控制（如 TPM 硬體安全模組），增加硬體依賴和開發時間。(3) 台語 ASR 的目標準確度（85%）在實際醫療場域（高齡患者、方言變異）無法達到，需要更大的訓練資料集和更長的微調週期。

##### Second-Order Effects（二階效應）

若 14 個月的預期時間線成立：(1) 產品上市時間為 2027 Q3-Q4，此時 HIPAA 2026 規則已全面生效，市場教育成本降低。(2) 14 個月的開發週期意味著團隊需要在無營收的情況下維持運作，現金流壓力需要 seed funding 或創辦人自有資金支撐（預估 burn rate $100-150K/月，總資金需求 $1.4-2.1M）。(3) 首家 HIS 整合成功後，後續 HIS 的整合速度預計會加快（學習曲線效應），但每家仍需 4-8 週的客製化工作。

---

### 2.4 Build vs Buy 決策矩陣

| 元件 | 決策 | 理由 | 估算節省 |
|------|------|------|----------|
| 邊緣 LLM Runtime | **Buy (llama.cpp open source)** | 成熟、活躍社區、CPU-first 設計完全符合需求。自建需 6+ 個月且無法超越 llama.cpp 性能。 | 6+ 人月 |
| NPU 加速層 | **Buy (NeuroPilot SDK)** | MediaTek 官方 SDK，與 Genio 硬體深度整合。自建 NPU 驅動程式不切實際。 | 12+ 人月 |
| 華語 ASR | **Buy (Whisper open source)** | Whisper INT8 已達生產品質。自建 ASR 模型需要大量訓練數據和 6-12 個月。 | 12+ 人月 |
| 台語 ASR | **Build (基於 CLiFT-ASR 微調)** | 無現成商用或開源方案。必須自建。使用已有研究成果（CLiFT-ASR、Breeze Taigi）加速。 | N/A — 必須自建 |
| TTS | **Buy (Piper TTS 邊緣 + Azure Neural TTS 雲端)** | Piper TTS 輕量且支持中文。Azure Neural TTS 品質最佳。自建 TTS 不具效益。 | 8+ 人月 |
| HIPAA 合規模組 | **Build** | 核心差異化。加密和審計日誌可使用開源庫（libsodium、OpenSSL），但合規架構設計、PHI 分類器、BAA 文件必須自建。 | N/A — 核心護城河 |
| HIS Bridge | **Build** | 台灣 HIS 系統多為封閉 API，無第三方整合中間件。HL7/FHIR 基礎層可使用 HAPI FHIR（開源），但各 HIS 的連接器必須自建。 | N/A — 核心護城河 |
| 雲端 LLM 路由 | **Build** | 三級路由邏輯（簡單/中等/複雜）是 MedEdge 的成本最佳化核心。使用 LiteLLM（開源）作為 API 統一層，路由邏輯自建。 | 2-3 人月（LiteLLM 節省 API 統一工作） |
| OEM Studio 工具 | **Build** | 視覺化對話流程設計工具是差異化功能。可使用 React + Node.js 快速原型，但核心流程引擎必須自建。 | 2-3 人月（UI 框架節省） |

##### Inversion Check（逆向驗證）

Build vs Buy 決策在以下情況需修正：(1) 若 MediaTek 在 2026 Q3-Q4 推出包含 LLM 推論的應用層 SDK（不僅是 NPU 加速），llama.cpp 的「Buy」決策可能需重新評估 — NeuroPilot 原生 LLM 支援可能提供更佳的 MediaTek 平台性能。(2) 若台灣 HIS 產業出現開放式整合中間件（類似美國的 Mirth Connect），HIS Bridge 的部分工作可從 Build 轉為 Buy。(3) 若 HIPAA 合規即服務（CaaS）市場在 2026-2027 年成熟，提供嵌入式裝置的合規模組即服務，HIPAA 模組的 Build 決策需重新評估。

##### Second-Order Effects（二階效應）

大量使用開源元件（llama.cpp、Whisper、Piper、HAPI FHIR、LiteLLM）的效應：(1) 降低初期開發成本但增加長期維護責任 — 每個開源依賴都是潛在的安全漏洞來源，醫療場域的安全要求意味著需要持續監控所有依賴的 CVE 公告。(2) 開源授權合規需要審查 — llama.cpp (MIT)、Whisper (MIT)、HAPI FHIR (Apache 2.0) 的授權相容性需在產品法律審查中確認。(3) 自建的 HIPAA 和 HIS 模組構成最強護城河 — 這些是競爭者無法簡單複製的部分，應投入最優秀的工程資源。

---

### 2.5 技術風險矩陣

| # | 風險 | 機率 (1-5) | 影響 (1-5) | 風險分數 | 緩解策略 |
|---|------|-----------|-----------|---------|----------|
| 1 | PHI 分類器誤判導致 HIPAA 違規 | 3 | 5 | **15** | 保守策略：任何不確定的查詢預設為 PHI，送本地處理。定期審計 PHI 分類器的 false negative rate，目標 <0.1%。 |
| 2 | 512MB RAM 裝置上 0.8B 模型性能不足 | 3 | 4 | **12** | Spike：M1-M2 即在目標硬體上驗證。若不足，最低硬體要求提升至 1GB RAM。此決定會縮小可支援的裝置範圍但不影響主流醫療終端。 |
| 3 | 台灣 HIS 系統 API 封閉，整合時間超預期 | 4 | 3 | **12** | 與 2-3 家 HIS 供應商建立早期合作。MVP 先支援最普及的 1-2 家 HIS，其他以「客製整合服務」模式交付。 |
| 4 | TFDA 將掛號排班功能裁定為 SaMD | 2 | 5 | **10** | 聘請台灣醫療法規顧問，在開發前取得 TFDA 的初步認定函（pre-submission meeting）。若裁定為 SaMD，功能範圍需立即縮減至「純資訊顯示」。**具體約束：TFDA 2025 年 8 月技術指引將 CADe/CADx 列為需審查範圍，但行政管理功能不在範圍內 [CISEMA, retrieved 2026-04-05]。** |
| 5 | 雲端 LLM 供應商變更定價或服務中斷 | 3 | 3 | **9** | 多供應商策略（DeepSeek + OpenAI + Anthropic）。SDK 的雲端路由模組設計為供應商可替換。本地模型處理核心功能，雲端中斷不影響基本操作。 |

##### Inversion Check（逆向驗證）

風險矩陣在以下情況低估風險：(1) 若 HIPAA 2026 的實際執法力度遠超預期（罰款從目前的 $100-$50K/violation 大幅提升），PHI 分類器誤判的影響分數應從 5 提升至「致命」等級 — 單次違規可能導致公司破產。(2) 若台灣醫療院所的 IT 部門對邊緣 AI 裝置的安全性持極度保守態度（要求獨立的資安滲透測試），每家客戶的安全審查時間可能增加 2-4 個月。(3) 若同時追求 MedEdge 和 HomeEdge，工程資源分散可能使上述所有風險的機率上升 1-2 級。

##### Second-Order Effects（二階效應）

若上述風險大部分被成功緩解：(1) PHI 分類器的嚴格測試方法將成為可復用的合規資產，可授權或白皮書化。(2) 早期 HIS 合作夥伴關係可能演化為排他性合作（HIS 供應商將 MedEdge 作為推薦 AI 方案），但也可能限制未來與競爭 HIS 的合作。(3) 成功的 TFDA 非 SaMD 認定將為後續的醫療 AI SDK 公司建立先例，降低整個市場的法規不確定性 — 但也降低 MedEdge 的法規護城河。

---

### 2.6 硬體相容性評估

#### MVP 必須支援的平台

| 平台 | SoC | CPU | NPU | RAM | 優先級 |
|------|-----|-----|-----|-----|--------|
| MediaTek Genio 420 | MT8390 | Cortex-A78 x2 + A55 x6 | 7.2 TOPS | 2-4 GB | **P0 — 主要開發平台** |
| MediaTek Genio 510/700 | MT8370/8395 | Cortex-A78 x4 + A55 x4 | 4.0-8.0 TOPS | 2-8 GB | P1 |
| Qualcomm QCS6490 | QCS6490 | Cortex-A78 x4 + A55 x4 | 12.5 TOPS | 4-8 GB | P2 |
| Generic ARM Cortex-A55 | 各家 | Cortex-A55 x4-8 | 無 / 低 | 512MB-1GB | P2 — 最低規格支援 |

#### 最低硬體需求

| 需求 | 規格 | 依據 |
|------|------|------|
| CPU | ARM Cortex-A55 四核以上 | llama.cpp 在 A55 上可運行，但速度較慢（預估 3-5 tok/s for 0.8B Q4） |
| RAM | 1 GB（推薦 2 GB+） | 0.8B Q4_K_M 模型 ~400MB + OS + ASR ~60MB + 應用層 ~100MB = ~560MB 最低。512MB 可行但記憶體壓力極大。 |
| 儲存 | 500 MB 可用空間 | 模型 ~400MB + ASR ~60MB + TTS ~30MB + 應用 ~10MB |
| NPU | 非必要但強烈建議 | NPU 可將推論速度提升 3-10x。無 NPU 仍可 CPU 運行但用戶體驗降級。 |
| 麥克風 | 近場麥克風（裝置內建或外接） | 醫療 kiosk 通常為近場互動（1m 以內），不需要遠場陣列。 |

#### 硬體限制對 AI 能力的約束

| RAM 等級 | 可用模型 | AI 能力等級 |
|----------|---------|------------|
| 512 MB | 0.6B Q2 量化 — 極度壓縮 | 基本意圖辨識 + 預設回應。品質勉強可用。 |
| 1 GB | 0.8B-1B Q4_K_M | 意圖辨識 + 基本對話 + FAQ。品質可接受。 |
| 2 GB | 1B-3B Q4_K_M | 多輪對話 + 簡單推理 + 場景模板。品質良好。 |
| 4 GB+ | 3B-7B Q4_K_M | 接近雲端品質的邊緣推論。複雜任務可本地處理。 |

##### Inversion Check（逆向驗證）

硬體評估在以下情況需修正：(1) 若台灣醫療院所的現有 kiosk/報到機大多使用低規格 ARM SoC（Cortex-A53、512MB RAM），1GB 的「推薦」最低規格可能排除大量現有裝機基礎，迫使 MedEdge 只能切入新裝置市場。需實際調查台灣醫療 kiosk 的現行硬體規格分佈。(2) 若 MediaTek Genio 420 的量產時間延遲（原定 Q3 2026），P0 開發平台需切換至 Genio 510 或 Qualcomm QCS6490，影響開發時間線。

##### Second-Order Effects（二階效應）

硬體相容性策略的效應：(1) 支援多 SoC 平台意味著 HAL 層是 SDK 的關鍵架構元件 — HAL 的設計品質直接決定新平台支援的速度。(2) 每新增一個 SoC 平台支援，回歸測試矩陣指數成長（平台 x 模型 x 功能），持續整合（CI）基礎設施需要對應的硬體測試農場。(3) 醫療裝置的生命週期長（5-10 年），意味著 SDK 需要長期支援已部署的舊平台，增加向後相容性維護成本。

---

## 3. Case B: HomeEdge 個人電視 AI 助理

### 3.1 架構選項分析

#### Option A: 純邊緣架構（Edge-Only）

```
[TV/STB] → [邊緣推論引擎 (1-4B 量化模型)] → [本地 ASR/TTS]
                        ↓
              [本地知識庫 + Smart Home Bridge]
```

| 維度 | 評估 |
|------|------|
| 優勢 | 完全離線可用（電視使用場景中網路不穩定是常見問題）；用戶數據完全在本地（品牌數據主權）；延遲 <10ms |
| 劣勢 | 1-4B 模型無法處理複雜查詢（即時餐廳搜索、NHI 線上查詢、複雜內容推薦）；模型更新需 OTA；無法提供即時網路資訊 |
| 技術風險 | 「家庭秘書」核心場景（NHI 查詢、外送訂餐、高鐵訂票）全部需要網路 API，純邊緣架構下這些功能根本不可用 |
| 資源需求 | 3 人工程團隊，8-10 個月 MVP |

#### Option B: 混合式邊緣+雲端架構（Hybrid — 推薦）

```
[TV/STB] → [邊緣推論引擎] → 簡單指令 → [本地處理 (1-4B 模型)]
                 ↓
           複雜查詢 → [雲端 LLM API Router] → [DeepSeek / OpenAI / Anthropic]
                 ↓
           [Smart Home Bridge (Matter/Zigbee/Wi-Fi)] ← 本地直連
                 ↓
           [Local Services Connector] ← 雲端 API 呼叫（NHI、外送、交通）
```

| 維度 | 評估 |
|------|------|
| 優勢 | 簡單指令（音量、頻道、家電控制）即時回應（邊緣）；複雜查詢（內容推薦、生活服務）由雲端處理；離線時基本遙控功能可用 |
| 劣勢 | 在地服務 API 全部依賴網路；架構複雜度增加；雲端成本隨用量增長 |
| 技術風險 | 中等 — 無 HIPAA 等合規風險。主要風險在於在地服務 API 的穩定性和維護成本 |
| 資源需求 | 3-4 人工程團隊，10-12 個月 MVP |

#### Option C: 雲端優先 + 輕量邊緣緩存（Cloud-First with Edge Cache）

```
[TV/STB] → [輕量本地 Agent] → 語音 → [雲端 ASR] → [雲端 LLM] → [雲端 TTS]
                  ↓                                         ↓
           [本地快取 (常用回應 + 家電控制指令)]        [本地 Smart Home Bridge]
```

| 維度 | 評估 |
|------|------|
| 優勢 | 開發最快；始終使用最新最強模型；邊緣硬體需求最低 |
| 劣勢 | 完全依賴網路（離線時幾乎所有功能不可用）；延遲 200-1000ms；與 Google TV / Alexa 在架構上無差異化 — 同樣是雲端 AI |
| 技術風險 | 低 — 但**商業風險極高**：若架構與 Google TV 相同，HomeEdge 的技術差異化消失，只剩在地化內容差異，這不需要 SDK 層級的產品 |
| 資源需求 | 2-3 人工程團隊，6-8 個月 MVP |

**架構推薦：Option B（混合式）**。理由：Option A 使「家庭秘書」核心功能（NHI 查詢、外送、訂票）不可用。Option C 使 HomeEdge 在架構上與 Google TV 無差異化。Option B 是唯一能同時實現 (a) 低延遲本地互動、(b) 豐富的雲端服務、(c) 離線基本功能 的架構。比 Case A 簡單之處：無 PHI 分類器需求，路由邏輯更直接（本地指令 vs. 需網路的查詢）。

##### Inversion Check（逆向驗證）

此架構推薦在以下情況被推翻：(1) 若消費者對電視 AI 的使用模式證實 90%+ 都是「搜影片」和「調音量」等簡單指令，複雜的「家庭秘書」功能使用率極低，則 Edge-Only 架構足以滿足需求，混合式架構的額外複雜度不值得投資。(2) 若 2026-2027 年的網路普及率和品質提升到幾乎所有家庭都有穩定寬頻，離線能力的價值降低，Cloud-First 架構的簡單性反而成為優勢。(3) 若 OEM 客戶明確表示不願承擔雲端 API 轉售成本（即使 SDK 授權費中已包含），需要一個完全離線的解決方案。

##### Second-Order Effects（二階效應）

選擇混合式架構對 HomeEdge 的效應：(1) 混合架構使 SDK 同時需要邊緣優化和雲端服務管理能力，團隊需要兩種不同的技術 profile — 嵌入式系統工程師和後端雲端工程師。(2) 在地服務 API 呼叫產生的雲端成本隨活躍用戶數增長，商業模式中的「雲端 API 用量費」($0.001-$0.008/次) 需精確反映實際成本，否則高使用率用戶成為虧損源。(3) Smart Home Bridge 的本地直連（Matter/Zigbee）意味著 SDK 需要管理本地網路狀態，增加了 IoT 裝置發現、配對、狀態同步的複雜度。

---

### 3.2 技術堆疊評估

#### 邊緣推論引擎

| 元件 | 推薦方案 | 替代方案 | 依據 |
|------|---------|---------|------|
| LLM 推論 Runtime | llama.cpp (GGUF) — 共用 Case A 核心 | ONNX Runtime + NeuroPilot / Amlogic NPU SDK | 與 Case A 共用核心，降低維護成本。TV SoC 有更多 RAM（1-4GB），可運行更大模型。 |
| 邊緣 LLM 模型 | Gemma 3 1B (Q4_K_M) — 1GB RAM；Qwen 3.5 3B (Q4_K_M) — 2GB+ RAM | Phi-4-mini 3.8B（4GB+ RAM） | TV/STB 通常有 1-4GB RAM，可支援更大模型。Gemma 3 1B 在 mobile GPU 達 2,500 tok/s [Local AI Master, retrieved 2026-04-05]。2GB+ 裝置直接上 3B 模型。 |
| NPU 加速 | NeuroPilot（MediaTek）+ Amlogic NPU SDK | Realtek NPU SDK | Case B 必須同時支援 MediaTek 和 Amlogic — 這是 TV/STB 兩大 SoC 供應商。HAL 層的抽象設計在此更為關鍵。 |

#### ASR / TTS

| 元件 | 推薦方案 | 替代方案 | 依據 |
|------|---------|---------|------|
| 華語 ASR | Whisper small (INT8) — 邊緣（TV 有更多 RAM 可用 small 而非 base） | Azure Speech — 雲端 fallback | TV/STB 有 1-4GB RAM，可使用 Whisper small (~250MB) 而非 base (~60MB)，準確度更高。 |
| 台語 ASR | 自建微調模型 — 共用 Case A 投資 | 雲端 fallback | 與 Case A 共用台語 ASR 微調成果。TV 場景可容許更高延遲（雲端 fallback 可接受），因為不涉及 PHI。 |
| 遠場語音前端 | SDK 提供 audio pipeline API，DSP 由 OEM 硬體提供 | 內建軟體波束成形 | 遠場語音需要硬體 DSP（如 Synaptics AudioSmart）[Synaptics, retrieved 2026-04-05]。SDK 不包含 DSP，而是定義標準 audio input API，OEM 負責音訊前端。同時支援近場（遙控器麥克風）模式。 |
| TTS | Piper TTS (邊緣) + Azure Neural TTS (雲端) — 共用 Case A | Google Cloud TTS | 與 Case A 共用 TTS 架構。TV 場景對 TTS 品質要求更高（客廳播放），雲端 Neural TTS 的使用比例會高於 Case A。 |

#### 智慧家庭整合

| 元件 | 推薦方案 | 依據 |
|------|---------|------|
| Matter Bridge | 使用 MCP（Matter Compliant Platform）作為基礎 | Matter 跨 fabric 整合複雜 [matter-smarthome.de, retrieved 2026-04-05]。MCP 提供預測試的佈建和安全功能，減少認證範圍。 |
| Zigbee/Z-Wave | 透過 Matter Bridge 支援 | Matter 2.0 已支援 Zigbee 設備的 bridge 模式，不需要獨立的 Zigbee stack。 |
| Wi-Fi 裝置 | 直接 HTTP/mDNS 控制 | 不依賴 Matter 的 Wi-Fi 裝置（如部分台灣品牌家電）透過 local HTTP API 控制。 |
| MVP 支援範圍 | 燈光 + 開關 + 溫控器（3 類） | 初期聚焦最常用的 3 類智慧家庭裝置，Phase 2 擴展至家電、窗簾、攝影機。 |

#### 在地服務串接

| 服務 | 串接方式 | 依據 |
|------|---------|------|
| NHI 健保查詢 | 雲端 API（NHI 無公開 API，需透過健保快易通或中間層） | NHI 系統無直接 API 開放給第三方。需要 reverse engineer 或與健保署合作。**此為高不確定性項目。** |
| 餐廳訂位 / 外送 | 合作夥伴 API（Uber Eats、foodpanda、iCHEF） | 標準 RESTful API 串接。需建立商務合作關係。 |
| 交通票務 | 台灣高鐵 / 台鐵 API 或合作夥伴 | 台灣高鐵有 API，但速率限制嚴格。 |
| 天氣 + 農曆 | 公開 API（中央氣象署、農曆算法） | 低風險、低複雜度。 |

##### Inversion Check（逆向驗證）

技術堆疊在以下情況需調整：(1) 若 Amlogic S928X 的 NPU SDK 文件品質差或社區支援弱（Amlogic 的開發者生態歷史上弱於 MediaTek），Amlogic 平台可能需要純 CPU 推論，性能會顯著降低。(2) 若 NHI 健保系統完全無法透過任何途徑取得 API 存取（健保署拒絕合作且健保快易通 API 無法合法使用），「家庭秘書」的核心賣點之一將缺失。(3) 若 Matter 在 2026 年仍處於碎片化狀態（不同品牌實作不一致），智慧家庭整合的 QA 工作量可能是預估的 3-5 倍。

##### Second-Order Effects（二階效應）

技術堆疊選擇的效應：(1) 與 Case A 共用核心（llama.cpp、Whisper、Piper）降低了約 40% 的開發成本，但也引入了耦合風險 — Case A 的醫療特定需求（如 PHI 安全性增強）可能影響共用核心的 API 設計。(2) 在地服務 API 的維護是長尾成本 — 每個合作夥伴的 API 變更都需要 SDK 更新，隨著串接服務數量增加，API 維護可能消耗 30-50% 的工程資源。(3) Matter 整合使 HomeEdge 成為智慧家庭生態的一部分，可能吸引智慧家電品牌的合作需求，但也使 SDK 的測試矩陣指數增長（SoC x 模型 x 智慧家電品牌 x Matter fabric）。

---

### 3.3 工作量估算

所有估算使用範圍值。團隊基礎假設：3-4 名全職工程師。[Internal estimate — no external source]

| 工作項目 | 樂觀 | 預期 | 悲觀 | 前置依賴 |
|----------|------|------|------|----------|
| **Phase 1: Core SDK（與 Case A 共用 ~60%）** | | | | |
| 邊緣推論引擎（llama.cpp + HAL — 共用核心 + Amlogic 適配） | 4 週 | 6 週 | 10 週 | Case A Core SDK 或平行開發 |
| 混合路由引擎（簡化版 — 無 PHI 分類） | 3 週 | 4 週 | 6 週 | 邊緣推論引擎 |
| ASR 管線（Whisper small + 遠場/近場 audio API） | 3 週 | 5 週 | 8 週 | 無（可平行） |
| TTS 管線（共用 Case A） | 1 週 | 2 週 | 3 週 | 無（可平行） |
| **Phase 2: TV/STB 垂直模組** | | | | |
| 家庭場景模板（5 大場景） | 6 週 | 8 週 | 12 週 | Core SDK |
| Smart Home Bridge（Matter + Wi-Fi，3 類裝置） | 6 週 | 10 週 | 16 週 | Core SDK |
| 在地服務串接模組（4 類服務） | 6 週 | 8 週 | 14 週 | Core SDK + 合作夥伴 API access |
| OEM 白標框架（品牌、UI、喚醒詞） | 4 週 | 6 週 | 8 週 | Core SDK |
| **Phase 3: 品質與交付** | | | | |
| 多 SoC 測試（MediaTek + Amlogic + Realtek） | 4 週 | 6 週 | 10 週 | 全部模組 |
| HomeEdge Studio（視覺化設計工具） | 6 週 | 8 週 | 12 週 | 場景模板 |
| SDK 文件與範例 | 2 週 | 3 週 | 5 週 | 全部模組 |
| 台語 ASR 微調（共用 Case A 投資） | 0 週（已完成） | 2 週（TV 場景適配） | 4 週 | Case A 台語 ASR |
| **總計（含平行作業，假設 Case A 核心已完成）** | **7 個月** | **10 個月** | **15 個月** |
| **總計（獨立開發，不共用 Case A）** | **9 個月** | **12 個月** | **18 個月** |

**關鍵里程碑**:
1. M2：邊緣推論 + ASR 在 MediaTek 和 Amlogic 開發板 demo
2. M5：混合路由 + 家庭場景模板 + 基本 Smart Home 控制 working prototype
3. M7：在地服務串接 2+ 個服務 + OEM 白標 demo
4. M10：多 SoC 驗證完成，SDK beta 交付 POC 客戶

##### Inversion Check（逆向驗證）

工作量估算在以下情況需向上修正：(1) 若 Amlogic NPU SDK 的 LLM 推論支援不成熟，需要大量 workaround 或回退到純 CPU 推論，HAL 層開發可能從 6 週增加到 12+ 週。(2) 若智慧家庭裝置的 Matter 相容性在實際測試中發現大量互通性問題（這是 Matter 的已知痛點），Smart Home Bridge 的測試和修復時間可能翻倍。(3) 若在地服務合作夥伴（Uber Eats、高鐵等）的 API 合作談判拖延（商務協議通常需要 2-6 個月），在地服務串接的時間線會被商務進度而非技術開發限制。

##### Second-Order Effects（二階效應）

若 10 個月的預期時間線成立：(1) 產品上市時間為 2027 Q2-Q3（若與 Case A 共用核心）或 2027 Q4（獨立開發），此時 Google 的 CES 2026 Gemini for TV 功能可能已廣泛部署，時間窗口壓力大。(2) 消費電子的產品週期短（12-18 個月），MVP 上市後必須立即開始下一代更新，團隊沒有喘息空間。(3) Smart Home Bridge 一旦上線，用戶會期望支援越來越多的裝置類型，feature request 壓力將持續增長。

---

### 3.4 Build vs Buy 決策矩陣

| 元件 | 決策 | 理由 | 估算節省 |
|------|------|------|----------|
| 邊緣 LLM Runtime | **Buy (llama.cpp — 共用 Case A)** | 與 Case A 完全共用。 | 6+ 人月 |
| NPU 加速層 | **Buy (NeuroPilot + Amlogic NPU SDK)** | 必須支援兩大 SoC 供應商的官方 SDK。 | 12+ 人月 |
| 華語 ASR | **Buy (Whisper — 共用 Case A)** | 與 Case A 共用。TV 場景可用 Whisper small（更大但更準確）。 | 12+ 人月 |
| 台語 ASR | **Buy (共用 Case A 的微調模型)** | 與 Case A 共用投資，僅需 TV 場景微調。 | 8+ 人月 |
| TTS | **Buy (Piper + Azure — 共用 Case A)** | 共用。 | 8+ 人月 |
| Matter Bridge | **Build (基於 MCP)** | Matter 整合是核心差異化。使用 MCP 作為基礎，Bridge 邏輯自建。開源 Matter SDK (connectedhomeip) 可用但需大量客製。 | 2-3 人月（MCP 節省基礎認證） |
| 在地服務串接 | **Build** | 核心差異化。每個服務的 API 串接必須自建。可使用 API gateway 框架加速。 | N/A — 核心護城河 |
| OEM 白標框架 | **Build** | 品牌客製化是對 OEM 的核心賣點。UI 框架可使用開源方案，品牌管理邏輯自建。 | 1-2 人月（UI 框架節省） |
| HomeEdge Studio | **Build** | 視覺化設計工具是差異化。可使用 React + 現有 flow editor 元件庫加速。 | 3-4 人月（flow editor 元件庫） |
| 雲端 LLM 路由 | **Buy (共用 Case A)** | 與 Case A 共用路由引擎。HomeEdge 的路由邏輯更簡單（無 PHI 分類）。 | 3-4 人月 |

##### Inversion Check（逆向驗證）

Build vs Buy 在以下情況需修正：(1) 若 Google 在 2026 年開源或低價提供 Google Home SDK（含 Matter 整合和語音 AI），Matter Bridge 的 Build 決策需重新評估 — 使用 Google 的 SDK 可能大幅減少開發時間但引入 Google 依賴。(2) 若台灣出現在地服務聚合 API 平台（類似 Plaid 之於金融 API），在地服務串接可從 Build 轉為 Buy。(3) 若 OEM 客戶對 Studio 工具的需求低於預期（直接使用 config file 而非 GUI），Studio 開發可延後到 Phase 2。

##### Second-Order Effects（二階效應）

大量共用 Case A 元件的效應：(1) 共用核心降低了總開發成本（估計節省 40% effort），但也意味著 Case B 的開發進度部分依賴 Case A 的進展 — 若 Case A 的核心開發遇到延遲，Case B 也會受影響。(2) 共用核心需要清晰的模組化設計 — 醫療特定邏輯（PHI 分類、HIPAA 合規）不能污染共用核心 API。(3) Matter Bridge 和在地服務串接是 HomeEdge 獨有的技術資產，也是最薄弱的護城河 — 這些元件需要持續投資以維持領先。

---

### 3.5 技術風險矩陣

| # | 風險 | 機率 (1-5) | 影響 (1-5) | 風險分數 | 緩解策略 |
|---|------|-----------|-----------|---------|----------|
| 1 | Google TV Gemini 快速擴展台灣在地化，壓縮差異化窗口 | 4 | 4 | **16** | 聚焦 Google TV 不投資的深度在地化（台語 ASR、NHI 整合、農曆/宮廟）。建立 OEM 切換成本（深度 UI 整合）。**此風險為外部市場風險，技術緩解有限。** |
| 2 | Matter 互通性問題導致 Smart Home 體驗不穩定 | 4 | 3 | **12** | 使用 MCP 作為基礎。MVP 限定 3 類裝置（燈光、開關、溫控）。建立 HomeEdge 認證裝置清單。 |
| 3 | 多 SoC 支援（MediaTek + Amlogic + Realtek）的 HAL 維護負擔 | 3 | 3 | **9** | MVP 先支援 MediaTek + Amlogic（覆蓋 80%+ TV/STB SoC 市場）。Realtek 延到 Phase 2。HAL 層投入足夠的抽象設計。 |
| 4 | 在地服務 API 合作夥伴不合作或 API 不穩定 | 3 | 3 | **9** | MVP 先串接 2-3 個低門檻服務（天氣、農曆、公共交通資訊）。高商務門檻服務（Uber Eats、高鐵）延後至有客戶案例後談判。 |
| 5 | 遠場語音辨識在真實客廳環境表現差 | 3 | 3 | **9** | SDK 預設支援近場模式（遙控器麥克風），遠場為可選。遠場品質依賴 OEM 的 DSP 硬體，SDK 提供 audio pipeline 但不保證遠場準確度。**具體約束：遠場 ASR 需要至少 2-mic 陣列和專用 DSP（如 Synaptics AudioSmart），這是 OEM 硬體選型責任 [Synaptics, retrieved 2026-04-05]。** |

##### Inversion Check（逆向驗證）

風險矩陣在以下情況低估風險：(1) 若 Google 在 2026 Q3-Q4 宣佈 Google TV 的「OEM 品牌化方案」（允許 OEM 使用自有品牌包裝 Gemini AI 並保留部分數據），風險 #1 的機率應從 4 提升至 5、影響從 4 提升至 5 — 這將是 HomeEdge 的存亡威脅。(2) 若消費電子 OEM 的平均決策週期超過 12 個月（常見），MVP 完成後到首個付費客戶的時間可能比預期長 6-12 個月，拉長 cash runway 需求。

##### Second-Order Effects（二階效應）

若上述風險大部分被成功緩解：(1) 成功的 Matter 整合經驗可以作為 Case A 的附加能力 — 部分醫療院所也有智慧設備控制需求（如 IoT 醫療器材監控）。(2) 在地服務串接的成功將吸引更多服務提供商主動合作（network effect），但也增加 SDK 的功能測試範圍。(3) 多 SoC 支援的 HAL 經驗是 team capability 的累積 — 每支援一個新平台，後續平台的支援速度都會加快。

---

### 3.6 硬體相容性評估

#### MVP 必須支援的平台

| 平台 | SoC | CPU | NPU | RAM | 優先級 |
|------|-----|-----|-----|-----|--------|
| Amlogic S928X | S928X | Cortex-A76 x1 + A55 x4 | 3.2 TOPS | 2-4 GB | **P0 — 最普及 TV/STB SoC** |
| Amlogic S928X-J | S928X-J | Cortex-A76 x1 + A55 x4 | 5 TOPS | 2-4 GB | P0 |
| MediaTek MT8696 (Genio 700) | MT8395 | Cortex-A78 x4 + A55 x4 | 4.0 TOPS | 2-8 GB | P1 |
| MediaTek Pentonic (TV SoC) | Pentonic | Cortex-A78/A76 variant | 2-8 TOPS | 2-4 GB | P1 |
| Realtek RTD1319D | RTD1319D | Cortex-A55 x4 | 0.5-1 TOPS | 1-2 GB | P2 — Phase 2 |

#### 最低硬體需求

| 需求 | 規格 | 依據 |
|------|------|------|
| CPU | ARM Cortex-A55 四核以上 | 與 Case A 相同最低規格 |
| RAM | 1 GB（推薦 2 GB+） | TV/STB 通常有 2GB+。1B Q4 模型 ~500MB + ASR (small) ~250MB + OS + app ~250MB = ~1GB 最低。 |
| 儲存 | 1 GB 可用空間 | 較大的 ASR 模型 (small vs base) + 場景模板 + Smart Home 配置 |
| NPU | 強烈建議 2+ TOPS | TV 互動對回應速度期望高。NPU 加速是實用體驗的關鍵。 |
| 麥克風 | 近場（遙控器內建）必須支援；遠場（機身陣列）可選 | 遠場需 OEM 硬體支援（2-mic+ 陣列 + DSP）。 |
| 揚聲器 | TV 內建或外接音響 | TTS 輸出通過 TV 的標準音訊輸出。 |

#### 硬體限制對 AI 能力的約束

| RAM 等級 | 可用模型 | AI 能力等級 |
|----------|---------|------------|
| 1 GB | Gemma 3 1B Q4_K_M | 基本語音控制 + FAQ + 簡單家庭秘書。品質可接受。 |
| 2 GB | Qwen 3.5 3B Q4_K_M | 多輪對話 + 場景模板 + 內容推薦基礎。品質良好。 |
| 4 GB | Phi-4-mini 3.8B Q4_K_M 或 Qwen 3.5 7B Q3 | 接近雲端品質。複雜場景可本地處理。品質優秀。 |

##### Inversion Check（逆向驗證）

硬體評估在以下情況需修正：(1) 若 Tier-2/Tier-3 OEM 的低價機上盒主力仍是 1GB RAM 的 Cortex-A53 SoC（如 Amlogic S905X4），最低 1GB RAM + A55 的要求可能排除大量存量裝置和低價新品。需實際調查台灣 STB OEM 的主力出貨規格。(2) 若 MediaTek Pentonic TV SoC 的 NPU SDK 不對外開放（僅限 Tier-1 OEM），P1 平台的支援可能受限。

##### Second-Order Effects（二階效應）

硬體相容性策略的效應：(1) TV/STB 的 SoC 更新週期快（12-18 個月一代），HAL 層需要持續追蹤新 SoC release，這是不可間斷的工程投入。(2) P0 平台 Amlogic 的開發者生態系較弱（相比 MediaTek），可能需要更多自行解決問題的能力。(3) 支援 1GB RAM 裝置意味著 SDK 必須做嚴格的記憶體管理 — 任何 memory leak 在低 RAM 裝置上都會導致 OOM crash，QA 標準必須極高。

---

## 4. Cross-Case Comparison 跨案比較

### 4.1 共用技術元件（可複用部分）

| 元件 | Case A 使用 | Case B 使用 | 共用程度 | 節省估算 |
|------|------------|------------|---------|----------|
| llama.cpp 邊緣推論引擎 | 核心 | 核心 | **95%** — 僅 HAL 層的 SoC 適配不同 | 6-8 人週 |
| GGUF 模型管理（下載、版本控制、切換） | 核心 | 核心 | **100%** | 2-3 人週 |
| 混合路由引擎（雲端 API 路由） | 核心 + PHI 分類 | 核心（無 PHI 分類） | **70%** — Case A 額外 PHI 分類層 | 3-4 人週 |
| Whisper ASR 管線 | base (INT8) | small (INT8) | **80%** — 模型不同但管線相同 | 4-5 人週 |
| 台語 ASR 微調模型 | 共用 | 共用 | **100%** | 8-12 人週 |
| Piper TTS 邊緣引擎 | 核心 | 核心 | **100%** | 2-3 人週 |
| 雲端 TTS 整合 | Azure Neural TTS | Azure Neural TTS | **100%** | 1-2 人週 |
| OEM 白標框架 | 品牌 + UI | 品牌 + UI + 喚醒詞 | **80%** — Case B 額外喚醒詞引擎 | 3-4 人週 |
| SDK 文件框架 | 中文 + 英文 | 中文 + 英文 | **90%** | 2-3 人週 |
| **共用元件節省總計** | | | | **31-44 人週（~7-10 人月）** |

**結論**：若同時開發兩個案例，共用核心可節省約 **40% 的總開發 effort**。這相當於將兩案的總開發時間從 24-26 人月（獨立開發）降至 18-20 人月（共用核心）。

### 4.2 技術風險比較

| 風險維度 | Case A (MedEdge) | Case B (HomeEdge) | 比較 |
|----------|------------------|-------------------|------|
| 法規合規風險 | **HIGH** — HIPAA + TFDA 雙重合規 | LOW — 僅基本隱私法 | Case A 風險顯著高於 Case B |
| 硬體碎片化風險 | LOW — 醫療裝置 SoC 選擇較少 | **HIGH** — TV/STB SoC 品牌多、更新快 | Case B 的 HAL 維護負擔重於 Case A |
| 系統整合風險 | **HIGH** — HIS 封閉 API、每家不同 | MEDIUM — Matter 標準化但互通性問題 | Case A 的整合不確定性更高 |
| 競爭技術風險 | LOW — 無現有邊緣 HIPAA SDK 競爭者 | **HIGH** — Google TV Gemini 持續擴展 | Case B 面臨更強的技術替代威脅 |
| AI 品質風險 | MEDIUM — 醫療場域容錯低 | MEDIUM — 消費者期望高但容錯較高 | 相當，但 Case A 錯誤後果更嚴重 |
| **綜合技術風險** | **MEDIUM-HIGH** | **MEDIUM-HIGH** | 兩案風險等級相當，但風險性質不同 |

### 4.3 推薦開發優先順序

**推薦順序：Case A (MedEdge) 優先，Case B (HomeEdge) 第二。**

理由：
1. **技術護城河**：Case A 的 HIPAA 合規 + HIS 整合一旦建立，競爭者需要 18+ 個月複製。Case B 的在地化和 Matter 整合可在 6-12 個月內被複製。
2. **共用核心策略**：先開發 Case A 的核心（含更嚴格的安全和品質要求），再將核心「放寬」用於 Case B，比反向路徑更穩妥。從高安全標準降級比從低標準升級容易。
3. **時間窗口**：Case A 的市場窗口較寬（HIPAA 2026 剛生效，邊緣醫療 AI 是新品類）。Case B 的窗口較窄（Google TV Gemini 持續擴展，每個季度壓縮差異化空間）。
4. **MVP 驗證價值**：Case A 的 MVP 成功（1 家醫療院所部署）產生的客戶案例和營收價值遠高於 Case B（1 家 OEM 整合）。

**建議時間線**：
- M1-M6：Core SDK + Case A Phase 1-2（邊緣推論 + 合規模組）
- M4-M10：Case A Phase 2-3（HIS 整合 + 驗證）+ Case B Phase 1 平行啟動（利用共用核心）
- M7-M12：Case B Phase 2-3（Smart Home + 在地服務）+ Case A beta 交付
- M10-M14：兩案 SDK beta 交付 POC 客戶

##### Inversion Check（逆向驗證）

優先順序推薦在以下情況被推翻：(1) 若 OEM 訪談驗證 Tier-2/Tier-3 TV OEM 的付費意願強烈（>60% 願意付 $10K+/device model），而醫療院所 IT 的決策週期確認 >12 個月，則 Case B 應優先 — 更快的營收驗證更重要。(2) 若創辦人的產業人脈主要在消費電子而非醫療領域，Case B 的 go-to-market 風險更低。(3) 若 seed funding 的 runway 僅 10-12 個月，Case A 的 14 個月 MVP 時間線不可行，必須先追求 Case B 的 10 個月路徑。

##### Second-Order Effects（二階效應）

若先 Case A 後 Case B 的策略執行成功：(1) Case A 的醫療合規經驗成為品牌資產 — 「能做醫療合規的團隊做消費電子一定沒問題」的信譽效應。(2) Case A 的高安全標準核心用於 Case B 時，可能導致 Case B 的 SDK 比實際需要更重（over-engineered），需要主動精簡。(3) 同時維護兩個垂直的 SDK 版本會使產品管理和 QA 複雜度翻倍，需要在 M10 前建立清晰的版本管理和發佈流程。

---

## 外部依賴地圖

### Case A (MedEdge)

| 依賴項 | 類型 | 風險等級 | 替代方案 |
|--------|------|---------|----------|
| MediaTek Genio SoC + NeuroPilot SDK | 硬體平台 | MEDIUM — Genio 420 仍在 sampling | Qualcomm QCS6490 作為備案 |
| 雲端 LLM API（DeepSeek、OpenAI、Anthropic） | 第三方 API | LOW — 三家供應商互備 | 多供應商策略已內建 |
| 台灣 HIS 供應商 API access | 合作夥伴 | **HIGH** — 封閉生態，需個別談判 | FHIR 標準介面作為長期替代 |
| HIPAA BAA 法律服務 | 專業服務 | MEDIUM — 需要經驗豐富的律師 | 合規顧問公司（Compliancy Group 等） |
| TFDA 法規認定 | 監管機構 | MEDIUM — 審查時間不確定 | 功能範圍縮減為最保守的非 SaMD 定義 |

### Case B (HomeEdge)

| 依賴項 | 類型 | 風險等級 | 替代方案 |
|--------|------|---------|----------|
| Amlogic S928X/J SoC + NPU SDK | 硬體平台 | LOW — 已量產 | MediaTek 作為 P1 平台 |
| MediaTek Pentonic / Genio TV SoC | 硬體平台 | MEDIUM — SDK 開放程度不確定 | Amlogic 優先 |
| Matter SDK (connectedhomeip) | 開源生態 | MEDIUM — 互通性仍有問題 | 限定認證裝置清單 |
| 雲端 LLM API | 第三方 API | LOW — 與 Case A 相同策略 | 多供應商 |
| 在地服務 API（NHI、Uber Eats、高鐵） | 合作夥伴 | **HIGH** — 商務談判 + API 穩定性 | 先從公開 API 服務開始 |
| 台語 ASR 訓練數據 | 研究資源 | MEDIUM — 公開資料集有限 | CLiFT-ASR、TAT-MOE corpus |

---

*此技術可行性評估由 Technical Architect 於 2026-04-05 完成。完整證據鏈見 `.worklog/202604/edge-ai-assistant/phase-2-parallel-analysis/`（TA-R1 至 TA-R15、TA-F1 至 TA-F10、TA-D1 至 TA-D5）。*
