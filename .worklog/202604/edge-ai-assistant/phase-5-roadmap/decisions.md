# Phase 5 — Future Roadmap: Decisions

## RD-D1: 採用「MedEdge 優先、HomeEdge 條件性啟動」的串聯式路線圖

**決策**: 路線圖以 MedEdge 為唯一的 Phase 1-2 焦點。HomeEdge 僅在 MedEdge POC 驗證成功 + HOLD 條件解除後，作為 Series A 擴展項目啟動。

**理由**: 
- Financial Analyst 數據顯示 MedEdge LTV:CAC 4.6:1 vs HomeEdge 2.1:1，每投入 $1 的回報差距 2.2 倍（RD-F2）
- MedEdge SAM $8.6M 是 HomeEdge $462K 的 18.6 倍（RD-R1c）
- seed 階段分散資源會延遲 MedEdge MVP 3-4 個月，消耗額外 $360-480K（RD-R1f）
- HomeEdge 共用核心降低等待成本——Series A 時啟動僅需增量 $350-500K（RD-R2b）

**替代方案拒絕**: 
- 「雙案平行開發」：rejected，資金和人力不足以同時支撐兩個 MVP
- 「HomeEdge 優先」：rejected，HomeEdge 的 SAM 不足以支撐獨立商業模式

**下游影響**: HomeEdge 的市場窗口可能在等待期間被 Google TV 壓縮。此為已知風險，但財務數據不支持在 MedEdge 未驗證前投入 HomeEdge。

## RD-D2: 三階段里程碑結構（MVP / Growth / Scale）

**決策**: 每個案例採用三階段結構，每階段有明確的 Go/No-Go 判定標準。

**理由**:
- Technical Architect 的工作量估算已按三階段拆分（Core SDK → 垂直模組 → 品質合規）（RD-R1e）
- Financial Analyst 的資金需求分 seed / bridge / Series A（RD-R1f）
- Operations Planner 的擴展策略分 1x / 10x / 100x（RD-R1g）
- 三階段結構允許在每個轉折點進行策略評估和資源重新配置

**替代方案拒絕**:
- 「兩階段（MVP + Scale）」：rejected，缺少中間驗證點，風險不可控
- 「四階段（加入 POC 驗證階段）」：rejected，POC 驗證已含在 MVP 階段末尾

## RD-D3: Go/No-Go 判定標準以財務和客戶指標為主、技術指標為輔

**決策**: Phase 轉換的 Go/No-Go 以付費客戶數、ARR、LTV:CAC 為主要判定標準，技術里程碑（如 HIPAA 通過、HIS 整合完成）為前提條件而非充分條件。

**理由**:
- Financial Analyst 明確指出：即使技術完成，若 18 個月內無法取得 2 家付費 POC 客戶，核心假設即被否證（RD-R1f）
- Market Analyst 的 PMF 信心度為 Medium-High，OEM 對嵌入式 SDK（vs. 雲端 SaaS）的偏好尚未驗證（RD-R1c）
- 技術里程碑是 necessary but not sufficient——完成技術不代表市場接受

**下游影響**: 此決策意味著即使技術按時完成，若市場驗證失敗，路線圖可能觸發 HOLD 或 KILL 判定。

## RD-D4: HomeEdge HOLD 條件設定為三項 AND 條件

**決策**: HomeEdge 從 HOLD 轉為 GO 需同時滿足三項條件：(1) MedEdge 2+ 家付費客戶；(2) HomeEdge 5 家 OEM 訪談中 3+ 家付費意願 $8K+；(3) Google TV 未推出台灣深度在地化。任一條件不滿足則維持 HOLD 或轉為 KILL。

**理由**:
- 條件 (1) 確保核心團隊有驗證的執行能力和可共用的 SDK 核心
- 條件 (2) 直接驗證 Financial Analyst 的否證條件（RD-R1f）
- 條件 (3) 監控最大的外部威脅（Product Definition TV Inversion Check, RD-R1b）

**替代方案拒絕**:
- 「兩項 OR 條件」：rejected，OR 條件太寬鬆，可能在財務不可行時仍啟動 HomeEdge
- 「無條件啟動於 Series A」：rejected，HomeEdge 的市場假設必須在投入前驗證
