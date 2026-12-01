# GTM Phase 4 Marketing — Decisions

## Decision 1: MedEdge 採用 ABM + 展會主導的 GTM 策略，不投資廣撒式數位行銷

**決策**: MedEdge 的 GTM 以 Account-Based Marketing (ABM) + 產業展會為主軸，配合技術白皮書和法規合規內容行銷。不投資 Google Ads、LinkedIn 廣告等廣撒式付費通路。

**理由**: (1) 目標客戶池極小（台灣 ~20 家醫療設備 OEM + ~50 家連鎖醫療院所 IT 部門），適合精準 ABM 而非廣撒。(2) 醫療 IT 採購涉及 5-12 位利害關係人，決策者不透過 Google 搜尋選擇 SDK [GTM-R17]。(3) ABM 交易規模比傳統大 91% [GTM-R22]，與高 ARPU ($81K) 契合。(4) Medical Taiwan 2026 提供直接接觸目標客群的機會 [GTM-R19]。

**排除替代方案**: (a) 數位廣告主導 — 排除，因 CPL $19.80/click [GTM-R15] 但目標客群不搜尋「AI SDK」。(b) 純內容行銷 — 排除作為主軸，因 18 個月回收期 [GTM-R13] 超出 MVP 至首批客戶的時間窗口，但保留作為輔助。

**下游影響**: 此決策限制了 MedEdge 的行銷團隊需求 — 不需要數位行銷專員，需要的是售前工程師和產業關係經理。

## Decision 2: HomeEdge 採用展會 + 晶片商通路策略，定位為「品牌主權」而非「AI 功能」

**決策**: HomeEdge 的 GTM 以 Computex/IPTV World Forum + MediaTek Genio 生態系推薦為主軸。核心訊息定位為「品牌主權和數據自主」，不與 Google TV 在 AI 功能上正面比較。

**理由**: (1) Tier-2/Tier-3 OEM 不搜尋 AI SDK，透過展會和晶片商推薦發現供應商 [Finding 2]。(2) 與 Google TV 比 AI 功能必輸（Google 的資源和模型品質不可匹敵），但「品牌控制權 + 用戶數據歸屬」是 Google TV 無法提供的 [GTM-R2]。(3) MediaTek Genio 的 OEM 客戶即 HomeEdge 的目標客戶，通路共用效率高 [GTM-R2]。

**排除替代方案**: (a) freemium + 線上自助 — 排除，因 OEM 不自行搜尋和下載 SDK，需要 demo 和技術支援。(b) 直接與 Google TV 功能對比行銷 — 排除，此路線在訊息傳達上不可能勝出。

**下游影響**: 此定位限制了 HomeEdge 的目標客群 — 僅對重視品牌差異化的 OEM 有效，純成本導向的 OEM 不在目標範圍。

## Decision 3: 兩案均採用分階段啟動策略：Beta POC → 有限發布 → 公開發售

**決策**: 不直接公開發售。MedEdge 和 HomeEdge 均以 3-5 家 Beta POC 客戶驗證後，再進入有限發布（台灣市場 + 1-2 家海外客戶），最後公開發售。

**理由**: (1) 醫療和消費電子 OEM 的企業客戶需要看到同業案例才下決策 — 前 3 家 POC 的成功數據是後續銷售的核心素材 [GTM-R17]。(2) SDK 嵌入式產品的品質驗證需要實際場域測試，beta POC 兼具產品驗證和銷售證據的功能。(3) 資源限制 — 4-5 人團隊無法同時服務超過 3 個 POC [GTM-R5]。

**排除替代方案**: 直接公開發售 — 排除，因 (a) 無客戶案例無法推動醫療 IT 採購決策，(b) 同時支援多個 OEM 整合超出團隊能力。

**下游影響**: Beta POC 階段的客戶選擇成為關鍵 — 需選擇有代表性的客戶（如台灣前 5 大醫療設備 OEM 之一），使其案例具備說服力。

## Decision 4: GTM 時程與技術就緒度同步 — MedEdge 在 M12-M14 啟動銷售，HomeEdge 在 MedEdge 之後 6-8 個月

**決策**: MedEdge 的 GTM 銷售活動在 M12（SDK beta 交付首家 POC）前 3 個月啟動市場暖場（白皮書、展會預熱、目標客戶初步接觸）。HomeEdge 的 GTM 在 MedEdge 核心穩定後（約 M18-24）啟動，共用核心節省開發時間。

**理由**: (1) 技術可行性評估顯示 MedEdge MVP 預期 14 個月 [GTM-R5]，在 M9-M12 進行市場暖場與 SDK beta 準備同步。(2) Financial Model 建議 100% seed 資金聚焦 MedEdge [GTM-R4]。(3) HomeEdge 等待 MedEdge 核心穩定後啟動，可將開發成本從 $1.0M+ 降至 $350K-$500K [GTM-R4]。

**排除替代方案**: 兩案同時啟動 — 排除，因 (a) 分散工程和銷售資源；(b) 增加 $360K-$480K 額外消耗 [GTM-R4]。

**下游影響**: HomeEdge 延後啟動意味著可能錯過 Google TV Gemini 台灣在地化前的最佳進入窗口（2027-2028）。此風險可接受，因 HomeEdge 的 HOLD 判定本身即表示市場時機不確定。

## Decision 5: MedEdge 定價策略維持 $30K-80K 區間，以 POC 驗證定價底線

**決策**: 不在 GTM 階段調整定價。以 $55K 中間值作為基準定價進入 POC 談判，透過前 3 家 POC 的實際成交價格驗證定價容忍度。若 3 家中 2 家要求低於 $30K，則觸發定價策略調整。

**理由**: (1) 財務模型顯示 $55K 基準下 LTV:CAC 4.6:1（優秀）[GTM-R4]。(2) 醫療合規價值支撐溢價 — HIPAA 合規框架 + TFDA 審查支援文件的替代成本 $80K-165K [GTM-R6]。(3) 在無客戶驗證前調整定價是猜測。

**下游影響**: 若 POC 驗證定價偏高（OEM 期望 $20K-$30K），需要重構財務模型和 GTM CAC 目標。
