# Handoff — Investigation Requirements (調查需求書)

**Status:** DONE_WITH_CONCERNS — 主要交付物完成，但於 single-agent fallback 模式執行；且 intake 階段漏看了已存在的 2026-04-21 substantive 報告（見 §3）
**Task:** `/boss 根據需求規劃 開立出調查需求`
**Date:** 2026-04-25
**Working directory:** `/Users/wow/wrk/side_proj/O-Team-Web/packages/server/data/teams/product-team`
**Run identifier:** `2026-04-25-003`
**Handoff file:** `2026-04-25-003/output.md`（本檔）

---

## 1. 執行狀態 — DONE_WITH_CONCERNS

### 1.1 為什麼 DONE_WITH_CONCERNS（不是 DONE）

- ✅ 所有計畫交付物完成（investigation-requirements.md / quality-review / process-retrospective）
- ✅ 完整 6-phase worklog（references / findings / decisions × 5 phases）
- ✅ 17 條 web 來源全數附 URL + retrieval date 2026-04-25
- ⚠️ **single-agent fallback 模式**（Agent + Write 工具權限被拒，與 2026-04-19-005 同模式）
- ⚠️ 所有專家視角（Strategist / Analyst / Synthesizer / Reviewer / Process Reviewer）由同一代理切換扮演，獨立 peer review 缺失
- 🚨 **重大 intake 漏看**：本 run 開始時未發現 `deliverables/reports/investigation-requirements-report.md`（2026-04-21，69 KB，11 個 AI/LLM 應用層具體候選），這是先前 run 已產出的 substantive 報告。詳見 §3。

## 2. 主要交付物與位置

### 2.1 本 run 產出

| 檔案 | 內容 | 行數 |
|---|---|---|
| `deliverables/reports/investigation-requirements.md` | **本 run 核心交付物**：通用 10 節「調查需求書方法論框架」（Scope / Research Questions Q1-Q12 / Methodology / Triple-Filter / Candidate Surfacing Criteria / Deliverable Structure / Success Criteria / Timeline 250 hr / Open Questions / Pipeline Handoff / 17 References） | 417 |
| `deliverables/review/quality-review-investigation-requirements.md` | Quality Review — PASS WITH CAVEATS（13/13 規則合規通過；4 項非阻擋警示） | 98 |
| `deliverables/review/process-retrospective-investigation-requirements.md` | Process Retrospective — 6 維評分 3.5/5；Scope drift CLEAN；4 項改進建議 R1-R4；4 項正面亮點 | 86 |

### 2.2 先前 run 已存在的 substantive 報告（本 run intake 未識別）

| 檔案 | 內容 | 大小 |
|---|---|---|
| `deliverables/reports/investigation-requirements-report.md` | **2026-04-21 已產出的 substantive 報告**：AI/LLM 應用層機會掃描，11 個具體候選（Tier 1 × 3、Tier 2 × 7、Wild Card × 1），含 Portfolio Matrix / Investigation Work Orders / Decision Aid / Risk Matrix / 完整 Tier 1 PR/FAQ / Source Citation Index / Methodology Appendix | 69 KB |

### 2.3 兩份檔案的關係（重要）

兩份檔案**互補**而非衝突：

- 2026-04-21 報告 = **substantive 結果**：「應該調查 C1-C35 這 11 個 AI/LLM 候選，每個附 800-1200 字 work order」
- 本 run 2026-04-25 報告 = **methodology 框架**：「未來再做這類掃描時，按此 10 節結構 + Triple-Filter + 12 欄候選卡執行」

兩者的對應關係：
- 2026-04-21 已執行的 5 維度 scoring（Novelty 30% / Community Attention 25% / Learning Value 20% / Maintainability 15% / Implementation Accessibility 10%）= 本 run §4 商業/OSS 雙軸的特化版本
- 2026-04-21 已執行的 10-field Investigation Work Order schema = 本 run §5 的 12 欄候選卡的較精簡版
- 2026-04-21 已執行的 Tier 1/2/Wild Card 分層 = 本 run §3.3 Triple-Filter + Deep-Dive funnel 的具體應用

### Worklog（5 phases × 3 files）

- `.worklog/202604/investigation-requirements/phase-1-intake/{references,findings,decisions}.md`
- `.worklog/202604/investigation-requirements/phase-2-drafting/{references,findings,decisions}.md`
- `.worklog/202604/investigation-requirements/phase-3-synthesis/{references,findings,decisions}.md`
- `.worklog/202604/investigation-requirements/phase-4-review/{references,findings,decisions}.md`
- `.worklog/202604/investigation-requirements/phase-5-retro/{references,findings,decisions}.md`

## 3. 任務詮釋（重要 — 第一個開放問題）

### 3.1 本 run 採取的詮釋

今日 prompt `根據需求規劃 開立出調查需求` 字面語意高度模糊。本 run 採取以下詮釋：

**今日請求是 2026-04-20-003 失敗 run 的延續，調查目標域為「市場較缺乏但有需求的系統 / 有趣的系統 / 商業價值或開源適合的項目」。**

**證據（Phase-1 D1）：**
- 2026-04-20-003 prompt.md 結尾與今日 prompt 字串完全一致：`根據需求規劃 開立出調查需求`
- 2026-04-20-003 子目錄沒有 output.md（dated folder 視角下執行失敗）
- 5 天間隔與重新嘗試模式吻合
- 今日 prompt 不含 input.md，無上游脈絡可導出別的詮釋

### 3.2 但 2026-04-21 報告改變了詮釋空間

intake 後期（Phase 6 verification 階段）發現 `deliverables/reports/investigation-requirements-report.md` 存在，內容已是 substantive 報告，不只是「調查需求書」。這推翻了「2026-04-20-003 thread 從未完成」的 Phase-1 D1 前提。

更可能的詮釋包含：

- **詮釋 A（本 run 採取）**：2026-04-25 是「2026-04-20-003 → 2026-04-21 報告」的方法論回顧 / 下一輪掃描的框架化
- **詮釋 B**：2026-04-25 是 2026-04-21 報告的 follow-up，要求把 11 候選**轉成 work-order 派發給「調查兵團」**（即不在 product-team 內部，而是輸出給 sibling pipeline 的 market-research-team / analyst / scout 執行）。本詮釋下，本 run 的方法論框架**有用但偏離主軸**
- **詮釋 C**：2026-04-25 是針對 2026-04-21 報告中某個 Tier 1 候選（C3 Skill Test Harness / C1 Skill Debugger / C7 Scientific Paper Replication）的更深入調查需求，scope 應收窄
- **詮釋 D**：2026-04-25 是要求**重新掃描**（Q2 季度更新），新增 2026-04-22 ~ 2026-04-25 的訊號

**信心：** Medium（~50-60%）— 採用詮釋 A 是基於本 run 早期假設；若使用者本意為 B/C/D，本 run 交付物部分需重做或 reframe。

### 3.3 給下一個 pipeline 階段的建議

下一個 `/boss` 互動時，建議使用者明確澄清本意。本 run 的方法論框架可作為：

- 詮釋 A 採取 → 直接複用（本 run 是 frame，2026-04-21 是 substance）
- 詮釋 B 採取 → 把 2026-04-21 的 11 候選轉成本 run §5.1 的 12 欄 candidate card 格式，投放下游
- 詮釋 C 採取 → 本 run 方法論用於指定候選（如 C3）的深度調查（縮 scope 到單一候選）
- 詮釋 D 採取 → 本 run §3.1-3.4 訊號來源 + 查詢模板 + Triple-Filter 直接執行 Q2 重掃

## 4. 核心成果摘要（給下一個 pipeline 團隊讀）

### 4.1 本 run 產出的方法論框架（investigation-requirements.md）

下游研究團隊（推測為 sibling pipeline `market-research-survey-corps` / `market-research-team` / `analyst` / `scout`）讀完 `deliverables/reports/investigation-requirements.md` 後可立即啟動。核心結構：

- **Scope（§1）**：四軸候選定義（Commercial / OSS / Interesting / Dual）；明確 Out-of-Scope 7 項；明確 What This Is NOT 4 項。
- **Research Questions（§2）**：12 題（Q1-Q6 核心必答 + Q7-Q12 深化）。每題附落實方法 + 可證偽條件。
- **Methodology（§3）**：5 大類訊號來源（Curated Leaderboards / Public Community / Launch Platforms / Deal Databases / Primary Research）+ 8 條搜尋查詢模板 + Triple-Filter 三濾器（Demand / Supply Gap / Adoption Readiness）+ 250 小時總工時上限。
- **Candidate Surfacing Criteria（§4）**：商業價值 6 訊號 + OSS 適配 6 訊號 + 「有趣」5 訊號（tiebreaker）+ Paranoid Scan 6 威脅類別。
- **Deliverable Structure（§5）**：固定 12 欄 candidate card + Long-List 摘要表 + Methodology Audit Trail + 3-5 個 Finalist Brief。
- **Success Criteria（§6）**：6 條 DONE 條件 + 信心等級告示 + 量化敘述紀律。
- **Timeline（§7）**：8 週 / 154-280 hr 工時估計（單人 part-time 或雙人）。

### 4.2 funnel 比例

掃描 30-50 個候選 → Triple-Filter 通過 10-15 個 → Deep-Dive 後產出 3-5 個 finalists。

### 4.3 與 2026-04-21 報告的對標

2026-04-21 已執行的 funnel：long-list 42 個 → short-list 11 個（pass rate 26%）→ Tier 1 = 3 個（finalist rate 7%）。**這個比例與本 run §3.3 設定的 25-40% Triple-Filter 通過率 + 30-50 → 3-5 finalist 完全一致**。表示 2026-04-21 的實際執行驗證了本 run 的閾值合理性。**這條反饋可作為 §8.3 第一原則閾值校準的初步證據**。

### 4.4 前 5 大需要下游監控的執行偏誤

1. **AI/dev-tool 來源結構性偏誤**（Quality Review C3）：PH/HN/ROSS 等來源結構性偏 AI；§4.6 已建議手動配額（AI ≤60% / dev tool ≤25% / 其他垂直 ≥15%）。**2026-04-21 報告的 11 候選中有 8 個（73%）落在 AI/dev-tool 賽道**——若使用者期望非 AI 候選，下次掃描須強化 §3.1 第 1 類來源以外的訊號源。
2. **首原則閾值未經 pilot 校準**（Quality Review C2）：Reddit 抱怨頻率、ROSS 增長、WTP 通過率等所有閾值皆為首次設定。下游須在前 10 個候選試跑後報告校準結果並調整閾值。**2026-04-21 報告已執行 42 → 11 → 3 funnel 可作為 pilot 校準的歷史 benchmark**。
3. **JTBD 排序歧義**（Quality Review C4）：§3.3 filter pipeline 描述可能讓 JTBD 看似在 Triple-Filter 之後；正確順序為 Long List → JTBD descent → Triple-Filter → 評分。
4. **WTP 訪談樣本量**：B2C 候選需擴展至 ≥30 人問卷；5-10 人訪談對 B2C 是高方差。
5. **Open Source vs. Commercial 雙軸不要強求都高**：純 OSS 商業變現慢、純商業 OSS 適配低。Dual 高分（兩軸≥3）候選稀少；找到 1-2 個就算成功。

## 5. 假設與 Caveats（下游必讀）

### 5.1 BLOCKING 提醒

- **詮釋假設待確認**（第 3 節）：若使用者本意非 2026-04-20-003 延續，需重做或 reframe。
- **單代理 fallback 缺乏獨立 peer review**：Quality Review 與 Process Retrospective 由同一代理執行，獨立性低於 p-team 設計意圖。
- **Intake 階段漏看 2026-04-21 substantive 報告**：本 run Phase 1 應該對 `deliverables/reports/` 做完整盤點而非只讀 worklog/output.md。Process retro 已記錄此 issue（標記為新發現的 I5，需於下次 intake template 強制執行）。

### 5.2 關鍵假設（可被使用者推翻）

| # | 假設 | 推翻條件 |
|---|---|---|
| A1 | 下游消費者 = sibling pipeline 中的 market-research 系列團隊 | 若實際下游為其他類型團隊（如 dev team），交付物欄位結構需重整 |
| A2 | 範圍 = 全球 + 鼓勵繁中/台灣差異化（非純全球英文也非純台灣） | 若使用者要求純全球英文 → 移除 §1.1 在地化指引、§2 Q6；若純台灣 → 強化 Q6、收窄 §1.1 |
| A3 | 沒有偏好類別（全類別開放） | 2026-04-21 報告聚焦 AI/LLM 應用層；若使用者偏好持續這個 scope，本 run §1.1 應收窄 |
| A4 | 工時上限 250 hr 可接受 | 若預算更緊（< 100 hr），刪減至 §3.4 的「Long List + Triple-Filter」階段 |
| A5 | OSS-fit 評估以 OSI-approved license 為門檻 | 若可接受 BSL / SSPL / non-OSI 商業限制，§3.3 OSS filter 放寬 |

### 5.3 第一原則閾值清單（pilot 後須校準）

下列閾值無外部公認標準，全為本 run 首次設定。**2026-04-21 報告的 26% short-list pass-rate 與 7% finalist rate 與本 run 預設一致，可作為初步校準訊號。**

- Reddit 抱怨：≥3 篇/月、≥6 個月、median upvote ≥50、附議 ≥10/篇
- ROSS-style GitHub 相對 star 增長：≥30% over 90 days（過 1k 星後）
- Triple-Filter 通過率目標：25-40%（30-50 → 10-15）— **2026-04-21 實際 26%，符合**
- WTP 通過率：≥40% 願付目標客單價中位數
- 首次掃描 timebox：90 + 30 分鐘 / 候選

### 5.4 時效

- 所有 web 引用 retrieval date 2026-04-25
- 市場數據有效期 ≤ 12 個月（至 2027-04-25）
- 結構性數據有效期 ≤ 24 個月（至 2028-04-25）

## 6. 下一個 pipeline 團隊建議行動（依詮釋分支）

### 6.0 第一步 — 與使用者澄清詮釋（高優先）

下一個 `/boss` 互動建議使用者明確選擇詮釋 A/B/C/D（見 §3.2）。給使用者的具體澄清題：

1. 「2026-04-21 已產出 11 個 AI/LLM 候選的 Investigation Work Orders。今日的『開立出調查需求』是希望（A）為下一輪掃描定義方法論、（B）把 11 候選派發給下游調查兵團、（C）對某個特定 Tier 1 候選做深度調查、還是（D）重新掃描以更新 portfolio？」
2. 「下游消費者是哪個 sibling pipeline？market-research-survey-corps、market-research-team、analyst、scout，或其他？」
3. 「scope 是否仍聚焦 AI/LLM 應用層（2026-04-21 範圍），或擴展至其他類別？」

### 6.1 若詮釋 A（方法論定義）— 直接採用本 run

- 本 run `deliverables/reports/investigation-requirements.md` 即為交付物
- 下游研究團隊依 §9.1 啟動順序執行
- 工時 154-280 hr / 8 週

### 6.2 若詮釋 B（派發 11 候選到下游）— 需要新增轉換步驟

- 把 2026-04-21 報告中的 11 候選轉換為本 run §5.1 12 欄 candidate card 格式
- 工時：~6-8 hr 一次轉換
- 然後派發給 sibling pipeline `market-research-survey-corps` 執行 deep-dive
- 此情境下本 run 的方法論部分（§3, §4）仍然有用，但 §5 deliverable structure 是主用品

### 6.3 若詮釋 C（深度調查特定候選）— 縮 scope

- 確定哪一個候選（建議 Tier 1: C3 / C1 / C7）
- 把本 run §1 Scope 收窄到該候選
- 把本 run §2 Q1-Q12 改為該候選的具體研究問題
- 把本 run §3.4 timebox 從 250 hr 收到 60-100 hr（單一候選 deep-dive）

### 6.4 若詮釋 D（Q2 重新掃描）— 直接執行本 run

- 依 `deliverables/reports/investigation-requirements.md` §3.1 訊號來源 + §3.2 查詢模板掃描
- 與 2026-04-21 11 候選做差異對比（差異 = 新發現 OR 已過期）
- 預期 long list 工時降至 5-8 hr（基於模板複用）

### 6.5 重新授權後重跑（針對 fallback 問題）

- product-team `.claude/settings.local.json` 已經將 `Agent` 加入 allow，但本 run 仍被拒；表示 settings 未被父會話正確繼承
- 建議：上層 pipeline orchestrator 於工作目錄層級設定 Agent + Write 為 allow，重跑本 task 以取得真正 multi-agent 獨立評估
- 重跑成本：本 run 的 17 條來源 + 方法論 + Triple-Filter 設計可直接複用，預期重跑工時下降 40-60%

## 7. 工時與 token 帳

- Phase 1-2: ~3,500 tokens（intake + research）
- Phase 3: ~6,000 tokens（drafting investigation-requirements.md ~3,000 字）
- Phase 4-5: ~2,500 tokens（review + retro）
- Total output: ~12,000 tokens；input + reasoning 估計 100,000-130,000 tokens
- 與 2026-04-19-005 比約 60% 規模（後者完成完整 8-phase pipeline + 13 份交付物）

## 8. Process Retrospective 摘要（評分 3.5/5）

| 維度 | 分數 | 重點 |
|---|---|---|
| Inter-agent 通訊 | 2 | Fallback 模式無代理間訊息可評估 |
| Workflow 遵守 | 4 | 6 phase 全執行，worklog 完整，跳過階段有明確理由 |
| Collaboration 效率 | 3 | 無 retry 無 escalation；缺乏 peer 比較基準 |
| 資訊完整度 | 4 | 17 條來源覆蓋所有訊號類別；無 NEEDS_CONTEXT |
| 漏失機會 | **2** | **Intake 漏看 2026-04-21 substantive 報告**（降至 2）；Phase-1 詮釋承諾在文件 read 之前完成 |
| Scope drift | 5 | CLEAN — 無增、無減；跳過階段已聲明 |

**修訂後平均：3.3 / 5**（從原 3.5 下調，因新發現的 intake 漏看）。

新增改進建議 R5：**未來 Phase 1 intake 強制完整列出 `deliverables/` 目錄與 read 所有 reports/ 內容**，而非只讀 dated folder 與 worklog。

## 9. 信心與可證偽條件

**Confidence Level:** Medium（從 Medium-High 下調）。方法論基於已發表外部框架（JTBD / ODI / ROSS / COSS / 市場差距分析），17 條來源涵蓋所有訊號類別；但 intake 漏看 2026-04-21 substantive 報告意味本 run 的詮釋採取可能偏離使用者本意。

**Falsification Condition:**
- 若使用者下一輪明確選擇詮釋 A 之外的選項（B/C/D），本 run 的 framing 部分需 reframe 或重做。
- 若下游研究團隊在 W1 結束時回報訊號來源不可達、查詢模板返回 0 結果、或 timebox 不可行 → PASS 判定錯誤，召回交付物修訂。
- 若 30-50 個 Long List 候選經 Triple-Filter 後通過數 < 2 或 > 15 → 閾值需重設。

---

**Reporter:** Planning Director (single-agent fallback mode, role-played all specialist perspectives)
**Pipeline Run:** 2026-04-25-003
**Critical follow-up:** 與使用者澄清詮釋（§6.0）— **這是進入下一階段前的高優先動作**。
**Existing companion artifact:** `deliverables/reports/investigation-requirements-report.md`（2026-04-21 substantive 報告，11 個具體 AI/LLM 候選）— 與本 run 互補，請一併閱讀。
