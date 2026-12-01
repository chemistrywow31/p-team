# 未來路線圖：中興客運 AI 轉型陪跑案（Future Roadmap）

> 本文件為 P-Team 管線「第二棒回合（Product Strategist pass-2）」產出，於六大專家分析（市場 / UX / 技術 / 財務 / 營運 / 行銷）完成後撰寫。
> 評估對象 = 一年期 POC 之後的 **Phase 2+ 階段性軌跡**，以及 **POC→落地（landing）擴張的 go/no-go 條件**。
> 核心紀律：**Phase 2+ 的每一個未來場景都是「下一階段拐點（go/no-go inflection）」，以前一階段的實證為觸發條件——不是一條已承諾的時間軸（committed trajectory）。** 草案 §3.5 的五年情境在此以**保守 gating + 信心水準 + 證偽條件**呈現為**有條件的願景（aspirational, conditionally-gated）**，而非中興的既定路徑。
> 本文件**不變更**上游六份分析之任何結論；路線圖建立於其上（builds on, does not alter）。

---

## 文件中繼資料（Analysis Output Standard）

| 欄位 | 內容 |
|---|---|
| **框架變體（Framework variant，已確認）** | **product-discovery 技能之「未來路線圖（Future Roadmap，Custom）」變體**——非 DVF/Lean Canvas/PR-FAQ（後三者為 pass-1 新點子交付，已於 product-definition.md 完成）。本變體輸出：分階段里程碑（phased milestones）+ 策略拐點（strategic inflection points）+ 每階段 go/no-go 條件 + 對上游專家發現之依賴。分類經 Planning Director 綁定確認：產品型態 = **service（service-dominant hybrid B2B）**；市場階段 = **GROWTH**；切入情境 = **NEW IDEA**。依 strategic-thinking-patterns：PR/FAQ 於路線圖**不適用**（exception），但 **Focus-as-Subtraction 紀律仍適用**（見 §6 刻意不追求的場景）。 |
| **信心水準（Confidence Level）** | **低–中（Low–Medium，分層）** — The evidence supports the roadmap conclusions at differentiated confidence because：**POC（Phase 0–1）與 POC→落地 go/no-go 條件**錨定於已完成的六份分析（PD-GATE-1 CONDITIONAL GO + C1/C2/C3、financial LTV:CAC 2.4–5:1、TA 三點估計），為**中度**信心；但 **Phase 2+ 場景（預測式營運、DRT、MaaS、電動能源排程、自駕）的時點與報酬**取決於 (i) 尚未發生的 Q1 資料就緒結果、(ii) 尚未量測的 POC 成效、(iii) 外部政策/技術成熟（2030 電動化、2029 自駕路線目標），故為**低**信心、以拐點條件而非承諾呈現。整體採分層信心：越遠期、越依賴未驗證前提者信心越低。 |
| **證偽條件（Falsification Condition）** | 本路線圖的**單一根證偽條件**：**若 Q1 資料盤點（C1）落入紅燈（資料底座工程 >1.5x、>70–80 萬，TA §3.2 悲觀分支），則整個 Phase 2+ 飛輪前提作廢**——因為每一個未來場景都複用同一套一次性資料投資（§1 飛輪映射）；資料底座建不起來，OD 模型 / 知識庫 / 排班引擎三項資產都不存在，預測式營運 / DRT / MaaS / 能源排程 / 自駕全部失去地基。次要證偽：若 POC（Q2/Q3 Gate）未達保守 KPI，則 POC→落地擴張不觸發（§3），Phase 2+ 連帶不啟動。 |
| **資料來源（Data Sources）** | PSR-R1 2030 客運車輛電動化推動計畫（9,400 輛市區公車、NT$643億、2024 年底電動公車僅佔 18%、7 縣市零電動公車）[行政院 ey.gov.tw, https://www.ey.gov.tw/Page/5A8A0CB5B41DA11E/fbaa04ca-a430-48e7-8ba1-0b35d1dc4879 + Taipei Times, https://www.taipeitimes.com/News/taiwan/archives/2023/06/02/2003800859, retrieved 2026-06-04]；PSR-R2 台灣自駕巴士成熟度（2025-05 首輛 Level 3 自駕電動巴士、UN R157；台北市目標 2029 首條自駕公車路線；5,000 駕駛缺口推動自駕）[Taiwan News, https://www.taiwannews.com.tw/news/6123309 + Taipei Times, https://www.taipeitimes.com/News/taiwan/archives/2025/11/18/2003847421, retrieved 2026-06-04]；PSR-R3 DRT/microtransit 成本效益（per-passenger 成本通常高於固定路線、僅在低密度/偏鄉具成本效益；Milton Keynes 優化後補貼由 £13–14 降至 £4.50 為反例）[SUMC Mobility Learning Center, https://learn.sharedusemobilitycenter.org/learning_module/microtransit/ + ScienceDirect, https://www.sciencedirect.com/science/article/abs/pii/S0264275125007917, retrieved 2026-06-04]。**上游以 ID 引用（不重新查證、不變更）**：product-definition §8/§9/§11；market-analysis MA-R7（Singapore ODPB not cost-effective）/MA-R10（集團自建 T1）/MA §2.3（護城河 0.40、2–3 年）；technical-feasibility §3.2/§4/§6（資料超支 1.0–2.5x、TRL、效能）；financial-model §3/§4（維運 OPEX、LTV:CAC 2.4–5:1）；operations-plan §3.3/§4.3（D10 flex-up、C1 三段停損）；PD-GATE-1（CONDITIONAL GO + C1/C2/C3）、PD-CONTRA-1 item 2（DRT caveat）、PD-RISK-NOTE-1（乙方 viability cluster）、PD-RULE-1/2（圖表慣例）。完整出處見 `.worklog/202606/chung-hsing-bus-ai-proposal/phase-4-gtm-roadmap/references.md`（PSR-R* 命名空間）。 |
| **立場框架（External framing）** | 全文採外部證據框架（"The evidence supports X at [level] confidence because…"），不使用「我認為 / 我相信」。每個前瞻量化主張附來源與日期；每個拐點附觸發證據。 |
| **保守立場說明（D3，強制）** | 草案 §3.5 的五年情境（1–2 年全 Agent 化、1–3 年預測式營運、2–4 年 DRT、2–5 年 MaaS、3–5 年電動能源、5 年+ 自駕）為**草案樂觀軌跡**，本文件並列對照但**不採其為承諾**；每個場景改以「觸發條件 + 信心 + 證偽 + 是否刻意不追求」表達。**DRT 依 PD-CONTRA-1 item 2 硬性標註為 viability-unproven adjacency**。**完整版路線模組依 D10 為 Q2-gated 升級**，於路線圖呈現為 go/no-go 拐點而非固定計畫。 |
| **與上游之關係** | 不變更上游結論，僅在路線圖範圍延伸。已對齊：PD-GATE-1 的 C1/C2/C3 與 Q2/Q3/Q4 Gate 邏輯（§2）；PD-RISK-NOTE-1 乙方經濟學（§3 誠實揭露）；MA-R7 + PSR-R3 的 DRT caveat（§4-C）；MA-R10 集團自建護城河衰退窗（§4 拐點觸發 + §5）；financial 維運 durability 2–3 年（§3）。 |

---

## 0. 路線圖讀法（如何使用本文件）— 拐點邏輯，非時間軸

本路線圖刻意**不畫一條「第 N 年做什麼」的甘特圖**，因為那會違反三條上游約束：(a) Phase 2+ 的前提（資料就緒、POC 達標）在提案前**全部未驗證**（C1 為文件級證偽條件）；(b) 草案 §3.5 的時點是**願景敘事**而非承諾（草案 §3.5 自標「不報價、Phase 2+ 藍圖」）；(c) 保守立場（D3）要求遠期主張附證偽條件而非樂觀軌跡。

取而代之，本文件以**閘門 + 拐點（gate + inflection）**結構呈現：

```
Phase 0 (M0 簽約) ─→ Phase 1 (M1–M12 POC，含 C1/C2/C3 + Q2/Q3/Q4 Gate)
                          │
                    [POC→落地 go/no-go 拐點]  ← §3：達標才擴張，且誠實揭露乙方經濟學
                          │ GO
                          ▼
                    Phase 2 (落地 10x：中興全車隊/全渠道 + 年約維運)
                          │
              ┌───────────┴───────────┬───────────┬───────────┐
        [拐點 A]      [拐點 B]    [拐點 C]    [拐點 D]    [拐點 E]
        預測式營運     DRT★       MaaS        電動能源排程   自駕接駁
        (1–3yr)      (2–4yr)    (2–5yr)     (3–5yr)      (5yr+)
        ★=viability-unproven adjacency（PD-CONTRA-1 item 2，非既定下一階段）

每個拐點：複用哪個資料資產 + 觸發所需的具體證據 + 信心 + 證偽 + 是否刻意不追求
```

**關鍵讀法**：箭頭 `─→` 是**條件依賴**（前者達標才解鎖後者），不是**時間承諾**。拐點 A–E **彼此非循序**——它們是五個獨立的 go/no-go 決策，各自 gated 在不同證據上，可平行評估、可永不觸發、可重排序。草案 §3.5 把它們畫成一條 1–5 年的線；本文件把它們拆成五個有獨立熔斷條件的閥門。

### Inversion Check（什麼會讓「拐點而非時間軸」的讀法錯誤）
此讀法會被推翻，若以下成立：其一，若 Q1 資料盤點意外落綠燈（資料高度就緒，TA §3.2 樂觀分支），且 POC 在 Q2/Q3 大幅超越保守 KPI，則 Phase 2+ 的不確定性大幅收斂，草案 §3.5 的「時間軸」讀法反而比「拐點」讀法更貼近現實——此時過度強調 gating 會讓中興錯失先行窗口。其二，若中興董事會的決策文化要求一張「五年承諾路線圖」作為投資門檻（而非接受條件式願景），則純拐點呈現可能在說服力上失分，須補一張「樂觀軌跡」對照頁（已於各拐點並列草案值以備此需）。其三，若外部政策（2030 電動化 PSR-R1）對中興構成硬性合規期限而非選項，則電動能源排程（拐點 D）從「go/no-go 選項」變為「被政策時鐘強制的固定里程碑」，其拐點性質減弱。三者皆須 Q1 結果 + 一次董事會偏好確認 + 中興電動化義務盤點驗證。

### Second-Order Effects（若「拐點而非時間軸」讀法正確，下游後果）
若此讀法成立，第一個下游後果是：**Report Synthesizer 的投資人版報告不可呈現「五年成長軌跡」式的承諾路線圖**——本案的 Phase 2+ 是「一連串 gated 選項」，投資人敘事須誠實反映每個拐點的熔斷條件與低信心，否則觸發 report-quality-standard 的 narrative-coherence 缺陷（與 financial §4 Second-Order「不可呈現 SaaS 式高 LTV:CAC 成長故事」一致）。第二，決策者版報告的「願景拉高」段（草案 §9.2 演講弧第 6 點「下一個時代的門票」）必須與本文件的拐點條件綁定——演講可以拉高願景，但簽約文件不能把 Phase 2+ 寫成承諾，否則 §5 PR/FAQ Q5（無法承諾回收期）的弱點會在 Phase 2+ 重演。第三，因每個拐點獨立 gated，**Risk Analyst 的風險矩陣須把「Phase 2+ 場景被當成承諾而非選項」本身列為一個敘事風險**——若提案現場把 DRT/MaaS 講成既定計畫，會在 viability 未證實時（MA-R7）反噬信任，這是本路線圖對 Risk Analyst 的具體交接。

---

## 1. 資料底座飛輪映射（Data-Base Flywheel Mapping）— 每個未來場景複用哪個一次性資產

> 依 product-definition §1/§2.3/§4：本案的結構性槓桿是「**資料工程投資一次、五模組共用**」。本節把這條飛輪延伸到 Phase 2+：**每一個未來場景都不是新的資料投資，而是同一套 POC 期建成的資產的再利用**——這是「今天的 200–300 萬買的是下一個時代的門票」（草案 §3.5）這句話的**唯一可防禦的具體含義**。

POC（Phase 1）建成三項可複用核心資產（技術選項 A 共用底座，TA §1）：

| 資產 | POC 期如何建成 | 內含的中興 know-how（護城河，OPS-D5） |
|---|---|---|
| **OD 需求模型 + 票證/GPS 特徵庫** | 路線模組以里程計費雙刷重建真實 OD（TA §2.3，~100% 捕捉利多 TA-R2）+ GPS 軌跡 | 中興真實客流時空分布、尖離峰結構、走廊需求密度 |
| **知識庫（向量庫）+ 客服對話資產** | 客服模組 RAG 知識庫（Top-30 SOP/票價/退改）+ 對話狀態/摘要交接合約（UX-D5b） | 中興營運規則、乘客高頻意圖、票務/退改政策語料 |
| **排班最佳化引擎 + 約束/偏好模型** | 排班模組以 OR-Tools 建模勞基法 + 工會協約 + 駕駛資格/偏好（TA §2.1）+ 從核准/覆寫學習權重（UX-D5a） | 中興排班隱性規則（最花工的萃取，TA-F2）、駕駛偏好權重 |

**Phase 2+ 場景 × 資產複用矩陣**（每個場景標明複用哪個 POC 資產，證明「不是重新投資」）：

| Phase 2+ 場景 | 複用的 POC 資產 | 增量投資（非從零） | 草案 §3.5 對照 |
|---|---|---|---|
| **A. 預測式營運** | OD 模型 + GPS 特徵庫 + 排班引擎 | ML 預測層（客流/故障/能源需求）疊加於既有特徵庫 | 「本案資料底座的自然延伸」（§3.5 1–3yr）— **本文件確認此複用論述成立** |
| **B. DRT 需求反應式接駁 ★** | OD 模型（走廊需求密度直接複用） | 即時媒合引擎 + 動態派車（須新引擎，但 OD 地基複用） | 「路線模組的 OD 模型直接複用」（§3.5 2–4yr）— **資料複用成立，但 viability 未證實（§4-B）** |
| **C. MaaS 出行平台** | 客服知識庫 + 對話資產（升級為出行助理） | 跨運具整合 API + 結算層（重投資，資料層部分複用） | 「AI 客服渠道升級為出行助理」（§3.5 2–5yr） |
| **D. 電動車隊智慧能源排程** | 排班引擎（擴充充電約束即可） | 充電排程約束 + 電價套利模型疊加於既有 OR 引擎 | 「排班引擎擴充充電約束即可」（§3.5 3–5yr）— **複用論述最強的一項** |
| **E. 自駕接駁試點** | OD 模型 + 調度能力（入場券） | 自駕車隊 + 感知/控制（資料/調度複用，車輛為外部硬體） | 「資料與調度能力是入場券」（§3.5 5yr+） |

**飛輪結論**：The evidence supports that every Phase 2+ scenario reuses the one-time POC data investment rather than requiring a fresh data-engineering project, at Medium confidence because 草案 §3.5 的每一個場景在技術上都對映到 §1 三項資產之一（OD 模型 / 知識庫 / 排班引擎），且 technical §6 已確認 10x 落地在同棧內可擴展。**但此飛輪的全部價值繫於 §1 三項資產真的被建成——即繫於 C1 資料就緒**（文件級證偽條件）。換言之，「下一個時代的門票」這句話只有在 Q1 資料底座建成時才是真的；若 C1 紅燈，門票作廢。

### Inversion Check
飛輪映射「每個場景複用 POC 資產、非重新投資」會錯誤，若以下成立：其一，若 Phase 2+ 場景所需的資料粒度遠高於 POC（例如 DRT 需要**即時逐人**OD 而非 POC 的**歷史聚合**OD，或自駕需要**公分級**地圖而非路線級 GPS），則「直接複用」不成立，須重新投資資料採集，飛輪槓桿縮水（呼應 TA §6 Inversion：10x 負載資料粒度可能超標）。其二，若 POC 期的去識別化把資料聚合到 Phase 2+ 無法還原的程度（為 PDPA 合規而犧牲粒度，TR-5），則 OD 模型/對話資產在更精細的下游用途上失據，複用受個資邊界限制。其三，若各模組資產其實難跨場景共用（如客服知識庫的票務語料對 MaaS 跨運具整合幫助有限），則 C/E 場景的「資料層複用」被高估，增量投資比矩陣顯示的更大。三者皆須 Q1 資料粒度盤點 + 去識別化策略確認 + 各場景資料需求規格驗證。

### Second-Order Effects
若飛輪映射成立，第一個下游後果是：**POC 期的資料底座設計決策會鎖定 Phase 2+ 的選項空間**——若 Q1 為了趕 POC 而把資料聚合得過粗、或去識別化過度，會在不知不覺中關閉 DRT（需細粒度 OD）與自駕（需高精度地圖）的未來門，故 Operations 的 Q1 資料盤點議程應**前瞻性地保留 Phase 2+ 所需的資料粒度**（在 PDPA 容許範圍內），這是飛輪對 Q1 設計的具體要求。第二，因每個場景複用同一套資產，**資產的護城河深度（OPS-D5 隱性知識萃取）直接決定 Phase 2+ 的可防禦性**——若 POC 期護城河施工不足（如排班規則只形式化一半），則 D（能源排程）這個「複用論述最強」的場景，其複用價值也會打折，這把 §5 的護城河施工與 Phase 2+ 的可防禦性綁定。第三，飛輪繫於 C1 意味**本案對中興的「長期戰略價值」論述（門票論）在提案現場是一把雙刃劍**——它既是最強的願景說服力，也是最依賴未驗證前提（資料就緒）的主張；行銷/決策者敘事須把門票論與 C1 條件綁定陳述，否則會在 Q1 紅燈時整個願景敘事崩塌（呼應 §0 Second-Order）。

---

## 2. Phase 0–1：POC 階段里程碑與閘門（延續並擴展 C1/C2/C3 + Q2/Q3/Q4 Gate）

> 本節**不重寫** POC 計畫（已在 product-definition §8/§9、operations-plan §4–§6、技術 §4 完成），而是把它定位為 Phase 2+ 的**前置閘門鏈**，並明確標出每個 Gate 既是付款點、又是「是否解鎖下一階段」的 go/no-go 拐點。閘門詞彙繼承 PD-GATE-1（CONDITIONAL GO）與 stage-gate-discipline。

| 里程碑 | 月份 | go/no-go 閘門條件（繼承 + 擴展） | 既是付款點 | 解鎖什麼 |
|---|---|---|---|---|
| **Phase 0 — 簽約 + C2 前置** | M0 | **C2（成交前甲方承諾）**：每個採用面向（排班/客服/辦公室）一名具名中興贊助主管入推動小組章程與商務條件（OPS §5.1）。**無贊助即不簽**（採用結構性注定失敗）。 | 簽約 30% | Phase 1 啟動 |
| **Phase 1-Q1 — 資料就緒 + 速贏（C1 閘門）** | M1–M3 | **C1（首要條件，文件級證偽）**：資料品質報告對 AI-Ready 五準則逐項裁定（OPS §4.2）+ **三段停損**（綠 ≤1.0x / 黃 1.0–1.5x 吸收 ~30 萬緩衝 / **紅 >1.5x、>70–80 萬 → RECYCLE 縮題或 HOLD**，OPS §4.3）。辦公室速贏週活躍達**保守頭條 40–50%**（PD-RULE-1；草案 ≥60% 為上限對照）。 | （無，含於簽約款）| Q2 核心 POC；**且 C1 綠/黃燈是整個 Phase 2+ 飛輪的根解鎖條件** |
| **Phase 1-Q2 — 核心 POC（Q2 Gate = 三合一拐點）** | M4–M6 | 排班 1–2 場站平行運行（**C3**：≥1 完整排班週期 A/B + 工會程序完備雙閘門，OPS §6）達保守 KPI（成本 ↓3–5%、合規 100%、人工修改率 <20%）；客服 LINE 試營運 containment **20–30%**（PD-RULE-2；草案 ≥40% 為上限對照）。**Q2 Gate 同時裁定：(i) 付款、(ii) 完整版路線是否加碼（D10）、(iii) C1 資料風險是否解除**（technical §9 Second-Order「三合一決策點」）。 | Q2 Gate 30% | Q3 優化迭代；**完整版路線模組（D10 go/no-go 拐點）** |
| **Phase 1-Q3 — 優化迭代 + 路線交付** | M7–M9 | 第二次績效評估較第一次有**量化提升**（草案 §4.1）；路線體檢+新闢模擬交付（≥3 條可執行建議，效率 ↑5% 低端，product-definition §9）。 | Q3 Gate 20% | Q4 落地；**POC→落地擴張評估啟動（§3）** |
| **Phase 1-Q4 — 達標落地 + 維運交接** | M10–M12 | 落地驗收 + MLOps 監控 + 年度成效總結 + 維運交接。 | 終驗 20% | **POC→落地 go/no-go 拐點（§3）** |

**D10 完整版路線加碼 = Q2-gated 拐點（非簽約即定）**：依 operations-plan §3.3 + technical §4.3 + financial §2，完整版路線全模組（+1–2 FTE 資料科學重工）**僅在 Q2 Gate 兩條件皆達**才觸發：(i) Q1 資料底座實際工時 ≤1.5x（未觸發 C1 紅燈）+ (ii) Q2 排班/客服達 POC KPI。若未達 → 維持基礎版 2–3 FTE、路線僅示範、完整版**延後或取消**。這是路線圖內第一個明確的 go/no-go 拐點，且其熔斷條件與後續所有 Phase 2+ 拐點同源（資料就緒 + POC 達標）。

### Inversion Check
Phase 0–1 閘門鏈「C1 首要、Q2 三合一、D10 gated」的結構會錯誤，若以下成立：其一，若 C2（贊助結構）在實務上無法作為成交前硬條件（中興只願「先做做看再說」、不願簽贊助承諾），則 Phase 0 的「無贊助即不簽」會直接擋住成交，須退而求其次以「Q1 內補齊贊助」為軟條件——但 OPS §5 second-order 指出這會把採用風險從甲方承諾退回乙方執行問題，削弱整條閘門鏈的保護力。其二,若中興要求把四個模組拆成四個獨立小合約（而非一個 POC），則 Q2 三合一 Gate 失去「共用底座一次裁定」的槓桿，每模組各自閘門、版本決策與資料風險裁定被打散（呼應 TA §1 Inversion 採購結構限制）。其三,若 Q1 資料落綠燈使 D10 在 Q2 即可安全觸發，則「完整版須 gated」反而過於保守，路線全模組應提前——此時閘門鏈的緊縮設計過嚴（呼應 TA §4.3 Inversion）。三者皆須 Q1 結果 + 甲方採購結構 + 贊助承諾意願驗證。

### Second-Order Effects
若閘門鏈成立，第一個下游後果是：**每個 Gate 的雙重身分（付款點 + 解鎖拐點）使現金流與戰略決策耦合在同一節點**——financial §6 已指出 Q2 Gate 款（30%）是乙方現金流生命線，而本節進一步顯示同一個 Q2 Gate 還決定完整版加碼與 Phase 2+ 是否值得啟動，故 Q2 Gate 的延遲（若 C1 資料滑期）會**同時**打擊乙方現金流、凍結版本決策、推遲整個未來路線圖，這是 Risk Analyst 須評估的連鎖節點。第二,因 D10 與所有 Phase 2+ 拐點同源於「資料就緒 + POC 達標」，**Q1–Q2 的執行品質實質上決定了整張未來路線圖能否開始**——這把 Operations 的 Q1 停損點（C1）與 C3 平行運行紀律從「POC 內部議題」提升為「Phase 2+ 全軌跡的閘門」，其重要性遠超單一 POC 模組。第三,閘門鏈以保守 KPI（PD-RULE-1/2 的 40–50% 週活躍、20–30% containment）為達標基準，意味**Phase 2+ 的解鎖門檻是建立在可守的下限值上**——一個基於保守 KPI 而仍解鎖 Phase 2 的案子，比基於草案樂觀值解鎖的案子穩健得多，這要求 Report Synthesizer 在呈現「未來軌跡」時必須錨定保守達標值，不得以草案樂觀 KPI 作為 Phase 2+ 的觸發前提。

---

## 3. POC→落地（Landing）擴張的 go/no-go 條件（草案 §8.2）— 誠實揭露雙重可行性

> 草案 §8.2：「POC 達標後另案議定落地擴張與維運合約（年約訂閱）。」本節把「另案議定」具體化為 **go/no-go 條件**，並依 PD-RISK-NOTE-1 **誠實揭露：本案對中興（甲方）可行，不等於對提案方（乙方）商業上划算——這是兩個不同的可行性問題，路線圖不得混淆。**

### 3.1 中興（甲方）落地 GO 的條件 — 達標才擴張

中興承諾落地（從 POC 進入年約訂閱維運 + 全車隊/全渠道擴張）的 go/no-go 條件：

| # | GO 條件（具體、可驗證） | 證據來源 | NO-GO 後果 |
|---|---|---|---|
| L1 | Q2/Q3 Gate 達**保守 KPI**（排班成本 ↓3–5%、合規 100%；客服 containment 20–30%；路線 ≥3 條正 ROI 建議；辦公室週活躍 40–50%） | product-definition §9；PD-RULE-1/2 | 不落地、不付維運（達標才擴張保護甲方） |
| L2 | Q1 揭露之中興實際基準線（年加班費 X / 客服人力 Y / 里程成本 Z / 行政 FTE 成本 W）使**年化營運淨效益 ≥ 維運 OPEX（150–280 萬/yr）+ POC 攤提** | financial §5.2 條件式 `0.03–0.05·X + (0.04–0.09)·Y + 0.05·Z + 0.20–0.25·W ≥ 150–280 萬/yr` | 落地不具正回收 → HOLD 或縮減落地範圍 |
| L3 | 維運 OPEX 以「服務+授權綑綁」誠實標示（非「軟體維運 %」），且中興接受年約訂閱（OPEX 化）+ 逐年降 15–25% | financial §3.2（FIN-D4）；草案 §5.2 | 若中興期待一次性買斷無年費 → 商業模式不合，落地不成立 |

**甲方裁決**：The evidence supports that 中興's landing decision is gated on POC delivering conservative KPIs AND the Q1-revealed baselines making annualized net benefit exceed maintenance OPEX, at Medium confidence because financial §5.2 提供條件式而非固定回收期（中興基準線 PS-R9 提案前不可得），且「達標才擴張」確保中興只在效益端被驗證後才承擔維運 OPEX。**固定的「12–18 個月回收」（草案 §5.2-3）在基準線不可得時不可防禦（違反 web-search-mandate）——落地 go/no-go 以條件式表達，待 Q1 定錨。**

### 3.2 提案方（乙方）落地經濟學 — 誠實揭露：可行於甲方 ≠ 划算於乙方（PD-RISK-NOTE-1）

依 PD-RISK-NOTE-1（乙方 viability 風險群），路線圖**必須誠實**：乙方的長期經濟學**高度依賴落地擴張實現**，而落地經濟學本身偏薄、durability 偏短：

| 乙方經濟學事實 | 數值 | 來源 | 對路線圖的含義 |
|---|---|---|---|
| POC 毛利（保守情境） | **−45 至 −5 萬（負）** | financial §2.2 | 乙方在 POC 階段（保守 C1 超支下）**虧損**；獲利完全繫於落地維運 |
| 維運毛利率（Round-2 下修） | **20–35%**（非 35–45%） | financial §4（A11） | 維運 1–2 FTE 人力密集吃掉多數維運費 |
| LTV:CAC | **2.4:1（保守）至 5:1（樂觀）** | financial §4 | 保守端**跌破 SaaS 3:1 健康線** |
| 維運留存（durability） | **2–3 年**（非永續） | MA §2.3；MA-R10（集團自建 T1） | 集團內化威脅使留存可能提早降至 <1 年 |
| 乙方須墊付週轉 | **150–235 萬** | financial §6 | 承接本案的隱性財務門檻 |

**乙方裁決（強制誠實揭露）**：The evidence supports that the proposer's commercial viability depends ENTIRELY on landing expansion materializing AND maintenance retention reaching ≥2 years, at Medium confidence because POC 保守毛利為負（financial §2.2），獲利全繫於落地後 2–3 年薄毛利維運（LTV:CAC 保守端 2.4:1）。**這意味乙方有強誘因確保 POC 達標（誘因與甲方成效相容，financial §5.2 second-order），但同時承擔「若落地不發生或集團內化（MA-R10 T1）提早奪走維運，則本案對乙方淨虧損」的風險。** 路線圖不得把落地擴張呈現為乙方的既定營收——它是一個對乙方生存攸關、但 gated 在 POC 達標與 durability 的拐點。

### 3.3 POC→落地的 go/no-go 拐點（雙方對齊）

```
POC 終驗 (M12) ──→ [拐點：POC→落地]
                        │
        ┌───────────────┴───────────────┐
   甲方視角                          乙方視角
   L1+L2+L3 皆 GO?                  落地維運能否撐 LTV:CAC ≥3:1 且 durability ≥2yr?
        │ YES                            │ YES
        ▼                                ▼
   進入 Phase 2 落地                 承接落地維運（否則 POC 保守虧損無從回收）
        │ NO (任一)                      │ NO
        ▼                                ▼
   HOLD / 縮減落地範圍              乙方須評估退出或以「資料盤點獨立計價 Phase 0」轉嫁風險
                                    （financial §6 Second-Order 建議）
```

**拐點裁決**：POC→落地是路線圖的**第一個真正的戰略分岔**。它**不是自動發生**（草案 §8.2「另案議定」）——它要求甲方四條 KPI + 經濟條件式同時 GO，**且**乙方判斷落地維運經濟學可支撐（LTV:CAC、durability）。**誠實的結論：本案可能出現「對中興 GO（效益達標）但對乙方 marginal（維運薄+durability 短+集團自建威脅）」的情形**——這正是 PD-RISK-NOTE-1 要求 Risk Analyst 不得混淆的兩個可行性問題，本路線圖在此明確分列。

### Inversion Check
POC→落地 go/no-go「甲方達標才擴張 + 乙方誠實揭露薄經濟學」會錯誤，若以下成立：其一，若 Q1 揭露之中興年加班費 X 極大（駕駛缺工 661 職缺使加班費為主成本，PS-R8/MA-R3），則排班 3–5% 節省的絕對額可能單獨接近維運 OPEX，L2 條件式遠比「需四模組合計」更易滿足，甲方落地 GO 門檻大降、乙方維運營收基礎變厚，LTV:CAC 上修脫離 2.4:1 危險區（呼應 financial §5.2 Inversion）。其二,若乙方能將「資料盤點切為獨立計價 Phase 0」把 C1 超支風險轉嫁甲方（financial §6 second-order），則 POC 保守負毛利消失、乙方落地前已不虧，POC→落地拐點對乙方的生存壓力減輕——但這改變商業模式，須甲方接受資料盤點另計。其三,若中興案成功成為 reference 帶來集團內 2–3 個新案（MA SOM Year 3），則乙方 LTV 應計入 reference 外溢，單案 LTV:CAC 被低估、落地對乙方的吸引力上修。三者皆須 Q1 財務基準線 + 商務合約結構 + 集團擴張結果驗證。

### Second-Order Effects
若 POC→落地 go/no-go 成立，第一個下游後果是：**整張未來路線圖（Phase 2+ 拐點 A–E）全部位於 POC→落地拐點的下游**——若落地不 GO，Phase 2+ 全部不啟動，故 POC→落地是 Phase 2+ 的「主閘門」，其重要性高於任何單一 Phase 2+ 場景。第二,因乙方經濟學薄且繫於 durability，**MA-R10 集團自建（T1）這個「最高機率長期威脅」直接威脅乙方的落地回收**——若中興集團在 POC 成功後內化資料底座（用乙方自己的「五模組共用」論述反噬，MA §2.7 T1），則乙方維運留存由 2–3 年崩向 <1 年、LTV:CAC 跌破 1:1，這要求 §5 的護城河施工（隱性知識萃取綁定）必須在 POC 期就主動防禦，否則落地拐點 GO 了也回收不到。第三,POC→落地的雙重可行性（甲方 GO ≠ 乙方划算）意味**Report Synthesizer 必須在投資人版誠實呈現乙方 marginal 經濟學、在決策者版（給中興）呈現甲方風險封頂保護**——兩個受眾看同一個拐點的不同面向，這是 report-quality-standard audience-separation 對本拐點的具體要求，且 narrative-coherence 禁止任一版本隱藏另一面。

---

## 4. Phase 2+ 策略拐點（Strategic Inflection Points）— 五個 go/no-go 閥門，各 gated 在不同證據

> 依 dispatch 任務 1+2：草案 §3.5 的 Phase 2+ 軌跡在此**逐一拆解為獨立的 go/no-go 拐點**，每個標明：複用資產（§1）、**觸發所需的具體證據（命名決策 + 證據門檻）**、信心、證偽條件、是否刻意不追求。**它們非循序、非承諾**——是中興在落地後可獨立評估的五個選項。草案 §3.5 的時點（1–5 年）並列為樂觀對照，非本文件主張。

### 拐點 A — 預測式營運（Predictive Operations）｜複用：OD 模型 + GPS 特徵庫 + 排班引擎

- **觸發拐點（具體決策 + 證據門檻）**：**僅當** (i) POC 落地（§3 GO）**且** (ii) 排班/路線模組已累積 ≥12 個月落地營運資料（足夠訓練客流/故障/能源預測），**且** (iii) 預測模型回測 MAPE（平均絕對百分比誤差）優於現行人工經驗基準 → 才啟動預測式營運（客流預測、車輛故障 predictive maintenance、能源需求預測）。**否則不啟動**——預測層疊加在不足的資料上只會產生不可信預測。
- **複用論述**：草案 §3.5「本案資料底座的自然延伸」——**本文件確認成立**：預測層直接疊加於既有 OD/GPS 特徵庫，無新資料投資（§1 矩陣）。
- **信心**：**中（Medium）**。The evidence supports this as the most defensible Phase 2+ inflection because 它複用論述最直接（同一特徵庫加 ML 層）、技術成熟（TRL 高，ML 預測為商品技術），且不依賴未驗證的商業模式（不像 DRT/MaaS）。
- **證偽條件**：若落地後資料量/品質不足以訓練可信預測模型（MAPE 不優於人工基準），或故障/能源資料根本未被 POC 採集，則本拐點 NO-GO。
- **是否刻意不追求**：**追求（優先序最高的 Phase 2+ 拐點）**——複用最直接、風險最低、與核心模組（排班/路線）綜效最強。

### 拐點 B — DRT 需求反應式接駁（Demand-Responsive Transit）★ viability-unproven adjacency｜複用：OD 模型

> **PD-CONTRA-1 item 2 硬性指令**：草案 §3.5 的 DRT 敘事**省略**了關鍵事實——Singapore 的 on-demand bus 試驗在試點階段**不具成本效益**（MA-R7）。本拐點**必須標註為「viability 未證實的相鄰機會（viability-unproven adjacency）」，呈現為「俟未來證據成立的選項」，而非既定的下一階段。**

- **觸發拐點（具體決策 + 證據門檻，高門檻）**：**僅當** (i) POC 路線模組的 OD 模型顯示**存在一條走廊，其需求密度低到固定路線不經濟、但又高到動態派車可達正單位經濟**（密度甜蜜點），**且** (ii) 針對該走廊的成本模型顯示 **DRT 每趟成本 < 該走廊固定路線每趟成本**（即克服 PSR-R3 的「per-passenger 成本通常高於固定路線」結構性劣勢），**且** (iii) 有可複製的成本效益實證（如 Milton Keynes 式優化 DRT 補貼降 67%，PSR-R3）→ 才試點 DRT。**否則不追求**——DRT 在錯誤的密度下是補貼黑洞。
- **viability 未證實的證據基礎（不可省）**：The evidence does NOT support DRT as an assured next phase, at Medium confidence because：(a) **Singapore on-demand bus 試驗不具成本效益**（MA-R7）；(b) 廣義文獻證實 **DRT per-passenger 成本通常高於固定路線、僅在低密度/偏鄉具成本效益**（PSR-R3 SUMC + ScienceDirect, retrieved 2026-06-04）；(c) 成功反例（Milton Keynes 補貼由 £13–14 降至 £4.50，PSR-R3）證明**DRT 可成本有效，但須優化得當且密度適配**——即 viability 是**條件性的，非預設的**。
- **信心**：**低（Low）**。viability 取決於中興是否真有「密度甜蜜點」走廊（須 OD 模型實證），且取決於成本模型能否擊敗固定路線——兩者皆 POC 後才能評估。
- **證偽條件**：若中興 OD 模型顯示無任何走廊落在 DRT 密度甜蜜點（要麼太密適合固定路線、要麼太疏連 DRT 都不經濟），則 DRT 對中興 NO-GO；若成本模型顯示 DRT 每趟成本 > 固定路線，則 NO-GO。
- **是否刻意不追求**：**有條件追求，預設不追求**——除非上述三條證據門檻全部成立，否則 DRT 列為「俟證據」選項，不投入。**禁止在提案現場把 DRT 講成中興的既定下一步**（PD-CONTRA-1 item 2）。

### 拐點 C — MaaS 出行平台（Mobility-as-a-Service）｜複用：客服知識庫 + 對話資產

- **觸發拐點（具體決策 + 證據門檻）**：**僅當** (i) 客服模組已成熟為可信的出行助理（containment 穩定、幻覺率 <5%），**且** (ii) 中興能取得跨運具（鐵道/共享運具）整合的商業夥伴關係與結算協議，**且** (iii) 有證據顯示乘客願在中興渠道做跨運具規劃付費（而非用既有 MaaS app 如 Google Maps/各地交通卡）→ 才評估 MaaS。**否則不追求**——MaaS 的瓶頸不是技術，是跨業者商業整合與乘客習慣。
- **複用論述**：草案 §3.5「AI 客服渠道升級為出行助理」——資料層部分複用（知識庫+對話資產），但**跨運具整合 API + 結算層為重投資**（§1 矩陣），非純資料複用。
- **信心**：**低（Low）**。MaaS 的成敗主要在中興範圍外的商業整合（鐵道/共享運具夥伴、結算）與乘客行為，非本案資產可決定。
- **證偽條件**：若跨運具夥伴關係無法建立，或乘客不願在中興渠道做跨運具付費（既有 MaaS 已佔據），則 NO-GO。
- **是否刻意不追求**：**預設不追求（本案範圍外的商業依賴過重）**——列為遠期願景，但其成敗繫於本案無法控制的跨業者整合，故不應佔用 Phase 2 早期資源。

### 拐點 D — 電動車隊智慧能源排程（EV Energy Scheduling）｜複用：排班引擎（擴充充電約束）

- **觸發拐點（具體決策 + 證據門檻）**：**僅當** (i) 中興電動車隊達一定規模（充電排程的最佳化價值隨電動車比例上升而顯現），**且** (ii) 排班引擎已落地穩定（拐點 D 是排班引擎的擴充，非新引擎），**且** (iii) 電價結構（時間電價/需量）使「充電排程最佳化 + 電價套利」有可量化節省 → 才擴充能源排程。**外部政策時鐘**：2030 客運車輛電動化推動計畫（9,400 輛市區公車、NT$643億，PSR-R1, retrieved 2026-06-04）使電動化為政策方向，但**2024 年底電動公車僅佔 18%、7 縣市零電動公車**（PSR-R1）——政策進度**慢於目標**，故能源排程的需求成熟度取決於中興實際電動化進度，非政策名目時點。
- **複用論述**：草案 §3.5「排班引擎擴充充電約束即可」——**本文件確認此為複用論述最強的一項**：充電約束是排班 OR 引擎的約束擴充（TA §2.1 約束建模框架直接複用），增量工程最小。
- **信心**：**中（Medium）**（複用強）但**時點低信心**（取決於中興電動化進度，PSR-R1 顯示政策落後）。
- **證偽條件**：若中興電動車隊規模長期偏低（政策落後使電動化緩慢，PSR-R1），則充電排程最佳化價值不足以觸發；若電價結構無時間差（無套利空間），則 NO-GO。
- **是否刻意不追求**：**追求（複用最強），但時點 gated 在中興電動化進度**——不預設時點，隨電動車比例上升而觸發。技術上是排班引擎的低成本擴充，故 viability 比 DRT/MaaS 高。

### 拐點 E — 自駕接駁試點（Autonomous Shuttle Pilot）｜複用：OD 模型 + 調度能力

- **觸發拐點（具體決策 + 證據門檻，最高門檻）**：**僅當** (i) 自駕技術與法規在台灣成熟到可商業營運（**非試點**），**且** (ii) 中興有適合的固定路廊/場站/園區（自駕先行場景），**且** (iii) 自駕單位經濟優於人工駕駛（含車輛資本 + 安全員）→ 才試點。**外部成熟度錨**：台灣 2025-05 首輛 Level 3 自駕電動巴士（UN R157）、台北市目標 **2029** 首條自駕公車路線（PSR-R2, retrieved 2026-06-04）——**仍在試點/法規階段**，商業成熟尚需數年。
- **複用論述**：草案 §3.5「資料與調度能力是入場券」——OD 模型/調度複用，但**自駕車隊 + 感知/控制為外部硬體**（§1 矩陣），本案資產僅為「入場券」非充分條件。
- **信心**：**低（Low）**。自駕商業成熟度取決於本案完全無法控制的外部技術/法規（PSR-R2 顯示 2029 才目標首條路線），時點最遠、最不確定。
- **證偽條件**：若自駕法規/技術在台灣商業營運仍不成熟（PSR-R2 顯示尚在試點），或自駕單位經濟未優於人工，則 NO-GO。
- **是否刻意不追求**：**預設不追求（外部成熟度未到，本案資產僅為入場券）**——列為最遠期願景，本案的角色僅是「保留入場券」（資料與調度能力），不投入自駕本身。

### Phase 2+ 拐點優先序綜結（依 viability + 複用強度，非依草案時間軸）

| 拐點 | 複用強度 | viability 信心 | 觸發門檻高度 | 路線圖立場 |
|---|---|---|---|---|
| **A 預測式營運** | 最強（同特徵庫加 ML 層） | 中 | 低（資料足即可） | **優先追求** |
| **D 電動能源排程** | 最強（排班引擎擴充） | 中（時點低） | 中（隨電動化進度） | **追求，時點 gated** |
| **B DRT ★** | 中（OD 複用，新引擎） | **低（viability 未證實）** | **高（密度+成本雙門檻）** | **預設不追求；俟證據** |
| **C MaaS** | 中（知識庫複用，重整合） | 低（商業依賴外部） | 高（跨業者整合） | **預設不追求（範圍外依賴）** |
| **E 自駕** | 弱（資產僅入場券） | 低（外部成熟度未到） | 最高（法規+技術+經濟） | **預設不追求；保留入場券** |

### Inversion Check
Phase 2+ 拐點「A/D 優先、B/C/E 預設不追求」的優先序會錯誤，若以下成立：其一,若中興所在區域有大量**低密度偏鄉/離峰路線**（駕駛缺工下固定班次難維持），則 DRT（拐點 B）的密度甜蜜點可能真實存在，且 Milton Keynes 式優化（PSR-R3）可使其成本有效——此時 B 的優先序應上修，「預設不追求」過於保守（呼應 MA MR5 + PSR-R3 的「低密度具成本效益」例外）。其二,若中興電動化進度遠快於全國平均（PSR-R1 顯示全國落後，但個別業者可能領先），則能源排程（拐點 D）的觸發時點提前，D 應從「時點 gated」升為「近期追求」。其三,若自駕法規在 2029 前意外加速（PSR-R2 的 5,000 駕駛缺口政策壓力可能加速法規，digitimes 報導），且中興有園區/固定路廊，則自駕（拐點 E）的外部成熟度門檻提前達成，E 不應預設排除。三者皆須中興路網密度結構 + 中興電動化進度 + 台灣自駕法規進展驗證——**全部為本案範圍外的外部變數，故路線圖以拐點條件而非承諾呈現正是對此不確定性的正確回應**。

### Second-Order Effects
若 Phase 2+ 拐點優先序成立，第一個下游後果是：**落地後的資源應優先投入 A（預測式營運）與 D（能源排程）這兩個複用最強、viability 最高的拐點**，而非草案 §3.5 時間軸暗示的「先 DRT 後 MaaS」順序——草案的時間軸（2–4 年 DRT、2–5 年 MaaS）會誤導中興把資源投向 viability 未證實的場景，本文件的「依複用+viability 而非時間」排序是對草案的實質修正（保守立場 D3 的延伸）。第二,因 B（DRT）與 C/E 預設不追求，**Phase 2 早期的投資聚焦於 A/D，使資料底座飛輪的回報更快兌現於低風險場景**——這降低了「門票論」的兌現風險（門票先在 A/D 上變現，而非押注在 DRT/自駕的不確定 viability 上），這要求 Report Synthesizer 在願景敘事中強調 A/D 為近期可兌現、B/C/E 為遠期選項。第三,DRT 的「viability 未證實」標註（PD-CONTRA-1 item 2）直接連動到 Risk Analyst——**若提案把 DRT 當既定下一步，會在中興投入後發現 viability 不成立（MA-R7）而損害信任與資本**，故 Risk Analyst 須把「Phase 2+ 場景的 viability 高估」列為一個獨立風險項（與 §0 Second-Order 的「敘事風險」一致），且本路線圖的拐點條件正是該風險的緩解機制。

---

## 5. 護城河衰退窗與防禦加速拐點（Moat Decay Window）— 集團自建威脅的時間賽跑

> 依 dispatch 任務 2 + MA §2.3（護城河 composite 0.40、持久性 **2–3 年**）+ MA-R10/MA §2.7 T1（中興巴士集團自建為**最高機率長期競爭威脅**）+ OPS-D5（護城河施工為營運責任）。本節定義一個**時間敏感的策略拐點**：護城河防禦必須在衰退窗內完成，且若集團自建訊號出現須加速。

### 5.1 護城河衰退窗的時間結構

The evidence supports a moat-decay window of 2–3 years at Medium confidence because MA §2.3 護城河 composite 僅 0.40（中度且衰退），其中轉換成本（2/3）與技術/資料（2/3）兩項**皆在衰退**——Via/Remix 綑綁侵蝕綜效（MA-R6）、人員流動侵蝕信任（product-definition §6）。這意味本案的可防禦性**有時間上限**：護城河施工（OPS-D5 隱性知識萃取綁定）必須在 POC + 落地早期（前 2–3 年）完成，逾期則差異化（MA Axis-2 僅 10–20%）被競品/自建抹平。

### 5.2 防禦加速拐點（明確的 IF-THEN 觸發）

> 依 dispatch 範例「moat-defense acceleration IF group self-build signal MA-R10 materializes within the 2-3yr decay window」。

| 監控訊號 | 觸發條件（具體） | THEN 加速動作 | 證據 |
|---|---|---|---|
| **集團自建訊號（T1）** | **IF** 中興所屬集團（基隆/指南/光華/淡水/新北/統聯/亞捷，MA-R10）在 2–3 年衰退窗內**設立共用 IT/資料部門或啟動跨集團資料底座**（內化「五模組共用」邏輯，MA §2.7 T1） | **THEN** 加速護城河施工：(a) 深化隱性知識萃取綁定（排班規則 + 跨模組 know-how 綁進中興特徵庫/知識庫，OPS-D5）；(b) 加速集團內擴張（把中興 reference 轉為集團其他業者的早期案，搶在自建決策前，MA SOM Year 3）；(c) 以「達標才付款 + 已養成資產 + 切換成本」降低自建誘因 | MA-R10；MA §2.7 T1；OPS-D5 |
| **引擎商直銷訊號（T2）** | **IF** Optibus/Via 與台灣 SI 合作推出「引擎直售 + 薄資料整合」在地化打包（MA §2.7 T2，Via IPO 後擴張壓力） | **THEN** 結構性鎖定「資料治理 + 陪跑 + 風險封頂」總價值軸，避開引擎價格戰（呼應 financial §7 floor price + 行銷定位） | MA §2.7 T2；MA-R6 |
| **差異化被壓穿訊號** | **IF** Q1 證實中興資料意外乾淨（自建/SI 不再反覆失敗），使 Axis-2 差異化由 10–20% 壓向接近零（market-analysis 證偽條件 b） | **THEN** SWITCHING COST RISK 由「須揭露」升級為「致命」，落地擴張的 floor price 重估，可能須縮減落地範圍或退出 | MA §2.6；financial §7 |

### 5.3 護城河施工的時點要求（給 Operations 落地維運）

護城河施工（OPS-D5）**不是落地後的選配，而是 POC + 落地早期的時間賽跑**：因衰退窗僅 2–3 年（MA §2.3），且乙方落地經濟學的回收繫於維運留存 ≥2 年（financial §4），**若護城河在前 2 年未施工到位，集團自建（T1）一旦發生，維運留存崩向 <1 年、LTV:CAC 跌破 1:1**（financial §4 second-order）。故防禦加速拐點是乙方**生存攸關**的拐點，非競爭策略的錦上添花。

### Inversion Check
護城河衰退窗「2–3 年、須在窗內施工、集團自建觸發加速」的判定會錯誤，若以下成立：其一,若 Q1 證實中興（與集團）的資料治理需求遠比假設深、且自建/SI 在中興具體資料現實下反覆失敗（印證「資料餵不進去」共因），則護城河轉換成本項由 2/3 升至 3/3、衰退窗延長至 3 年以上，防禦加速的急迫性下降（呼應 MA §2.6 Inversion 一）。其二,若中興巴士集團經盡職調查確實無自建意願或 IT 量能薄弱（PS-R9 集團 IT 量能未知），則 T1（最高機率威脅）機率下修，防禦加速拐點可能永不觸發，整個衰退窗論述從「緊迫」轉為「有餘裕」。其三,若 Optibus/Via 明確不進入台灣中型業者市場（小市場低優先，MA §2.6 Inversion 二），則 T2 訊號機率下修、引擎商直銷威脅減弱。三者皆須 Q1 資料盤點 + 對中興集團 IT 結構盡職調查 + Optibus/Via 台灣策略驗證。

### Second-Order Effects
若護城河衰退窗成立，第一個下游後果是：**Operations 的落地維運計畫必須把「隱性知識萃取的深度與綁定」設為前 2 年的核心 KPI**（而非僅交付系統），因為護城河漏水直接等於乙方 LTV 蒸發（financial §4 second-order）——這把 OPS-D5 從「營運責任」升級為「乙方生存的時間賽跑」，且要求 Risk Analyst 把「護城河施工不足 + 集團自建」列為威脅乙方財務存活的耦合風險（PD-RISK-NOTE-1 乙方 cluster + MA-R10）。第二,因衰退窗與乙方維運回收期（2–3 年）重疊，**乙方的理性策略是在 POC + 落地早期最大化集團內擴張（把中興 reference 轉為集團其他業者的案）**，搶在集團自建決策成形前建立多點綁定——這把 Marketing 的 GTM 從「單客戶銷售」延伸為「集團內 reference 擴張競賽」，且時間窗有限。第三,防禦加速拐點的三個訊號（T1/T2/差異化壓穿）都須**持續監控**而非一次性評估——這要求落地維運合約納入「競爭訊號監控」為乙方的持續責任，是本路線圖對落地維運範圍的具體延伸（呼應 technical §8 落地維運合約須納入持續工項）。

---

## 6. 刻意不追求的未來場景（Focus-as-Subtraction）— 路線圖的減法紀律

> 依 strategic-thinking-patterns：PR/FAQ 於路線圖不適用，但 **Focus-as-Subtraction 紀律適用**。本節明確列出**路線圖刻意不追求或預設排除的未來方向**，每項說明邊界理由。這延續 product-definition §7「本產品不是什麼」到 Phase 2+，確保未來敘事不蔓延為「什麼都做」。

| # | 刻意不追求的方向 | 理由（邊界存在的原因） |
|---|---|---|
| 1 | **不把 DRT 當作既定的下一階段**（NOT DRT as an assured next phase） | *理由（證據限制，PD-CONTRA-1 item 2 硬性）*：Singapore on-demand 試驗不具成本效益（MA-R7）+ 廣義文獻證實 DRT per-passenger 成本通常高於固定路線（PSR-R3）。DRT viability 是**條件性**的（密度+成本雙門檻，§4-B），非預設。把 DRT 當既定下一步會在 viability 未證實時反噬信任與資本。 |
| 2 | **不在落地早期投入 MaaS / 自駕**（NOT MaaS/autonomous in early landing） | *理由（外部依賴 + 成熟度）*：MaaS 成敗繫於本案範圍外的跨業者整合與乘客習慣（§4-C）；自駕繫於外部技術/法規成熟（台灣 2029 才目標首條路線，PSR-R2）。兩者本案資產僅為「入場券」或「部分複用」，非充分條件。早期投入會把資源從複用最強的 A/D 拐點抽走。 |
| 3 | **不把 Phase 2+ 寫成固定時間軸或承諾**（NOT a committed multi-year trajectory） | *理由（保守立場 D3 + 證據未驗證）*：Phase 2+ 的前提（C1 資料就緒、POC 達標）提案前全未驗證，且草案 §3.5 自標「不報價、Phase 2+ 藍圖」。把願景寫成承諾會在 Q1 紅燈或 POC 未達標時跳票（文件級證偽條件），重演 §5 PR/FAQ Q5（無法承諾回收期）的弱點。 |
| 4 | **不擴張到跨集團/跨業者平台（100x）作為本案延伸**（NOT 100x cross-operator platform） | *理由（範圍 + 技術重架構，product-definition §8 OUT）*：100x 須換 lakehouse + 多租戶隔離 + 個資跨主體治理（technical §6 100x OUT-of-scope）。這是新產品線而非本案飛輪的延伸，明確在 product-definition §8 排除範圍內。把它納入會把 100x 的重架構成本隱含進門票論，造成期待落差。 |
| 5 | **不對 Phase 2+ 場景報價或承諾報酬**（NOT pricing/ROI commitment for Phase 2+） | *理由（證據限制 + 風險對等）*：Phase 2+ 報酬取決於落地後實測 + 外部變數（電價、自駕經濟、跨業者整合），提案前不可計算可防禦數字（延續 product-definition §9「不承諾固定回收」+ web-search-mandate）。以拐點條件取代報價，保護雙方不過度承諾。 |

**減法結論**：The evidence supports that the roadmap deliberately pursues only A (predictive ops) and D (energy scheduling) in early landing, while deferring B/C/E and excluding 100x, at Medium confidence because A/D 複用最強、viability 最高（§4），而 B（DRT）viability 未證實（MA-R7/PSR-R3）、C/E 依賴外部成熟度（PSR-R2）、100x 明確 OUT（product-definition §8）。**這個減法是路線圖可信度的來源**——一張「什麼都做、五年全包」的路線圖會在第一個未驗證前提上崩塌；一張「只在證據成立時做特定拐點」的路線圖才守得住保守立場。

### Inversion Check
減法紀律「只追求 A/D、其餘預設不追求」會錯誤，若以下成立：其一,若中興的策略意圖是「一次性取得完整未來藍圖以說服董事會」（而非務實聚焦），則過度減法可能在願景說服力上失分，須補一張「完整五場景願景頁」作為演講素材（但簽約承諾仍須守減法，§6-3/§6-5）。其二,若某個被預設排除的場景（如 DRT）在 Q1 後的 OD 模型實證下意外顯示中興有強密度甜蜜點走廊（PSR-R3 低密度例外），則該場景應從「不追求」上修為「追求」——減法是**基於當前證據**的，新證據可改變它（呼應 §4 Inversion）。其三,若 2030 電動化政策（PSR-R1）對中興構成硬性合規義務，則能源排程（D）從「選項」變「義務」，且可能拉動相鄰場景（如電動車隊的預測式維護），減法的邊界須隨政策義務調整。三者皆須董事會策略意圖 + Q1 OD 實證 + 中興電動化義務驗證。

### Second-Order Effects
若減法紀律成立，第一個下游後果是：**Report Synthesizer 的願景敘事必須明確區分「近期可兌現（A/D）」與「遠期選項（B/C/E）」與「明確排除（100x）」三層**，不得把五場景平鋪為等價的「未來計畫」——這是 report-quality-standard narrative-coherence 對願景段的具體要求，且與 §4 拐點優先序一致。第二,因減法把資源聚焦於 A/D，**乙方的落地維運投入與護城河施工（§5）得以集中**，不被 DRT/MaaS/自駕的探索性投資稀釋——這提高了乙方在衰退窗內把護城河施工到位的機率（§5 second-order），間接保護乙方落地經濟學。第三,減法紀律延續 product-definition §8 的 Selective Expand 到 Phase 2+，意味**整個 P-Team 管線的六份分析 + 兩份產品策略文件在「不蔓延」這一點上天然一致**——市場不假設五場景全營收、財務不為未報價場景建模、技術不為 100x 規劃，這降低了 Report Synthesizer 階段的矛盾風險（呼應 product-definition §7 second-order「六份分析天然一致」）。

---

## 7. 對下游的交接（Handoff Notes）

本未來路線圖建立於六份上游分析之上（**不變更其結論**），供 Risk Analyst 與 Report Synthesizer 使用：

- **Risk Analyst**：(1) 把「Phase 2+ 場景被當成承諾而非選項」列為獨立**敘事風險**（§0/§4 Second-Order）；(2) DRT viability 未證實（MA-R7/PSR-R3）已標註為相鄰機會而非既定階段（§4-B、§6-1，PD-CONTRA-1 item 2 已執行）；(3) 護城河衰退窗 2–3 年 + 集團自建（T1）防禦加速拐點為乙方生存攸關風險（§5，PD-RISK-NOTE-1 乙方 cluster）；(4) POC→落地的**雙重可行性**（甲方 GO ≠ 乙方划算）須在 verdict 中不混淆（§3.2，PD-RISK-NOTE-1）。
- **Report Synthesizer**：(1) 投資人版**不可呈現 SaaS 式五年成長承諾**，須以 gated 拐點 + 低信心呈現 Phase 2+（§0 Second-Order、financial §4 second-order）；(2) 願景敘事分三層——近期可兌現 A/D、遠期選項 B/C/E、明確排除 100x（§6 Second-Order）；(3) 決策者版的「門票論」（草案 §9.2 演講弧第 6 點）須與 C1 條件綁定，不得寫成無條件承諾（§1 Second-Order）；(4) POC→落地拐點對兩個受眾呈現不同面向（甲方風險封頂 / 乙方 marginal 經濟學），narrative-coherence 禁止隱藏任一面（§3.3 Second-Order）。
- **Planning Director**：本文件與 go-to-market.md（Marketing Strategist 並行產出）為 phase-4 兩份獨立交付，無 file-ownership 衝突（PD-DISPATCH-4）。本路線圖未發現與上游六份分析的矛盾（見下）。

### 與上游的一致性檢查（矛盾旗標）

本路線圖**未發現與上游六份分析的矛盾**。已對齊並延伸：
- product-definition §8（基礎版優先 + 完整版 Q2 gated）→ §2 D10 拐點；§9（不承諾固定回收）→ §3.1 條件式 + §6-5。
- market-analysis MA-R7（Singapore DRT not cost-effective）→ §4-B viability-unproven（PD-CONTRA-1 item 2 執行）；MA §2.3 護城河 2–3 年 + MA-R10 T1 → §5 衰退窗 + 防禦加速。
- technical-feasibility §3.2（C1 資料超支）→ 文件級證偽條件 + §1 飛輪繫於 C1；§6（10x 同棧、100x OUT）→ §1 複用論述 + §6-4 排除 100x。
- financial-model §2.2（POC 保守負毛利）/§4（LTV:CAC 2.4–5:1、durability 2–3 年）→ §3.2 乙方經濟學誠實揭露（PD-RISK-NOTE-1）。
- operations-plan §3.3（D10 flex-up）/§4.3（C1 三段停損）→ §2 閘門鏈；OPS-D5（護城河施工）→ §5。
- **保守立場（D3）一致**：草案 §3.5 五年情境並列為樂觀對照，本文件主張為拐點條件 + 信心 + 證偽。

---

*Future Roadmap v1.0 · Product Strategist (pass-2) · 2026-06-04 · 框架變體：未來路線圖（Future Roadmap, Custom）· 信心水準：Low–Medium（分層）· 根證偽條件：C1 資料就緒紅燈使 Phase 2+ 飛輪前提作廢 · DRT 標註：viability-unproven adjacency（PD-CONTRA-1 item 2）· 保守立場：草案 §3.5 五年情境並列為樂觀對照，非承諾*
