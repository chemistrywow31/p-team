# Technical Architecture — Findings

## F1: Meta 已全面禁止通用型 AI 聊天機器人（Critical Blocker）

Meta 於 2025 年 10 月 18 日宣布修改 WhatsApp Business 條款，禁止「通用型聊天機器人」（general-purpose chatbots）。新用戶自 2025 年 10 月 15 日起適用，所有既有用戶自 2026 年 1 月 15 日起全面適用。[Ref 11, 12, 16]

**被禁止的定義**：AI 提供者在 WhatsApp Business Platform 上提供「general AI services」，即以開放式 AI 助手為「primary functionality」的服務。具體被禁止的案例包括：ChatGPT、Perplexity、Luzia、Poke 等在 WhatsApp 上的通用助手服務。[Ref 12, 14]

**仍允許的範疇**：以特定商業功能為核心的自動化機器人，AI 作為「ancillary/incidental」而非主要功能。包括：FAQ 自動回覆、訂單追蹤、預約確認、客服工單路由、認證提示等。[Ref 12, 14]

**直接影響**：本產品概念（conversational companionship + schedule management + information lookup + general-purpose assistance）完全符合 Meta 禁止的「通用型聊天機器人」定義。在美國市場，此產品無法合法通過 WhatsApp Business API 運營。[Ref 11, 12, 14]

來源：[Ref 11] TechCrunch 報導、[Ref 12] respond.io 政策解析、[Ref 14] eesel.ai 政策影響分析、[Ref 16] AI Base 報導

## F2: EU 例外不適用於美國市場

歐盟委員會因數位市場法（DMA）對 Meta 展開反壟斷調查，Meta 於 2026 年 3 月 5 日做出讓步，允許第三方 AI 在歐盟地區的 WhatsApp 上運營，但收取每則訊息 EUR 0.049-0.1323 的費用。此讓步為期 12 個月，僅限歐盟。[Ref 17, 18, 19]

美國沒有等同於 DMA 的法規強制 Meta 開放平台，因此 EU 的例外不會自動擴展至美國市場。除非美國 FTC 或 DOJ 對 Meta 展開類似的反壟斷行動，否則通用型 AI 禁令在美國將持續有效。[Ref 17, 19]

來源：[Ref 17] TechCrunch EU 報導、[Ref 18] Help Net Security、[Ref 19] TechBuzz AI

## F3: WhatsApp 訊息定價模型（美國市場）

自 2025 年 7 月 1 日起，WhatsApp Business Platform 從 conversation-based 轉為 message-based 定價。美國市場費率如下：[Ref 3, 4, 5]

| 訊息類別 | 每則訊息費率（USD）|
|---------|-----------------|
| Marketing（行銷模板）| $0.025-0.04 |
| Utility（工具模板）| $0.004-0.006 |
| Authentication（認證模板）| $0.004-0.006 |
| Service（服務訊息，24 小時窗口內）| 免費 |

關鍵機制：客戶發起對話後開啟 24 小時服務窗口，窗口內的服務訊息免費。窗口外只能發送模板訊息。每月前 1,000 則對話免費。Click-to-WhatsApp 廣告進入的對話有 72 小時免費窗口。[Ref 2, 5, 10]

來源：[Ref 3] Spur 定價指南、[Ref 4] Flowcall 國家費率表、[Ref 5] respond.io

## F4: WhatsApp Cloud API 技術規格

- **吞吐量**：預設 80 MPS（messages per second），符合條件可升級至 1,000 MPS [Ref 6]
- **API 請求速率**：10 requests/second，每個請求可包含多則訊息 [Ref 7]
- **訊息量限制**：Tier 0 = 250/day（未驗證）→ 完成 Business Verification 後可升至 100K/day [Ref 8, 9]
- **訊息類型**：文字、圖片、影片、音訊、文件、位置、聯絡人、互動式按鈕（最多 3 個）、清單訊息、Flows、模板訊息（最多 10 個按鈕）[Ref 10]
- **On-Premise API 已於 2025 年 10 月 23 日停止運作**，Cloud API 為唯一部署選項 [Ref 33]
- **Cloud API 效能**：99.9% uptime、< 5 秒 p99 延遲 [Ref 33]

來源：[Ref 6] WuSeller 吞吐量指南、[Ref 7] Fyno 速率限制、[Ref 8] Chatarmin 訊息限制、[Ref 33] Meta On-Premise Sunset

## F5: LLM API 定價比較（2026 年 4 月）

| 模型 | 輸入 (per MTok) | 輸出 (per MTok) | 適用場景 |
|------|----------------|----------------|---------|
| GPT-4o mini | $0.15 | $0.60 | 成本最優、簡單對話 |
| Claude Haiku 4.5 | $1.00 | $5.00 | 中等品質、良好性價比 |
| GPT-4o | $2.50 | $10.00 | 高品質對話 |
| Claude Sonnet 4.6 | $3.00 | $15.00 | 深度推理、複雜任務 |
| Claude Opus 4.6 | $5.00 | $25.00 | 最高品質 |

**每次對話的 token 消耗估算**：
- 簡短互動（1-3 輪）：500 input + 200 output tokens
- 一般對話（5-8 輪）：2,000-5,000 tokens
- 深度對話（10-20 輪）：5,000-10,000 tokens

**成本優化選項**：Prompt caching 可節省 90%、Batch API 可節省 50%，最高可節省 95% [Ref 22]

來源：[Ref 22] Anthropic 定價、[Ref 23] OpenAI 定價、[Ref 24] AI Superior 成本分析

## F6: Meta AI 已成為 WhatsApp 內建競爭者

Meta AI 已直接內建於 WhatsApp，提供：即時回覆、資訊查詢、AI 圖片編輯、群組內 AI 互動等功能。對使用者完全免費，無需額外安裝或設定。[Ref 20]

禁止第三方通用型 AI 的同時大力推廣自家 AI，Meta 的策略意圖明確：壟斷 WhatsApp 上的 AI 助手市場。歐盟反壟斷調查已因此啟動。[Ref 18, 21]

來源：[Ref 20] Chatarmin Meta AI 指南、[Ref 21] Kluwer Competition Law Blog

## F7: WhatsApp 美國市場用戶規模

- 美國 MAU：100-124 百萬（全球第三大市場）
- 每日活躍用戶比例：約 50%
- 每週至少使用一次：78%
- 人口滲透率：約 32% 美國人使用 WhatsApp
- 年齡分布：Gen Z 23.6% + Millennials 36.4% = 約 60% 用戶

來源：[Ref 31] Backlinko 統計、[Ref 32] DemandSage 統計

## F8: 資料隱私與加密限制

WhatsApp 訊息使用 Signal Protocol 端到端加密，但 Cloud API 架構下，訊息在 Meta 伺服器端解密後轉發給業者的系統。從 Meta 端點往後的訊息安全性由業者負責。[Ref 25, 26]

Meta 伺服器最多保留訊息 30 天以確保投遞。Metadata（電話號碼、時間戳記）不加密。業者須遵守 GDPR、CAN-SPAM 等法規。[Ref 25, 26]

對 AI 聊天機器人的影響：用戶對話內容會在業者伺服器被 LLM 處理，涉及隱私敏感度高的對話（如個人情感、醫療問題）需要特別考量資料處理政策。[Ref 25]

來源：[Ref 25] WuSeller 安全指南、[Ref 26] Wati 資料安全分析

## F9: 商業帳號驗證流程

- Meta Business Manager 驗證：2-7 天
- 電話號碼 API 審核：1-5 天
- 完整流程：2-4 週
- 所需文件：合法公司名稱、註冊地址、官方電話、政府文件（稅務證明/公司設立文件）、網域驗證（DNS 或 HTML）
- OBA（Official Business Account，藍勾勾）：需達到 Tier 2（每日 10,000 用戶）+ 至少 5 條有機媒體連結

來源：[Ref 27] GMCS 合規指南、[Ref 28] Chatarmin 整合指南

## F10: 第三方整合平台比較

| 平台 | 附加費（每則訊息）| 特色 |
|------|----------------|------|
| Twilio | $0.005 (發送+接收各一) | 最成熟的 API、廣泛通道支援、pay-as-you-go |
| MessageBird/Sinch | $0.005 (session + template) | 歐洲起源、需購買方案、高量折扣更好 |
| 直接 Cloud API | 免附加費 | 最低成本但需自行開發所有整合 |

來源：[Ref 29] Twilio 定價、[Ref 30] Courier 比較分析
