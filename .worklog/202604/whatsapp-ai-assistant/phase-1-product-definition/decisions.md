# Decisions — Phase 1: Product Definition

## Decision 1: DVF 評估結果 — Feasibility 維度標記為 1/5（早期 Kill Signal）

**決定**: 將 Feasibility 評分為 1/5，向 Planning Director 發出早期終止訊號（early kill signal）。

**理由**: WhatsApp Business API 條款自 2026/1/15 起明確禁止通用型 AI 助手作為主要功能。本產品概念（對話陪伴、通用問答、行程管理、一般性協助）完全落入禁止範圍。OpenAI、Perplexity 等已因此政策被迫退出 WhatsApp。

**證據鏈**: [REF-04] → Finding 1 → 產品核心功能與平台禁令直接衝突

**替代方案考慮**:
- 替代方案 A：等待 EU 反壟斷調查結果 → 拒絕。時間線不確定（12-24 個月），僅適用歐盟區域，美國市場不受直接影響。[Finding 2]
- 替代方案 B：將產品重新定位為「結構化用途」（如行程管理工具）以符合政策 → 需大幅削減核心功能。「對話陪伴」和「通用問答」必須移除，產品將失去最初的差異化定位。[Finding 1]
- 替代方案 C：轉向其他通訊平台（Telegram、SMS、RCS）→ 可行但需完全重新定義通路策略。美國 Telegram 用戶基數更小。SMS/RCS 缺乏富媒體互動能力。

**下游影響**: 此決定影響整個產品概念的存活性。建議 Planning Director 在中間閘門（intermediate gate）評估 KILL 或 RECYCLE 決定。

---

## Decision 2: 產品定義文件仍完整產出，但標記為「條件性分析」

**決定**: 完成完整的 Product Definition Document，但在文件頂部標記此分析為「條件性」—— 即假設平台政策障礙已被解決的情況下，產品概念的策略分析。

**理由**: 
1. Planning Director 需要完整分析才能做出 informed gate decision
2. 產品概念本身（低門檻 AI 助手透過通訊平台分發）有策略價值，即使 WhatsApp 不可行，概念可能轉向其他平台
3. 完整分析可作為 RECYCLE 決定的基礎

**證據鏈**: Context Management Rule → Agent 返回結構化摘要 + 完整分析於 worklog

---

## Decision 3: 10x Test 結論 — 標記 SWITCHING COST RISK

**決定**: 本產品相對現有替代方案僅提供約 10% 改善（「不需安裝 App」），不構成 10x 優勢。標記 SWITCHING COST RISK。

**理由**:
- ChatGPT、Claude、Gemini 均提供免費層級，功能遠超純文字對話（語音、圖片、檔案、程式碼、搜尋）
- Meta AI 已內建於 WhatsApp，免費提供問答、摘要、寫作協助等功能，直接覆蓋本產品大部分計畫功能
- 「不需安裝 App」的便利性優勢被 Apple Intelligence 系統整合、ChatGPT 電話存取、Meta AI 內建等趨勢持續侵蝕
- 60% 美國成人已在使用 AI，顯示 App 安裝不是 AI 採用的主要障礙

**證據鏈**: [REF-09], [REF-10], [REF-17] → Finding 5, Finding 7 → 邊際改善不足以克服切換成本

**替代方案考慮**:
- 若產品能在某個「niche（利基市場）」提供 10x 體驗（例如：特定語言社群的 AI 翻譯助手、特定行業的垂直知識服務），則結論需修改。目前的「大眾市場通用助手」定位無法達到 10x。

---

## Decision 4: 法規複雜度標記為 HIGH

**決定**: 法規複雜度 = HIGH

**理由**:
1. 平台政策法規風險：WhatsApp Business API 條款直接禁止本產品核心功能
2. 資料隱私：AI 對話涉及用戶個人資訊，受 CCPA（加州）及州級隱私法規管轄
3. EU 反壟斷動態：跨國法規環境高度不確定
4. WhatsApp 端對端加密與 AI 資料處理的合規張力

**證據鏈**: [REF-04], [REF-07], [REF-08] → Finding 1, Finding 2

---

## Decision 5: 建議 Planning Director 發出 RECYCLE 或 KILL 決定

**決定**: 建議 Planning Director 在中間閘門選擇以下之一：
- **KILL**: 若團隊不願改變通路策略（必須是 WhatsApp）
- **RECYCLE**: 若團隊願意回到產品概念階段，重新評估通路（Telegram、SMS/RCS、LINE、自有 App + messaging-first UX）或重新定位為 WhatsApp 允許的結構化用途產品

**理由**: Feasibility 1/5 分已觸發 Stage Gate Discipline 規則中的 kill/hold 門檻（加權分數低於 2.5/5）。繼續推進至財務分析和營運規劃階段將浪費資源。

**證據鏈**: Finding 1 + Decision 1 → Stage Gate Discipline Rule
