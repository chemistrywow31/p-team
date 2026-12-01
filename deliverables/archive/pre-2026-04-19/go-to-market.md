# Go-to-Market 計畫：MedEdge (Case A) & HomeEdge (Case B) — Edge AI 助理 SDK

---

**Confidence Level（信賴度）**: Medium — GTM 策略建立在已驗證的上游交付物（市場分析、財務模型、產品定義、營運計畫）之上，CAC 基準數據來自多個獨立來源交叉驗證。主要不確定性在於：(1) 醫療 OEM 對 SDK 的實際付費意願未經客戶訪談驗證，所有通路效果預測均為推估；(2) 展會 ROI 和 ABM 轉換率高度依賴執行品質和銷售團隊能力；(3) HomeEdge 的市場時機取決於 Google TV 在地化速度，此變數不可控。

**Falsification Condition（否證條件）**: 若 MedEdge 在 Medical Taiwan 2027 展會後 6 個月內未產生任何 POC 意向書（零轉換），或若 5 家目標 OEM 訪談中 4 家以上明確表示不願為邊緣 AI SDK 支付 $30K+ 授權費，則本 GTM 策略的核心假設（展會 + ABM 通路可觸及並轉換醫療 OEM 客戶）需全面修訂。

**Data Sources（資料來源）**:
- [Data-Mania, CAC Benchmarks for B2B Tech Startups 2026](https://www.data-mania.com/blog/cac-benchmarks-for-b2b-tech-startups-2025/) [retrieved 2026-04-05]
- [First Page Sage, CAC by Channel 2026](https://firstpagesage.com/marketing/cac-by-channel-fc/) [retrieved 2026-04-05]
- [SaaS Hero, LTV:CAC Benchmarks 2026](https://www.saashero.net/strategy/b2b-saas-ltv-cac-benchmarks/) [retrieved 2026-04-05]
- [Proven SaaS, CAC Payback Benchmarks 2026](https://proven-saas.com/benchmarks/cac-payback-benchmarks) [retrieved 2026-04-05]
- [Martal Group, Cost Per Lead by Industry 2026](https://martal.ca/cost-per-lead-by-industry-lb/) [retrieved 2026-04-05]
- [Belkins, B2B Cost Per Lead Benchmarks 2026](https://belkins.io/blog/b2b-cost-per-lead) [retrieved 2026-04-05]
- [SaaS Hero, LinkedIn CPA Benchmarks 2026](https://www.saashero.net/strategy/2026-linkedin-ads-cpa-benchmarks/) [retrieved 2026-04-05]
- [Sagefrog, B2B Healthcare Marketing 2026](https://www.sagefrog.com/blog/b2b-healthcare-marketing-in-2026-how-to-win-longer-sales-cycles/) [retrieved 2026-04-05]
- [Health Launchpad, B2B Healthcare Technology Marketing Playbook](https://healthlaunchpad.com/the-modern-b2b-healthcare-marketing-playbook/) [retrieved 2026-04-05]
- [Genesys Growth, CAC Benchmarks 2026](https://genesysgrowth.com/blog/customer-acquisition-cost-benchmarks-for-marketing-leaders) [retrieved 2026-04-05]
- [Directive, B2B SaaS Marketing Blueprint 2026](https://directiveconsulting.com/blog/blog-b2b-saas-marketing-guide-2026/) [retrieved 2026-04-05]
- [Averi AI, LinkedIn for B2B SaaS 2026](https://www.averi.ai/how-to/linkedin-marketing-for-b2b-saas-the-complete-strategy-guide-for-2026) [retrieved 2026-04-05]
- [The B2B House, LinkedIn Ad Benchmarks 2026](https://www.theb2bhouse.com/linkedin-ad-benchmarks/) [retrieved 2026-04-05]
- [MEDICA Trade Fair, Stand Cost Calculator](https://www.medica-tradefair.com/en/Exhibit/Trade_Fair_Participation/Stand_Cost_Calculator) [retrieved 2026-04-05]
- [TechFinitive, COMPUTEX 2026](https://www.techfinitive.com/events/computex-2026/) [retrieved 2026-04-05]
- Internal: `deliverables/product-definition-healthcare.md`, `deliverables/product-definition-tv.md`, `deliverables/market-analysis.md`, `deliverables/financial-model.md`, `deliverables/operations-plan.md`, `deliverables/technical-feasibility.md`
- 完整引用見 `.worklog/202604/edge-ai-assistant/phase-4-marketing/references.md`

---

## 目錄

1. [Case A: MedEdge GTM 計畫](#case-a-mededge-醫療院所-ai-助理-sdk-gtm-計畫)
2. [Case B: HomeEdge GTM 計畫](#case-b-homeedge-個人電視-ai-助理-sdk-gtm-計畫)
3. [跨案比較與啟動排序建議](#跨案比較與啟動排序建議)

---

# Case A: MedEdge 醫療院所 AI 助理 SDK GTM 計畫

---

## 1. 定位策略（April Dunford 五步框架）

### Step 1: 競爭替代品 — 若 MedEdge 不存在，客戶會使用什麼？

| 替代品 | 類型 | 架構 | 定價 | 核心缺陷 |
|--------|------|------|------|----------|
| Hyro AI | HIPAA-compliant 對話式 AI 平台 | 純雲端 | SaaS 年費 | PHI 離開院所；無嵌入式 SDK；不適合 OEM 白標 |
| Aisera | 企業級 AI 服務台（醫療垂直） | 純雲端 | 年費 $100K+ | 定價超出中型 OEM 預算；無邊緣部署 |
| OpenAI for Healthcare | HIPAA-compliant GPT API | 純雲端 API | 用量計費 | 無嵌入式 SDK；需持續網路連線；通用型非垂直優化 |
| 開源自建（llama.cpp + HIPAA 合規層） | DIY | 邊緣 | 人力成本 $450K+/年 | 需 3-5 名 AI 工程師；合規風險高；無維護保障 |
| 維持現狀（傳統叫號系統） | 傳統 | N/A | 已攤銷 | 無 AI 功能；人力效率低下 |

### Step 2: 獨特屬性 — MedEdge 擁有而替代品缺乏的能力

1. **PHI 本地處理（邊緣推論）**: 所有涉及病患隱私資訊的查詢在裝置本地完成，PHI 不離開院所。現有競爭者全部是雲端架構 [Market Analysis — Competitive Positioning Map]
2. **HIPAA + TFDA 雙重合規內建**: SDK 內含 AES-256 加密、RBAC、審計日誌、BAA 模板、TFDA 審查支援文件。OEM 不需從零建立合規架構
3. **OEM 白標 SDK 模式**: 醫療設備 OEM 可將 AI 助理以自有品牌嵌入 kiosk/終端，非 SaaS 平台的品牌綁架
4. **醫療場域預建模板**: 掛號、排班、候診、衛教、藥物查詢五大場域模板，6 週內可部署
5. **HIS Bridge 系統整合層**: 預建台灣主流 HIS 和 NHI IC 卡驗證的 API 連接器

### Step 3: 價值 — 這些屬性為客戶帶來什麼

- **合規風險歸零**: 邊緣處理 PHI 是 HIPAA 2026 強制加密規則下最簡潔的合規路徑，替代方案（雲端 AI + 加密傳輸）的合規論證更複雜且稽核風險更高
- **時間壓縮**: 6 週部署（含場域模板和 HIS 整合基礎配置），vs. 開源自建的 6-12 個月 + 3-5 名工程師
- **成本結構翻轉**: 一次性 SDK 授權 $30K-80K + 年維護 $6K-20K，vs. Aisera 年費 $100K+ 或自建年薪 $450K+

### Step 4: 目標客戶 — 誰最在意這些價值？

**主要客群 A — 台灣醫療設備 OEM（門診報到機、候診叫號系統、衛教資訊站製造商）**
- 年營收 USD 10-100M
- 產品總監面臨醫院客戶要求 AI 互動功能的壓力
- 公司僅有嵌入式系統工程師，無 AI/NLP 團隊
- 決策者：CTO / 產品總監

**主要客群 B — 台灣連鎖醫療院所 IT 部門（5-20 間診所規模）**
- 需要在現有 kiosk 硬體上加裝 AI 掛號/候診/衛教功能
- 不願將病患資料傳送至第三方雲端
- 決策者：IT 主管 / 院長

**Phase 2 客群 — 美國中型醫療設備製造商、區域型醫療體系 IT 部門**

### Step 5: 市場品類 — 客戶如何歸類 MedEdge？

**新子品類：「HIPAA-Compliant 醫療嵌入式 AI 助理 SDK」**

此品類目前不存在。所有現有方案是「雲端醫療 AI 助理」或「通用嵌入式 AI 框架」。MedEdge 定義一個新子品類：同時滿足（a）邊緣部署、（b）HIPAA 合規、（c）醫療場域專用、（d）OEM SDK 形態的交叉點。

### 定位宣言

**「為缺乏 AI 團隊的醫療設備 OEM 和醫療院所 IT 部門，MedEdge 是 HIPAA-compliant 的醫療嵌入式 AI 助理 SDK，讓 kiosk 和終端裝置在 6 週內擁有 AI 掛號、候診、衛教功能。不同於 Hyro、Aisera 等雲端方案，MedEdge 的邊緣推論確保病患隱私資訊完全不離開裝置。」**

### 訊息框架（Pain → Solution → Proof → CTA）

| 層級 | 內容 |
|------|------|
| **Pain** | 「你的醫療 kiosk 客戶要求 AI 功能，但你的團隊沒有 AI 工程師。雲端 AI 方案讓病患資料離開院所，HIPAA 2026 強制加密後合規成本更高。」 |
| **Solution** | 「MedEdge SDK 在裝置本地處理所有病患資訊。內建 HIPAA 合規模組和醫療場域模板。6 週整合，零 AI 團隊需求。」 |
| **Proof** | 「[POC 客戶名] 在 X 週內完成部署，候診人力節省 Y%，病患自助完成率 Z%。」（待 POC 數據補充） |
| **CTA** | 「預約 30 分鐘技術 demo — 用你的 kiosk 硬體現場演示。」 |

#### Inversion Check（逆向驗證）

此定位策略在以下條件下失效：(1) 若 HIPAA 2026 的執行指南明確表示「加密端到端雲端傳輸即滿足 PHI 保護要求，邊緣處理非必要」，「PHI 不離開裝置」的差異化訊息將從「合規必需」降級為「nice-to-have」，削弱定位核心。(2) 若 Hyro 在 2027 年推出邊緣部署版本（其 $95M 融資提供充足資源），MedEdge 的品類定義將被更有品牌的競爭者佔據。(3) 若台灣醫療 OEM 的實際 AI 功能需求低於預期（<5% 採購決策權重），Pain 層級的訊息將無法引起共鳴。

#### Second-Order Effects（二階效應）

若此定位成功建立「HIPAA-Compliant 醫療嵌入式 AI 助理 SDK」品類：(1) MedEdge 將獲得品類定義者的先發優勢——所有後進者被迫在 MedEdge 定義的品類框架內競爭。但品類教育成本由 MedEdge 承擔，後進者免費搭便車。(2) 成功的品類創建將吸引 VC 和媒體關注，有利於 Series A 融資敘事，但也可能加速 Hyro/Aisera 推出邊緣版本的時程。(3) 「6 週部署」的承諾將設定客戶期望——若實際部署因 HIS 整合複雜性而需 12-16 週，品牌信譽受損。

---

## 2. 通路策略

### 2.1 主要通路（80% 預算配置）

| 通路 | 目標客群 | 預估 CPL | 預估年度成本 | 理由 |
|------|---------|----------|-------------|------|
| **Medical Taiwan 展會** | 台灣醫療設備 OEM / 醫療院所 IT | $840/lead [Martal Group, retrieved 2026-04-05] | $15K-20K/次（攤位+設備+差旅）[Internal estimate] | 每年 6 月台北世貿舉辦，~8,000 訪客中目標客群占比 20-30%。面對面 demo 是唯一能讓 OEM CTO 在 30 分鐘內理解邊緣推論價值的方式。Medical Taiwan 2027 是首次正式展出的目標場次 |
| **ABM 直接外展** | 台灣 ~20 家醫療設備 OEM（逐一命名） | $200-$500/lead [Internal estimate] | $3K-5K/月（ABM 工具+內容製作）[Internal estimate] | 目標客群 <200 家，廣撒式行銷無意義。LinkedIn Sales Navigator + 產業公會名冊鎖定決策者。ABM 交易規模比傳統大 91% [Only B2B, retrieved 2026-04-05] |
| **TAMI 產業公會 + 創辦人網路** | 台灣醫療設備 OEM | $141-$200/referral [First Page Sage, retrieved 2026-04-05] | $5K/年（會費+活動贊助）[Internal estimate] | 台灣醫療器材同業公會（TAMI）年度活動可直接接觸 OEM 決策者。創辦人 14 年 AI/NLP 產業人脈是零成本冷啟動資源 |
| **MEDICA 展會（Phase 2）** | 美國/歐洲醫療設備 OEM | $1,000+/lead [Internal estimate] | $25K-40K/次 [MEDICA, retrieved 2026-04-05] | 全球最大醫療器材展，2026 年 11 月杜塞道夫。Phase 2 美國擴展的關鍵通路。僅在台灣 POC 驗證後投入 |

### 2.2 次要通路（20% 預算配置）

| 通路 | 目標客群 | 類型 | 預估年度成本 | 理由 |
|------|---------|------|-------------|------|
| **技術白皮書 + 法規合規指南** | 醫療 IT 決策者 | 有機 | $8K-12K/年（撰寫+設計）[Internal estimate] | 「HIPAA 2026 邊緣 AI 合規指南」和「醫療 kiosk AI 升級白皮書」建立思想領導力。SEO 對 B2B SaaS ROI 702% [Directive, retrieved 2026-04-05]，但醫療 SDK 搜尋量極低，白皮書的價值在於 ABM 素材而非有機流量 |
| **LinkedIn 內容行銷（創辦人 IP）** | 醫療 IT / AI 社群 | 有機 | $0（創辦人時間）[Internal estimate] | 創辦人每週 2-3 篇 LinkedIn 帖文，分享邊緣醫療 AI 觀點。LinkedIn 為 B2B SaaS 產生 277% 更多 leads [Averi AI, retrieved 2026-04-05]。6 個月持續產出 > $10K/月 LinkedIn 廣告 |
| **醫療 IT 研討會演講** | 醫療院所 IT 主管 | 有機 | $3K-5K/年（差旅）[Internal estimate] | HIMSS（美國）、台灣醫療資訊學會年會等。30 分鐘演講是高信任度的銷售行為 |
| **技術部落格 + GitHub 開源範例** | 技術評估者（OEM 工程師） | 有機 | $2K-4K/年（工程師時間）[Internal estimate] | OEM 的技術決策者會在技術評估階段搜尋 SDK 文件和範例程式碼。GitHub 開源範例降低技術評估門檻 |

### 2.3 明確排除的通路

| 通路 | 排除理由 |
|------|---------|
| Google Ads / SEM | 「邊緣 AI 醫療 SDK」搜尋量接近零——此品類尚不存在。付費搜尋無法觸及不知道自己需要此產品的買家 |
| Facebook / Instagram 廣告 | 醫療 IT 決策者不在社群媒體上發現企業 SDK 供應商 |
| Product-led Growth / Freemium | SDK 授權模式需 POC 驗證和合規審查，自助服務不可能。醫療院所 IT 不會自行下載並部署未驗證的 AI SDK |
| 電話冷撥 | 台灣醫療機構對電銷極度反感，損害品牌 |

#### Inversion Check（逆向驗證）

此通路策略在以下條件下失效：(1) 若 Medical Taiwan 展會的實際訪客品質低於預期——若目標客群（醫療設備 OEM CTO/產品總監）的出席率低於 5%（多數為經銷商和學生），展會 ROI 將遠低於模型。應在 2026 年先以觀展者身份驗證訪客品質。(2) 若 ABM 直接外展的回應率低於 3%（B2B cold outreach 平均 1-5%），20 家 OEM 中僅 0-1 家回應，Pipeline 不足以支撐 Year 1 目標。(3) 若創辦人的產業人脈已過時（14 年職涯中的連結可能已換職位或退休），TAMI 通路的零成本假設不成立。

#### Second-Order Effects（二階效應）

若通路策略按計畫執行：(1) Medical Taiwan 展會的面對面 demo 將產生最高品質的 Pipeline，但也是最高成本的——每場展會 $15K-$20K，若僅轉換 1-2 個有效 lead，CPL 實際為 $7.5K-$20K/lead，遠高於基準估計。(2) ABM 直接外展的成功將快速消耗 20 家台灣 OEM 的 Pipeline——若 Year 1 接觸 15 家，Year 2 新增 Pipeline 僅剩 5 家，強制加速 Phase 2 美國擴展。(3) 技術白皮書和 LinkedIn 內容的長期複利效應將在 Year 2-3 降低 CAC——但前提是 Year 1 有足夠的 POC 數據產出可引用的案例研究。

---

## 3. 啟動計畫

### 3.1 策略選擇：分階段軟啟動（Staged Soft Launch）

**理由**: PMF 未驗證（Market Validation Score 3.8/5）。醫療 IT 採購需要 POC 驗證和同業案例。公開行銷在無參考客戶的情況下浪費預算。4-5 人團隊同時服務超過 3 個 POC 會崩潰。

### 3.2 18 個月 GTM 行事曆

**Phase 0: 技術暖場期（M1-M8）— 建立品類認知**

| 時間點 | 活動 | 負責人 | 預算 |
|--------|------|--------|------|
| M1-M3 | 創辦人啟動 LinkedIn 內容計畫（每週 2-3 篇邊緣醫療 AI 觀點） | 創辦人 | $0 |
| M3 | 發佈第一版白皮書「HIPAA 2026 邊緣 AI 合規指南」 | 創辦人 + 內容外包 | $3K |
| M4 | TAMI 年度活動出席，建立 5-10 家 OEM 初步聯繫 | 創辦人 | $2K |
| M6 | 邊緣推論引擎在 MediaTek Genio 上 demo 完成（技術里程碑） | 工程團隊 | — |
| M6-M8 | ABM 第一波：向 10 家目標 OEM 發送技術白皮書 + demo 影片 + 30 分鐘會議邀請 | 創辦人 | $2K |

**Phase 1: Beta POC 期（M9-M18）— 產品驗證 + 首批客戶**

| 時間點 | 活動 | 預算 |
|--------|------|------|
| M9 | HIPAA 合規模組通過內部安全審查（技術里程碑） | — |
| M12 | 註冊 Medical Taiwan 2027 展會攤位（6 月舉辦，需提前 6 個月規劃） | $5K 訂金 |
| M14 | SDK Beta 交付首家 POC 客戶（技術里程碑） | — |
| M14-M16 | 白手套 POC 支援：每週與 POC 客戶技術同步，收集整合問題和用戶回饋 | $5K（設備+差旅） |
| M16 | 發佈案例研究 v1「[POC 客戶名] 在 X 週內完成 MedEdge 部署」 | $2K |
| M16-M18 | ABM 第二波：向 15 家目標 OEM 發送案例研究 + POC 邀請 | $3K |
| M18 | 首家 POC 轉付費客戶（商業里程碑） | — |
| M18 | 第二家 POC 客戶啟動 | $5K |

**Phase 2: 有限發佈期（M18-M30）— 擴展台灣 + 試探美國**

| 時間點 | 活動 | 預算 |
|--------|------|------|
| M18-M19 | Medical Taiwan 2027 展會展出：現場 demo + 案例研究展示 | $15K-$20K |
| M19-M20 | 展會後續跟進：每位有效 lead 安排 1:1 技術 demo | $3K |
| M20 | 啟動美國市場 BD（遠端/兼職 0.5 FTE） | $7.5K/月 |
| M22-M24 | HIMSS 2028 展會觀展（非展出），驗證美國市場需求 | $8K（差旅） |
| M24 | 目標：累計 5-8 家台灣付費客戶 | — |
| M26-M28 | MEDICA 2027 展會展出（杜塞道夫），開始美國/歐洲 OEM 接觸 | $30K-$40K |
| M30 | 目標：累計 8-12 家客戶（台灣 + 美國初期） | — |

### 3.3 啟動成功標準

| 指標 | M12 | M18 | M24 | M30 |
|------|-----|-----|-----|-----|
| POC 客戶數 | 1 | 2-3 | 3-5 | 5-8 |
| 付費客戶數 | 0 | 1 | 2-4 | 5-8 |
| Pipeline（意向書） | 3-5 | 5-8 | 8-12 | 12-20 |
| 案例研究發佈數 | 0 | 1 | 2-3 | 3-5 |

#### Inversion Check（逆向驗證）

此啟動計畫在以下條件下需重新規劃：(1) 若 M6 的邊緣推論引擎 demo 在 MediaTek Genio 上的推論速度低於 5 tok/s，Phase 0 的技術暖場將缺乏可展示的核心 demo，ABM 外展素材從「技術 demo 影片」退化為「概念簡報」，轉換率大幅下降。(2) 若 Medical Taiwan 2027 的攤位申請被拒（展位有限且優先給硬體供應商），主要展會通路延遲至 2028，Phase 1 的 POC Pipeline 來源需轉向純 ABM 直接外展。(3) 若首家 POC 客戶的 HIS 整合耗時超過預期（12 週 vs. 預期 6-8 週），Phase 1 的整體時程推遲 1-2 個月，M18 的首家轉付費目標延至 M20-M22。

#### Second-Order Effects（二階效應）

若 18 個月啟動計畫按計畫執行：(1) Phase 0 的 LinkedIn 內容和白皮書將在醫療 IT 社群建立「邊緣醫療 AI」的品類認知，此認知一旦建立即成為永久資產——但也教育了潛在競爭者（Hyro、台灣 HIS 供應商）關於此品類的機會。(2) Medical Taiwan 展會的面對面 demo 將在台灣醫療器材圈產生口碑效應——台灣產業圈極小，1 家 OEM CTO 的正面評價可能在 2 週內傳遍整個 TAMI 社群。(3) Phase 2 的美國市場試探（HIMSS 觀展）將產生關鍵的市場情報——若發現美國醫療 IT 買家更偏好 SaaS 模式（而非 SDK 授權），可能需要調整美國市場的商業模式。

---

## 4. CAC 建模

### 4.1 各通路 CAC 估算

| 通路 | 年度投入 | 預估年 Lead 數 | CPL | 轉換率 | CAC | 基準比較 |
|------|---------|---------------|-----|--------|-----|---------|
| Medical Taiwan 展會 | $18K | 15-25 有效 leads | $720-$1,200 | 15-25% | $4,000-$8,000 | 展會 CPL $840 [Martal Group, retrieved 2026-04-05]；醫療器材展轉換率高於一般展會 |
| ABM 直接外展 | $48K（$4K/月 x 12） | 8-12 qualified leads | $4,000-$6,000 | 20-30% | $16,000-$24,000 | B2B enterprise ABM CPL $200-$500 [Internal estimate]；但轉換至 POC 需 3-6 個月 |
| TAMI / 創辦人網路 | $5K | 3-5 warm referrals | $1,000-$1,700 | 30-50% | $2,000-$5,000 | Referral CAC $141-$200 [First Page Sage, retrieved 2026-04-05]；醫療 SDK 需 POC 驗證故轉換成本更高 |
| 技術內容 + LinkedIn | $12K | 5-10 inbound leads | $1,200-$2,400 | 5-10% | $12,000-$48,000 | SEO/Content organic CAC $500-$1,500 [First Page Sage, retrieved 2026-04-05]；但醫療 SDK 搜尋量極低，有機轉換率低端 |
| MEDICA（Phase 2） | $35K | 10-15 leads | $2,300-$3,500 | 10-15% | $16,000-$35,000 | 國際展會成本更高；新創品牌知名度低 |

### 4.2 混合 CAC 計算

| 指標 | Year 1（台灣）| Year 2-3（台灣+美國） | 行業基準 |
|------|-------------|---------------------|---------|
| **混合 CAC** | $25,000-$35,000 | $20,000-$30,000 | B2B enterprise $1,500-$14,772 [Data-Mania, retrieved 2026-04-05]；醫療垂直上端 |
| **CAC 回收期** | 4.5-6.0 個月 | 4.0-5.5 個月 | B2B SaaS 中位 8.6 個月 [Proven SaaS, retrieved 2026-04-05] |
| **LTV（基準情境）** | $139,200 | $139,200 | Enterprise SaaS $300K-$1M+ [SaaS Hero, retrieved 2026-04-05] |
| **LTV:CAC** | 4.0-5.6:1 | 4.6-7.0:1 | 3:1 最低、5:1+ 優秀 [SaaS Hero, retrieved 2026-04-05] |

**MedEdge CAC 結論**: 混合 CAC $30K 高於一般 B2B SaaS，但符合醫療企業級 SDK 的特性（長銷售週期、POC 驗證、合規審查）。LTV:CAC 4.6:1 達到行業優秀水準，因首年 ARPU $81K 遠高於 CAC。CAC 回收期 5.0 個月遠優於 18 個月的企業基準。

### 4.3 Year 1 行銷總預算

| 項目 | 金額 | 說明 |
|------|------|------|
| Medical Taiwan 展會 | $18K | 攤位 + 設備 + 差旅 |
| ABM 工具 + 外展 | $48K | LinkedIn Sales Navigator + 內容製作 + 外展自動化 |
| TAMI + 產業活動 | $5K | 會費 + 活動參與 |
| 技術白皮書 + 內容 | $12K | 2 份白皮書 + 4 份案例研究 + 月度部落格 |
| POC 支援設備 | $15K | Demo 硬體 + 客戶場域設備 |
| **合計** | **$98K** | 占 Year 1 營運支出 $1,200K 的 8.2% |

*行銷支出占營運支出 8.2% 符合早期 B2B SaaS 的 8-15% 基準 [SaaS Capital, https://www.saas-capital.com/blog-posts/spending-benchmarks-for-private-b2b-saas-companies/, retrieved 2026-04-05]*

#### Inversion Check（逆向驗證）

此 CAC 建模在以下條件下失效：(1) 若 POC 客戶要求免費試用 6 個月（醫療 IT 常見），每家 POC 的機會成本（售前工程 x 6 個月 x $15K/月 = $90K）未反映在 CAC 中——加入後 CAC 從 $30K 升至 $120K，LTV:CAC 跌至 1.2:1。(2) 若 Medical Taiwan 展會的有效 lead 數低於 5 家（vs. 預估 15-25 家），展會 CAC 從 $4K-$8K 升至 $18K-$36K。(3) 若 ABM 的年 lead 數低於 5 家（回應率 <3%），ABM 通路的年 CAC 從 $16K-$24K 升至 $48K+，需要增加投入或轉換策略。

#### Second-Order Effects（二階效應）

若 CAC 建模準確：(1) LTV:CAC 4.6:1 在 seed 輪投資人眼中是「值得加碼銷售投資」的信號——但加碼的前提是 SAM 有足夠的客戶池支撐持續獲客。台灣 20 家 OEM 的天花板意味著 Year 2-3 必須進入美國市場以維持 CAC 效率。(2) Year 2-3 的 CAC 將因 POC 案例研究的可用性而下降——首批客戶的成功數據使後續客戶的銷售週期縮短 30-40%。(3) MEDICA 的高 CAC ($16K-$35K) 意味著美國擴展階段的行銷預算需求大幅增加——Series A 融資的一個關鍵用途是覆蓋美國市場的高 CAC。

---

## 5. 定價策略驗證

### 5.1 定價架構

| 營收項目 | 定價 | 計費方式 | 競品對標 |
|----------|------|---------|---------|
| SDK 授權費 | $30K-$80K/裝置型號 | 一次性 | Hyro: SaaS 年費 $100K+；Aisera: $100K+/年；開源自建: $450K+/年人力 |
| 年度維護與合規更新 | SDK 授權費的 18-20% ($6K-$16K) | 年費 | 含法規合規版本更新（HIPAA/TFDA） |
| 雲端 API 用量費 | $0.005-$0.015/次 | 用量 | OpenAI API: $0.003-$0.015/1K tokens |
| HIS 整合專業服務 | $15K-$50K/專案 | 一次性 | 行業標準 HIS 整合專案 $20K-$100K |

### 5.2 價格敏感度評估

| 因素 | 評估 | 依據 |
|------|------|------|
| **替代品價格壓力** | 低 | 無直接競爭者提供邊緣 + HIPAA + SDK 形態。最近的替代品是雲端 SaaS（$100K+/年），MedEdge 的一次性授權在 TCO 上具優勢 |
| **預算對齊** | 中 | 台灣中型 OEM ($10-100M 營收) 的年研發預算估計 3-8% 營收（$300K-$8M）。$55K SDK 授權佔研發預算 0.7-18%，對小型 OEM 偏高 |
| **價值錨定** | 高 | 替代方案成本：自建 AI 團隊 $450K+/年 + HIPAA 合規 $80K-$165K。MedEdge $55K 授權 = 自建成本的 10% |
| **切換成本** | 高 | SDK 嵌入韌體後，切換需重做 HIPAA 認證 + HIS 重對接（6+ 個月），鎖定效應強 |

### 5.3 定價建議

**維持 $30K-$80K 區間，以 $55K 中位數進入 POC 談判。** 理由：

1. LTV:CAC 4.6:1 在 $55K 定價下已達優秀水準，無需降價搶市
2. 合規價值（HIPAA + TFDA）的替代成本 $80K-$165K 為定價提供強錨定
3. 醫療 IT 採購中，過低的定價反而引發「這家公司能撐多久？」的信任疑慮
4. POC 階段可提供 30% 折扣（$38K）作為早期採用者優惠，在合約中約定「案例研究使用權」作為折扣交換

**定價觸發調整條件**: 若前 3 家 POC 中 2 家要求低於 $30K，啟動定價策略重構。

#### Inversion Check（逆向驗證）

此定價策略在以下條件下需調整：(1) 若台灣醫療 OEM 的實際研發預算遠低於估計（<$300K/年），$55K SDK 授權佔預算 18%+ 導致採購被推遲至下一財年。(2) 若開源工具鏈（llama.cpp + HIPAA 合規模板）在 2027 年成熟到 1 名系統工程師即可在 3 個月內完成部署，自建成本從 $450K 降至 $100K，MedEdge 的價值錨定失效。(3) 若 HIPAA 合規成為標準化服務（「HIPAA 合規即服務」），合規模組的溢價從 20-30% 降至 5%。

#### Second-Order Effects（二階效應）

若 $55K 中位定價被市場接受：(1) 高 ARPU 使每家客戶的營收貢獻顯著——但也使 MedEdge 的營收高度集中於少數客戶（Year 1 僅 2 家客戶貢獻 100% 營收），任何一家客戶流失對季度財報影響達 50%。(2) 一次性 SDK 授權模式的隱憂是 Year 2+ 的經常性收入僅 $11.9K/客戶——投資人看 ARR 成長時會發現「真實經常性」遠低於帳面首年營收。(3) $55K 的定價在台灣醫療 IT 圈將被視為「外商級定價」，可能同時建立高端品牌認知和「太貴」的反彈。

---

## 6. 早期客戶獲取戰術

### 6.1 首 10 家客戶獲取計畫

| 序號 | 戰術 | 目標客群 | 預期轉換 | 時程 |
|------|------|---------|---------|------|
| 1 | **創辦人直接拜訪前 5 大台灣醫療設備 OEM CTO** | 客群 A | 2-3 家進入 POC 評估 | M6-M10 |
| 2 | **TAMI 年會專題演講「HIPAA 2026 如何影響台灣醫療 kiosk 出口」** | 客群 A+B | 5-8 家表達興趣 | M8-M10 |
| 3 | **與 MediaTek Genio 業務團隊建立轉介合作** | 客群 A | MediaTek 向 3-5 家 Genio OEM 推薦 | M4-M8 |
| 4 | **Medical Taiwan 2027 展會——現場 live demo 邊緣推論** | 客群 A+B | 15-25 leads，3-5 進入 POC | M18-M19 |
| 5 | **針對台灣 5-20 家診所連鎖體系 IT 主管的 ABM email 序列** | 客群 B | 2-3 家回應 | M12-M16 |

### 6.2 轉換的核心訊息（Pain-first, not feature-first）

- **對 OEM CTO**: 「你的醫院客戶要求 kiosk 有 AI 功能。你可以花 $450K/年養 AI 團隊，或花 $55K 用 MedEdge SDK。而且你不需要處理 HIPAA。」
- **對醫療院所 IT 主管**: 「HIPAA 2026 要求所有 PHI 必須加密。MedEdge 讓 PHI 完全不離開你的裝置——最簡單的合規路徑。」

### 6.3 POC 轉付費的成功標準

| 指標 | 門檻 | 衡量方式 |
|------|------|---------|
| 病患自助完成率 | >80% | POC 場域實際使用數據 |
| AI 掛號成功率 | >90% | 系統日誌 |
| 部署至首次上線時間 | <8 週 | 專案追蹤 |
| HIPAA 合規模組通過客戶 IT 部門審查 | Pass | 書面確認 |

#### Inversion Check（逆向驗證）

此早期獲客計畫在以下條件下失效：(1) 若創辦人缺乏與前 5 大台灣醫療設備 OEM CTO 的直接人脈（14 年經驗可能集中在 NLP/AI 領域而非醫療設備產業），戰術 #1 從「直接拜訪」退化為「冷開發」，轉換率從 40-60% 降至 5-10%。(2) 若 MediaTek Genio 業務團隊認為 MedEdge 的市場規模太小（台灣 ~20 家 OEM）不值得轉介合作，戰術 #3 無效。(3) 若台灣連鎖診所 IT 主管的實際決策權在院長而非 IT 部門，ABM 的目標人物定位錯誤。

#### Second-Order Effects（二階效應）

若前 10 家客戶獲取計畫成功：(1) 前 2-3 家 POC 客戶的成功數據將成為「social proof snowball」——台灣醫療器材圈極小，CTO 之間的非正式交流將自動放大口碑。(2) MediaTek 合作一旦建立，MedEdge 可能被納入 Genio 生態系的官方推薦方案，獲得晶片商的 co-marketing 資源。(3) 但早期客戶的白手套服務模式（每週技術同步）在 5+ 家客戶時不可持續——必須在 Year 1 末建立標準化的客戶成功流程。

---

## 7. 留存機制與成長飛輪

### 7.1 留存機制

| 機制 | 說明 | 預期效果 |
|------|------|---------|
| **合規鎖定** | SDK 的 HIPAA 合規模組一旦通過客戶 IT 部門審查，切換至其他方案需重新審查（6+ 個月） | 年留存率 >90%（基準情境 92%） |
| **HIS 整合深度** | 每家客戶的 HIS 連接器是客製化資產，切換意味著重建整合層 | 切換成本隨整合深度遞增 |
| **合規更新服務** | 年度維護費包含 HIPAA/TFDA 法規更新，停止付費 = 合規過期風險 | 維護費續約率 >85% |
| **臨床使用數據累積** | 裝置使用數據（去識別化）持續優化 AI 模型，使用越久效果越好 | 長期價值累積 |

### 7.2 成長飛輪

```
[POC 成功] → [案例研究發佈] → [同業口碑傳播] → [新 Pipeline]
     ↓                                              ↓
[HIS 連接器累積] → [新客戶整合速度加快] → [部署時間縮短]
     ↓                                              ↓
[臨床數據累積] → [AI 模型持續優化] → [病患體驗提升] → [客戶續約]
```

### 7.3 擴展營收機制

| 機制 | 說明 | 時機 |
|------|------|------|
| **多型號授權** | 同一 OEM 為第二、第三款裝置購買 SDK 授權 | Year 2+ |
| **新場域模板** | 藥物查詢、健康檢查報告、遠端諮詢等進階模板 | Year 2+ |
| **國際擴展轉介** | 台灣 OEM 出口至東南亞/中東時，OEM 客戶的海外部署需求 | Year 3+ |

#### Inversion Check（逆向驗證）

留存機制在以下條件下失效：(1) 若 FHIR 標準化在台灣快速普及（2028 年達 80%+ 醫院），HIS 整合從「客製 API 對接」變成「標準協定連接」，切換成本從 6+ 個月降至 2-4 週，留存率可能從 92% 降至 70-80%。(2) 若 HIPAA 合規被第三方「合規即服務」商品化，合規鎖定效應減弱。(3) 若年維護費率（18%）被客戶視為「過高的保險費」，議價壓力使維護收入低於預期。

#### Second-Order Effects（二階效應）

若留存機制有效運作：(1) 高留存率（>90%）使累計客戶基礎持續成長，年維護和 API 收入的疊加效應在 Year 3-5 成為主要營收來源——但前提是客戶池持續擴大。(2) HIS 連接器的累積將形成「醫療中介軟體」的實質資產——此資產的價值可能超過 AI SDK 本身，改變公司的估值邏輯。(3) 成長飛輪依賴口碑傳播——台灣醫療圈的封閉性既是優勢（口碑快速傳播）也是風險（一個負面案例同樣快速傳播）。

---

# Case B: HomeEdge 個人電視 AI 助理 SDK GTM 計畫

---

> **結構性 GTM 警告**: HomeEdge 的 SAM ($462K/年) 和 LTV:CAC (2.1:1 base) 不支持獨立 GTM 投資。以下 GTM 計畫設計為 MedEdge 基礎設施的增量擴展，而非獨立行銷方案。所有 HomeEdge GTM 活動的增量成本必須低於 $50K/年。

---

## 1. 定位策略（April Dunford 五步框架）

### Step 1: 競爭替代品

| 替代品 | 定價 | 核心缺陷 |
|--------|------|----------|
| Google TV + Gemini for Home | 免費 | OEM 失去品牌控制和用戶數據；在地化深度不足（無台語、無台灣生活服務串接） |
| Amazon Fire TV + Alexa+ | 免費 | 生態鎖定；亞太中文支援弱；品牌必須顯示 Alexa 標誌 |
| Samsung Vision AI / LG ThinQ | 僅限自家 | 不外售給第三方 OEM |
| 開源自建 | 人力成本 | 需 5+ 工程師 6-12 個月；無維護保障 |

### Step 2: 獨特屬性

1. **品牌主權**: OEM 以自有品牌呈現 AI 助理，無 Google/Amazon 標誌要求
2. **用戶數據歸屬**: 用戶行為數據屬於 OEM，非平台所有
3. **台灣在地化深度**: NHI 查詢、台語/客語語音、台灣生活服務串接（高鐵、Uber Eats TW、iCHEF）
4. **無平台鎖定**: OEM 可隨時切換或終止，無生態系依賴

### Step 3: 價值

- **品牌差異化**: OEM 產品在零售展位中以獨特的 AI 助理功能脫穎而出，非 Google TV 千篇一律的界面
- **數據變現潛力**: 用戶觀看偏好、生活作息數據歸 OEM 所有，可用於產品改進和合作夥伴合作
- **在地市場競爭力**: 台語語音辨識和台灣服務串接是 Big Tech 不投資的差異化

### Step 4: 目標客戶

**主要客群 — 台灣 Tier-2/Tier-3 電視 ODM/OEM 和機上盒製造商**
- 年營收 USD 20-200M
- 產品總監面臨買家要求 AI 功能的壓力，但不願被 Google TV 平台鎖定
- 決策者：產品總監 / CTO

### Step 5: 市場品類

**現有子品類重新定位：「OEM 品牌專屬的在地化家庭 AI 管家 SDK」**

此品類在「電視 AI 助理」的現有品類中，以「品牌專屬 + 在地化」切出子品類。非創建全新品類（品類教育成本太高），而是在「智慧電視 AI」品類中強調差異化定位。

### 定位宣言

**「為不願被 Google TV 平台鎖定的 Tier-2/Tier-3 電視和機上盒製造商，HomeEdge 是品牌專屬的在地化家庭 AI 管家 SDK，讓產品在 4 週內擁有深度串接台灣生活服務的 AI 助理。不同於 Google TV 和 Fire TV，HomeEdge 讓 OEM 保留品牌控制權和用戶數據主權。」**

### 訊息框架（Pain → Solution → Proof → CTA）

| 層級 | 內容 |
|------|------|
| **Pain** | 「你的買家要求 AI 功能，但 Google TV 讓你的品牌消失。用戶數據歸 Google，你連用戶看了什麼都不知道。」 |
| **Solution** | 「HomeEdge SDK 讓你的電視以自有品牌呈現 AI 管家。台語語音辨識、台灣高鐵訂票、NHI 查詢——Google 不做的在地化，我們做。」 |
| **Proof** | 「[POC OEM 名] 的 AI 電視在 [通路] 銷量提升 X%，用戶日均語音互動 Y 次。」（待 POC 數據補充） |
| **CTA** | 「預約 Computex 現場 demo——用你的機上盒硬體即時體驗。」 |

#### Inversion Check（逆向驗證）

此定位在以下條件下失效：(1) 若 Google TV 在 2027 年推出「OEM 品牌化方案」（允許 OEM 保留品牌和部分用戶數據），HomeEdge 的核心差異化「品牌主權 + 數據歸屬」被直接消除。(2) 若 Tier-2/Tier-3 OEM 的終端買家不在意 AI 功能（價格和面板品質仍是唯一決策因素），Pain 層級的訊息無效。(3) 若「在地化家庭 AI 管家」概念需要 18+ 個月的市場教育才能被 OEM 理解，品類定位的教育成本超過 HomeEdge 的行銷預算。

#### Second-Order Effects（二階效應）

若定位成功建立「OEM 品牌專屬 AI 管家」概念：(1) 此概念一旦被驗證，Google/Amazon 可能加速推出 OEM 友善的品牌化方案——HomeEdge 承擔市場教育成本，Big Tech 收割成果。(2) 成功的台灣在地化將建立「在地化 AI 管家」的模板——但每進入新市場（日本、泰國）需重建在地服務串接，無法線性擴展。(3) OEM 一旦依賴 HomeEdge 的在地化服務，任何第三方 API 中斷（如 NHI API 改版）都直接影響 OEM 產品體驗，供應鏈風險由 HomeEdge 承擔。

---

## 2. 通路策略

| 通路 | 目標客群 | 預估 CPL | 年度增量成本 | 理由 |
|------|---------|----------|-------------|------|
| **Computex 展會（與 MedEdge 共用攤位）** | 台灣 TV/STB OEM | $1,000-$2,000 | $8K 增量（共用攤位基礎設施）[Internal estimate] | Computex 是台灣消費電子 OEM 的必參展會，1,500+ 展商 [TechFinitive, retrieved 2026-04-05]。共用 MedEdge 攤位的邊緣推論 demo 硬體，僅需替換 UI 皮膚和場景內容 |
| **MediaTek Genio 生態系推薦** | Genio 平台 OEM | $500-$1,000 | $3K（技術文件+認證費）[Internal estimate] | MediaTek Genio OEM 客戶即 HomeEdge 目標客戶。晶片商推薦是消費電子 SDK 的最高信任度通路 |
| **TEEMA 公會 + 產業活動** | 台灣電子電機 OEM | $300-$800 | $3K [Internal estimate] | 台灣電子電機同業公會，會員涵蓋目標 OEM |
| **技術部落格 + GitHub 範例** | OEM 技術評估者 | $500-$1,500 | $2K 增量 [Internal estimate] | 共用 MedEdge 的技術內容平台，新增消費電子垂直的 SDK 範例和文件 |
| **IPTV World Forum（Phase 2）** | 全球 STB/IPTV OEM | $1,500-$3,000 | $15K [Internal estimate] | Phase 2 國際擴展通路，需 POC 驗證後投入 |

**HomeEdge Year 1 增量行銷預算: $16K**（共用 MedEdge 基礎設施）

#### Inversion Check（逆向驗證）

此通路策略在以下條件下失效：(1) 若 Computex 共用攤位的訪客主要是晶片商和零組件供應商（非電視/STB OEM 產品決策者），展會 ROI 極低。(2) 若 MediaTek Genio 生態系的合作門檻要求新創公司有 $1M+ ARR 或 5+ 家已部署客戶，HomeEdge 無法在 Year 1 進入生態系。(3) 若台灣 TV/STB OEM 的數量比預估少（<10 家有 AI 升級需求），所有通路的 addressable leads 不足以維持 Pipeline。

#### Second-Order Effects（二階效應）

若通路策略執行成功：(1) Computex 展會的消費電子 demo 可能意外吸引非目標產業的 OEM（如電梯螢幕、零售 POS、飯店 kiosk），擴展 SDK 的應用場景——但也分散團隊注意力。(2) MediaTek 合作一旦建立，可能被要求支援 Genio 所有 SoC 平台（非僅目標的 1-2 款），增加工程維護負擔。(3) TEEMA 公會的人脈網路同時觸及電視 OEM 和其他消費電子 OEM，可能產生計畫外的 cross-sell 機會。

---

## 3. 啟動計畫

### 3.1 策略選擇：MedEdge 附帶的增量軟啟動

HomeEdge 的啟動完全依附在 MedEdge 的 GTM 基礎設施之上。不獨立啟動。

### 3.2 18 個月 GTM 行事曆（以 MedEdge M1 為起始點）

| 時間點 | HomeEdge 活動 | 依賴 |
|--------|-------------|------|
| M4-M6 | 在 MedEdge LinkedIn 內容中穿插 1-2 篇「邊緣 AI 在消費電子的應用」觀點文 | MedEdge 內容平台 |
| M12-M14 | MedEdge 核心穩定後，啟動 HomeEdge 垂直模組開發（Matter Bridge + 在地服務 + Studio） | MedEdge MVP 完成 |
| M16-M18 | Computex 2027 展會：在 MedEdge 攤位增設 HomeEdge demo（電視/STB 邊緣推論） | MedEdge 展會基礎設施 |
| M18-M20 | Computex 展會後跟進，向 3-5 家有興趣的 OEM 發送 POC 邀請 | Computex leads |
| M20-M22 | 首家 HomeEdge POC 客戶啟動 | HomeEdge SDK Beta 完成 |
| M24 | 首家 POC 轉付費（若成功） | POC 驗證 |
| M24-M30 | ABM 向台灣 15 家 TV/STB OEM 外展（共用 MedEdge ABM 工具） | 案例研究 |

### 3.3 啟動成功標準

| 指標 | M18 | M24 | M30 |
|------|-----|-----|-----|
| POC 意向 | 2-3 | 3-5 | 5-8 |
| 付費客戶 | 0 | 1-2 | 2-4 |
| HOLD → GO 轉換條件 | 5 家 OEM 訪談中 3+ 家願意付費 | 首家 POC 成功 | LTV:CAC > 3:1 驗證 |

#### Inversion Check（逆向驗證）

此啟動計畫在以下條件下需終止：(1) 若 5 家 OEM 訪談中 4+ 家明確表示不願付費（選擇免費 Google TV），HomeEdge 的 HOLD 判定應升級為 KILL。(2) 若 MedEdge 核心在 M14 仍未穩定（技術延遲），HomeEdge 的垂直模組開發延至 M18+，Computex 2027 展會無 demo 可展示。(3) 若 Google TV 在 2027 年前推出台灣在地化深度功能（台語 ASR + 台灣服務串接），HomeEdge 的差異化基礎消失。

#### Second-Order Effects（二階效應）

若 HomeEdge 增量啟動成功（M24 取得首家付費客戶）：(1) 此成功驗證 MedEdge SDK 核心的跨垂直可移植性——這對 Series A 融資敘事有重大加分（「平台型公司」vs.「單一垂直公司」估值倍數差異 2-3x）。(2) 但消費電子 OEM 的快速迭代週期（12-18 個月）將要求 SDK 年度大版本升級，持續消耗工程資源。(3) HomeEdge 的在地服務串接一旦建立，可能產生新的營收模式（交易佣金），但此模式需要完全不同的營運能力（合作夥伴管理、數據分析）。

---

## 4. CAC 建模

### 4.1 各通路 CAC 估算

| 通路 | 年度增量投入 | 預估年 Lead 數 | 轉換率 | CAC |
|------|-------------|---------------|--------|-----|
| Computex 展會（增量） | $8K | 5-10 leads | 10-20% | $4,000-$16,000 |
| MediaTek 推薦 | $3K | 2-3 leads | 20-30% | $5,000-$7,500 |
| TEEMA + 直接外展 | $3K | 3-5 leads | 10-15% | $4,000-$10,000 |
| 技術內容（增量） | $2K | 1-2 leads | 5-10% | $10,000-$40,000 |

### 4.2 混合 CAC 與 LTV 對比

| 指標 | HomeEdge 增量模式 | HomeEdge 獨立模式 | 行業基準 |
|------|-------------------|-------------------|---------|
| **混合 CAC** | $8,000-$15,000 | $18,000-$25,000 [Financial Model] | B2B enterprise $1,500-$14,772 [Data-Mania, retrieved 2026-04-05] |
| **LTV（基準）** | $37,600 | $37,600 | SMB SaaS $15K-$40K [SaaS Hero, retrieved 2026-04-05] |
| **LTV:CAC** | 2.5-4.7:1 | 1.5-2.1:1 | 3:1 最低 [SaaS Hero, retrieved 2026-04-05] |
| **CAC 回收期** | 8-13 個月 | 13-36 個月 | <18 個月 [Proven SaaS, retrieved 2026-04-05] |

**HomeEdge CAC 結論**: 增量模式下 LTV:CAC 可達 2.5-4.7:1，最佳情境超過 3:1 最低門檻。獨立模式下 LTV:CAC 1.5-2.1:1 不可接受。增量模式是 HomeEdge 唯一具備財務合理性的 GTM 路徑。

#### Inversion Check（逆向驗證）

此 CAC 建模在以下條件下過於樂觀：(1) 增量模式假設 MedEdge 已覆蓋固定成本（攤位、ABM 工具、內容平台），但若 MedEdge 的 GTM 活動延遲或取消（如 Medical Taiwan 參展取消），HomeEdge 失去共用基礎設施，CAC 從增量模式退回獨立模式。(2) 若 OEM 的 SDK 授權定價被壓至 $10K 以下（「Google TV 免費，你收 $18K？」），LTV 下降 44%，增量模式的 LTV:CAC 跌至 1.4-2.6:1。(3) 若 Computex 展會 leads 全部是低意願的「看看再說」型，實際轉換率 <5%，展會 CAC 從 $4K-$16K 升至 $80K+。

#### Second-Order Effects（二階效應）

若增量 CAC 模式可行（LTV:CAC 2.5-4.7:1）：(1) 此模式證明共用核心 SDK 的「平台策略」財務可行——每進入新垂直的增量 CAC 遠低於獨立 GTM。但每個新垂直仍需在地化投資，增量成本不趨近零。(2) HomeEdge 的低 ARPU ($19.5K 首年) 意味著即使 CAC 可控，每家客戶對公司營收的貢獻有限——Volume 成長（更多客戶數）比 Value 成長（更高 ARPU）更重要。(3) 消費電子 OEM 的 15% 年流失率意味著每年需新增 2-3 家客戶僅為維持現有基礎——成長需要在此之上額外新增客戶。

---

## 5. 定價策略驗證

### 5.1 定價架構

| 營收項目 | 現有定價 | 建議調整 | 理由 |
|----------|---------|---------|------|
| SDK 授權費 | $8K-$30K/型號 | 調降至 **$5K-$15K/型號** | 與免費 Google TV 競爭，必須降低前期門檻 |
| 年度維護費 | SDK 的 15-20% | 維持 15-20% | 標準做法 |
| 雲端 API 用量費 | $0.001-$0.008/次 | 維持 | 消費電子場景用量高，此為長期營收來源 |
| 在地服務佣金 | 交易分成 | **提升至主要營收目標** | 轉向 B2B2C 平台模式：SDK 低價入場，服務佣金建立經常性收入 |

### 5.2 定價建議

**降低 SDK 授權至 $5K-$15K，將營收重心轉向 API 用量和服務佣金。** 理由：

1. Google TV 免費是不可忽視的價格錨——$18K SDK 對利潤率 3-8% 的消費電子 OEM 構成顯著負擔
2. 低 SDK 入場價 + 高 API 用量收入的模式更適合消費電子的快速迭代週期
3. 在地服務佣金的長期潛力（每台裝置每年 $2-$5 的服務佣金）在裝機量擴大後可超過 SDK 授權收入
4. 此定價調整使首年 ARPU 從 $19.5K 降至 $12K-$18K，但經常性收入佔比從 29% 提升至 40-50%

#### Inversion Check（逆向驗證）

此定價調整在以下條件下不成立：(1) 若在地服務佣金無法啟動（第三方 API 合作夥伴不願分潤），主要營收仍停在 SDK 授權——降價後 LTV 下降但佣金收入不補上，單位經濟惡化。(2) 若 OEM 對「低價 SDK + 後續用量收費」模式不信任（「會不會越用越貴？」），反而阻礙簽約。(3) 若競爭者（MediaTek 自有方案、開源社群）推出免費 AI 助理框架，$5K 仍然太貴。

#### Second-Order Effects（二階效應）

若定價調整成功（低 SDK + 高佣金）：(1) 商業模式從「B2B SDK 授權」轉向「B2B2C 平台」——組織能力需求從 SDK 銷售轉向合作夥伴管理和數據分析，人才需求完全不同。(2) 服務佣金的收入規模取決於裝機量和用戶使用頻率——這將 HomeEdge 的命運與 OEM 的終端銷售表現綁定，風險外部化。(3) 低 SDK 定價降低了 OEM 的採用門檻，可能加速客戶數成長——但每家客戶的利潤貢獻也降低，需要更多客戶才能達到損益兩平。

---

# 跨案比較與啟動排序建議

---

## 1. GTM 核心指標對照

| 指標 | MedEdge (Case A) | HomeEdge (Case B) | 差異倍數 |
|------|-------------------|-------------------|---------|
| SAM | $8.6M/年 | $462K/年 | 18.6x |
| 混合 CAC（基準） | $30,000 | $12,000（增量模式） | 2.5x |
| LTV | $139,200 | $37,600 | 3.7x |
| LTV:CAC | 4.6:1 | 2.5-4.7:1（增量）| 接近（增量模式下） |
| CAC 回收期 | 5.0 個月 | 8-13 個月 | 1.6-2.6x |
| Year 1 行銷預算 | $98K | $16K（增量） | 6.1x |
| 年度損益兩平時間 | M36-42 | 未達（Base） | MedEdge 可達 |
| 市場驗證分數 | 3.8/5 (CONDITIONAL GO) | 2.5/5 (HOLD) | 1.5x |
| 護城河強度 | 8/15 | 3/15 | 2.7x |
| 主要通路 | 展會+ABM+轉介 | 展會+晶片商推薦（增量） | — |
| 定位核心 | 法規合規差異化 | 品牌主權+在地化 | — |
| 競爭者免費替代品 | 無（邊緣部署無免費方案） | 有（Google TV/Fire TV） | MedEdge 優勢 |

## 2. 啟動排序建議

**立場：MedEdge 先行 18 個月，HomeEdge 在 MedEdge POC 驗證後以增量模式啟動。**

### 排序邏輯

```
M1-M14:  MedEdge 100% — MVP 開發 + GTM Phase 0 暖場
M14-M18: MedEdge 90% + HomeEdge 10% — MedEdge POC + HomeEdge 模組開發啟動
M18-M24: MedEdge 70% + HomeEdge 30% — MedEdge 擴展 + HomeEdge Computex + 首 POC
M24-M30: MedEdge 60% + HomeEdge 25% + 美國 15% — 雙線營運 + 美國試探
```

### 理由

1. **MedEdge 的 LTV:CAC (4.6:1) 遠優於 HomeEdge (2.1:1 獨立)**——每投入 MedEdge 的 $1 行銷預算回報是 HomeEdge 獨立模式的 2.2 倍
2. **MedEdge 無免費替代品**——邊緣部署的 HIPAA-compliant SDK 市場空白明確。HomeEdge 正面對抗 Google TV 免費方案，GTM 難度指數級更高
3. **MedEdge 核心完成後，HomeEdge 增量 CAC 降至可接受範圍**——共用基礎設施使 HomeEdge 的 LTV:CAC 從 2.1:1 改善至 2.5-4.7:1
4. **HIPAA 2026 的合規窗口不可重複**——2026-2028 年是醫療 IT 安全升級的最佳搭便車時機。延遲 MedEdge 以分散資源到 HomeEdge = 錯過此窗口
5. **HomeEdge 的 HOLD 判定本身即表示市場時機不確定**——在不確定性高的市場投入 GTM 資源不如在確定性較高的 MedEdge 市場加碼

### HomeEdge 從 HOLD 升級至 GO 的條件

| 條件 | 驗證方式 | 時間點 |
|------|---------|--------|
| 5 家 OEM 訪談中 3+ 家願意付費 $8K+ | 結構化訪談 + LOI | M16-M20 |
| Google TV 2027 未推出台灣在地化深度功能 | 市場監測 | M18 評估 |
| MedEdge 核心穩定，HomeEdge 可在 7 個月內完成垂直模組 | 技術評估 | M14 |
| HomeEdge POC 增量成本 < $25K/客戶 | 財務追蹤 | M20-M24 |

#### Inversion Check（逆向驗證）

此啟動排序在以下條件下需翻轉（HomeEdge 優先或兩案同步啟動）：(1) 若 MedEdge 的前 2 家台灣 OEM 訪談回饋明確負面（「邊緣 AI SDK 不在我們的採購清單上」），同時 HomeEdge 的 Computex 接觸意外正面（3+ 家 OEM 主動詢價），資源應向 HomeEdge 傾斜。此情境的機率估計 10-15%。(2) 若投資人明確要求「平台故事」（跨垂直 SDK）而非「垂直故事」（醫療 AI），HomeEdge 的早期投入在融資敘事上有價值——但此價值無法量化為 CAC 或 LTV。(3) 若 HIPAA 2026 安全規則的實施被政治原因推遲至 2028+，MedEdge 的時間敏感性降低，HomeEdge 的相對吸引力提升。

#### Second-Order Effects（二階效應）

若 MedEdge 先行排序被執行：(1) MedEdge 的成功將定義公司品牌為「醫療 AI 公司」——進入消費電子市場時可能面對「你們是做醫療的，為什麼做電視？」的認知障礙。品牌敘事需要在 Series A 前準備「邊緣 AI 平台公司」的上位概念。(2) 18 個月的 MedEdge 專注期意味著團隊累積的全部是醫療 IT 知識——轉向消費電子時的學習曲線成本未反映在 HomeEdge 的增量成本估算中。(3) 若 MedEdge 在 M18 取得 2+ 家付費客戶，創辦人面臨「繼續深耕醫療（更安全）vs. 啟動 HomeEdge（更有平台想像力）」的策略抉擇——此決策的正確答案取決於融資需求和投資人期望，非純粹的財務計算。

---

## 3. 12 個月成長模型（MedEdge 基準情境）

### 3.1 假設

- MVP 完成：M14
- 首家 POC 啟動：M14
- 銷售週期：10-12 個月（POC 3 個月 + 評估 3 個月 + 採購 4-6 個月）
- 年客戶流失率：8%
- ARPU：首年 $81K（SDK $55K + HIS $25K + API $1K），後續年 $11.9K

### 3.2 MedEdge 月度成長模型（M1-M18）

| 月份 | 活動 | Pipeline | POC 客戶 | 付費客戶 | 月營收 | 累計營收 |
|------|------|---------|---------|---------|--------|---------|
| M1-M6 | 內容暖場 + TAMI 接觸 | 5-8 leads | 0 | 0 | $0 | $0 |
| M7-M8 | ABM 第一波外展 | 8-12 leads | 0 | 0 | $0 | $0 |
| M9-M12 | ABM 跟進 + POC 準備 | 10-15 leads | 0 | 0 | $0 | $0 |
| M13-M14 | SDK Beta + 首家 POC | 10-15 | 1 | 0 | $0 | $0 |
| M15-M16 | POC 驗證 + 第二家 POC | 12-18 | 2 | 0 | $5K (POC 費) | $5K |
| M17-M18 | 首家轉付費 + Medical Taiwan | 15-25 | 2-3 | 1 | $27K | $32K |

### 3.3 MedEdge 月度成長模型（M19-M30）

| 月份 | Pipeline | POC | 付費 | 月營收 | 累計營收 |
|------|---------|-----|------|--------|---------|
| M19-M20 | 20-30 | 3-4 | 1-2 | $15K | $62K |
| M21-M24 | 25-35 | 4-5 | 2-4 | $18K-$25K | $134K-$162K |
| M25-M28 | 30-40 | 3-5 | 4-6 | $25K-$35K | $234K-$302K |
| M29-M30 | 35-45 | 3-5 | 5-8 | $30K-$40K | $294K-$382K |

*月營收包含新客戶 SDK 授權（一次性，分月認列）+ 存量客戶維護費 + API 用量費*

### 3.4 有機 vs. 付費通路拆分

| 通路類型 | Year 1 佔比 | Year 2 佔比 | Year 3 佔比 |
|----------|------------|------------|------------|
| **有機**（LinkedIn 內容、TAMI 轉介、技術白皮書、口碑） | 60% | 55% | 50% |
| **付費**（展會、ABM 工具、MEDICA） | 40% | 45% | 50% |

*Year 1 有機佔比高因創辦人網路和 TAMI 的零/低成本觸及。Year 2-3 付費佔比增加因美國市場擴展需要展會和 ABM 投入。*

#### Inversion Check（逆向驗證）

此成長模型在以下條件下需向下修正：(1) 若 MVP 延至 M20（悲觀技術估算），所有 Pipeline 和營收時間表延後 6 個月，M30 累計營收僅 $50K-$100K。(2) 若 Medical Taiwan 2027 的展會 ROI 為零（無有效轉換），Year 2 的 Pipeline 來源僅剩 ABM 和轉介，新客速度下降 30-40%。(3) 若首家 POC 因 HIS 整合問題失敗（bug、延遲、體驗不達標），口碑效應反轉為負面，Year 2 Pipeline 品質惡化。

#### Second-Order Effects（二階效應）

若成長模型按計畫執行（M30 累計 5-8 家付費客戶）：(1) 5-8 家台灣客戶意味著市場滲透率達 25-40%（台灣 ~20 家 OEM），Year 3+ 的台灣新客增長將顯著放緩，強制加速美國擴展。(2) 累計營收 $300K-$380K 在 M30 時距 $1M ARR（Series A 典型門檻）仍有差距——需要在 M30-M42 加速至 $50K+ 月營收才能達到 Series A 水準。(3) 月營收的波動性極高（單一 SDK 授權 $55K 佔月營收 50%+），投資人評估時需看年化而非月度數字。

---

*本 GTM 計畫由 Marketing Strategist 基於上游 Product Strategist、Market Analyst、Financial Analyst、Operations Planner、Technical Architect 交付物編製。完整分析日誌見 `.worklog/202604/edge-ai-assistant/phase-4-marketing/`。*
