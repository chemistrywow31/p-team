# 營運計畫：MedEdge (Case A) & HomeEdge (Case B) — Edge AI 助理 SDK

---

**Confidence Level（信賴度）**: Medium — PESTLE 分析和團隊規劃建立在多個已驗證來源之上（HIPAA 合規成本資料來自 Medcurity/FortnexShield/Compyl、台灣軟體工程師薪資來自 Glassdoor/PayScale/NodeFlair、LLM API 定價來自 CloudIDR）。主要不確定性在於：(1) 台灣 AI 人才市場的實際招募難度和薪資溢價尚需驗證；(2) TFDA 對「非 SaMD」認定的時程和成本存在不確定性；(3) 雲端 LLM API 定價持續波動，12 個月後成本預測的可靠性有限。

**Falsification Condition（否證條件）**: 若台灣 AI/NLP 資深工程師的實際招募時間超過 6 個月（導致 MVP 時程延誤 3+ 個月），或若 HIPAA 合規的首年成本超過 USD 150K（使 Case A 的 burn rate 超出 seed funding 承受範圍），則本營運計畫的核心假設需全面修訂。

**Data Sources（資料來源）**:
- [Medcurity — HIPAA Compliance Cost 2026](https://medcurity.com/hipaa-compliance-cost/) [retrieved 2026-04-05]
- [FortnexShield — HIPAA Compliance Cost 2026](https://fortnexshield.com/hipaa-compliance-cost/) [retrieved 2026-04-05]
- [Compyl — HIPAA Compliance Cost](https://compyl.com/blog/how-much-does-hipaa-compliance-cost/) [retrieved 2026-04-05]
- [NodeFlair — Software Engineer Salary Taiwan 2026](https://nodeflair.com/salaries/taiwan-software-engineer-salary) [retrieved 2026-04-05]
- [Glassdoor — Senior Software Engineer Salary Taipei](https://www.glassdoor.com/Salaries/taipei-senior-software-engineer-salary-SRCH_IL.0,6_IM1132_KO7,31.htm) [retrieved 2026-04-05]
- [Jobicy — AI Engineer Salary Taiwan](https://jobicy.com/salaries/tw/ai-engineer) [retrieved 2026-04-05]
- [CloudIDR — LLM API Pricing 2026](https://www.cloudidr.com/llm-pricing) [retrieved 2026-04-05]
- [Second Talent — Global AI Talent Shortage Statistics 2026](https://www.secondtalent.com/resources/global-ai-talent-shortage-statistics/) [retrieved 2026-04-05]
- [Focus Taiwan — Semiconductor Talent Shortage](https://focustaiwan.tw/business/202507280010) [retrieved 2026-04-05]
- [PMC — Taiwan Smart Healthcare Value Chain](https://pmc.ncbi.nlm.nih.gov/articles/PMC12786189/) [retrieved 2026-04-05]
- [ICLG — Digital Health Taiwan 2026](https://iclg.com/practice-areas/digital-health-laws-and-regulations/taiwan) [retrieved 2026-04-05]
- [ICLG — Data Protection Taiwan](https://iclg.com/practice-areas/data-protection-laws-and-regulations/taiwan) [retrieved 2026-04-05]
- [K&L Gates — Taiwan PDPA Amendments](https://www.klgates.com/New-Developments-in-the-Taiwan-Personal-Data-Protection-Act-1-13-2026) [retrieved 2026-04-05]
- [PoliWriter — CCPA Compliance Cost 2026](https://poliwriter.com/cost/ccpa-compliance-cost) [retrieved 2026-04-05]
- [510kFDA — FDA 510K Costs](https://510kfda.com/pages/fda-510k-costs) [retrieved 2026-04-05]
- [i3CGlobal — FDA 510k Fee Table 2026](https://www.i3cglobal.com/fda-510k-fees/) [retrieved 2026-04-05]
- [Deep Market Insights — Taiwan Smart TV Market](https://deepmarketinsights.com/vista/insights/smart-tv-market/taiwan) [retrieved 2026-04-05]
- [CISEMA — TFDA AI Guidelines](https://cisema.com/en/taiwan-fda-updates-ai-medical-device-technical-guidelines/) [retrieved 2026-04-05]
- [Arkenea — HIPAA Compliant App Development 2026](https://arkenea.com/blog/guide-hipaa-compliance/) [retrieved 2026-04-05]
- [Pharmaboardroom — Healthy Taiwan](https://pharmaboardroom.com/articles/healthy-taiwan-becoming-asias-most-future-ready-healthcare-system/) [retrieved 2026-04-05]

**Framework Variant（分析框架）**: Hybrid Product / Early Market / New Idea Validation — PESTLE（含強化 Legal/Regulatory）+ 團隊結構規劃 + 三階段擴展策略 + 固定/變動成本拆分

---

## 目錄

1. [PESTLE 分析矩陣](#1-pestle-分析矩陣)
2. [法規合規路線圖](#2-法規合規路線圖)
3. [團隊結構規劃](#3-團隊結構規劃)
4. [擴展策略（1x → 10x → 100x）](#4-擴展策略)
5. [營運成本拆分](#5-營運成本拆分)
6. [營運風險評估](#6-營運風險評估)
7. [合作夥伴策略](#7-合作夥伴策略)
8. [永續性評估](#8-永續性評估)
9. [跨案比較與建議](#9-跨案比較與建議)

---

# Case A: MedEdge — 醫療院所 AI 助理 SDK

---

## 1. PESTLE 分析矩陣

### 1.1 Political（政治因素）

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 台灣 | 「健康台灣深耕計畫」(2025-2029) 投入 NTD 489 億（約 USD 15 億）推動 NHI 永續性和 AI/大數據醫療應用 | **正面**：政府資金推動醫療數位化，降低醫療院所 AI 投資的政策風險 | H |
| 台灣 | 台灣 AI Action Plan 2.0 (2023-2026) 引導政策支持 AI 產業 | **正面**：AI 產業政策環境友善，可能有研發補助或稅務優惠 | M |
| 美國 | HIPAA 2026 安全規則將加密從 addressable 改為 mandatory | **正面**：法規壓力推動醫療機構升級安全基礎設施，創造 MedEdge 的搭便車採購機會 | H |
| 美國 | 政黨輪替可能影響醫療法規執行力度 | **中性偏負面**：共和黨政府傾向放鬆監管，可能降低 HIPAA 合規壓力；但 2026 安全規則已在流程中 | M |
| 跨市場 | 美中科技競爭可能影響 LLM API 供應商選擇 | **負面**：DeepSeek（中國供應商）作為主要雲端 LLM 可能面臨醫療客戶的地緣政治疑慮 | M |

[PMC — Taiwan Smart Healthcare](https://pmc.ncbi.nlm.nih.gov/articles/PMC12786189/), [Pharmaboardroom — Healthy Taiwan](https://pharmaboardroom.com/articles/healthy-taiwan-becoming-asias-most-future-ready-healthcare-system/), [Medcurity — HIPAA 2026](https://medcurity.com/hipaa-compliance-cost/)

#### Inversion Check（逆向驗證）

此政治因素評估在以下情況被推翻：(1)「健康台灣深耕計畫」的資金實際上主要流向大型 HIS 供應商和醫學中心，中小型新創公司和嵌入式 SDK 供應商無法申請或受惠，則政策正面效應不成立。(2) 美國 HIPAA 2026 安全規則在國會壓力下延遲實施或大幅放寬（如加密仍維持 addressable），則法規推動的合規採購窗口消失。(3) 台灣政府在美中科技競爭升溫下限制使用中國 AI 供應商，迫使放棄 DeepSeek 作為低成本雲端選項。

#### Second-Order Effects（二階效應）

若政治環境如評估般有利：(1) 台灣政府的醫療 AI 投資將吸引更多新創公司進入市場，2-3 年後醫療 AI SDK 競爭可能加劇，MedEdge 的先發優勢需在政策紅利期間轉化為客戶基礎和合規紀錄。(2) HIPAA 2026 的強制加密執行將驅動整個美國醫療 IT 供應鏈升級，MedEdge 可搭便車進入醫院的安全升級預算項目，但這也意味著競爭者（Hyro、Aisera）同樣會加速推出合規方案。(3) 地緣政治風險使雲端 LLM 的供應商選擇成為銷售對話的一部分——美國醫療客戶可能明確要求不使用中國 AI 供應商，限制成本最佳化空間。

### 1.2 Economic（經濟因素）

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 台灣 | 台灣醫療資訊軟體市場 USD 12.8B (2025)，CAGR 13.7% | **正面**：市場持續成長，醫療 IT 預算穩定 | H |
| 台灣 | 台灣新創融資環境相對美國偏保守，VC 規模小 | **負面**：seed/Series A 融資金額可能不足以支撐 14 個月的 MVP 開發 | H |
| 美國 | 利率環境和 VC 投資趨勢影響融資可行性 | **中性**：醫療 AI 仍是 VC 關注領域（Hyro $95M、Suki $165M 融資紀錄），但新創估值受壓 | M |
| 全球 | LLM API 價格持續下降（2025-2026 下降約 80%） | **正面**：雲端 LLM 轉售成本持續降低，改善毛利結構 | M |

[CloudIDR — LLM Pricing 2026](https://www.cloudidr.com/llm-pricing)

#### Inversion Check（逆向驗證）

此經濟評估在以下情況被推翻：(1) 台灣醫療院所因 NHI 總額預算制壓力而縮減 IT 採購預算，AI 投資被視為非必要支出而延後。(2) 全球經濟衰退導致 VC 凍結醫療 AI 投資，MedEdge 在 MVP 開發中期面臨現金流斷裂。(3) LLM API 價格在降至低點後因供應商整併而回升，或因 AI 監管要求（如模型合規認證）而增加隱性成本。

#### Second-Order Effects（二階效應）

若經濟環境如評估般穩定：(1) LLM API 成本下降使 MedEdge 的「雲端 LLM 轉售」營收模式利潤空間擴大，但也使競爭者進入門檻降低。(2) 台灣融資環境保守意味著 MedEdge 必須以更精實的方式運作（4-5 人 MVP 團隊），反而可能成為優勢——forced discipline 產生更高的資本效率。(3) 醫療院所的 IT 預算穩定性意味著一旦進入採購流程，被取消的風險低於消費電子，但前提是銷售週期必須被充分資金覆蓋。

### 1.3 Social（社會因素）

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 台灣 | 護理人力短缺持續擴大，衛福部推動數位化減輕人力壓力 | **正面**：自助服務 kiosk 的需求動力直接來自人力短缺 | H |
| 台灣 | 高齡化社會（65+ 人口占比 >20%）對 AI 互動的接受度和數位素養 | **負面**：高齡用戶可能抗拒 AI kiosk 互動，偏好人工服務 | H |
| 台灣 | 台語使用者主要集中在 55+ 歲族群，正是醫療院所的高頻使用者 | **正面/負面**：台語 ASR 是差異化，但技術成熟度不足可能降低體驗 | M |
| 美國 | 病患對數位醫療服務的期望持續提升 | **正面**：支持 AI 自助服務的需求側 | M |

#### Inversion Check（逆向驗證）

社會因素評估在以下情況被推翻：(1) 台灣醫療工會成功推動「AI 不得取代護理行政人員」的法規限制，阻礙 AI kiosk 的部署規模。(2) 高齡用戶對 AI kiosk 的實際完成率低於 30%（低於醫療自助 kiosk 既有的 90-97% 採用率基準），使用場景被嚴重限縮。(3) 台語 ASR 的 85% MVP 準確率在實際醫療場域中因方言變異和環境噪音而降至 60% 以下，產生負面用戶體驗。

#### Second-Order Effects（二階效應）

若社會因素如評估般運作：(1) 護理人力短缺的持續將使「AI 自助服務」從 nice-to-have 轉變為 must-have，加速醫療院所的 AI 投資決策。(2) 成功的高齡用戶 AI 互動案例將產生強大的社會示範效應，但失敗案例（如 AI 排錯診、老人無法操作）也會被媒體放大。(3) 台語 ASR 的成功將建立文化認同感，成為差異化的情感壁壘——但也可能引發客語使用者的需求，擴大語言支援範圍。

### 1.4 Technological（技術因素）

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 全球 | 2026 年被稱為邊緣 AI 的「mass market inflection point」 | **正面**：硬體能力首次足以支撐嵌入式 LLM 推論 | H |
| 全球 | 量化 LLM（GGUF Q4_K_M）保留 95%+ 原始模型能力 | **正面**：邊緣推論品質可達商用標準 | H |
| 全球 | 台灣 HIS 系統多為封閉 API，FHIR 標準化仍在推動中 | **負面**：每家 HIS 的整合需個別 POC，增加交付不確定性 | H |
| 台灣 | MediaTek Genio 420/Pro 5100 提供 7.2-53 TOPS NPU | **正面**：本土晶片商提供硬體支援，可能成為策略夥伴 | M |

#### Inversion Check（逆向驗證）

技術評估在以下情況被推翻：(1) 量化 0.8-1B 模型在 512MB RAM 醫療裝置上的實際推論速度低於 3 tok/s，導致語音互動回應延遲超過 3 秒，使用體驗不可接受。(2) FHIR 標準化在台灣快速普及（2027 年達 80%+ 醫院），降低 HIS 整合的差異化價值。(3) 競爭者使用 GPT-5 邊緣版本在 6 個月內建構功能等同的 HIPAA SDK。

#### Second-Order Effects（二階效應）

若技術環境如評估般有利：(1) 邊緣 AI 的 mass market inflection 意味著 MedEdge 的核心推論引擎不是技術壁壘——真正的壁壘是垂直整合深度（HIPAA + HIS）。(2) FHIR 標準化的推進是雙刃劍——降低 HIS 整合難度的同時也降低競爭者的進入門檻，但 MedEdge 作為先發者可將已有的 HIS 連接器升級為 FHIR-native。(3) MediaTek 作為本土夥伴的價值不僅在硬體，更在其 OEM 客戶關係——Genio 的 OEM 客戶即是 MedEdge 的潛在客戶。

### 1.5 Legal/Regulatory（法律/法規因素）— 優先維度（法規複雜度 = HIGH）

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 美國 | HIPAA 2026 安全規則：加密從 addressable 改為 mandatory | **高影響**：MedEdge 的邊緣本地處理架構是最直接的合規路徑，但需完成 BAA、RBAC、審計日誌全套建置 | H |
| 美國 | FDA SaMD（Software as a Medical Device）：若功能涉及診斷建議則需 510(k) 審查 | **高影響**：MedEdge 必須嚴格限制在非 SaMD 功能範圍（排班、掛號、衛教），避免觸發 FDA 審查。FDA 510(k) 費用 USD 30K-44K [510kFDA, retrieved 2026-04-05]，小型企業費用 USD 6,517 [i3CGlobal, retrieved 2026-04-05] | H |
| 台灣 | TFDA AI 醫療器材技術指引（2025.08.14 實施）：CADe/CADx 需審查，行政管理功能不在範圍 | **中等影響**：MedEdge 的掛號排班功能應不在 SaMD 範疇，但需取得 TFDA 書面確認函 | H |
| 台灣 | 台灣 PDPA 2025 修正案：成立個資保護委員會（PDPC），強化資料外洩通報義務 | **中等影響**：PHI 本地處理架構天然合規，但需建立資料外洩通報流程 | M |
| 美國 | CCPA/CPRA：加州隱私法要求風險評估，小型企業合規成本 USD 5K-15K [PoliWriter, retrieved 2026-04-05] | **低影響**：MedEdge 主要處理 B2B SDK 授權，直接接觸消費者數據有限 | L |

**合規成本估算（Case A）**:

| 合規項目 | 首年成本 | 年度持續成本 | 時程影響 |
|----------|---------|-------------|---------|
| HIPAA 合規建置（風險評估、政策制定、加密模組、審計日誌） | USD 50K-100K [Medcurity, retrieved 2026-04-05] | USD 20K-35K [Compyl, retrieved 2026-04-05] | +3-4 個月 |
| HIPAA BAA 法律服務 | USD 10K-25K [Internal estimate — no external source] | USD 5K-10K | +1 個月 |
| TFDA 非 SaMD 確認（法規顧問 + 文件準備） | USD 15K-30K [Internal estimate — no external source] | USD 5K-10K | +2-3 個月 |
| FDA 510(k) 準備（僅在功能擴展至 SaMD 邊界時） | USD 30K-44K [510kFDA, retrieved 2026-04-05] | N/A | +6-9 個月 |
| 台灣 PDPA 合規 | USD 5K-10K [Internal estimate — no external source] | USD 3K-5K | +1 個月 |
| **合計（非 SaMD 路徑）** | **USD 80K-165K** | **USD 33K-60K** | **+3-4 個月（平行作業）** |

[Medcurity — HIPAA Cost 2026](https://medcurity.com/hipaa-compliance-cost/), [Compyl — HIPAA Cost](https://compyl.com/blog/how-much-does-hipaa-compliance-cost/), [510kFDA — 510K Costs](https://510kfda.com/pages/fda-510k-costs), [CISEMA — TFDA Guidelines](https://cisema.com/en/taiwan-fda-updates-ai-medical-device-technical-guidelines/)

#### Inversion Check（逆向驗證）

法規評估在以下情況被推翻：(1) HHS 在 HIPAA 2026 執行指南中明確表示「加密端到端傳輸即滿足 PHI 保護要求，邊緣處理非必要」——此解釋將消除 MedEdge 的「PHI 不離開裝置」差異化。(2) TFDA 將排班掛號功能中的「根據症狀建議科別」裁定為 SaMD Class II，合規成本從 USD 80K 跳升至 USD 200K+，開發時程延長 12+ 個月。(3) 台灣 PDPC 成立後採取高壓執法態度，即使 PHI 在本地處理仍要求取得獨立資安認證，增加年度合規成本 USD 30K+。

#### Second-Order Effects（二階效應）

若法規環境如評估般運作：(1) 成功取得 HIPAA 合規和 TFDA 非 SaMD 確認將建立法規先例，後進者可參考 MedEdge 的路徑加速合規——法規護城河的持久性取決於合規經驗的隱性知識（know-how），而非公開的合規文件。(2) HIPAA 2026 強制加密的全面實施將在 2027-2028 年創造大量醫療 IT 安全升級預算，MedEdge 可搭便車進入這些預算項目。(3) 台灣 PDPC 的成立長期來看有利於建立台灣的資料保護信譽，增加台灣醫療 AI 產品進入國際市場的公信力。

### 1.6 Environmental（環境因素）

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 全球 | 邊緣推論的能耗遠低於雲端 LLM 推論 | **正面**：邊緣 AI 架構天然具有「綠色 AI」敘事優勢，可用於 ESG 報告 | L |
| 台灣 | 健康台灣計畫含 ESG 導向 | **正面**：MedEdge 的邊緣處理可對接醫療院所的 ESG 報告 | L |
| 全球 | 電子廢棄物法規（如 EU WEEE） | **低影響**：MedEdge 是軟體 SDK，不生產硬體，電子廢棄物非直接責任 | L |

#### Inversion Check（逆向驗證）

環境因素評估被推翻的情境極端：(1) 若 AI 產業的碳足跡成為重大公關議題，「所有 AI 都是能源消耗者」的敘事可能覆蓋邊緣 AI 的效率優勢。(2) 若台灣或美國政府對 AI 系統實施碳足跡報告義務，SDK 供應商可能需要提供模型推論的能耗數據，增加合規範圍。

#### Second-Order Effects（二階效應）

若環境因素保持低嚴重度：(1) MedEdge 可在行銷素材中使用「邊緣 AI = 低碳 AI」的敘事，作為次要差異化，但不應作為主要銷售論點。(2) 長期而言，隨著 ESG 報告在醫療產業成為標配，「AI 解決方案的碳足跡」可能成為採購決策的考量因素之一——MedEdge 的邊緣架構在此維度具有先天優勢。

---

## 2. 法規合規路線圖（Case A）

### 2.1 合規時程

```
M1-M2:   聘請 HIPAA 合規顧問 + TFDA 法規顧問
M2-M4:   HIPAA 風險評估 + 安全政策制定 + TFDA 非 SaMD 預審會議
M4-M8:   HIPAA 合規模組開發（AES-256、RBAC、審計日誌、PHI 分類器）
M6-M8:   BAA 模板法律審查 + TFDA 非 SaMD 確認函申請
M8-M10:  HIPAA 合規內部審查 + 第三方安全測試
M10-M12: TFDA 確認函取得（預期）
M12-M14: 首家客戶部署 + HIPAA 合規驗證（實際場域）
M18+:    美國市場擴展 — 評估 FDA 510(k) 需求（視功能範圍而定）
```

### 2.2 IP 考量

- **開源授權合規**：llama.cpp (MIT)、Whisper (MIT)、HAPI FHIR (Apache 2.0) — 商用相容，需在 SDK 文件中標註
- **專利風險**：語音 AI 和醫療 kiosk 領域存在大量專利（Nuance/Microsoft、Google），需進行 FTO（Freedom-to-Operate）分析
- **商標**：「MedEdge」需在台灣和美國進行商標查詢和註冊
- FTO 分析預估成本：USD 15K-30K [Internal estimate — no external source]
- 商標註冊（台灣 + 美國）：USD 3K-8K [Internal estimate — no external source]

#### Inversion Check（逆向驗證）

此合規路線圖在以下情況被推翻：(1) TFDA 的預審會議等待時間超過 3 個月（台灣法規機構人力有限），延遲整體時程。(2) HIPAA 第三方安全測試發現嵌入式裝置場景需要 TPM 硬體安全模組，增加對 OEM 硬體的依賴。(3) FTO 分析發現 Nuance/Microsoft 持有關鍵的「醫療語音 AI kiosk」相關專利，需要設計繞行方案。

#### Second-Order Effects（二階效應）

若合規路線圖按計畫執行：(1) 成功的 HIPAA 合規紀錄將成為最強的銷售素材——「已通過 HIPAA 審查」是醫療 IT 採購的必要條件。(2) TFDA 非 SaMD 確認函的取得將為台灣醫療 AI SDK 產業建立先例，可能吸引後進者參考此路徑，降低法規不確定性但也降低護城河。(3) 合規團隊（法規顧問 + 法律服務）的成本在 MVP 階段佔比高（約 15-20% 總預算），但隨營收增長，合規成本的佔比將快速下降。

---

## 3. 團隊結構規劃（Case A）

### 3.1 Phase 1: MVP 團隊（M1-M14，4-5 人核心 + 2 名顧問）

| 角色 | 人數 | 月薪（USD） | 招募時點 | 理由 |
|------|------|------------|---------|------|
| 創辦人/CTO（邊緣 AI 架構 + 專案管理） | 1 | $8K-10K（台灣資深工程師水準） | M0 | 核心技術決策者，14 年 DevOps/NLP/LLM 經驗 |
| 資深嵌入式 AI 工程師（llama.cpp + HAL + NPU） | 1 | $6K-8K | M1 | 邊緣推論引擎核心開發，需有 ARM 嵌入式經驗 |
| 全端工程師（雲端路由 + Studio 工具 + API） | 1 | $5K-7K | M1 | 雲端 LLM 路由、OEM Studio 工具、SDK API |
| 語音 AI 工程師（ASR/TTS + 台語微調） | 1 | $5K-7K | M2 | 語音管線開發 + 台語 ASR 微調 |
| 醫療 IT 整合工程師（HIS Bridge + HIPAA 模組） | 1 | $6K-8K | M3 | 需有醫療 IT 或 HL7/FHIR 背景，台灣此類人才稀缺 |
| HIPAA 合規顧問（兼職） | 0.3 FTE | $3K-5K | M1 | 合規架構設計 + 風險評估 + 文件準備 |
| TFDA 法規顧問（兼職） | 0.2 FTE | $2K-3K | M2 | TFDA 預審 + 非 SaMD 確認函申請 |

**MVP 階段月燒率**: USD 35K-48K（薪資）+ USD 10K-15K（基礎設施 + 合規 + 辦公）= **USD 45K-63K/月**

**薪資參考**: 台灣 AI 工程師平均年薪 USD 98.7K [Jobicy, retrieved 2026-04-05]；資深軟體工程師年薪 NT$1.5M-2M（USD 47K-63K）[NodeFlair, retrieved 2026-04-05]；AI/NLP 專業有 20-50% 溢價 [Glassdoor, retrieved 2026-04-05]

### 3.2 Phase 2: Growth 團隊（M15-M24，成長至 8-10 人）

| 角色 | 人數 | 招募時點 | 觸發條件 |
|------|------|---------|---------|
| 業務開發經理（醫療 IT BD） | 1 | M14 | SDK beta 交付完成，開始正式銷售 |
| 客戶成功工程師（技術支援 + HIS 整合） | 1 | M16 | 首家付費客戶簽約 |
| 資深嵌入式工程師（多平台支援） | 1 | M16 | 支援第二、第三個 SoC 平台 |
| QA 工程師（合規測試 + 多平台迴歸） | 1 | M18 | SDK 版本管理和合規測試自動化 |
| 美國市場 BD（遠端/兼職） | 0.5 FTE | M20 | 台灣市場驗證完成，準備美國擴展 |

**Growth 階段月燒率**: **USD 80K-110K/月**

### 3.3 Phase 3: Scale 團隊（M25+，成長至 15-20 人）

| 角色 | 人數 | 招募時點 | 觸發條件 |
|------|------|---------|---------|
| 產品經理 | 1 | M24 | 多客戶管理 + 產品路線圖需專人負責 |
| DevOps / SRE 工程師 | 1 | M24 | 雲端基礎設施和 CI/CD 自動化 |
| 法規合規專員（專職） | 1 | M26 | 美國市場合規需求增加 |
| 客戶成功團隊擴編 | 2 | M28 | 10+ 客戶需要持續支援 |
| 美國業務團隊 | 2 | M30 | 美國市場正式進入 |
| 額外工程師（新功能 + 維護） | 2-3 | M28-36 | 新功能需求和技術債處理 |

**Scale 階段月燒率**: **USD 160K-230K/月**

### 3.4 組織架構

```
Phase 1 (MVP):    創辦人/CTO ─┬─ 嵌入式 AI 工程師
                               ├─ 全端工程師
                               ├─ 語音 AI 工程師
                               ├─ 醫療 IT 整合工程師
                               ├─ HIPAA 顧問（兼職）
                               └─ TFDA 顧問（兼職）

Phase 2 (Growth):  創辦人/CTO ─┬─ Engineering Lead ─┬─ 嵌入式團隊（2人）
                               │                    ├─ 全端 + QA（2人）
                               │                    └─ 語音 AI（1人）
                               ├─ BD 經理 ─── 客戶成功工程師
                               └─ 合規顧問（兼職）

Phase 3 (Scale):   CEO ────┬─ VP Engineering ─── Engineering（8-10人）
                           ├─ VP Sales ─── BD + 客戶成功（4-5人）
                           ├─ Product Manager
                           ├─ Compliance Officer
                           └─ DevOps / SRE
```

### 3.5 Build vs Outsource

| 功能 | 決策 | 理由 |
|------|------|------|
| 核心 SDK 開發 | **Build** | 核心競爭力，不可外包 |
| HIPAA 合規架構設計 | **Build（顧問輔助）** | 合規 know-how 是護城河，架構設計必須內部掌握 |
| TFDA 法規申請 | **Outsource（法規顧問）** | 台灣醫療法規顧問專業分工成熟，無需全職人力 |
| 台語 ASR 訓練數據標註 | **Outsource（群眾標註）** | 大量語音標註可用群眾外包（如 Appen、本地標註公司） |
| UI/UX 設計（Studio 工具） | **Outsource（Phase 1）→ Build（Phase 2）** | MVP 階段可用外包設計，Growth 後招募專職 |
| 會計/法務 | **Outsource** | 新創公司標準做法 |

#### Inversion Check（逆向驗證）

團隊規劃在以下情況需修正：(1) 台灣 AI 工程師招募時間超過 3 個月——台灣半導體產業人才缺口達 34,000 人 [Focus Taiwan, retrieved 2026-04-05]，AI 人才被半導體大廠（台積電、聯發科）虹吸，新創公司的薪資競爭力不足。(2) 醫療 IT 整合工程師（需同時具備 AI 和醫療 IT 背景）在台灣的年供給量 <50 人，可能需要從零培訓。(3) 創辦人同時擔任 CTO 和專案管理在 M6 後出現瓶頸——技術深度和管理幅度無法同時兼顧。

#### Second-Order Effects（二階效應）

若團隊如計畫組建：(1) 5 人 MVP 團隊的 bus factor 極低——任何一人離職都可能導致 1-2 個月的進度延誤。需建立完整的技術文件和 code review 文化以降低 key person risk。(2) 台灣 AI 人才的薪資預期正快速上升（受半導體產業帶動），2027-2028 年的招募成本可能比 2026 年高 20-30%。(3) Growth 階段從工程主導轉向業務+工程並行時，組織文化衝突可能出現——醫療 BD 的長銷售週期和工程團隊的快速迭代節奏需要平衡。

---

## 4. 擴展策略（Case A）

### 4.1 Launch (1x)：MVP → 3 家 POC 客戶

**目標**：完成 SDK MVP，取得 2-3 家台灣客戶的 POC

| 維度 | 狀態 |
|------|------|
| 團隊 | 4-5 名工程師 + 2 名兼職顧問 |
| 客戶 | 2-3 家 POC（台灣醫療設備 OEM 或醫療院所） |
| 基礎設施 | 單一雲端環境（GCP/AWS），手動部署 |
| 支援模式 | 創辦人+工程師直接支援（white-glove） |
| 流程自動化 | 10%（幾乎全手動） |
| 月營收 | USD 0-20K（POC 可能免費或低價） |

**關鍵瓶頸**：HIS 整合的客製化工作量（每家 HIS 4-8 週）

### 4.2 Growth (10x)：3 家 → 10 家付費客戶

**目標**：台灣 5-8 家 + 美國 2-3 家付費客戶

| 維度 | 10x 狀態 | 必要變革 |
|------|---------|---------|
| 團隊 | 8-10 人 | 新增 BD、客戶成功、QA |
| 客戶 | 8-12 家付費 | 標準化整合流程 |
| 基礎設施 | 多區域雲端（台灣 + 美國），自動化 CI/CD | 需要 DevOps 投資 |
| 支援模式 | L1（客戶成功）+ L2（工程師）分層 | 建立 ticket 系統和 SLA |
| 流程自動化 | 30-40%（SDK 建置自動化、監控自動化） | 投資 CI/CD + 監控工具 |
| 月營收 | USD 50K-100K | 年維護收入開始疊加 |

**10x 時會崩潰的環節**：
1. **HIS 整合**：每家客戶的 HIS 不同，純手動整合無法支撐 10 家客戶。**解法**：建立 HIS 連接器框架，將常見 HIS 的整合模板化
2. **合規文件管理**：每家客戶需要獨立的 BAA 和合規證明。**解法**：標準化合規文件模板和自動化生成
3. **多 SoC 平台測試**：回歸測試矩陣成長（平台 x 模型 x 功能）。**解法**：建立硬體測試農場和自動化迴歸測試

### 4.3 Scale (100x)：10 家 → 50-100+ 家客戶

**目標**：成為醫療嵌入式 AI SDK 的標準方案

| 維度 | 100x 狀態 | 必要變革 |
|------|----------|---------|
| 團隊 | 15-20 人（台灣）+ 5-8 人（美國） | 設立美國辦公室 |
| 客戶 | 50-100+ 家（台灣 + 美國 + 東南亞） | 需要通路合作夥伴 |
| 基礎設施 | 全球雲端、邊緣 OTA 平台、模型版本管理 | 企業級 DevOps |
| 支援模式 | L1/L2/L3 三層 + 自助文件 + 社群 | 建立 developer relations |
| 流程自動化 | 70%+（SDK 建置、測試、合規文件、OTA） | 重大平台投資 |
| 月營收 | USD 300K-500K+ | 經常性收入為主 |

**100x 的根本性變革**：
1. **從專案交付到平台產品**：每家客戶的 HIS 整合不能再是專案制，需要建立自助式的 HIS connector marketplace
2. **多市場合規管理**：美國 HIPAA + 台灣 TFDA + 歐盟 MDR + GDPR + 日本 PMDA——每個市場的合規成本是獨立的
3. **邊緣 OTA 平台**：100+ 家客戶的裝置需要安全的 OTA 模型更新機制
4. **組織從 flat 到 functional**：需要 VP Engineering、VP Sales、Compliance Officer 等管理層級

#### Inversion Check（逆向驗證）

擴展策略在以下情況被推翻：(1) 醫療 IT 的採購週期始終維持 12-18 個月，即使產品成熟也無法縮短——100 家客戶可能需要 8-10 年而非 5 年。(2) 每個新市場的合規建立成本（18+ 個月 + USD 200K+）使跨國擴展的 ROI 不足以支撐。(3) HIS 整合的長尾效應——台灣有數十家 HIS 供應商，每家的整合維護成本持續累積，在 50 家客戶時 HIS 維護工程量超過新功能開發量。

#### Second-Order Effects（二階效應）

若擴展按計畫進行：(1) 50+ 家客戶的部署數據（去識別化）將成為 AI 模型優化的飛輪，每一輪模型更新都使產品更適合醫療場域。(2) 客戶基礎的成長將吸引 HIS 供應商主動建立整合——從 MedEdge 追求 HIS 整合轉變為 HIS 供應商追求 MedEdge 認證。(3) 100x 規模的公司將成為醫療 AI 收購標的（Epic、Microsoft、Google Health 可能的收購者），公司必須在 M24 前建立清晰的 IP 策略以最大化收購價值。

---

## 5. 營運成本拆分（Case A — Financial Analyst 輸入）

### 5.1 固定 vs 變動成本

| 成本類別 | 固定/變動 | Launch (1x) 月均 | Growth (10x) 月均 | Scale (100x) 月均 |
|----------|---------|------------------|-------------------|-------------------|
| 團隊薪資 | 半固定 | USD 35K-48K | USD 80K-110K | USD 180K-260K |
| 辦公室/共用空間 | 固定 | USD 2K-3K | USD 4K-6K | USD 10K-15K |
| 法規合規（律師、顧問、審計） | 固定 | USD 5K-8K | USD 4K-6K | USD 8K-15K |
| 開發工具/SaaS | 固定 | USD 1K-2K | USD 3K-5K | USD 8K-12K |
| 雲端基礎設施（內部開發用） | 半變動 | USD 1K-2K | USD 3K-5K | USD 8K-15K |
| 雲端 LLM API 轉售成本 | 變動 | USD 0.5K-1K | USD 3K-8K | USD 15K-40K |
| 硬體測試設備 | 固定（一次性攤提） | USD 1K-2K | USD 2K-3K | USD 3K-5K |
| 行銷/展會 | 半固定 | USD 1K-2K | USD 5K-10K | USD 15K-25K |
| 保險（Professional Liability + E&O） | 固定 | USD 1K-2K | USD 2K-4K | USD 5K-10K |
| **月均總成本** | | **USD 48K-70K** | **USD 106K-157K** | **USD 252K-397K** |

### 5.2 關鍵成本假設

- **雲端 LLM API 轉售毛利**：假設 30-50% markup（買入 USD 0.14/MTok，賣出 USD 0.005-0.015/次）
- **人力成本佔比**：Launch 72% → Growth 70% → Scale 65%（隨自動化提升而下降）
- **合規成本佔比**：Launch 10-11% → Growth 4-5% → Scale 3-4%（固定成本被營收稀釋）

#### Inversion Check（逆向驗證）

成本估算在以下情況需上修：(1) AI 工程師薪資因半導體產業競爭而較估計高 20-30%，人力成本在 Launch 階段從 USD 35K-48K 增至 USD 42K-62K。(2) HIPAA 合規的第三方安全測試費用遠超預期（USD 30K+ vs. 預估 USD 10K），因為嵌入式醫療裝置的安全測試是較新場景，缺乏標準化流程。(3) 雲端 LLM 供應商在 2027 年調整定價（取消低價套餐或增加最低消費），轉售成本增加。

#### Second-Order Effects（二階效應）

若成本結構如估算：(1) Launch 階段的 USD 48K-70K 月燒率意味著 14 個月 MVP 需要 USD 670K-980K 的 runway——以台灣 seed round 的平均規模（USD 500K-1M），資金剛好勉強夠用，但無容錯空間。(2) 人力成本佔比從 72% 降至 65% 的趨勢取決於自動化投資的成效——若 CI/CD 和合規自動化延遲，Scale 階段的人力佔比可能維持在 70%。(3) 雲端 LLM 轉售成本是唯一的純變動成本，其成長率直接與客戶活躍度掛鉤——高使用率客戶可能使此成本超出預期。

---

# Case B: HomeEdge — 個人電視 AI 助理 SDK

---

## 1. PESTLE 分析矩陣（Case B）

### 1.1 Political

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 台灣 | 數位發展部推動 5G + AIoT 產業政策 | **中性偏正面**：政策支持 AIoT 但資源主要流向半導體和基礎設施 | M |
| 全球 | 美國 DOJ vs. Google 反壟斷訴訟 | **正面（潛在）**：若判決要求 Google 解綁 Android TV + Gemini，Tier-2/3 OEM 對第三方 SDK 的需求將大增 | M |
| 全球 | 各國對 Big Tech 的反壟斷監管趨嚴 | **中性偏正面**：長期有利於第三方替代方案，但短期影響不確定 | L |

#### Inversion Check（逆向驗證）

政治評估在以下情況被推翻：(1) 美國 DOJ 訴訟敗訴或和解，Google TV 持續以捆綁策略主導市場。(2) 台灣政府的 AIoT 政策聚焦工業 IoT 而非消費電子，HomeEdge 無法從政策紅利中受惠。(3) 各國政府對 AI 消費產品實施新監管（如要求 AI 助理明確標示 AI 身分），增加 SDK 的合規負擔。

#### Second-Order Effects（二階效應）

若政治環境如評估：(1) 反壟斷訴訟的不確定性使 OEM 在 Google TV 和第三方方案之間保持觀望態度，延長銷售週期。(2) 若反壟斷判決有利於第三方方案，市場機會窗口將突然開啟——但 HomeEdge 必須在判決前已建立可部署的產品。

### 1.2 Economic

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 台灣 | 消費電子 OEM 利潤率 3-8%，對 SDK 授權費敏感 | **負面**：OEM 的價格敏感度極高，SDK 定價空間受限 | H |
| 全球 | STB 市場 CAGR 僅 3.25%，成長緩慢 | **負面**：STB 客群的市場成長動力不足 | M |
| 台灣 | 台灣智慧電視市場 USD 2.23B (2024)，CAGR 12.07% | **中性偏正面**：市場在成長但僅占全球 0.88% | M |

[Deep Market Insights — Taiwan Smart TV](https://deepmarketinsights.com/vista/insights/smart-tv-market/taiwan)

#### Inversion Check（逆向驗證）

經濟評估在以下情況被推翻：(1) 消費電子 OEM 發現 AI 功能可顯著提升零售 ASP（USD 30-50/台），使 SDK 的 ROI 明確，價格敏感度降低。(2) STB 市場因 IPTV/OTT 需求復甦而加速成長（CAGR 從 3.25% 升至 8%+）。

#### Second-Order Effects（二階效應）

若經濟環境如評估般具挑戰性：(1) HomeEdge 可能被迫採用 freemium 模式（免費 SDK + 雲端 API 用量計費），犧牲前端授權收入。(2) OEM 的薄利潤將壓縮 HomeEdge 的定價空間，毛利率可能低於 50%。

### 1.3 Social

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 台灣 | 高齡化家庭對「家庭管家」的潛在需求（NHI 查詢、外送、交通） | **中性偏正面**：需求存在但消費者可能偏好手機 app | M |
| 全球 | 65% 用戶每天使用語音助理（跨裝置統計） | **中性**：電視端 AI 使用率可能遠低於此數據 | M |
| 台灣 | 台語/客語使用者對在地化 AI 的情感認同 | **正面**：文化差異化，但僅限台灣市場 | L |

#### Inversion Check（逆向驗證）

社會評估在以下情況被推翻：(1) 消費者研究顯示電視上的 AI 使用率 <5% DAU，OEM 質疑 AI 功能投資的 ROI。Amazon 在 2025 年因 Alexa 使用率低於預期大幅裁減語音助理團隊——此先例不容忽視。(2) 「家庭管家」需要消費者行為改變（從手機轉移至電視），行為改變速度通常慢於技術供給。

#### Second-Order Effects（二階效應）

若社會環境如評估：(1) 電視 AI 的低使用率預期意味著 HomeEdge 的核心價值可能不在 AI 互動頻率，而在「OEM 行銷素材中的 AI 功能標籤」——B2B 價值 > B2C 價值。(2) 台語 AI 的文化認同感可能產生社群效應，但市場規模受限於台灣。

### 1.4 Technological

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 全球 | Google TV Gemini 持續擴展功能 | **高度負面**：每季度壓縮 HomeEdge 的差異化窗口 | H |
| 全球 | Matter 智慧家庭標準仍碎片化 | **負面**：Smart Home Bridge 的 QA 工作量可能是預估的 3-5 倍 | M |
| 全球 | TV/STB SoC 品牌多（MediaTek、Amlogic、Realtek） | **負面**：HAL 層維護負擔重，每 12-18 個月需支援新世代 SoC | M |

#### Inversion Check（逆向驗證）

技術評估在以下情況被推翻：(1) Google TV Gemini 的亞太在地化延遲——若 Google 的優先投資在歐美市場，台灣在地化可能在 2028 年前仍不足夠。(2) Matter 標準在 2027 年達到真正的互通性成熟，降低 Smart Home Bridge 的開發難度。

#### Second-Order Effects（二階效應）

若技術環境如評估般具挑戰性：(1) Google TV 的快速擴展意味著 HomeEdge 的時間窗口僅 18-24 個月——產品必須在此窗口內取得足夠的 OEM 整合基礎。(2) 多 SoC 支援的 HAL 維護是持續成本——每年至少需要 1 名全職工程師專門負責平台適配。

### 1.5 Legal/Regulatory（法律/法規因素）

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 台灣 | 台灣 PDPA 2025 修正案：資料外洩通報 + PDPC 成立 | **中等影響**：家庭行為數據（觀看偏好、生活作息）受個資法保護 | M |
| 美國 | CCPA/CPRA：小型企業合規成本 USD 5K-15K | **低影響**：Phase 1 在台灣，美國擴展時需處理 | L |
| 全球 | 消費者 AI 透明度法規趨勢 | **低影響**：可能需要明確標示 AI 互動，但技術實現簡單 | L |

**合規成本估算（Case B）**:

| 合規項目 | 首年成本 | 年度持續成本 | 時程影響 |
|----------|---------|-------------|---------|
| 台灣 PDPA 合規（隱私政策、資安措施） | USD 5K-10K | USD 3K-5K | +2 週 |
| CCPA/CPRA 合規（Phase 2 美國擴展） | USD 5K-15K [PoliWriter, retrieved 2026-04-05] | USD 3K-8K | +1 個月 |
| 開源授權合規審查 | USD 3K-5K | USD 1K-2K | 無 |
| 商標註冊（台灣） | USD 1K-3K | N/A | 無 |
| **合計** | **USD 14K-33K** | **USD 7K-15K** | **+2-4 週** |

[ICLG — Data Protection Taiwan](https://iclg.com/practice-areas/data-protection-laws-and-regulations/taiwan), [K&L Gates — Taiwan PDPA](https://www.klgates.com/New-Developments-in-the-Taiwan-Personal-Data-Protection-Act-1-13-2026), [PoliWriter — CCPA Cost](https://poliwriter.com/cost/ccpa-compliance-cost)

#### Inversion Check（逆向驗證）

法規評估在以下情況被推翻：(1) 台灣 PDPC 成立後對消費性 AI 產品採取嚴格態度，要求 AI 助理收集的家庭行為數據（觀看紀錄、語音指令歷史）取得獨立資安認證。(2) 歐盟 AI Act 的消費者 AI 透明度要求被台灣和美國效仿，SDK 需要增加 AI 行為解釋功能。(3) NHI 健保資料的使用被 PDPC 裁定需要額外授權，「家庭秘書」的 NHI 查詢功能無法實現。

#### Second-Order Effects（二階效應）

若法規環境如評估般寬鬆：(1) 低法規門檻意味著競爭者可以快速進入——沒有 HIPAA 等合規護城河保護 HomeEdge。(2) 消費者隱私意識提升可能從外部驅動更嚴格的自律標準——HomeEdge 主動建立透明的數據使用政策可成為差異化（「我們的 AI 不會把你的數據送到海外」）。

### 1.6 Environmental

| 市場 | 因素 | 影響 | 嚴重度 |
|------|------|------|--------|
| 全球 | 邊緣推論低能耗，可作為 ESG 敘事 | **低正面** | L |
| 全球 | 消費電子產品的碳足跡監管趨勢 | **低影響**：SDK 是軟體，不直接涉及硬體碳足跡 | L |

#### Inversion Check（逆向驗證）

環境因素對 Case B 的影響極低，反轉情境類似 Case A。

#### Second-Order Effects（二階效應）

若環境因素保持低影響：(1) 無顯著的環境合規成本。(2) 邊緣 AI 的低能耗可作為次要行銷素材。

---

## 2. 法規合規路線圖（Case B）

```
M1-M2:   台灣 PDPA 隱私政策制定 + 開源授權審查
M2-M3:   資安措施建立（數據加密、存取控制）
M3:      商標註冊提交
M10-M12: 美國 CCPA/CPRA 合規準備（Phase 2 擴展前）
```

合規路徑相較 Case A 大幅簡化。無醫療法規負擔。

---

## 3. 團隊結構規劃（Case B）

### 3.1 Phase 1: MVP 團隊（M1-M12，3-4 人核心）

| 角色 | 人數 | 月薪（USD） | 招募時點 | 理由 |
|------|------|------------|---------|------|
| 創辦人/CTO | 1 | $8K-10K | M0 | 核心技術決策者 |
| 嵌入式 AI 工程師（llama.cpp + HAL + 多 SoC） | 1 | $6K-8K | M1 | 需同時支援 MediaTek 和 Amlogic |
| 全端工程師（Smart Home + 在地服務 + Studio） | 1 | $5K-7K | M1 | Matter Bridge + 在地服務 API + Studio |
| 語音 AI 工程師（共用 Case A 或獨立招募） | 0.5-1 | $5K-7K | M2 | 若共用 Case A 則為 0.5 FTE |

**MVP 階段月燒率**: USD 24K-32K（薪資）+ USD 6K-10K（基礎設施 + 辦公）= **USD 30K-42K/月**

### 3.2 Phase 2-3 擴展（略述）

- **Growth (10x)**：+BD 經理 + 客戶成功 + QA = 6-8 人，月燒率 USD 55K-85K
- **Scale (100x)**：+美國團隊 + 產品經理 + 額外工程 = 12-15 人，月燒率 USD 120K-180K

#### Inversion Check（逆向驗證）

Case B 團隊規劃的風險較低（人數少、無合規人才需求），但在以下情況需修正：(1) 多 SoC 支援（MediaTek + Amlogic）的 HAL 開發實際需要 2 名嵌入式工程師而非 1 名。(2) 在地服務 API 的商務談判需要專人負責（非工程師可勝任的工作），需提前引入 BD 角色。

#### Second-Order Effects（二階效應）

若團隊如計畫組建：(1) 3-4 人的 MVP 團隊比 Case A 更精實，資金需求更低（12 個月 USD 360K-504K）。(2) 但團隊更小也意味著功能開發速度更慢——消費電子 12-18 個月的產品週期要求 SDK 持續快速更新。(3) 若 Case A 和 Case B 共用核心團隊，實際需要的額外人力僅 1-2 人，總團隊 6-7 人可同時支撐兩案 MVP。

---

## 4. 擴展策略（Case B — 簡述）

### 4.1 Launch (1x)：2-3 家台灣 OEM POC

- 團隊 3-4 人，手動整合，white-glove 支援
- 月燒率 USD 30K-42K
- 關鍵瓶頸：OEM 的產品週期（需配合 OEM 的新產品發佈時程）

### 4.2 Growth (10x)：10 家 OEM 付費

- 多 SoC 自動化測試平台
- 在地服務 API 維護成為持續成本
- 月燒率 USD 55K-85K

### 4.3 Scale (100x)：50+ 家 OEM（多市場）

- 每進入新市場需重建在地化服務串接（非線性擴展成本）
- 可能需轉型為 freemium + API 計費模式
- 月燒率 USD 120K-180K

#### Inversion Check（逆向驗證）

Case B 的擴展策略在以下情況被推翻：(1) Google TV 在 2027 年前推出品牌客製化方案，直接消除 HomeEdge 的核心差異化，阻斷 Growth 和 Scale 階段。(2) 消費電子 OEM 的快速產品迭代使 SDK 的版本維護成本超過新功能開發成本。(3) 跨市場在地化的非線性成本使 Scale 階段的單位經濟不成立。

#### Second-Order Effects（二階效應）

若擴展按計畫進行：(1) 多市場在地化的經驗積累可能使 HomeEdge 成為「在地化 AI SDK」的品類定義者。(2) 但每個新市場的在地化投資需要 4-6 個月和 USD 50K-100K，擴展速度受資金和人力限制。(3) 成功的 OEM 整合案例可能吸引 MediaTek 的合作邀請，將 HomeEdge SDK 作為 Genio 平台的推薦方案。

---

## 5. 營運成本拆分（Case B — Financial Analyst 輸入）

| 成本類別 | 固定/變動 | Launch (1x) 月均 | Growth (10x) 月均 | Scale (100x) 月均 |
|----------|---------|------------------|-------------------|-------------------|
| 團隊薪資 | 半固定 | USD 24K-32K | USD 55K-75K | USD 120K-170K |
| 辦公室/共用空間 | 固定 | USD 1K-2K | USD 3K-4K | USD 8K-12K |
| 法規合規 | 固定 | USD 1K-2K | USD 1K-2K | USD 3K-5K |
| 開發工具/SaaS | 固定 | USD 1K-2K | USD 2K-4K | USD 5K-8K |
| 雲端基礎設施 | 半變動 | USD 1K-2K | USD 2K-4K | USD 6K-12K |
| 雲端 LLM API 轉售成本 | 變動 | USD 0.3K-0.5K | USD 2K-5K | USD 10K-25K |
| 硬體測試設備 | 固定 | USD 1K-2K | USD 2K-3K | USD 3K-5K |
| 行銷/展會 | 半固定 | USD 1K-2K | USD 4K-8K | USD 10K-18K |
| 在地服務 API 維護 | 變動 | USD 0.5K-1K | USD 2K-4K | USD 8K-15K |
| **月均總成本** | | **USD 31K-47K** | **USD 73K-109K** | **USD 173K-270K** |

#### Inversion Check（逆向驗證）

Case B 成本估算在以下情況需上修：(1) 在地服務 API 的維護成本被低估——每個合作夥伴的 API 變更都需要 SDK 更新，隨串接服務數量增加，API 維護可能消耗 30-50% 工程資源。(2) Matter 互通性問題導致 Smart Home 測試成本翻倍。(3) OEM 要求更多客製化（品牌 UI、喚醒詞、特殊功能），專業服務成本高於預期。

#### Second-Order Effects（二階效應）

若成本結構如估算：(1) Case B 的 Launch 階段 burn rate（USD 31K-47K/月）比 Case A 低 35-40%，12 個月 MVP 需要 USD 372K-564K，以個人儲蓄或天使投資即可啟動。(2) 在地服務 API 維護是 Case B 獨有的長尾成本——Case A 沒有此項，因為醫療場域的系統整合是一次性的 HIS 連接。(3) Case B 的變動成本佔比高於 Case A（LLM API + 在地服務 API），使月燒率隨客戶活躍度波動更大。

---

# 共通章節

---

## 6. 營運風險評估

### Top 3 營運風險（Case A）

| # | 風險 | 機率 | 影響 | 緩解策略 |
|---|------|------|------|---------|
| 1 | **台灣 AI 人才招募困難**：半導體產業人才缺口 34,000 人 [Focus Taiwan, retrieved 2026-04-05]，AI 人才被大廠虹吸。新創公司薪資競爭力不足 | 高 | 高 | 提供股票選擇權 + 技術挑戰吸引力 + 彈性工作模式。備案：遠端招募海外台灣人才。薪資預算預留 20% 溢價空間 |
| 2 | **LLM API 供應商依賴風險**：OpenAI/Anthropic/DeepSeek 的定價變更或服務中斷 | 中 | 高 | 三供應商策略（DeepSeek + OpenAI + Anthropic），自動路由切換。邊緣處理核心功能不依賴雲端。定期監控 API SLA |
| 3 | **Key Person Risk**：創辦人為唯一具備全棧 AI + 醫療 IT 知識的人 | 高 | 極高 | M3 前完成核心架構文件。M6 前建立第二技術負責人（資深嵌入式工程師）。所有技術決策寫入 Architecture Decision Records (ADR) |

### Top 3 營運風險（Case B）

| # | 風險 | 機率 | 影響 | 緩解策略 |
|---|------|------|------|---------|
| 1 | **Google TV 壓縮差異化窗口**：Gemini for TV 持續擴展台灣在地化 | 高 | 極高 | 聚焦 Google 不投資的深度在地化（台語、NHI、宮廟）。與 MediaTek 建立合作護城河。**此為外部市場風險，技術緩解有限** |
| 2 | **在地服務 API 合作夥伴不合作**：NHI 無公開 API，Uber Eats/高鐵 API 需商務協議 | 高 | 中 | MVP 先串接低門檻公開服務（天氣、農曆、公共交通）。高門檻服務延後至有客戶案例後談判 |
| 3 | **OEM 付費意願不足**：Tier-2/3 OEM 可能認為 Google TV 免費方案已夠用 | 高 | 極高 | 條件驗證：完成 5 家 OEM 訪談確認付費意願後才正式啟動 MVP。備案：轉向 freemium 模式 |

#### Inversion Check（逆向驗證）

營運風險矩陣在以下情況低估風險：(1) Case A 的 Key Person Risk 比評估更嚴重——若創辦人在 M6-M12 之間因任何原因無法工作，整個專案可能需要 3-6 個月才能恢復。(2) Case B 的 Google TV 風險可能在 6 個月內（而非 18 個月內）兌現——Google 的產品更新速度可能超出預期。(3) 兩案的共同風險：全球經濟衰退導致 OEM 和醫療院所同時凍結 IT 預算。

#### Second-Order Effects（二階效應）

若前三大風險大部分被成功緩解：(1) 人才招募的成功將建立台灣「醫療邊緣 AI」的人才社群，吸引更多人才關注此領域。(2) 多供應商 LLM 策略的維護成本（需持續測試多個 API 的相容性和品質）約佔工程時間的 5-10%。(3) Key Person Risk 的緩解（文件化 + 第二負責人）將提升公司的融資吸引力——投資人對「創辦人不可或缺」的單人風險極度敏感。

---

## 7. 合作夥伴策略

### 7.1 Case A: MedEdge 合作夥伴

| 合作夥伴類型 | 目標對象 | 合作模式 | 優先級 |
|-------------|---------|---------|--------|
| 晶片商 | MediaTek（Genio 平台） | SDK 預裝在 Genio 參考設計中 | P0 |
| LLM 供應商 | DeepSeek、OpenAI、Anthropic | 多供應商 API 整合 + 可能的新創優惠 | P0 |
| HIS 供應商 | 台灣主流 HIS 供應商 | 成為 HIS 推薦的 AI 合作夥伴 | P0 |
| 醫療 IT 系統整合商 | 台灣醫療 IT SI 公司 | 通路合作（SI 推薦 MedEdge 給醫療院所客戶） | P1 |
| HIPAA 合規服務商 | Compliancy Group 等 | 合規審計 + BAA 範本 | P1 |
| 醫療器材展會 | Medical Taiwan、MEDICA | 展會參展 + 產業人脈 | P1 |

### 7.2 Case B: HomeEdge 合作夥伴

| 合作夥伴類型 | 目標對象 | 合作模式 | 優先級 |
|-------------|---------|---------|--------|
| 晶片商 | MediaTek（Genio/Pentonic）+ Amlogic | SDK 預裝在 TV/STB 參考設計中 | P0 |
| TV/STB OEM | 台灣 Tier-2/3 OEM（首批 5 家訪談對象） | POC → 付費授權 | P0 |
| 在地服務商 | Uber Eats、foodpanda、台灣高鐵 | API 串接 + 交易佣金分成 | P1 |
| 展會 | Computex、IPTV World Forum | 展會參展 | P1 |
| Matter 生態 | CSA（Connectivity Standards Alliance） | Matter 認證 + 互通性測試 | P2 |

#### Inversion Check（逆向驗證）

合作夥伴策略在以下情況失敗：(1) MediaTek 的 Genio 生態夥伴審核對新創公司門檻過高（要求最低營收或客戶數）。(2) 台灣 HIS 供應商將 AI 功能視為自建機會而非合作機會，拒絕推薦第三方 SDK。(3) 在地服務商（Uber Eats、高鐵）的 API 合作需要大量談判時間（6+ 個月），延遲產品功能完整度。

#### Second-Order Effects（二階效應）

若合作夥伴策略成功：(1) MediaTek 的 Genio 參考設計合作將大幅降低 OEM 的整合門檻——OEM 購買 Genio 開發板即可立即體驗 MedEdge/HomeEdge。(2) HIS 供應商的推薦通路將改變銷售動態——從 MedEdge 追求客戶轉為客戶透過 HIS 供應商主動找到 MedEdge。(3) 在地服務 API 的佣金分成一旦建立，將成為不依賴 SDK 授權費的經常性收入來源。

---

## 8. 永續性評估

### 8.1 Case A: MedEdge 五年營運可行性

| 指標 | Year 1 | Year 3 | Year 5 |
|------|--------|--------|--------|
| 團隊人數 | 5-7 | 10-15 | 20-30 |
| 月營收 | USD 10K-20K | USD 100K-200K | USD 300K-500K |
| 月成本 | USD 50K-65K | USD 110K-160K | USD 200K-350K |
| Revenue per Employee | USD 1.7K-3.3K | USD 8K-16K | USD 12K-20K |
| 自動化比率 | 10% | 40% | 70% |
| Key Person Risk | 極高 | 中 | 低 |

**判定：Case A 在 100x 規模下具備營運可行性。** 理由：(1) 經常性收入（年維護費 + API 用量費）佔比隨客戶累積而提升，Year 3 後經常性收入應超過 50%。(2) Revenue per Employee 從 USD 1.7K 提升至 USD 12K-20K，顯示規模效益。(3) 合規護城河隨時間增強（累積的合規紀錄 + HIS 整合）。(4) 主要風險是醫療 IT 的長銷售週期——Year 1-2 的現金流壓力需要外部融資支撐。

### 8.2 Case B: HomeEdge 五年營運可行性

| 指標 | Year 1 | Year 3 | Year 5 |
|------|--------|--------|--------|
| 團隊人數 | 4-5 | 8-12 | 15-20 |
| 月營收 | USD 5K-12K | USD 35K-70K | USD 100K-200K |
| 月成本 | USD 32K-45K | USD 75K-110K | USD 140K-220K |
| Revenue per Employee | USD 1.1K-2.8K | USD 3.5K-7K | USD 6K-12K |
| 自動化比率 | 10% | 35% | 60% |
| Key Person Risk | 高 | 中 | 低 |

**判定：Case B 在 100x 規模下的營運可行性存疑。** 理由：(1) Revenue per Employee 的成長曲線平緩（Year 5 僅 USD 6K-12K），低於 Case A 的水準。(2) 在地服務 API 維護是持續的長尾成本，且隨市場擴展而線性增長。(3) 護城河淺——消費電子的快速迭代意味著差異化優勢需持續投資維護。(4) 免費替代品（Google TV）的持續威脅使營收成長的確定性低。(5) 可能需要轉型為 freemium + 服務佣金模式才能存活。

#### Inversion Check（逆向驗證）

永續性評估在以下情況被推翻：(1) Case A 的醫療客戶流失率高於預期（>15%/年）——若醫療院所在合約到期後選擇更成熟的競爭方案（如 Hyro 推出邊緣版本），經常性收入模型不成立。(2) Case B 的在地服務佣金模式成功啟動數據飛輪——家庭行為數據使 AI 推薦品質持續提升，用戶黏著度超過預期，佣金收入快速超過 SDK 授權收入。(3) Case A 和 Case B 的共用核心團隊策略使兩案的綜合 Revenue per Employee 高於任一案單獨運營。

#### Second-Order Effects（二階效應）

若永續性評估正確：(1) Case A 的長期可行性支持 Series A 融資敘事——「醫療 AI SDK 的經常性收入 + 合規護城河」是 VC 偏好的商業模式。(2) Case B 的存疑判定並非否定——若作為 Case A 的附加產品線（共用核心），其邊際成本極低，即使營收較小也是正向貢獻。(3) 五年的營運規劃必須包含「如果被收購」的情境——醫療 AI SDK 公司在 Year 3-5 被大型醫療 IT 公司收購是合理的退出路徑。

---

## 9. 跨案比較與建議

### 9.1 營運可行性對比

| 維度 | Case A (MedEdge) | Case B (HomeEdge) | 判定 |
|------|-------------------|-------------------|------|
| PESTLE 整體有利度 | 高（法規推動 + 政策支持） | 中低（免費替代品壓制） | **MedEdge** |
| 法規合規成本 | USD 80K-165K（首年） | USD 14K-33K（首年） | HomeEdge 成本低 |
| 法規合規護城河 | 強（HIPAA + TFDA = 18 個月複製時間） | 弱（無法規門檻） | **MedEdge** |
| MVP 團隊規模 | 4-5 人 + 2 名顧問 | 3-4 人 | HomeEdge 更精實 |
| MVP 月燒率 | USD 48K-70K | USD 31K-47K | HomeEdge 成本低 35-40% |
| MVP 至營收時間 | 14-18 個月（含合規） | 10-14 個月 | HomeEdge 更快 |
| 人才招募難度 | 極高（需醫療 IT + AI 交叉人才） | 高（需嵌入式 + AI 但不需醫療背景） | HomeEdge 稍容易 |
| 100x 規模可行性 | **可行**（合規護城河 + 經常性收入） | **存疑**（免費替代品 + 淺護城河） | **MedEdge** |
| Revenue per Employee (Y5) | USD 12K-20K | USD 6K-12K | **MedEdge** |
| Key Person Risk | 極高（創辦人不可替代性高） | 高（但影響範圍較小） | 相當 |
| 外部風險 | 中（法規變動、HIS 供應商自建） | 極高（Google TV 擴展） | **MedEdge 風險更可控** |

### 9.2 建議

**明確立場：優先營運 Case A (MedEdge)，Case B (HomeEdge) 作為條件性附加案例。**

理由充分且不可迴避：

1. **營運護城河的結構差異決定一切**：MedEdge 的 HIPAA + TFDA 合規紀錄一旦建立，後進者需 18+ 個月複製。HomeEdge 的在地化 API 庫可在 6-12 個月內被任何有 2-3 名工程師的團隊複製。在營運層面，護城河深度決定了客戶留存率、定價能力和長期盈利性。

2. **成本結構的可持續性不同**：MedEdge 的合規成本高但佔比隨營收成長快速下降（首年 10% → Year 3 4%），且合規投資產生累積性資產。HomeEdge 的在地服務 API 維護是線性成長的持續成本——每新增一個市場或服務，維護成本等比增加。

3. **人才投資的槓桿效應不同**：MedEdge 的醫療 IT + AI 交叉人才稀缺但一旦組建，團隊能力在市場中幾乎不可替代。HomeEdge 的嵌入式 + AI 人才在消費電子產業中供給較充足，競爭者更容易組建等同團隊。

4. **建議的條件性附加路徑**：若同時開發兩案（共用核心），Team 6-7 人可同時推進。Case B 的邊際增加成本僅 1-2 人（USD 10K-15K/月），風險可控。但 Case B 的正式啟動條件為：(a) 5 家 OEM 訪談確認付費意願；(b) 至少 1 家 OEM 簽署 LOI；(c) Case A 核心 SDK 達到 M6 里程碑（邊緣推論 + ASR demo 完成）。

### 9.3 資源配置建議

```
M1-M6:   80% 資源投入 Case A 核心 SDK + 合規模組
          20% 資源用於 Case B 的 OEM 訪談和市場驗證

M4-M10:  60% Case A Phase 2-3（HIS 整合 + 驗證）
          40% Case B Phase 1（利用共用核心啟動 MVP）
          前提：Case B 的 OEM 訪談結果支持

M10-M14: 50/50 分配（兩案 SDK beta 交付 POC 客戶）
          前提：Case B 已有 1+ 家 OEM 簽署 LOI
```

#### Inversion Check（逆向驗證）

此跨案建議在以下情況被推翻：(1) 醫療 IT 的 12-18 個月銷售週期使 MedEdge 在 Year 1-2 完全無營收，現金流斷裂風險過高——此時應優先 Case B 的更快營收路徑。(2) 台灣 AI 人才市場比預期更緊張，6-7 人團隊無法在 M3 前組建完成——此時應縮小範圍至單一案例。(3) OEM 訪談結果顯示 Tier-2/3 TV OEM 的付費意願超出預期（>60% 願意付 USD 10K+/型號），使 Case B 的市場基本面被重新評估為「強」。

#### Second-Order Effects（二階效應）

若按此建議執行：(1) MedEdge 優先的品牌定位將公司定義為「醫療 AI SDK 公司」——這個標籤在融資和招募中有利（醫療 AI 是 VC 關注熱點），但在消費電子 OEM 銷售中可能產生認知障礙。(2) 共用核心策略需要極嚴格的模組化架構——任何 Case A 的醫療特定邏輯污染共用 API 都會增加 Case B 的開發負擔。(3) 若 Case A 成功而 Case B 市場驗證失敗，公司將自然演化為純醫療 AI SDK 公司——這不是壞結果，但會失去消費電子市場的 optionality。

---

*此營運計畫由 Operations Planner 於 2026-04-05 完成。完整證據鏈見 `.worklog/202604/edge-ai-assistant/phase-3-financial-operations/`（OP-R1 至 OP-R19、OP-F1 至 OP-F12、OP-D1 至 OP-D8）。*
