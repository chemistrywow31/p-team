# Risk Assessment — 繁中 AI 實作者付費社群

**Owner:** Risk Analyst
**Date:** 2026-04-19
**Framework variant:** Pre-Mortem + Adversarial Threat Modeling + Weighted Verdict
**Confidence Level:** High — 風險矩陣來源於跨六個維度已產出分析
**Falsification Condition:** 若 MVP 前 90 天驗證數據顯示「付費轉換率 > 2%、月流失 < 6%」，高風險評級可降級。

---

## 1. 風險矩陣（10 主要風險）

| # | 風險 | 類別 | 概率 | 衝擊 | 加權 |
|---|-----|------|-----|-----|-----|
| R1 | 繁中市場付費意願不足 | 市場 | H | H | 9 |
| R2 | 創辦人內容產能耗竭 | 營運 | H | H | 9 |
| R3 | FB 免費社群慣性壓制 | 市場 | H | M | 6 |
| R4 | GenAI 工具內建社群功能（ChatGPT Team Rooms / Claude Workspaces） | 技術替代 | M | H | 6 |
| R5 | Circle 平台調價或 API 變更 | 技術依賴 | M | M | 4 |
| R6 | 英文 Skool/Discord 推繁中版正面進攻 | 競爭 | M | H | 6 |
| R7 | 台灣 AI 基本法含付費社群內容審核 | 法規 | L | M | 2 |
| R8 | Peer Review 機制會員排斥 | UX | M | M | 4 |
| R9 | CAC 因廣告競爭通膨導致 LTV:CAC 崩壞 | 財務 | M | H | 6 |
| R10 | 個資 / 金流合規失誤引發信任危機 | 合規 | L | H | 3 |

總加權風險：**55 / 100**（滿分皆 H×H = 9×10 = 90）→ **中高風險**

## 2. Paranoid Scanning（非直接風險）

- 技術位移：開源 LLM 個人化達到實用，使用者自建 AI 助理取代付費社群「問人」需求
- 文化移轉：AI 熟練度普及後，中階實作者標籤失效
- 地緣政治：台海局勢影響創辦人外派或人才流失
- 平台政策：Meta / LINE 對台灣 AI 社群內容審核趨嚴，影響 GTM 漏斗

## 3. Pre-Mortem（假設 3 年後失敗，回溯原因）

若 2029 年本產品關閉，最可能的 3 個死因：

1. **創辦人耗竭（40%）** — Y2 H1 個人健康或動力崩，無法維持週節奏，會員流失加速至 >10%/月
2. **競爭者以免費 + 企業背書壓制（30%）** — Claude / ChatGPT 內建社群 + OpenAI 官方 ambassador 計畫，第三方社群被邊緣化
3. **市場擴張失焦（20%）** — Y2 末擴張到「接案 + 課程 + 職缺板」但每項都做不精，產品稀釋

## 4. 緩解措施映射

| 風險 | 緩解 |
|------|-----|
| R1 | MVP 前 Landing Page 預售驗證；若預售率 < 3% 退回 KILL |
| R2 | Y1 Q3 引入運營合夥人或 Community Leaders；創辦人休假保險（14 天 backup 條款） |
| R3 | Contrast marketing：「60 秒審核」為保護時間訊息 |
| R4 | 季度監控 GenAI 工具社群功能演進；若 ChatGPT Team Rooms 免費推出，2026 Q4 觸發產品重定位 |
| R5 | 每月匯出資料 S3；Y2 評估自建輕量層 |
| R6 | 加深繁中 + 台灣情境護城河；KOL 綁定 3-5 位長期合作 |
| R7 | 法務顧問半年 review；內容預審流程 |
| R8 | 首月可選（非強制）；觀察採用率決定是否強制 |
| R9 | 投放預算上限硬管控；若 CAC > NTD 8,000 連 2 個月暫停 |
| R10 | Stripe + SOC 2（Circle）；隱私政策 3 版本，DPO 聯絡窗口 |

## 5. Feasibility Verdict

**加權可行性評分：2.95 / 5**

- Market Attractiveness 3.0（CAGR 10.2% 強，繁中付費驗證缺）
- UX Viability 3.8（設計清晰，未驗證）
- Technical Feasibility 4.2（Circle 托管降險）
- Financial Viability 2.5（虧損期長，依賴精準執行）
- Operational Viability 2.8（創辦人單點風險）
- Competitive Moat 2.0（護城河弱，語言 + 在地關係暫時）

**整體判定：CONDITIONAL GO**

條件（每項可證偽）：
1. MVP 前 Landing Page 預售 60 天，至少 50 人付預付金 NTD 500，否則降級 KILL
2. MVP 首 90 天：月流失 < 8% 且 D30 保留 > 65%，否則觸發 HOLD / RE-plan
3. 啟動前團隊必須至少 2 人（創辦人 + 運營），否則 HOLD 至招募完成
4. 啟動資本 ≥ NTD 3M（含 18 個月跑道），否則不啟動
5. 啟動後每季檢視 GenAI 工具內建社群威脅；若 Claude/ChatGPT 免費推出類似功能，啟動 re-positioning

## Inversion Check

若下列真，則 CONDITIONAL GO 不成立：(1) MVP 預售 < 20 人 → 市場冷；(2) 首 90 天流失 > 10% → 產品設計錯；(3) 創辦人 30 天內無法維持每週 30 小時投入 → 執行力不足。三者皆可用 90 天 MVP 驗證，不需硬 commit 全資本。

## Second-Order Effects

若本產品 CONDITIONAL GO 通過並 Y1 達成保守情境（150 付費），即使未達基本情境（350），仍會形成「繁中中階 AI 實作者群體」的社會證據（social proof），引發媒體報導、企業合作邀約、其他 KOL 追隨開設類似社群。這些連鎖效應會在 Y2 顯著放大 TAM 教育成果；但也意味若本產品挫敗（KILL），可能引發「繁中 AI 社群付費不可行」的市場信號，對後繼者造成 3-5 年陰影。**此風險內含社會責任成分，團隊需認知。**

## 引用

- 所有前述交付物（product-definition、market、ux、technical、financial、operations、gtm）
- Recurly / Churnkey 2025 留存基準
- Paranoid Scanning 依 strategic-thinking-patterns rule 產出
