# Decisions — Phase 3: Financial Operations (Financial Analyst)

## FA-D1: 採用 Bottom-Up SOM 作為營收預測基礎（非 Top-Down SAM）
**Decision**: 財務模型的營收預測以 Market Analyst 的 Bottom-Up SOM 估算為基礎，而非 Top-Down SAM。MedEdge SOM Y1 $200K / Y3 $1.8M；HomeEdge SOM Y1 $120K / Y3 $600K。
**Rationale**: Bottom-Up 基於可辨識的客戶數和已知的定價結構，Top-Down 的 $8.6M SAM 和 $462K SAM 已是篩選過的數字。SOM 更保守且與銷售管道容量一致。
**Alternatives rejected**: 使用 SAM 的固定百分比（如 5-10%）——過於抽象，不反映實際銷售能力約束。
**Evidence**: FA-F1, FA-F7, FA-R8。
**Downstream impact**: 三個情境的營收天花板被明確錨定在 SOM 範圍內。

## FA-D2: MedEdge 三情境假設採用顯著差異化的客戶獲取速度
**Decision**: 三情境的核心差異化變數是客戶獲取速度和 ARPU，而非僅調整營收數字。
- 悲觀：Y1 1 家客戶，ARPU $45K，銷售週期 15 個月
- 基準：Y1 2 家客戶，ARPU $65K，銷售週期 12 個月
- 樂觀：Y1 3 家客戶，ARPU $80K，銷售週期 9 個月
**Rationale**: 醫療 B2B 的營收波動主要由客戶數量驅動（單筆大額），非使用量。每多一家客戶對 P&L 影響巨大。
**Evidence**: FA-F1, FA-F4, FA-R8。
**Downstream impact**: 損益兩平時間在三情境間差異 12-18 個月。

## FA-D3: HomeEdge 財務模型明確標示為「財務不可持續警告」
**Decision**: HomeEdge 的財務模型照常建構三個情境，但在結論中明確標示：在現有 SDK 授權商業模式下，HomeEdge 的 SAM 不足以支撐獨立營運。僅在轉型為 freemium + 服務佣金模式後才有長期存活可能。
**Rationale**: 誠實標示而非掩飾弱單位經濟是財務分析師的核心責任。HomeEdge SOM Y3 ($600K) 僅勉強覆蓋最低營運成本，無法支撐成長投資。
**Alternatives rejected**: 不給警告純呈現數字——違反 inversion reflex 要求；使用樂觀的 TAM 佔比假設——無證據支持。
**Evidence**: FA-F8, FA-R8, FA-R11。
**Downstream impact**: Planning Director 在 gate decision 中需考慮 HomeEdge 的結構性財務限制。

## FA-D4: 資金需求建議分兩階段 — Seed ($2.0-2.5M) + Bridge/Series A
**Decision**: 建議 Seed 輪 $2.0-2.5M，聚焦 MedEdge MVP + 首批 2-3 家 POC 客戶。若 POC 驗證成功，再募 Bridge/Series A $3-5M 用於美國擴展和（可選）HomeEdge 開發。
**Rationale**: 一次募足 $4-5M 在缺乏客戶驗證的情況下估值壓力大。分階段募資允許用 POC 成功數據提升估值。AI 新創 seed 輪中位數 $2-4M (FA-R6) 支持此規模。
**Evidence**: FA-F6, FA-F9, FA-R6。
**Downstream impact**: HomeEdge 的開發啟動取決於 MedEdge 的 POC 成功和後續融資。

## FA-D5: 雲端 API 成本以三級路由加權平均計算
**Decision**: 雲端 LLM API 的 COGS 以 Technical Architect 的三級路由策略計算加權平均：60% 簡單 (DeepSeek $0.28/MTok)、30% 中等 (GPT-4.1 Nano)、10% 複雜 (Claude Sonnet)。加權平均成本約 $0.0015/query。
**Rationale**: 三級路由是 Technical Architect 推薦的架構，成本模型必須反映此設計決策。
**Evidence**: FA-F3, FA-R4, FA-R9 (TA-D1)。
**Downstream impact**: API 轉售的毛利率在 70-85% 之間，支持 SDK 產品的整體毛利率 60-75%。

---

# Operations Planner (OP) Decisions

## OP-D1: Case A 法規合規路徑選擇非 SaMD 路徑，不進入 FDA 510(k)
**Decision**: MedEdge 的 MVP 功能嚴格限制在非 SaMD 範圍（排班、掛號、候診、衛教），不涉及診斷建議或臨床決策支援。TFDA 申請非 SaMD 確認函而非 SaMD 審查。
**Rationale**: SaMD 路徑的成本（USD 200K+ 含 FDA 510(k)）和時程（+12-18 個月）不適合新創初期。非 SaMD 功能已足以覆蓋 MVP 的核心使用場景，且 TFDA 2025 指引明確將行政管理功能排除在 SaMD 之外。
**Alternatives rejected**: (1) 申請 SaMD Class II — 成本過高且時程過長。(2) 不申請任何 TFDA 確認 — 風險過高，醫療客戶要求法規明確性。
**Evidence**: OP-F3, OP-F4, OP-R17, OP-R15。
**Downstream impact**: 功能範圍在 MVP 階段被硬性限制。未來功能擴展（如症狀導向科別建議）需重新評估法規路徑。

## OP-D2: MVP 團隊規模設定為 4-5 人工程師 + 2 名兼職顧問（Case A）
**Decision**: MedEdge MVP 團隊由創辦人/CTO + 4 名工程師（嵌入式 AI、全端、語音 AI、醫療 IT 整合）+ HIPAA 顧問（0.3 FTE）+ TFDA 顧問（0.2 FTE）組成。月燒率 USD 45K-63K。
**Rationale**: Technical Architect 估算 MVP 需 4-5 人工程團隊，14 個月開發。合規顧問以兼職方式引入以降低固定成本。創辦人的技術能力可替代一名工程師的部分工作。
**Alternatives rejected**: (1) 6-8 人團隊 — 超出 seed 資金承受能力。(2) 3 人團隊 — 無法在 14 個月內完成 HIPAA 合規 + HIS 整合 + 核心 SDK。
**Evidence**: OP-F1, OP-F2, OP-R4, OP-R5, Technical Feasibility 2.3 工作量估算。
**Downstream impact**: 5 人團隊的 bus factor 低，Key Person Risk 高。必須在 M3 前建立文件化流程和 M6 前培養第二技術負責人。

## OP-D3: 優先營運 Case A，Case B 作為條件性附加
**Decision**: 80% 資源優先投入 MedEdge，HomeEdge 的正式啟動條件為 (a) 5 家 OEM 訪談確認付費意願、(b) 1+ 家 OEM 簽署 LOI、(c) Case A 核心 SDK 達 M6 里程碑。
**Rationale**: PESTLE 分析、護城河評估和永續性分析均顯示 Case A 在營運層面全面優於 Case B。Case A 的合規護城河（18+ 個月複製時間）、更高的 Revenue per Employee（Y5 USD 12K-20K vs. 6K-12K）、和更明確的經常性收入模式支持此決策。Case B 面臨免費替代品（Google TV）的存亡威脅和淺護城河風險。
**Alternatives rejected**: (1) 兩案等量並進 — 資源分散且 Case B 的風險回報比極差。(2) Case B 優先 — 營運基本面不支持（PESTLE 5/25 產業吸引力 vs. Case A 11/25）。
**Evidence**: OP-F4, OP-F5, OP-F9, OP-F10, OP-F12, Market Analysis Cross-Case Comparison。
**Downstream impact**: HomeEdge 開發取決於 OEM 訪談結果和 MedEdge 核心進展。若條件不滿足，HomeEdge 可能被 HOLD。

## OP-D4: 採用共用核心策略降低雙案並進的邊際成本
**Decision**: 若 Case B 條件達成且啟動開發，採用共用核心架構（邊緣推論引擎、ASR/TTS、雲端路由、白標框架共用 ~40%），Case B 的邊際增加人力為 1-2 人。
**Rationale**: Technical Architect 估算共用核心節省 31-44 人週。共用策略使雙案並進的總成本從 USD 2.5M-3.5M 降至 USD 1.8M-2.5M。但需嚴格模組化設計防止醫療邏輯污染共用 API。
**Alternatives rejected**: 完全獨立開發 — 成本過高，不符合精實新創原則。
**Evidence**: OP-F10, Technical Feasibility 4.1。
**Downstream impact**: 架構設計必須從 Day 1 考慮模組化需求。Case A 的 HIPAA 模組和 Case B 的 Matter Bridge 必須是可插拔的垂直模組。

## OP-D5: 合規成本作為固定成本類別，不隨客戶數線性增長
**Decision**: 法規合規成本（HIPAA 審計、TFDA 維護、BAA 管理）歸類為固定成本，不隨客戶數量線性增長。首年 USD 80K-165K，後續年度 USD 33K-60K。
**Rationale**: HIPAA 合規是組織級認證，不是客戶級。增加一家客戶不需要重新進行合規審查，僅需簽署新的 BAA（模板化後成本極低）。合規成本佔比隨營收成長自然下降。
**Alternatives rejected**: 合規成本按客戶分攤 — 不反映實際成本結構。
**Evidence**: OP-F4, OP-R1, OP-R2。
**Downstream impact**: Financial Analyst 的成本模型中合規為固定成本線，隨客戶增加而被稀釋。

## OP-D6: Key Person Risk 緩解方案設定硬性里程碑
**Decision**: M3 前完成核心架構 ADR 文件、M6 前資深嵌入式工程師升任第二技術負責人、M12 前建立完整的 code review 和技術知識轉移流程。
**Rationale**: 創辦人不可替代性是最大的營運單點故障。5 人團隊的 bus factor 為 1（創辦人離開 = 專案失敗）。ADR 文件化和第二負責人培養可將 bus factor 提升至 2。
**Alternatives rejected**: (1) 不處理 — 不可接受的風險。(2) 招募共同創辦人 — 好的選項但不可強求，作為並行目標追求。
**Evidence**: OP-F8, Team structure analysis。
**Downstream impact**: M3 和 M6 的 Key Person Risk 緩解里程碑應納入 Planning Director 的 gate 檢查點。

## OP-D7: 雲端 LLM 供應商策略 — 三供應商互備，DeepSeek 地緣政治風險需向醫療客戶透明揭露
**Decision**: 維持三供應商策略（DeepSeek + OpenAI + Anthropic），但在醫療客戶溝通中主動揭露 DeepSeek 的中國伺服器位置，並提供「僅使用美國供應商」的設定選項。
**Rationale**: DeepSeek 是成本最低選項（$0.14/MTok），但醫療客戶（特別是美國客戶）可能對中國 AI 供應商有地緣政治疑慮。透明揭露 + 可選配置解決客戶顧慮而不放棄成本優勢。
**Alternatives rejected**: (1) 排除 DeepSeek — 放棄最低成本選項不合理。(2) 不揭露 — 可能在銷售後期產生信任危機。
**Evidence**: OP-F7, OP-R9, PESTLE Political dimension analysis。
**Downstream impact**: SDK 的雲端路由設定需支援「供應商白名單」功能，增加約 1 週開發工作量。

## OP-D8: Case B 的月燒率上限設為 USD 47K/月（含 Case A 共用成本分攤）
**Decision**: HomeEdge 獨立的邊際月成本為 USD 10K-15K（1-2 名額外工程師），加上共用成本分攤後月燒率上限 USD 47K。若月燒率超過此上限，需重新評估 Case B 的 ROI。
**Rationale**: Financial Analyst 的 FA-F8 發現顯示 HomeEdge 的 SAM ($462K/year) 不足以覆蓋獨立營運成本。僅在共用成本模式下（邊際成本極低）Case B 才具經濟合理性。
**Alternatives rejected**: 允許 Case B 獨立團隊和預算 — Financial Analyst 已明確標示此模式財務不可持續。
**Evidence**: OP-F5, OP-F9, OP-F10, FA-F8, FA-F9。
**Downstream impact**: Case B 的團隊規模和功能範圍被嚴格限制在邊際成本可控的範圍內。
