# Candidate C31 — NPC Middleware (Cross-Engine LLM-Powered NPC Runtime) [WILD CARD]

**Framework variant**: Custom Opportunity-Scan UX sketch — Software middleware with dual persona (developer configuration UX + player emergent UX). Wild-card explicit high-risk framing. Tier 2 depth.

**Confidence Level**: Medium — 開發者 persona 有 LLMUnity 1.5k stars + Convai 2.7k 收藏 + Hugging Face pipeline blog 驗證[HuggingFace AlexDuo LLM-Unity AI Commander, retrieved 2026-04-21](https://huggingface.co/blog/AlexDuo/llm-unity-ai-commander);玩家 persona UX 品質假設(「LLM NPC 比 scripted NPC 顯著有趣」)尚無足夠量化證據。
**Falsification Condition**: 若 Unity 2026 AI beta 或 Epic MetaHuman conversational AI 首發時搭載開箱即用 LLM NPC,第三方中介層必要性消失;或若玩家實測發現 LLM NPC 因延遲/幻覺體驗不如 scripted dialog,採用率腰斬。
**Data Sources**: Inworld pricing page / VentureBeat Inworld $50M / Hugging Face LLM-Unity AI Commander blog / Convai Unity Asset Store / undreamai LLMUnity GitHub / mazdek.ch UE5.5 AI game development / Springer LLM in UE5 for dynamic NPCs / arxiv 2408.09386 Game Dev as Human-LLM Interaction — all retrieved 2026-04-21.

## Primary User Persona (dual)

**Persona 1: "Devon, 31 — Solo Indie Game Dev (Godot-first)"** [PRIMARY]

- **Who**: 3-5 年遊戲開發經驗,用 Godot 4.x 做 RPG/narrative 類型。會 GDScript + Python,可讀 C++ 但不擅長。已用過 LLMUnity 但因只支援 Unity 而放棄。工作室規模 1-3 人。對大廠如 Unity 的 AI 首發持懷疑(擔心 vendor lock-in)。此類開發者痛點有明確文獻描述: "Indie game developers face tension wanting to create NPCs with smart behavior, but the complexity and cost of advanced AI feels out of reach"[mazdek.ch, retrieved 2026-04-21](https://mazdek.ch/en/blog/ai-game-development-unreal-engine-2026)。
- **Current workaround**: (a) LLMUnity(只 Unity 可用)。(b) 直接 Godot → OpenAI API call,自己寫 memory/persona 邏輯 — "454 API test calls costing just $0.58 USD"[HuggingFace AlexDuo, retrieved 2026-04-21]。(c) Inworld 試用但被 enterprise pivot 逼走[eesel Inworld alternatives]。(d) 自寫 prompt template + state machine — 重造輪子。
- **Trigger event**: 做 demo 時需要 NPC 有對話深度引流玩家;看到 ByteDance/Ubisoft 的 LLM NPC demo 想複製;Inworld 收費突然變貴。
- **Success criteria**: `pip install npc-middleware` → 在 Godot/Unity/Unreal 三處都能啟動 NPC 角色 → YAML 宣告 persona + memory + emotion → runtime 能記住上次對話 → 模型可以換(本地 Gemma 3n / 雲端 Claude)不需重寫整合程式 → 延遲 <500ms(玩家可接受)。

**Persona 2: "Jordan, 22 — 玩家"** [SECONDARY — 決定成功存亡]

- **Who**: 每週 10-20 小時玩 Steam indie 遊戲,活躍於 Reddit r/indiegames / Twitter。期待: NPC 能記住我的行動、反應有情緒、不重複相同對白。
- **Current workaround**: 目前接受 scripted 對白(Disco Elysium、Baldur's Gate 3 高品質 scripted 為標竿),但對 LLM NPC demo 好奇。
- **Trigger event**: 某 viral 遊戲 demo 顯示 LLM NPC 記住玩家選擇並在之後提及;YouTube 影片「NPCs in this game feel alive」。
- **Success criteria**: NPC 回應 <1 秒延遲、不重複、記住關鍵劇情選擇、偶爾驚喜(出現前所未有的對白走向)、不「暴走」(不說違反角色設定的話)。

## Core JTBD

**開發者 JTBD(primary)**:
- **Primary job**: 「用最少程式碼讓我的遊戲 NPC 有持續記憶、情感反應、跨引擎可攜,我不想每次換引擎重寫 state machine。」— Functional,情感核心 = **agency over vendor lock-in**。
- **Secondary jobs**: (1) 可換 LLM backend(雲端→本地 Gemma 3n)不改 NPC 邏輯。(2) Persona 可版本控制(Git commit NPC persona 檔案)。(3) 對玩家延遲 <500ms。(4) 本地可 debug(設計期可觀察 NPC 內部狀態)。
- **Competing jobs**: (a) Inworld(enterprise 貴)。(b) Convai(Unity+Unreal 但閉源)。(c) 直接 API 自寫 state(彈性高但維護高)。(d) scripted dialog tree(Disco Elysium path 品質高但擴展性差)。

**玩家 JTBD(secondary)**:
- **Primary job**: 「讓我感覺這個世界的角色是活的、記得我、會對我的選擇有情緒反應。」— Emotional JTBD,但由開發者 UX 決定實現品質。

## UX Differentiation Signals

**開發者 UX「oh this is different」moment**:

1. **YAML/declarative persona 檔案而非 GUI 編輯器**。Convai/Inworld 主力是網頁 GUI 設計角色 — 這對 dev 是 anti-pattern(不可 Git diff、不可程式化生成)。OSS 差異化 = `character.yaml` 可放進 repo,`npc run ./character.yaml` 直接啟動。
2. **Engine-agnostic CLI + thin adapter**。核心 runtime 是 Python/Rust CLI,每個引擎只有輕量 adapter(GDExtension、Unity C# wrapper、Unreal plugin)轉送 I/O。這避免「Unity-only middleware with promised Unreal support」的 Wild Card 主要風險。
3. **Persona DSL with memory slots**。小型 DSL 宣告: `traits:`、`memories:`(timestamped event list)、`emotional_state:`(vector)、`knowledge_scope:`(能討論什麼),清楚與一般 RAG 區分。
4. **Live debug console**。設計期開發者能看 NPC 思考: 最近被喚起的記憶、當前情緒向量、prompt 組合方式。這是 Convai/Inworld 閉源不提供的工具,是**dev 信任的必備**。
5. **一個引擎做到深,其餘淺 adapter**。實際產品策略: **Godot-first + 完整範例遊戲** → Unity/Unreal 只是 "works but barebones" adapter。這比「三個引擎都是半成品」可信。

**玩家 UX 隱性設計要求**:
- **對話流暢度首於聰明度**: 寧可 2 秒延遲下產出 "still thinking..." 過門動作,不要 5 秒卡住。符合 mazdek.ch 報告: "NPCs can conduct context-aware, natural dialogues with long-term memory"[mazdek.ch, 2026-04-21]。
- **記憶要「露出來」**: NPC 偶爾主動提起上次對話(「上次你說你討厭 X」)讓玩家感知記憶存在,而非只存在於後端。
- **失控護欄可見**: 若 NPC 被 prompt injection 攻擊,護欄應優雅斷線("I don't want to talk about that")而非出戲。

**Anti-pattern**:
- Web GUI 設計角色 — Dev 要求程式碼化,不要滑鼠拖放。
- 「一個中介層完美覆蓋 Unity+Unreal+Godot」承諾 — 技術上不可能,必流向 lowest-common-denominator,符合 Phase 2 實作 accessibility 2.5 打分警訊。
- 雲端 only LLM — 有些開發者需本地模型(for 測試/發行不想依賴 API quota)。
- 沒有 debug 工具 — Convai/Inworld 黑箱是閉源 pain point,OSS 應反其道而行。

**End-user AI app native mode (developer facing)**: YAML + CLI + 完整範例遊戲,不是聊天/網頁/GUI。

## 10x Test

**10x PASS for developer persona, 10x UNKNOWN for player persona**

**Developer axis**:
- **vs Convai/Inworld**: Engine-agnostic + OSS + YAML persona 是 3 個同時改善軸,Inworld $300/mo 開發者方案 vs OSS 免費 = **無限 x 成本**。
- **vs 自寫**: 模型切換 + 跨引擎 + 記憶管理 DSL = **10x 工程時間節省**(從數週→數天)。
- **vs LLMUnity**: 跨引擎 + 可版本控制 persona = **10x 使用情境擴展**。

**Player axis**(決定性): **UNKNOWN**
- LLM NPC 是否「真的比 scripted 好」尚無大規模驗證。Disco Elysium / BG3 的 scripted 品質極高,LLM NPC 要贏需要**記憶 + 驚喜 + 可信度**全過關。
- 若玩家普遍回報「NPC 會一直重複」或「幻覺出戲」,player JTBD 失敗,dev JTBD 無意義 — 開發者會停用此技術。

**Switching Cost**:
- 開發者: 低(一次整合即可切換 LLM backend,低 lock-in 是 wedge)。
- Unity 使用者: Unity 2026 AI beta 可能首發 engine-native 解 — 若 Unity 在玩家 persona 實現 10x,中介層將被首方吸收。**Risk 已在 Phase 2 D4 Wild Card framing 明確標示**。

**若 Unity first-party 搶先**: SWITCHING COST RISK 成立 — Unity 官方背書 + 引擎內建 workflow,第三方中介層 10% 改善不足;必須在 Unreal + Godot 雙贏才能生存。

## Inversion Check

此 UX 分析可能錯在三個條件。第一,我假設 dev persona 的 native mode 是 YAML 宣告而非 GUI,但 narrative designer 角色(不一定會 Git)在 indie 工作室也很常見 — 若 narrative designer 而非程式設計師是主要使用者,CLI/YAML-only 可能排除一半目標市場。第二,跨引擎中介層的 promise 在技術上可能不可行(Unity Actor vs Unreal Actor vs Godot Node 是根本不同抽象),即使我們做出抽象 DSL,最終每個引擎的 advanced feature(behavior tree 整合、animation state)會洩漏成 engine-specific config,讓「一次宣告、處處執行」承諾失敗。第三,玩家對 LLM NPC 的容忍度可能遠低於開發者預期 — 延遲、幻覺、無法執行特定任務這三個問題只要一個出現就會被 Steam/Reddit 評論放大,可能讓早期採用此中介層的遊戲評價受挫,進而抑制開發者採用。

## Second-Order Effects

若 JTBD 正確且差異化成立,三個下游效應會發生。第一,**若任一 indie 遊戲搭載此 middleware 在 Steam 爆紅**("the NPCs in this game feel real because [middleware]"),會產生單一 viral 事件帶動數千 GitHub stars + 後續 copycat 遊戲,形成語意型病毒成長 — 這是 dev tool 候選無法達成的 attention 模式,與 Willy 的 cross-domain surprise 動機最強對齊。第二,**persona DSL 若成為業界 de facto** standard(.npc.yaml 檔案),會外溢到遊戲以外領域: VR companion apps、customer service bot personality、虛擬主播個性 scripting — 持久 persona 的設計模式會被廣泛採用,中介層成為跨領域工具。第三,**在玩家層面**,持續記憶 NPC 成為玩家期待基線後,傳統 scripted 遊戲會被體感為「退步」— 類似電影從默片到有聲、手遊從單機到連線 — 這會強迫整個 indie 遊戲類別調整敘事設計,而先驅 middleware 掌握這波過渡的 mindshare。風險對稱面: 若過渡失敗(延遲、幻覺、成本),此 middleware 也會背鍋,成為「LLM NPC 失敗」的符號。
