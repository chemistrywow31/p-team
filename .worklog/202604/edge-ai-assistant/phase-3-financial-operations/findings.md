# Findings — Phase 3: Financial Operations (Financial Analyst)

## FA-F1: MedEdge 具有顯著優於 HomeEdge 的單位經濟結構
MedEdge 的 SDK 授權定價 ($30K-80K/device model) 是 HomeEdge ($8K-30K) 的 2.7-3.8x。加上 HIS 整合服務費 ($15K-50K/project)，MedEdge 單客戶首年營收可達 $45K-130K，而 HomeEdge 僅 $9.2K-36K。醫療客戶的年維護費 ($6K-20K) 也顯著高於消費電子 ($1.2K-6K)。此定價差異源於醫療場域的合規價值和更低的價格敏感度 (FA-R10, FA-R11)。

## FA-F2: 開發成本結構 — 共用核心節省 40% 但醫療合規增加 30% 成本
技術團隊估算 MedEdge 需 4-5 名工程師 x 14 個月 (expected)，HomeEdge 需 3-4 名工程師 x 10-12 個月。若兩案共用核心 SDK (~40% 可複用)，合計開發成本從獨立開發的 $2.5M-$3.5M 降至 $1.8M-$2.5M。MedEdge 的 HIPAA 合規模組 (12 週 expected) 和 HIS Bridge (12 週 expected) 是主要成本驅動項 (FA-R9)。

## FA-F3: LLM API 轉售經濟學 — 70-85% 毛利率可行
以三級路由策略計算：簡單查詢用 DeepSeek V3.2 ($0.28/$0.42 per MTok)，中等用 GPT-4.1 Nano ($0.10/$0.40 per MTok)，複雜用 Claude Sonnet ($3/$15 per MTok)。假設查詢分佈 60% 簡單/30% 中等/10% 複雜，加權平均成本約 $0.0015/query。以 $0.005-$0.01/query 計費，毛利率 70-85%。但高使用率客戶的複雜查詢比例可能上升，壓縮毛利至 50-60% (FA-R4)。

## FA-F4: B2B 醫療 IT 的 CAC 顯著高於消費電子 B2B
醫療 IT B2B 的 CAC 受三重因素推高：(1) 銷售週期 6-18 個月 (FA-R12, D2)，(2) POC 驗證成本 ($10K-30K/customer)，(3) 法規信任建立需時。估算 MedEdge CAC $25K-40K/customer（含 POC 成本和長銷售週期的人力攤銷）。HomeEdge CAC 較低但仍需 $15K-25K/customer（消費電子 OEM 也有 6-12 個月決策週期）(FA-R1, FA-R2)。

## FA-F5: AI-First SDK 的毛利率目標應設在 60-70%（非傳統 SaaS 的 75-90%）
AI-First B2B SaaS 在 2026 年的合理毛利率目標為 60-70%，因持續的 LLM API 成本和模型維護成本。MedEdge 的毛利率結構較好（高 SDK 授權 + 低 API 佔比），估計可達 65-75%。HomeEdge 毛利率較低（低 SDK 授權 + 較高 API 佔比 + 服務佣金分成），估計 55-65% (FA-R5, FA-R7)。

## FA-F6: 資金需求 — MedEdge 需 $1.5M-2.5M 到首次營收，HomeEdge 需 $0.8M-1.5M
MedEdge 的 14 個月開發期（無營收）+ 6-12 個月銷售週期意味著首次實質營收在 Month 20-26。以 $100-150K/月 burn rate 計，到首次營收需 $2.0M-3.9M 現金。HomeEdge 的 10-12 個月開發 + 6-12 個月銷售，首次營收在 Month 16-24，以 $60-100K/月 burn rate 計需 $1.0M-2.4M。共用核心開發可將合計資金需求降至 $2.5M-4.0M (FA-R6, FA-R9)。

## FA-F7: 損益兩平客戶數 — MedEdge 6-10 家，HomeEdge 15-25 家
以月度營運成本（含維護和支援團隊）估算：MedEdge 月度營運 $80K-120K，需 6-10 家年度付費客戶（年維護 + API 收入 $15K-25K/客戶/年）覆蓋營運成本。HomeEdge 月度營運 $50K-80K，需 15-25 家付費客戶（年維護 + API $3K-6K/客戶/年）覆蓋。MedEdge 的損益兩平更容易達到因為單客戶貢獻高。

## FA-F8: HomeEdge 的商業模式在當前假設下財務不可持續
HomeEdge 的 SAM ($462K/year) 和 SOM Year 3 ($600K) 不足以覆蓋持續的營運成本（年化 $600K-960K）。即使達到 Year 3 SOM 上限 ($800K)，僅勉強覆蓋最低營運成本。此情境下 HomeEdge 需要轉向 freemium + API 用量費 + 服務佣金模式才有可能存活，但此模式的單位經濟尚未驗證 (FA-R8, FA-R11)。

## FA-F9: 兩案並進 vs. 單案聚焦的資金效率差異顯著
若僅聚焦 MedEdge，$2.0M-2.5M seed 可支撐到 Year 2 首批付費客戶。若兩案並進，需 $3.0M-4.0M，但 HomeEdge 的低 SAM 和弱護城河使額外 $1.0M-1.5M 投資的風險回報比極差 (FA-R6, FA-R8)。

## FA-F10: 早期階段現金流極度前置負向
兩案的共同特徵是高前期開發成本（12-14 個月零營收）和長銷售週期（6-18 個月）。最長可能的「零營收期」為 26 個月（MedEdge 悲觀情境：20 個月開發 + 6 個月銷售），此期間累計現金燒毀 $2.6M-3.9M (FA-R9)。

---

# Operations Planner (OP) Findings

## OP-F1: 台灣 AI 人才市場極度緊繃，新創招募面臨半導體產業虹吸效應
台灣半導體產業人才缺口達 34,000 人（2025 年 5 月數據），國發會估計 2028 年勞動力缺口將達 350,000 人。台積電、聯發科等大廠以高薪和穩定性吸引 AI 人才，新創公司在薪資競爭力上處於劣勢。AI 工程師年薪 USD 98.7K（Jobicy），但大廠可提供 20-50% 溢價和股票。MedEdge 招募需預留 20% 薪資溢價並提供 equity compensation。(OP-R7, OP-R8, OP-R5)

## OP-F2: HIPAA 合規首年成本 USD 50K-100K，對新創 burn rate 影響顯著
三個獨立來源交叉驗證 HIPAA 首年合規成本在 USD 50K-100K 範圍（1-50 人企業）。此成本佔 MedEdge MVP 階段月燒率的 10-15%。後續年度維護成本降至 USD 20K-35K。嵌入式醫療裝置的 HIPAA 合規是較新場景，實際成本可能高於基準（缺乏標準化先例）。(OP-R1, OP-R2, OP-R3)

## OP-F3: TFDA 非 SaMD 認定路徑存在但時程不確定
TFDA 2025 年 8 月技術指引將 CADe/CADx 列為需審查範圍，但行政管理功能（排班、掛號）明確不在 SaMD 範疇。MedEdge 的非 SaMD 路徑在技術上可行，但 TFDA 的預審會議等待時間和確認函核發時間存在不確定性（估計 3-6 個月）。若功能擴展至「根據症狀建議科別」可能觸發 SaMD 認定，成本將增加 5-10x。(OP-R17, OP-R11)

## OP-F4: Case A 的法規合規成本是前期投資但創造持久護城河
HIPAA BAA + TFDA 確認函 + PHI 分類器驗證的合計首年成本 USD 80K-165K。此投資一旦完成，後進者需重複相同投入和等待時間（18+ 個月）。合規成本佔比隨營收成長快速下降（Y1: 10-15% → Y3: 3-4%）。法規護城河的持久性取決於合規經驗的隱性 know-how 而非公開文件。(OP-R1, OP-R17, OP-R15)

## OP-F5: Case B 法規合規成本極低但也意味著無護城河
HomeEdge 的首年合規成本僅 USD 14K-33K（台灣 PDPA + 開源授權審查 + 商標），佔 burn rate 不到 5%。低合規門檻使任何競爭者可在 2-4 週內達到同等合規水準。無法規護城河意味著 HomeEdge 的差異化必須完全依賴產品功能和在地化深度。(OP-R12, OP-R13, OP-R14)

## OP-F6: 台灣醫療數位轉型政策環境高度有利
健康台灣深耕計畫（2025-2029）投入 NTD 489 億推動醫療 AI 和數位化。NSTC 智慧醫療計畫 Phase II（2024-2027）和次世代數位健康平台（2024-2027）進一步推動 FHIR 標準化和 AI 應用。此政策環境降低醫療院所 AI 投資的決策風險，但資金主要流向大型機構和 HIS 供應商。(OP-R10, OP-R11)

## OP-F7: LLM API 價格持續下降改善 SDK 的毛利結構
2025-2026 年 LLM API 價格下降約 80%。DeepSeek V3.2 以 $0.14/$0.28 per MTok 提供高品質低成本選項。三級路由策略可將加權平均成本壓至 $0.0015/query。價格下降趨勢有利於 SDK 的雲端轉售毛利，但也降低了以 API 成本作為差異化的可能性。(OP-R9)

## OP-F8: Key Person Risk 是兩案的最大營運單點故障
創辦人為唯一具備全棧 AI + 14 年 DevOps/NLP/LLM 經驗的人。在 5 人 MVP 團隊中，創辦人同時擔任 CTO、架構師和專案管理。任何原因導致創辦人無法工作將使專案陷入 3-6 個月的恢復期。緩解方式：M3 前完成核心架構文件，M6 前培養第二技術負責人。(Internal assessment based on product definition founder profile)

## OP-F9: 消費電子 OEM 的價格敏感度使 Case B 的定價空間極度受限
消費電子 OEM 利潤率 3-8%，對 SDK 授權費的敏感度極高。更關鍵的是存在免費替代品（Google TV + Gemini）。HomeEdge 的 SDK 授權定價 USD 8K-30K/型號可能面臨持續的降價壓力，最終可能被迫轉向 freemium 模式。此趨勢使 Case B 的營收預測具有高度不確定性。(Product Definition — TV, Market Analysis Case B)

## OP-F10: 共用核心策略使兩案並進的邊際成本降低 40%
Technical Architect 估算共用核心（邊緣推論、ASR/TTS、路由、白標框架）節省 31-44 人週（7-10 人月）。若 Case A 先行建立核心，Case B 的額外開發人力僅需 1-2 人（USD 10K-15K/月邊際增加）。但共用核心需要嚴格的模組化設計——Case A 的醫療特定邏輯不能污染共用 API。(Technical Feasibility Cross-Case Comparison)

## OP-F11: 台灣 PDPA 2025 修正案增加資料保護義務但對 MedEdge 的 PHI 本地處理架構影響有限
2025 年 11 月通過的 PDPA 修正案建立 PDPC 並強化資料外洩通報義務。MedEdge 的 PHI 本地處理架構天然降低資料外洩風險（數據不離開裝置）。HomeEdge 收集的家庭行為數據（觀看偏好、語音指令）屬個資，需建立數據使用告知和同意機制。(OP-R12, OP-R13)

## OP-F12: 100x 規模下 MedEdge 的經常性收入模式可持續，HomeEdge 存疑
MedEdge 的 Revenue per Employee 從 Y1 USD 1.7K-3.3K 增至 Y5 USD 12K-20K，顯示正向規模效益。主要驅動力是年維護費（經常性收入）佔比隨客戶累積而提升。HomeEdge 的 Revenue per Employee 成長曲線平緩（Y5 僅 USD 6K-12K），因在地服務 API 維護是線性增長的持續成本。(Internal analysis based on team scaling and revenue models)
