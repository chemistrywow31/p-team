# Phase 5 — Future Roadmap: Findings

## RD-F1: MedEdge Timeline Constraints

**Source**: RD-R1e, RD-R1f, RD-R1g

MedEdge 的開發時間線在各專家分析中高度一致：
- Technical Architect: MVP 10-14-20 個月（樂觀/預期/悲觀）
- Financial Analyst: seed $2.5M 支撐 14 個月開發 + 6 個月 POC 啟動
- Operations Planner: compliance roadmap 要求 M1-M14 平行推進 HIPAA + TFDA
- GTM Strategist: Medical Taiwan 2027（6 月）是首次展出的目標場次

核心結論：14 個月 MVP 開發 + 6 個月 POC 銷售 = Month 20 首家付費客戶。若 seed 在 2026 Q3 到位，首家付費客戶預期 2028 Q1。

## RD-F2: HomeEdge 的條件性啟動

**Source**: RD-R1b, RD-R1f, RD-R2a, RD-R2b

HomeEdge 的 HOLD 條件和財務分析一致指向「不可獨立運營」：
- DVF Viability 2.5/5，接近 kill threshold
- LTV:CAC 2.1:1，低於行業最低標準 3:1
- SAM $462K/year，不足以支撐獨立營運
- 作為 MedEdge 邊際產品，增量月成本從 $60K 降至 $15-25K

啟動條件：MedEdge POC 驗證（2+ 家付費客戶）+ HomeEdge 5 家 OEM 訪談中 3+ 家付費意願 + Google TV 未推出台灣深度在地化。

## RD-F3: 關鍵里程碑的跨專家交叉驗證

**Source**: RD-R1c, RD-R1e, RD-R1f, RD-R1g, RD-R1h

| 里程碑 | 技術 | 財務 | 營運 | GTM | 一致性 |
|--------|------|------|------|-----|--------|
| M3: 邊緣推論 demo | 確認 | — | — | — | 高 |
| M6: 混合路由 prototype | 確認 | — | M2-M4 HIPAA 風險評估 | M6 LinkedIn 暖場 | 高 |
| M9: HIPAA 通過內部審查 | 確認 | — | M8-M10 合規內審 | M6-M8 ABM 第一波 | 高 |
| M12: SDK beta + 首家 HIS | 確認 | — | M10-M12 TFDA 確認 | M12 Medical Taiwan 註冊 | 高 |
| M14: SDK 交付 POC 客戶 | 確認 | 首次營收 | M12-M14 場域驗證 | M14-M16 白手套支援 | 高 |
| M18: 首家付費客戶 | — | seed runway 接近用盡 | — | M18 Medical Taiwan 展出 | 中（財務壓力）|
| M36-42: 年度損益兩平 | — | base case 預期 | Scale 團隊 15-20 人 | 8-12 家客戶 | 中（依賴執行品質）|

## RD-F4: 策略性拐點識別

**Source**: RD-R2c, RD-R2d, RD-R2e

識別出 5 個策略性拐點：
1. **HIPAA 2026 全面生效（2027-2028）**：推動醫療機構安全升級預算，MedEdge 的合規紀錄成為銷售加速器
2. **Hyro/Aisera 推出邊緣版本（2027-2028 可能）**：消除 MedEdge 核心差異化，需在此前建立客戶基礎
3. **Google TV 台灣深度在地化（2027-2028 預期）**：HomeEdge 的 HOLD → KILL 觸發條件
4. **台灣 FHIR 標準化普及（2027-2028）**：降低 HIS 整合門檻但也降低護城河
5. **Series A 融資窗口（M18-M24）**：需在此前達到 2+ 家付費客戶 + ARR > $100K

## RD-F5: 共用核心的技術協同效應

**Source**: RD-R2a, RD-R1e

共用 SDK 核心元件清單（~40%）：
- 邊緣推論引擎（llama.cpp + HAL）
- 混合路由引擎（邊緣/雲端查詢分流）
- ASR 管線（Whisper + 台語 ASR）
- TTS 管線（Piper + 雲端 fallback）
- OEM Studio 工具基礎框架

MedEdge 獨有元件（~35%）：HIPAA 合規模組、PHI 分類器、HIS Bridge、醫療場域模板
HomeEdge 獨有元件（~25%）：Matter Bridge、在地服務串接、家庭場景模板、遠場語音 API

結論：先完成 MedEdge 核心後，HomeEdge 的增量開發工作量約 7-10 個月（3 人團隊），但系統整合能力可從 MedEdge 學習曲線中獲益。
