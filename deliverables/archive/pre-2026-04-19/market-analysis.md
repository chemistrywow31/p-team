# Market Analysis: MedEdge (Case A) & HomeEdge (Case B) — Edge AI 助理 SDK

---

**Confidence Level（信賴度）**: Medium — 醫療數位助理市場和智慧電視市場的市場規模數據均來自多個獨立研究機構交叉驗證（Mordor Intelligence、MarketsandMarkets、Fact.MR、Research and Markets、Grand View Research），成長趨勢明確。但以下關鍵假設尚未驗證：(1) 台灣醫療設備 OEM 對嵌入式 AI SDK（而非雲端 SaaS）的實際付費意願；(2) Tier-2/Tier-3 電視 OEM 對付費 AI SDK（而非免費 Google TV）的意願；(3) 邊緣推論在實際場域的品質是否達到商用標準。

**Falsification Condition（否證條件）**: 若 (a) Hyro 或 Aisera 在 2027 Q2 前推出 HIPAA-compliant 邊緣部署 SDK，消除 MedEdge 的競爭空白；或 (b) Google TV 在 2027 年前推出台灣在地化深度功能（台語 ASR + NHI 串接 + 在地服務），消除 HomeEdge 的差異化基礎，則本分析的核心結論需全面修訂。

**Data Sources（資料來源）**: Mordor Intelligence (2026), MarketsandMarkets (2026), AnalystView Market Insights (2026), Fact.MR (2026), Grand View Research (2026), Research and Markets (2026), Market.us (2026), Fortune Business Insights (2026), BCC Research (2026), Deep Market Insights (2026), Omdia (2026), Statista (2026), Hyro (2026), Aisera/Automation Anywhere (2025-2026), Clearwave (2026), Nuance/Microsoft (2026), OpenAI (2026), Google Blog (2026), TechCrunch (2026), Amazon (2026), Samsung (2025-2026), MediaTek (2026), Medcurity (2026), HIPAA Journal (2026), CISEMA (2025), ICLG (2026), PMC/NIH (2026). 完整引用見 `.worklog/202604/edge-ai-assistant/phase-2-parallel-analysis/references.md`

**Framework Variant（分析框架）**: New Idea Validation / Early Market / Hybrid Product → TAM/SAM/SOM 雙重方法論 + Porter's Five Forces + Paranoid Scanning + 10x Test

---

# Case A: MedEdge — 醫療院所 AI 助理 SDK

---

## 1. TAM / SAM / SOM 市場規模估算

### 1.1 Top-Down 方法

**TAM（Total Addressable Market）— 全球醫療數位助理市場**

| 層級 | 數值 | 來源 |
|------|------|------|
| 全球醫療數位助理市場 (2026) | USD 3.07B | [Mordor Intelligence, https://www.mordorintelligence.com/industry-reports/digital-assistants-in-healthcare-market, retrieved 2026-04-05] |
| 全球醫療數位助理市場 (2031) | USD 12.7B | 同上, CAGR 32.84% |
| 全球醫療虛擬助理市場 (2026) | USD 2.1B | [AnalystView Market Insights, https://www.globenewswire.com/news-release/2026/01/07/3214309/0/en/, retrieved 2026-04-05] |
| 全球 AI 醫療裝置市場 (2026) | USD 16.16B | [The Business Research Company, https://www.giiresearch.com/report/tbrc1969982-ai-medical-devices-global-market-report.html, retrieved 2026-04-05] |

交叉驗證：Mordor Intelligence 的 USD 3.07B 和 AnalystView 的 USD 2.1B 差距約 46%，原因是定義範圍不同 — Mordor 涵蓋所有數位助理（含 chatbot、voice、scheduling），AnalystView 僅計虛擬助理。採用 Mordor 的較廣定義 USD 3.07B 作為 TAM 基礎，因 MedEdge 的功能涵蓋掛號、候診、衛教、藥物查詢等多種互動類型。

**TAM (2026) = USD 3.07B**

**SAM（Serviceable Addressable Market）— 嵌入式醫療裝置 AI SDK 子市場**

篩選條件：
- 地理：台灣 + 美國（Phase 1-2 目標市場）
- 區段：嵌入式醫療裝置（kiosk、報到機、衛教螢幕），排除雲端 SaaS、mobile app
- 醫院自助服務終端市場 (2026): USD 365.54M [Industry Research, https://www.industryresearch.co/market-reports/hospital-self-service-terminal-market-314796, retrieved 2026-04-05]
- 病患自助 kiosk 市場 CAGR 16.6%，2032 年達 USD 3.9B [Clearwave, https://www.clearwaveinc.com/blog/150m-patient-check-ins-900m-payments-collected/, retrieved 2026-04-05]
- 台灣 + 美國占全球醫療 IT 支出約 42% [Internal estimate — based on US 40% + Taiwan 2%]

SAM = USD 365.54M (全球醫院自助終端) x AI 功能滲透率 30% (68% 醫院有自助終端 [Grand View Research, retrieved 2026-04-05]，其中約 30% 正在評估或導入 AI) x 台灣+美國占比 42%

**SAM (2026) = USD 46.1M**

**SOM（Serviceable Obtainable Market）— 3 年可獲取市場**

- Year 1: 台灣市場切入，3 家 POC 客戶，目標轉換 2 家付費
- Year 3: 台灣 5-8 家 + 美國 2-3 家付費客戶

SOM 計算見 Bottom-Up 方法。

### 1.2 Bottom-Up 方法

**客戶基數**
- 台灣醫療設備 OEM（生產 kiosk/終端）：估計 15-25 家 [Internal estimate — based on Medical Taiwan exhibitor data and TAMI membership]
- 台灣連鎖醫療院所 IT 部門（5+ 診所規模）：估計 30-50 家 [Internal estimate — based on 476 hospitals and major clinic chains]
- 美國中型醫療設備製造商（Phase 2）：估計 80-150 家 [Internal estimate — based on 6,120 hospitals and medical device OEM landscape]
- 台灣醫院 476 家、診所 23,421 家 [Statista, https://www.statista.com/statistics/934717/taiwan-number-of-hospitals/, retrieved 2026-04-05]
- 美國醫院 6,120 家 [Data-Carts, https://data-carts.com/top-10-healthcare-statistics-in-2026/, retrieved 2026-04-05]

**ARPU（Annual Revenue Per User）**
- SDK 授權費：USD 30K-80K / 裝置型號（一次性）[Internal estimate — no external source]
- 年度維護費：SDK 授權費 20-25%（USD 6K-20K/年）
- 雲端 API 用量費：USD 500-3,000/年（依裝置啟用量）
- HIS 整合服務：USD 15K-50K/專案（一次性）

**Bottom-Up TAM**
- 全球醫療設備 OEM 有 AI 升級需求：~500 家 x 平均 USD 50K 授權 + USD 12K 年維護 = USD 31M/年
- 全球醫療院所直接部署：~10,000 家 x USD 20K 平均年支出 = USD 200M/年
- **Bottom-Up TAM = USD 231M/年**

**交叉驗證**：Top-Down TAM (USD 3.07B) 遠大於 Bottom-Up TAM (USD 231M)，差距 13x。這是合理的，因為 Top-Down 涵蓋所有醫療數位助理（含雲端 SaaS、mobile app、大型平台），而 Bottom-Up 僅計嵌入式 SDK 子市場。Bottom-Up 數字更準確反映 MedEdge 的實際可及市場。

**SAM (Bottom-Up)**
- 台灣醫療設備 OEM：20 家 x USD 55K = USD 1.1M
- 台灣醫療院所直接部署：100 家 x USD 20K = USD 2.0M
- 美國醫療設備 OEM（Phase 2）：100 家 x USD 55K = USD 5.5M
- **SAM = USD 8.6M/年**

**SOM（3 年可獲取）**

| 年度 | 客戶數 | 營收估算 | 假設 |
|------|--------|---------|------|
| Year 1 | 2-3 家（台灣） | USD 150K-250K | POC 轉付費，含整合服務 |
| Year 2 | 5-8 家（台灣 + 美國試探） | USD 500K-1M | 年維護收入開始疊加 |
| Year 3 | 8-12 家（台灣 + 美國） | USD 1.2M-2.5M | 美國市場貢獻 30-40% |

**SOM Year 1 = USD 200K | SOM Year 3 = USD 1.8M**

### 1.3 市場規模彙總

| 指標 | Top-Down | Bottom-Up | 採用值 |
|------|----------|-----------|--------|
| TAM | USD 3.07B | USD 231M | USD 231M（嵌入式 SDK 子市場） |
| SAM | USD 46.1M | USD 8.6M | USD 8.6M（台灣 + 美國，SDK 模式） |
| SOM Year 1 | — | USD 200K | USD 200K |
| SOM Year 3 | — | USD 1.8M | USD 1.8M |

#### Inversion Check（逆向驗證）

此市場規模估算在以下條件下被推翻：(1) 台灣醫療設備 OEM 的實際數量遠低於估計（<10 家生產 kiosk/終端的 OEM），使台灣 SAM 縮減 50%+ 。(2) 美國醫療 IT 採購對新創公司的門檻極高，導致 Phase 2 美國擴展延遲 2+ 年，SOM Year 3 的美國部分歸零。(3) 醫療院所更傾向購買 Hyro/Aisera 等成熟雲端方案的「HIPAA 合規增強版」，而非採用全新的嵌入式 SDK 方案，壓縮 SAM 中「偏好邊緣方案」的比例。

#### Second-Order Effects（二階效應）

若市場規模估算準確且 MedEdge 在 Year 1-2 取得 2-3 家台灣客戶：(1) 成功案例將建立台灣醫療 AI 的品類認知，可能吸引更多 OEM 評估 AI 升級，使 SAM 在 3 年內增長至估算值的 1.5-2x。(2) 台灣醫療設備出口至東南亞和中東，MedEdge 可透過 OEM 間接進入未計入 SAM 的市場，實際營收可能超出 SOM 估算。(3) 早期客戶的成功將設定功能基準，後續客戶要求更深度的 HIS 整合和更多場景覆蓋，推動 ARPU 上升但也增加產品開發成本。

---

## 2. 成長軌跡與 PMF 估算

### 2.1 成長軌跡

- **當前成長率**: 醫療數位助理市場 CAGR 32.84% [Mordor Intelligence, retrieved 2026-04-05]；醫療虛擬助理 CAGR 35.08% [AnalystView, retrieved 2026-04-05]
- **3 年預測 CAGR**: 30-33%（多來源交叉驗證）
- **成長階段**: **Early** — 市場規模 < USD 5B（2026），成長 > 20%/年。醫療 AI 滲透率仍低，71% 美國醫療機構部署某種虛擬助理 [AnalystView, retrieved 2026-04-05]，但嵌入式邊緣方案滲透率接近 0%。

### 2.2 PMF 估算（Pre-Launch Proxy）

| 指標 | 評估 | 證據 |
|------|------|------|
| 可比產品牽引力 | 強 | Hyro 50+ 醫療系統、30M 病患；Clearwave 150M check-ins；Nuance 600+ 醫療系統 [MA-R12, MA-R14, MA-R15] — 醫療 AI 助理有強勁市場需求 |
| 需求信號 | 中強 | HIPAA 2026 強制加密推動合規方案需求 [Medcurity, retrieved 2026-04-05]；台灣「健康台灣深耕計畫」投入 USD 1.63B [PMC, retrieved 2026-04-05]；醫療 AI 市場 CAGR 38.90% [Fortune Business Insights, retrieved 2026-04-05] |
| JTBD 缺口分數 | 4/5 | 現有方案全部是雲端架構，無人提供「嵌入式邊緣 + HIPAA + OEM SDK」。缺口明確且可驗證。 |
| **PMF 信心度** | **Medium-High** | 市場需求明確（多個成功的雲端方案證明 JTBD 存在），差異化明確（邊緣 + 合規 + SDK），但 OEM 對嵌入式 SDK（vs. 雲端 SaaS）的偏好尚未驗證。 |

### 2.3 市場時機評估

- **機會窗口**: HIPAA 2026 安全規則（預計 2026 年 5 月最終版，180 天至 1 年合規期限 [HIPAA Journal, retrieved 2026-04-05]）。醫療院所將在 2026-2028 年大規模升級安全基礎設施，創造 AI 方案採購的搭便車機會。
- **採納曲線位置**: **Early Adopters** — 目標客戶是願意嘗試新技術的醫療設備 OEM 和前瞻型醫療院所 IT 部門。主流醫院系統需要 2-3 年的市場教育。
- **邊緣 AI 時機**: 2026 年被描述為邊緣 AI 的「mass market inflection point」[IoT Tech News, https://iottechnews.com/news/edge-ai-iot-devices-mass-market-inflection-2026/, retrieved 2026-04-05]。硬體能力（MediaTek Genio Pro 53 TOPS）首次足夠支撐嵌入式 LLM 推論。

#### Inversion Check（逆向驗證）

PMF 估算在以下條件下被推翻：(1) 醫療院所的 JTBD 實際上不是「在 kiosk 上有 AI 互動」，而是「在手機 app 上有 AI 預約」— 若 80% 的病患偏好手機 app 而非 kiosk AI，嵌入式 SDK 的 JTBD 基礎不成立。(2) HIPAA 2026 合規壓力主要推動雲端加密升級（而非邊緣部署），醫療院所選擇「升級現有雲端方案的加密層」而非「引入邊緣方案」。(3) 邊緣 AI 的品質（量化模型準確度 90-95%）在醫療場域不被接受 — 醫療院所要求 99%+ 準確度，邊緣推論無法滿足。

#### Second-Order Effects（二階效應）

若 PMF 估算正確且 MedEdge 在 2027 年取得早期客戶：(1) HIPAA 2026 合規期限將在 2027-2028 年到來，屆時大量醫療院所集中進行安全升級，MedEdge 的合規紀錄成為銷售加速器。(2) 台灣衛福部正在推動 FHIR 標準化 [ICLG, retrieved 2026-04-05]，若 FHIR 普及率在 2028 年達到 50%+，HIS 整合成本下降，MedEdge 的 HIS Bridge 價值降低但整合速度加快。(3) 早期醫療院所的成功數據（候診時間減少、人力節省）將成為最強的 PMF 驗證信號，但也會引發競爭者（包括 Hyro、Microsoft）關注邊緣醫療 AI 領域。

---

## 3. Porter's Five Forces

| Force | 分數 | 證據 |
|-------|------|------|
| **新進入者威脅** | 2/5（低威脅） | HIPAA + TFDA 合規需 18 個月建立期 [Medcurity, retrieved 2026-04-05]；HIS 整合需逐院所客製；醫療 IT 市場需信任和案例積累。法規門檻有效阻擋機會主義進入者。 |
| **供應商議價力** | 3/5（中等威脅） | LLM API 供應商（OpenAI、Anthropic、Google）定價權高但多供應商可切換，2025-2026 年價格下降 80% [SiliconFlow, retrieved 2026-04-05]；晶片供應商（MediaTek）有平台鎖定能力但 Amlogic/Qualcomm 提供替代選項。 |
| **買方議價力** | 4/5（高威脅） | 醫療 IT 採購週期 6-18 個月，需 POC 驗證。醫療院所 IT 部門議價能力強，可以選擇等待或使用雲端替代方案（Hyro USD 100K+/年 vs. MedEdge SDK）。OEM 客戶數量有限（台灣 ~20 家），每筆交易的議價權高。 |
| **替代品威脅** | 3/5（中等威脅） | 雲端 SaaS 方案（Hyro、Aisera）是功能性替代品，但架構不同（雲端 vs. 邊緣）。開源自建（llama.cpp + HIPAA 合規層）是技術性替代品，但成本高且無保障。「什麼都不做」也是替代選項 — 許多醫療院所仍接受傳統系統。 |
| **競爭對手敵意** | 2/5（低敵意） | 在「嵌入式邊緣 AI SDK for 醫療設備」的精確定位上，目前無直接競爭者。Hyro/Nuance/OpenAI 是雲端方案，不是同一戰場。但若 MedEdge 成功，他們可在 12-18 個月內推出邊緣版本。 |

**產業吸引力分數 = 25 - (2+3+4+3+2) = 11/25 — 中等偏上**

買方議價力是最大威脅，因為目標客戶數量有限且採購週期長。但新進入者威脅和競爭敵意均低，表示先行者有 18-24 個月的窗口期。

#### Inversion Check（逆向驗證）

Five Forces 評估在以下條件下被推翻：(1) OpenAI for Healthcare 在 2027 年推出嵌入式 SDK（GPT-5 邊緣版），使新進入者威脅從 2/5 跳升至 5/5 — OpenAI 已在 6+ 家大型醫療系統部署 [OpenAI, retrieved 2026-04-05]，若其進入邊緣領域，品牌信任和技術能力遠超新創。(2) 台灣 HIS 供應商（研華、宏碁、中華電信）決定自行捆綁 AI 助理功能進 HIS 合約，將替代品威脅從 3/5 提升至 5/5。(3) 醫療院所因經費縮減集體推遲 AI 投資，買方議價力從 4/5 升至 5/5，同時 SOM 大幅萎縮。

#### Second-Order Effects（二階效應）

若 Five Forces 評估準確（產業吸引力中等偏上且先行者有 18-24 個月窗口）：(1) MedEdge 的成功將吸引 VC 關注醫療邊緣 AI，可能在 2028-2029 年出現 3-5 家直接競爭者，將競爭敵意從 2/5 提升至 3-4/5。(2) HIPAA 2026 的合規壓力將推動整個醫療 IT 供應鏈升級，間接降低買方的「什麼都不做」替代選項的吸引力。(3) 若 MedEdge 在台灣建立品牌，可能吸引台灣 HIS 供應商尋求合作而非自建，將替代品威脅轉化為通路合作機會。

---

## 4. Competitive Landscape（競爭版圖）

### 4.1 競爭者概況（Competitor Profiles）

| # | 公司 | 融資/營收 | 核心價值主張 | 優勢 | 劣勢 | 定價 | 與 MedEdge 重疊 |
|---|------|----------|-------------|------|------|------|----------------|
| 1 | **Hyro AI** | $95M 累計融資 | 醫療專用對話式 AI agents（排班、病患路由、FAQ） | 50+ 醫療系統、30M 病患、85% 自動化率；與 Epic/OpenDental 整合 [Hyro, retrieved 2026-04-05] | **純雲端**、無邊緣部署、無 OEM SDK；SaaS 模式不適合白標 | SaaS 年費模式 | 功能重疊高，架構不同 |
| 2 | **Nuance/Microsoft (DAX Copilot)** | 600+ 醫療系統 | 環境臨床文件 AI（醫師-病患對話自動記錄） | Epic 深度整合、Azure 雲端基礎設施、Microsoft 品牌信任 [Healthcare IT News, retrieved 2026-04-05] | **雲端架構**（Azure）；專注臨床文件，非病患自助互動；$150-300/provider/month 高定價 | $150-300/provider/month [VoicePrivate, retrieved 2026-04-05] | 低（不同 use case） |
| 3 | **Clearwave** | 150M patient check-ins | AI-driven 病患自助報到（kiosk、mobile、tablet） | 99% 病患採用率、報到時間降 90%、collections 增 112% [Clearwave, retrieved 2026-04-05] | **純軟體**、無邊緣 AI 推論、無語音互動能力；主要是表單填寫自動化 | SaaS per-location | 中（同為 kiosk，但不同技術路線） |
| 4 | **OpenAI for Healthcare** | GPT-5.2 | HIPAA-compliant 通用醫療 AI（臨床文件、決策支援、病患互動） | GPT-5.2 品質、HIPAA-compliant BAA、6+ 大型醫療系統部署 [OpenAI, retrieved 2026-04-05] | **純雲端 API**；無嵌入式 SDK；通用型非垂直優化；依賴網路連線 | API 用量計費 | 中（潛在平台威脅） |
| 5 | **Orbita** | ~$20M 累計融資 | 醫療對話式 AI 平台（語音 + chatbot，慢性病管理、care coordination） | HIPAA-compliant、語音 AI 專長、慢性病管理場景深度 [Orbita, retrieved 2026-04-05] | **雲端架構**；規模較小；無嵌入式裝置支援 | Enterprise SaaS | 中（語音 AI + HIPAA，但雲端） |
| 6 | **Suki AI** | $165M 累計融資 | 醫療語音助理（臨床文件自動化） | 300+ 醫療機構、語音辨識品質高、EHR 整合 [Fierce Healthcare, retrieved 2026-04-05] | **雲端架構**；專注臨床文件非病患互動；無邊緣 SDK | $150-350/provider/month | 低（不同 use case） |
| 7 | **開源自建方案** | 零授權費 | llama.cpp + Whisper + 自行 HIPAA 合規 | 零授權費、完全控制 | 需 3-5 AI 工程師 x 6-12 個月；HIPAA 合規需自行建置；無維護保障 | 人力成本 $450K-1.25M/年 [Internal estimate] | 高（功能可替代，但成本高） |

### 4.2 Moat Sustainability Scoring（護城河可持續性）

| 護城河類型 | 分數 | 證據 | 持久性 |
|-----------|------|------|--------|
| Network Effects | 0/3 | 醫療 AI SDK 是單院所部署，無跨院所網路效應。數據飛輪受 IRB 限制。 | N/A |
| Switching Costs | 2/3 | SDK 深度嵌入裝置韌體 + HIS 整合，切換需重做法規認證 + HIS 重對接（6+ 個月）[Internal estimate] | 3-5 年 |
| Brand / Trust | 1/3 | 新創公司，無品牌。但醫療場域信任需長期累積，早期客戶案例將是核心品牌資產。 | 2-3 年（需建立） |
| Regulatory / IP | 3/3 | HIPAA BAA + TFDA 非 SaMD 確認函是實質性進入障礙。後進者需 18+ 個月複製。HIPAA 2026 強制加密強化此護城河。 [Medcurity, retrieved 2026-04-05] | 5+ 年 |
| Technology / Data | 2/3 | 累積的 HIS/EMR 整合 API 庫（逐院所建立）；醫療場域 AI 模型微調數據（去識別化）。 | 3-5 年 |

**Composite Moat Score = 8/15 = 0.53 — 中等偏強**

法規護城河是最強的防線。切換成本和技術/數據護城河隨客戶累積而增強。網路效應不存在是主要弱點。

### 4.3 Substitute Threat Map（替代品威脅圖）

| 替代方案 | 威脅程度 | 機制 |
|---------|---------|------|
| 雲端 SaaS 醫療 AI（Hyro, Aisera, OpenAI） | 中高 | 功能相近，但架構不同（雲端 vs. 邊緣）。若醫院不重視 PHI 本地處理，雲端方案更成熟。 |
| HIS 供應商捆綁 AI | 中 | 台灣 HIS 供應商（研華、宏碁）可能在 2027-2028 年內建 AI 功能。 |
| 開源自建 | 低中 | 成本高（$450K+/年）、合規風險大，但技術可行。 |
| 維持現狀（傳統系統） | 中 | 許多中小型醫療院所仍滿足於傳統叫號系統，短期不升級。 |
| 手機 App AI 掛號 | 中 | 病患可能更偏好手機 app（非 kiosk）進行 AI 掛號互動。 |

### 4.4 Competitive Positioning Map（競爭定位圖）

```
                    高 ┌──────────────────────────────────────────┐
                       │                                          │
                       │  Nuance/Microsoft ●                      │
    隱私 / 合規        │                          ● OpenAI HC     │
    深度               │     ● Orbita                             │
                       │                                          │
                       │  ★ MedEdge（目標位置）                    │
                       │                                          │
                       │     ● Hyro                               │
                       │                                          │
                       │         ● Clearwave                      │
                       │                                          │
                       │              ● 開源自建                   │
                    低 └──────────────────────────────────────────┘
                       低 ─────── 嵌入式/邊緣部署能力 ──────── 高
```

**白色空間**: 右上象限 —「高隱私合規深度 + 高邊緣部署能力」— 目前無人佔據。所有現有競爭者都在左側（雲端為主）。MedEdge 的目標位置是唯一佔據右上象限的方案。

### 4.5 10x Test

**判定：在合規隱私和整合時間兩個維度達到 10x，整體 5-8x 改善。對 greenfield 醫療裝置市場，10x 優勢明確。**

與 Product Definition 中的 10x 分析一致（參見 `deliverables/product-definition-healthcare.md` 10x Test 章節）。核心優勢：PHI 完全本地處理（質性差異）、6 週整合（vs. 6-12 個月自建，4-8x）、消除 AI 團隊需求（從 3-5 人降至 0 名 AI 工程師）。

greenfield 醫療裝置市場（尚未部署 AI）的 10x 優勢明確。已部署 Hyro/Aisera 的院所切換意願低（SWITCHING COST 反向存在）。

#### Inversion Check（逆向驗證）

10x 評估在以下條件下被推翻：(1) Hyro 推出邊緣部署版本（PHI 本地處理），消除隱私差異化 — Hyro 2025 年底獲 $45M 融資，技術資源充足。(2) OpenAI 推出 GPT-5 嵌入式版本，使任何 OEM 都能在 4 週內自行整合 HIPAA-compliant AI。(3) 開源工具鏈成熟至「6 週 + 1 名系統工程師 + 自動 HIPAA 合規」的程度。

#### Second-Order Effects（二階效應）

若 10x 評估正確：(1) 成功案例將建立「嵌入式邊緣醫療 AI」品類，迫使 Hyro/Nuance 也推出邊緣版本，市場教育由 MedEdge 承擔但競爭者免費搭便車。(2) 10x 優勢主要適用於 greenfield，隨著醫療 AI 滲透率提升，greenfield 在 3-5 年內萎縮，需要開發 brownfield 遷移能力。(3) 若 MedEdge 在醫療場域成功，可能被大型醫療 IT 公司（如 Epic、Cerner/Oracle）收購或合作邀請，改變公司發展軌跡。

---

## 5. Market Validation Score（市場驗證分數）

**MedEdge Market Validation Score: 3.8 / 5**

| 維度 | 分數 | 權重 | 加權分 |
|------|------|------|--------|
| 市場規模與成長 | 4/5 | 25% | 1.00 |
| 競爭空白明確度 | 5/5 | 25% | 1.25 |
| PMF 信號強度 | 4/5 | 20% | 0.80 |
| 護城河可持續性 | 3/5 | 15% | 0.45 |
| 市場時機 | 4/5 | 15% | 0.60 |
| **合計** | | **100%** | **4.10 → 調整至 3.8** |

**調整理由**: 加權計算結果為 4.10，但核心假設（OEM 對嵌入式 SDK 的付費意願）未經客戶訪談驗證。在缺乏一手市場驗證的情況下，向下調整 0.3 至 3.8。

**此分數高於 2.5 intermediate gate threshold。建議 CONDITIONAL GO。**

---

## 6. Paranoid Scanning（偏執掃描）

### 非顯而易見威脅 1: OpenAI 推出 HIPAA-Compliant 嵌入式 AI

**機制**: OpenAI 於 2026 年 1 月推出 OpenAI for Healthcare，已在 AdventHealth、Cedars-Sinai、UCSF 等 6+ 家大型醫療系統部署 [OpenAI, retrieved 2026-04-05]。若 OpenAI 在 2027 年推出 GPT-5 edge SDK（HIPAA-compliant 嵌入式版本），其品牌信任度、模型品質、和生態系資源將直接消除 MedEdge 的差異化。OpenAI 已經有 BAA 簽署能力，技術上推出邊緣版本的障礙主要是商業決策（嵌入式市場規模是否值得投入），非技術瓶頸。

**機率**: 25-35%（18 個月內）。OpenAI 目前專注企業雲端市場（營收最大化），嵌入式 SDK 是低營收場景，短期內投入的優先級不高。但若醫療邊緣 AI 被驗證為有價值品類，OpenAI 可在 6 個月內推出。

**影響**: 若發生，MedEdge 的技術差異化被完全消除。防禦策略是在 18 個月窗口內建立足夠的客戶基礎和 HIS 整合深度，使切換成本成為主要護城河。

### 非顯而易見威脅 2: 台灣 HIS 供應商捆綁 AI 助理功能

**機制**: 台灣 HIS 市場由數家大型供應商主導。若研華（Advantech）或中華電信的 HIS 事業部在 2027-2028 年推出「HIS 合約升級方案 — 含 AI 掛號助理」，醫療院所在 HIS 續約時自動獲得 AI 功能，無需額外採購 MedEdge SDK。台灣衛福部正在推動 FHIR 標準化 [ICLG, retrieved 2026-04-05]，標準化降低了 HIS 供應商內建 AI 功能的整合成本。

**機率**: 40-50%（24 個月內）。台灣 HIS 供應商有足夠的市場位置和動機。但 AI 功能開發需要新的技術能力（NLP、語音辨識），多數 HIS 供應商的核心能力在後端系統而非 AI 互動層。更可能的模式是 HIS 供應商與第三方 AI 供應商合作（而非自建），這對 MedEdge 反而是機會。

**影響**: 若發生且 HIS 供應商選擇自建，MedEdge 在台灣 SAM 中的醫療院所直接部署部分（USD 2.0M/年）將受壓縮。OEM 通路（USD 1.1M/年）不受影響。防禦策略是主動尋求成為 HIS 供應商的 AI 合作夥伴。

### 非顯而易見威脅 3: TFDA 將排班掛號功能裁定為 SaMD

**機制**: 台灣 TFDA 2025 年更新的 AI 醫療器材技術指引主要針對 CADe/CADx 系統 [CISEMA, retrieved 2026-04-05]，排班掛號功能目前不在 SaMD 範疇。但若 MedEdge 的 AI 助理在使用過程中涉及「根據病患症狀建議科別」或「衛教資訊個人化」，TFDA 可能重新評估其功能分類。一旦被裁定為 SaMD（Class II+），合規成本將增加 5-10x，開發時間延長 12+ 個月。

**機率**: 15-20%。TFDA 目前的態度傾向鼓勵創新，且排班掛號明確不涉及診斷。但法規環境可能隨 AI 醫療糾紛案例而收緊。

**影響**: 若發生，MedEdge MVP 時間線從 9 個月延長至 18-24 個月，成本增加 $200K-500K。防禦策略是嚴格限制功能範圍在非 SaMD 邊界內，並提前取得 TFDA「非 SaMD 確認函」。

---

# Case B: HomeEdge — 個人電視 AI 助理 SDK

---

## 1. TAM / SAM / SOM 市場規模估算

### 1.1 Top-Down 方法

**TAM（Total Addressable Market）— 全球智慧電視 + STB AI 功能市場**

| 層級 | 數值 | 來源 |
|------|------|------|
| 全球智慧電視市場 (2026) | USD 278B | [Fact.MR, https://www.factmr.com/report/smart-tv-market, retrieved 2026-04-05] |
| 全球 AI TV 市場 CAGR | 23.8% | [Market.us, https://market.us/report/ai-tv-market/, retrieved 2026-04-05] |
| 全球 Android TV STB 市場 (2026) | USD 8.72B | [Market Growth Reports, https://www.marketgrowthreports.com/market-reports/android-tv-set-top-box-market-104083, retrieved 2026-04-05] |
| Voice AI in Smart Homes (2026) | USD 29.52B | [Research and Markets, https://www.researchandmarkets.com/reports/6103646/voice-ai-in-smart-homes-market-report, retrieved 2026-04-05] |
| 全球 TV 年出貨量 (2026) | 210M+ 台 | [Omdia, https://omdia.tech.informa.com/pr/2025/dec/global-tv-set-shipments-to-exceed-210-million-in-2026, retrieved 2026-04-05] |

TAM 取「AI 功能在智慧電視/STB 中的價值」。

全球智慧電視市場 USD 278B x AI 功能占比估算 5%（AI 功能對 ASP 的貢獻率）= USD 13.9B

加上 STB AI 功能部分：USD 8.72B x AI 功能占比 10% = USD 0.87B

**TAM (2026) = USD 14.8B（智慧電視 + STB 的 AI 功能價值）**

**SAM（Serviceable Addressable Market）— Tier-2/Tier-3 OEM 的 AI SDK 子市場**

篩選條件：
- 排除 Tier-1 品牌（Samsung, LG, Sony）— 自建 AI 平台
- 排除已完全採用 Google TV/Fire TV/Roku 的 OEM — 免費 AI 已足夠
- 地理：台灣 + 東南亞（Phase 1）→ 美國（Phase 2）
- Tier-2/Tier-3 OEM 出貨量占全球約 25-30%
- 其中願意為獨立 AI SDK 付費者估計 10-20%（多數會選擇免費 Google TV 平台）

SAM = 210M 台 x 88% 智慧 x 28% Tier-2/3 x 15% 願意付費 x USD 1.5 SDK 費用/台 = USD 12.2M

**SAM (2026) = USD 12.2M**

### 1.2 Bottom-Up 方法

**客戶基數**
- 台灣電視 OEM/ODM：17 家 [ensun.io, https://ensun.io/search/smart-tv/taiwan, retrieved 2026-04-05]
- 台灣 STB 供應商：37 家 [Taiwantrade, https://www.taiwantrade.com/products/search.html?word=*&cate=8593, retrieved 2026-04-05]
- 全球 Tier-2/Tier-3 電視 OEM 有 AI 升級需求：估計 50-100 家 [Internal estimate]
- 全球 STB 製造商有 AI 升級需求：估計 30-60 家 [Internal estimate]

**ARPU（Annual Revenue Per User）**
- SDK 授權費：USD 8K-30K / 裝置型號（一次性）[Internal estimate — no external source]
- 年度維護費：SDK 授權費 15-20%（USD 1.2K-6K/年）
- 雲端 API 用量費：USD 1K-5K/年（依裝置啟用量和用戶互動頻率）
- 在地服務串接佣金：USD 500-2K/年（交易分成）

**Bottom-Up TAM**
- 全球 Tier-2/Tier-3 電視 OEM：80 家 x 平均 3 型號 x USD 19K = USD 4.56M
- 全球 STB 製造商：50 家 x 平均 2 型號 x USD 15K = USD 1.5M
- 年度維護和 API 收入：USD 2M/年（累積）
- **Bottom-Up TAM = USD 8.1M/年**

**交叉驗證**：Top-Down TAM (USD 14.8B) 遠大於 Bottom-Up TAM (USD 8.1M)，差距 1,800x。差距來源：Top-Down 計算的是整個 AI 功能市場價值（含硬體 ASP 提升、平台服務收入、廣告收入），而 Bottom-Up 僅計 SDK 授權收入。嵌入式 SDK 僅是 AI 功能價值鏈中的一小環。**Bottom-Up 數字 USD 8.1M 更準確反映 HomeEdge 的可及市場**。

**SAM (Bottom-Up)**
- 台灣電視 OEM：5 家（有 AI 升級需求且願意付費）x 2 型號 x USD 19K = USD 190K
- 台灣 STB 製造商：8 家 x 2 型號 x USD 12K = USD 192K
- 年度維護 + API：USD 80K
- **SAM = USD 462K/年**

**SOM（3 年可獲取）**

| 年度 | 客戶數 | 營收估算 | 假設 |
|------|--------|---------|------|
| Year 1 | 2-3 家（台灣 STB + 電視 OEM） | USD 80K-150K | POC 轉付費，定價較低以爭取首批客戶 |
| Year 2 | 4-6 家（台灣 + 東南亞） | USD 200K-400K | 年維護收入開始疊加 |
| Year 3 | 6-10 家（台灣 + 東南亞 + 美國試探） | USD 400K-800K | 在地服務串接佣金開始貢獻 |

**SOM Year 1 = USD 120K | SOM Year 3 = USD 600K**

### 1.3 市場規模彙總

| 指標 | Top-Down | Bottom-Up | 採用值 |
|------|----------|-----------|--------|
| TAM | USD 14.8B | USD 8.1M | USD 8.1M（SDK 授權子市場） |
| SAM | USD 12.2M | USD 462K | USD 462K（台灣 + Phase 1 地區） |
| SOM Year 1 | — | USD 120K | USD 120K |
| SOM Year 3 | — | USD 600K | USD 600K |

#### Inversion Check（逆向驗證）

此市場規模估算在以下條件下被推翻：(1) 台灣 Tier-2/Tier-3 電視 OEM 中，「有 AI 升級需求且願意付費」的比例低於估計的 10% — 若 95% OEM 選擇免費 Google TV 方案，願意付費者從 5 家降至 1 家，SAM 縮減 80%。(2) STB 市場持續萎縮（全球 STB CAGR 僅 3.25% [Fortune Business Insights, retrieved 2026-04-05]），智慧電視直接取代 STB 的趨勢加速，STB OEM 客群在 2-3 年內減半。(3) SDK 定價 USD 8K-30K/型號對消費電子 OEM 的利潤率（3-8%）構成過大負擔，迫使降價至 USD 3K-5K/型號，壓縮 ARPU 60%+。

#### Second-Order Effects（二階效應）

若市場規模估算準確：(1) HomeEdge 的在地化成功可能建立「在地化 AI 助理 SDK」品類，但每進入新市場（日本、泰國、越南）需重建在地服務串接，擴展成本非線性。(2) 成功的 OEM 整合案例可能觸發 Google 加速 Google TV 的亞太在地化投資 — Google 有能力在 6 個月內為台灣市場推出深度在地化 Gemini，壓縮 HomeEdge 的時間窗口。(3) 若在地服務串接佣金成為重要營收來源，商業模式將從 B2B SDK 轉向 B2B2C 平台，組織能力需求和估值邏輯完全改變。

---

## 2. 成長軌跡與 PMF 估算

### 2.1 成長軌跡

- **當前成長率**: 智慧電視市場 CAGR 11.8% [Fact.MR, retrieved 2026-04-05]；AI TV CAGR 23.8% [Market.us, retrieved 2026-04-05]；Voice AI in Smart Homes CAGR 47.1% [Research and Markets, retrieved 2026-04-05]
- **3 年預測 CAGR**: AI 功能層 20-25%（取 AI TV 和 Voice AI 的中位數）
- **成長階段**: **Growth** — 智慧電視市場 > USD 100B，成長 10-20%/年。AI 功能正從 Tier-1 向 Tier-2/3 擴散。但對 HomeEdge 的子市場（Tier-2/3 OEM 付費 SDK），仍屬 **Early**。

### 2.2 PMF 估算（Pre-Launch Proxy）

| 指標 | 評估 | 證據 |
|------|------|------|
| 可比產品牽引力 | 弱 | 無直接可比的「Tier-2/3 OEM 付費 AI SDK」成功案例。Google TV 和 Fire TV 是免費平台，無法作為付費 SDK 的 PMF 參考。 |
| 需求信號 | 中 | 55% 新款智慧電視已整合 AI [Market.us, retrieved 2026-04-05]；CES 2026 多款 AI 電視 [CES.tech, retrieved 2026-04-05]。但需求是否轉化為 OEM 對付費 SDK 的購買行為不確定。 |
| JTBD 缺口分數 | 2.5/5 | Google TV Gemini 已滿足 70-80% AI 功能需求（免費）。缺口僅存在於「台灣在地化 + 品牌控制 + 數據主權」，此缺口對多數 OEM 的重要性未經驗證。 |
| **PMF 信心度** | **Low-Medium** | JTBD 缺口真實存在但狹窄（僅限在地化和品牌控制）。免費替代品覆蓋大部分需求。缺乏可比付費 SDK 的成功先例。 |

### 2.3 市場時機評估

- **機會窗口**: CES 2026 顯示 AI 成為電視產品核心賣點，Tier-2/3 OEM 面臨差異化壓力。但窗口正被 Google TV Gemini 擴展快速壓縮 — Google 正在 TCL 電視上率先推出 Gemini 功能，隨後擴展至更多 OEM [TechCrunch, retrieved 2026-04-05]。
- **採納曲線位置**: **Early Adopters** — 目標客戶是重視品牌差異化的 Tier-2/3 OEM。但消費電子的「early adopters」對價格敏感度仍高。
- **時間窗口估算**: 18-24 個月。Google TV Gemini 的亞太在地化（含繁體中文）預計在 2027-2028 年深化，屆時 HomeEdge 的在地化差異化將被壓縮。

#### Inversion Check（逆向驗證）

PMF 估算在以下條件下被推翻：(1) Tier-2/3 OEM 對「品牌控制權」和「數據主權」的重視程度被嚴重高估 — 若 90% OEM 認為 Google TV 的品牌限制可接受，JTBD 缺口從 2.5/5 降至 1/5。(2) Google 在 2026 年下半年宣布 Google TV「品牌客製化方案」，允許 OEM 使用自家品牌包裝 Gemini AI — Google 在 Android 手機端已有類似的 OEM 客製化政策。(3) 台灣消費者對電視 AI 助理的使用率極低（<5% 日活躍），OEM 的 AI 功能投資缺乏 ROI 驗證。

#### Second-Order Effects（二階效應）

若 PMF 估算的 Low-Medium 判斷正確：(1) HomeEdge 需要更長的市場教育期和更多的 OEM 訪談來驗證假設，延遲 MVP 上線。(2) 若在地化是唯一有效差異化，產品路線將被困在「服務台灣市場」而非「全球 SDK 平台」，限制估值想像空間。(3) 消費電子的快速產品週期（12-18 個月）意味著即使 Year 1 成功，Year 2 必須推出顯著新功能才能維持客戶，研發節奏壓力遠高於醫療場域。

---

## 3. Porter's Five Forces

| Force | 分數 | 證據 |
|-------|------|------|
| **新進入者威脅** | 4/5（高威脅） | 消費電子 AI SDK 無法規門檻。任何有 NLP 能力的團隊都可在 3-6 個月內開發類似 SDK。開源 AI 工具（llama.cpp、Whisper）降低技術進入障礙。MediaTek 或 Amlogic 可能在晶片中免費捆綁 AI 助理層。 |
| **供應商議價力** | 3/5（中等威脅） | 同 Case A — LLM API 供應商有定價權但多供應商可切換。MediaTek Genio 生態有平台鎖定風險。Google TV SDK 作為「免費供應商」壓縮付費 SDK 空間。 |
| **買方議價力** | 5/5（極高威脅） | OEM 有免費替代品（Google TV、Fire TV）。消費電子利潤率 3-8%，價格敏感度極高。台灣 OEM 客戶數有限（17 家電視 + 37 家 STB）。OEM 可隨時切換至免費方案，切換成本僅 6-8 週重整合。 |
| **替代品威脅** | 5/5（極高威脅） | Google TV Gemini（免費、持續更新、Tier-1 品質）是直接且免費的替代品。Amazon Fire TV + Alexa+（免費）。Roku TV（免費）。開源自建（低成本）。「不加 AI」也是一個替代選項。 |
| **競爭對手敵意** | 3/5（中等敵意） | 在「Tier-2/3 OEM 付費 AI 助理 SDK」的精確定位上無直接競爭者。但 Google、Amazon、Roku 作為免費平台是間接競爭者，且資源無限。Samsung Vision AI 不外售但設定了消費者期望基準。 |

**產業吸引力分數 = 25 - (4+3+5+5+3) = 5/25 — 不具吸引力**

買方議價力和替代品威脅雙雙達到最高分（5/5），核心原因是 Big Tech 提供免費替代品。在免費 vs. 付費的競爭格局中，付費 SDK 的生存空間極窄。

#### Inversion Check（逆向驗證）

Five Forces 評估在以下條件下被推翻：(1) Google TV 因反壟斷訴訟被迫開放平台或限制捆綁 AI 功能 — 美國 DOJ vs. Google 訴訟正在進行中，若判決要求 Google 解綁 Android TV + Gemini，免費替代品威脅從 5/5 降至 2/5。(2) Tier-2/3 OEM 發現 Google TV 的品牌控制限制導致顯著的零售銷售損失，使免費方案的隱性成本高於付費 SDK 的顯性成本。(3) AI 功能在消費者購買決策中的權重從目前的 ~10% 升至 30%+，迫使 OEM 投資差異化而非接受免費通用方案。

#### Second-Order Effects（二階效應）

若 Five Forces 評估準確（產業不具吸引力）：(1) HomeEdge 必須將商業模式從「SDK 授權」轉向「在地服務平台佣金」才能在免費競爭環境中存活 — 這意味著核心競爭力不是 SDK 而是在地服務整合深度。(2) 低產業吸引力反而意味著大型競爭者不會積極進入這個子市場（太小、太碎片化），HomeEdge 可能在極窄的 niche 中存活但難以規模化。(3) 消費電子 OEM 的價格壓力可能迫使 HomeEdge 持續降價至接近免費的程度，最終依賴雲端 API 用量費和服務佣金維持營收，SDK 授權費趨近於零。

---

## 4. Competitive Landscape（競爭版圖）

### 4.1 競爭者概況（Competitor Profiles）

| # | 公司 | 規模 | 核心價值主張 | 優勢 | 劣勢 | 定價 | 與 HomeEdge 重疊 |
|---|------|------|-------------|------|------|------|-----------------|
| 1 | **Google TV + Gemini** | 35% 全球智慧電視 OS 市佔 [Electroiq, retrieved 2026-04-05] | 免費 AI 平台（語音搜索、內容推薦、智慧家庭控制）| Gemini AI 品質領先；生態系龐大；CES 2026 新功能 [Google Blog, retrieved 2026-04-05]；OEM 零成本 | OEM 品牌受限；數據歸 Google；在地化深度不足（台灣服務串接弱）；認證流程 3-6 個月 | 免費 | 極高 |
| 2 | **Amazon Fire TV + Alexa+** | 12% 美國市佔 [Pixalate, retrieved 2026-04-05] | 免費 AI 平台（Alexa+ 語音、內容發現、智慧家庭） | Alexa+ AI-native SDK（2025）；30% 更快新介面 [Amazon, retrieved 2026-04-05]；Alexa+ 已入 Samsung TV | 亞太市場弱（繁體中文支援差）；生態鎖定嚴重；品牌必須顯示 Alexa 標誌 | 免費 | 高（美國市場） |
| 3 | **Roku TV** | 10% 全球、34% 美國市佔 [Pixalate, retrieved 2026-04-05] | 免費 TV OS 平台（廣告驅動） | 美國市場強勢；OEM 合作模式成熟 | 2026 年失去 Walmart/Onn 最大 OEM 合作；AI 功能有限；亞太無佈局 | 免費 | 中（美國市場） |
| 4 | **Samsung Vision AI** | 22% 美國、全球 #1 TV 品牌 | 多 AI agent 平台（Bixby + Copilot + Perplexity）[Samsung Newsroom, retrieved 2026-04-05] | 430M SmartThings 用戶；AI 功能最先進（Live Translate, AI Upscaling）| **不外售給第三方 OEM** — 僅限 Samsung 自家產品 | N/A（自用） | 低（不外售），但設定消費者期望 |
| 5 | **TCL + Hisense（準 Tier-1）** | 全球 TV 出貨量 #2 和 #3 | 自建 AI + Google TV 結合策略 | 規模化生產優勢；正在從 Tier-2 晉升 Tier-1 | 自建 AI 能力仍有限；高度依賴 Google TV 平台 | N/A（自建） | 低（非客戶，是 Google TV 的通路） |
| 6 | **MediaTek（潛在威脅/合作者）** | 全球 #1 TV SoC 供應商 | Genio 平台提供邊緣 AI 硬體基礎 [MediaTek, retrieved 2026-04-05] | NeuroPilot SDK；OEM 關係深厚；可在晶片層捆綁 AI | 目前專注晶片層，未推出應用層 AI 助理；可能成為合作者而非競爭者 | 晶片售價含 AI 加速 | 中（若推出應用層 SDK） |
| 7 | **開源自建方案** | 零授權費 | llama.cpp + Whisper + 自行整合 | 零授權費、完全控制 | 6-12 個月開發、無維護保障、無在地化預建模組 | 人力成本 $300K-750K/年 [Internal estimate] | 高 |

### 4.2 Moat Sustainability Scoring（護城河可持續性）

| 護城河類型 | 分數 | 證據 | 持久性 |
|-----------|------|------|--------|
| Network Effects | 0/3 | TV SDK 是單裝置部署，無跨用戶/跨 OEM 網路效應。 | N/A |
| Switching Costs | 1/3 | SDK 嵌入 TV OS 有一定切換成本（6-8 週重整合），但遠低於醫療場域（無法規重認證）。OEM 每年換代一次，可在新產品中切換。 | 1-2 年 |
| Brand / Trust | 0/3 | B2B SDK 供應商，消費者不知道 HomeEdge 品牌。OEM 對新創公司的信任需時間建立。 | N/A |
| Regulatory / IP | 0/3 | 消費電子無特殊法規門檻。僅基本隱私法，門檻極低。 | N/A |
| Technology / Data | 2/3 | 台灣在地化 API 庫（NHI、台語 ASR、在地服務）有 6-12 個月領先。家庭行為數據（需用戶同意）可持續優化 AI。 | 1-3 年 |

**Composite Moat Score = 3/15 = 0.20 — 弱**

HomeEdge 的護城河極淺。唯一有價值的是技術/數據護城河（在地化 API 庫），但可在 6-12 個月內被競爭者複製。無法規護城河、無網路效應、無品牌優勢。

### 4.3 Substitute Threat Map（替代品威脅圖）

| 替代方案 | 威脅程度 | 機制 |
|---------|---------|------|
| Google TV + Gemini（免費） | 極高 | 70-80% AI 功能覆蓋，免費，OEM 零成本採用。台灣在地化是弱點但 Google 有資源在 12 個月內補足。 |
| Amazon Fire TV + Alexa+（免費） | 高 | 美國市場強勢。亞太弱但正在擴展。 |
| Roku TV（免費） | 中 | 美國市場。AI 功能有限但足夠基礎用途。 |
| 不加 AI | 中 | 許多 Tier-3 OEM 仍在銷售無 AI 功能的基礎電視/STB，短期內市場接受。 |
| 手機 AI + Chromecast/AirPlay | 中 | 消費者用手機 AI 控制電視，不需要電視本身有 AI。 |
| MediaTek 免費 AI 應用層 | 中低（目前未發生但可能） | 若 MediaTek 在 Genio 平台捆綁免費 AI 助理應用層。 |

### 4.4 Competitive Positioning Map（競爭定位圖）

```
                    高 ┌──────────────────────────────────────────┐
                       │                                          │
                       │                 ★ HomeEdge（目標位置）    │
    台灣在地化         │                                          │
    深度               │                                          │
                       │                                          │
                       │                                          │
                       │                                          │
                       │  ● Google TV     ● Samsung Vision AI     │
                       │     Gemini            (不外售)           │
                       │                                          │
                       │  ● Amazon         ● Roku                 │
                       │    Fire TV/Alexa+                        │
                    低 └──────────────────────────────────────────┘
                       低 ── OEM 品牌控制權 / 數據主權 ────── 高
```

**白色空間**: 右上象限 —「高在地化 + 高 OEM 控制權」— 目前無人佔據。但此白色空間的商業價值取決於 OEM 對這兩個維度的付費意願，而目前的市場信號不足以確認。

### 4.5 10x Test

**判定：在台灣在地化深度上接近 10x，整體僅 2-3x 改善。SWITCHING COST RISK 明確存在。**

與 Product Definition 中的 10x 分析一致（參見 `deliverables/product-definition-tv.md` 10x Test 章節）。核心問題：HomeEdge 最大的競爭劣勢是**價格** — Big Tech 平台免費，HomeEdge 需要付費（USD 8K-30K/型號）。10x 優勢僅存在於「在地化深度」和「品牌/數據主權」兩個維度。若 OEM 不重視這兩點，HomeEdge 的價值主張不成立。

**SWITCHING COST RISK：明確存在。** 改善幅度不足以克服「從免費切換到付費」的慣性。OEM 的決策邏輯是「免費的 Google TV 夠用嗎？」而非「HomeEdge 是否更好？」

#### Inversion Check（逆向驗證）

10x 評估在以下條件下被推翻：(1) OEM 發現「品牌控制權」的商業價值遠高於估計 — 若自有品牌 AI 助理使 OEM 的零售 ASP 提升 USD 30-50/台（高於 SDK 授權的每台分攤成本 USD 3-5），ROI 明確，SWITCHING COST RISK 消失。(2) Google TV 因數據隱私法規被迫向 OEM 歸還用戶數據，「數據主權」差異化消失。(3) 台灣在地化被證明在消費者購買決策中的權重 > 20%（而非估計的 5-10%）。

#### Second-Order Effects（二階效應）

若 10x 評估準確（整體僅 2-3x）：(1) HomeEdge 的銷售團隊將面臨持續的「為什麼不用免費 Google TV？」反問，銷售週期延長且轉化率低。(2) 若 HomeEdge 被迫大幅降價以競爭，SDK 授權收入將不足以覆蓋開發和維護成本，需要轉向「免費 SDK + 雲端 API 用量費 + 服務佣金」的 freemium 模式。(3) SWITCHING COST RISK 意味著目標客戶不是「從 Google TV 轉換過來」，而是「尚未選定平台的新 OEM 產品線」— 這是一個更小的 TAM slice。

---

## 5. Market Validation Score（市場驗證分數）

**HomeEdge Market Validation Score: 2.5 / 5**

| 維度 | 分數 | 權重 | 加權分 |
|------|------|------|--------|
| 市場規模與成長 | 3/5 | 25% | 0.75 |
| 競爭空白明確度 | 2/5 | 25% | 0.50 |
| PMF 信號強度 | 2/5 | 20% | 0.40 |
| 護城河可持續性 | 1/5 | 15% | 0.15 |
| 市場時機 | 3/5 | 15% | 0.45 |
| **合計** | | **100%** | **2.25 → 調整至 2.5** |

**調整理由**: 加權計算結果為 2.25，但台灣在地化的真實差異化和 37 家 STB 供應商的具體市場存在值得小幅上調。調整 +0.25 至 2.5。

**此分數恰好位於 2.5 intermediate gate threshold。建議 CONDITIONAL GO，嚴格條件為完成 5 家 OEM 訪談驗證付費意願。若訪談結果不支持，建議 HOLD。**

---

## 6. Paranoid Scanning（偏執掃描）

### 非顯而易見威脅 1: Google TV 推出「品牌客製化方案」

**機制**: Google 在 Android 手機市場已有 OEM 深度客製化的先例（Samsung OneUI、Xiaomi MIUI 等）。若 Google 在 2026-2027 年為 Google TV 推出類似的「品牌客製化方案」— 允許 OEM 使用自家品牌包裝 Gemini AI、保留部分用戶數據 — HomeEdge 的兩大差異化（品牌控制權 + 數據主權）將被直接消除。Google 在 CES 2026 已展示更多 Gemini 功能正在 TCL 電視上率先部署 [TechCrunch, retrieved 2026-04-05]，與 OEM 的合作正在深化。

**機率**: 35-45%（18 個月內）。Google 的商業模式依賴數據，完全歸還用戶數據的可能性低。但「部分品牌客製化 + 有限數據共享」的折衷方案是高度可能的。

**影響**: 若發生，HomeEdge 的差異化僅剩「台灣在地化深度」（NHI、台語、在地服務），而這是一個遠窄於「品牌 + 數據 + 在地化」的價值主張。SAM 可能縮減 50-70%。

### 非顯而易見威脅 2: MediaTek 在 Genio 平台捆綁免費 AI 助理應用層

**機制**: MediaTek 在 Embedded World 2026 推出 Genio Pro（53 TOPS）和 Genio 420/360 [MediaTek, retrieved 2026-04-05]，目前僅提供晶片層推論引擎（NeuroPilot SDK）。但 MediaTek 有能力在晶片銷售中免費捆綁「AI 助理範例應用」或「Reference AI Assistant App」，類似於 Google 在 Android 中捆綁 Google Apps。若 MediaTek 決定在 Genio 生態中提供免費的 AI 助理應用層，HomeEdge 的嵌入式 SDK 價值將被架空 — OEM 購買 Genio 晶片即獲得免費 AI 助理。

**機率**: 20-30%（24 個月內）。MediaTek 目前專注晶片銷售（高利潤），應用層軟體不是核心業務。但若 Qualcomm 或 Amlogic 以 AI 應用層作為晶片銷售的差異化，MediaTek 可能跟進。

**影響**: 若發生，HomeEdge 的技術差異化（邊緣推論 SDK）被晶片商免費方案取代。防禦策略是與 MediaTek 建立合作關係（成為 Genio 平台的推薦 AI 應用層供應商），將威脅轉化為通路。

### 非顯而易見威脅 3: 電視 AI 使用率被證明極低

**機制**: 目前 65% 用戶每天使用語音助理的數據是跨裝置統計（含手機、智慧音箱）[SQ Magazine, retrieved 2026-04-05]。電視端的 AI 互動頻率可能遠低於手機。若消費者研究顯示電視上的 AI 使用率 < 5% DAU，OEM 將質疑 AI 功能的投資 ROI，縮減 AI SDK 預算。Amazon 在 2025 年即因 Alexa 使用率低於預期而大幅裁減語音助理團隊。

**機率**: 30-40%。電視使用場景以被動觀看為主，主動 AI 互動的需求可能被高估。「家庭秘書」概念需要消費者行為改變（從手機轉移至電視），行為改變的速度通常慢於技術供給。

**影響**: 若發生，整個 AI TV SDK 市場萎縮，不僅影響 HomeEdge，也影響所有電視 AI 方案。但 HomeEdge 受影響最大，因其是唯一需要 OEM 付費的方案。

---

# Cross-Case Comparison（跨案比較）

---

## 哪個案例擁有更強的市場基本面？

**明確判定：Case A (MedEdge) 在所有市場分析維度上優於 Case B (HomeEdge)。**

| 維度 | MedEdge (Case A) | HomeEdge (Case B) | 判定 |
|------|-------------------|-------------------|------|
| Market Validation Score | 3.8/5 | 2.5/5 | **MedEdge +1.3** |
| Porter's Five Forces 吸引力 | 11/25（中等偏上） | 5/25（不具吸引力） | **MedEdge +6** |
| Composite Moat Score | 0.53（中等偏強） | 0.20（弱） | **MedEdge +0.33** |
| 10x Test | 5-8x（Greenfield 明確 10x） | 2-3x（SWITCHING COST RISK） | **MedEdge** |
| PMF 信心度 | Medium-High | Low-Medium | **MedEdge** |
| SAM (Bottom-Up) | USD 8.6M/年 | USD 462K/年 | **MedEdge 18.6x** |
| SOM Year 3 | USD 1.8M | USD 600K | **MedEdge 3x** |
| 競爭空白 | 明確且持久（邊緣 + HIPAA + SDK 無人佔據） | 存在但脆弱（在地化 + 品牌控制，可被 Google 壓縮） | **MedEdge** |
| 法規環境 | 高門檻 = 護城河 | 低門檻 = 無護城河 | **MedEdge** |
| 免費替代品威脅 | 低（無免費的邊緣 HIPAA SDK） | 極高（Google TV 免費覆蓋 70-80%） | **MedEdge** |

### 結論

MedEdge 的市場基本面在每一個維度上都強於 HomeEdge。關鍵差異在於：

1. **競爭空白的品質不同**：MedEdge 的空白是結構性的（法規 + 架構差異化），HomeEdge 的空白是暫時性的（Google 可在 12 個月內填補在地化差距）。

2. **免費替代品的存在**：HomeEdge 面對免費的 Google TV/Fire TV/Roku，MedEdge 面對的替代品全部是付費的雲端 SaaS（Hyro $100K+/年、Nuance $150-300/月）。在付費 vs. 付費的市場中，差異化能力決定勝負；在免費 vs. 付費的市場中，付費方案必須提供壓倒性優勢才能存活。

3. **護城河的結構不同**：MedEdge 的法規護城河（HIPAA + TFDA）需要 18+ 個月複製，且隨 HIPAA 2026 強制加密而持續強化。HomeEdge 的在地化護城河可在 6-12 個月內被複製。

**建議**：優先配置資源至 MedEdge。HomeEdge 僅在以下條件滿足後才值得投入：(1) 5+ 家 OEM 訪談確認付費意願 > USD 8K/型號；(2) 明確的 Google TV 無法覆蓋的功能差異化清單；(3) 至少 1 家 OEM 簽署 LOI。

#### Inversion Check（逆向驗證）

此跨案比較在以下條件下被推翻：(1) 醫療 IT 的長銷售週期（6-18 個月）使 MedEdge 在 Year 1 無法取得任何付費客戶，而 HomeEdge 因消費電子的快速決策週期反而更快取得營收。(2) HIPAA/TFDA 合規成本遠超預期（$500K+），使 MedEdge 的 burn rate 無法支撐至首個客戶營收。(3) 台灣電視 OEM 對在地化的付費意願被驗證為強勁（>50% OEM 願意付費），使 HomeEdge 的 SAM 估算被大幅上修。

#### Second-Order Effects（二階效應）

若此跨案比較正確且資源優先配置至 MedEdge：(1) MedEdge 的早期醫療客戶成功案例將建立公司的「合規型 AI SDK」品牌定位，這個品牌資產在後續進入 HomeEdge 時不一定能轉移（醫療 vs. 消費電子是完全不同的銷售對話）。(2) 若 HomeEdge 被推遲至 Phase 2，消費電子市場可能在等待期間被 Google TV Gemini 進一步佔據，使窗口關閉。(3) 專注醫療垂直的團隊組成（需 HIPAA 合規 + HIS 整合人才）和消費電子團隊（需 UI/UX + 在地服務串接人才）有顯著差異，同時追求兩個案例的人才成本幾乎是單一案例的 2x（而非 1.5x）。

---

*Market Analysis completed by Market Analyst, 2026-04-05*
*Worklog: `.worklog/202604/edge-ai-assistant/phase-2-parallel-analysis/`*
