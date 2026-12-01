# Candidate C19 — Archivist (Historical Handwriting & Archive Transcription Suite)

**Framework variant**: Custom Opportunity-Scan UX sketch — Software/Service hybrid, end-user app, non-developer persona. Tier 2 depth.

**Confidence Level**: Medium — 多份獨立文獻交叉佐證使用者痛點(Transkribus 學習曲線、Gemini 3 免費教學普及、NGS 官方指南、Family Tree Magazine 2026 指南),但缺乏量化的真實產品轉換率。
**Falsification Condition**: 若 Transkribus Lite + Gemini 3 直接整合進 FamilySearch 或 Ancestry 消費者介面讓使用者完全不需要第三方 app,UX wedge 就消失。
**Data Sources**: National Genealogical Society tutorial / American Archivist Reviews Transkribus Lite / ancestorsandai podcast Gemini 3 episode / Transkribus Help Center learning-curve page / Family Tree Magazine translation tools guide / Incarn.co AI genealogy tools 2026 — all retrieved 2026-04-21. URLs in references.md.

## Primary User Persona

**Persona: "Margaret, 62 — Church Archive Volunteer / Amateur Genealogist"**

- **Who**: 退休教師或圖書館員,志願協助地方教會/家族史學會數位化 18-19 世紀教區登記簿、日記、信件。科技熟悉度:會用 Word、Facebook、基本雲端硬碟,但不用命令列、不寫 Python。領域專業度高(能辨識 Kurrent、古英語拼寫、拉丁文縮寫)但對 ML 術語零容忍。Transkribus 使用者評論直接描述此體驗:"many strange-looking buttons and functions users have probably never used before", 工具被歸類為 "academic software not addressed to the average user"[American Archivist Reviews Transkribus Lite, retrieved 2026-04-21](https://reviews.americanarchivist.org/2023/09/01/transkribus-lite/)。
- **Current workaround**: Transkribus Lite 單頁上傳 → 雲端處理 → 下載 → Word 手動校正。近期開始把難字拍照丟 ChatGPT/Gemini,但 ChatGPT 在人名日期上「fabricating key genealogical details」是家譜社群反覆抱怨[Family Tree Magazine, retrieved 2026-04-21](https://familytreemagazine.com/resources/genealogy-translation-tools/)。
- **Trigger event**: 收到一箱 200+ 頁教區檔案或家族信件,交期是季刊截稿或家族聚會。或 Gemini 3 達 1.67% CER 媒體報導後突然意識 AI 可用[ancestorsandai Ep. 20, retrieved 2026-04-21](https://ancestorsandai.buzzsprout.com/2525649/episodes/18422484-ai-for-genealogy-how-to-transcribe-handwritten-genealogy-documents-with-free-ai-gemini-3-tutorial)。
- **Success criteria**: 一整箱掃描檔丟進去 → 隔天有 Word/PDF 可讀草稿 → 每個不確定字清楚標記(不是偷偷猜)→ 人名地名可連 FamilySearch 比對 → 不需學 Python/不需問 IT。

## Core JTBD

- **Primary job**: 「把一疊難讀的手寫歷史文件,變成可搜尋/可引用/可傳給後代的數位文字檔,而且我要相信它沒有在關鍵名字上瞎猜。」— Functional 層面,但情感核心是**信任 > 速度**。
- **Secondary jobs**: (1) 保留對不確定處的最終決定權,能標注「AI 猜的是 X,我尚未確認」。(2) 把轉錄轉為家族/教會社群可共享資產(FromThePage、WikiTree 格式匯出)。(3) 離線/本地處理敏感家族信件(情書、遺囑)。
- **Competing jobs**: (a) Transkribus Lite 手動校正(小時級工時)。(b) ChatGPT/Gemini 複製貼上單頁(對話級但幻覺高)。(c) 手寫謄寫進 Word(小時/頁,最高信任)。(d) Facebook 家譜社群眾包(請陌生人辨識)。

## UX Differentiation Signals

**「oh this is different」moment**:

1. **批次 drag-and-drop 資料夾 ≫ 單頁上傳對話**。使用者手上一箱 200 頁,不是一句 prompt。native 模式 = 拖資料夾 + 進度條,不是 ChatGPT 式聊天。
2. **Confidence Heatmap 覆蓋原稿**。每字色標(綠=高信心/黃=猜測/紅=無法辨識),滑鼠移上去看 top-3 候選字 + 模型自述選字理由 — 直接回應 #1 痛點「ChatGPT 在人名日期上亂猜」。
3. **原稿/轉錄雙欄並列,像 Bible 註釋軟體而非 IDE**。使用者心智模型是「一欄原文 + 一欄校注」閱讀模式。
4. **人名/地名/日期自動本地比對 FamilySearch/GeoNames**,但顯示為「右鍵→查詢」而非自動填入 — 保留專業判斷。
5. **Export 支援 Word/PDF/TEI XML/FromThePage**,不是「複製到剪貼簿」。

**Anti-pattern**:
- 「Chat with your archive」對話式介面 — 這群使用者不用「請幫我轉錄第三頁」這種話。Chat UI 在此為偽善。
- 需要 API key/Python/Docker — Transcription Pearl 正因 CLI-only 無法觸及此人群[National Genealogical Society guide, retrieved 2026-04-21](https://www.ngsgenealogy.org/gentechtoolbox/transcribing-handwritten-documents-with-ai/)。
- 雲端 only — 違反隱私 JTBD。
- 把模型輸出當最終答案 — 違反「信任 > 速度」。

**End-user AI app native mode**: 這是典型「batch-over-chat」案例。native UI = 桌面 app + 拖曳資料夾 + 進度列 + 雙欄可校對編輯器。

## 10x Test

**10x PASS (conditional — 仰賴正確定位)**

- **Accuracy axis vs Transkribus**: LLM HTR 5.7-7% CER(14-32% 改善)= 1.3-1.5x,**不是 10x**。Gemini 3 達 1.67% CER[ancestorsandai Ep 20]。
- **Workflow axis**: 批次資料夾處理 vs 逐頁上傳+下載校正,200 頁工作量從 8-20 小時→1-2 小時校對 = **10x 時間改善**。
- **Trust axis vs ChatGPT 拍照直轉**: Confidence heatmap + 候選字顯示 vs ChatGPT 無警示幻覺 = 對家譜研究而言**無限 x**(ChatGPT 輸出不可用於家譜認證)[Family Tree Magazine]。

**綜合**: workflow + trust 兩軸 10x,單軸辨識率僅 2x。關鍵是**不要把產品定位成「更準的 HTR」,而是「值得信任的批次 archive 工作流」**。若定位錯誤 → **SWITCHING COST RISK**: Transkribus 10 年 ground-truth + 機構關係,2x accuracy 不足以翻動慣性。

## Inversion Check

此分析可能錯在三個條件。第一,Gemini 3 Pro 免費方案若直接整合到 FamilySearch 或 Ancestry 消費者介面,讓使用者在熟悉環境完成轉錄,第三方桌面 app 必要性大降 — batch-over-chat wedge 被平台吞掉。第二,我假設 Margaret persona 是主要使用者,但實際機構市場(archives/universities)採購者是 IT 部門,偏好雲端 SaaS 而非桌面 app — 若 B2B 才是付費族群,desktop UX 可能錯戰場。第三,Confidence heatmap 這類「誠實但複雜」UI 可能被 62 歲使用者體驗為資訊過載,反不如 Transkribus binary 介面 — 複雜度閾值可能嚇跑使用者而非賦能。

## Second-Order Effects

若 JTBD 與 persona 正確,三個下游效應會發生。第一,**批次處理 + 信心標記** 成為 archive app UI 慣例後,Transkribus 被迫改版,但 10 年累積的機構訓練資料無法遷移到「單次批次 + LLM prompting」架構 — 創造新世代 UI 慣例使新進者繞過 Transkribus 資料護城河。第二,家族檔案數位化從「機構專案」下沉到「個人週末專案」,使家族社群(Reddit r/Genealogy、YouTube 家譜頻道)成為行銷通路 — UX 策略觸發社群內容型推廣,與 Willy 的 attention motivation 對齊。第三,若 desktop app 先奠定信任,後續可橫向擴展到家族照片修復、手寫食譜轉錄、古地圖註釋 — 同一 persona 把此 app 當成「家族歷史工具箱」單一入口,形成類 Evernote 的個人知識管理 lock-in。
