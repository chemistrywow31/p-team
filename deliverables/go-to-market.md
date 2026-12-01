# Go-to-Market 計畫：中興客運 AI 轉型陪跑案（Go-to-Market Plan）

> P-Team 管線第四棒（GTM + Roadmap 並行組）產出。本文件規劃的「市場進入（go-to-market）」= **對單一已命名客戶（中興客運）的一年期 AI 轉型陪跑服務之提案、定位、銷售與定價防禦策略**，外加 POC 達標後可重複的「年約維運訂閱」擴張動作（post-POC expansion motion）。
> 本案**不是多客戶行銷漏斗（multi-customer GTM funnel）**——SOM Year 1 = 1 案（market-analysis §1.2）。任何「漏斗 / 月新增用戶」框架皆不適用；本文件以**單一企業大客戶長週期追擊（single-account enterprise pursuit）**為框架，12 個月模型以「銷售週期里程碑 + 維運經常性收入」呈現，非用戶數成長表。
> 「客戶（Customer）」= 甲方中興客運的營運 / 財務 / IT 採購決策層（B2B 採購決策者），非搭車乘客。
> 本文件不變更上游結論（product-definition / market-analysis / financial-model / operations-plan），僅在 GTM 範圍內深化。所有量化主張以保守值為頭條，草案 v1.0 樂觀值並列對照（D3）。

---

## 文件中繼資料（Analysis Output Standard）

| 欄位 | 內容 |
|---|---|
| **框架變體（Framework variant，已確認）** | **go-to-market 技能之「單一大客戶 B2B 企業銷售」變體**（非消費級 / 非多客戶 SaaS 漏斗）。分類綁定確認：產品型態 = service（service-dominant hybrid B2B）；市場階段 = GROWTH；切入情境 = NEW IDEA。採用之框架元件：**April Dunford 定位五步**（competitive alternatives / unique attributes / value / target customer / market category）；**通路—區隔映射**（單帳戶適配：通路 = 演講+提案混合場景對映決策角色）；**取得成本與銷售週期建模**（單客戶 CAC + 長週期 + 維運 LTV，承接 financial-model §4/§7）；**啟動策略分層**（soft / beta / public → 本案為 phased POC + gated expansion）；**早期採用者取得**（單帳戶 = 內部買方委員會逐一說服）；**留存與成長循環**（達標才擴張 → 年約維運 → 集團 reference 外溢）。**12 個月模型改寫為「銷售週期里程碑 + 維運經常性收入投影」**，非用戶數漏斗。 |
| **信心水準（Confidence Level）** | **中（Medium）** — The evidence supports the GTM conclusions at Medium confidence because：定位軸線（資料治理+陪跑+風險封頂）由 product-definition §6、market-analysis §2.6 之 SWITCHING COST RISK（CARRIED）與外部證據「60% 企業因資料治理不足而無法取得 AI 完整價值」[MKT-R3] 三方收斂佐證；長週期銷售與「無決策」流失風險由多個帶日期 B2B 銷售對標 [MKT-R1/R4] 錨定；定價防禦邏輯由 value-based / outcome-based pricing 對標 [MKT-R2] 支撐。但**中興的實際買方結構（營運/財務 vs CIO/集團 IT）、實際資料就緒度、實際銷售週期長度三者皆為提案前未知數（PS-R9、product-definition §3 Inversion、market-analysis Inversion）**，定位賭注的成敗高度繫於此，故不支撐「定位必勝」為高信心。 |
| **證偽條件（Falsification Condition）** | 本 GTM 主結論（「定位鎖定資料治理+陪跑+風險封頂、結構性避開演算法軸線、以總價值防禦 fee compression、單帳戶長週期追擊」）會被證偽，若以下任一成立：**(a)** Q1 工作坊或售前盡職調查發現中興真正的買單守門人是 **CIO / 集團共用 IT**，且該單位具備直接授權 Optibus/Via + 自建薄整合的量能與意願（market-analysis paranoid T1/T2）——則「資料治理是天然進入點」的定位前提在中興身上不成立，SWITCHING COST RISK 之 Axis-2 優勢被壓至接近零（market-analysis 證偽條件 b），整個定位賭注須改為「演算法在地化整合商」的弱定位或退出；或 **(b)** 中興 Q1 資料盤點顯示其票證/GPS/班表資料意外乾淨且已串接（與 PS-R7 之 >60% 工時假設相反），則「先資料、後演算法」的核心訊息對中興失據，封裝價值由 10-20% 進一步收窄，fee compression 防禦失效、工程費被壓向 120-170 萬負毛利區（financial-model §7.2）。 |
| **資料來源（Data Sources）** | MKT-R1 B2B 企業銷售週期對標（$100K+ ACV 6-9+ 月、13 決策者、CFO 參與 +40%）[Human Renaissance / Gradient Works, https://www.humanr.ai/intelligence/b2b-tech-sales-cycle-benchmarks-by-deal-size + https://www.gradient.works/blog/2025-b2b-sales-performance-benchmarks, retrieved 2026-06-04]；MKT-R2 value-based / outcome-based pricing（綁定可量測成效以防禦商品化、降低買方感知風險）[Vendavo / Softwarepricing.com, https://www.vendavo.com/pricing/outcome-based-pricing-a-practical-approach-to-applying-value-based-pricing/ + https://softwarepricing.com/blog/value-based-pricing-strategy/, retrieved 2026-06-04]；MKT-R3 資料治理對 AI 成效（60% 企業因資料治理不足無法取得 AI 完整價值、<10% 有足夠成熟治理框架）[TechRadar Pro / PwC, https://www.techradar.com/pro/what-is-data-governance-and-why-is-it-crucial-for-successful-ai-projects + https://www.pwc.com/us/en/tech-effect/ai-analytics/responsible-ai-data-governance.html, retrieved 2026-06-04]；MKT-R4 Challenger / 無決策流失（40-60% B2B 案件流失於「no decision」、現狀偏誤、JOLT 解買方猶豫、6-10 決策者）[Challenger Inc / SaaStr, https://challengerinc.com/overcome-customer-indecision/ + https://challengerinc.com/what-is-challenger-sales-methodology/, retrieved 2026-06-04]。Upstream 以 ID 引用：product-definition §1/§5/§6/§11；market-analysis §1.5/§1.6/§2.6/§2.7/§2.8/MA-R6；financial-model §4/§7/§5.2；draft §0.3/§1/§9。內部估算標註「Internal estimate — no external source」，governing 費率採 1.3x / NT$30k-人週（PD-ARB-1，financial-model §0）。完整出處見 `.worklog/202606/chung-hsing-bus-ai-proposal/phase-4-gtm-roadmap/references.md`（MKT-R* 命名空間）。 |
| **立場框架（External framing）** | 全文採外部證據框架（"The evidence supports X at [level] confidence because…"），不使用「我認為 / 我相信」。每個數字附來源與日期或標註內部估算；每個評分附 ≥1 句證據。 |
| **保守立場說明（D3，強制）** | 保守值為頭條，草案 v1.0 樂觀值並列對照。本 GTM 與草案差異最大處：(1) 銷售週期以對標的 **6-9+ 個月企業 B2B** 為頭條，拒絕草案 §9 隱含的「一次演講即可推進」樂觀；(2) 定位明確標示**演算法軸線禁區**，拒絕草案多處「成效百分比」可能誘導的「我們的 AI 更強」框架；(3) 真正競爭對手定錨為**現狀（no decision，40-60% 流失 MKT-R4）**而非 Optibus，與草案「他山之石」敘事互補但更誠實。 |

---

## 1. 定位（Positioning — April Dunford 五步）

> 依 go-to-market 技能 Step 1。本案定位是整份 GTM 的地基，且受 **PD-CONTRA-1 item 3 硬約束**：只能站在「資料治理 + 陪跑 + 風險封頂」軸線，**演算法軸線（「我們的 AI 更強/更聰明」）為硬性禁區（HARD NO-GO ZONE）**。理由見 §1.6。

### 1.1 競爭替代方案（Competitive alternatives）— 客戶若沒有本案會用什麼

承接 market-analysis §2.4 替代品威脅圖，中興若不採購本案，會用以下替代（按「沉默強度」排序）：
1. **維持現狀（人工排班 / 純人工客服 / 經驗式路線）** — 零採購成本，最強的沉默替代品。**這是本案的頭號真實對手**（非 Optibus）：外部對標顯示 **40-60% 的 B2B 案件流失於「no decision」、現狀偏誤極強** [MKT-R4, 2026-06-04]。
2. **直接授權國際引擎（Optibus / Via）** — 對「有資料+有量能」的買家是直接替代（SWITCHING COST RISK 來源，market-analysis §2.6）。
3. **找系統整合商（SI）做交鑰匙專案** — 尤其搭配政府補助打包（market-analysis MA-R11/T3）。
4. **集團 / 內部 IT 自建**（中興巴士集團 7+ 業者，MA-R10）— market-analysis paranoid T1，最高機率長期威脅。

### 1.2 獨特屬性（Unique attributes）— 替代方案沒有的能力

本案**不主張演算法獨特性**（引擎是在地化成熟商用品，與直接授權者相同，product-definition §6 Axis-2）。獨特屬性全部落在**封裝層（packaging）**：
- **(U1) 一次投資、五模組共用的 AI Ready 資料底座**（清洗/串接/特徵庫/知識庫），純引擎商（Optibus 排班 only）做不到（market-analysis §2.3 技術/資料護城河 2/3）。
- **(U2) 達標才付款 / 達標才擴張的里程碑風險封頂機制**（簽約30%/Q2 Gate30%/Q3 Gate20%/終驗20%，financial-model §6.1），SI 黑盒交付與引擎直售皆無此結構。
- **(U3) 資料與模型資產歸甲方（asset ownership）**，降低 vendor lock-in（financial-model §4：對乙方是雙面刃，但對買方是獨特承諾）。
- **(U4) 陪跑式隱性知識萃取 + 跨模組綜效**（客訴熱點回饋路線/排班，product-definition §3.2），人員依賴但短期難複製（market-analysis §2.7 T1 為何非顯而易見）。

### 1.3 價值（Value）— 這些獨特屬性對客戶的好處

| 獨特屬性 | 對中興決策層的可表達價值 | 外部佐證 |
|---|---|---|
| U1 資料底座 | 解決「買了引擎卻餵不進去」的 AI 失敗共因——**60% 企業因資料治理不足而無法取得 AI 完整價值，<10% 有足夠成熟的治理框架** [MKT-R3, 2026-06-04]。中興一次投資即跨五模組攤提。 | MKT-R3；product-definition §3.4 |
| U2 風險封頂 | 把採購決策從「賭一筆大錢」變成「達標才付下一期」——直接攻擊 B2B 最大殺手「no decision」與現狀偏誤 [MKT-R4]。降低買方感知風險即**防禦價格**（value-based pricing 邏輯，MKT-R2）。 | MKT-R4；MKT-R2 |
| U3 資產歸甲方 | 消解「被廠商綁架」疑慮；董事會可理解「我們的資料資產留在我們手上」。 | product-definition §5 PR 引言 |
| U4 跨模組綜效 | 五題的成效互相加乘（單買引擎只解一題），且陪跑期把老師傅的隱性排班知識形式化、可傳承。 | product-definition §3.1/§3.2 |

### 1.4 目標客戶（Target customer）— 最在乎此價值的人

承接 product-definition §3（六大逼問 Q1）與 market-analysis 客戶定義：
- **主要買單者（economic buyer）**：中興客運**營運決策層 + 財務把關者**（總經理 / 營運副總 / 財務主管）。最在乎「駕駛缺工下維持服務水準又從效率擠毛利、且風險可控」。
- **採用守門人（technical/user buyers）**：排班主管、客服主管、運務主管——陪跑期的領域專家與採用阻力來源（UX-analysis JTBD 核心）。
- **⚠ 關鍵未知守門人（gatekeeper risk）**：若中興決策結構中 **CIO / 集團共用 IT** 才是真正守門人，整個定位前提改變（見證偽條件 a、§1.6、market-analysis §1.6/T1）。**售前第一要務是辨識此守門人身分**。

理想客戶輪廓（ICP，本案 Year 1 唯一已命名）：擁有沉睡營運資料（票證/GPS/班表/客服）、面臨駕駛缺工成本壓力、但**內部缺 AI/OR 專才與資料工程量能**、且決策層具備為「風險封頂的分階段投資」點頭的授權。中興符合此輪廓（product-definition DVF；market-analysis §1.4）——但「內部缺量能」這一條是定位成立的命門，須 Q1 證實。

### 1.5 市場類別（Market category）— 客戶把本案歸在哪一類

**不歸入「AI 排班軟體」或「運輸最佳化引擎」類別**（落入此類即與 Optibus/Via 正面比價，必輸於規模與成熟度，market-analysis §2.5 定位圖左上）。**主張的類別 = 「企業 AI 轉型陪跑服務（AI transformation enablement / data-readiness partner）」**——一個服務類別，非軟體 SKU 類別。在此類別中，比較基準是「SI 交鑰匙專案」與「自建」，而本案以風險封頂 + 資產歸甲方 + 陪跑深度勝出（market-analysis §2.5 白空間：高在地資料治理+陪跑 × 中等演算法成熟）。此類別選擇是**定位的核心戰術決策**：類別決定買方拿誰來比價。

### 1.6 一句話定位陳述 + 演算法軸線禁區（NO-GO ZONE）

**定位陳述（April Dunford 模板）**：

> **「對於在駕駛缺工與管制票價下、手握沉睡營運資料卻缺乏 AI 導入量能的中興客運營運與財務決策層，本案是一個『企業 AI 轉型陪跑服務』，先把你的資料養到 AI Ready、再讓成熟引擎在你的真實營運裡訓練到達標——達標才付款、達標才擴張、資料與模型歸你。不同於直接授權國際引擎（買了卻餵不進去）或 SI 黑盒交鑰匙（資產不歸你、無風險封頂），本案把『資料工程 + 陪跑 + 跨模組綜效』封裝成一條會自我進化、且風險封頂的 AI 生產線。」**

**訊息階層（messaging hierarchy，由上而下，演講/提案通用）**：
1. **第一層（給董事會/財務，最高優先）**：風險封頂——「達標才付款、資料歸你」。這是降低決策門檻、攻擊 no-decision 的主訊息。
2. **第二層（給營運層）**：資料治理是 AI 成敗的關鍵——「60% 企業敗在資料治理 [MKT-R3]，我們先解這一題」。
3. **第三層（給採用守門人）**：人在迴路、不裁員、知識可傳承——「AI 出方案、你核准；老師傅的排班智慧形式化留在中興」。
4. **第四層（願景，收尾用）**：今天買的是「下一個時代的門票」（draft §9.2-6），但**不以演算法強度包裝**。

**🚫 演算法軸線禁區（HARD NO-GO ZONE — 強制揭露，PD-CONTRA-1 item 3）**：以下訊息**禁止**出現在任何演講、提案或書面材料：
- ❌「我們的 AI / 演算法比 Optibus / 業界更強 / 更聰明 / 更先進」
- ❌「我們的排班/路線最佳化技術獨步業界」
- ❌「選我們是因為我們的模型準確度/演算法效能領先」
- ❌ 任何把本案與直接授權引擎放在「演算法效能」維度比較的圖表或話術。

**理由**：一個精明的中興 CIO 會當場拆穿——「演算法你也是授權 Optibus 級的成熟商用品，那我直接買引擎即可」（market-analysis §2.6 Axis-2 僅 10-20% 且因 Via/Remix 綑綁而收窄；product-definition §6 SWITCHING COST RISK）。在演算法軸線上本案結構性必輸；唯一能贏的軸線是資料治理+陪跑+風險封頂。**踩線即觸發 SWITCHING COST RISK 的致命分支。**

### Inversion Check
本定位會錯誤，若以下成立：其一，若中興的真正守門人是 CIO / 集團共用 IT 且其具備直接授權引擎 + 自建薄整合的量能（market-analysis T1/T2），則「企業 AI 轉型陪跑」類別會被買方重新歸類為「我可以自己做的整合工作」，U1 資料底座與 U4 陪跑的獨特屬性被買方視為可內製，整個定位的差異化崩解（證偽條件 a）。其二，若 Q1 證實中興資料意外乾淨（與 PS-R7 >60% 工時相反），則訊息階層第二層（資料治理是關鍵）對中興失據，60% 對標 [MKT-R3] 雖普遍成立但不適用於中興這個個案，定位主訊息空轉（證偽條件 b）。其三，若中興董事會的核心疑慮其實是組織變革阻力（排班員/工會強烈抵制）而非投資風險，則訊息階層第一層（風險封頂）不是最痛的點，須把第三層（人在迴路、不裁員）前移為主軸，否則定位打偏靶心（product-definition §5 FAQ Inversion）。三者皆可由「售前一次高層訪談 + Q1 資料盤點 + 對中興集團 IT 結構盡職調查」證實或證偽。

### Second-Order Effects
若此定位正確，第一個下游後果是：**Risk Analyst 必須把「定位賭注失敗（買方為 CIO/能自建）」列為與 SWITCHING COST RISK 同源的競爭風險項**，因為定位前提（中興缺量能）與 market-analysis paranoid T1（集團自建）是同一個 Q1 證據節點的兩面——一旦證偽，競爭差異化與可收取工程費同時崩解（financial-model §7 Second-Order）。第二，由於類別被定義為「服務」而非「軟體」，**Report Synthesizer 的投資人報告不可用 SaaS 估值倍數或 ARR 成長框架**，否則與本定位的「單客戶深耕服務」類別矛盾，觸發 narrative-coherence 阻斷缺陷（呼應 financial-model §4 Second-Order）。第三，演算法軸線禁區是一條**貫穿所有對外材料的硬約束**——這要求 Report Synthesizer 在製作決策者/投資人報告時逐頁檢核是否誤踩演算法強度宣稱，使「定位紀律」從本文件的訊息規範升級為報告綜整階段的逐頁品檢項目。

---

## 2. 通路策略（Channel Strategy）— 單帳戶 B2B 適配

> 依 go-to-market 技能 Step 2，但**本案非多通路漏斗**。通路 = 「演講 + 提案」混合場景對映**中興內部買方委員會的不同決策角色**（外部對標：企業 B2B 案件平均 6-10 甚至 13 名決策者 [MKT-R1/R4, 2026-06-04]）。下表把「通路」重新定義為「觸點—決策角色映射」，每個觸點附明確理由。

| 觸點（Channel/Touchpoint） | 對映決策角色（Segment） | 性質 | 取得成本（乙方投入）| 觸及量 | 理由（為何此觸點觸及此角色）|
|---|---|---|---|---|---|
| **產業趨勢演講 / 高層簡報**（draft §9 敘事弧）| 營運/財務決策層（economic buyer）| 有機（organic，自有專業內容）| 中（3-5 人週售前，含內容製作）| 高（一次觸及多名高層）| 高層不讀技術規格，讀「危機+他山之石+願景」。演講建立信任、把採購框架設定為「轉型」而非「買軟體」（決定 §1.5 類別歸屬）。 |
| **正式提案書 + PR/FAQ**（product-definition §5）| 全買方委員會（含守門人）| 有機 | 中（2-3 人週）| 中（書面可流通內部）| 提案書是內部「冠軍（champion）說服其他人」的彈藥——外部對標：冠軍無法獨力成案，須 co-opt 委員會其他人 [MKT-R4]。FAQ 預先拆解 Q1/Q5 兩顆地雷（§3）。 |
| **售前資料盤點工作坊（paid discovery / Phase 0）** | 採用守門人（排班/客服/運務主管）+ IT | 可轉為計價（financial-model §6.2 Inversion 二：資料盤點另計）| 高（售前最重投入，亦是 CAC 主項）| 低（深度接觸少數人）| 唯一能證實「中興缺量能/資料不就緒」定位前提的觸點；同時把 CIO 從「我自己能做」的疑慮中拉出來（讓他親眼看到資料的凌亂）。**這是定位賭注的證據生成器。** |
| **季度 Gate Review**（落地後持續銷售觸點）| 營運/財務決策層 | 有機（成效即銷售）| 低（已含在交付）| 低（定期）| POC 達標數據本身即「擴張+年約維運」的銷售證據——把銷售嵌入交付，無額外冷啟動成本（成長循環，§5）。 |
| **集團內 reference 擴散**（Year 2+）| 中興巴士集團其他業者（MA-R10）| 有機（口碑/案例）| 低（reference 外溢）| 中（集團 7+ 業者）| 中興成功案例是集團內最低成本通路（SOM Year 3 主路徑，market-analysis §1.2）。**但須警覺：同一邏輯也是集團自建的誘因（T1 雙面刃）。** |

**通路策略裁決**：The evidence supports a single-account, multi-touchpoint, organic-dominant channel strategy at Medium confidence because 本案 SOM Year 1 = 1 案（market-analysis §1.2），無付費獲客漏斗適用；且企業 B2B 案件須觸及 6-13 名決策者 [MKT-R1/R4]，故通路的本質是「對同一帳戶的多角色滲透」而非「對多帳戶的廣度觸及」。**付費通路（SEM/社群廣告）完全不適用**——買方是特定企業的特定高管，不會經由廣告轉化。最重的「取得成本」是售前資料盤點工作坊（亦是 CAC 主項，§5），它同時是定位前提的證據生成器。

### Inversion Check
通路策略會錯誤，若以下成立：其一，若中興採購實際上由**集團採購或政府標案流程**主導（而非營運層直接決策），則「演講打動高層」這個主觸點失效——標案流程下，書面規格與報價權重遠高於願景敘事，通路須轉為「投標文件 + 規格符合度」導向（market-analysis §1.6 Inversion）。其二，若售前資料盤點工作坊無法計價（甲方不願為 discovery 付費），則 CAC 中最重的一項全數由乙方吸收，CAC 由 NT$15-40 萬升向 60-100 萬（financial-model §4 Inversion 二），通路經濟性惡化。其三，若集團 reference 擴散的前提（中興案成功且集團願擴大採購）被 T1 取代（集團選擇自建而非擴大採購），則 Year 2+ 的最低成本通路關閉，乙方失去 SOM Year 3 的主路徑（market-analysis §2.8 Second-Order）。三者皆須「售前確認採購流程 + 商務協商 discovery 計價 + 監控集團 IT 動向」驗證。

### Second-Order Effects
若通路策略正確，第一個下游後果是：**Operations Planner 的陪跑團隊配置必須把『售前資料盤點工作坊』視為高投入的銷售+交付混合活動**，而非免費售前——因為它既是 CAC 主項、又是 Q1 資料盤點的前置，團隊在此階段的稼動率直接影響財務（financial-model §0 Second-Order：稼動率是毛利驅動）。第二，由於通路高度依賴「演講內容」這個有機資產，**Report Synthesizer 的決策者報告須能直接轉化為演講簡報**（draft §9 的 18-22 頁流程），使報告產出與通路執行共用同一敘事弧——報告不是學術文件，是銷售彈藥。第三，集團 reference 通路的雙面刃性質（既是擴張路徑又是 T1 自建誘因）要求 **Operations 把『隱性知識萃取深度與資產綁定』設計為陪跑護城河施工**（market-analysis §2.8）——若交付只給系統不深綁 know-how，reference 通路會反過來教會集團如何自建，通路變成競爭對手的培訓教材。

---

## 3. 中興提案策略（Pitch Strategy）— 敘事弧 × PR/FAQ × 兩顆 CIO 地雷

> 依 dispatch 任務 2。本節把 **draft §9 演講敘事弧（危機→他山之石→方法→五題→務實收尾→願景）** 對映到 **product-definition §5 PR/FAQ**，並定位兩顆會被董事會/CIO 直球詢問的地雷（FAQ Q1「為何不直接買 Optibus」、Q5「無固定回收期」），各配備證據彈藥。

### 3.1 敘事弧 × PR/FAQ 對映

| draft §9.2 敘事弧階段 | 對映 PR/FAQ（product-definition §5）| 主訊息（訊息階層 §1.6）| 證據彈藥 |
|---|---|---|---|
| **1. 危機開場**（駕駛荒+成本壓力，不轉型的代價）| PR 問題段 | 第一層（風險）+ 攻擊 no-decision——「不轉型才是最大的風險」 | 駕駛缺工 2,215 名且惡化、運價補貼 NT$7.3億（MA-R3/PS-R8）；**40-60% B2B 案件死於 no-decision，現狀偏誤是最大殺手** [MKT-R4]——把「不決策的代價」貨幣化（Challenger/JOLT 手法）。 |
| **2. 他山之石**（國際已驗證路徑，非實驗）| PR 解法段引言 | 第二層（資料治理）| Optibus NLB ~5%、深圳 ~7%、Via IPO 689+ 客戶（MA-R2/R8/R6）——**框定為「複製已驗證路徑」降低創新風險感知**。 |
| **3. 方法（飛輪）**（先養資料，演算法才有東西吃）| FAQ Q1 核心 | 第二層（資料治理，最重）| **60% 企業敗在資料治理、<10% 有成熟框架** [MKT-R3]——這是「為何先資料、後演算法」的最強外部佐證，也是 Q1 地雷的主彈藥。 |
| **4. 五題各個擊破**（資料→演算法→績效→迭代→落地）| FAQ Q2/Q3/Q4 | 第三層（守門人）+ 第一層（深度分級控預算）| 各模組保守 KPI（product-definition §9）；客服「不確定就轉真人」、排班「人在迴路不裁員」（FAQ Q3/Q4）。 |
| **5. 務實收尾**（一年四階段、200-300萬、達標才付款）| FAQ Q5 + PR 一項可量測成效 | 第一層（風險封頂，最高優先）| 里程碑 30/30/20/20（financial-model §6.1）；**達標才付款 = JOLT 解買方猶豫的機制** [MKT-R4]——把採購從「賭注」變「分期驗證」。 |
| **6. 願景拉高**（下一個時代的門票）| PR 下一步段 | 第四層（願景，**不踩演算法軸線**）| DRT/MaaS 藍圖**標註 viability 未證實**（market-analysis MA-R7 Singapore caveat）——願景要拉高但不可承諾 DRT 必成（PD-CONTRA-1 item 2）。 |

### 3.2 地雷一（CIO Landmine #1）：「為何不直接買 Optibus / Via 就好？」

**這是最致命的問題**——若答錯，立刻落入演算法軸線必輸區（§1.6）。

- **錯誤回答（會被 CIO 當場拆穿）**：「因為我們的 AI 更強 / 整合更好 / 演算法更適合台灣」❌ — CIO 反擊：「演算法你也是授權成熟引擎，那我直接買即可。」
- **正確回答（站在資料治理+封裝軸線）**：「引擎只是演算法，您買的引擎和我們在地化的是**同一級成熟商用品**——我們不會假裝演算法更強。真正的問題是：**60% 導入 AI 的企業敗在資料餵不進去 [MKT-R3]**，國際失敗案例多死於此（draft §1.4）。您直接買引擎，仍要自己解決票證/GPS/班表的清洗、串接、特徵工程——那是 ML 專案 >60% 的工時 [PS-R7]，且要跨五個模組重複做。我們把這條資料底座一次建好、五模組共用、資產歸您；買引擎得不到這個封裝，也得不到達標才付款的風險封頂。」
- **證據彈藥**：MKT-R3（60% 敗在資料治理）+ PS-R7（>60% 工時在資料準備）+ product-definition §2.3（五模組共用）+ §6（誠實承認 Axis-2 僅 10-20%，反而建立可信度）。
- **⚠ 防禦的前提（須誠實標註）**：此回答**僅在中興確實缺資料就緒度與量能時成立**。若 Q1 證實中興資料乾淨或集團 IT 量能足，此彈藥失效（證偽條件 a/b）。故售前資料盤點工作坊（§2）是「先生成證據再開火」——讓 CIO 親眼看到自家資料的凌亂，比口頭主張有力得多。

### 3.3 地雷二（CIO Landmine #2）：「成效百分比可信嗎？投資多久回收？」（FAQ Q5）

- **錯誤回答**：給一個「12-18 個月回收」的固定數字 ❌ — 違反 web-search-mandate（中興基準線 X/Y/Z/W 公開不可得，PS-R9），且 financial-model §5.2 明確判定「固定回收期不可防禦」；CIO 會追問假設來源並拆穿。
- **正確回答（把「無固定回收期」轉化為買方保護）**：「所有成效百分比是國際/業界對標的**保守下限**，標註『實際以中興 POC 基準線量測為準』。我們**刻意不在提案前承諾固定回收期**——因為您的年加班費、月話務量、車隊規模這些基準線，必須在 Q1 資料盤點後才量得到。任何現在給您的回收數字都是我們編的。我們用『達標才擴張』取代固定承諾：Q2/Q3 Gate 量到真實成效、達標您才付下一期、才擴張落地。**這對您是保護，不是規避**——您不是賭一個我們承諾的數字，您是按驗證到的成效分期決策。」
- **證據彈藥**：financial-model §5.2（損益兩平為閘門條件區間 `0.03–0.05·X + (0.04–0.09)·Y + 0.05·Z + 0.20–0.25·W ≥ 150–280 萬/yr`）+ value-based pricing 邏輯（綁定可量測成效、買方可自行防禦的數據，MKT-R2）+ MKT-R4（達標才付款 = JOLT 降低決策風險）。
- **加分動作**：當場提議「Q1 資料盤點先行（可獨立計價的 Phase 0）」——把回收期的不確定性轉為「我們一起先把基準線量出來」的合作邀請，同時轉嫁 C1 超支風險（financial-model §6.2 Inversion 二）。

### 3.4 提案策略裁決

The evidence supports a Challenger-style pitch anchored on de-risking the decision rather than out-featuring competitors, at Medium confidence because：本案真實對手是 no-decision（40-60% 流失 MKT-R4）與現狀偏誤，非 Optibus；故提案的勝負手是「把不轉型的代價貨幣化 + 用達標才付款解買方猶豫（JOLT）」，而非演算法比拚。兩顆地雷（Q1/Q5）的正確回答**都把劣勢轉為優勢**——Q1 把「演算法不獨特」轉為「我們誠實且解的是真問題（資料）」，Q5 把「無固定回收期」轉為「按成效分期是買方保護」。**但兩個防禦都依賴同一前提：中興確實缺資料就緒度與量能**——這是定位賭注的單一脆弱點。

### Inversion Check
提案策略會錯誤，若以下成立：其一，若中興 CIO 在售前資料盤點中展示其資料其實已相當就緒（已導入 ERP/BI 使主鍵存在，financial-model §2.2 Inversion 一），則地雷一的正確回答失去前提，CIO 的「直接買引擎」主張成立，提案在現場崩盤——這正是證偽條件 a/b 的提案現場展現。其二，若董事會對「無固定回收期」的容忍度極低（公司治理要求明確 ROI 才能動支），則地雷二的「閘門取代回收期」回答不被接受，須被迫給數字（但給不出可防禦的數字），陷入兩難——此時唯一解是把 Q1 資料盤點前置為簽約前條件，先量基準線再談。其三，若 no-decision 不是中興的真實風險（高層已有強烈轉型決心、只在選供應商），則 Challenger 式「把不轉型代價貨幣化」打偏靶心，提案重心應移向「為何選我們而非 SI/直接授權」的差異化論證（即更吃重地雷一的封裝價值）。三者皆須「售前一次深度訪談 + 資料盤點工作坊」證實或證偽。

### Second-Order Effects
若提案策略正確，第一個下游後果是：**售前資料盤點工作坊（§2）成為整個提案成敗的關鍵節點**——它既生成地雷一的證據（中興資料確實凌亂），又前置 Q1 的技術盤點，故 Operations Planner 必須把此工作坊設計為「能在 1-2 週內產出可展示的資料凌亂度證據」的結構化活動，否則提案缺乏現場彈藥（呼應 §2 Second-Order）。第二，由於提案敘事弧須直接對映報告，**Report Synthesizer 的決策者報告與本提案策略共用同一結構**——report 的「執行摘要」即演講的「危機開場+務實收尾」，使報告品質直接決定提案現場戰力（report-quality-standard 執行摘要 600-800 字限制正好對應演講開場的精煉度）。第三，兩顆地雷的防禦都把舉證責任推向 Q1，意味**Planning Director 的 CONDITIONAL GO 條件 C1（Q1 資料品質報告通過）不只是財務存活條件（financial-model §9 Second-Order），也是 GTM/提案可信度的存活條件**——Q1 一旦顯示資料乾淨，財務（毛利）、競爭（差異化）、提案（地雷防禦）三者同時失據，這把 Q1 確立為全案的單一最高槓桿證據節點（technical/financial/marketing 三維共振）。

---

## 4. 定價防禦敘事（Pricing-Defense Narrative）— 對抗 fee compression

> 依 dispatch 任務 3 + PD-RISK-NOTE-1。任務：把「資料工程 + 陪跑 + 跨模組綜效」的封裝價值講到夠清楚（legible），使中興不會把整案壓縮成「商品化引擎授權價」，讓工程費守在負毛利區（120-170 萬，financial-model §7.2）之上。核心手法：以**總價值（total value）**而非 **headline 工程費**競爭，並把達標才付款的風險封頂貨幣化。

### 4.1 fee compression 的威脅機制（承接 financial-model §7）

financial-model §7.2 已量化：一個以「直接授權 Optibus/Via」為錨議價的精明 CIO，可將工程費壓向「資料底座+陪跑核心」（剝除可被替代的演算法在地化部分），即 **NT$120-170 萬**——此時即使期望工時下，本模型成本 ~180 萬使**毛利轉負（−10 至 −30 萬）**。可防禦的「封裝溢價」在 NT$250 萬工程費上僅 **10-20% = NT$25-50 萬**（market-analysis §2.6 Axis-2）。**這是 GTM 必須用訊息防禦的價格下行壓力。**

### 4.2 三層封裝價值貨幣化（讓 fee 守住的論證）

定價防禦**不在 headline 工程費比價**（比價必輸於 Axis-2），而在把以下三層封裝價值講到「可被董事會理解且量化」（value-based pricing：價格綁定可量測、買方可自行防禦的價值，MKT-R2）：

| 封裝層 | 如何讓價值 legible（可被理解/量化）| 對抗 fee compression 的論證 | 證據 |
|---|---|---|---|
| **L1 資料工程（避免 AI 失敗的保險）** | 「直接買引擎，您仍要自付 >60% 的資料準備工時 [PS-R7]，且五模組各做一次。我們一次建好、五模組共用——這不是成本，是避免『60% 企業 AI 失敗 [MKT-R3]』的保險費。」 | 把資料底座從「可砍的工程項」重新框定為「AI 成功的前提條件」——砍掉它＝買了引擎也餵不進去。 | MKT-R3, PS-R7 |
| **L2 風險封頂（達標才付款的期權價值）** | 「達標才付款讓您不必一次承擔全額風險。您買的不只是服務，是一個『不達標可止損』的期權——這個風險轉移有貨幣價值。」 | 直接授權/SI 交鑰匙皆無此結構（§1.2 U2）；買方為「降低感知風險」願付溢價（MKT-R2）。攻擊 no-decision（MKT-R4）。 | MKT-R2, MKT-R4 |
| **L3 跨模組綜效 + 資產歸甲方** | 「五題的成效互相加乘（客訴熱點回饋路線/排班），單買引擎只解一題；且資料與模型資產留在中興，不被任何廠商綁架。」 | 綜效與資產歸屬是封裝獨有（§1.2 U1/U3/U4），無法由「引擎+薄整合」複製。 | product-definition §3.2, §8.2 |

### 4.3 定價防禦的具體戰術

1. **拒絕逐項報價的拆解陷阱**：若 CIO 要求「把演算法和資料工程分開報價」，這是 fee compression 的前奏（要砍掉資料工程）。回應：「資料底座是五模組的共用地基，拆開報價會誤導——就像不能把地基從建築報價中拆出來比價。」
2. **設定 floor price（最低可承接價）**：financial-model §7 Second-Order 要求確認「CIO 施壓下乙方的 floor price」。以 1.3x/NT$30k-pw governing 費率，基礎版成本 ~180 萬（financial-model §1.3），**floor price 應 ≥ 成本 + 最低可接受毛利**；工程費跌破 ~180 萬即虧損區，**170 萬為高風險紅線**（financial-model §7.2）。低於此應拒接或改商業模式（資料盤點 Phase 0 另計）。
3. **把 Q1 資料盤點切為獨立計價 Phase 0**：financial-model §6.2 Inversion 二的商業模式建議——把 C1 超支風險轉嫁/共擔，同時讓 CIO 先付一筆小錢驗證資料現實（亦是地雷一的證據生成，§3.2）。
4. **以維運訂閱而非 POC 工程費為獲利重心**：POC 毛利薄（10-23%，保守為負），真正利潤在年約維運（financial-model §4）。故談判時 POC 工程費可守在 floor，但**年約維運的範圍與留存年數才是 LTV 的關鍵**（§5）——不為守 POC 單價而犧牲維運綁定。

### 4.4 定價防禦裁決

The evidence supports a total-value pricing defense over headline-fee competition at Medium confidence because：本案差異化僅 10-20%（market-analysis §2.6），在 headline 工程費上與直接授權正面比價必輸（financial-model §7.2 毛利轉負）；唯一可守的是把資料工程（避免 AI 失敗的保險，MKT-R3）、風險封頂（降低買方感知風險的期權，MKT-R2/R4）、綜效+資產歸甲方三層封裝價值講到 legible。**但定價防禦有一條不可退的底線：floor price ~180 萬（成本）**——若 CIO 施壓跌破此線，正確的商業回應是「資料盤點 Phase 0 另計 + 把利潤重心移向維運」，而非接受負毛利工程費（financial-model §6.2/§7 Second-Order）。**此防禦同樣繫於『中興確實缺量能』前提**：若前提失據（證偽條件 b），L1 保險論證失效，fee compression 防線被擊穿。

### Inversion Check
定價防禦會錯誤，若以下成立：其一，若中興資料意外乾淨（證偽條件 b），則 L1（資料工程=保險）的論證崩解——買方不需要這份保險，資料底座的封裝溢價趨近零，工程費被合理壓向「演算法在地化薄整合」的 120-170 萬負毛利區，防禦失效（financial-model §7 Second-Order）。其二，若中興採購流程要求逐項報價（政府標案式），則戰術 1（拒絕拆解）不可行，資料工程被迫單獨報價並成為被砍對象，floor price 防線被流程穿透。其三，若競品（補助 SI 打包，market-analysis T3）以補助後的低 headline 價進場，則「總價值」論證須對抗一個價格基準被政府補助扭曲的對手——買方可能只看補助後價差，使總價值論述對價格敏感的財務把關者失效（market-analysis §2.8 價格戰風險）。三者皆須「Q1 資料現實 + 採購流程確認 + 監控補助 SI 動向」驗證。

### Second-Order Effects
若定價防禦正確，第一個下游後果是：**Risk Analyst 必須把『fee compression 至負毛利區』列為財務+競爭耦合風險**，且其觸發條件與 SWITCHING COST RISK、定位賭注失敗同源（皆繫於中興資料就緒度），故三者應合成為單一高權重風險叢集，而非分散評估（financial-model §7 Second-Order；§1 Second-Order）。第二，floor price 底線（~180 萬）要求 **Operations Planner 確認乙方公司規模能承受『守 floor 但保守情境仍可能小虧』的財務壓力**（financial-model §6.2 Second-Order：乙方須備 150-235 萬週轉），否則小型顧問公司可能在 CIO 施壓下被迫接受虧損價。第三，由於利潤重心被移向維運訂閱，**定價防禦把『維運留存年數與綁定深度』從財務假設升級為 GTM 談判目標**——談判時守 POC 單價的代價若是犧牲維運綁定（如允許資產更易遷移、縮短維運約期），反而摧毀 LTV（financial-model §4），故 Marketing/商務談判須以「維運綁定」為不可讓步項，POC 工程費為可彈性項（在 floor 之上）。

---

## 5. 取得成本與銷售週期 + 落地後擴張動作（CAC / Sales-Cycle + Post-POC Expansion）

> 依 dispatch 任務 4 + go-to-market 技能 Step 5/7。本案 CAC/LTV 為**單一長週期企業大客戶**視角（非多客戶漏斗），承接 financial-model §4。真正的毛利來源是 POC 達標後的**年約維運訂閱**（recurring revenue），POC 工程費毛利薄（甚至負）。

### 5.1 取得成本（CAC）與銷售週期

| 指標 | 數值 | 來源 / 對標 |
|---|---|---|
| **CAC（取得中興此單一客戶）** | **NT$15-40 萬**（3-8 人週售前 ×NT$30k + 差旅；含演講內容製作、提案書、售前工作坊乙方投入）| financial-model §4（Internal estimate）；governing 費率 1.3x/NT$30k-pw |
| **銷售週期（保守頭條）** | **6-9+ 個月**（從首次演講到簽約）| 外部對標：$100K+ ACV 企業 B2B 案件 6-9+ 月、$250K+ 達 9-18 月 [MKT-R1, 2026-06-04]。本案 ~NT$200-300 萬 ≈ US$60-95K，落於企業 lite 區間下緣偏長（因採購方無 AI 採購經驗、需市場教育，market-analysis §1.5/§1.6）|
| **買方委員會規模** | **6-13 名決策者**（需逐一說服）| [MKT-R1/R4, 2026-06-04]——解釋為何 CAC 是「多角色滲透」而非單次銷售 |
| **頭號流失風險** | no-decision（非輸給競品）| **40-60% B2B 案件流失於 no-decision** [MKT-R4, 2026-06-04] |

**與草案的對比（D3 保守 stance）**：草案 §9 的演講敘事弧隱含「一次精彩演講即可推進」的樂觀；外部對標明確顯示企業 B2B 須 **6-9+ 個月、6-13 名決策者、且最大敵人是現狀偏誤導致的 no-decision** [MKT-R1/R4]。本文件以此為頭條，要求乙方為**長週期、多觸點、市場教育成本由乙方承擔**（market-analysis §1.6 Second-Order：演講從「銷售動作」升級為「市場創造動作」）做好現金流與人力準備。

**CAC 會計小額 ≠ GTM 投入小額**（financial-model §4 Second-Order 已預示）：CAC 帳面 NT$15-40 萬看似小，但「教育台灣 Early Adopters 市場 + 6-9 月多觸點滲透」的真實投入（含等待甲方排程的閒置工時、稼動率損失）遠高於帳面——這是乙方承接本案的隱性成本。

### 5.2 落地後擴張動作（Post-POC Expansion Motion）= 真正的毛利來源

POC 工程費毛利薄（10-23%，保守為負，financial-model §1.3/§2.2）。**乙方的商業可持續性繫於 POC 達標後的擴張，而非 POC 本身**（financial-model §4 裁決）。擴張動作分三層：

| 擴張層 | 機制 | 經濟價值 | 留存/durability |
|---|---|---|---|
| **E1 年約維運訂閱**（OPEX 化）| Q2/Q3 Gate 達標 → 達標模組正式落地 → 年約維運（雲端+MLOps 重訓+客服營運+SLA+授權）| 150-280 萬/yr（financial-model §3）；維運毛利 20-35%（Round-2 對齊，financial-model §4）| **2-3 年**（market-analysis MA-D4，不可假設永續）|
| **E2 模組深度擴張**（達標才擴張）| 基礎版路線示範 → Q2 Gate 達標後加碼路線全模組（gated upgrade，product-definition §8）| 完整版增量工程費 +~100 萬（financial-model §1.2）| 隨 POC 留存 |
| **E3 集團內 reference 擴散** | 中興成功 → 集團其他業者（MA-R10 7+ 業者）reference-driven 新案 | SOM Year 3 主路徑 ~NT$20 萬累計頭條（market-analysis §1.2）| **⚠ 與 T1 自建威脅同源** |

**擴張動作裁決**：The evidence supports that recurring maintenance subscription (E1) is the true margin source, not the POC fee, at Medium confidence because POC 毛利保守情境為負（financial-model §2.2），LTV 幾乎全部來自年維運（financial-model §4：LTV 保守 95-165 萬至樂觀 180-210 萬，POC 毛利保守為負）。**但 E1 的脆弱性是 GTM 的核心長期風險**：維運毛利薄（人力密集）、留存僅 2-3 年、且面臨集團內化（T1）——若維運提早流失，LTV 崩向 POC 毛利（負），LTV:CAC 跌破 1:1（financial-model §4）。故 GTM 的留存機制（§5.3）是商業存活問題。

### 5.3 留存機制與成長循環（Retention & Growth Loops）

- **留存機制（Retention）**：(1) **資料底座+飛輪的轉換成本**——一旦建成內含中興 know-how，re-platform 成本中等（market-analysis 轉換成本 2/3）；(2) **隱性知識萃取的人員綁定**——陪跑期把老師傅排班智慧形式化進系統，換廠商等於重做（market-analysis §2.8）；(3) **季度 Gate Review 的持續價值展示**——每季用數據證明維運價值，降低 churn。
- **成長循環（Growth Loop）**：POC 達標數據 → 季度 Gate Review 展示 → 觸發 E2 模組擴張 + E1 維運續約 → 中興成為集團 reference → 集團內 E3 新案 → 更多營運 know-how 沉澱進資料底座 → 護城河加深。**此循環的阿基里斯腱：E3（集團擴散）與 T1（集團自建）是同一誘因的兩面**——若陪跑只交付系統不深綁 know-how，成長循環會反向變成「教會集團自建」的負循環（market-analysis §2.8 Second-Order）。
- **擴張收入（Expansion revenue）**：E1 年約維運（經常性）+ E2 模組加碼（一次性）+ E3 集團新案（一次性+維運）。**不可用 SaaS 式 net-revenue-retention >100% 假設**——本案是單客戶深耕，擴張靠達標閘門逐案議定，非自動 upsell（financial-model §4 Second-Order）。

### 5.4 12 個月模型（銷售週期里程碑 + 維運經常性收入，非用戶漏斗）

> **本案非多客戶 SaaS，go-to-market 技能的「月新增/流失/MRR 用戶表」不適用**（SOM Year 1 = 1 案，market-analysis §1.2）。改以「單帳戶銷售週期里程碑 + POC 交付 + 維運收入啟動」呈現。所有金額採 1.3x/NT$30k-pw governing（financial-model）。保守情境為頭條。

| 月份 | 銷售/交付里程碑 | 乙方現金流（保守，financial-model §6.1）| 經常性收入（維運）|
|---|---|---|---|
| **M-6 至 M0（售前，6-9 月銷售週期）** | 演講 → 提案 → 售前資料盤點工作坊 → 多角色滲透（6-13 決策者）→ 簽約 | CAC −15~−40 萬（售前已投入）| — |
| **M0 簽約** | 里程碑 30% 收款 60 萬；Q1 資料盤點啟動 | +30 萬 | — |
| **M1-M6（Q1-Q2）** | 資料底座（含 C1 超支風險）+ 排班/客服 POC 平行運行 | **−90 至 −120 萬（最大缺口）** | — |
| **M6 Q2 Gate** | 30% 收款 60 萬；**版本選擇閘門**（達標才觸發完整版 E2）| −30 至 −60 萬 | — |
| **M7-M9（Q3）** | 路線示範 + 辦公室速贏 + 迭代 | −80 至 −130 萬 | — |
| **M9 Q3 Gate** | 20% 收款 40 萬；達標模組確認落地 | −40 至 −90 萬 | **E1 年約維運議定啟動**（達標模組）|
| **M10-M12（Q4）** | 落地 + 維運交接 + 成效報告 | −80 至 −130 萬 | 維運收入開始（150-280 萬/yr 按月計）|
| **M12 終驗** | 20% 收款 40 萬；POC 完成 | **−40 至 −90 萬（保守 POC 淨虧損）** | 維運經常性收入啟動 |
| **M12+ （Year 2 起）** | E1 維運續約 + E2/E3 擴張議定 | 靠維運第 1 年回收 POC 虧損（financial-model §5.1：約 M12-18 達兩平）| 維運 + 集團 reference 外溢 |

**假設明示**：銷售週期 6-9+ 月 [MKT-R1]；買方委員會 6-13 人 [MKT-R1/R4]；CAC NT$15-40 萬（Internal est.）；維運留存 2-3 年（MA-D4）；維運毛利 20-35%（financial-model §4）；里程碑 30/30/20/20（可商務協商，financial-model §6.1）。**最大營運資金缺口 90-130 萬 + C1 緩衝 45-65 萬 = 乙方須備 ~150-235 萬週轉**（financial-model §6.2）。

### Inversion Check
CAC/銷售週期/擴張模型會錯誤，若以下成立：其一，若實際銷售週期遠長於 9 個月（中興決策層更迭、預算凍結、或市場教育需更多輪），則 CAC 被低估（多輪滲透+閒置工時），CAC 可能達 60-100 萬，LTV:CAC 跌破 2:1（financial-model §4 Inversion 二）——本案對乙方接近不賺錢。其二，若 E1 維運在中興這個單客戶小規模下，~1-2 FTE 維運團隊稼動不足（FIN-R5 2024 PS 稼動僅 68.9%），則維運毛利由 20-35% 再降，年維運毛利 50-85 萬縮水，LTV 脆弱性惡化（financial-model §4 Inversion 一）。其三，若 E3 集團擴散被 T1 自建取代（集團選擇內化而非擴大採購），則 12 個月後的成長循環關閉，乙方的長期營收僅剩中興單一帳戶的 2-3 年維運，無集團外溢（market-analysis §2.8 Second-Order）。三者皆須「實際銷售週期 + 維運稼動結構 + 集團 IT 動向」驗證。

### Second-Order Effects
若 CAC/擴張模型正確，第一個下游後果是：**Risk Analyst 必須把『維運留存 <2 年（T1 提早內化）』列為直接威脅乙方財務存活的風險**（非僅競爭風險），因為 POC 毛利保守為負時，獲利完全繫於維運留存（financial-model §2.2/§9 條件 2）。第二，由於 12 個月內乙方現金流保守情境為負、靠維運第 1 年回收，**Operations Planner 的乙方團隊/公司規模假設必須能承受 6-9 月零維運收入 + 150-235 萬墊付週轉**（financial-model §6.2 Second-Order），這排除了無財務承受力的小型顧問個體戶承接本案。第三，「CAC 會計小額但市場創造成本高」意味 **Report Synthesizer 的投資人報告不可用低 CAC 包裝高效率成長故事**——本案是「高觸點、長週期、市場教育成本內含」的單客戶服務經濟學，投資人敘事須誠實反映銷售週期 6-9+ 月與市場創造投入，否則觸發 narrative-coherence 缺陷（financial-model §4 Second-Order）。

---

## 6. 啟動策略 + 保守 stance + 定位賭注證偽條件（Launch Strategy + Conservative Stance）

> 依 go-to-market 技能 Step 3 + dispatch 任務 5。本案「啟動（launch）」非產品上市，而是**分階段 POC + 達標才擴張的 gated rollout**。保守 stance（D3）：任何成效/轉化數字皆 web-sourced 並對照草案樂觀；明確陳述定位賭注的證偽條件。

### 6.1 啟動策略選擇：Phased POC + Gated Expansion（非 soft/beta/public）

go-to-market 技能的三種上市模式（soft launch / beta-waitlist / public launch）皆為**多客戶產品上市**框架，**不適用單一大客戶 B2B 服務**。本案對映：

| 技能模式 | 本案對映 | 理由 |
|---|---|---|
| ~~Soft launch~~ | **Phased POC（分階段 POC）** | 一年四季分階段交付（Q1 資料+辦公室速贏 → Q2 排班/客服試營運 → Q3 路線報告 → Q4 落地），每階段先量基準線再對照（product-definition §5 PR）。PMF（對中興的實際增益）未證實，須迭代驗證——對映 soft launch「PMF unproven, iterate before scaling」的精神。 |
| ~~Beta / waitlist~~ | **不適用** | 無網路效應、無多用戶 beta；單客戶。 |
| ~~Public launch~~ | **Gated Expansion（達標才擴張）** | 落地擴張 + 集團 reference 須 Q2/Q3 Gate 達標才觸發，非「day-one full push」。市場窗口雖有限（market-analysis §1.5）但被資料就緒度與買方風險偏好閘控，不可激進全推。 |

**啟動時間軸（launch timeline，對映 go-to-market 技能里程碑格式，但為 POC 季度閘門）**：
- **T-6~0 月（售前）**：演講 → 提案 → 售前資料盤點工作坊 → 簽約（銷售週期 6-9+ 月，MKT-R1）。
- **M0 簽約 + Q1（M1-3）**：資料盤點工作坊（停損點：資料就緒度檢核，product-definition 證偽條件）+ 辦公室效率速贏（最快可見成效，建立信任）。
- **M6 Q2 Gate（關鍵閘門）**：排班/客服 POC 成效對照基準線；達標 → 觸發完整版 E2 + 維運議定；未達標 → 縮題/RECYCLE（financial-model §2.2）。
- **M9 Q3 Gate**：路線報告 + 達標模組確認落地；E1 年約維運啟動。
- **M12 終驗 + 評估**：POC 完成；Year 2 擴張（E2/E3）議定。

**速度校準（speed calibration，dispatch 要求）**：GTM 速度須匹配**產品就緒度**（technical-feasibility：資料底座為最大不確定性、C1 超支機率高）與**市場時機**（market-analysis §1.5：駕駛缺工窗口開啟但引擎商在地化會壓縮窗口）。**裁決：採中速、閘門驅動，不激進**——市場時機支持「現在進場」（駕駛缺工惡化），但產品就緒度（中興資料未知）與買方風險偏好（no-decision 風險高）要求「達標才擴張」的閘門節奏。激進全推會在資料不就緒時崩盤（product-definition 證偽條件）；過慢則錯失窗口並被引擎商在地化打包搶先（market-analysis T2）。

### 6.2 早期採用者取得（Early Adopter Plan）— 單帳戶 = 內部買方逐一說服

go-to-market 技能的「first 100-1000 customers」不適用（單客戶）。本案「早期採用者」= **中興內部的買方委員會成員逐一轉化**（6-13 人，MKT-R1/R4），以及**集團內首批 reference 業者**：
- **他們在哪聚集**：不在外部社群/論壇——在中興的營運會議、董事會、各部門。觸及靠演講+提案+工作坊（§2）。
- **什麼訊息共鳴**：痛點優先（駕駛缺工、成本壓力、知識傳承斷層），非功能優先——對映 go-to-market 技能「pain-first, not feature-first」+ Challenger 把不轉型代價貨幣化（MKT-R4）。
- **什麼 offer 轉化**：**達標才付款 + 資料盤點 Phase 0 先行**（低門檻入場、風險封頂）——對映技能「exclusive access / low-risk trial」，但形式是「先付小錢盤點資料、驗證再擴張」（§3.3/§4.3）。

### 6.3 保守 stance 與草案樂觀的對照（D3）

| GTM 主張 | 本文件保守頭條 | 草案 v1.0 隱含/樂觀 | 證據基礎 |
|---|---|---|---|
| 銷售週期 | 6-9+ 個月、6-13 決策者、最大敵人是 no-decision | §9 隱含「演講推進」、未量化週期 | MKT-R1/R4 [2026-06-04] |
| 定位軸線 | 資料治理+陪跑+風險封頂；演算法軸線禁區 | §9 多處成效% 可能誘導「AI 更強」框架 | product-definition §6；market-analysis §2.6 |
| 真實對手 | 現狀（no-decision 40-60% 流失）| 「他山之石」（隱含對手是落後） | MKT-R4 [2026-06-04] |
| 回收期 | 不承諾固定回收，閘門條件區間 | §5.2-3 隱含 12-18 月回收 | financial-model §5.2；PS-R9 |
| 定價 | 總價值競爭，floor ~180 萬，利潤重心在維運 | §5.1 建議推完整版 ~300 萬 | financial-model §7；market-analysis §2.6 |

### 6.4 定位賭注的證偽條件（Falsification of the positioning bet，dispatch 強制）

**本案 GTM 的整個定位賭注 = 「中興缺資料就緒度與內部 AI 導入量能，故資料治理+陪跑的封裝層是真實且可收費的價值」。此賭注被證偽，若：**

> **Q1 資料盤點工作坊（或售前盡職調查）顯示：中興（或其集團共用 IT）的票證/GPS/班表資料已相當就緒（已串接、有一致主鍵、可匯出至 AI Ready），且具備直接授權 Optibus/Via + 自建薄整合的內部量能與意願。**

一旦此條件成立，連鎖後果（三維同時崩解）：
1. **競爭**：SWITCHING COST RISK 之 Axis-2 優勢由 10-20% 壓至接近零（market-analysis 證偽條件 b）；
2. **財務**：fee compression 防線被擊穿，工程費被合理壓向 120-170 萬負毛利區（financial-model §7.2）；
3. **提案**：地雷一（為何不買 Optibus）的正確回答失去前提，CIO 的「直接買引擎」主張成立（§3.2）。

**緩解（非消除）**：**售前資料盤點工作坊（Phase 0）是此賭注的證據生成器**——在開火前先驗證前提。若工作坊證實資料凌亂，定位賭注成立、彈藥充足；若證實資料乾淨，乙方應**及早調整定位**（轉為「演算法在地化+整合服務」的弱定位，或在 floor price 守不住時退出），而非在錯誤前提上推進到簽約後才發現負毛利。

### Inversion Check
啟動策略與保守 stance 會錯誤，若以下成立：其一，若市場窗口比預期更緊（引擎商+SI 在地化打包在 12 個月內成形，market-analysis T2），則「中速閘門驅動」過於保守，可能在達標前就被搶先進場，此時應加速售前並縮短 Q1-Q2 週期（但受制於中興資料就緒度，加速空間有限）。其二，若中興董事會的風險偏好其實偏激進（要求一年內五題全上生產級並願追加預算，product-definition §8 Inversion 二），則「gated expansion」的保守節奏與買方期待錯位，須備妥完整版敘事（product-definition §8 Second-Order 的雙版敘事）。其三，若定位賭注的證偽條件（資料乾淨）在售前即被發現，則整個啟動策略須在簽約前重構，而非按 Q1-Q4 節奏執行——這是本案最大的「啟動前」風險，須前置到售前工作坊偵測。三者皆須「監控競品在地化 + 售前確認董事會風險偏好 + 售前資料盤點」驗證。

### Second-Order Effects
若啟動策略與保守 stance 正確，第一個下游後果是：**Risk Analyst 的跨維度合成必須把『定位賭注證偽條件（資料乾淨/買方能自建）』設為與 C1（資料超支）並列的最高權重風險**——但兩者方向相反（C1 = 資料太亂導致超支虧損；定位證偽 = 資料太乾淨導致差異化崩解），形成一個「資料就緒度的雙向風險帶」：太亂則成本爆、太乾淨則差異化失，**只有『亂到需要陪跑、但可被工程修復』的中間帶才是本案的甜蜜點**——這是 Risk Analyst 須明確界定的風險結構（呼應 financial-model §9 四條失敗條件之 Q1 共同根節點）。第二，由於啟動策略與報告敘事弧共用結構，**Report Synthesizer 的三份報告須一致呈現『中速閘門驅動 + 達標才擴張』的節奏**，決策者報告不可承諾激進時程、投資人報告不可包裝快速規模化、執行報告須對映 Q1-Q4 閘門里程碑，否則三報告間時程矛盾觸發 narrative-coherence 阻斷缺陷（report-quality-standard）。第三，保守 stance 把草案多處樂觀值並列對照，意味 **Report Reviewer 在品檢時可直接以本文件的「保守頭條 vs 草案樂觀」對照表，逐項驗證最終報告未回退到草案的不可防禦樂觀值**——這使本文件的保守對照成為報告品檢的防回退基準線。

---

## 7. 對下游的交接與矛盾旗標（Handoff & Contradiction Flags）

> 依 communication-protocol，以下為須由 Planning Director 路由 / 其他專家須調和的事項。

**與上游一致性檢查（矛盾旗標）**：本 GTM **未發現與上游的矛盾**。已驗證並對齊：
- 定位鎖定資料治理+陪跑+風險封頂、演算法軸線禁區——與 product-definition §6/§11、market-analysis §2.6/§2.7 Second-Order **完全一致**（PD-CONTRA-1 item 3 硬約束遵守）。
- fee compression 防禦、floor price ~180 萬、利潤重心維運——與 financial-model §7/§4 **完全一致**（PD-RISK-NOTE-1 遵守）。
- 12 個月模型用「單客戶里程碑+維運」非用戶漏斗——與 market-analysis SOM Year 1 = 1 案 **一致**（未捏造多客戶成長）。
- DRT 願景標註 viability 未證實——與 market-analysis MA-R7 caveat、PD-CONTRA-1 item 2 **一致**（願景不踩 DRT 必成）。
- governing 費率 1.3x/NT$30k-pw——與 financial-model §0、PD-ARB-1 **一致**。

**供下游（Planning Director 路由）**：
1. **供 Risk Analyst（最高權重）**：定位賭注證偽條件（資料乾淨/買方能自建）與 SWITCHING COST RISK、fee compression、market-analysis T1 為**同一 Q1 證據節點的風險叢集**，應合成為單一高權重競爭+財務耦合風險，而非分散評估。並注意「資料就緒度雙向風險帶」（太亂則 C1 超支、太乾淨則定位崩解，§6 Second-Order）。
2. **供 Report Synthesizer**：(a) 定位陳述（§1.6）與演算法軸線禁區為**逐頁品檢硬約束**；(b) 提案敘事弧（§3.1）= 決策者報告結構與演講簡報共用；(c) 12 個月模型（§5.4）須誠實呈現 6-9+ 月銷售週期 + 保守 POC 淨虧損 + 維運回收，禁止 SaaS 式包裝；(d) 保守 vs 草案對照表（§6.3）為防回退基準線。
3. **供 Report Reviewer**：以 §6.3 對照表逐項驗證最終報告未回退到草案不可防禦樂觀值（銷售週期、回收期、定位軸線、定價）。
4. **供 Operations Planner**（若需路由）：售前資料盤點工作坊是高投入銷售+交付混合活動（§2/§3 Second-Order）；乙方公司規模須能承受 6-9 月零維運收入 + 150-235 萬墊付（§5 Second-Order）。

**GTM 對中間閘門/最終 verdict 的輸入**：本 GTM **不觸發新的 KILL/HOLD 訊號**——定位有可守的白空間（market-analysis §2.5）、提案有解地雷的彈藥（§3）、定價有 floor 防線（§4）。**但所有 GTM 防禦皆繫於同一前提（中興缺資料就緒度與量能）**，此前提若在 Q1/售前被證偽，GTM 的定位、提案、定價三層防禦同時失效——故 GTM 對 CONDITIONAL GO 的貢獻是「**條件成立則 GTM 可執行**」，條件即 C1（Q1 資料品質報告）+ 一個新增的售前驗證點（確認中興買方結構與內部量能）。建議 Planning Director 在 CONDITIONAL GO 條件中**新增一條售前驗證**：「售前盡職調查確認中興真正守門人非具自建量能之 CIO/集團 IT」。

---

*Go-to-Market Plan v1.0 · Marketing Strategist · 2026-06-04 · 框架變體：單一大客戶 B2B 企業銷售（go-to-market 技能適配）· 信心水準：Medium · 保守立場：銷售週期 6-9+ 月、演算法軸線禁區、總價值定價防禦、草案樂觀值已並列對照 · 定位賭注證偽條件：中興資料就緒/買方能自建 · 與 product-definition/market-analysis/financial-model 一致（無矛盾）*
