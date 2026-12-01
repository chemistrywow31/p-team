# Technical Feasibility — 繁中 AI 實作者付費社群

**Owner:** Technical Architect
**Date:** 2026-04-19
**Framework variant:** Build-vs-Buy + 架構選項評估
**Confidence Level:** High — 三條候選路徑皆有既成案例可對照
**Falsification Condition:** 若 MVP 需求涵蓋「自建匹配演算法 / 專屬 LLM Agent / Proprietary 金流」，Buy 方案失效，需重估自建成本。
**Data Sources:** Circle/Skool/Mighty Networks 定價 2026-04-19；Recurly 訂閱基準；團隊架構經驗。

---

## 1. 架構選項

### Option A：Circle 託管（推薦 MVP）

- **Stack：** Circle.so Professional ($89/月) → Enterprise ($360/月) + Stripe + Zoom + Notion（知識庫）
- **優勢：** 4 週內上線；付費訂閱、討論、活動、直播、Email、移動 App 全內建；SOC 2 合規
- **劣勢：** 每會員成本 $89-360 固定 + 4% 交易費；UI 客製受限；資料綁定於 Circle
- **適用：** MVP 第 1 年全程

### Option B：Skool 託管

- **Stack：** Skool $99/月 單一定價 + 2.9% 交易費
- **優勢：** 遊戲化（徽章、排行榜、積分）天生符合「進度可見」需求；Alex Hormozi 生態系帶流量
- **劣勢：** 彈性差（不能自訂分區邏輯）；主題文化偏美式創業；API 封閉
- **適用：** 若願意捆綁 Hormozi 方法論；不建議作為繁中主戰場

### Option C：自建（Django/Rails + Tailwind + Stripe + LiveKit）

- **Stack：** Next.js + Postgres + Redis + LiveKit（live）+ Stripe + AWS
- **成本：** 初期 6-9 個月開發費用 NTD 300-500 萬；維運 NTD 20-30 萬/月
- **優勢：** 完全掌控；可差異化功能（例：Agent 託管、本地 LLM 整合、專屬 Peer Review 流）
- **劣勢：** 時間／成本 3-4x；第 1 年會員數不足以攤提成本；技術債累積
- **適用：** 第 3 年後若要做獨特功能（例：社群內建 AI copilot、整合 Hugging Face）

### 推薦：**A → 評估 C（12 個月後）**

MVP 用 Circle，避免過早自建；12 個月後若會員數 ≥ 2,000 且獨特需求明確，啟動 Phase 2 自建或混合方案（Circle 主站 + 自建 AI 模組）。

## 2. 努力估計（MVP Option A）

| 項目 | 人時 | 週數 |
|------|-----|-----|
| Circle 站點設定與分區設計 | 40 | 1 |
| 會員審核 form + Zapier 自動化 | 20 | 0.5 |
| 首批內容產出（4 週課綱 + 40 篇 seed 貼文） | 160 | 4 |
| Peer Review 工作流（Notion + Circle 活動） | 40 | 1 |
| 電子報串接（ConvertKit / Beehiiv） | 20 | 0.5 |
| 支付 / 發票 / 稅務（Stripe + 台灣電子發票） | 40 | 1 |
| QA + 試運行 | 40 | 1 |
| **合計** | **360** | **8 週** |

## 3. Build-vs-Buy 矩陣

| 組件 | 建議 | 理由 |
|------|-----|-----|
| 社群平台 | Buy (Circle) | 自建成本 10x，差異化低 |
| 支付 | Buy (Stripe + 本地發票 SaaS) | 合規成本高 |
| Live 視訊 | Buy (Zoom / Google Meet) | 不需自有 |
| 知識庫 | Buy (Notion) | 免費且團隊熟悉 |
| Email | Buy (Beehiiv or ConvertKit) | 付費電子報為 GTM 重要漏斗 |
| 審核/匹配工作流 | Hybrid | Zapier + Circle API，後期可自建 |
| 身分驗證 | Buy (Circle 內建 SSO + Google OAuth) | — |

## 4. 技術風險

1. **Circle 鎖定：** 若 Circle 調價或關閉 API，遷移成本高。**緩解：** 每月匯出成員資料到 Airtable，內容備份至 Notion。
2. **繁中搜尋：** Circle 的中文分詞與搜尋品質未驗證。**緩解：** MVP 階段接受弱搜尋；第 3 個月評估是否加掛 Algolia。
3. **合規：** 台灣個資法 + GDPR（跨境會員）。**緩解：** Circle SOC 2 已覆蓋主體；補隱私權政策與 DPO 聯絡窗口即可。

## 5. 安全與可靠性

- 會員資料：Circle SOC 2 Type II
- 金流：Stripe PCI DSS
- 備份：每週匯出成員清單至 S3；每月匯出內容至 Notion
- 可用性 SLA：跟隨 Circle 99.9%（非自建無法提升）

## Inversion Check

技術論點錯的條件：(1) Circle 未來 12 個月內大幅調漲（例 $360 → $600），成本結構失衡；(2) 主體為 AI 產品，**自建 AI copilot** 變核心差異化，託管平台無法提供 → Buy 方案失效；(3) 台灣法規要求資料境內落地，Circle 海外主機違規 → 強制自建。第 1 條過去 3 年 Circle 曾調整一次，長期變動風險存在但非短期威脅。

## Second-Order Effects

若採用 Option A，技術負擔低 → 創辦人專注於內容與營運；但 Circle 生態系的新功能（AI 生成摘要、Copilot 助理）會隨其 roadmap 自動加入，成為意外加分；反之，若 Circle 停止投入 AI，本產品的「AI 原生體驗」承諾會被平台托住。第二階效應：技術路徑選擇實際上是與 Circle 的戰略同盟，Circle 的戰略風險即為本產品風險。

## 引用

- Circle Pricing 2026-04-19, Mighty Networks 比較, Skool Review 2026
- Stripe/Zoom/Notion 公開定價 2026-04
