# Technical Architecture — Decisions

## D1: WhatsApp 作為通用型 AI 助手平台在美國市場技術上不可行

**決策**：判定 WhatsApp 作為通用型 AI 助手（conversational companionship + general-purpose assistance）的部署平台在美國市場不可行。此不可行性為平台政策層面，非技術能力層面。

**理由**：Meta 自 2026 年 1 月 15 日起全面禁止在 WhatsApp Business Platform 上運營通用型 AI 聊天機器人。產品的四項核心功能均符合 Meta 定義的「通用型 AI 服務」——AI 為「primary functionality」。EU 因 DMA 迫使 Meta 做出讓步，但此例外僅限歐盟，不適用於美國。

**替代考量**：
- 替代 A（灰色地帶運營）：以「商業工具」名義申請帳號，實際運營通用型 AI → 被拒，因 Meta 保有裁量權封鎖帳號，風險不可控
- 替代 B（等待政策變更）：等待美國反壟斷行動迫使 Meta 開放 → 被拒，因時間線不可預測（12-24 個月以上），不能作為產品策略前提
- 替代 C（產品重新定位）：移除通用型功能，重新定位為「AI 驅動的排程/生產力工具」→ 可行，但需根本性改變產品定義

**支持證據**：[Findings F1, F2] — TechCrunch 報導 + respond.io 政策解析 + eesel.ai 政策分析

**下游影響**：此決策直接影響產品定義（需重新範圍限定或更換平台）、市場分析（目標用戶群改變）、財務模型（成本結構改變）。

## D2: 推薦「Telegram 為主 + WhatsApp 合規功能為輔」雙平台策略

**決策**：推薦 Telegram Bot API 作為通用型 AI 功能的主要載體，WhatsApp 僅承載合規範圍內的功能（排程提醒、任務追蹤等結構化服務）。

**理由**：Telegram Bot API 完全免費、無 AI 政策限制、技術門檻低。美國 ~30M 用戶基數雖小於 WhatsApp，但 AI 早期採用者與 Telegram 用戶有高度重疊。WhatsApp 通道可以「商業生產力工具」定位保留部分功能，不完全放棄 100M+ 用戶基數。

**替代考量**：
- 替代 A（純 Telegram）→ 被拒（部分），WhatsApp 的合規功能仍有商業價值
- 替代 B（純 WhatsApp 重新定位）→ 被保留為選項 3（見 D3），但限制過多
- 替代 C（獨立 App）→ 被拒，用戶獲取成本在 mass market 場景下過高
- 替代 D（iMessage）→ 被列為未來選項，Apple 合作夥伴計畫門檻目前過高

**支持證據**：[Findings F1, F2, F7] — 政策禁令分析 + 用戶基數數據

**下游影響**：產品策略需調整目標用戶群（從 WhatsApp 用戶轉向 Telegram 用戶）、行銷策略需針對不同人口結構、工程架構需支援多平台。

## D3: MVP 架構選擇 Twilio 中間層（方案 B）

**決策**：MVP 階段使用 Twilio 作為 WhatsApp 與 Telegram 的訊息中間層，規模化後對 WhatsApp 通道遷移至直接 Cloud API。

**理由**：Twilio 同時支援 WhatsApp 與 Telegram，提供統一的 SDK 與 webhook 處理。WhatsApp Sandbox 允許在未完成 Business Verification 前開發測試。開發速度與成本控制的最佳平衡點。

**替代考量**：
- 替代 A（直接 Cloud API + Telegram Bot API 各自整合）→ 被保留為規模化階段方案
- 替代 C（低代碼平台）→ 被拒，客製化深度不足以支撐 LLM 整合需求

**支持證據**：[Findings F4, F10] — Cloud API 技術規格 + 第三方平台比較

**下游影響**：每則訊息增加 $0.01 成本、團隊知識會圍繞 Twilio SDK 累積（遷移時有轉換成本）。

## D4: LLM 整合採用分層模型路由策略

**決策**：實施分層模型路由（GPT-4o mini 處理簡單查詢、Haiku 4.5 處理一般對話、Sonnet 4.6 處理複雜任務），而非使用單一模型。

**理由**：分層路由可將平均 LLM 成本降低 60-70%。在 100K DAU 規模下，差異為 $13,500/月 vs $47,700/月（純 Haiku）或 $144,000/月（純 Sonnet）。

**替代考量**：
- 替代 A（純 GPT-4o mini）→ 被拒，對話品質不足以支撐 companionship 功能
- 替代 B（純 Haiku 4.5）→ 被保留為簡化方案，若分層路由的工程複雜度過高可回退
- 替代 C（自建開源模型推理）→ 被列為 1M+ DAU 的未來方案

**支持證據**：[Findings F5] — LLM 定價比較與每次對話成本估算

**下游影響**：需要開發與維護意圖分類器、需要監控不同模型的回覆品質一致性。

## D5: 對話狀態管理採用 Redis + PostgreSQL 雙層架構

**決策**：使用 Redis（短期 session，TTL 30 分鐘）+ PostgreSQL（長期用戶資料與對話摘要）的雙層架構管理對話狀態。

**理由**：WhatsApp 不維護 session 概念。Redis 提供低延遲的 context 載入（< 50ms）。PostgreSQL 提供持久化的用戶偏好與歷史摘要。滾動窗口 + 自動摘要策略控制 LLM context window 消耗。

**替代考量**：
- 替代 A（純 Redis）→ 被拒，TTL 過期後完全失去用戶記憶
- 替代 B（純 PostgreSQL）→ 被拒，查詢延遲過高影響即時回覆體驗
- 替代 C（向量資料庫 RAG）→ 被列為進階方案，MVP 階段過度複雜

**支持證據**：[Findings F4] — WhatsApp 無 session 機制、24 小時窗口規則

**下游影響**：基礎設施成本增加 $100-700/月、需要設計摘要品質的監控機制。
