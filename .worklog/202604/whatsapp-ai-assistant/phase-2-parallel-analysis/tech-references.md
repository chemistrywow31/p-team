# Technical Architecture — References

## WhatsApp Business API 官方與定價

1. **WhatsApp Business Platform Pricing** — Meta 官方定價頁面，包含各地區各訊息類型每則訊息費率
   [https://business.whatsapp.com/products/platform-pricing, retrieved 2026-04-03]
   用途：確認美國市場 per-message 定價模型

2. **WhatsApp API Pricing 2026: Costs, Categories & Cost Hacks** — Chatarmin 彙整的 2026 年全球費率指南
   [https://chatarmin.com/en/blog/whats-app-api-pricing, retrieved 2026-04-03]
   用途：確認訊息類別定價結構與免費窗口規則

3. **WhatsApp Business API Pricing: Complete Guide (2026)** — Spur 撰寫的完整定價指南，包含美國每則訊息費率
   [https://www.spurnow.com/en/blogs/whatsapp-business-api-pricing-explained, retrieved 2026-04-03]
   用途：取得美國市場具體定價數據（Marketing ~$0.03-0.04, Utility ~$0.006）

4. **WhatsApp Business API Pricing 2026: Complete Cost Guide with Country Rates** — Flowcall 提供的各國費率表
   [https://www.flowcall.co/blog/whatsapp-business-api-pricing-2026, retrieved 2026-04-03]
   用途：確認美國 Marketing $0.025, Utility $0.004, Authentication $0.004, Service 免費

5. **WhatsApp API Pricing: What Business Need to Know in 2026** — respond.io 的定價分析
   [https://respond.io/blog/whatsapp-business-api-pricing, retrieved 2026-04-03]
   用途：確認 2025 年 7 月從 conversation-based 轉為 message-based 定價模型

## WhatsApp API 技術規格

6. **Scale WhatsApp Cloud API: Master Throughput Limits & Upgrades (2026)** — WuSeller 的吞吐量與限制指南
   [https://www.wuseller.com/whatsapp-business-knowledge-hub/scale-whatsapp-cloud-api-master-throughput-limits-upgrades-2026/, retrieved 2026-04-03]
   用途：確認預設 80 MPS、可升級至 1,000 MPS 的技術規格

7. **WhatsApp Rate Limits for Developers** — Fyno 的速率限制完整指南
   [https://www.fyno.io/blog/whatsapp-rate-limits-for-developers-a-guide-to-smooth-sailing-clycvmek2006zuj1oof8uiktv, retrieved 2026-04-03]
   用途：確認 10 requests/second API rate limit

8. **WhatsApp Messaging Limits 2026: Scale Without Getting Banned** — Chatarmin 的訊息量限制指南
   [https://chatarmin.com/en/blog/whats-app-messaging-limits, retrieved 2026-04-03]
   用途：確認 Tier 系統（250 → 1K → 10K → 100K 每日）

9. **Upcoming changes to messaging limits** — Meta 官方開發者文件
   [https://developers.facebook.com/documentation/business-messaging/whatsapp/upcoming-messaging-limits-changes/, retrieved 2026-04-03]
   用途：確認 Q2 2026 全面移除訊息量限制的計畫

10. **WhatsApp Business Platform 24 Hour Rule** — Enchant 的 24 小時窗口規則說明
    [https://www.enchant.com/whatsapp-business-platform-24-hour-rule, retrieved 2026-04-03]
    用途：確認客戶發起對話後的 24 小時免費服務窗口機制

## AI 聊天機器人禁令政策（關鍵）

11. **WhatsApp changes its terms to bar general-purpose chatbots from its platform** — TechCrunch 報導
    [https://techcrunch.com/2025/10/18/whatssapp-changes-its-terms-to-bar-general-purpose-chatbots-from-its-platform/, retrieved 2026-04-03]
    用途：確認 Meta 於 2025 年 10 月宣布禁止通用型 AI 聊天機器人的政策

12. **Not All Chatbots Are Banned: WhatsApp's 2026 AI Policy Explained** — respond.io 政策解析
    [https://respond.io/blog/whatsapp-general-purpose-chatbots-ban, retrieved 2026-04-03]
    用途：區分被禁止的「通用型聊天機器人」與允許的「商業用途結構化機器人」

13. **WhatsApp's 2026 AI Policy: What Businesses Need to Know and How to Adapt** — Imbrace 合規指南
    [https://www.imbrace.co/whatsapps-2026-ai-policy-what-businesses-need-to-know-and-how-to-adapt-blog/, retrieved 2026-04-03]
    用途：確認合規策略與政策灰色地帶

14. **Meta policy changes affecting third party AI chatbots on WhatsApp** — eesel.ai 政策影響分析
    [https://www.eesel.ai/blog/meta-policy-changes-affecting-third-party-ai-chatbots-on-whatsapp, retrieved 2026-04-03]
    用途：確認「primary functionality」vs「ancillary functionality」的判定標準

15. **Meta's WhatsApp AI Chatbot Ban** — MEF（Mobile Ecosystem Forum）分析
    [https://mobileecosystemforum.com/2025/12/01/metas-whatsapp-ai-chatbot-ban/, retrieved 2026-04-03]
    用途：確認政策動機（系統負載、商業模式、Meta AI 競爭策略）

16. **WhatsApp Bans Third-Party General AI Chatbots: Effective January 2026** — AI Base 報導
    [https://news.aibase.com/news/22090, retrieved 2026-04-03]
    用途：確認 2026 年 1 月 15 日全面生效日期

## EU 例外與競爭法

17. **Meta will allow rival AI chatbots on WhatsApp in Europe, but for a fee** — TechCrunch 報導
    [https://techcrunch.com/2026/03/05/meta-will-allow-rival-ai-chatbots-on-whatsapp-in-europe-but-for-a-fee/, retrieved 2026-04-03]
    用途：確認 EU 地區允許第三方 AI（每則訊息 EUR 0.049-0.1323），僅限歐洲

18. **EU targets Meta over WhatsApp AI access restrictions** — Help Net Security 報導
    [https://www.helpnetsecurity.com/2026/02/09/eu-meta-whatsapp-ai-services-competition-rules/, retrieved 2026-04-03]
    用途：確認歐盟反壟斷調查與數位市場法（DMA）適用

19. **Meta Opens WhatsApp to Rival AI Chatbots — For a Price** — TechBuzz AI 分析
    [https://www.techbuzz.ai/articles/meta-opens-whatsapp-to-rival-ai-chatbots-for-a-price, retrieved 2026-04-03]
    用途：確認 EU 例外不適用於美國市場

## Meta AI 競爭

20. **Meta AI for WhatsApp: Features & How-To (2026)** — Chatarmin 的 Meta AI 功能指南
    [https://chatarmin.com/en/blog/meta-ai-whats-app, retrieved 2026-04-03]
    用途：確認 Meta AI 已內建於 WhatsApp 的功能與定位

21. **Did Meta Tie its AI Assistant to WhatsApp?** — Kluwer Competition Law Blog
    [https://legalblogs.wolterskluwer.com/competition-blog/did-meta-tie-its-ai-assistant-to-whatsapp/, retrieved 2026-04-03]
    用途：分析 Meta 將 AI 助手與 WhatsApp 捆綁的反壟斷疑慮

## LLM API 定價

22. **Claude API Pricing** — Anthropic 官方定價頁面
    [https://platform.claude.com/docs/en/about-claude/pricing, retrieved 2026-04-03]
    用途：確認 Haiku 4.5（$1/$5 per MTok）、Sonnet 4.6（$3/$15）、Opus 4.6（$5/$25）

23. **OpenAI API Pricing** — OpenAI 官方定價頁面
    [https://openai.com/api/pricing/, retrieved 2026-04-03]
    用途：確認 GPT-4o mini（$0.15/$0.60 per MTok）、GPT-4o（$2.50/$10）

24. **LLM Chatbot Pricing 2026: Complete Cost Breakdown** — AI Superior 成本分析
    [https://aisuperior.com/llm-chatbot-pricing-cost/, retrieved 2026-04-03]
    用途：確認完整 AI 聊天機器人部署成本估算

## WhatsApp 加密與資料隱私

25. **WhatsApp Cloud API Security: 2026 Privacy & Compliance Guide** — WuSeller 安全指南
    [https://www.wuseller.com/whatsapp-business-knowledge-hub/whatsapp-cloud-api-security-2026-privacy-compliance-guide-for-business/, retrieved 2026-04-03]
    用途：確認 Cloud API 端到端加密在 Meta 伺服器解密的隱私影響

26. **WhatsApp Data Security Explained** — Wati 資料安全分析
    [https://www.wati.io/en/blog/whatsapp-data-security/, retrieved 2026-04-03]
    用途：確認 Business API 訊息在 Meta 端點解密後由業者負責安全性

## 帳號驗證與設定

27. **WhatsApp Business API Compliance 2026** — GMCS 合規指南
    [https://gmcsco.com/your-simple-guide-to-whatsapp-api-compliance-2026/, retrieved 2026-04-03]
    用途：確認 Business Verification 需 2-7 天，完整流程 2-4 週

28. **WhatsApp Business API Integration 2026** — Chatarmin 整合指南
    [https://chatarmin.com/en/blog/whats-app-business-api-integration, retrieved 2026-04-03]
    用途：確認帳號設定流程與技術要求

## 第三方整合平台

29. **Twilio WhatsApp Messaging Pricing** — Twilio 官方 WhatsApp 定價
    [https://www.twilio.com/en-us/whatsapp/pricing, retrieved 2026-04-03]
    用途：確認 Twilio 每則訊息 $0.005 附加費

30. **MessageBird vs Twilio: SMS Provider Comparison [2026]** — Courier 比較分析
    [https://www.courier.com/integrations/compare/messagebird-vs-twilio, retrieved 2026-04-03]
    用途：比較 Twilio 與 MessageBird（已合併 Sinch）的功能與定價差異

## WhatsApp 用戶統計

31. **WhatsApp User Statistics 2026** — Backlinko 統計分析
    [https://backlinko.com/whatsapp-users, retrieved 2026-04-03]
    用途：確認美國 ~100-124M MAU、全球 3B+ MAU

32. **Latest WhatsApp Statistics 2026** — DemandSage 統計數據
    [https://www.demandsage.com/whatsapp-statistics/, retrieved 2026-04-03]
    用途：確認美國用戶年齡分布（Gen Z 23.6%, Millennials 36.4%）

## 基礎架構與部署

33. **On-Premises API Sunset** — Meta 官方公告
    [https://developers.facebook.com/docs/whatsapp/on-premises/sunset, retrieved 2026-04-03]
    用途：確認 On-Premise API 已於 2025 年 10 月 23 日停止運作，Cloud API 為唯一選項
