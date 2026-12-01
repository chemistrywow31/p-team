# Future Roadmap: MedEdge (Case A) & HomeEdge (Case B) — Edge AI 助理 SDK

---

**Confidence Level（信賴度）**: Medium — 本路線圖建立在八份專家交付物（產品定義、市場分析、UX 分析、技術可行性、財務模型、營運計畫、GTM 策略）的交叉驗證之上。時間線與各專家估算高度一致（偏差 <15%）。主要不確定性在於：(1) MedEdge 的 OEM 付費意願尚未經客戶訪談驗證；(2) HIPAA 2026 安全規則執行時程可能因政治因素變動；(3) HomeEdge 的 HOLD 條件中 Google TV 台灣在地化速度不可控。

**Falsification Condition（否證條件）**: 若 MedEdge 在 Month 20 前未取得任何 POC 客戶意向書，或若 HIPAA 2026 安全規則的「邊緣處理」合規路徑被 HHS 裁定不適用於嵌入式醫療裝置，則本路線圖的核心前提需全面修訂。

**Data Sources（資料來源）**: 本文件基於以下上游交付物：`deliverables/product-definition-healthcare.md`、`deliverables/product-definition-tv.md`、`deliverables/market-analysis.md`、`deliverables/ux-analysis.md`、`deliverables/technical-feasibility.md`、`deliverables/financial-model.md`、`deliverables/operations-plan.md`、`deliverables/go-to-market.md`。所有量化數據引用來源見各專家交付物的 Data Sources 欄位及 `.worklog/202604/edge-ai-assistant/phase-5-roadmap/references.md`。

---

## 路線圖總覽

```
2026 Q3          2027 Q2    2027 Q4    2028 Q2    2028 Q4    2029 Q4    2030+
   |                |          |          |          |          |          |
   ├── Seed 到位 ──►├─ M9 ────►├─ M14 ───►├─ M18 ───►├─ M24 ───►├─ M36+ ─►│
   |                |          |          |          |          |          |
   │ MedEdge        │ HIPAA    │ SDK Beta │ 首家     │ 5-8 家   │ 10-12   │ 50+
   │ Phase 1:       │ 內部審查 │ 交付 POC │ 付費客戶 │ 台灣客戶 │ 含美國  │ 全球
   │ MVP            │ 通過     │ 客戶     │          │ + 美國   │         │
   │                │          │          │          │ 試探     │         │
   ├────────────────┴──────────┴──────────┤          │          │         │
   │         Phase 1: MVP (M1-M20)        │          │          │         │
   │                                      ├──────────┴──────────┤         │
   │                                      │   Phase 2: Growth   │         │
   │                                      │   (M21-M36)         │         │
   │                                      │                     ├─────────┤
   │                                      │                     │ Phase 3 │
   │                                      │                     │ Scale   │
   │                                      │                     │ (M37+)  │
   │                                      │                     │         │
   │                           HomeEdge   │                     │         │
   │                           HOLD ──────►GO/KILL 決策 ────────►│         │
   │                           (M18-M24   │ (M24-M30)           │         │
   │                            HOLD      │                     │         │
   │                            條件監控)  │                     │         │
```

**時間基準假設**: Month 1 = Seed 資金到位月份，預估 2026 年 7-9 月。以下所有月份均以此為基準。

---

# Case A: MedEdge — 醫療院所 AI 助理 SDK

---

## Phase 1: MVP（M1-M20）

### 範圍定義

**最小可行產品**包含以下且僅包含以下元件：

| 元件 | 說明 | 技術來源 |
|------|------|----------|
| 邊緣推論引擎 | llama.cpp + Qwen 3.5 0.8B (Q4_K_M) 在 MediaTek Genio 420 上運行 | Technical Feasibility 2.2 |
| 混合路由引擎 | PHI 分類器（規則引擎 + 輕量 NER）+ 三級雲端 LLM 路由（DeepSeek / OpenAI Nano / Claude Sonnet） | Technical Feasibility 2.2 |
| 華語 ASR | Whisper base INT8（60MB，邊緣）+ 雲端 fallback | Technical Feasibility 2.2 |
| 台語 ASR | CLiFT-ASR 微調模型（200 條常用指令，85% 準確度目標）| Technical Feasibility 2.2 |
| HIPAA 合規模組 | AES-256-GCM 加密 + RBAC + 審計日誌 + BAA 支援文件 | Technical Feasibility 2.2, Operations Plan 2 |
| 醫療場域模板 | 掛號、排班、候診（3 個核心場域，衛教和藥物查詢為 Phase 2）| Product Definition A |
| HIS Bridge | 台灣 2 家主流 HIS 系統的 API 連接器 | Technical Feasibility 2.3 |
| OEM 白標化 | 品牌名稱、UI 主題、喚醒詞客製化 | Product Definition A |
| SDK 文件 | 中文 + 英文整合指南 | Technical Feasibility 2.3 |

**Phase 1 排除項（明確延至 Phase 2+）**：
- 衛教內容摘要和藥物查詢模板（需更深度的 HIS 整合）
- MedEdge Studio 視覺化設計工具（MVP 以 JSON 配置檔替代）
- 多 SoC 平台支援（MVP 僅 MediaTek Genio 420）
- 美國市場 BD（MVP 聚焦台灣）
- TFDA 非 SaMD 確認函取得（平行推進但不阻擋 POC）

### 里程碑

| 月份 | 里程碑 | 交付物 | 驗證方式 |
|------|--------|--------|----------|
| M1-M2 | 團隊組建 + 技術 spike | 4-5 名工程師到位；Qwen 0.8B 在 Genio 420 上跑出 >5 tok/s | tok/s benchmark 數據 |
| M3 | **邊緣推論引擎 demo** | llama.cpp + Whisper INT8 在 Genio 420 上即時語音→文字→回應 | 現場演示，回應延遲 <3 秒 |
| M4-M5 | HIPAA 風險評估完成 | 風險評估報告 + 安全政策文件 + TFDA 預審會議排定 | HIPAA 顧問簽署風險評估 |
| M6 | **混合路由 prototype** | PHI 分類器 + 雲端路由 + 基本掛號場景 working end-to-end | end-to-end demo 影片 |
| M6-M8 | ABM 暖場第一波 | 向 10 家目標 OEM 發送白皮書 + demo 影片 + 會議邀請 | 3+ 家 OEM 回應會議邀請 |
| M8 | TFDA 預審會議 | TFDA 對掛號排班功能的非 SaMD 初步認定 | 會議紀錄 |
| M9 | **HIPAA 合規通過內部審查** | 加密 + RBAC + 審計日誌模組通過內部安全測試 | 安全測試報告 |
| M10-M12 | HIS Bridge 整合 | 首批 2 家台灣 HIS 系統 API 連接器完成 | HIS 連接器測試報告 |
| M12 | **SDK beta 準備完成** | 完整 SDK（推論 + 路由 + ASR + HIPAA + HIS + 3 場域模板）| SDK beta 版本發布 |
| M12 | Medical Taiwan 2027 展位預訂 | 確認展位 | 訂金支付證明 |
| M14 | **SDK beta 交付首家 POC 客戶** | POC 客戶的 kiosk 上部署 MedEdge SDK | POC 客戶簽署驗收報告 |
| M14-M18 | 白手套 POC 支援 + 第二家 POC | 每週技術同步 + 數據收集；第二家 POC 啟動 | POC 使用日誌數據 |
| M16 | 案例研究 v1 | 首家 POC 的部署數據（整合時間、自助完成率） | 發布案例研究文件 |
| M18 | **Medical Taiwan 2027 展出** | 現場 demo + 案例研究展示 | 展會 lead 數量 |
| M18-M20 | **首家 POC 轉付費** | POC 客戶簽署正式 SDK 授權合約 | 合約簽署 |

### 成功標準（可量測、有時限）

| 指標 | 目標 | 截止時間 | 量測方式 | 來源 |
|------|------|----------|----------|------|
| POC 客戶數 | >= 3 家 | M18 | 簽署 POC 合約數 | Product Definition A |
| 付費客戶數 | >= 1 家 | M20 | 正式授權合約數 | Financial Model |
| 邊緣推論延遲 | <3 秒端到端回應 | M3 | benchmark 測試 | Technical Feasibility |
| PHI 分類器 false negative rate | <0.5% | M12 | 安全測試報告 | Technical Feasibility |
| 病患自助完成率 | >= 60%（POC 場域） | M18 | SDK 使用日誌 | Product Definition A |
| HIPAA 合規模組通過內部審查 | Pass | M9 | 安全測試報告 | Operations Plan |
| Seed 資金消耗率 | <= $120K/月 | M1-M14 | 月度財報 | Financial Model |

### Go/No-Go 判定標準（Phase 1 → Phase 2）

**GO 條件（全部滿足）**：
1. >= 2 家 POC 轉付費客戶，合計 SDK 授權營收 >= $80K
2. PHI 分類器 false negative rate < 0.5%（HIPAA 合規基礎）
3. 病患自助完成率 >= 60%（POC 場域內量測）
4. Seed 資金 runway >= 6 個月（足以支撐 Phase 2 啟動）

**CONDITIONAL GO 條件**：
- 僅 1 家 POC 轉付費但 pipeline 有 3+ 家意向書 → GO with 加速 bridge 融資
- TFDA 確認函尚未取得但預審會議紀錄正面 → GO with 合規平行推進

**HOLD 條件**：
- 0 家 POC 轉付費但 2+ 家 POC 仍在進行中 → HOLD 6 個月，等待 POC 結果

**KILL 條件**：
- M18 前 0 家 POC 客戶意向書 → KILL
- PHI 分類器無法在 M14 前達到 <1% false negative rate → KILL（HIPAA 風險不可接受）
- TFDA 裁定掛號排班為 SaMD → 重新評估（可能 KILL 或大幅縮減範圍至「純資訊顯示」）

#### Inversion Check（逆向驗證）

此 Phase 1 路線在以下情況被推翻：(1) 若台灣醫療設備 OEM 的實際數量低於 10 家（產品定義假設 15-25 家），pipeline 不足以支撐 3 家 POC 目標，需要提前 6 個月啟動美國市場探索。(2) 若 M3 的技術 spike 顯示 0.8B 模型在 512MB-1GB RAM 上的推論延遲超過 5 秒（而非預期的 <3 秒），最低硬體需求需提升至 2GB，排除大量現有醫療 kiosk，SAM 可能縮減 40%。(3) 若 HIS 整合的實際複雜度使每家 HIS 需要 16-20 週（而非預期的 6-10 週），M12 的 SDK beta 時間線將延遲至 M16-M18，壓縮 POC 時間窗口。

#### Second-Order Effects（二階效應）

若 Phase 1 按計畫完成（M20 首家付費客戶）：(1) 成功的 POC 數據（候診時間減少 X%、人力節省 Y%）將成為 Phase 2 最強的銷售素材——但這些數據的公開也會引起 Hyro/Aisera 的注意，加速其邊緣版本的開發計畫。(2) 首批 HIS 整合經驗將建立可複用的連接器框架，Phase 2 的 HIS 整合速度預計加快 30-50%，但每家新 HIS 仍需 4-8 週的客製化。(3) Medical Taiwan 2027 的展出效果將直接決定 Phase 2 的 pipeline 品質——若展會轉換率低於預期（<2 家有效 lead），Phase 2 的客戶獲取成本將高於模型估算。

---

## Phase 2: Growth（M21-M36）

### 進入觸發條件

Phase 1 Go/No-Go 判定結果為 GO 或 CONDITIONAL GO。

### 擴展範圍

| 擴展維度 | Phase 1 狀態 | Phase 2 目標 |
|----------|-------------|-------------|
| 客戶數 | 2-3 家（台灣） | 8-12 家（台灣 5-8 + 美國 2-3） |
| 支援 SoC | MediaTek Genio 420 | + Genio 510/700 + Qualcomm QCS6490 |
| 醫療場域模板 | 掛號、排班、候診 | + 衛教內容摘要 + 藥物基本查詢 |
| HIS 整合 | 2 家台灣 HIS | + 3-5 家台灣 HIS + HL7/FHIR 通用連接器 |
| 工具 | JSON 配置檔 | MedEdge Studio v1（視覺化設計工具） |
| 合規 | HIPAA 內部審查通過 | HIPAA 第三方安全測試 + TFDA 確認函取得 |
| 團隊 | 5 人 | 8-10 人（新增 BD、客戶成功、QA、多平台工程） |
| 市場 | 台灣 | + 美國試探（遠端/兼職 BD） |

### 關鍵里程碑

| 月份 | 里程碑 | 交付物 |
|------|--------|--------|
| M21-M22 | Medical Taiwan 2027 展會後續跟進 | 每位有效 lead 安排 1:1 技術 demo |
| M22 | TFDA 非 SaMD 確認函取得 | 確認函正式文件 |
| M24 | **累計 5 家台灣付費客戶** | 合約簽署 |
| M24 | MedEdge Studio v1 發布 | OEM 可自行設計對話流程 |
| M24 | Bridge/Series A 融資啟動 | pitch deck + financial update |
| M26-M28 | MEDICA 2027 展出（杜塞道夫） | 首次國際展出，接觸美國/歐洲 OEM |
| M28 | **ARR 達到 $200K+** | 年維護 + API 用量收入疊加 |
| M30 | 美國首家 POC 客戶 | POC 合約簽署 |
| M32 | HIPAA 第三方安全測試通過 | SOC 2 Type II 審計報告（如需） |
| M36 | **累計 8-12 家付費客戶（台灣 + 美國）** | ARR 目標 $400K-$500K |

### 成功標準

| 指標 | 目標 | 截止時間 | 來源 |
|------|------|----------|------|
| 累計付費客戶 | >= 8 家 | M36 | Financial Model |
| ARR | >= $400K | M36 | Financial Model |
| 美國 POC 客戶 | >= 1 家 | M30 | Product Definition A |
| 客戶續約率 | >= 85% | 首年合約到期時 | Product Definition A |
| 已部署裝置啟用數 | >= 5,000 台 | M30 | Product Definition A |
| 病患自助完成率 | >= 75% | 部署後 3 個月 | Product Definition A |
| Series A 融資完成 | $3-5M | M28-M32 | Financial Model |

### Go/No-Go 判定標準（Phase 2 → Phase 3）

**GO 條件（全部滿足）**：
1. ARR >= $400K 且年成長率 >= 80%
2. LTV:CAC 維持 >= 3.5:1（接近 Financial Model base case 的 4.6:1）
3. 美國市場至少 1 家 POC 完成且轉付費意向明確
4. Series A 融資已完成或即將完成
5. HIPAA 第三方安全測試通過

**CONDITIONAL GO**：
- ARR $200K-$400K 但成長率 >= 100% → GO with 延長 runway
- 美國 POC 未啟動但台灣客戶 10+ 家 → GO with 調整美國時間線

**HOLD**：
- ARR < $200K 且客戶流失率 > 15% → HOLD 至客戶留存改善

**KILL**：
- Year 2 新增客戶 < 2 家（累計 < 5 家）且 pipeline 枯竭 → KILL
- LTV:CAC 跌至 < 2:1 → KILL（單位經濟不可持續）

#### Inversion Check（逆向驗證）

Phase 2 路線在以下情況被推翻：(1) 若 Hyro 在 2027-2028 年推出 HIPAA-compliant 邊緣 SDK，以其 $95M 融資和 50+ 醫療系統客戶基礎直接進入 MedEdge 的市場，MedEdge 的新客戶獲取成本可能翻倍，LTV:CAC 跌至 2:1 以下。Market Analyst 將此列為 18-24 個月窗口的主要風險 [Market Analysis — Porter's Five Forces]。(2) 若美國醫療 IT 市場對台灣新創公司的信任度極低（需要美國在地團隊和 SOC 2 Type II 審計），美國擴展成本從預期的 $7.5K/月升至 $25K+/月，壓縮 Phase 2 的可用資金。(3) 若 FHIR 標準化在台灣快速普及（2028 年達 80%+ 醫院），HIS Bridge 的差異化價值降低——但整合速度加快，淨效應不確定。

#### Second-Order Effects（二階效應）

若 Phase 2 按計畫完成（M36 ARR $400K+，8-12 家客戶）：(1) MedEdge 在台灣醫療 AI 市場將建立明確的品牌認知，TAMI 和醫療 IT 研討會的曝光將產生「被動 pipeline」效應——客戶開始主動洽詢而非被動等待 ABM。(2) 8-12 家客戶的 HIS 整合經驗將累積 5-8 家 HIS 的連接器庫，每新增一家 HIS 支援的邊際成本下降 40-60%——但 HIS 版本升級的維護成本也開始累積。(3) Series A 完成後，投資人將要求更激進的成長目標（Year 3 營收 $1M+），可能迫使提前擴編導致 burn rate 超出計畫。

---

## Phase 3: Scale（M37+）

### 完整產品願景

MedEdge 從「台灣醫療 AI SDK 新創」演進為「亞太醫療嵌入式 AI 平台」：

| 維度 | Scale 目標 |
|------|-----------|
| 客戶 | 50-100+ 家（台灣 + 美國 + 東南亞 + 中東） |
| 產品 | MedEdge Platform — SDK + Studio + HIS Marketplace + OTA 模型更新 + 合規即服務 |
| 團隊 | 15-20 人（台灣）+ 5-8 人（美國） |
| 營收 | ARR $3M+，年成長 80%+ |
| 合規 | HIPAA + TFDA + EU MDR + GDPR + 日本 PMDA |

### 策略里程碑

| 時間 | 里程碑 | 意義 |
|------|--------|------|
| M37-M42 | **年度損益兩平** | Financial Model base case 預期 M36-42 [Financial Model 4.2]。意味著公司不再純粹依賴外部資金。 |
| M40-M48 | HIS Connector Marketplace | 從「專案制 HIS 整合」轉為「自助式 connector marketplace」——OEM 和醫療院所可自行選擇和配置 HIS 連接器 |
| M42-M48 | 東南亞市場進入 | 透過台灣醫療設備 OEM 的出口通路間接進入東南亞市場（越南、泰國、菲律賓） |
| M48+ | 合規認證延伸 | EU MDR + GDPR（歐洲）、PMDA（日本）合規建立 |
| M48-M54 | **累計損益兩平** | Financial Model base case 預期 M48-54 [Financial Model 4.2]。累計虧損 ~$3.1M 開始被利潤回收。 |
| M60+ | 平台成熟 | MedEdge 成為醫療嵌入式 AI 的標準方案。SDK 安裝基礎 10,000+ 裝置。考慮 Series B 或策略性退出。 |

### 長期競爭定位

**目標定位**: 醫療嵌入式 AI SDK 的品類定義者和市場領導者。

**護城河深化路徑**:
1. **法規複合護城河**: HIPAA + TFDA + MDR + PMDA 的多重合規紀錄，後進者需在每個市場從零開始（累積時間 3-5 年）
2. **HIS 整合網路效應**: 10+ 家 HIS 連接器 + connector marketplace，使新客戶的整合時間從 6 週降至 2 週
3. **臨床場域數據飛輪**: 50+ 家醫療院所的去識別化使用數據，持續優化醫療場域 AI 模型
4. **切換成本**: SDK 深度嵌入裝置韌體 + HIS 重對接 + 法規重認證 = 6+ 個月切換成本 [Market Analysis — Moat Sustainability 2/3]

#### Inversion Check（逆向驗證）

Phase 3 願景在以下情況被推翻：(1) 若 OpenAI 或 Google 在 2028-2029 年推出 HIPAA-compliant 嵌入式醫療 AI SDK（GPT-5/Gemini 邊緣版），以 Big Tech 的品牌信任和技術資源直接覆蓋此市場，MedEdge 的品類定義者地位將被取代。此風險的機率為中等——Big Tech 通常以平台模式（雲端 API）而非嵌入式 SDK 模式進入市場 [Market Analysis — Paranoid Scanning]。(2) 若每個新市場的合規成本確實需要 $200K+ 和 18 個月，從台灣/美國擴展至東南亞和歐洲的邊際成本遠高於一般軟體公司，利潤率被壓縮。(3) 若 HIS 連接器的維護長尾效應在 50 家客戶時使 HIS 維護工程量超過新功能開發量（Operations Plan 4.3 識別的風險），產品創新速度下降。

#### Second-Order Effects（二階效應）

若 Phase 3 按計畫實現（50+ 家客戶，ARR $3M+）：(1) MedEdge 將成為醫療 AI 領域的潛在收購標的——Epic、Microsoft、Google Health 均有收購小型醫療 AI 公司的歷史。公司在 M24 前建立的 IP 策略（專利、商標、合規紀錄的文件化）將直接影響收購估值。(2) 平台模式的建立意味著第三方開發者可以在 MedEdge SDK 上建立醫療 AI 應用——但開放生態系也引入了品質控制和合規責任的風險。(3) 50+ 家客戶的 24/7 支援需求將使客戶成功團隊成為公司最大的非工程部門，組織重心從「產品開發」轉向「客戶服務」。

---

# Case B: HomeEdge — 個人電視 AI 助理 SDK

---

## 前置條件：HOLD 狀態和解除條件

HomeEdge 的 Stage Gate 判定為 **HOLD** [Stage Gate Discipline]。以下三項條件必須**全部滿足**才能從 HOLD 轉為 GO：

| # | HOLD 條件 | 驗證方式 | 預期驗證時間 |
|---|----------|---------|-------------|
| 1 | MedEdge 取得 2+ 家付費客戶（證明團隊執行力和 SDK 核心可用性） | 合約簽署 | M18-M24 |
| 2 | HomeEdge 5 家目標 OEM 訪談中 3+ 家表示願意為差異化 AI SDK 支付 $8K+ 授權費 | 訪談記錄 + 意向書 | M20-M24（與 MedEdge Phase 2 平行進行） |
| 3 | Google TV 尚未推出台灣深度在地化功能（台語 ASR + NHI 串接 + 在地服務） | 公開產品發布監控 | 持續監控 |

**條件 1 + 2 + 3 全部滿足 → GO**
**條件 1 滿足但 2 或 3 不滿足 → 延長 HOLD 或 KILL**
**條件 1 不滿足 → 不評估條件 2 和 3（MedEdge 未驗證 = HomeEdge 無基礎）**

### KILL 觸發條件

- M24 前 5 家 OEM 訪談中 4+ 家明確拒絕付費（選擇免費 Google TV）→ KILL
- Google TV 在 2027 年推出台語 ASR + NHI 查詢的台灣在地化版本 → KILL
- MedEdge 在 M24 前未取得任何付費客戶 → KILL（核心 SDK 可用性未驗證）

#### Inversion Check（逆向驗證）

這些 HOLD/KILL 條件在以下情況過於嚴格：(1) 若一家台灣大型電信商（如中華電信）主動接洽，希望在其機上盒中整合 HomeEdge SDK，且願意支付 $30K+ 授權費，單一大客戶的強需求信號可能抵消 OEM 訪談的統計不足。(2) 若 Google TV 推出的台灣在地化僅為「基本繁體中文改善」而非「深度在地化」，條件 3 的判定需要明確的功能比對標準而非僅基於 Google 的產品發布公告。(3) 若 MedEdge 的技術 spike 在 M3 即證明 SDK 核心運行良好，HomeEdge 的技術風險大幅降低，可能可以在 M12 提前啟動 OEM 訪談。

#### Second-Order Effects（二階效應）

HOLD 狀態的持續將產生以下效應：(1) HomeEdge 的市場窗口持續被 Google TV/Alexa+ 壓縮——每推遲 6 個月，Big Tech 在地化的機率增加，HomeEdge 的差異化空間縮小。(2) 但 HOLD 期間可以低成本進行 OEM 訪談（創辦人在參加 MedEdge 展會時順便接觸消費電子 OEM），驗證假設的資金消耗極低。(3) 若 MedEdge 在 Phase 2 成功，團隊的系統整合能力和銷售經驗將大幅降低 HomeEdge 的執行風險。

---

## Phase 1: MVP（假設 HOLD 解除後 M0'-M12'）

*以下月份以 HomeEdge GO 決策日為 M0'。預期最早在 MedEdge M24（約 2028 Q3）。*

### 範圍定義

| 元件 | 說明 | 共用核心 |
|------|------|---------|
| 邊緣推論引擎 | llama.cpp + Gemma 3 1B (Q4_K_M) — 共用 MedEdge 核心 | 是（100%） |
| 混合路由引擎 | 簡化版（無 PHI 分類器，按查詢類型路由） | 是（70%） |
| 華語 ASR | Whisper small INT8（250MB，TV 有更多 RAM） | 是（90%） |
| 台語 ASR | 共用 MedEdge 微調模型 | 是（100%） |
| 家庭場景模板 | 家庭秘書（行事曆 + 提醒）+ 智慧家庭控制 + 內容推薦（3 個核心場景） | 否（新開發） |
| Matter Bridge | 燈光 + 開關 + 溫控器（3 類裝置）| 否（新開發） |
| 在地服務串接 | 天氣 + 農曆 + 餐廳搜索（低風險 API 優先）| 否（新開發） |
| OEM 白標化 | 品牌名稱、語音人格、UI 主題、喚醒詞客製化 | 是（80%） |
| SDK 文件 | 中文 + 英文 | 是（結構共用） |

**Phase 1 排除項**：
- NHI 健保查詢（高不確定性，無公開 API）
- 外送/訂票服務串接（需商務合作關係）
- 客語 ASR
- 遠場語音 DSP（由 OEM 硬體提供）
- HomeEdge Studio（以 JSON 配置替代）

### 里程碑

| 月份 | 里程碑 | 交付物 |
|------|--------|--------|
| M0'-M2' | 垂直模組開發啟動 | 3 人 HomeEdge 團隊從共用核心分支出 HomeEdge SDK |
| M3' | Matter Bridge prototype | 燈光 + 開關控制在 MediaTek Genio + Amlogic S928X 上 demo |
| M5' | 家庭場景模板 v1 | 行事曆提醒 + 智慧家庭控制 + 內容推薦 working end-to-end |
| M7' | **SDK beta 準備完成** | 完整 HomeEdge SDK（推論 + 路由 + ASR + 場景 + Matter + 在地服務基礎） |
| M7'-M8' | Computex 展出 + OEM demo | 現場演示，收集 lead |
| M10' | **首家 POC 客戶** | OEM 機上盒或電視上部署 HomeEdge SDK |
| M12' | **首家 POC 轉付費** | POC 客戶簽署正式 SDK 授權合約 |

### 成功標準

| 指標 | 目標 | 截止時間 | 來源 |
|------|------|----------|------|
| POC 客戶數 | >= 2 家 | M10' | Product Definition B |
| 付費客戶數 | >= 1 家 | M12' | Financial Model |
| 日活躍語音互動次數 | >= 2 次/日/裝置 | M12' | Product Definition B |
| Matter 裝置配對成功率 | >= 90% | M7' | Technical Feasibility |
| SDK 整合時間 | <= 4 週（使用預建模板） | M10' | Product Definition B |

### Go/No-Go（Phase 1' → Phase 2'）

**GO**：
1. >= 2 家 OEM 付費客戶，合計 SDK 授權 >= $30K
2. 已出貨裝置中 HomeEdge 啟用數 >= 5,000 台
3. 增量月成本 <= $25K（維持 MedEdge 邊際產品定位）

**KILL**：
- M12' 前 0 家 POC 轉付費且無 pipeline → KILL
- Google TV 在此期間推出台灣深度在地化 → KILL

#### Inversion Check（逆向驗證）

HomeEdge Phase 1 在以下情況被推翻：(1) 若 MedEdge 在 HomeEdge 啟動時仍僅有 2-3 家客戶（Phase 2 進展緩慢），工程團隊的分流可能影響 MedEdge 的客戶支援品質——「邊際產品」的假設前提是 MedEdge 的核心團隊不受影響。(2) 若 Amlogic S928X 的 NPU SDK 與 MediaTek NeuroPilot 的 API 差異太大，HAL 層的跨平台適配工作量可能超過預期的 2-3 週，升至 6-8 週 [Technical Feasibility 3.2]。(3) 若 Matter Bridge 的跨 fabric 整合（Apple + Google + Amazon）比預期更複雜，Smart Home 功能的完成時間可能延遲 4-8 週。

#### Second-Order Effects（二階效應）

若 HomeEdge Phase 1 按計畫完成：(1) 成功的消費電子 SDK 部署將驗證「跨垂直 SDK 平台」的故事——這對 MedEdge 的 Series B 融資敘事有顯著加分。(2) HomeEdge 的 OEM 客戶可能反過來成為 MedEdge 的通路——部分電視/機上盒 OEM 同時生產醫療資訊站。(3) 但消費電子的快速迭代節奏（12-18 個月產品週期）將對 SDK 版本管理施加壓力，增加工程維護負擔。

---

## Phase 2: Growth（M13'-M24'）& Phase 3: Scale（M25'+）

**Phase 2 目標**：
- 5-8 家 OEM 付費客戶（台灣 + 東南亞）
- 在地服務串接擴展（NHI 查詢、外送訂餐、交通訂票）
- HomeEdge Studio v1 發布
- 探索 B2B2C 服務佣金模式

**Phase 3 目標**：
- 15+ 家 OEM 客戶，覆蓋台灣 + 東南亞 + 歐洲 IPTV
- 服務佣金成為第二營收來源（佔比 20%+）
- 如有足夠 traction，評估從「邊際產品」升級為「獨立事業單元」

**注意**: Phase 2-3 的詳細里程碑在 HOLD 解除後根據當時市場條件制定。此處僅提供方向性指引。

#### Inversion Check（逆向驗證）

HomeEdge Phase 2-3 的方向在以下情況需完全重新設計：(1) 若 Phase 1' 的數據顯示 OEM 客戶的 SDK 使用率極低（日均語音互動 <1 次/裝置），證明電視 AI 助理不是消費者的核心需求，Phase 2 需從「功能擴展」轉向「使用場景重新發現」。(2) 若在地服務 API 的維護成本累加後使每家新服務的 ROI 為負（Financial Model Inversion Check 指出此風險），B2B2C 佣金模式不可行，Phase 3 的服務佣金目標需刪除。(3) 若 Google/Amazon 在 2029 年前完全主導家庭 AI 市場（市佔率 >90%），HomeEdge 的長期生存空間不存在，Phase 3 應轉為「將技術資產授權給其他平台」。

#### Second-Order Effects（二階效應）

若 HomeEdge 成功達到 Phase 3（15+ 家 OEM）：(1) 「MedEdge + HomeEdge」的組合將建立「Edge AI SDK 平台公司」的品牌認知——從「醫療垂直」到「跨垂直平台」的升級對估值倍數有顯著正面影響（2-3x vs. 垂直公司的 5-8x）。(2) 但雙垂直運營需要兩套 BD/客戶成功團隊，組織複雜度增加。(3) 若 HomeEdge 的在地化服務串接在台灣驗證成功，此模式可作為進入日本、泰國市場的模板——但每個市場的在地化投資需獨立計算 ROI。

---

# Cross-Case 整合路線圖

---

## 整合時間線

```
                MedEdge                          HomeEdge
    ┌──────────────────────────┐    ┌──────────────────────────┐
    │ Phase 1: MVP (M1-M20)    │    │ HOLD (M1-M24)            │
    │                          │    │  ● OEM 訪談 (M20-M24)    │
    │ M3:  邊緣推論 demo       │    │  ● Google TV 監控         │
    │ M9:  HIPAA 通過          │    │                          │
    │ M14: SDK beta → POC      │    │                          │
    │ M18: Medical Taiwan      │    │                          │
    │ M20: 首家付費客戶        │    │                          │
    ├──────────────────────────┤    │ M24: GO/KILL 決策 ───────│
    │ Phase 2: Growth (M21-36) │    ├──────────────────────────┤
    │                          │    │ Phase 1': MVP (M0'-M12') │
    │ M24: 5 家台灣客戶        │    │ (M24-M36 real time)      │
    │ M28: MEDICA 展出         │    │                          │
    │ M30: 美國首家 POC        │    │ M7': SDK beta            │
    │ M36: 8-12 家客戶         │    │ M12': 首家付費           │
    ├──────────────────────────┤    ├──────────────────────────┤
    │ Phase 3: Scale (M37+)    │    │ Phase 2': Growth         │
    │                          │    │ (M37+ real time)         │
    │ M42: 年度損益兩平        │    │                          │
    │ M48: 東南亞進入          │    │ 5-8 家 OEM 客戶          │
    │ M54: 累計損益兩平        │    │ 服務佣金啟動             │
    └──────────────────────────┘    └──────────────────────────┘
```

## 共用元件協同效應

| 共用元件 | MedEdge 先行建立 | HomeEdge 受益 | 節省估算 |
|----------|-----------------|-------------|---------|
| llama.cpp + HAL 層 | M1-M6 | 直接複用，0 週額外開發 | 8-12 週工程時間 |
| 混合路由引擎 | M4-M10 | 移除 PHI 分類器，簡化路由邏輯，2 週適配 | 4-8 週 |
| Whisper + 台語 ASR | M1-M14 | 直接複用，TV 可用 Whisper small（更高準確度）| 12-16 週 |
| Piper TTS + 雲端 fallback | M4-M8 | 直接複用 | 3-5 週 |
| OEM Studio 框架 | M21-M24（Phase 2） | 共用 UI 框架，自定義場景模板 | 6-8 週 |
| SDK 建置和 CI/CD pipeline | M1-M14 | 共用 pipeline，新增 Amlogic 平台測試 | 4-6 週 |
| **總計** | | | **37-55 週（7-10 個月）**|

**結論**: HomeEdge 的獨立開發需 10-15 個月；共用 MedEdge 核心後僅需 7-10 個月，節省約 40% 的工程時間 [Technical Feasibility 4 — Cross-Case Comparison]。

## HomeEdge GO/KILL 決策點

| 時間 | 決策 | 觸發條件 | 後果 |
|------|------|---------|------|
| M20-M24 | **GO** | 三項 HOLD 條件全部滿足 | 啟動 HomeEdge Phase 1'，從 Series A 撥出 $350-500K |
| M20-M24 | **延長 HOLD** | 條件 1 滿足，條件 2 或 3 部分滿足 | 延長 6 個月，重新評估 |
| M24 | **KILL** | 條件 1 不滿足，或條件 2 中 4/5 家 OEM 拒絕 | 停止 HomeEdge，100% 聚焦 MedEdge |
| M30 | **最終 KILL deadline** | 延長 HOLD 後仍未滿足條件 | 永久放棄 HomeEdge |

#### Inversion Check（逆向驗證）

此 GO/KILL 決策框架在以下情況不適用：(1) 若消費電子市場出現無法預見的結構性變化（如新的 AI 裝置品類取代電視成為家庭中心），HomeEdge 的整個產品假設需要根本性重新定義，現有的三項 HOLD 條件不足以捕捉此類結構性轉變。(2) 若 MedEdge 在 M24 前被收購（Strategic exit），HomeEdge 的命運取決於收購方的策略，GO/KILL 框架不再適用。(3) 若共用核心的技術債在 M24 前累積到影響 MedEdge 穩定性的程度，啟動 HomeEdge 的風險不僅是「資金分散」還包括「技術資源分散加劇技術債」。

#### Second-Order Effects（二階效應）

此決策框架的執行效應：(1) M24 的 KILL deadline 給予 HomeEdge 明確的生死期限，避免「殭屍項目」持續消耗管理層注意力。(2) 5 家 OEM 訪談的設計兼具市場驗證和銷售 pipeline 建設功能——即使決策為 GO，這 5 家 OEM 中的 3+ 家已是預熱的潛在客戶。(3) 若 HomeEdge 最終被 KILL，MedEdge 可以在其 SDK 中保留「消費電子場域模板」作為未來擴展選項，幾乎零沉沒成本（共用核心已存在）。

---

# 策略性拐點（Strategic Inflection Points）

---

## 拐點 1: HIPAA 2026 安全規則全面生效（2027 Q3-2028 Q4）

**性質**: 外部法規驅動的市場加速器

**機制**: HIPAA 2026 將加密從 addressable 改為 mandatory [Operations Plan — PESTLE Legal, Medcurity retrieved 2026-04-05]。180 天至 1 年的合規期限意味著 2027-2028 年大量醫療院所集中進行安全基礎設施升級。

**對 MedEdge 的影響**:
- **雙倍下注（Double Down）**: MedEdge 的「PHI 不離開裝置」是 HIPAA mandatory encryption 下最簡潔的合規路徑。此法規變化直接增強 MedEdge 的價值主張。在 HIPAA 全面生效前完成 POC 驗證是關鍵——醫療院所在安全升級預算期間更願意評估新方案。
- **風險**: 若 HHS 執行指南明確表示「加密端到端雲端傳輸即滿足要求」，MedEdge 的邊緣優勢從「合規必需」降級為「nice-to-have」。

**監控信號**: HHS Office for Civil Rights 的規則最終版發布日期和執行指南內容。

**決策觸發**: 若 HHS 裁定邊緣處理非必要 → 重新定位（從「合規必需」到「延遲和離線優勢」）。

#### Inversion Check（逆向驗證）

此拐點的加速器效應在以下情況不成立：(1) 若 HIPAA 2026 的執行被延遲（政治原因或產業遊說），合規壓力推遲 1-2 年，MedEdge 的「搭便車採購窗口」跟著延遲。(2) 若大部分醫療院所選擇「升級現有雲端方案的加密層」（成本更低、風險更低的選項），而非「引入全新的邊緣 AI SDK」，法規變化不會直接轉化為 MedEdge 的銷售。(3) 若合規期限過短（180 天），醫療院所沒有足夠時間評估和部署新方案，傾向於選擇最簡單的合規修補而非架構升級。

#### Second-Order Effects（二階效應）

若 HIPAA 2026 按預期全面生效：(1) 合規壓力將不只推動 MedEdge 的銷售，還將推動整個醫療 AI 市場的標準化——可能出現「HIPAA AI 合規認證」的第三方標準，MedEdge 若參與標準制定可建立額外護城河。(2) 大量醫療院所同時進行安全升級意味著 IT 服務商和合規顧問的產能將被爭搶，MedEdge 需要確保其合規顧問的 availability。(3) 合規期限的壓力將縮短採購決策週期——通常 12-18 個月的醫療 IT 採購可能被壓縮至 6-9 個月。

---

## 拐點 2: 競爭者推出邊緣版本（2027-2028 可能）

**性質**: 競爭威脅

**機制**: Hyro（$95M 累計融資、50+ 醫療系統）或 Aisera（企業級 AI 平台）推出 HIPAA-compliant 邊緣 SDK，消除 MedEdge 的核心差異化。Market Analyst 評估此窗口為 18-24 個月 [Market Analysis — Porter's Five Forces]。

**對 MedEdge 的影響**:
- **雙倍下注（Double Down）**: 在 18-24 個月窗口內盡可能多地簽約客戶，建立切換成本護城河（SDK 深度嵌入 + HIS 整合 + 法規認證）。
- **需要轉向（Pivot）**: 若競爭者在 M18 前推出邊緣版本，MedEdge 需將差異化重心從「邊緣部署」轉向「醫療垂直深度」（HIS 整合 + 場域模板 + 台灣在地化）。

**監控信號**: Hyro/Aisera 的產品發布公告、CES/HIMSS 展會的競爭者展示、Crunchbase 融資動態。

**決策觸發**: 若 Hyro/Aisera 推出邊緣版本 → 加速 Phase 2 客戶獲取 + 強化 HIS 整合差異化。

#### Inversion Check（逆向驗證）

此拐點的威脅程度在以下情況被低估：(1) 若 OpenAI（已在 6+ 家大型醫療系統部署 [Market Analysis — Competitor Profiles]）而非 Hyro/Aisera 推出嵌入式醫療 AI SDK，威脅等級從「中等」跳至「致命」——OpenAI 的品牌信任和技術能力遠超新創公司。(2) 若競爭者不是推出獨立的邊緣 SDK，而是與 MediaTek 或 Qualcomm 合作將 AI 模型預載至晶片 BSP 中（免費捆綁），MedEdge 面臨的不是品牌競爭而是定價為零的平台競爭。

#### Second-Order Effects（二階效應）

若競爭者確實在 18-24 個月內推出邊緣版本：(1) 競爭的出現將驗證「邊緣醫療 AI」的品類，增加市場教育的免費搭便車效應——MedEdge 不再需要獨自教育市場。(2) 多個邊緣 AI SDK 供應商的出現將推動醫療院所制定「邊緣 AI SDK 評估標準」，MedEdge 需要確保其功能在每個評估維度上領先。(3) 競爭者的進入可能吸引更多 VC 資金進入醫療邊緣 AI 領域，間接提升 MedEdge 的融資環境。

---

## 拐點 3: Google TV 台灣深度在地化（2027-2028 預期）

**性質**: HomeEdge KILL 觸發條件

**機制**: Google 在 2025 年以 Gemini 替代 Google Assistant [Consumer Reports, retrieved 2026-04-05]。若 Google TV Gemini 推出台語 ASR + NHI 查詢 + 台灣生活服務串接，HomeEdge 的核心差異化消失。

**對 HomeEdge 的影響**:
- **KILL**: 若 Google TV 在 M24 前推出深度台灣在地化 → HomeEdge KILL。
- **GO 加速**: 若 Google TV 在 M30 前仍未在地化 → HomeEdge 的市場窗口比預期更長，可加速投入。

**監控信號**: Google I/O 年度大會公告、Google TV 台灣版本更新內容、Google Developer Blog 亞太相關文章。

**決策觸發**: 明確的 HomeEdge KILL 或 GO 加速。

#### Inversion Check（逆向驗證）

此拐點的判定在以下情況存在灰色地帶：(1) Google TV 可能推出「部分」在地化（繁體中文改善 + 基本天氣資訊）而非「深度」在地化（台語 + NHI + 在地服務）。需要預先定義「深度在地化」的功能清單和判定標準，避免在灰色地帶猶豫不決。(2) 即使 Google TV 推出在地化，其品質可能不如 HomeEdge（Big Tech 的在地化通常是「全球模板 + 本地數據」而非「從零為在地市場設計」），差異化可能仍存在但減弱。

#### Second-Order Effects（二階效應）

若 Google TV 在 2027-2028 未進行深度台灣在地化：(1) 這將確認「台灣在地化是 Big Tech 的盲區」的假設，HomeEdge 的市場窗口可能延長至 3-4 年。(2) 但 Amazon Alexa+ 可能從另一方向進入——若 Alexa+ 優先於 Google 完成繁體中文優化，需要納入監控。(3) 台灣政府可能在 2027-2028 年推動「AI 語音助理在地化標準」，HomeEdge 若參與標準制定可建立政策護城河。

---

## 拐點 4: 台灣 FHIR 標準化普及（2027-2029）

**性質**: 雙刃劍

**機制**: 台灣衛福部正在推動 FHIR 標準化 [ICLG, retrieved 2026-04-05]。FHIR 普及將降低 HIS 整合門檻。

**影響**:
- **正面**: HIS 整合從「每家客製 API 對接」變為「FHIR 標準連接」，MedEdge 的整合時間從 6 週降至 2-3 週，降低交付成本和不確定性。
- **負面**: 競爭者同樣受益——FHIR 使任何人都能更容易整合 HIS，降低 MedEdge 的 HIS Bridge 護城河。

**決策觸發**: 若 FHIR 普及率 >50% → 將 HIS Bridge 從「付費整合服務」轉為「免費 FHIR 標準連接 + 付費深度客製化」。

#### Inversion Check（逆向驗證）

FHIR 標準化的影響在以下情況被高估：(1) 若台灣 HIS 供應商名義上支援 FHIR 但實際實作不完整（僅支援 patient/appointment 等基本 resource），MedEdge 仍需為每家 HIS 開發客製化連接器。(2) 若 FHIR 的推動速度比預期慢（2030 年台灣醫院覆蓋率仍 <30%），HIS Bridge 的護城河價值在 Phase 2-3 期間不受影響。

#### Second-Order Effects（二階效應）

若 FHIR 在 2028-2029 年達到 50%+ 覆蓋率：(1) MedEdge 應是最早將 HIS Bridge 升級為 FHIR-native 的供應商——先發者可定義「FHIR + Edge AI 整合最佳實踐」。(2) FHIR 標準化將推動跨院所數據互通——MedEdge 可探索「跨院所 AI 助理漫遊」功能（病患在不同院所使用相同的 AI 互動體驗），建立新的差異化。

---

## 拐點 5: Series A 融資窗口（M18-M28）

**性質**: 內部資金和策略拐點

**機制**: Seed 資金 $2.5M 的 runway 在 M18-M20 接近用盡（base case burn rate $120K/月 x 14 個月開發 = $1.68M + 6 個月銷售啟動 = $2.32M）。Series A 需在 M18-M28 之間完成。

**判定標準**:
- **可融資**: 2+ 家付費客戶 + ARR > $100K + LTV:CAC > 3:1 → Series A $3-5M
- **Bridge 需求**: 1 家付費客戶 + pipeline 3+ 家 → Bridge $1-1.5M + 延長 runway
- **融資困難**: 0 家付費客戶 → 需要重新評估產品策略或尋求 strategic investor

**決策觸發**: M18 的付費客戶數決定融資策略。

#### Inversion Check（逆向驗證）

融資窗口在以下情況更為急迫：(1) 若 MVP 開發延遲至 18-20 個月（悲觀情境），seed 資金在 M18 前即耗盡，需要在 M12-M14 緊急啟動 bridge 融資——此時僅有技術 demo 而無客戶數據，融資條件極為不利。(2) 若台灣 VC 生態對「醫療 AI SDK」的估值遠低於美國基準（台灣 seed 通常 <$1M），Series A 的投資人範圍可能需要擴展至海外 VC，增加融資時間。

#### Second-Order Effects（二階效應）

Series A 的完成時間和條件將決定公司的策略自由度：(1) 在 M24 前完成 Series A 意味著可以在 Phase 2 初期就啟動美國 BD 和 HomeEdge 評估——策略選項最大化。(2) 若 Series A 延遲至 M28+，Phase 2 的美國擴展和 HomeEdge 啟動都將被推遲，可能錯過市場窗口。(3) Series A 的投資人組成（台灣 VC vs. 美國 VC vs. 策略投資者如 MediaTek）將直接影響後續的策略方向——美國 VC 將推動美國市場優先，台灣策略投資者將推動在地深耕。

---

## 外部信號持續監控清單

| 信號 | 監控頻率 | 來源 | 影響的案例 | 觸發動作 |
|------|---------|------|-----------|---------|
| HIPAA 2026 最終規則和執行指南 | 月度 | HHS Federal Register | MedEdge | 調整合規時程和差異化訊息 |
| Hyro/Aisera 產品發布和融資 | 月度 | Crunchbase, 官方部落格 | MedEdge | 競爭應對和差異化強化 |
| OpenAI/Google 醫療 AI 產品動態 | 月度 | 官方公告, TechCrunch | MedEdge | Big Tech 威脅評估 |
| Google TV 台灣版本更新 | 季度 | Google Blog, 媒體報導 | HomeEdge | HOLD/KILL 判定 |
| Amazon Alexa+ 亞太進展 | 季度 | Amazon Developer Blog | HomeEdge | 競爭威脅評估 |
| 台灣 FHIR 推動進展 | 季度 | 衛福部公告, HIMSS Asia | MedEdge | HIS Bridge 策略調整 |
| MediaTek Genio 產品路線 | 季度 | MediaTek 官方 | 兩案 | 硬體平台策略調整 |
| 台灣 AI 基本法立法進度 | 季度 | 立法院公報 | 兩案 | 法規合規範圍評估 |
| LLM API 定價變動 | 月度 | CloudIDR, 供應商公告 | 兩案 | 成本結構和毛利率調整 |
| 台灣醫療 OEM 產業動態 | 季度 | Medical Taiwan, TAMI | MedEdge | SAM 和 pipeline 更新 |

---

*本文件由 Product Strategist 於第二輪分析產出，基於全部八份專家交付物的交叉分析。路線圖的所有時間線和里程碑已與 Technical Architect（工作量估算）、Financial Analyst（資金需求和兩平時間）、Operations Planner（團隊擴展和合規時程）、GTM Strategist（銷售活動時程）交叉驗證。內部估計值引用上游專家的原始標注。*
