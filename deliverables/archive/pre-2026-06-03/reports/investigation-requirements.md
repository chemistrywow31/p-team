# Investigation Requirements — Underserved-but-In-Demand Systems Scan

**Owner:** Report Synthesizer (single-agent fallback mode, role-played by Planning Director)
**Date:** 2026-04-25
**Status:** GO for downstream research execution
**Audience:** Executing research team (sibling pipelines: `market-research-survey-corps`, `market-research-team`, `analyst`, `scout`)
**Scope mode:** Expand (per `coordinator-cognitive-patterns.md`, new-idea entry scenario)
**Confidence Level:** Medium-High — methodology is grounded in published frameworks (JTBD/ODI, ROSS, COSS) and named databases; thresholds are first-principles defaults requiring pilot calibration.
**Falsification Condition:** If a pilot pass on this brief produces fewer than 2 candidates passing the triple-filter (Section 4) across 30+ first-pass scans, the filters are too tight and must be relaxed; if it produces more than 15, filters are too loose. Either condition invalidates the current threshold defaults.
**Data Sources:** 17 references in `.worklog/202604/investigation-requirements/phase-2-drafting/references.md` (all retrieved 2026-04-25).

---

## 0. 文件目的（Purpose）

本文件不是市場分析。本文件是**調查需求書（Research Brief）**：定義下游研究團隊（`market-research-survey-corps` / `market-research-team` / `analyst` / `scout`）執行下一階段時必須回答的研究問題、必須使用的方法、必須採集的數據、判定一個候選項目是否值得深挖的閾值、以及交付物的標準格式。

下游團隊讀完本文件後，應能在無需進一步澄清的情況下啟動執行。

---

## 1. Investigation Scope 調查範圍

### 1.1 In-Scope（必須涵蓋）

調查目標：**識別「市場供給不足、但實質需求強烈」、且具備下列至少一項特徵的軟體系統候選項目。**

四個候選軸（每個候選項目須在至少一軸取得高分才能進入深挖）：

| 軸 | 定義 | 主要訊號來源 |
|---|---|---|
| A. 商業價值（Commercial Value） | 12 個月內可達 PMF、可建立可防禦的商業模式、買家付費意願強 | YC RFS / CB Insights State of Venture / Crunchbase 募資紀錄 / a16z 市場地圖 |
| B. 開源適配（OSS Suitability） | 適合以開源核心 + 商業增值（Open Core）模式建構，且具備社群採用動能 | ROSS Index / COSS Index / GitHub trending / Linux Foundation COSS Survey |
| C. 有趣（Interestingness） | 技術上新穎、跨界組合、或解決長期被忽略的痛點 | Hacker News Show HN / Reddit r/SideProject / X 技術討論串 / 學術會議 demo session |
| D. 雙軸交集（Dual-axis） | 同時滿足 A 與 B（最高優先） | 上述全部來源交叉比對 |

地理範圍：全球，但優先附註可在繁中/大中華市場落地的差異化方案（呼應使用者過往專案脈絡，見 `2026-04-19-005/output.md`）。

時間範圍：候選項目所基於的「需求湧現」訊號需在最近 18 個月內可見（即 2024-10 之後）；過早的訊號可能已被既有方案吃下。

### 1.2 Out-of-Scope 必須排除

依 `strategic-thinking-patterns.md` 的 Focus-as-Subtraction 原則，明確列出**本次調查不處理**的項目，每項附排除理由：

| 排除項目 | 排除理由 |
|---|---|
| **純硬體產品（無軟體核心）** | 本團隊與下游皆為軟體導向；硬體判斷需 BoM、製造、供應鏈專業，本流程未配置 |
| **個人服務業（marketplace 除外）** | 規模化路徑依賴勞動力供給而非軟體槓桿，與 OSS 適配度低 |
| **2024-10 之前已完成 A 輪的範疇** | 屬於「已被市場識別」範疇，非本次調查的「市場仍缺乏」目標 |
| **單純 Wrapper of GPT/Claude 的應用** | 護城河訊號弱；FM 廠商隨時可內建（見 §4.4 Paranoid Scan） |
| **加密貨幣交易/投機應用** | 監管風險高、與調查目標的「實質需求」相悖 |
| **成人內容、博弈、武器應用** | 倫理與下游配置邊界 |
| **使用者既有產品優化** | 屬 roadmap 場景；本次設定為 new-idea 場景（見 D1） |

### 1.3 What This Investigation Is NOT（避免誤解）

- **不是**全球市場規模分析。市場規模僅在候選項目通過三濾器後才需估算。
- **不是**競品產品評測。競品調查只到「是否 <5 家獲投競爭者」這個閾值即可。
- **不是**為某個既定產品做的合理化研究。每個候選項目都必須證明自己，沒有任何項目享有起跑優先權。
- **不是**一份學術論文。所有引用必須可被工程師當天驗證（公開 URL + 檢索日）。

---

## 2. Research Questions 研究問題（依優先級排序）

下游研究團隊**必須**回答以下 12 題。題目按優先級排序；前 6 題為核心，後 6 題為深化。

### 2.1 核心題（Q1-Q6，必答）

**Q1. 哪些 software 系統類別在最近 18 個月出現「需求訊號 ↑、供給訊號 →」的剪刀差？**
- 落實方法：交叉比對 §3 列出的訊號來源；按月度繪製 12 個月趨勢線；找出剪刀差最寬的 5-10 個類別。
- 可證偽：若三條獨立訊號線的趨勢方向不一致，剪刀差不成立，類別淘汰。

**Q2. 在 Q1 識別的類別中，哪些子問題（JTBD level）尚未被既有方案涵蓋？**
- 落實方法：對每個類別產出 ≥3 個 JTBD 句式（"當 X 時，我想 Y，以便 Z"）；對每個 JTBD 用 ODI 的 importance × satisfaction 矩陣評分（5 分制）。
- 可證偽：若所有 JTBD 評分 importance < 4 或 satisfaction > 3，該類別不算 underserved。

**Q3. 對每個 underserved JTBD，目前已有的「次優替代」是什麼？該替代的失敗模式是什麼？**
- 落實方法：列出 ≥1 個現存替代（含 manual workaround、Excel、付費服務）；訪談 ≥3 位該 JTBD 的承擔者，蒐集替代方案失敗模式。
- 可證偽：若找不到任何替代，可能是 JTBD 不存在（虛假需求）；若替代方案 NPS > 50 且持續成長，需求已被吃下。

**Q4. 該 JTBD 的需求方付費意願（WTP）能否支撐 12 個月內 PMF？**
- 落實方法：直接訪談 5-10 位需求方，提出三段式定價（免費 / $X / $3X）測試 WTP；對比類別內既有方案的客單價。
- 可證偽：若 ≥60% 受訪者表示「免費才會用」，商業價值軸（A）淘汰；若 ≥40% 願付目標客單價的中位數，商業可行。

**Q5. 該系統適合以 Open Core 模式建構嗎？開源核心邊界 vs. 商業增值邊界該怎麼切？**
- 落實方法：對每個候選項目提出開源/商業切分草案（如：核心引擎開源、企業級 SSO/audit/multi-tenant 收費）；對標 ROSS Top-20 / COSS $100M+ 名單中的相似拆法。
- 可證偽：若無法給出可信切分（核心夠強到吸引採用、商業層夠值錢到可變現），OSS 適配軸（B）淘汰。

**Q6. 在台灣/繁中市場是否有可落地的差異化角度（語言、法規、本地通路）？**
- 落實方法：對每個候選項目提出 1-2 條繁中/台灣專屬切入；若無，明確標註「Y1 不在地化，全球英文先行」。
- 可證偽：若所有候選項目都標註「無在地差異化」，則使用者過往脈絡與本次調查脫鉤，需與使用者確認。

### 2.2 深化題（Q7-Q12，前 5 名候選必答）

**Q7. 該類別的 5 年 TAM/SAM/SOM？採用最新可得（2025 或 2026）公開資料源。**

**Q8. Top 3 直接競爭者的募資、營收、員工數、增長率？**

**Q9. 啟動該系統所需的最小團隊組成、技術棧、初始資本？**

**Q10. Adjacent threat：哪些 foundation-model 廠商或既有平台可能在 12-24 個月內把該功能內建化？**

**Q11. Regulatory threat：歐盟 AI Act / 美國 EO / 中國規範會否在 12-24 個月內限制本類別？**

**Q12. Hardware-shift threat：transformer-optimized ASIC / 邊緣推論硬體是否會改變該類別的成本結構？**

### 2.3 答題交付要求

每題答案必須：
- 引用 ≥3 個獨立來源（含 ≥1 個公開資料庫 + ≥1 個社群訊號 + ≥1 個一手訪談）。
- 標註信心等級（High / Medium / Low），並給出可證偽條件。
- 引用必須含 URL + 檢索日 2026-04-25 或之後（依 `web-search-mandate.md`）。

---

## 3. Methodology 方法論

### 3.1 訊號來源清單（Signal Sources）

**第 1 類 — Curated Leaderboards / Market Maps（策展榜單）**
- Y Combinator Requests for Startups — https://www.ycombinator.com/rfs（最新 Spring 2026 含 10 個項目，含 AI-native PM、AI-native hedge funds、stablecoin、政府 AI 等）
- CB Insights State of Venture — https://www.cbinsights.com/research/report/venture-trends-q1-2026/（依 Mosaic 分數列出最熱類別）
- a16z 市場地圖 — https://a16z.com/state-of-markets/
- Awesome AI Market Maps — https://github.com/joylarkin/Awesome-AI-Market-Maps（400+ 地圖聚合）
- Runa Open Source Startup (ROSS) Index — https://runacap.com/ross-index/ + dataset https://github.com/RunaCapital/ROSS-Index
- $100M+ COSS Index — Google Sheet at https://docs.google.com/spreadsheets/d/17nKMpi_Dh5slCqzLSFBoWMxNvWiwt2R-t4e_l7LPLhU/htmlview

**第 2 類 — Public Community Signals（公開社群訊號）**
- Reddit：r/SaaS, r/Entrepreneur, r/Startup_Ideas, r/sideproject, r/LocalLLaMA, r/MachineLearning, r/devops, r/dataengineering（按候選類別補對應 sub）
- Hacker News：Show HN feed https://news.ycombinator.com/show + Ask HN 每月 hiring 串
- X (Twitter)：技術 KOL 串列
- Discord：類別內活躍社群（如 LangChain, Modal, Anthropic developers）

**第 3 類 — Launch Platforms（產品上架平台）**
- Product Hunt — https://www.producthunt.com/leaderboard/yearly/2026 + monthly leaderboard
- BetaList、Indie Hackers、Smol Launch、ScrollLaunch
- ⚠️ **2026 警示**：PH 訊號偏 AI 工具，需與第 1、2、4 類來源交叉驗證。

**第 4 類 — Deal Databases（投融資資料庫）**
- Crunchbase（公開摘要）、Tracxn、PitchBook 公開摘要、Forkable OSS Top-20 (https://www.forkable.io/p/the-20-hottest-open-source-startups-2e9)、TechCrunch / The Information 公開報導

**第 5 類 — Primary Research（一手研究）**
- 5-10 人質性訪談（每候選項目）— 半結構式，30-45 分鐘
- 短問卷（≥30 人）— 用於 Q4 WTP 驗證
- 既有產品的 G2 / Capterra / Trustpilot 評論挖掘

### 3.2 Search Query Taxonomy（搜尋查詢分類）

執行團隊在第 1、2、3 類來源使用以下查詢模板（將 `{category}` 替換為候選類別關鍵字）：

| 模板 | 用途 |
|---|---|
| `"{category}" "lacking" OR "missing" OR "no good"` | 痛點挖掘 |
| `"{category}" "wish there was" OR "need a tool that"` | 需求宣告 |
| `"{category}" funding round 2026` | 募資訊號 |
| `"{category}" open source alternative` | OSS 替代訊號 |
| `"{category}" review G2` | 既有方案不滿訊號 |
| `"{category}" "Show HN" 2026` | 技術社群驗證 |
| `site:reddit.com "{category}" complaint OR frustrating` | Reddit 抱怨挖掘 |
| `site:github.com {category} stars:>1000 created:>2024-10-01` | OSS 新興項目 |

### 3.3 Filter Pipeline（過濾管線）

**第 1 階段 — Long List 製作（目標 30-50 個候選）**
1. 從第 1 類來源拉取近 12 個月所有新增類別/條目。
2. 從第 2 類來源依 §3.2 查詢模板挖掘高頻抱怨主題。
3. 從第 4 類來源拉取近 18 個月種子/A 輪 < 5 家的類別。
4. 合併、去重、人工歸類為 30-50 個候選類別。

**第 2 階段 — Triple-Filter 三濾器（目標通過 10-15 個）**

每個 Long List 候選必須通過以下**全部**三道濾器：

| 濾器 | 通過條件 |
|---|---|
| **F1. Demand Signal（需求訊號）** | 至少滿足一項：(a) Reddit/HN 上同主題抱怨 ≥3 篇/月持續 6 個月以上、中位 upvote ≥50、附議留言 ≥10/篇；OR (b) YC RFS 直接命中；OR (c) ODI score: importance ≥4、satisfaction ≤2（5 分制）。 |
| **F2. Supply Gap Signal（供給缺口）** | 至少滿足一項：(a) 公開資料庫顯示 <5 家獲投競爭者；OR (b) 該類別在 ROSS Top-20 過去 12 期皆未出現；OR (c) 既有解決方案中位 NPS < 30 或 G2 評分 < 4.0。 |
| **F3. Adoption Readiness（採用就緒度）** | 至少滿足一項：(a) 買家估算 12 個月內可回本；OR (b) 過去 18 個月內有顯著阻擋因素被移除（法規、技術成本、通路）；OR (c) 同類別有 2+ 種能驗證的早期採用者公開報導。 |

通過 = 三道濾器全部 ≥1 項。**未通過淘汰，不進入深挖。**

**第 3 階段 — Deep-Dive（目標 3-5 個 finalists）**
- 對 Triple-Filter 通過的 10-15 個候選，回答 Q7-Q12，產出 §5 的 12 欄 candidate card。
- Top-ranked 3-5 個進入完整 p-team feasibility（後續 run）。

### 3.4 Timebox 時間配額

| 階段 | 每候選時間 | 總時間（30-50 候選） |
|---|---|---|
| Long List 製作 | — | 8-12 小時（單次掃描） |
| Triple-Filter 第一輪 | 90 分鐘桌研 + 30 分鐘訊號驗證 | 60-100 小時（30-50 候選） |
| Deep-Dive | 4-6 小時（含 1-2 場訪談） | 40-90 小時（10-15 候選） |
| Finalists 深寫 | 8-12 小時（含完整訪談 + 競品） | 24-60 小時（3-5 個） |

**總工時上限：250 小時。** 超出代表方法執行偏離；停下來複核。

### 3.5 Inversion Check（反向檢驗）

本方法論若被證偽，會發生以下情境：（1）三條獨立訊號線經常彼此矛盾，剪刀差難以成立——此時表示候選類別本身雜訊太大，調查產出將無法收斂，需縮窄類別範圍至「AI agent infra」「dev tools」「specific industry vertical」之一；（2）所有 Triple-Filter 通過的候選都集中在 AI 工具軸，沒有非 AI 候選——此時表示來源（特別是 PH/HN）有結構性偏誤，需強制納入非 AI 來源（如供應鏈軟體垂直媒體、製造業數位化白皮書）；（3）一手訪談無法在 4 週內找到 5+ 位受訪者——此時 underserved 假設可能正確（市場太薄），但商業可行性同步崩壞。任一情境發生即觸發方法論回查。

### 3.6 Second-Order Effects（二階效應）

若本方法論成功產出 3-5 個 finalists，下列下游效應將顯現：（1）下一輪 p-team 將以 finalists 為目標執行完整 feasibility，工時負擔約 1.5-2 週/finalist——若 finalists 數量超過 5，pipeline 容量會被吃光，必須做 Top-3 截斷；（2）finalists 將形成 "investigation-as-a-service" 的內部範本，後續類似掃描的工時將下降 40-60%（基於模板複用）；（3）若 finalists 多落在 AI agents / dev tools，繁中/台灣在地化角度會被結構性壓縮（這些類別語言敏感度低），使用者過往「繁中差異化」假設可能在後續被迫重新檢視。

---

## 4. Candidate Surfacing Criteria 候選浮現標準

### 4.1 商業價值訊號（Commercial Value Signals）

以下訊號**累積 ≥3 項**才算商業價值高分（5 分制 ≥4）：
- YC RFS 直接命中或同義命中
- 過去 18 個月內同類別有 ≥1 家獲種子輪 ≥$2M USD
- a16z / Bessemer / Sequoia 公開撰文點名
- 既有方案中位客單價 ≥$50/月/座 或 ≥$10K/年/企業
- 買家可量化 ROI（時間節省 ≥1 hr/週、成本下降 ≥10%、營收上升 ≥5%）
- B2B 銷售週期可控制在 ≤90 天（避免企業採購週期吃光現金）

### 4.2 OSS 適配訊號（OSS Suitability Signals）

以下訊號**累積 ≥3 項**才算 OSS 適配高分（5 分制 ≥4）：
- 同類別已有 ROSS Top-20 候選或近 12 期內入榜
- GitHub 中相似新項目 90 天相對 star 增長 ≥30%（過 1k 星之後）
- 該功能屬於開發者每日使用（dev tool / infra / agent runtime）
- 可清楚切出 Open-Core 邊界（核心開源 + 企業級 SSO/audit/SLA 收費）
- 採用者群體有 OSS 偏好（DevOps、SRE、ML engineer、平台團隊）
- License 友善（Apache 2.0 / MIT / BSL 並有 OSI 過渡計畫）

### 4.3 「有趣」訊號（Interestingness Signals）

「有趣」是 tiebreaker，不直接計分。以下任一項可標註為有趣（用於最終排序）：
- 跨界組合（例：硬體仿生 + AI agent）
- 解決 ≥10 年被忽略的痛點
- 採用「反主流」技術選擇且可論證合理
- 創辦人具非典型背景（非 ex-Big Tech / ex-FAANG 的差異化）
- 對既有系統有「逆向重構」的潛力（unbundle / rebundle）

### 4.4 Paranoid Scan：Adjacent / Substitute / Regulatory / Hardware Threats

每個候選項目必須列出 **≥2 個非顯而易見威脅**，含機制與機率估計。提示類別：
- **Foundation-model adjacent 吃掉**：OpenAI / Anthropic / Google 在下一次發版內建該功能（例：ChatGPT 內建 PM 工具殺 "Cursor for PMs"）
- **Substitute 替代**：Excel + 自動化、低代碼平台、現成 SaaS 組合可替代
- **Regulatory 規範**：EU AI Act 條款、US EO、中國數安法可能限制
- **Hardware shift**：transformer ASIC、邊緣推論晶片改變成本結構
- **Distribution shift**：App Store、Mac App Store、Chrome Web Store 政策變化
- **Open Source 替代**：Apache / Linux Foundation 旗下項目可能納入該功能

### 4.5 Inversion Check（反向檢驗）

本浮現標準若失靈，會發生以下情境：（1）累積 ≥3 項的閾值過鬆，30-50 個 Long List 候選有 25+ 項通過——此時閾值需收緊至「累積 ≥4 項」並縮限訊號類型（剔除主觀類訊號如 a16z 撰文）；（2）OSS 適配 6 項訊號中只有 2-3 項在實務中被引用——表示有冗餘訊號（如「採用者群體有 OSS 偏好」過於主觀），需經 5 候選試跑後重整訊號清單；（3）Paranoid scan 列出的威脅事後驗證機率全部 < 5%——表示威脅清單變成形式主義，需強制要求其中至少 1 項 ≥20% 機率才算合格。

### 4.6 Second-Order Effects（二階效應）

採用本浮現標準後，下列下游效應將顯現：（1）AI 工具類候選會因第 1、2、3 類訊號豐富而過度代表，必須在 Triple-Filter 後手動配額（AI ≤60%、dev tool ≤25%、其他垂直 ≥15%）以保持類別多樣性；（2）Paranoid scan 的引入會讓部分商業訊號高分但護城河弱的候選（如 GPT wrapper）被刷掉，整體 finalists 將偏向 infra / data / tooling 而非 application 層——若使用者下游希望偏 application 層，本標準需重新校準；（3）跨界 / 「有趣」候選通常來自非主流訊號源（學術會議 demo、垂直媒體），本標準在第 1 階段 Long List 製作時若僅依第 1 類來源，會結構性低估這類候選——必須在 §3.1 強制納入學術會議與垂直媒體掃描。

---

## 5. Deliverable Structure 交付物結構

### 5.1 候選卡（Candidate Card）— 12 欄固定結構

每個 Triple-Filter 通過的候選必須產出一張卡，欄位如下：

| # | 欄位 | 說明 | 必填 |
|---|---|---|---|
| 1 | Candidate Name | 候選類別/系統的工作名稱 | ✓ |
| 2 | Category Tag | 主分類（AI agent infra / dev tool / industry vertical / consumer / other） | ✓ |
| 3 | One-sentence JTBD | 「當 X 時，我想 Y，以便 Z」 | ✓ |
| 4 | Triple-Filter Result | F1/F2/F3 各列出通過的具體訊號 | ✓ |
| 5 | Commercial Value Score | 1-5 分 + 訊號累積清單 | ✓ |
| 6 | OSS Suitability Score | 1-5 分 + 訊號累積清單 | ✓ |
| 7 | Interestingness Notes | 至多 3 條敘述（非評分） | ✓ |
| 8 | Top 3 Existing Alternatives | 含 NPS / G2 / 客單價 + 失敗模式 | ✓ |
| 9 | WTP Evidence | 訪談數量 + 三段式定價回應分布 | ✓ |
| 10 | Open-Core Split Proposal | 開源邊界 vs. 商業層邊界（一段話） | ✓ if OSS Score ≥3 |
| 11 | Paranoid Threats | ≥2 個非顯威脅 + 機制 + 機率估計 | ✓ |
| 12 | TW/zh-Hant Differentiation | 在地化角度（或註明「無在地差異化」） | ✓ |

### 5.2 Long-List 摘要表

額外提供一張總表（30-50 列），欄位：候選名稱 / 類別 / Triple-Filter Pass-Fail / 主因。未通過的候選需註明刷掉原因，供反查。

### 5.3 Methodology Audit Trail

每張候選卡附引用清單（≥3 個獨立來源 + URL + 檢索日 + 用途）。

### 5.4 Finalist Brief

3-5 個排名最前的候選，每個產出 800-1,500 字 finalist brief，內容含：
- 候選卡完整 12 欄
- Q7-Q12 答案
- 一頁式 Pitch（problem / solution / TAM / moat / first 3 milestones）
- 對下一輪 p-team feasibility 的銜接建議（哪些題目尚未回答，何處投入訪談資源）

### 5.5 Inversion Check（反向檢驗）

本交付物結構若失靈，會發生以下情境：（1）12 欄中有 4+ 欄被研究團隊一致填「N/A」或「無資料」——表示欄位設計與資料可得性不匹配，需刪減；（2）Long-List 摘要表中「未通過原因」欄位 80% 為「資料不足」而非具體訊號失敗——表示第 1 階段 Long List 製作時就資料不足，方法執行斷在前段而非後段；（3）Finalist Brief 各份在「Top 3 alternatives」與「Paranoid threats」高度雷同——表示候選類別重疊，類別歸類需重做。

### 5.6 Second-Order Effects（二階效應）

採用本固定結構後，下列下游效應將顯現：（1）下一輪 p-team feasibility 可直接以 candidate card 為 input.md，省略 Phase 1 intake 的多數工作，整個 pipeline 可壓縮 15-20%；（2）candidate card 將成為跨 finalist 的可比較資產——可量化評估 commercial-vs-OSS 的權衡偏好，使下次掃描的訊號權重得以校準；（3）固定結構亦帶來反效應：若研究團隊機械填欄而不挑戰欄位本身的合理性，會錯過框架未涵蓋的訊號類型（如：地緣政治、生態系結盟、人才稀缺度）——需在 §6 工作流預留「框架外觀察」自由欄位。

---

## 6. Success Criteria 成功判定

執行團隊在以下條件**全部滿足**時可宣告 DONE：

1. Long List 產出 30-50 個候選，每個有 ≥3 來源證據。
2. Triple-Filter 通過 10-15 個候選，每個產出完整 12 欄候選卡。
3. Top 3-5 finalists 產出完整 finalist brief（800-1,500 字）。
4. Methodology audit trail 完整，每處量化敘述附 URL + 檢索日。
5. 至少 5 場一手訪談（跨 ≥2 個 finalist）已完成並摘錄。
6. 工時記錄不超過 250 小時。

任一條件未達 = DONE_WITH_CONCERNS，並列出原因。

### 6.1 信心等級告示

每張候選卡與 finalist brief 必須附信心等級（High / Medium / Low）+ 一句證據基礎 + 可證偽條件，遵循 `analysis-output-standard.md`。

### 6.2 量化敘述紀律

任何數字（市場規模、增長率、客單價、員工數、募資額）必須附 `[來源, URL, retrieved YYYY-MM-DD]`。無法佐證的數字標註 `[UNVERIFIED — source needed]` 並於交付前必須補齊。

---

## 7. Timeline & Effort Estimate 時程與工時估計

| 週次 | 階段 | 主要產出 | 累計工時 |
|---|---|---|---|
| W1 | Long List | 30-50 候選 + 來源紀錄 | 8-12 hr |
| W2-W3 | Triple-Filter | 10-15 通過候選 + 摘要表 | 60-100 hr 累計 |
| W4-W6 | Deep-Dive | 10-15 完整候選卡 | 100-190 hr 累計 |
| W7 | Finalist 篩選與訪談 | 5+ 訪談紀錄 | 130-220 hr 累計 |
| W8 | Finalist Brief 撰寫 | 3-5 finalist brief | 154-280 hr 累計 |

**單一執行人時間：約 7-8 週 part-time（每週 25-35 hr）。**
**雙人團隊：約 4-5 週（建議 1 人主要桌研、1 人主要訪談）。**

---

## 8. Open Questions / Assumptions 開放問題與假設

### 8.1 待使用者確認的關鍵假設

1. **使用者意圖確認**：本文件假設今日 prompt `根據需求規劃 開立出調查需求` 是 2026-04-20-003 prompt（市場較缺乏但有需求的系統）的延續。若意圖為驗證 2026-04-19-005 的 AI 社群 CONDITIONAL GO 五項前提條件，本文件 ≥80% 內容需重寫。
2. **下游消費者**：本文件假設下游為 sibling pipeline（market-research-survey-corps / market-research-team）。若實際下游是別的團隊，欄位結構可能需調整。
3. **地理與語言邊界**：本文件預設全球範圍但鼓勵繁中/台灣差異化。若使用者需求為純全球英文或反之純台灣本地，調整 §1.1 與 Q6。
4. **是否已有偏好類別**：本文件未預設偏好類別。若使用者有明確期待（如「只看 AI agent 賽道」「只看 dev tools」），可在 §1.1 增列強制過濾。

### 8.2 方法論已知盲點

- **第 1 階段 Long List 偏 AI**：依 F3 caveat，PH/HN/Ross 等來源結構性偏 AI；§4.6 已建議手動配額。執行團隊須自我監控。
- **WTP 訪談偏差**：5-10 人訪談對 B2C 是高方差樣本。B2C 候選需擴展至 ≥30 人問卷。
- **OSS 適配 vs. 商業價值的內生衝突**：純 OSS 候選往往商業變現慢；純商業候選往往不適合 OSS。雙軸高分（Dual）候選稀少；不要強求每個 finalist 都是 Dual。

### 8.3 第一原則閾值需校準

下列閾值為首次設定，皆無外部公認標準，必須在 5-10 候選試跑後校準（依 D1, D5 falsification rule）：
- Reddit 抱怨頻率：≥3 篇/月、≥6 個月、median upvote ≥50、附議 ≥10/篇
- ROSS 風格 GitHub 相對 star 增長：≥30% over 90 天（過 1k 星後）
- WTP 通過率：≥40% 受訪者願付目標客單價中位數
- Triple-Filter 通過數：30-50 候選通過 10-15 個（pass rate 25-40%）

### 8.4 與本流程脫鉤的補充建議

- **二階段運用**：本文件交付後若觸發完整 p-team feasibility，建議將候選卡欄位 1-12 直接灌入 Product Strategist 的 Phase-1 intake，省略大部分重複問題。
- **重複可用性**：本流程設計為**可週期重跑**（每季 1 次）。第二次以後可參考前期掃描結果，預期 long-list 工時下降 30-40%。

---

## 9. Pipeline Handoff Notes 流程銜接

### 9.1 給下游研究團隊的指引

讀完本文件，啟動順序：
1. **第 1 週**：依 §3.1 訊號來源 + §3.2 查詢模板，建立 30-50 個候選 Long List（§3.3 第 1 階段）。
2. **第 2-3 週**：應用 §3.3 Triple-Filter，淘汰至 10-15 個候選。
3. **第 4-6 週**：對通過候選回答 Q1-Q6 + 部分 Q7-Q12，產出 §5.1 候選卡。
4. **第 7-8 週**：篩 3-5 finalists，深答 Q7-Q12 + 訪談，產出 §5.4 finalist brief。
5. **完成**：交付物寫至 `deliverables/long-list.md`、`deliverables/candidate-cards.md`、`deliverables/finalists/{name}.md`。

### 9.2 回流到 p-team Feasibility 的觸發條件

任一 finalist 的 commercial+OSS 加總 ≥7（5 分制兩軸合計 10 分）即可觸發完整 p-team feasibility（下一個 `/boss` run）。

### 9.3 工時超支處理

若工時累積超過 250 hr 上限：
- 立即停下，回報目前狀態。
- 給 finalists 數量截到當下完成的最高 3 個。
- 不接受「再給我 50 hr 我就完成」式的滑坡。

---

## 10. References 引用

完整來源清單見 `.worklog/202604/investigation-requirements/phase-2-drafting/references.md`（17 條，全數 retrieved 2026-04-25）。

主要源頭：
- Y Combinator RFS Spring 2026 — https://www.ycombinator.com/rfs
- CB Insights State of Venture Q1'26 — https://www.cbinsights.com/research/report/venture-trends-q1-2026/
- Runa Open Source Startup (ROSS) Index — https://runacap.com/ross-index/
- $100M+ COSS Index — https://docs.google.com/spreadsheets/d/17nKMpi_Dh5slCqzLSFBoWMxNvWiwt2R-t4e_l7LPLhU/htmlview
- Linux Foundation 2026 COSS Survey — https://www.linuxfoundation.org/research/surveys/the-2026-commercial-open-source-software-survey
- Awesome AI Market Maps — https://github.com/joylarkin/Awesome-AI-Market-Maps
- a16z Market Maps — https://a16z.com/state-of-markets/
- Christensen Institute JTBD — https://www.christenseninstitute.org/theory/jobs-to-be-done/
- Strategyn ODI — https://strategyn.com/jobs-to-be-done/
- Asana Gap Analysis — https://asana.com/resources/gap-analysis
- HBS Online "How to Identify an Underserved Need" — https://online.hbs.edu/blog/post/how-to-find-a-need-in-the-market

---

**文件結束。執行團隊有疑義請於 `2026-04-25-003/output.md` 列為開放問題回流。**
