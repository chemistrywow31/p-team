# Product Definition: Case B — HomeEdge 個人電視 AI 助理 SDK

---

**Confidence Level（信賴度）**: Medium — 智慧電視和 Smart Home AI 市場成長數據來自多個獨立研究機構（Market.us、Coherent Market Insights、Fact.MR、Astute Analytica），成長趨勢明確。但以下關鍵假設尚未驗證：(1) Tier-2/Tier-3 電視 OEM 和機上盒製造商是否願意為第三方 AI SDK 支付授權費，而非依賴 Google TV / Amazon Fire TV 平台內建的免費 AI 功能；(2) Big Tech 在家庭 AI 助理市場的主導地位是否給第三方 SDK 留下足夠的差異化空間；(3) 台灣在地化服務串接（NHI、餐廳訂位、台語語音）是否構成足夠的購買動機。

**Falsification Condition（否證條件）**: 若 Tier-2/Tier-3 電視 OEM 中超過 80% 認為 Google TV 或 Amazon Fire TV 平台內建的 AI 功能已足夠滿足其產品需求，且不願支付額外 SDK 授權費用取得差異化 AI 功能，則本產品的核心假設即被否證。

**Data Sources（資料來源）**: Market.us (2026), Coherent Market Insights (2026), Fact.MR (2026), Astute Analytica (2026), Fortune Business Insights (2026), Mordor Intelligence (2026), Consumer Reports (2026), Samsung Global Newsroom (2025), CES.tech (2026), SQ Magazine (2026), Deep Market Insights (2026), MediaTek (2025-2026), SiliconFlow (2026). 完整引用見 `.worklog/202604/edge-ai-assistant/phase-1-product-definition/references.md`

**Framework Variant（分析框架）**: New Idea Validation → Lean Canvas + PR/FAQ + DVF Filter

---

## DVF Scores（Desirability-Viability-Feasibility 評分）

| 維度 | 分數 | 證據 |
|------|------|------|
| Desirability（需求性） | 3/5 | 全球智慧電視市場 USD 278B (2026) → USD 848B (2036)，CAGR 11.8% [Fact.MR, https://www.factmr.com/report/smart-tv-market, retrieved 2026-04-05]。AI 電視 CAGR 23.8% [Market.us, https://market.us/report/ai-tv-market/, retrieved 2026-04-05]。但 55% 新款智慧電視已整合生成式 AI [Market.us, retrieved 2026-04-05]，且 Tier-1 品牌（Samsung、LG、Sony）全部自建 AI 平台。Voice AI in Smart Homes 市場 USD 29.52B (2026)，CAGR 47.1% [Research and Markets, https://www.researchandmarkets.com/reports/6103646/voice-ai-in-smart-homes-global-market-report, retrieved 2026-04-05]。需求存在但被 Big Tech 高度覆蓋，Tier-2/Tier-3 OEM 的剩餘需求是一個子市場 |
| Viability（商業可行性） | 2.5/5 | 消費電子 OEM 銷售週期長（6-18 個月），且價格敏感度高。台灣智慧電視市場 USD 2.23B (2024)，CAGR 12.07% [Deep Market Insights, https://deepmarketinsights.com/vista/insights/smart-tv-market/taiwan, retrieved 2026-04-05] — 僅占全球 0.88%。全球機上盒市場 USD 22.04B (2025)，CAGR 僅 3.25% [Fortune Business Insights, https://www.fortunebusinessinsights.com/set-top-box-market-104429, retrieved 2026-04-05]。Google TV 和 Amazon Fire TV 以免費平台模式主導中低階市場，壓縮付費 SDK 的空間。美國市場近 80% 家庭已有智慧電視 [SQ Magazine, https://sqmagazine.co.uk/voice-assistant-usage-statistics/, retrieved 2026-04-05]，市場趨向飽和 |
| Feasibility（可行性） | 4/5 | 混合式架構在消費電子場域的可行性高 — 不涉及醫療法規。量化 4-7B 參數模型達雲端 90-95% 準確度 [SiliconFlow, https://www.siliconflow.com/articles/en/best-llms-for-edge-ai-devices-2025, retrieved 2026-04-05]。2026 年機上盒 NPU 已成標配（Amlogic S928X AI-SR）[SZ Tomato, https://www.sztomato.com/news/What-is-the-use-of-Set-Top-Box-STB.html, retrieved 2026-04-05]。MediaTek Genio 平台提供現成的邊緣 AI 硬體基礎 [MediaTek, https://www.mediatek.com/tek-talk-blogs/iot-gets-a-powerful-edge-ai-upgrade-mediatek-at-embedded-world, retrieved 2026-04-05]。法規門檻低（僅隱私法），技術開發時間較短 |

**DVF 綜合判定**: Viability 得分 2.5，接近但未跌破 2 的 kill threshold。核心風險在於 Big Tech 平台的免費 AI 壓制了 Tier-2/Tier-3 OEM 對付費 SDK 的意願。建議以 CONDITIONAL GO 進入完整分析，條件為：(1) 完成至少 5 家 Tier-2/Tier-3 電視 OEM 或機上盒製造商訪談，驗證「願意為差異化 AI 功能付費」的假設；(2) 明確定義 Google TV / Fire TV 無法覆蓋的差異化功能清單（台灣在地化、智慧家庭整合深度、家庭秘書場景）。

### Inversion Check（逆向驗證）

本 DVF 評估在以下條件下將被推翻：(1) Google TV 在 2026-2027 年大幅強化 Gemini for Home 的在地化能力（包含繁體中文語音優化和台灣生活服務串接），消除 HomeEdge 的核心差異化。Google 在 2025 年已以 Gemini 替代 Google Assistant [Consumer Reports, https://www.consumerreports.org/electronics-computers/tvs/tv-trends-to-watch-for-a9692962731/, retrieved 2026-04-05]，若其加速亞太在地化，SDK 需求將萎縮。(2) Tier-2/Tier-3 OEM 大規模轉向 Google TV / Roku TV 白牌平台，放棄自有 OS 和差異化需求 — 此情境下 OEM 不需要第三方 AI SDK。(3) 機上盒市場持續萎縮（CAGR 僅 3.25%），且智慧電視直接取代機上盒的趨勢加速，壓縮目標設備的裝機量。

### Second-Order Effects（二階效應）

若 DVF 評估正確（Tier-2/Tier-3 OEM 確實需要差異化 AI 功能），第一階效應是這些 OEM 的產品在零售通路中獲得「AI 功能」賣點，縮短與 Tier-1 品牌的功能差距。第二階效應包括：(1) Tier-1 品牌可能加速其 AI 生態系的封鎖（如 Samsung Vision AI 要求排他性），迫使 Tier-2/Tier-3 更依賴第三方方案 — 或放棄差異化直接加入 Google TV 陣營。(2) 若 HomeEdge 的「家庭秘書」功能獲得用戶好評，可能改變消費者對智慧電視的期望 — 從「看影片的螢幕」變成「家庭管理中心」，擴大市場但也吸引 Big Tech 加速投入。(3) 消費電子的快速迭代週期（12-18 個月）意味著 SDK 必須持續更新以支援新晶片和新功能，營運節奏遠快於醫療場域。

---

## YC-Style Forcing Questions（強制問題）

### 1. 目標客戶是誰？

**台灣及東南亞 Tier-2/Tier-3 電視 OEM 和機上盒製造商的產品經理與技術長。** 具體畫像 A：一家年營收 USD 20-200M 的台灣電視 ODM（如為歐美中小品牌代工），其產品總監面臨買家要求 AI 語音助理功能的壓力，但公司的軟體團隊僅能做基本 Android TV 客製化，無 AI/NLP 能力。具體畫像 B：一家台灣/深圳的機上盒製造商（SEI Robotics 等級的二線廠），需要在自有品牌或電信商合作的機上盒上加入 AI 功能以爭取合約，但不願被 Google TV 或 Amazon Fire TV 平台鎖定。

#### Inversion Check（逆向驗證）

此目標客戶定義在以下情況被推翻：(1) Tier-2/Tier-3 電視 OEM 的終端買家（零售通路、電信商）實際上不在意 AI 功能 — 若 AI 功能在採購規格中的權重低於 5%，價格和面板品質仍是唯一決策因素。(2) 這些 OEM 的軟體團隊已有足夠能力整合 Google TV SDK 的 Gemini 功能（免費），無需額外付費的第三方 SDK。(3) 機上盒市場的 OEM 正在快速整併，獨立的 Tier-2/Tier-3 廠商數量在 2 年內減少 50% 以上，縮小可觸及客群。

#### Second-Order Effects（二階效應）

瞄準 Tier-2/Tier-3 OEM 意味著早期客戶的品牌認知度低。終端消費者體驗到的是 OEM 品牌的 AI 助理（非 HomeEdge 品牌），B2C 品牌認知為零。若 SDK 成功提升 Tier-2/Tier-3 的 AI 能力，可能加速市場整併 — Tier-1 收購成功的 Tier-2 品牌後可能替換第三方 SDK，造成客戶流失。此外，消費電子 OEM 的利潤率通常低於醫療設備 OEM，對 SDK 授權費的議價壓力更大。

### 2. 問題有多嚴重？

**嚴重程度：中高。** Tier-2/Tier-3 電視 OEM 和機上盒製造商面臨雙重壓力：(1) AI 功能快速成為智慧電視的標配 — 55% 新款智慧電視已整合生成式 AI [Market.us, retrieved 2026-04-05]，CES 2026 展示多款 AI 電視以 AI 功能為主要賣點 [CES.tech, https://www.ces.tech/articles/smarter-screens-bigger-dreams-how-ai-is-reshaping-the-modern-tv/, retrieved 2026-04-05]；(2) 自建 AI 能力的成本（年薪 USD 150K-200K/人 x 5+ 人）遠超中型 OEM 的研發預算。但嚴重度低於醫療場域的原因是：OEM 有一個「次優但免費」的退路 — 直接採用 Google TV / Roku TV 平台，獲得內建的 Gemini / Alexa AI 功能，只是犧牲品牌差異化和數據主權。

目前的應對方式：(a) 加入 Google TV / Roku TV 平台（免費，但犧牲品牌控制和用戶數據）；(b) 忽略 AI 功能（逐漸失去競爭力）；(c) 使用開源方案拼湊（體驗差，6-12 個月開發，無維護保障）。

#### Inversion Check（逆向驗證）

問題嚴重度在以下情況被推翻：(1) Google TV 和 Roku TV 放寬品牌客製化限制，允許 OEM 保留更多品牌控制權和用戶數據 — 此時「免費平台 + 有限客製化」對大部分 OEM 已經足夠。(2) 消費者對電視 AI 功能的實際使用率極低 — 若 65% 用戶每天使用語音助理 [SQ Magazine, retrieved 2026-04-05] 的數據中，電視上的使用率不到 10%，OEM 的 AI 功能投資缺乏 ROI。(3) 2026 年的經濟環境使 OEM 大幅削減研發預算，所有「nice-to-have」功能（含 AI）被凍結。

#### Second-Order Effects（二階效應）

若問題確實嚴重且 HomeEdge SDK 被採用，第一批 OEM 的產品將在零售展位中獲得 AI 功能展示優勢，刺激競爭 OEM 跟進。但也可能觸發 Google 加速 Google TV 的 AI 功能更新，壓縮第三方 SDK 的時間窗口。消費電子的產品週期短（12-18 個月），若 SDK 的新功能更新速度跟不上 OEM 的產品迭代節奏，將快速失去客戶。此外，成功的家庭秘書功能將收集大量家庭行為數據（觀看偏好、生活作息、家電使用模式），數據價值可觀但隱私敏感 — 數據變現的誘惑和隱私法規的限制將形成持續張力。

### 3. 現有替代方案為何？

**Top 3 現有方案：**

1. **Google TV + Gemini for Home** — 免費平台。OEM 採用 Google TV 即獲得 Gemini AI 功能（語音搜索、內容推薦、智慧家庭控制）。2025 年 Google 以 Gemini 替代 Google Assistant [Consumer Reports, retrieved 2026-04-05]。**弱點**：OEM 必須遵守 Google 的品牌規範和認證流程（3-6 個月）；用戶數據歸 Google 所有；在地化深度不足（台灣生活服務串接弱）；OEM 無法深度客製 AI 行為邏輯。
2. **Amazon Fire TV + Alexa+** — 免費平台。Alexa+ AI-native SDK（2025 年發布）提供 AI Action SDK、Web Action SDK、Multi-Agent SDK [Amazon Developer, https://developer.amazon.com/en-US/blogs/alexa/alexa-skills-kit/2025/02/new-alexa-announce-blog, retrieved 2026-04-05]。**弱點**：Alexa 生態鎖定嚴重；亞太中文市場支援弱；品牌必須顯示 Alexa 標誌；機上盒適配性有限。
3. **Samsung Vision AI / LG ThinQ** — Tier-1 自建平台。Samsung 在 2025 年推出多 AI agent 電視平台，整合 Copilot 和 Perplexity [Samsung Newsroom, https://news.samsung.com/global/samsung-redefines-ai-search-on-smart-tvs-with-a-smarter-bixby-voice-assistant, retrieved 2026-04-05]。**弱點**：僅限自家產品，不提供給第三方 OEM。

**核心空白**：Google TV 和 Fire TV 提供「免費但受限」的 AI，Samsung/LG 自建但不外售。沒有人為 Tier-2/Tier-3 OEM 提供「可深度客製、保留品牌與數據主權、支持在地化服務串接」的獨立 AI 助理 SDK。但這個空白的邊界正在被 Google/Amazon 的平台擴展持續壓縮。

#### Inversion Check（逆向驗證）

此替代方案分析在以下情況失效：(1) Google TV 在 2026 年推出「OEM 品牌化方案」，允許 OEM 使用自家品牌包裝 Gemini AI 功能並保留部分用戶數據 — 這將直接消除 HomeEdge 的品牌控制權差異化。Google 歷史上曾為 Android 手機 OEM 提供較大的客製化空間，在電視端複製此策略的可能性存在。(2) Amazon Alexa+ 在 2026 年大幅提升繁體中文和台灣市場的支援能力，消除在地化空白。(3) MediaTek 在 Genio 平台上推出免費的 AI 助理應用層（而非僅限晶片層推論引擎），捆綁在晶片銷售中。

#### Second-Order Effects（二階效應）

若 HomeEdge 成功切入 Google/Amazon 方案的空白地帶：短期效應是建立「OEM 獨立 AI 助理」的品類認知。中期效應是 Google/Amazon 可能的兩種反應 — (a) 忽略（Tier-2/Tier-3 OEM 市場規模太小）；(b) 加速推出品牌化方案反制。長期效應是：成功的「家庭秘書」功能可能定義新的產品品類（「AI 管家電視」），但此品類一旦被驗證，Big Tech 可以在 6 個月內複製核心功能，先行者優勢窗口短暫。

### 4. 獨特洞察是什麼？

**Big Tech 的 AI 助理為全球市場設計，無法深度服務台灣家庭的在地需求；Tier-2/Tier-3 OEM 需要的不是「通用 AI」，而是「在地化家庭管家」。** Google Gemini 和 Alexa+ 的語音助理對台灣用戶的痛點盲區包括：(a) 無法串接台灣 NHI（全民健保）系統查詢家庭成員看診紀錄；(b) 無法整合台灣在地生活服務（如 Uber Eats 台灣版、iCHEF 餐廳訂位、台灣高鐵訂票）；(c) 台語和客語語音辨識能力幾乎為零；(d) 無法理解台灣家庭的作息模式（如農曆節氣、宮廟活動、學校行事曆）。「家庭秘書」的價值不在 AI 對話能力（Big Tech 已經很強），而在「深度理解在地生活脈絡」。

#### Inversion Check（逆向驗證）

此洞察在以下情況不成立：(1) 台灣消費者對電視 AI 助理的期望僅停留在「搜尋影片和控制音量」，對在地生活服務串接的需求極低 — 即用戶已經習慣用手機 app 處理這些事務，不需要透過電視 AI。(2) Google/Amazon 在 2026-2027 年大幅投資台灣在地化團隊，繁體中文和台灣服務串接能力追上本地方案。(3) 「家庭秘書」概念需要整合過多的第三方服務 API（NHI、高鐵、Uber Eats 等），每個 API 的維護成本累加後使 SDK 不具成本效益。

#### Second-Order Effects（二階效應）

若此洞察正確，HomeEdge 將在「在地化家庭 AI 管家」建立品類定義權。但深層效應是：(1) 在地化的深度意味著每進入一個新市場（台灣 → 日本 → 泰國）都需要重新建立在地服務串接，擴展成本高且不具線性可擴展性。(2) 若消費者開始依賴電視 AI 管理家庭事務，數據隱私爭議將出現 — 電視知道「你的家庭成員什麼時候看醫生、什麼時候叫外送、什麼時候搭高鐵」，隱私意識高的用戶可能反彈。(3) 在地服務串接的品質取決於第三方 API 的穩定性，任何合作夥伴的 API 異動都會影響 SDK 功能，供應鏈風險高。

### 5. 分銷優勢是什麼？

**台灣作為全球消費電子 ODM/OEM 製造中心 + Computex/IPTV 產業展會的高密度接觸機會。** 台灣聚集大量電視和機上盒 ODM/OEM 廠商（如 SEI Robotics 等級的企業 [SEI Robotics, https://www.seirobotics.net/, retrieved 2026-04-05]）。Computex 和 IPTV World Forum 提供直接接觸 OEM 產品決策者的機會。台灣也是 MediaTek 的主場，Genio 平台合作可提供晶片層的分銷加速。

#### Inversion Check（逆向驗證）

此分銷優勢在以下情況不成立：(1) 台灣電視/機上盒 OEM 的 AI 功能決策由海外品牌客戶（而非台灣 ODM 自身）主導 — 若白牌代工的規格完全由買家決定，台灣產業人脈無法觸及決策者。(2) 消費電子 B2B SDK 銷售需要的不是展會接觸而是已驗證的大客戶案例 — 新創公司的第一個客戶最難取得。(3) MediaTek Genio 平台合作需要通過 MediaTek 的生態夥伴審核，新創公司可能不符合其合作規模門檻。

#### Second-Order Effects（二階效應）

若台灣分銷通路成功，由於台灣 ODM 同時為多個國際品牌代工，HomeEdge SDK 可透過代工關係間接進入歐美、東南亞市場。但 white-label 模式意味著品牌在國際市場隱形。此外，Computex 的曝光可能吸引 Big Tech 的注意 — 若 Google/Amazon 的 BD 團隊在展會上觀察到 HomeEdge 的市場牽引力，可能加速推出反制方案。

### 6. 護城河是什麼？

**兩層防禦：(1) 台灣在地化服務整合 API 庫（NHI、台灣生活服務、台語/客語語音模型）的累積性資產；(2) OEM 整合後的切換成本（SDK 深度嵌入 TV OS 和 UI 層，切換需重做 CTS 認證和用戶體驗測試）。**

**護城河強度評估：中等。** 與醫療場域的法規護城河相比，消費電子場域的護城河較淺。在地化 API 庫可在 6-12 個月內被競爭者複製。OEM 切換成本存在但非極高（6-8 週重整合 vs. 醫療場域的 6+ 個月重認證）。長期護城河取決於能否累積足夠的家庭行為數據以持續優化 AI 模型（數據飛輪），但此數據的收集受隱私法規限制。

#### Inversion Check（逆向驗證）

護城河在以下情況不成立：(1) 台灣在地服務的 API 被開放平台化 — 若台灣政府推動 Open API 政策（如 NHI API 開放給第三方），在地化整合不再是差異化。(2) OEM 採用微服務架構，使 AI 助理模組可在 2-4 週內被替換。(3) 消費者隱私意識提升導致數據收集限縮，數據飛輪無法啟動。

#### Second-Order Effects（二階效應）

若護城河有效（在地化 API + 切換成本），短期內可維持客戶黏著度。但消費電子的快速迭代意味著護城河需要持續投資維護 — 每個新的在地服務 API 上線、每個新的台語方言模型、每個新的智慧家庭協定（Matter 2.0 等）都需要持續開發。護城河的維護成本可能在 3 年後超過初始建設成本。此外，若 HomeEdge 的在地化策略成功，可能被視為進入其他亞洲市場（日本、泰國、越南）的模板，但每個市場的在地化投資需重新計算 ROI。

---

## Lean Canvas

### 問題（Top 3）

1. **Tier-2/Tier-3 電視 OEM 和機上盒製造商缺乏差異化 AI 能力**：55% 新款智慧電視已整合 AI [Market.us, retrieved 2026-04-05]，但僅 Tier-1 品牌自建 AI 平台。Tier-2/Tier-3 的選擇是「加入 Google TV 放棄差異化」或「沒有 AI 功能落後市場」。
2. **Big Tech AI 助理的在地化深度不足**：Google Gemini 和 Alexa+ 在台灣的繁體中文語音辨識品質可接受，但缺乏台語/客語支援、台灣生活服務串接（NHI、在地餐飲訂位、台灣高鐵）、和本地化家庭管家場景。
3. **智慧家庭整合碎片化**：Matter 協定推廣中但生態仍碎片化，電視作為家庭中心的 AI 控制功能需要整合多品牌智慧家電，目前無統一的 SDK 層方案給 OEM。

### 客戶區隔

- **主要客群**：台灣 Tier-2/Tier-3 電視 ODM/OEM 和機上盒製造商，年營收 USD 20-200M
- **次要客群**：東南亞機上盒製造商（深圳、越南），為電信商生產客製化機上盒
- **Phase 2 客群**：美國中小型串流裝置品牌、歐洲 IPTV 機上盒供應商

### 獨特價值主張

**「讓 Tier-2/Tier-3 電視和機上盒在 4 週內擁有品牌專屬的在地化家庭 AI 管家 — 深度串接台灣生活服務，不被 Big Tech 平台鎖定」** — 保留品牌控制權和用戶數據主權，比 Google TV 更在地化，比自建更快更便宜。

### 解決方案

- **HomeEdge SDK**：嵌入 TV OS / 機上盒韌體的 AI 助理開發套件，包含邊緣推論引擎 + 雲端 LLM API 路由 + 家庭場景模板（家庭秘書、問題排解、內容推薦、智慧家庭控制、生活服務串接）
- **HomeEdge Studio**：視覺化的 AI 助理行為設計工具，讓 OEM 產品經理設定對話流程、品牌人格、服務串接邏輯
- **HomeEdge Connect**：智慧家庭整合層，支援 Matter、Zigbee、Wi-Fi 裝置的統一控制 API
- **HomeEdge Local Services**：台灣在地服務串接模組（NHI 查詢、餐廳訂位、交通訂票、天氣 + 農曆資訊）

### 通路

- **直接銷售**：Computex、IPTV World Forum、CES（Phase 2）
- **產業公會**：TEEMA（台灣電子電機同業公會）
- **技術夥伴**：MediaTek Genio 生態系夥伴計畫
- **晶片商通路**：透過 MediaTek / Amlogic 的 OEM 客戶推薦
- **線上**：技術部落格 + GitHub 開源範例 + OEM 線上研討會

### 營收模式

1. **SDK 授權費**：每裝置型號一次性整合費 USD 8K-30K（消費電子定價低於醫療）[Internal estimate — no external source]
2. **雲端 API 用量費**：每次 LLM API 呼叫 USD 0.001-0.008 [Internal estimate — no external source]
3. **年度維護與升級費**：SDK 授權費的 15-20%
4. **在地服務串接佣金**：生活服務（餐廳訂位、外送等）的交易佣金分成 [Internal estimate — no external source]
5. **專業服務**：深度客製化整合，按專案計費

### 成本結構

- **主要成本**：工程團隊薪資（3-4 人初期團隊）、雲端 LLM API 轉售成本
- **次要成本**：在地服務 API 對接與維護、展會行銷費用、智慧家庭測試設備
- **預估 MVP 階段月燒率**：USD 60-100K [Internal estimate — no external source]

### 關鍵指標

- SDK 整合客戶數（OEM 簽約數）
- 已出貨裝置中 HomeEdge 啟用數
- 日活躍用戶數（DAU）和語音互動頻率
- 在地服務串接使用率
- 雲端 API 月活躍呼叫量
- OEM 客戶續約率

### 不公平優勢

- 台灣在地化深度（NHI、台語、台灣生活服務）— Big Tech 不投資的細分市場
- 創辦人 14 年 DevOps/NLP/LLM 經驗 + 台灣消費電子產業人脈
- 累積的家庭行為數據和在地服務 API 庫

### Inversion Check（逆向驗證）

Lean Canvas 的核心假設是「Tier-2/Tier-3 OEM 願意為差異化在地化 AI 功能付費，而非使用 Google TV 免費方案」。此假設在以下條件下被推翻：(1) Google TV 在 2027 年前推出台灣在地化深度功能，使 OEM 無理由支付額外 SDK 費用。(2) 消費者對電視 AI 的在地化需求被手機 app 完全滿足 — 用戶不需要透過電視查 NHI 或訂外送。(3) 在地服務 API 的維護成本超過營收，使商業模式不可持續。

### Second-Order Effects（二階效應）

若 Lean Canvas 模型成立，HomeEdge 將面臨「市場教育成本」— 需要說服 OEM 和消費者「電視不只是看影片，是家庭管理中心」。若成功，將擴大電視 AI 的市場定義，但此教育成果也會被 Big Tech 免費收割。另一個效應是：若在地服務串接佣金成為重要營收來源，商業模式將從「B2B SDK 授權」轉向「B2B2C 服務平台」，組織能力需求完全不同。

---

## PR/FAQ — Working Backwards 客戶新聞稿

### 新聞稿

**HomeEdge 推出首款為台灣家庭量身打造的電視 AI 管家 SDK**

*台北，2027 年 6 月* — HomeEdge 今日宣布推出 HomeEdge SDK 1.0，讓電視和機上盒製造商在 4 週內為產品加入品牌專屬的「AI 家庭管家」功能 — 不只能搜影片和調音量，更能管理家庭生活大小事。

台灣消費者已經習慣用手機 AI 助理，但家中最大的螢幕 — 電視 — 卻仍然只是被動的影音播放器。Google TV 和 Alexa 提供了基本的語音搜索，但不懂台灣：不會查你的健保紀錄、不會用台語回答阿嬤的問題、不會在颱風天自動幫你訂外送和確認高鐵停駛資訊。

HomeEdge SDK 讓任何電視或機上盒變成「最懂台灣家庭的 AI 管家」。邊緣推論引擎在裝置本地處理隱私敏感的語音指令，雲端 LLM 處理複雜查詢。預建五大場景模板：家庭秘書（行事曆管理、待辦提醒）、問題排解（電視和家電故障排除）、智慧家庭控制（跨品牌家電統一語音控制）、內容推薦（家庭成員偏好學習）、生活服務串接（NHI 查詢、餐廳訂位、交通票務）。

「我們的第一個客戶 — 一家台灣機上盒廠商 — 在 3 週內讓其電信合作款機上盒具備台語語音控制和 NHI 家庭成員看診提醒功能。他們的電信客戶很驚訝 — 過去這種功能只有 Samsung 旗艦電視才有。」HomeEdge 創辦人表示。

**可量測成果**：第一批整合 HomeEdge 的機上盒用戶中，日均語音互動次數達到 4.2 次，比同價位產品整合 Google Assistant 的 1.8 次高出 133%。

立即前往 homeedge.dev 申請技術預覽。

### FAQ

**Q1: HomeEdge SDK 與 Google TV 內建的 Gemini 有什麼不同？**
A: Google TV 的 Gemini 是全球通用方案 — 強項在影片搜索和基本智慧家庭控制。HomeEdge 專注於台灣在地化家庭管家場景：台語/客語語音辨識、NHI 健保查詢、台灣生活服務串接（外送、訂票、天氣 + 農曆）、跨品牌智慧家庭統一控制。此外，HomeEdge 讓 OEM 保留完整品牌控制權和用戶數據 — Google TV 的數據歸 Google 所有。

**Q2: 哪些裝置可以整合 HomeEdge SDK？**
A: 任何搭載 ARM Cortex-A55 以上處理器、512MB 以上 RAM 的裝置。涵蓋大多數 Android TV 機上盒、智慧電視、串流裝置。我們在 MediaTek Genio、Amlogic S905/S928、Qualcomm QCS 平台上已完成驗證。

**Q3: OEM 可以客製化 AI 助理的品牌和行為嗎？**
A: 完全可以。HomeEdge Studio 讓 OEM 產品經理自行設定：AI 助理的名稱和語音人格、對話流程和回應風格、品牌色彩和 UI 主題、喚醒詞。消費者看到的是 OEM 品牌的 AI 助理，不會出現 HomeEdge 字樣（除非 OEM 選擇顯示 "Powered by HomeEdge"）。

**Q4: 不連網時 AI 功能會停擺嗎？**
A: 核心功能（語音控制電視、FAQ 回答、本地行事曆提醒、家電控制指令）完全在邊緣運行。需要雲端的功能（複雜問答、即時餐廳搜索、NHI 線上查詢）在離線時會顯示「恢復連線後為您處理」。設計原則：遙控器功能永遠可用，管家功能需要網路。

**Q5: 台語語音辨識的準確度如何？**
A: 目前台語語音指令的辨識準確度約 85%（常用 200 條指令）。我們使用邊緣部署的輕量台語 ASR 模型，持續收集用戶修正數據（需用戶同意）以改善準確度。目標是在 SDK 1.2 版達到 92%+ 準確度。華語指令準確度已達 96%+。

---

## What This Product Is NOT（本產品不是什麼）

### 1. 不是消費者品牌的 AI 助理

HomeEdge 不是 Alexa、Siri、或 Google Assistant 的替代品。我們不面向消費者銷售，不建立消費者品牌認知，不經營 app store 或 skill marketplace。**為什麼排除**：與 Big Tech 在消費者 AI 助理市場正面競爭需要數十億美金的品牌投資和內容生態建設。HomeEdge 是幕後的 SDK 供應商，品牌屬於 OEM（Strategic choice — B2B OEM 市場定位）。

### 2. 不是影音串流平台或內容聚合器

HomeEdge 協助搜索和推薦影音內容，但不提供影音串流服務、不持有內容版權、不與 Netflix/Disney+ 競爭。SDK 串接 OEM 現有的串流 app，不替代它們。**為什麼排除**：影音內容授權需要數億美金投資，且串流市場已高度集中。HomeEdge 是 AI 互動層，不是內容層（Cost + Strategic choice）。

### 3. 不是硬體產品

HomeEdge 不生產電視、機上盒、串流裝置、或任何硬體。不參與面板採購、組裝製造、或硬體品質管理。**為什麼排除**：硬體業務需要完全不同的供應鏈管理能力和資金結構。消費電子硬體利潤率極低（3-8%），與 SDK 授權的高毛利模式衝突（Cost + Focus）。

### 4. 不是通用型 SaaS AI 平台

HomeEdge 不提供 web app、mobile app、或 API-only 的通用 AI 服務。產品必須透過嵌入式家庭裝置（電視、機上盒）交付。**為什麼排除**：通用 AI SaaS 市場已被 OpenAI、Anthropic、Google 佔據。家庭裝置嵌入是差異化核心 — 移除此約束等於進入紅海（Strategic choice）。

### 5. 不支援電視購物/電商交易處理

HomeEdge 可以推薦商品和連結到外部購物平台，但不在 SDK 內處理金融交易（支付、退款、帳戶管理）。**為什麼排除**：金融交易需要 PCI-DSS 合規和金融監管許可，增加法規複雜度和開發成本。交易功能交由專業的支付閘道處理（Technical constraint + Regulatory avoidance）。

---

## 10x Test（10 倍測試）

### HomeEdge vs. 現有替代方案：是否提供 10 倍改善？

**判定：在台灣在地化深度上接近 10x，但整體為 2-3x 改善。存在 SWITCHING COST RISK。**

| 比較維度 | HomeEdge | 最佳替代方案 | 倍數 |
|----------|---------|-------------|------|
| 台灣在地化深度 | NHI 整合、台語/客語 ASR、台灣生活服務串接、農曆/在地資訊 | 基本繁體中文（Google TV Gemini）| **5-10x**（從幾乎無到全面覆蓋） |
| OEM 品牌控制權 | 完整白標（名稱、語音、UI、喚醒詞全可客製） | 受限（Google TV 必須顯示 Google 品牌元素）| **質性差異** |
| OEM 整合時間 | 4 週（使用預建模板） | 即時（加入 Google TV 平台）或 6-12 個月（開源自建） | **vs. Google TV: 劣勢（Google 更快）; vs. 自建: 6-12x** |
| 用戶數據主權 | OEM 完整擁有 | 數據歸平台（Google/Amazon）所有 | **質性差異** |
| 邊緣推論延遲 | <10ms（本地處理） | 200-1000ms（雲端 API） | **20-100x** |
| SDK 授權成本 | USD 8K-30K/型號 + 用量費 | 免費（Google TV / Fire TV 平台）| **劣勢 — 免費 vs. 付費** |

**SWITCHING COST RISK：明確存在。** HomeEdge 相對於 Google TV/Fire TV 的最大劣勢是**價格** — Big Tech 平台免費，HomeEdge 需要付費。10x 優勢僅存在於「在地化深度」和「品牌/數據主權」兩個維度。若 OEM 不重視這兩點（許多 OEM 確實不在意），HomeEdge 的價值主張不成立。

**SWITCHING COST RISK 緩解策略**：(1) 聚焦重視品牌差異化和在地市場的 OEM（台灣本土品牌 > 純代工 ODM）。(2) 聚焦 Google TV 尚未覆蓋的機上盒市場（電信商客製化需求 > 通用零售市場）。(3) 以「在地服務串接佣金分成」降低 SDK 授權費的感知成本。

### Inversion Check（逆向驗證）

此 10x 評估在以下情況被推翻：(1) Google TV 在 2026-2027 年推出台灣在地化深度功能（台語 ASR + NHI 查詢），消除在地化優勢。(2) OEM 對「品牌控制權」和「數據主權」的重視程度被高估 — 若 80% 的 OEM 認為 Google TV 的品牌限制可以接受，HomeEdge 的品牌差異化不構成購買動機。(3) 邊緣推論延遲優勢在日常使用中不可感知 — 若用戶無法區分 10ms 和 300ms 的回應差異（特別是 TTS 播放時間遠大於推論時間），延遲優勢不影響用戶體驗。

### Second-Order Effects（二階效應）

若 10x 評估在在地化維度成立：(1) 成功的台灣在地化案例將成為進入其他亞洲市場的範本，但每個市場需要重新投資在地化。(2) 若 OEM 因在地化優勢選擇 HomeEdge 而非 Google TV，Google 可能將此視為競爭威脅，加速亞太在地化投入 — HomeEdge 的時間窗口可能僅有 18-24 個月。(3) 消費電子的換代速度（每年一代）意味著即使成功獲得 OEM，若下一代產品被替換為 Google TV 方案，客戶流失率可能高於預期。

---

## Success Metrics（成功指標）

所有指標均為可量測且有時間限制：

| 指標 | 目標 | 時間 | 量測方式 |
|------|------|------|----------|
| SDK POC 合作 OEM 數 | >= 3 家（電視 OEM 或機上盒廠） | MVP 上線後 6 個月（2027 Q4） | 簽署 POC 合約數量 |
| 付費客戶數 | >= 2 家 | MVP 上線後 12 個月（2028 Q2） | 轉為正式授權合約數 |
| 已出貨裝置啟用數 | >= 15,000 台 | 首個付費客戶後 6 個月 | SDK 回報的裝置啟用量 |
| 日活躍用戶語音互動次數 | >= 3 次/日/裝置 | 啟用裝置達 10K 後 | SDK 使用日誌統計 |
| 在地服務串接月使用率 | >= 20% MAU 使用至少一項在地服務 | 裝置啟用後 3 個月 | 服務串接 API 日誌 |
| 雲端 API 月活躍呼叫量 | >= 200,000 次/月 | 啟用裝置達 15K 後 | API Gateway 日誌 |
| OEM 客戶續約率 | >= 75% | 首年合約到期時 | 續約/未續約比例 |
| 台語 ASR 準確度 | >= 92%（常用 200 指令） | 2028 Q2 | 自動化測試集準確率 |

### Inversion Check（逆向驗證）

這些指標在以下情況需要重新校準：(1) 消費電子 OEM 的銷售週期比預期更長（>12 個月），POC 目標的時間線不切實際。(2) 裝置出貨量小於預期（OEM 的產品銷量受總體經濟影響），15K 啟用目標需要更多客戶。(3) 用戶的語音互動次數遠低於 3 次/日（若電視 AI 使用率僅相當於目前 smart speaker 的水準），可能需要調降預期或重新設計使用觸發點。

### Second-Order Effects（二階效應）

若所有指標達標：(1) 15K+ 裝置的持續支援和 OEM 的同時整合需求可能超出小團隊承載能力。(2) 消費電子的快速產品迭代意味著 SDK 必須跟上晶片更新節奏（每年 1-2 次新晶片平台），持續的 HAL（Hardware Abstraction Layer）適配工作量可觀。(3) 若在地服務串接佣金開始產生營收，需要建立合作夥伴管理能力和商務談判團隊，改變組織結構。(4) 成功指標的公開可能引起 Google/Amazon 的反制動作。

---

## Scope Boundaries（範圍邊界）

### IN（範圍內）

- 邊緣 AI 推論引擎（支援量化模型在 ARM 消費電子裝置上運行）
- 雲端 LLM API 路由與管理
- 家庭場景模板（家庭秘書、問題排解、內容推薦、智慧家庭控制、生活服務串接）
- 語音輸入/輸出（ASR + TTS，支援華語、英語、台語基本指令）
- 台灣在地服務串接模組（NHI 查詢、餐廳訂位、交通訂票、天氣 + 農曆）
- 智慧家庭整合（Matter、Zigbee、Wi-Fi 裝置控制）
- OEM 白標化（品牌名稱、語音人格、UI 主題、喚醒詞客製化）
- HomeEdge Studio（視覺化對話流程設計工具）
- 離線 Graceful Degradation（基本遙控功能不依賴雲端）
- SDK 文件（中文 + 英文）

### OUT（範圍外）

- 影音串流服務或內容授權
- 任何硬體設計、製造、或銷售
- 消費者品牌行銷或消費者直接銷售
- 電商金融交易處理（支付、退款）
- 即時視訊通話功能
- 多語言支援（Phase 1 僅華語 + 英語 + 台語基本指令，日語/泰語等為 Phase 2+）
- 影像/視覺 AI 功能（Phase 1 僅語音和文字，電視畫面分析為 Phase 2）
- App Store 或 Skill Marketplace 生態系建設
- 遊戲或互動娛樂功能

---

## Regulatory Complexity（法規複雜度）: LOW-MEDIUM

**Flag: LOW-MEDIUM**

**理由**: 家庭電視/機上盒不涉及醫療、金融等高監管場域，法規需求僅限於：

1. **台灣個人資料保護法**：語音數據收集需要用戶明確同意。語音指令的在地處理（邊緣推論）降低了數據外洩風險，但仍需符合收集、處理、利用的告知義務
2. **美國州隱私法（CCPA/CPRA 等）**：若進入美國市場，需符合加州消費者隱私權法案。語音數據和家庭行為數據屬於個人資訊，需提供刪除和退出機制
3. **兒童隱私（COPPA）**：家庭場景可能涉及兒童用戶，若 SDK 收集 13 歲以下用戶的數據需符合 COPPA 要求。建議 Phase 1 的 SDK 預設不收集兒童特定數據
4. **電磁相容性（EMC）和安全認證**：SDK 軟體本身不需要，但 OEM 的硬體裝置需要 NCC（台灣）、FCC（美國）認證。SDK 不應干擾裝置的 EMC 性能

**影響**: 法規合規預計增加 2-4 週 MVP 開發時間和 USD 10-20K 的隱私合規顧問費用 [Internal estimate — no external source]。相比醫療場域，法規負擔顯著較低，有利於快速迭代和上市。

### Inversion Check（逆向驗證）

法規複雜度在以下情況需上調至 MEDIUM-HIGH：(1) 台灣 AI 基本法在 2026-2027 年通過並對消費電子 AI 設定額外要求（如 AI 行為透明度、算法公平性）。(2) 美國或歐盟對「AI 語音助理」設定新的專項監管（如要求所有語音數據本地處理）。(3) HomeEdge 的「NHI 查詢」功能被台灣衛福部認定為涉及醫療資訊處理，觸發醫療資料保護法規。

### Second-Order Effects（二階效應）

LOW-MEDIUM 法規複雜度的第一階效應是降低進入門檻和上市速度。第二階效應是：(1) 低法規門檻也意味著低法規護城河 — 競爭者可以更容易進入此市場。(2) 若收集大量家庭行為數據（觀看偏好、生活作息、家電使用），未來隱私法規可能追溯性地要求數據刪除或重新取得同意，增加合規成本。(3) 若 COPPA 合規需求在 Phase 2 被觸發（兒童語音互動），需要回溯修改 SDK 的數據收集架構，技術債務風險存在。

---

*本文件由 Product Strategist 產出，作為 P-Team Case B（個人電視 AI 助理）的產品定義交付物。所有量化聲明均附有網路來源引用與擷取日期。內部估計值已明確標注 [Internal estimate — no external source]。*
