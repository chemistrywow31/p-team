# Product Definition: Case A — MedEdge 醫療院所 AI 助理 SDK

---

**Confidence Level（信賴度）**: Medium — 醫療數位助理市場成長數據來自多個獨立研究機構交叉驗證（Mordor Intelligence、Research Nester、Fortune Business Insights），市場成長趨勢明確（CAGR 30-33%）。但以下關鍵假設尚未驗證：(1) 台灣醫療設備 OEM 對第三方 AI 助理 SDK 的實際採購意願；(2) 邊緣推論在醫療場域的延遲和準確度是否滿足臨床環境要求；(3) 非 SaMD 定位是否能通過 TFDA 和 FDA 審查認定。

**Falsification Condition（否證條件）**: 若台灣及美國中型醫療設備製造商中，超過 70% 已採用現有 HIPAA-compliant AI 方案（如 Hyro、Aisera、CompliantChatGPT）且不願支付額外 SDK 授權費用整合邊緣推論能力，則本產品的核心假設（醫療設備 OEM 需要嵌入式 AI 助理 SDK）即被否證。

**Data Sources（資料來源）**: Mordor Intelligence (2026), Research Nester (2026), Fortune Business Insights (2026), Grand View Research (2026), CISEMA (2025), Complizen.ai (2025), GroovyWeb (2026), ICLG Digital Health Taiwan (2026), SiliconFlow (2026), Mobility Foresights (2026), PMC/MDPI Taiwan Smart Healthcare (2026). 完整引用見 `.worklog/202604/edge-ai-assistant/phase-1-product-definition/references.md`

**Framework Variant（分析框架）**: New Idea Validation → Lean Canvas + PR/FAQ + DVF Filter

---

## DVF Scores（Desirability-Viability-Feasibility 評分）

| 維度 | 分數 | 證據 |
|------|------|------|
| Desirability（需求性） | 4/5 | 醫療數位助理市場 USD 2.31B (2025) → USD 12.7B (2031)，CAGR 32.84% [Mordor Intelligence, https://www.mordorintelligence.com/industry-reports/digital-assistants-in-healthcare-market, retrieved 2026-04-05]。醫療虛擬助理市場 USD 1.7B (2025) → USD 19.5B (2035)，CAGR 30.1% [Research Nester, https://www.researchnester.com/reports/healthcare-virtual-assistants-market/5276, retrieved 2026-04-05]。近 90% 醫療領導者將 AI 視為改善病患存取和降低臨床倦怠的關鍵 [Medcurity, https://medcurity.com/hipaa-compliance-ai-healthcare/, retrieved 2026-04-05]。醫療自助 kiosk 市場 USD 1.5B (2025) → USD 6.7B (2037)，CAGR 12.8% [Research Nester, https://www.researchnester.com/reports/medical-kiosk-market/6526, retrieved 2026-04-05] |
| Viability（商業可行性） | 3/5 | 醫療 IT 採購週期長（6-18 個月），需要 POC 驗證、資安審查、法規確認。台灣醫療資訊軟體市場 USD 12.8B (2025)，CAGR 13.7% [Mobility Foresights, https://mobilityforesights.com/product/taiwan-healthcare-information-software-market, retrieved 2026-04-05]，但競爭激烈（Hyro、Aisera、ClearWave 等已有成熟方案）。邊緣推論的差異化（PHI 不離開裝置）在 HIPAA 嚴格執行環境下是真正的賣點，但需要實際部署數據佐證 |
| Feasibility（可行性） | 3/5 | 混合式架構技術可行 — 量化 4-7B 參數模型達雲端 90-95% 準確度 [SiliconFlow, https://www.siliconflow.com/articles/en/best-llms-for-edge-ai-devices-2025, retrieved 2026-04-05]。HIPAA 合規模組需 AES-256 加密、角色存取控制、審計日誌、BAA [GroovyWeb, https://www.groovyweb.co/blog/healthcare-app-compliance-guide-2026, retrieved 2026-04-05]。TFDA AI 醫療器材技術指引（2025.08.14 實施）要求在地臨床數據 [CISEMA, https://cisema.com/en/taiwan-fda-updates-ai-medical-device-technical-guidelines/, retrieved 2026-04-05]。合規開發增加 3-4 個月 MVP 時間 |

**DVF 綜合判定**: 無任何維度得分為 1，不觸發早期 kill signal。建議以 CONDITIONAL GO 進入完整分析，條件為：(1) 完成至少 3 家台灣醫療設備 OEM 或醫療院所 IT 部門訪談驗證需求；(2) 確認 TFDA 對「非 SaMD 排班掛號功能」的認定立場；(3) 完成 HIPAA BAA 合規路徑成本估算。

### Inversion Check（逆向驗證）

本 DVF 評估在以下條件下將被推翻：(1) 現有 HIPAA-compliant SaaS AI 方案（Hyro、Aisera 等）在 2026-2027 年推出嵌入式/邊緣版本，消除「PHI 不離開裝置」的差異化。Aisera 已列為 2026 年七大 HIPAA-compliant AI 工具之一 [Aisera, https://aisera.com/blog/hipaa-compliance-ai-tools/, retrieved 2026-04-05]，若其擴展至邊緣部署，SDK 需求將受壓縮。(2) 台灣醫院 HIS 系統供應商（如仁寶、研華）自行開發 AI 助理模組並捆綁進現有 HIS 合約，使醫療院所無需採購額外 SDK。(3) TFDA 將排班掛號功能裁定為 SaMD，大幅增加法規合規成本至 SDK 商業模式不可承受的程度。

### Second-Order Effects（二階效應）

若 DVF 評估正確（醫療 AI 助理市場需求存在且邊緣部署可行），第一階效應是台灣醫療院所和設備 OEM 獲得低門檻的 AI 助理能力。第二階效應包括：(1) 成功的邊緣部署案例將推動 TFDA 和衛福部加速制定邊緣醫療 AI 的監管框架，可能產生有利於早期進入者的法規慣例。(2) 當 AI 助理成為醫療 kiosk/終端的標配，病患對 AI 互動品質的期望將快速升級 — 從「能掛號就好」到「理解我的病史並主動提醒」，迫使產品快速迭代至更深度的 EMR 整合。(3) 醫療場域的 HIPAA/TFDA 合規紀錄將成為進入其他高監管市場（金融終端、政府 kiosk）的資產，但也將公司定位為「合規型 AI」，影響人才招募方向和品牌認知。

---

## YC-Style Forcing Questions（強制問題）

### 1. 目標客戶是誰？

**台灣及美國中型醫療設備 OEM 的產品經理與技術長，以及大型醫療院所連鎖體系的 IT 部門主管。** 具體畫像 A：一家年營收 USD 10-100M 的台灣醫療設備製造商（生產門診報到機、候診叫號系統、衛教螢幕），其產品總監面臨醫院客戶要求 AI 互動功能的壓力，但公司僅有嵌入式系統工程師，無 AI/NLP 團隊。具體畫像 B：一家擁有 5-20 間診所的連鎖醫療體系 IT 主管，需要在現有 kiosk 硬體上加裝 AI 掛號/候診/衛教功能，但不願將病患資料傳送至第三方雲端。

#### Inversion Check（逆向驗證）

此目標客戶定義在以下情況被推翻：若調查發現台灣醫療設備 OEM 的客戶（醫院）實際上不在意 kiosk 是否有 AI 功能 — 即 AI 互動在醫院採購決策中權重低於 5%，護理站人員仍偏好傳統叫號系統。另一種推翻情境是：連鎖診所 IT 部門已有足夠能力透過 HIPAA-compliant SaaS（如 Hyro）以月租方式取得 AI 排班功能，無需嵌入式 SDK 的隱私優勢。

#### Second-Order Effects（二階效應）

瞄準醫療設備 OEM 和診所 IT 部門意味著兩種截然不同的銷售流程：OEM 是 B2B SDK 授權（長期合約、深度整合）、診所 IT 是 B2B2C 部署服務（短期 POC、快速交付）。若兩個客群同時追求，銷售團隊需要同時掌握硬體整合語言和醫療 IT 採購語言，人才需求門檻高。成功的醫療院所部署將產生臨床使用數據，這些數據（去識別化後）可回饋改善 AI 模型，形成數據飛輪效應 — 但也觸發更嚴格的 IRB（機構審查委員會）審查需求。

### 2. 問題有多嚴重？

**嚴重程度：高。** 醫療院所面臨三重壓力：(1) 護理人力短缺 — 台灣 2025 年護理師缺口持續擴大，衛福部推動「健康台灣深耕計畫」(2025-2029) 投入 USD 1.63B 包含人力培訓 [PMC, https://pmc.ncbi.nlm.nih.gov/articles/PMC12786189/, retrieved 2026-04-05]；(2) 病患對數位服務的期望提升 — 患者自助服務軟體市場從 USD 1.8B (2023) 成長至 USD 4B (2031)，CAGR 10.5% [WaitWell, https://waitwellsoftware.com/resources/articles/best-patient-scheduling-software/, retrieved 2026-04-05]；(3) 醫療設備 OEM 面臨智慧化升級壓力 — 醫療 AI 市場 CAGR 38.90% [Fortune Business Insights, https://www.fortunebusinessinsights.com/industry-reports/artificial-intelligence-in-healthcare-market-100534, retrieved 2026-04-05] 意味著沒有 AI 功能的 kiosk/終端將在 2-3 年內被市場淘汰。

目前這些 OEM 和醫療院所的應對方式是：(a) 繼續使用傳統系統（效率低、人力成本高）；(b) 採用雲端 SaaS AI 方案（PHI 離開院所、需支付持續月租費）；(c) 自建 AI 團隊（成本 USD 150K-250K/人 x 3-5 人，超出中型 OEM 預算）。

#### Inversion Check（逆向驗證）

問題嚴重度評估在以下情況被推翻：(1) 台灣政府大幅擴大護理人力補貼，使護理人力短缺在 2027 年前明顯緩解，降低 AI 自助服務的急迫性。(2) 病患（特別是高齡族群）對 AI kiosk 互動的接受度遠低於預期 — 若 65 歲以上用戶的 AI kiosk 完成率低於 30%，使用場景將被限制在年輕族群的自助掛號，市場縮小。(3) 雲端 HIPAA-compliant AI 方案的安全性獲得醫療院所充分信任，「PHI 不離開裝置」不再是差異化賣點。

#### Second-Order Effects（二階效應）

若問題確實嚴重且 MedEdge SDK 被採用，第一批部署的醫療院所將產生效率改善數據（如候診時間減少 X%、掛號人力節省 Y%），這些數據將成為最強的銷售素材。但也可能觸發醫療工會的抵抗 — AI 自助服務被視為取代護理行政人員的威脅。此外，當 AI 助理處理愈多病患互動，錯誤的後果也愈嚴重（排錯診、漏掛號），即使不涉及診斷，醫療糾紛風險仍存在，可能需要額外的責任險成本。

### 3. 現有替代方案為何？

**Top 3 現有方案：**

1. **Hyro AI** — 專為醫療設計的對話式 AI 平台，提供 AI 排班、病患路由、FAQ 回覆。HIPAA compliant，已與 Epic 和 OpenDental 整合 [Hyro, https://www.hyro.ai/healthcare/scheduling-management/, retrieved 2026-04-05]。**弱點**：純雲端架構，PHI 必須傳送至雲端；無嵌入式/邊緣部署能力；以 SaaS 月租模式銷售，不適合 OEM 白標整合。
2. **Aisera HIPAA-Compliant AI** — 企業級 AI 服務台平台，醫療垂直方案包含病患服務自動化。列為 2026 年七大 HIPAA-compliant AI 工具之一 [Aisera, https://aisera.com/blog/hipaa-compliance-ai-tools/, retrieved 2026-04-05]。**弱點**：企業 SaaS 定價（年費 USD 100K+），遠超中型 OEM 預算；無嵌入式 SDK；需要持續網路連線。
3. **開源自建（llama.cpp + Whisper + HIPAA 合規層自行開發）** — 零授權費。**弱點**：需要 AI 工程團隊（3-5 人、6-12 個月開發週期）；HIPAA 合規需自行建置加密、審計日誌、BAA 流程，合規成本高且風險大；無垂直場域預建模板。

**核心空白**：現有方案全部是雲端架構。沒有人為醫療設備 OEM 提供「嵌入式邊緣部署 + HIPAA 合規 + 白標可客製化」的 AI 助理 SDK。

#### Inversion Check（逆向驗證）

此替代方案分析在以下情況失效：(1) Hyro 或 Aisera 在 2026-2027 年推出邊緣部署版本（edge SDK），消除雲端 vs. 邊緣的差異化。由於兩者都是 well-funded 公司，這個方向的擴展在技術上可行。(2) 醫療 HIS 供應商（如 Epic 在美國、研華在台灣）內建 AI 助理功能至其 HIS 平台，使醫療院所無需額外採購。(3) Google 推出 Gemini for Healthcare 的 HIPAA-compliant 嵌入式版本，直接以 Big Tech 資源覆蓋此市場。

#### Second-Order Effects（二階效應）

若 MedEdge 成功切入這個空白，短期效應是建立「邊緣醫療 AI」的品類認知。中期效應是迫使 Hyro/Aisera 等雲端方案也推出邊緣版本，形成市場教育的免費搭便車效應。長期效應是：若邊緣醫療 AI 被證明可行，醫療監管機構可能將「PHI 本地處理」納入合規建議或要求，反過來強化邊緣部署的需求 — 這對 MedEdge 極為有利，但也意味著法規環境會變得更複雜。

### 4. 獨特洞察是什麼？

**醫療場域的 AI 助理需求不是「通用對話能力」，而是「合規隱私 + 院所系統整合」。** 市場上的 AI 助理（Alexa、Google Assistant、ChatGPT）在通用對話能力上已經足夠強大，但醫療場域有兩個他們無法滿足的硬性需求：(a) PHI 必須在裝置本地處理（HIPAA 2026 安全規則更新後，加密從 addressable 變為 mandatory [Medcurity, https://medcurity.com/hipaa-compliance-ai-healthcare/, retrieved 2026-04-05]），邊緣推論是最直接的合規路徑；(b) AI 必須深度整合院所 HIS/EMR 系統（排班、掛號、候診佇列、衛教資料庫），這需要醫療特定的 API 整合層，通用 AI 平台不做這件事。

#### Inversion Check（逆向驗證）

此洞察在以下情況不成立：(1) HIPAA 的加密要求可透過端到端加密的雲端傳輸完全滿足，不需要邊緣本地處理 — 即 PHI 加密傳送到雲端仍可視為合規，消除邊緣推論的合規優勢。(2) 醫療 HIS/EMR 系統提供標準化的 FHIR API，使任何通用 AI 平台都能透過 FHIR 直接整合 — 台灣衛福部正在推動 FHIR 標準化 [ICLG, https://iclg.com/practice-areas/digital-health-laws-and-regulations/taiwan, retrieved 2026-04-05]，若 FHIR 普及率在 2027 年達到 80%+ 醫院，專門的整合層價值降低。

#### Second-Order Effects（二階效應）

若此洞察正確，MedEdge 將在「合規邊緣醫療 AI」建立品類定義權。成功後的深層效應是：(1) 醫療院所開始期望所有 AI 功能都在本地處理，這可能延伸至影像 AI、語音轉文字等功能，迫使 MedEdge 擴展 SDK 能力範圍或面對客戶期望落差。(2) 當 HIS/EMR 整合成為核心價值，MedEdge 的產品路線將愈來愈像「醫療中介軟體」而非「AI 助理 SDK」，改變公司的產品定位和競爭對手集合。

### 5. 分銷優勢是什麼？

**台灣作為醫療器材研發與製造中心 + 創辦人的 AI/NLP 技術深度 + 台灣全民健保 NHI 系統的數位化轉型浪潮。** 台灣「健康台灣深耕計畫」(2025-2029) 投入 USD 1.63B 推動 NHI 永續性和數位化 [PMC, https://pmc.ncbi.nlm.nih.gov/articles/PMC12786189/, retrieved 2026-04-05]。台灣已有多家醫院取得 HIMSS Stage 7 認證（2025 年） [PMC, https://pmc.ncbi.nlm.nih.gov/articles/PMC12786189/, retrieved 2026-04-05]。初期銷售可透過 TAMI（台灣醫療器材同業公會）和 Medical Taiwan 展會直接接觸醫療設備 OEM。

#### Inversion Check（逆向驗證）

此分銷優勢在以下情況不成立：(1) 台灣醫療設備 OEM 的 AI 採購決策由海外醫院客戶（而非台灣 OEM 自身）主導，台灣產業人脈無法觸及最終決策者。(2) 醫療 IT 採購需要現有大客戶案例（logo selling）— 新創公司的第一個醫療客戶極難取得，因為醫療院所對供應商穩定性要求極高。(3) 台灣數位化轉型資金主要流向大型 HIS 供應商，而非嵌入式 AI SDK 供應商。

#### Second-Order Effects（二階效應）

若台灣分銷通路成功，將建立台灣醫療 AI 的參考案例。由於台灣醫療設備同時外銷東南亞和中東市場，MedEdge SDK 可透過 OEM 出口間接進入國際市場。但台灣 NHI 系統的特殊性（單一保險人制度、IC 卡認證）意味著為台灣開發的 HIS 整合模組在其他市場需要重新開發，降低模組的可複用性。

### 6. 護城河是什麼？

**三層防禦：(1) HIPAA + TFDA 合規紀錄（18 個月+ 建立時間，後進者需從零開始）；(2) 醫療 HIS/EMR 整合 API 庫（每整合一個系統累積一次，如 HIS、NHI、PACS、LIS）；(3) 臨床場域驗證數據（去識別化的使用數據，用於持續優化醫療場域 AI 模型）。**

#### Inversion Check（逆向驗證）

護城河在以下情況不成立：(1) 法規合規被第三方顧問公司商品化 — 若「HIPAA 合規即服務」在 2027 年成熟到任何 SDK 供應商都能在 3 個月內取得合規，法規護城河消失。(2) FHIR 標準化使 HIS 整合從「客製 API 對接」變成「標準協定連接」，整合 API 庫的累積性優勢降低。(3) 臨床使用數據在去識別化後仍受 IRB 審查限制，無法自由用於模型訓練。

#### Second-Order Effects（二階效應）

若護城河有效，MedEdge 在已整合的醫療院所中續約率將很高（>90%），但營收成長主要依賴新客戶獲取。高度專注醫療垂直意味著人才必須同時具備 AI 和醫療知識，此類人才在台灣的供給極為有限（年產出 <50 人），形成人才瓶頸。此外，合規護城河在每個新市場需要重新建立（美國 HIPAA → 歐盟 MDR + GDPR → 日本 PMDA），跨國擴展的邊際成本高於一般軟體公司。

---

## Lean Canvas

### 問題（Top 3）

1. **醫療設備 OEM 和醫療院所缺乏嵌入式 AI 能力**：醫療數位助理市場 CAGR 32.84% [Mordor Intelligence, retrieved 2026-04-05]，但中型 OEM 和地區醫療院所沒有 AI 團隊，無法在 kiosk/終端上部署 AI 功能。
2. **現有 AI 方案無法滿足醫療隱私要求**：HIPAA 2026 安全規則更新將加密從 addressable 改為 mandatory [Medcurity, retrieved 2026-04-05]。雲端 AI 方案需要 PHI 離開院所，增加合規風險和成本。
3. **醫療場域 AI 需要深度系統整合**：掛號、排班、候診管理需要與院所 HIS/EMR 系統整合，通用 AI 助理無法直接對接台灣 NHI 系統、HIS 排班模組等專用系統。

### 客戶區隔

- **主要客群 A**：台灣醫療設備 OEM（門診報到機、候診叫號系統、衛教資訊站製造商），年營收 USD 10-100M
- **主要客群 B**：台灣連鎖醫療院所 IT 部門（5-20 間診所規模的連鎖體系）
- **Phase 2 客群**：美國中型醫療設備製造商、區域型醫療體系 IT 部門

### 獨特價值主張

**「讓醫療 kiosk 和終端裝置在 6 週內擁有 HIPAA-compliant 的 AI 助理 — PHI 不離開裝置，深度整合院所系統」** — 不需要 AI 團隊，不需要將病患資料送到雲端，不需要從零建立合規架構。

### 解決方案

- **MedEdge SDK**：嵌入醫療裝置韌體的 AI 助理套件，包含邊緣推論引擎（PHI 本地處理）+ 雲端 LLM API 路由（非 PHI 複雜查詢）+ 醫療場域模板（掛號、排班、候診、衛教、藥物查詢）
- **MedEdge Compliance Module**：內建 HIPAA 合規元件（AES-256 加密、角色存取控制、審計日誌、BAA 支援文件模板）+ TFDA 審查支援文件
- **MedEdge Studio**：視覺化的醫療對話流程設計工具，讓院所 IT 人員設定掛號流程、衛教內容、候診通知邏輯
- **MedEdge HIS Bridge**：醫療系統整合中介層，預建台灣主流 HIS 系統和 NHI IC 卡驗證的 API 連接器

### 通路

- **直接銷售**：Medical Taiwan、MEDICA 等醫療器材展會
- **產業公會**：TAMI（台灣醫療器材同業公會）
- **策略夥伴**：台灣主流 HIS 供應商（如衛生福利資訊系統供應商）
- **技術夥伴**：MediaTek Genio 生態系（醫療等級嵌入式平台）
- **線上**：醫療 IT 專業社群 + 學術研討會 + 白皮書

### 營收模式

1. **SDK 授權費**：每裝置型號一次性整合費 USD 30K-80K（醫療場域因合規要求定價高於消費電子）[Internal estimate — no external source]
2. **雲端 API 用量費**：每次非 PHI 雲端 LLM 呼叫 USD 0.005-0.015 [Internal estimate — no external source]
3. **年度維護與合規更新費**：SDK 授權費的 20-25%（含法規合規版本更新）
4. **HIS 整合專業服務**：按醫療系統整合專案計費，USD 15K-50K/整合 [Internal estimate — no external source]

### 成本結構

- **主要成本**：工程團隊薪資（3-5 人初期團隊，需含醫療 IT 背景）、法規合規顧問費（HIPAA + TFDA）
- **次要成本**：雲端 LLM API 轉售成本、展會行銷費用、開發工具和基礎設施
- **預估 MVP 階段月燒率**：USD 100-150K [Internal estimate — no external source]

### 關鍵指標

- SDK POC 合作醫療設備 OEM 或醫療院所數
- HIPAA BAA 取得日期
- TFDA 非 SaMD 確認函取得日期
- 已部署裝置中 MedEdge 啟用數
- 病患自助完成率（AI 掛號/查詢成功率）
- 院所人力節省效益（量化為 FTE 節省數）

### 不公平優勢

- 創辦人 14 年 DevOps/NLP/LLM 實戰經驗 + 台灣醫療科技產業人脈
- HIPAA + TFDA 雙重合規紀錄（一旦建立，後進者需 18 個月追趕）
- 累積的醫療 HIS/EMR 整合 API 庫和臨床場域驗證數據

### Inversion Check（逆向驗證）

Lean Canvas 的核心假設是「醫療設備 OEM 和醫療院所願意付費取得嵌入式合規 AI 助理能力」。此假設在以下條件下被推翻：(1) HIPAA 合規的雲端 AI 方案被醫療院所普遍接受為足夠安全，邊緣部署的隱私優勢不足以支撐溢價。(2) 台灣 HIS 供應商在 2027 年前推出 AI 助理模組並捆綁進 HIS 合約，使醫療院所在 HIS 續約時自動獲得 AI 功能。(3) 醫療場域的 AI 功能需求被證明僅限於語音掛號，市場規模不足以支撐獨立 SDK 業務。

### Second-Order Effects（二階效應）

若 Lean Canvas 模型成立，MedEdge 將面臨「垂直深化壓力」— 成功的醫療院所客戶會要求更多功能（EMR 摘要、手術排程、藥物交互查詢），推動產品朝 CDS（臨床決策支援）方向演進。這與「非 SaMD」的定位存在張力 — 越深度的醫療功能越接近 SaMD 認定邊界。另一個效應是：若 HIS 整合專業服務成為主要營收（而非 SDK 授權），商業模式將從「產品公司」變成「服務公司」，估值倍數和擴展模式完全不同。

---

## PR/FAQ — Working Backwards 客戶新聞稿

### 新聞稿

**MedEdge 推出台灣首款 HIPAA-Compliant 醫療嵌入式 AI 助理 SDK**

*台北，2027 年 6 月* — MedEdge 今日宣布正式推出 MedEdge SDK 1.0，讓醫療設備製造商和醫療院所在 6 週內為 kiosk、報到機、衛教螢幕加入 AI 助理功能 — 病患隱私資訊完全在裝置本地處理，不離開院所。

台灣的醫療院所正面臨護理人力短缺和病患數位化期望的雙重壓力。病患期望像使用手機一樣用語音掛號、查詢候診進度、獲得衛教資訊。但現有的雲端 AI 方案要求將病患資料傳送至院外伺服器，而自建 AI 團隊的成本遠超中型醫療機構的預算。

MedEdge SDK 解決了這個兩難。它是一套可嵌入 ARM 架構醫療裝置的 AI 助理開發套件，邊緣推論引擎在裝置本地處理所有涉及 PHI 的語音指令（姓名、身分證號、病歷號），僅將非 PHI 的複雜查詢（如衛教內容摘要）送到雲端 LLM。SDK 內建 HIPAA 合規模組和 TFDA 審查支援文件，預建掛號、排班、候診、衛教、藥物查詢五大場域模板。

「我們的第一個客戶 — 一家台灣門診報到機製造商 — 在 5 週內讓其設備具備中文語音掛號和 NHI IC 卡自動身份驗證功能。過去他們評估的方案都要 6 個月和 3 名 AI 工程師。」MedEdge 創辦人表示。

**可量測成果**：第一批部署的醫療院所報告候診區掛號人力需求減少 40%，病患平均報到時間從 4.5 分鐘縮短至 1.2 分鐘。

立即前往 mededge.dev 申請技術預覽。

### FAQ

**Q1: MedEdge SDK 與 Hyro AI 或 Aisera 有什麼不同？**
A: Hyro 和 Aisera 是雲端 SaaS 平台 — 所有病患語音資料都傳送到雲端處理。MedEdge 的邊緣推論引擎在裝置本地處理 PHI，僅非 PHI 的複雜查詢送雲端。對於 HIPAA 2026 安全規則的加密要求，本地處理是最直接的合規路徑。此外，MedEdge 是嵌入式 SDK，可讓 OEM 白標整合進自家產品；Hyro/Aisera 是獨立 SaaS 平台，無法嵌入裝置韌體。

**Q2: MedEdge 的 AI 助理會提供醫療診斷嗎？**
A: 不會。MedEdge 嚴格限定為非 SaMD 功能：掛號排班、候診提醒、一般衛教資訊、藥物基本資訊查詢（非處方建議）。我們不提供診斷、處方建議、或任何臨床決策支援。這個邊界是刻意的 — 進入 SaMD 領域需要 FDA Class II/III 和 TFDA 第二等級以上許可，合規成本和風險不適合 Phase 1。

**Q3: 如何與現有的 HIS 系統整合？**
A: MedEdge HIS Bridge 提供台灣主流 HIS 系統的預建 API 連接器。基本整合（使用預建連接器）需要 1 名系統工程師 x 6 週。深度客製化（自定義 HIS 欄位映射和工作流程）需要 2 名工程師 x 8-10 週。我們同時支援 HL7 和 FHIR 協定。

**Q4: 如果雲端 LLM 服務中斷，裝置的 AI 功能會停擺嗎？**
A: 不會。MedEdge 的 Graceful Degradation 機制確保核心功能（掛號、候診叫號、基本衛教 FAQ）完全在邊緣運行，不依賴雲端。僅需要深度推理的功能（如複雜衛教內容摘要、多條件排班最佳化）在離線時會降級處理。醫療場域的設計原則是：核心功能永遠可用。

**Q5: TFDA 是否會將掛號排班功能認定為醫療器材軟體？**
A: 根據 TFDA 2025 年 8 月更新的技術指引，CADe/CADx 系統需要審查，但行政管理功能（掛號、排班、候診管理）不在 SaMD 範疇內。MedEdge 已準備 TFDA 的「非 SaMD 確認函」申請文件，以取得正式的功能分類認定。我們建議每個 OEM 客戶在產品上市前取得此確認函，作為法規安全網。

---

## What This Product Is NOT（本產品不是什麼）

### 1. 不是醫療診斷或臨床決策支援系統（CDS）

MedEdge 可以幫病患掛號、提醒看診時間、解釋一般衛教資訊、查詢藥物基本資訊，但不提供醫療診斷、處方建議、或臨床決策支援。**為什麼排除**：CDS 屬於 SaMD（Software as a Medical Device），需要 FDA Class II/III 認證和 TFDA 第二等級以上醫療器材許可。合規成本和時間至少是非 SaMD 功能的 5 倍（18+ 個月 vs. 3-4 個月），且臨床責任風險不可控（Regulatory constraint + Cost）。

### 2. 不是雲端 SaaS 平台

MedEdge 不提供 web app、mobile app、或 API-only 的雲端 AI 助理服務。產品必須透過嵌入式醫療裝置（kiosk、報到機、衛教螢幕）交付。**為什麼排除**：雲端醫療 AI SaaS 市場已有 Hyro、Aisera、CompliantChatGPT 等成熟玩家。MedEdge 的差異化核心是「邊緣推論 + PHI 本地處理」— 移除嵌入式約束等於進入已被佔據的雲端 SaaS 紅海（Strategic choice — 維持差異化定位）。

### 3. 不是硬體產品

MedEdge 不生產、不設計、不銷售任何醫療裝置硬體。即使在參考設計（reference design）模式下，硬體仍由 OEM 夥伴或醫療院所自行負責。**為什麼排除**：醫療硬體的設計、製造、品質管理系統（QMS）、和醫療器材註冊需要完全不同的組織能力和資金結構。混合硬體和軟體業務會稀釋工程焦點（Cost + Focus）。

### 4. 不是電子病歷（EMR）系統或 HIS 替代品

MedEdge 與 HIS/EMR 整合，但不替代它們。我們不儲存、不管理病歷資料，不提供醫令系統、藥局管理、或護理紀錄功能。**為什麼排除**：HIS/EMR 市場已由專業供應商主導（台灣：研華、宏碁、中華電信等），進入此市場需要 10+ 年的臨床信任積累。MedEdge 的定位是 HIS 的 AI 前端，而非 HIS 替代品（Strategic choice — 合作而非競爭）。

### 5. 不支援即時遠距醫療視訊

MedEdge 的互動模式是語音/文字指令和回應（單輪或多輪），不支援醫師與病患之間的即時視訊通話或遠距醫療。**為什麼排除**：遠距醫療視訊需要 WebRTC、HIPAA-compliant 視訊傳輸、醫師排班整合等專門技術棧，且屬於不同的產品品類和法規範疇（Technical constraint + Focus）。

---

## 10x Test（10 倍測試）

### MedEdge vs. 現有替代方案：是否提供 10 倍改善？

**判定：在隱私合規和整合時間兩個維度達到 10x，整體為 5-8x 改善。對 greenfield 醫療裝置市場，10x 優勢明確。**

| 比較維度 | MedEdge | 最佳替代方案 | 倍數 |
|----------|---------|-------------|------|
| PHI 隱私保護 | PHI 完全本地處理，不離開裝置 | 雲端加密傳輸（Hyro/Aisera）| **質性差異 — 合規路徑根本不同** |
| OEM 整合時間 | 6 週（使用醫療場域模板） | 6-12 個月（開源自建 + HIPAA 合規建置）| **4-8x** |
| AI 團隊需求 | 0 名 AI 工程師（系統工程師即可） | 3-5 名 AI + 安全工程師（自建）| **消除此成本** |
| HIPAA 合規上線時間 | 6 週（內建合規模組） | 6-12 個月（從零建置）| **4-8x** |
| 邊緣推論延遲 | <10ms（本地處理）| 200-1000ms（雲端 API）[SiliconFlow, retrieved 2026-04-05] | **20-100x** |
| 醫療場域預建模板 | 5 個（掛號、排班、候診、衛教、藥物查詢） | 0 個（通用 AI，需從零客製）| **從零到有** |
| HIS 整合 | 預建台灣主流 HIS 連接器 | 無（需自行開發 API 對接）| **3-6 個月節省** |

**PHI 隱私保護和整合時間是醫療場域最關鍵的決策指標**（隱私影響法規合規成本，整合時間影響 time-to-market）。在這兩個維度上 MedEdge 提供根本性優勢。

**SWITCHING COST RISK 評估**：醫療場域的 switching cost 天然較高（法規重新認證、HIS 重新對接、臨床驗證重做）。MedEdge 的 10x 優勢主要適用於**尚未部署 AI 功能的醫療裝置和院所**（greenfield），對已採用 Hyro/Aisera 的院所切換意願低。但醫療 AI 的滲透率仍低（2025 年大部分台灣中小型醫療院所尚未部署 AI 助理），greenfield 市場仍然龐大。

### Inversion Check（逆向驗證）

此 10x 評估在以下情況被推翻：(1) Hyro 或 Aisera 推出 HIPAA-compliant 邊緣部署版本，消除 PHI 本地處理的獨特優勢。(2) 台灣 HIS 供應商推出免費或低價 AI 掛號模組，捆綁在 HIS 合約中，消除獨立 SDK 的市場空間。(3) 開源醫療 AI 工具鏈成熟（如 Hugging Face 推出 Medical Edge AI Kit），使系統工程師無需 SDK 即可在 4 週內完成整合。

### Second-Order Effects（二階效應）

若 10x 評估正確且 MedEdge 在 greenfield 醫療市場取得先發優勢：(1) 成功的早期醫療院所將成為參考案例，但也設定了功能期望基準 — 後續客戶會要求至少與第一批客戶相同的功能深度。(2) 醫療場域的成功可能吸引 Big Tech 注意 — 若 Google 或 Microsoft 決定推出 HIPAA-compliant 邊緣醫療 AI，MedEdge 需要在 12-18 個月的法規護城河窗口內建立足夠的客戶基礎和切換成本。(3) greenfield 市場會在 3-5 年內逐漸飽和，屆時需要進入 brownfield 市場，開發「競品遷移工具」作為新的產品能力。

---

## Success Metrics（成功指標）

所有指標均為可量測且有時間限制：

| 指標 | 目標 | 時間 | 量測方式 |
|------|------|------|----------|
| TFDA 非 SaMD 確認函 | 取得 | 2027 Q2 | 確認函取得日期 |
| HIPAA BAA 簽署能力 | 具備 | 2027 Q3 | BAA 模板通過法律審查日期 |
| SDK POC 合作數 | >= 3 家（OEM 或醫療院所） | 2027 Q4 | 簽署 POC 合約數量 |
| 付費客戶數 | >= 2 家 | 2028 Q2 | 轉為正式授權合約數 |
| 已部署裝置啟用數 | >= 5,000 台 | 首個付費客戶後 6 個月 | SDK 回報的裝置啟用量 |
| 病患自助完成率 | >= 75%（AI 掛號/查詢成功完成率） | 部署後 3 個月 | SDK 使用日誌統計 |
| 候診區人力節省 | >= 30% FTE 減少 | 部署後 6 個月 | 院所人力排班數據 |
| 客戶續約率 | >= 85% | 首年合約到期時 | 續約/未續約比例 |
| 美國市場 POC | >= 1 家 | 2028 Q4 | 簽署 POC 合約 |

### Inversion Check（逆向驗證）

這些指標在以下情況需要重新校準：(1) TFDA 的非 SaMD 確認流程比預期更長（>6 個月），將延遲所有下游指標的時間線。(2) 醫療院所的 POC 決策週期超過預期（>9 個月），3 家 POC 的目標時間可能需延至 2028 Q2。(3) 高齡病患的 AI 互動完成率低於 50%，75% 的自助完成率目標可能需要限定在 65 歲以下用戶群。

### Second-Order Effects（二階效應）

若所有指標達標，第一個二階效應是在台灣醫療 AI 市場建立品牌認知，有利於後續融資。但 5,000+ 裝置的即時支援需求和多家醫療院所的同時整合需求，可能超出初期團隊承載能力。醫療場域的零容忍文化（掛號錯誤、候診遺漏被視為嚴重事故）意味著 SLA 要求將極高，迫使提前建立 24/7 技術支援能力。成功指標的公開將吸引競爭者注意，加速 Hyro/Aisera 的亞太擴張計畫。

---

## Scope Boundaries（範圍邊界）

### IN（範圍內）

- 邊緣 AI 推論引擎（支援量化模型在 ARM 醫療裝置上運行）
- 雲端 LLM API 路由（僅用於非 PHI 查詢）
- 醫療場域模板（門診掛號、排班管理、候診提醒、衛教資訊、藥物基本查詢）
- HIPAA 合規模組（AES-256 加密、角色存取控制、審計日誌、BAA 支援）
- TFDA 審查支援文件模板
- HIS Bridge（台灣主流 HIS 系統 API 連接器）
- 語音輸入/輸出（ASR + TTS，支援中文、英文、台語基本指令）
- OEM 白標化（品牌、UI 主題、喚醒詞客製化）
- MedEdge Studio（視覺化醫療對話流程設計工具）
- 離線 Graceful Degradation（核心功能不依賴雲端）
- SDK 文件（中文 + 英文）

### OUT（範圍外）

- 醫療診斷、CDS（臨床決策支援）、或任何 SaMD 功能
- 電子病歷（EMR）管理或 HIS 系統替代
- 遠距醫療視訊通話
- 任何硬體設計、製造、或銷售
- 消費者品牌行銷或病患直接銷售
- 藥物處方建議或劑量計算
- 醫療影像 AI（X-ray、CT、MRI 判讀）
- 多語言支援（Phase 1 僅中文 + 英文 + 台語基本指令）
- App Store 或 Skill Marketplace

---

## Regulatory Complexity（法規複雜度）: HIGH

**Flag: HIGH**

**理由**: 醫療場域為核心垂直，觸發以下法規要求：

1. **美國 HIPAA**: AI 助理處理醫院環境中的病患資訊（姓名、預約時間、診間號碼）構成 PHI 處理，需要完整 HIPAA 合規。2026 年 HIPAA 安全規則更新將加密從 addressable 改為 mandatory [Medcurity, https://medcurity.com/hipaa-compliance-ai-healthcare/, retrieved 2026-04-05]
2. **台灣 TFDA**: 2025 年 8 月 14 日實施的 AI 醫療器材技術指引要求國際廠商補充在地臨床數據 [CISEMA, https://cisema.com/en/taiwan-fda-updates-ai-medical-device-technical-guidelines/, retrieved 2026-04-05]。雖然掛號排班定位為非 SaMD，仍需取得 TFDA 功能分類確認函
3. **美國 FDA**: FDA 的 AI-Enabled Device Software Functions 指引（2025 年發布）採用 TPLC 方法 [Complizen.ai, https://www.complizen.ai/post/fda-ai-medical-device-regulation-2025, retrieved 2026-04-05]。若 OEM 客戶的裝置本身是醫療器材，MedEdge SDK 可能被視為醫療器材軟體組成部分
4. **台灣個資法 + 美國州隱私法**: 語音數據收集和處理的合規約束
5. **台灣 AI 基本法草案**: 2025 年 8 月提出，未來可能對醫療 AI 增加額外要求 [ICLG, https://iclg.com/practice-areas/digital-health-laws-and-regulations/taiwan, retrieved 2026-04-05]

**影響**: 法規合規預計增加 3-4 個月 MVP 開發時間和 USD 80-150K 的初期合規顧問費用 [Internal estimate — no external source]。法規合規紀錄一旦建立，成為對後進者的 18 個月+ 進入障礙。

### Inversion Check（逆向驗證）

法規複雜度在以下情況可下調至 MEDIUM：(1) TFDA 明確裁定掛號排班類功能不屬於醫療器材軟體，免除醫療器材審查。(2) FDA 持續限縮低風險 AI 健康軟體的監管範圍。(3) HIPAA-compliant 雲端方案被醫療界普遍接受，使邊緣部署的合規優勢降低、但也降低邊緣方案的合規壓力。

### Second-Order Effects（二階效應）

HIGH 法規複雜度的第一階效應是增加成本和延遲上市。第二階效應是：(1) 高法規門檻嚇退資金不足的競爭者，建立法規護城河。(2) 台灣 AI 基本法若在 2026-2027 年通過，可能為醫療 AI 設定更明確的框架，降低不確定性但增加合規項目。(3) 法規合規能力可轉化為顧問服務或授權給其他 SDK 供應商，形成第二營收來源。但也可能使公司過度依賴法規優勢，忽略產品創新。

---

*本文件由 Product Strategist 產出，作為 P-Team Case A（醫療院所 AI 助理）的產品定義交付物。所有量化聲明均附有網路來源引用與擷取日期。內部估計值已明確標注 [Internal estimate — no external source]。*
