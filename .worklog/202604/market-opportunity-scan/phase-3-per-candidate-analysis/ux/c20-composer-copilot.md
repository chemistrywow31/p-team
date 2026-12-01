# Candidate C20 — Composer Copilot (DAW-Integrated Agentic Music Assistant)

**Framework variant**: Custom Opportunity-Scan UX sketch — Software plugin, end-user app, creative-professional persona. Tier 2 depth.

**Confidence Level**: Medium — MIDI Agent 有實際付費使用者評論驗證 JTBD 與介面偏好,但 OSS 版本在此領域未經市場驗證,OSS 採用假設有風險。
**Falsification Condition**: 若 Ableton Live 12+ 或 FL Studio 24+ 首發內建 AI copilot 覆蓋此 JTBD,或 MIDI Agent 開源免費 tier 填補 OSS 缺口,整個 UX wedge 失效。
**Data Sources**: MIDI Agent KVR Audio product page / MIDI Agent official user reviews / AudioCipher review of AI MIDI generators / Pitch Innovations top AI DAW tools 2025 / Sonarworks AI voice plugins blog / PointOfAI AI music tools 2026 — all retrieved 2026-04-21.

## Primary User Persona

**Persona: "Alex, 28 — Indie Bedroom Producer / Part-time Sound Designer"**

- **Who**: 用 Ableton Live 或 FL Studio 3-5 年的 semi-pro 音樂人,在 Spotify/Bandcamp 獨立發行 EP,同時接小型 sync licensing。會寫基本 MIDI、懂和聲進行、用過 Scaler/Captain Plugin。對 AI 好奇但排斥「AI 生成整首歌」(抗拒 Suno/Udio 這類黑箱 audio 生成)。MIDI Agent 的用戶群驗證此 persona: "I've already made 3 songs from ideas started with this great AI tool"[MIDI Agent reviews, retrieved 2026-04-21](https://www.midiagent.com/)。
- **Current workaround**: (a) 花錢買 MIDI Agent VST(一次性授權 + 自帶 API key)— 直接在 DAW 裡 prompt ChatGPT/Claude 產 MIDI[MIDI Agent pricing, retrieved 2026-04-21](https://www.midiagent.com/pricing)。(b) 用 Scaler 3 或 Captain Chords 產和聲片段 — 規則式非 LLM。(c) 手動在 piano roll 硬寫,遇到 bridge 過門卡住就停頓幾天 — 2026 報導明確描述: "AI music in 2026 is useful only if treated like a workflow, not a magic button"[PointOfAI, retrieved 2026-04-21](https://pointofai.com/news/ai-music-tools-2026-what-works-hype-alternatives)。
- **Trigger event**: 半成品卡在 bridge 或 outro 不知如何延伸;deadline 逼近要交 demo;或在 TikTok/YouTube 看到「AI 幫我完成 bridge」的 60 秒 demo 想試。
- **Success criteria**: 選中 piano roll 一段 → 按一鍵 → 產出 5 個風格變體 MIDI 片段 → 可拖回 track 繼續編輯。**關鍵**: 輸出一定是**可編輯 MIDI**,不是完成音頻。保留創作主導權。

## Core JTBD

- **Primary job**: 「幫我在我已經寫好的片段上延伸 8-16 小節,而且給我選項,不是幫我決定。」— Functional,情感核心是**維持作者身份**(agency preservation)。Suno/Udio 產完整歌曲違反此 JTBD。
- **Secondary jobs**: (1) 打破 writer's block 時提供靈感(但可丟棄)。(2) 把語言描述("funky 70s 8-bar outro")轉成 MIDI 骨架節省手打時間。(3) 維持對音色/混音/母帶的完全控制(只產 MIDI,不碰 audio)。
- **Competing jobs**: (a) MIDI Agent / Scaler / Captain 商業付費 plugin。(b) DAW 內建樣式庫 + 手動剪貼 groove template。(c) 外部 Suno/Udio 產 demo 再轉 MIDI(粗暴但快速)。(d) 朋友合作或寫作搭檔提供想法。

## UX Differentiation Signals

**「oh this is different」moment**:

1. **Selection-region driven,不是 chat driven**。使用者在 piano roll 選一段 → 按一個按鈕 → 右側 panel 跳 5 個變體 MIDI clip,不是打字描述。輸入是**位置 + 上下文 + 風格標籤**,LLM prompt 是自動組合的。這是 creator tool 的 native 模式,不是 chat UI。
2. **Audio-stem conditioning** — 不僅讀 MIDI context,還能讀選中區域的 audio stems(bass/drums track)推導 groove/swing/rhythm。這是 MIDI Agent 未做到的、OSS 版本可以差異化的技術槓桿。
3. **Multi-variant always,不是 single best**。永遠產 5 個變體讓使用者挑,而非「最好那一個」— 符合 creator 需要**選擇權**的 JTBD。
4. **Style token UI(不是 prompt text box)**。使用者拖放 style token("Aphex Twin-ish"/"Steve Reich minimalism"/"80s yacht rock")到選擇區,token 可拼接與權重調整。這比 prompt text 更符合 DAW 模態介面慣例。
5. **Agentic multi-step**: MIDI Agent 是一次 prompt → 一次 output;OSS 差異化 = agentic("產 variant → 自我評估和聲衝突 → 修正"),但完全可見於 UI 讓使用者追蹤。

**Anti-pattern**:
- 「Chat panel 塞進 DAW」— ChatGPT-style 文字框加 piano roll 是最常見但最錯的設計。破壞 DAW 工作流,要求使用者在 verbal 與 visual 模式間切換。
- 直接產音頻(audio)而非 MIDI — 剝奪使用者控制權,違反 agency preservation 核心 JTBD。
- 訂閱 only 無 BYOK — MIDI Agent 已設下業界預期 BYOK 必選[MIDI Agent pricing]。
- 跨 DAW 不一致 — VST3/AU/AAX 介面要相同,否則在 Logic/Ableton 之間移動損失肌肉記憶。

**End-user AI app native mode**: native mode = **選擇區驅動的生成 + MIDI-only 輸出 + token-based style input + 多變體並列**。絕對不是 chat。

## 10x Test

**10x FAIL → 僅 2-3x**

- **vs MIDI Agent**: MIDI Agent 已涵蓋 10 個 DAW、BYOK、正面評價("incredibly user-friendly","customer service 20+ years best")。OSS 版本在 UX 上不易 10x,最多 2-3x(免費 + 開源 + 客製化權)。
- **vs Scaler 3 / Captain Chords**: 規則式產品輸出確定可預測;LLM 多變性 = "sometimes 10x sometimes 0.5x"(不穩定性扣分)。
- **vs Suno/Udio**: 不同 JTBD,不可直接比較,但 agency preservation 是優勢而非劣勢。

**Switching Cost**: **SWITCHING COST RISK flagged explicitly**。

MIDI Agent 一次性授權價格低,已付費使用者無動機切換到 OSS 版本除非: (a) OSS 有 audio-stem conditioning 這類 MIDI Agent 不做的技術功能; (b) OSS 可訓練私人風格 fine-tune(隱私優勢); (c) 某個大 DAW 廠商背書。若僅重做 MIDI Agent 功能,**10% 改善不足以翻動慣性**。

**若要 10x 成立,差異化必須是**: agentic multi-step 推理 + audio-stem conditioning + style token UI 三者同時,而非選一。這對 OSS 團隊是高工程門檻,Phase 2 打分 Implementation Accessibility 2.5 的原因。

## Inversion Check

此 UX 分析可能錯在三個條件。第一,MIDI Agent 目前已覆蓋 10 個 DAW 且用戶評論極正面,我假設的 UX 差異點(audio-stem conditioning、style token UI)可能被 MIDI Agent 在 2026-H2 版本搶先實作,OSS 版本的 wedge 消失。第二,indie musician 對 OSS 接受度遠低於 dev,音樂產業是 polish-driven、relationship-driven 市場(透過 Instagram/TikTok demo 發現工具,非 GitHub stars)— OSS 版本的發現成本可能高到無法達到關鍵用戶量。第三,agentic multi-step 可能是**偽需求**,大部分 producer 要的是「一次 prompt → 5 個變體」的快速結果,不需要觀察 agent 的中間推理過程;若如此,整個 agentic UI 會過度工程化、反而拖慢工作流。

## Second-Order Effects

若 JTBD 正確且差異化成立,三個下游效應。第一,OSS 版本若成為音樂 AI 社群的「可 fork」reference 架構,會催生一批 domain-specific fork(Hip-hop Copilot、Film Score Copilot、Chiptune Copilot)— 這種 long-tail fragmentation 有利於 OSS 品牌但不利於單一維護者收斂方向。第二,style token UI 若成功,會影響音樂教育領域(教學 plugin、Ableton Learning Music)與 sync licensing 工具(快速產符合 brief 的變體),擴大 JTBD 邊界。第三,若 Ableton/FL Studio 觀察到 OSS 採用率,可能以收購或 partnership 方式將此 OSS 納入首發功能 — 對創作者是正面(更低採用門檻),對 OSS 獨立性是風險(若變成廠商官方,失去 OSS 中立定位)。Willy 的 attention 動機在 TikTok demo 面向仍完整實現(「Claude finished my bridge in 5 styles」60 秒影片)。
