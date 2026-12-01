# Phase 6 Risk Assessment — Findings

## RA-F1: Case A (MedEdge) 跨維度風險彙總
- Market: 競爭空白明確（邊緣 + HIPAA + SDK 無人佔據），但 SAM 僅 $8.6M，客戶池極有限（台灣 ~20 OEM）[RA-R1: market-analysis.md]
- UX: UX 可行性 3.29/5（Needs Work），醫療場域零容忍但高齡用戶互動風險高 [RA-R1: ux-analysis.md]
- Technical: TRL 5-8 分佈，混合式架構可行但 PHI 分類器是 HIPAA 合規核心風險 [RA-R1: technical-feasibility.md]
- Financial: 基準情境三年累計虧損 $3.1M，損益兩平 M36-42，LTV:CAC 4.6:1 優秀 [RA-R1: financial-model.md]
- Operational: HIPAA + TFDA 雙重合規增加 3-4 個月和 $80-165K，但合規紀錄成為 18 個月護城河 [RA-R1: operations-plan.md]
- GTM: ABM + 展會通路合理，但 Pipeline 天花板低（台灣 20 OEM），Year 2 必須進入美國 [RA-R1: go-to-market.md]

## RA-F2: Case B (HomeEdge) 跨維度風險彙總
- Market: Porter's Five Forces 僅 5/25（不具吸引力），SAM $462K，護城河 0.20（弱）[RA-R1: market-analysis.md]
- UX: UX 可行性 3.57/5（Strong），消費場景容錯高但「家庭秘書」是否取代手機未驗證 [RA-R1: ux-analysis.md]
- Technical: 比 Case A 簡單（無 HIPAA），但在地服務 API 穩定性和 NHI API 不可用是阻斷風險 [RA-R1: technical-feasibility.md]
- Financial: 結構性財務警告 — SAM $462K 不足以支撐獨立商業模式 [RA-R1: financial-model.md]
- Operational: 法規門檻低 = 護城河弱，團隊需同時支援 MediaTek + Amlogic 兩大 SoC [RA-R1: operations-plan.md]
- GTM: 免費替代品（Google TV）是致命威脅，10x 測試僅達 2-3x，SWITCHING COST RISK 明確 [RA-R1: go-to-market.md]

## RA-F3: 風險集中區域
- Case A 風險集中在：(1) PHI 分類器準確度 (2) HIS 整合複雜度 (3) OEM 付費意願驗證 (4) 台灣 OEM Pipeline 天花板
- Case B 風險集中在：(1) Google TV 免費替代品壓制 (2) SAM 過小 (3) 護城河不存在 (4) 在地服務 API 可用性

## RA-F4: 跨案共享風險
- 創辦人同時追求兩案的資源分散風險（Technical Feasibility 警告）
- 台灣 AI 人才招募困難（半導體虹吸效應）
- LLM 供應商定價波動
- 台灣新創融資環境保守
