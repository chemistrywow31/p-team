# Product Feasibility Report — Decision-Maker Variant

**Product concept：** 繁中 AI 實作者付費會員制社群
**Prepared by：** P-Team（single-agent fallback run）
**Date：** 2026-04-19
**Length：** 3 pages target
**Verdict：** **CONDITIONAL GO**

---

## Executive Summary（~700 字）

P-Team 完成針對「AI 社群經營需求與市場」之可行性評估。任務詮釋為：於繁體中文市場（台灣為主戰場，大中華為次）建立一個付費會員制的 AI 實作者社群，服務中階實作者（已超越 ChatGPT 基本使用、正把 RAG / Agent / 本地 LLM 落地於工作與副業的開發者、PM、顧問、獨立創作者）。

**市場機會評級：3.0/5（Medium-High）。** 全球線上社群平台市場 USD 6.5B（2025），預估 2033 達 USD 15.2B，CAGR 10.2%（Verified Market Research, 2026-04-19）。全球創作者經濟 USD 250B（2025）→ USD 480B（2027，Goldman Sachs）。GenAI 採用率：65% 組織；ChatGPT 週活 900M（2026-02）。繁中 FB AI 社群合計逾 100 萬成員，去重活躍 20-35 萬，證實需求規模存在。競爭密集但繁中中階付費社群為空白：Skool / Circle / Discord 主戰場為英文；FB 社群提供免費但訊號淹沒；Hahow 提供課程但無社群。

**10x 定位成立（對 FB 免費社群）**：付費門檻過濾噪音比 ~10x、結構學習 10x+、Peer Review 10x+。**僅 1.5x 對英文 Skool**，差異在語言 + 在地情境。

**可行性評分：2.95/5**
- 市場吸引力 3.0（規模充足，繁中付費驗證缺）
- UX 可行性 3.8（設計清晰）
- 技術可行性 4.2（Circle 託管降險）
- 財務可行性 2.5（虧損期長）
- 營運可行性 2.8（創辦人單點風險）
- 競爭護城河 2.0（弱，依賴語言與在地關係）

**核心風險（加權最高 3 項）**：
1. 創辦人內容產能耗竭（概率 High、衝擊 High）— R2
2. 繁中市場付費意願不足驗證（概率 High、衝擊 High）— R1
3. GenAI 工具內建社群（ChatGPT Team Rooms）技術替代（概率 Medium、衝擊 High）— R4

**財務輪廓（基本情境）**：Y1 淨損 NTD -1.6M（350 會員平均），Y2 淨利 NTD +4.8M（1,200 會員），Y3 淨利 NTD +8-10M（3,000 會員）。損益兩平於 Y2 Q2。**啟動資本需求 NTD 3M（USD 96K）** 含 18 個月跑道。

**CONDITIONAL GO 條件（5 項強制性）：**
1. 上線前 Landing Page 預售 60 天，至少 50 人預付 NTD 500；否則 KILL
2. MVP 首 90 天月流失 < 8% 且 D30 保留 > 65%；否則 HOLD
3. 啟動團隊 ≥ 2 人（創辦人 + 運營）
4. 啟動資本 ≥ NTD 3M
5. 每季檢視 GenAI 工具內建社群威脅；2027 年之前若 Claude / ChatGPT 免費推出類似功能，啟動 re-positioning

## 關鍵決策點

- **立即要走 vs 等**：等 Q4 2026 前完成 Pre-sale 驗證即可。若預售達標 → GO；不達標 → KILL。
- **要不要自建**：不要。MVP 用 Circle（$89-360/月），12 個月後若會員 >2,000 再評估自建。
- **要不要英文版**：不要（Y1-Y2）。聚焦繁中以建立 category leader 地位。

## 下一階段建議

- 4 週內產出：Landing Page + 電子報首三期 + 產品介紹影片
- 8 週內啟動：60 天預售驗證
- 若通過：立即招募運營合夥人，T-16 週啟動 GTM

## 附錄

- 完整財務模型：`deliverables/financial-model.md`
- 風險矩陣與緩解：`deliverables/risk-assessment.md`
- 執行計畫：`deliverables/reports/execution-report.md`
- 受限事項：本 run 為 single-agent fallback，評審深度受限。重跑時建議授權 Agent tool 以啟動完整 p-team。
