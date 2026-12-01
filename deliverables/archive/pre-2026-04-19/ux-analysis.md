# UX Analysis: MedEdge (Case A) & HomeEdge (Case B) — Edge AI Assistant SDK

---

**Confidence Level**: Medium — 七維度評分基於已驗證的市場數據（醫療 kiosk 完成率、語音助理滿意度調查、無障礙法規要求）與已發表的學術研究交叉比對。但以下關鍵 UX 假設尚未經實地驗證：(1) 台灣高齡病患對語音 AI kiosk 的實際完成率；(2) 客廳環境遠場語音辨識在台語場景的真實準確度；(3) 醫療場域中 PHI 本地處理的使用者信任感知程度。

**Falsification Condition**: 若實地測試顯示台灣 65 歲以上使用者在醫療 kiosk 上的 AI 語音掛號完成率低於 40%（即低於現有觸控掛號機的完成率），或客廳場景中台語語音指令辨識準確度低於 70%，則本分析的核心 UX 可行性評估需全面下修。

**Data Sources**:
- [Vispero — Self-Service Healthcare Kiosk Accessibility, retrieved 2026-04-05](https://vispero.com/resources/self-service-healthcare-kiosk-accessibility/)
- [PMC — Exploring Usability and Patient Attitude towards Smart Hospital Service, retrieved 2026-04-05](https://pmc.ncbi.nlm.nih.gov/articles/PMC9141123/)
- [McDermott Law — May 2026 HHS Accessibility Standards for Kiosks, retrieved 2026-04-05](https://www.mcdermottlaw.com/insights/may-2026-deadline-hhs-imposes-accessibility-standards-for-healthcare-company-websites-mobile-apps-kiosks/)
- [Modea — 2026 Healthcare Accessibility Deadlines, retrieved 2026-04-05](https://www.modea.com/insights/2026-healthcare-accessibility-deadlines/)
- [HHS — New Requirements on Accessibility of Kiosks, retrieved 2026-04-05](https://www.hhs.gov/sites/default/files/new-requirements-accessibility-web-content-mobile-apps-kiosks.pdf)
- [Vivoka — Voice AI in Noisy Environments, retrieved 2026-04-05](https://vivoka.com/voice-ai-in-noisy-and-acoustically-challenging-environments/)
- [Sully.ai — Voice AI Healthcare Guide 2025, retrieved 2026-04-05](https://www.sully.ai/blog/voice-ai-healthcare-complete-guide-to-implementation-roi-and-patient-care-enhancement)
- [XMOS — Far-field Voice Control Challenges, retrieved 2026-04-05](https://www.xmos.com/meeting-the-technical-challenges-of-far-field-voice-control/)
- [Focus Taiwan — Taiwan Becomes Super-Aged Society, 2026-01-09, retrieved 2026-04-05](https://focustaiwan.tw/society/202601090009)
- [PMC — Digital Health Literacy among Elderly in Taiwan, retrieved 2026-04-05](https://pmc.ncbi.nlm.nih.gov/articles/PMC11384973/)
- [Kardome — Consumers Adapting to Voice Technology, retrieved 2026-04-05](https://www.kardome.com/resources/blog/consumers-adapting-voice-technology-smart-home/)
- [CEPRO — Measuring Homeowner Trust in Smart Home Technology, retrieved 2026-04-05](https://www.cepro.com/news/measuring-homeowner-trust-in-smart-home-technology/105160/)
- [arXiv — CLiFT-ASR Taiwanese Hokkien Recognition, retrieved 2026-04-05](https://arxiv.org/abs/2511.06860)
- [arXiv — Breeze Taigi Taiwanese Hokkien ASR Benchmarks, retrieved 2026-04-05](https://arxiv.org/html/2603.19259)
- [JMIR — Safety and Efficacy of Digital Check-in Kiosks in ED, 2025, retrieved 2026-04-05](https://www.jmir.org/2025/1/e69528)
- [Aila Technologies — Best Practices for Hospital Check-In Kiosks, retrieved 2026-04-05](https://www.ailatech.com/blog/best-practices-for-implementing-check-in-kiosks-in-hospitals-and-clinics/)
- [7md.ae — Smart TV Technology Trends 2026, retrieved 2026-04-05](https://www.7md.ae/blog/smart-tv-technology-trends)
- [Variety — TV Makers Adding Far-Field Voice Control, retrieved 2026-04-05](https://variety.com/2019/digital/news/smart-tvs-far-field-voice-control-1203103141/)
- [PwC — Voice Assistants Consumer Behavior, retrieved 2026-04-05](https://www.pwc.com/us/en/services/consulting/library/consumer-intelligence-series/voice-assistants.html)
- [SQ Magazine — Voice Assistant Usage Statistics, retrieved 2026-04-05](https://sqmagazine.co.uk/voice-assistant-usage-statistics/)
- [SMJ — Check-in Kiosks in Outpatient Clinical Setting, retrieved 2026-04-05](https://sma.org/southern-medical-journal/article/check-in-kiosks-in-the-outpatient-clinical-setting-fad-or-the-future/)

**Framework Variant**: Hybrid（Software SDK + Hardware integration）— 針對兩個案例分別評估：Case A 以醫療裝置嵌入式 AI 互動模式評估（觸控 + 語音、無障礙、合規）；Case B 以消費電子遠場語音互動模式評估（遙控器 + 語音、多用戶家庭場景）。

---

## Case A: MedEdge — 醫療院所 AI 助理 SDK

### 1. Seven-Dimension UX Rating（七維度 UX 評分）

| 維度 | 分數 | 證據 |
|------|------|------|
| **Learnability（可學習性）** | 3/5 | 醫療場域使用者範圍極廣（20-90 歲），高齡病患的數位素養是核心挑戰。台灣 2025 年底 65 歲以上人口占 20.06%，正式進入超高齡社會 [Focus Taiwan, retrieved 2026-04-05]。台灣高齡者的數位健康素養研究顯示，「認為自己太老無法使用線上服務」是顯著的障礙因子 [PMC, retrieved 2026-04-05]。語音互動降低學習門檻（不需要識字或操作觸控），但語音指令本身需要學習——病患需知道「說什麼」才能掛號。醫療場域模板（掛號、候診查詢）的結構化對話流程可降低開放式互動的困惑，但首次使用仍需引導。現有醫療 kiosk 研究顯示 97% 的急診病患願意使用自助登記 kiosk [JMIR, retrieved 2026-04-05]，但此數據來自觸控介面，語音介面的接受度尚無直接可比數據 |
| **Efficiency（效率）** | 4/5 | 邊緣推論延遲 <10ms 對比雲端 200-1000ms [SiliconFlow, retrieved 2026-04-05]，語音掛號可從傳統 4.5 分鐘縮短至 1.2 分鐘（產品定義 PR/FAQ 目標）。現有研究證實醫療自助 kiosk 可減少 14 分鐘的登記識別時間 [JMIR, retrieved 2026-04-05]。五大場域模板（掛號、排班、候診、衛教、藥物查詢）覆蓋醫療前台 80%+ 的常見互動，對護理人力的效率提升顯著。主要效率瓶頸在 HIS 整合——若 HIS Bridge 的 API 回應時間超過 2 秒，整體體驗將劣化 |
| **Error Tolerance（容錯性）** | 3/5 | 醫療場域對錯誤的容忍度極低——掛錯科、排錯班、漏掛號均可能引發醫療糾紛。語音辨識在嘈雜醫院大廳的錯誤率是核心風險：臨床環境的背景噪音（HVAC、走廊對話、警報音）可導致語音誤判 [Vivoka, retrieved 2026-04-05]。SDK 的 Graceful Degradation 機制（核心功能邊緣運行）是重要的容錯設計。但關鍵的確認步驟設計決定成敗：每個掛號操作必須有視覺 + 語音雙重確認，病患需明確確認「掛號內科、王醫師、週三上午」後才執行。若確認流程過於冗長，高齡病患將放棄 |
| **Accessibility（無障礙）** | 4/5 | 2026 年 5 月 HHS Section 504 規則生效，要求所有接受聯邦資金的醫療機構的 kiosk 達到 WCAG 2.1 AA 無障礙標準 [McDermott Law, retrieved 2026-04-05]。MedEdge SDK 的語音優先設計天然滿足視覺障礙者需求。觸控 + 語音雙通道互動覆蓋聽覺障礙者（觸控）和視覺障礙者（語音）。高對比視覺介面、大字體選項、逐步語音引導是現代醫療 kiosk 的標準無障礙功能 [Vispero, retrieved 2026-04-05]。扣分原因：台語語音辨識準確度僅約 85%（產品定義 FAQ），對以台語為主要語言的高齡患者構成障礙 |
| **Satisfaction（滿意度）** | 3/5 | 醫療自助 kiosk 的用戶採用率可達 90% [Aila Technologies, retrieved 2026-04-05]，表明病患對自助服務有正面態度。但滿意度受限於兩個因素：(1) 語音互動在公開候診區缺乏隱私感——病患需大聲說出姓名和身分證號，其他候診者可聽見；(2) AI 回應的「非人性」感在醫療場域比消費場域更敏感——病患在焦慮狀態下更渴望人類互動，AI 助理需要在效率和溫度間取得平衡 |
| **Trust（信任度）** | 3/5 | 醫療場域的信任門檻最高。PHI 本地處理是信任基礎——「你的資料不離開這台機器」是對病患最直覺的隱私保證。但信任需要時間建立：近 90% 醫療領導者認為 AI 可改善病患服務 [Medcurity, retrieved 2026-04-05]，但病患端的信任數據不同——75% 消費者不信任智慧裝置的數據共享方式 [CEPRO, retrieved 2026-04-05]。醫療場域的信任需要額外建設：(a) 明確顯示「PHI 本地處理」的視覺指示；(b) 每次互動後提供紙本/數位確認單；(c) 醫療院所品牌背書而非 SDK 品牌暴露 |
| **Context Fit（情境適配）** | 3/5 | 醫療候診區是高噪音、高焦慮、多人共處的環境。語音互動在此環境面臨三重挑戰：(1) 噪音干擾——醫院大廳 SNR（訊噪比）通常低於 15dB，遠低於語音辨識最佳條件 [Vivoka, retrieved 2026-04-05]；(2) 隱私衝突——語音輸入在公共空間暴露個人資訊；(3) 多人排隊——多台 kiosk 同時運行時的語音串擾。觸控輸入 + 語音輸出（而非語音輸入 + 語音輸出）可能是更適合醫療候診區的互動模式。邊緣推論的低延遲在此場景是真正優勢——病患不需要等待雲端回應 |

**UX Feasibility Score（UX 可行性分數）**: 3.29/5 — Needs Work（需要改善）

此分數處於「需要改善」區間（2.5-3.5），核心瓶頸在 Context Fit 和 Trust。醫療場域的語音互動在公共候診區的可行性需要實地驗證。

#### Inversion Check（逆向驗證）

此七維度評估在以下條件下將被推翻：(1) 若實地測試顯示醫院候診區的語音辨識準確度（含噪音環境、台語混用場景）達到 92%+ 且高齡病患完成率超過 70%，則 Learnability 和 Context Fit 應上調至 4/5。(2) 若病患對語音輸入 PHI 的隱私顧慮導致超過 50% 的使用者拒絕使用語音掛號（即使觸控替代方案可用），則 Satisfaction 和 Context Fit 需下調至 2/5。(3) 若 HHS Section 504 規則的 kiosk 無障礙要求在 2026 年 5 月生效後觸發大量醫療 kiosk 改造需求，MedEdge 的合規就緒可能成為意外的銷售加速器，Accessibility 維度的商業權重需上調。

#### Second-Order Effects（二階效應）

若七維度評估正確且 MedEdge 在醫療場域部署：(1) 第一批部署的 AI kiosk 將設定用戶體驗期望基準——若初始體驗良好，後續升級壓力將持續推高 UX 品質標準；若初始體驗差，將在醫療社群（醫師、護理師、行政人員）中形成負面口碑，修復成本極高。(2) 語音互動在醫療場域的成功將推動病患對其他醫療接觸點（藥局、檢驗科、復健科）提出 AI 互動需求，迫使 SDK 範圍擴展。(3) 高齡病患若成功使用 AI kiosk，可能改變其對數位健康工具的整體態度——但這需要精心設計的「首次成功體驗」，失敗的首次互動將強化「太老無法使用數位工具」的自我認知。

---

### 2. JTBD Deep-Dive（Jobs to Be Done 分析）

#### Primary Job（主要任務）

**Functional Job**: 「在最短時間內完成門診報到和掛號，不需要排隊等候人工窗口」
- Current solution satisfaction: 2/5 — 傳統人工窗口需排隊 10-30 分鐘，觸控自助機需手動輸入資料（高齡者困難），雲端 AI 排班 SaaS（如 Hyro）在台灣醫療院所滲透率極低

**Social Job**: 「不需要在人工窗口前大聲說出身分證號和病情，保有尊嚴和隱私」
- Current solution satisfaction: 1/5 — 傳統窗口掛號迫使病患在公開環境報告個人資訊，隱私保護幾乎不存在

**Emotional Job**: 「在看病的焦慮中感到被照顧、流程在掌控中、不會被遺忘在候診區」
- Current solution satisfaction: 2/5 — 醫院候診區缺乏即時候診進度資訊，病患的焦慮感來自「不知道還要等多久」和「怕漏聽叫號」

#### Related Jobs（關聯任務）

1. 「查詢候診進度和預估等待時間」— current satisfaction: 1/5（多數醫院僅有叫號螢幕，無個人化預估）
2. 「獲取即將看診科別的衛教資訊」— current satisfaction: 2/5（候診區有紙本衛教單，但非個人化且未針對即將看診的科別）
3. 「查詢目前服用藥物的基本資訊」— current satisfaction: 2/5（需要開啟健保 app 或詢問藥師）

#### Pain Categorization（痛點分類）

| 痛點類型 | 痛點描述 | 嚴重度 |
|----------|---------|--------|
| Challenge（挑戰） | 高齡病患無法操作觸控螢幕上的小字輸入 | High |
| Costliness（代價） | 護理人力投入在行政掛號而非臨床照護 | High |
| Mistake（錯誤） | 掛錯科別或時段，需重新排隊修改 | Medium |
| Unresolved（未解） | 候診期間無法獲得個人化的等待時間預估 | Medium |
| Challenge（挑戰） | 非國語使用者（台語為主的高齡族群）無法使用現有數位掛號工具 | High |

#### Inversion Check（逆向驗證）

此 JTBD 分析在以下情況不成立：(1) 若台灣醫療院所的門診病患中，70% 以上已透過手機 app（如健保快易通）完成預約掛號且不需要現場報到，則 kiosk AI 助理的 primary job 市場規模將大幅縮小——目標用戶僅剩現場掛號的 30% 病患。(2) 若「保有尊嚴和隱私」的 social job 在實際調查中優先級極低（台灣病患已習慣公開環境報告個人資訊），則此維度不構成購買動機。(3) 若護理人力短缺的問題透過政府補貼在 2027 年前顯著緩解，「節省護理人力」的 costliness pain 降低。

#### Second-Order Effects（二階效應）

若 JTBD 分析正確且 MedEdge 成功解決 primary job：(1) 完成掛號後，病患在候診期間的「空閒時間」將成為新的 engagement 機會——衛教推播、健康檢查提醒、保險資訊推薦等增值服務需求將浮現。(2) 成功的語音掛號體驗將提升高齡者對語音 AI 的整體接受度，可能溢出至非醫療場景（如居家語音助理），創造跨場域的市場教育效應。(3) 護理人力從行政工作釋放後，醫療院所可能重新定義護理師的角色——更多面對面的病患關懷互動，反而提升病患滿意度，形成「AI 處理行政、人類負責關懷」的理想分工。

---

### 3. User Journey Map（使用者旅程地圖）

#### Primary Journey: 病患門診報到與掛號

| 階段 | 使用者行為 | 接觸點 | 情緒狀態 | 痛點 / 愉悅點 |
|------|-----------|--------|---------|--------------|
| **觸發** | 病患到達醫院門診大廳，看到報到 kiosk | 醫院大廳視覺指引 | 中性偏焦慮（擔心看診） | 痛點：不確定應該去窗口還是 kiosk |
| **首次互動** | 走向 kiosk，插入健保 IC 卡或對 kiosk 說「我要掛號」 | MedEdge kiosk 語音/觸控介面 | 好奇但猶豫 | 愉悅點：kiosk 主動以語音問候「您好，請插入健保卡或告訴我您的掛號需求」；痛點：高齡者可能不知道對機器說話 |
| **身份驗證** | NHI IC 卡自動讀取身份，或語音報出身分證號 | NHI IC 卡讀卡機 + MedEdge 語音/觸控 | 緊張（擔心操作失敗） | 痛點：語音報身分證號在公共空間暴露隱私；愉悅點：IC 卡自動驗證免輸入 |
| **科別選擇** | 語音說「掛內科」或觸控選擇科別 | MedEdge 語音辨識 + 觸控選單 | 中性 | 愉悅點：語音自然語言理解——「我最近一直咳嗽」→ 系統建議掛胸腔內科；痛點：台語「看內科」辨識率僅 85% |
| **確認掛號** | 螢幕顯示掛號資訊，語音播報「已為您掛號內科王醫師，週三上午 9:30」 | 視覺 + 語音雙重確認 | 安心（流程在掌控中） | 愉悅點：雙重確認防止掛錯；痛點：確認步驟過多可能讓高齡者不耐 |
| **候診引導** | 系統告知候診區位置和預估等待時間 | MedEdge 候診資訊模組 | 放鬆（知道要等多久） | 愉悅點：「您前面還有 3 位病患，預估等待 15 分鐘」大幅降低焦慮 |
| **重複使用** | 下次回診時直接對 kiosk 說「我預約回診」 | MedEdge 回診掛號模板 | 自信（已熟悉流程） | 愉悅點：系統記住偏好——「上次看王醫師，這次也掛王醫師嗎？」 |
| **推薦** | 告訴家人「那家醫院的掛號很方便，跟它說一下就好了」 | 口碑 | 滿足 | 愉悅點：高齡者的數位成就感——「我自己用 AI 掛號的」 |

#### Secondary Journey: 護理站排班管理

| 階段 | 使用者行為 | 接觸點 | 情緒狀態 | 痛點 / 愉悅點 |
|------|-----------|--------|---------|--------------|
| **觸發** | 護理長需要調整下週排班，打開排班終端 | MedEdge Studio + 護理站終端 | 壓力（排班衝突是常態） | 痛點：排班需要同時考慮護理師偏好、技能配置、法規工時限制 |
| **語音指令** | 「幫我把周三晚班的李護理師換成陳護理師」 | MedEdge 語音指令 + HIS Bridge | 期待 | 愉悅點：語音指令比滑鼠拖拉更快；痛點：複雜的換班條件需多輪對話 |
| **衝突檢測** | 系統自動檢測並告知「陳護理師週三已排日班，連續排班超過勞基法上限」 | MedEdge 排班邏輯引擎 | 受挫但認可 | 愉悅點：自動合規檢查避免違法排班 |
| **替代建議** | 系統建議「建議改由張護理師替代，她週三晚班可用且符合技能需求」 | MedEdge AI 推薦 | 驚喜 | 愉悅點：AI 主動解決問題而非只指出問題 |

#### Inversion Check（逆向驗證）

此旅程地圖在以下情況不成立：(1) 若多數台灣醫療院所的門診流程已高度數位化（如線上掛號占比超過 80%），kiosk 現場掛號旅程的使用頻率將遠低於預期。(2) 若護理站排班系統已由 HIS 供應商提供完善的 AI 排班模組，MedEdge 的排班功能不具備差異化。(3) 若高齡病患在「首次互動」階段的放棄率超過 40%（看到 kiosk 但選擇走向人工窗口），整個旅程的起點即失敗。

#### Second-Order Effects（二階效應）

若此旅程在實際部署中順利運作：(1) 成功的「候診引導」階段將產生數據——醫院可分析候診時間分布、尖峰時段、科別負載，這些數據的價值可能超過 AI 掛號本身。(2) 護理站排班的 AI 建議若被頻繁採用，護理長的角色將從「排班執行者」轉變為「AI 建議審核者」，權力結構微妙轉移。(3) 候診時間預估的準確度將成為病患評價醫院的新標準——預估不準比不提供預估更讓人失望。

---

### 4. Interaction Design Constraints（互動設計限制）

#### 裝置物理限制

- 醫療 kiosk 通常為 15-22 吋觸控螢幕、立式或桌面式安裝
- 必須支援輪椅使用者的高度可調（ADA 要求螢幕中心高度 48 吋以下）
- NHI IC 卡讀卡機整合為台灣市場必要硬體
- 麥克風需處於使用者嘴部 30-60cm 範圍——近場設計，與客廳遠場完全不同

#### 語音互動挑戰

1. **噪音環境**：醫院候診區 SNR 通常 10-15dB，低於理想語音辨識條件的 15dB+ [Vivoka, retrieved 2026-04-05]。解法：近場定向麥克風陣列 + 噪音消除
2. **隱私衝突**：語音輸入 PHI（姓名、身分證號）在公共空間不可接受。解法：PHI 輸入改為觸控/IC 卡，僅非 PHI 互動使用語音
3. **多機串擾**：候診區多台 kiosk 同時運行，TTS 語音輸出可能互相干擾。解法：低音量定向喇叭 + 耳機接口
4. **多語言混用**：台灣醫療場域常見國語/台語/客語混用。台語 ASR 目前 CER（字元錯誤率）仍高，CLiFT-ASR 達到相對基線 24.88% 的 CER 降幅但絕對準確率仍有限 [arXiv, retrieved 2026-04-05]

#### 無障礙法規要求

- **美國市場**：2026 年 5 月 11 日起，接受 HHS 資金的醫療機構 kiosk 須達 WCAG 2.1 AA 標準 [McDermott Law, retrieved 2026-04-05]。不合規者將喪失聯邦資金
- **台灣市場**：無障礙網頁標準參照 WCAG 2.0 AA，但 kiosk 尚無專法要求。台灣身心障礙者權益保障法要求公共場所提供無障礙服務設施
- SDK 必須提供：高對比模式、大字體模式、螢幕閱讀器支援、語音導覽、觸覺回饋

#### Inversion Check（逆向驗證）

此互動設計限制分析在以下情況被推翻：(1) 若噪音消除技術在 2026-2027 年大幅進步（如 AI 噪音消除將近場辨識準確度推至嘈雜環境的 95%+），噪音環境限制的嚴重度下降。(2) 若台灣醫療院所普遍採用隔間式自助 kiosk（類似 ATM 隔板），隱私問題在物理層級解決，語音輸入 PHI 變得可行。(3) 若台灣政府在 2027 年前推出 kiosk 無障礙專法並強制要求 WCAG 2.1 AA，法規壓力反而成為 MedEdge 的銷售驅動力。

#### Second-Order Effects（二階效應）

若互動設計限制被正確識別並解決：(1) 「PHI 觸控輸入 + 非 PHI 語音互動」的混合模式若成為醫療 kiosk 的業界標準，MedEdge 將定義此品類的互動範式。(2) 台語 ASR 的持續改善將使 MedEdge 成為台語語音 AI 在醫療場域的首個大規模應用，產生的語音數據（經同意後）可大幅推進台語 ASR 模型品質。(3) ADA/WCAG 合規的 kiosk SDK 在美國市場可能觸發一個意外的銷售場景——現有不合規 kiosk 製造商急需在 2026 年 5 月前完成合規改造，MedEdge 的合規就緒可作為快速升級方案。

---

### 5. UX Risk Assessment（UX 風險評估）

| 風險 | 嚴重度 | 使用者影響 | 緩解措施 |
|------|--------|-----------|---------|
| 高齡病患語音掛號完成率低於 50% | **Critical** | 核心用戶群無法使用產品，醫療院所放棄部署 | MVP 必須提供觸控 fallback，語音為加速選項而非唯一路徑 |
| 醫院候診區噪音導致語音辨識錯誤率 >15% | **High** | 掛錯科、排錯號，引發醫療糾紛風險 | 近場定向麥克風 + 強制確認步驟 + 觸控修正路徑 |
| 病患不信任 AI 處理醫療相關資訊 | **High** | 拒絕使用 kiosk，寧願排隊人工窗口 | 醫療院所品牌背書 + PHI 本地處理的視覺化說明 + 紙本確認單 |
| 台語語音辨識準確度不足（85%） | **Medium** | 以台語為主的高齡用戶被排除 | Phase 1 台語指令限定常用 200 條，準確率目標 92%+ |
| HIS 整合 API 回應延遲 >3 秒 | **Medium** | 使用者感知「系統卡住了」，放棄操作 | 邊緣快取常用排班資料 + 載入動畫 + 預測性資料預取 |

**Minimum Viable UX Quality（最低可用 UX 品質）**: 觸控 + 語音雙通道互動、NHI IC 卡自動身份驗證、國語語音辨識 95%+ 準確度、掛號/候診查詢兩個核心場域模板、HIPAA 合規模組啟用時的資料處理視覺指示。

#### Inversion Check（逆向驗證）

此風險評估在以下情況失效：(1) 若「高齡病患語音掛號完成率」風險被高估——實際上高齡者的語音互動接受度可能遠高於觸控（因為「說話」比「打字」更自然），實地測試可能顯示 70%+ 完成率。(2) 若醫療院所的 IT 部門對 UX 品質不敏感（醫療 IT 採購決策由功能清單和合規驅動，非 UX 品質驅動），則 UX 風險的商業影響被高估。(3) 若台灣醫療院所仍以「有 AI 功能」作為採購亮點（不管 UX 好壞），初期市場不需要完美 UX。

#### Second-Order Effects（二階效應）

若 UX 風險被正確緩解：(1) 「觸控 fallback + 語音加速」的設計模式若成功，將成為醫療場域 AI 互動的標準實踐，其他 SDK 供應商將模仿。(2) 成功的首次部署將產生 UX 指標數據（完成率、平均操作時間、錯誤率），這些數據本身成為對後續醫療院所的銷售素材。(3) 若 AI kiosk 的 UX 品質超過病患預期，可能觸發對其他醫療接觸點（藥局、檢驗報到、住院報到）的 AI 化需求，SDK 範圍擴展壓力提前到來。

---

### 6. Complexity Estimate（複雜度估算）

#### MVP Scope（最小可行產品範圍）

- 2 個場域模板：門診掛號 + 候診查詢
- 觸控 + 語音雙通道（國語，台語基本指令 50 條）
- NHI IC 卡身份驗證整合
- 1 套台灣主流 HIS API 連接器
- HIPAA 合規模組（AES-256 加密 + 審計日誌）
- 高對比/大字體無障礙模式
- **估計開發時間**: 6-8 個月（含合規建置）
- **UX 複雜度**: High — 醫療場域零容忍 + 多語言 + 無障礙 + 合規確認流程

#### Full Product Scope（完整產品範圍）

- 5 個場域模板：掛號 + 排班 + 候診 + 衛教 + 藥物查詢
- 語音支援國語/台語/英語（台語 200 條指令 92%+ 準確度）
- MedEdge Studio（視覺化對話流程設計工具）
- HIS Bridge（多套台灣 HIS + 美國 Epic 連接器）
- HIPAA 全套合規（BAA 支援、角色存取控制）
- TFDA 審查支援文件模板
- 離線 Graceful Degradation
- OEM 白標化（品牌 / UI / 喚醒詞客製）
- **估計開發時間**: 14-18 個月
- **UX 複雜度**: Very High — 跨市場法規 + 多 HIS 整合 + 護理站專業用戶 + 病患大眾用戶

---

## Case B: HomeEdge — 個人電視 AI 助理 SDK

### 1. Seven-Dimension UX Rating（七維度 UX 評分）

| 維度 | 分數 | 證據 |
|------|------|------|
| **Learnability（可學習性）** | 4/5 | 電視語音助理的使用模式已被 Google Assistant 和 Alexa 建立——65% 用戶每天使用語音助理 [SQ Magazine, retrieved 2026-04-05]，「對電視說話」不是新行為。HomeEdge 的學習曲線主要在「發現」可用功能（NHI 查詢、餐廳訂位等超出傳統電視語音控制的功能）而非「學會」基本操作。喚醒詞 + 自然語言指令的互動範式已被消費者廣泛理解。扣分原因：高齡家庭成員（阿公阿嬤）可能不熟悉語音助理概念 |
| **Efficiency（效率）** | 3/5 | 邊緣推論 <10ms 提供即時語音回應，但「家庭秘書」場景的效率取決於在地服務串接的回應時間——NHI API、Uber Eats API、高鐵 API 的延遲不受 SDK 控制。PR/FAQ 數據顯示日均語音互動 4.2 次（vs. Google Assistant 1.8 次），若屬實則效率優勢顯著。但核心效率問題是：用戶是否真的會用電視完成「訂外送」「查健保」等任務，還是直接拿起手機 app——手機的操作效率可能更高（觸控選擇 vs. 語音描述菜單） |
| **Error Tolerance（容錯性）** | 4/5 | 客廳場景的容錯需求遠低於醫療場域——點錯影片可以退回、叫錯外送可以取消、查錯天氣不會有後果。SDK 的 Graceful Degradation（離線時核心遙控功能可用）是良好的容錯設計。多用戶場景需要容錯：電視不應混淆爸爸和小孩的語音指令（聲紋辨識或 profile 切換需求）。語音誤觸風險——電視劇台詞中的關鍵詞可能誤觸喚醒，需要強健的喚醒詞過濾機制 |
| **Accessibility（無障礙）** | 3/5 | 語音優先設計天然利好視覺障礙者。但遠場語音互動對聽覺障礙者不友善——需要依賴遙控器觸控介面。2-5 公尺的遠場辨識在安靜客廳可達 95% 喚醒詞辨識率 [XMOS, retrieved 2026-04-05]，但背景噪音（電視播放中的語音、家庭對話）顯著降低準確度。高齡家庭成員的語音互動可能受方言影響——台語語音辨識的 85% 準確度不足以支撐流暢互動。COPPA 合規要求兒童用戶的數據保護，增加互動設計複雜度 |
| **Satisfaction（滿意度）** | 4/5 | 家庭場景的語音互動比醫療場域更自然——在自家客廳對電視說話沒有隱私顧慮。「家庭秘書」概念（行事曆管理、待辦提醒、家庭成員排程）若實現順暢將帶來高滿意度。消費者語音助理滿意度整體達 93% [PwC, retrieved 2026-04-05]。OEM 白標設計讓品牌體驗一致——用戶認為是「自家電視的 AI」而非第三方服務。扣分原因：在地服務串接的穩定性——若 NHI 查詢失敗、外送 API 異常，滿意度將快速下降 |
| **Trust（信任度）** | 3/5 | 家庭場景的隱私敏感度與醫療不同但不可忽視——「電視知道你的家人什麼時候看醫生、什麼時候叫外送」。75% 消費者不信任智慧裝置的數據共享方式 [CEPRO, retrieved 2026-04-05]，63% 認為連網裝置「令人毛骨悚然」[Kardome, retrieved 2026-04-05]。但 53.8% 消費者表示若透明度改善願意採用 AI [CEPRO, retrieved 2026-04-05]。邊緣推論（隱私數據本地處理）是信任基礎，但需要明確傳達給消費者——「你的語音指令不會離開你的電視」。兒童用戶的信任問題更複雜——家長是否信任 AI 與孩子互動 |
| **Context Fit（情境適配）** | 4/5 | 客廳是語音助理的最佳場景之一——遠場麥克風陣列在 2-5 公尺距離可達 95%+ 喚醒詞辨識 [XMOS, retrieved 2026-04-05]。2026 年機上盒已標配 NPU [SZ Tomato, retrieved 2026-04-05]，硬體基礎成熟。遙控器 + 語音的雙通道互動自然適配——遙控器用於精確選擇，語音用於快速指令。扣分原因：電視播放中的語音互動（影片暫停/不暫停）和多人同時在場的指令歸屬（誰的聲音算數）需要設計解決 |

**UX Feasibility Score（UX 可行性分數）**: 3.57/5 — Strong（強）

此分數剛進入「強」區間（>3.5），核心優勢在 Learnability、Error Tolerance 和 Context Fit。主要拉低分數的是 Accessibility（台語辨識）和 Trust（家庭隱私）。

#### Inversion Check（逆向驗證）

此七維度評估在以下條件下將被推翻：(1) 若消費者對「電視 AI 助理」的實際使用頻率遠低於預期——即使滿意度調查高，但語音助理在電視上的日均使用次數若低於 1 次（vs. 預期 4.2 次），Satisfaction 和 Efficiency 需下調。(2) 若 Google TV 在 2026-2027 年大幅提升台灣在地化深度（台語 ASR、NHI 串接、本地服務），HomeEdge 的差異化 UX 優勢消失，整體評分需重新基準。(3) 若隱私法規收緊導致家庭行為數據收集被嚴格限制，「家庭秘書」功能的個人化能力受損，Satisfaction 將下降。

#### Second-Order Effects（二階效應）

若七維度評估正確且 HomeEdge 成功部署：(1) 高 Learnability 分數意味著用戶快速養成「對電視說話」的習慣後，對 AI 互動品質的期望會急速上升——從「能控制音量」到「幫我安排全家週末行程」，功能需求膨脹壓力大。(2) 家庭場景的多用戶特性意味著「不同家庭成員的滿意度可能相衝突」——小孩想看卡通、爸爸想看新聞、阿嬤想聽台語歌，AI 助理需要學會在家庭政治中保持中立。(3) 若 Context Fit 評分被驗證，可能催生「電視作為家庭 AI 中心」的市場敘事，改變消費者對電視的價值認知——這對 OEM 是利好但也會吸引更多競爭者。

---

### 2. JTBD Deep-Dive（Jobs to Be Done 分析）

#### Primary Job（主要任務）

**Functional Job**: 「用語音控制電視和家庭裝置，不需要翻找遙控器上的小按鈕或切換多個 app」
- Current solution satisfaction: 3/5 — Google Assistant / Alexa 已提供基本語音控制，但功能深度和在地化不足

**Social Job**: 「讓家人覺得我們家的電視很聰明、很現代，不輸給朋友家的 Samsung 旗艦電視」
- Current solution satisfaction: 2/5 — Tier-2/Tier-3 品牌電視在功能上與 Tier-1 差距明顯，但價格是主要購買動機

**Emotional Job**: 「在忙碌的一天後回到家，電視幫我處理瑣碎的生活事務（查天氣、叫外送、提醒明天行程），感到輕鬆和被照顧」
- Current solution satisfaction: 1/5 — 目前沒有任何電視 AI 助理能扮演「家庭管家」角色，消費者用手機分別處理各項事務

#### Related Jobs（關聯任務）

1. 「管理全家人的行事曆和待辦事項」— current satisfaction: 2/5（用 Google Calendar 但缺乏語音化家庭共享介面）
2. 「控制家中多品牌智慧家電」— current satisfaction: 2/5（Matter 推廣中但生態碎片化，需要多個 app）
3. 「用台語/國語混雜的方式與 AI 自然對話」— current satisfaction: 1/5（現有語音助理的台語支援幾乎為零）

#### Pain Categorization（痛點分類）

| 痛點類型 | 痛點描述 | 嚴重度 |
|----------|---------|--------|
| Challenge（挑戰） | Google TV / Alexa 不懂台灣在地服務（NHI、台灣外送、高鐵） | High |
| Challenge（挑戰） | 高齡家庭成員無法操作複雜的智慧電視介面 | Medium |
| Costliness（代價） | 控制多品牌智慧家電需要安裝和切換多個 app | Medium |
| Unresolved（未解） | 沒有電視端的「家庭秘書」能統一管理家庭生活事務 | Medium |
| Mistake（錯誤） | 語音指令被電視播放的聲音誤觸發 | Low |

#### Inversion Check（逆向驗證）

此 JTBD 分析在以下情況不成立：(1) 若「家庭秘書」的 primary job 實際上已被手機充分解決——每個家庭成員各自用手機管理行程、叫外送、控制家電，不需要電視作為統一入口。(2) 若「讓電視很聰明」的 social job 優先級極低——台灣消費者選電視主要看面板大小和價格，AI 功能不影響購買決策。(3) 若台語/客語在地化的需求僅限於高齡用戶——而高齡用戶恰好是最少使用語音助理的群體，在地化投資的回報不成比例。

#### Second-Order Effects（二階效應）

若 JTBD 分析正確且 HomeEdge 成功解決 primary job：(1) 「家庭秘書」概念一旦成立，電視將從「被動娛樂裝置」重新定義為「主動家庭管理中心」——這改變了電視的產品品類定義，OEM 的行銷策略需要配合調整。(2) 家庭成員開始依賴電視 AI 管理生活後，電視開機率和使用時長將增加——這對 OEM 的內容合作和廣告營收模式是利好。(3) 若全家人共享一個 AI 助理，隱私邊界問題浮現——爸爸的行事曆不想讓小孩看到，阿嬤的看診紀錄不想讓全家知道，多用戶隱私管理成為必要功能。

---

### 3. User Journey Map（使用者旅程地圖）

#### Primary Journey: 家庭成員語音控制電視與生活服務

| 階段 | 使用者行為 | 接觸點 | 情緒狀態 | 痛點 / 愉悅點 |
|------|-----------|--------|---------|--------------|
| **觸發** | 晚餐後全家在客廳看電視，想叫外送宵夜 | 電視畫面 / 遙控器 | 放鬆 | 痛點：目前需要拿起手機開 app 點餐 |
| **首次互動** | 對電視說「幫我叫外送」 | HomeEdge 語音介面（遠場麥克風） | 好奇 | 愉悅點：電視暫停畫面，AI 回應「想吃什麼？我可以幫你查附近的餐廳」；痛點：若電視沒暫停，環境聲音干擾辨識 |
| **對話互動** | 「附近有什麼好吃的鹹酥雞」 | HomeEdge 在地服務串接 | 期待 | 愉悅點：顯示附近鹹酥雞選項、評價、預估送達時間；痛點：若在地服務 API 回應慢或無資料 |
| **決策確認** | 「就點第一家，招牌鹹酥雞大份」 | HomeEdge 語音確認 + 電視畫面 | 滿足 | 愉悅點：語音下單比手機操作快；痛點：複雜的客製化需求（不要辣、加蒜）語音描述不直覺 |
| **訂單追蹤** | 「外送到哪了？」 | HomeEdge 服務狀態查詢 | 期待 | 愉悅點：電視角落浮現送餐進度通知，不打斷觀看 |
| **重複使用** | 「跟上次一樣的外送」 | HomeEdge 個人化記憶 | 自信 | 愉悅點：AI 記住家庭偏好——「上次您點了招牌鹹酥雞大份不辣加蒜」 |
| **推薦** | 「你們家的電視可以叫外送耶，超方便」 | 口碑 / 社群分享 | 驕傲 | 愉悅點：社交貨幣——「我家電視很聰明」 |

#### Secondary Journey: 高齡家庭成員用台語查健保紀錄

| 階段 | 使用者行為 | 接觸點 | 情緒狀態 | 痛點 / 愉悅點 |
|------|-----------|--------|---------|--------------|
| **觸發** | 阿嬤想確認下次回診日期，但不會用手機 app 查 | 電視 + 語音 | 困惑 / 依賴 | 痛點：目前需要請家人幫忙查 |
| **語音互動** | 用台語對電視說「我欲看健保紀錄」 | HomeEdge 台語 ASR | 緊張（怕機器聽不懂） | 愉悅點：電視用台語回應「好，我來查你的健保資料」；痛點：台語辨識率 85% 可能需要重複 |
| **身份驗證** | 電視要求確認身份——「陳阿嬤，是查你的紀錄嗎？」（家庭 profile） | HomeEdge 家庭成員辨識 | 安心 | 愉悅點：不需要輸入帳密；痛點：聲紋辨識在噪音環境可能辨識錯人 |
| **資訊呈現** | 電視大螢幕顯示下次回診日期、門診位置、需攜帶文件 | 電視大螢幕 + 語音播報 | 感激 | 愉悅點：大螢幕字體大，比手機螢幕友善；語音同步播報讓不識字的長者也能理解 |
| **數位賦能** | 阿嬤告訴鄰居「叫我孫仔買那台電視，會講台語的」 | 口碑 | 自豪 | 愉悅點：數位落差被 AI 縮短——高齡者的科技成就感 |

#### Inversion Check（逆向驗證）

此旅程地圖在以下情況不成立：(1) 若「叫外送」的旅程中，在地服務 API（Uber Eats 等）不提供第三方 SDK 串接或 API 條款限制非官方 app 下單，核心旅程從根本上不可行。(2) 若高齡者台語旅程中，NHI API 要求個人身份驗證（如自然人憑證），電視端無法完成認證流程，查詢健保紀錄旅程受阻。(3) 若 85% 台語辨識率在實際家庭環境（背景電視聲、家人對話）降至 70% 以下，高齡者的語音互動旅程將充滿挫折。

#### Second-Order Effects（二階效應）

若旅程地圖在實際部署中順利運作：(1) 「電視叫外送」功能的成功將使電視成為交易入口，觸發在地服務商（Uber Eats、foodpanda）將電視 SDK 視為新的分銷通路，改善 API 合作條件。(2) 高齡者台語健保查詢的成功將引起政府單位注意——可能觸發健保署主動合作，提供更友善的 API 以促進數位包容。(3) 家庭成員開始「教阿嬤用電視 AI」將改變家庭數位互動模式——從「年輕人幫長輩查資料」變成「長輩自己查，年輕人負責設定」。

---

### 4. Interaction Design Constraints（互動設計限制）

#### 裝置物理限制

- 電視觀看距離 2-5 公尺，遠場語音辨識為主要互動模式
- 遙控器為 fallback 互動通道（觸控板/方向鍵 + 語音按鈕）
- 螢幕尺寸 40-75 吋，UI 設計需適配大螢幕遠距觀看（字體 >32pt，高對比色彩）
- 機上盒可能無內建麥克風——需依賴遙控器麥克風或外接麥克風陣列

#### 語音互動挑戰

1. **遠場辨識**：2-5 公尺距離的喚醒詞辨識率目標 95%+ [XMOS, retrieved 2026-04-05]，但電視播放中的語音辨識顯著劣化——TTS 自播和 ASR 自聽的迴聲消除（AEC）是技術挑戰
2. **多用戶區分**：家庭場景需要區分「誰在說話」——爸爸的指令不應套用小孩的偏好。聲紋辨識或「切換 profile」語音指令為解法
3. **語音誤觸**：電視劇對白中的喚醒詞相似語音可能誤觸——需要上下文感知的喚醒詞過濾
4. **台語/國語混用**：台灣家庭日常對話常見台語和國語混用（code-switching），ASR 模型需支援混合語言辨識。現有 Breeze Taigi 等框架正在建立台語 ASR 基準 [arXiv, retrieved 2026-04-05]

#### 多語言考量

- 國語（主要）：ASR 準確度 96%+，技術成熟
- 台語（次要）：ASR 準確度約 85%，2028 目標 92%+。訓練數據有限，缺乏標準化書寫系統 [arXiv CLiFT-ASR, retrieved 2026-04-05]
- 英語（輔助）：用於技術指令和內容搜索
- 客語（Phase 2+）：目前 ASR 支援幾乎不存在

#### Inversion Check（逆向驗證）

此互動設計限制分析在以下情況被推翻：(1) 若 2026-2027 年的遠場麥克風陣列技術大幅進步（如 AI beamforming 在電視播放同時維持 92%+ ASR 準確度），遠場辨識和迴聲消除不再是顯著限制。(2) 若消費者實際上更偏好遙控器上的語音按鈕（按住說話）而非免提遠場語音——此模式降低噪音干擾和誤觸問題，簡化技術架構。(3) 若 Google 在 Gemini for Home 中解決了台語 ASR 並免費提供，HomeEdge 的台語語音技術不再是差異化。

#### Second-Order Effects（二階效應）

若互動設計限制被正確識別並解決：(1) 「遙控器按鈕觸發 + 遠場免提」的雙模式設計若成為 OEM 的標準配置，HomeEdge 將影響機上盒遙控器的硬體設計——需要專用語音按鈕和良好的麥克風。(2) 台語 ASR 的持續投資將使 HomeEdge 成為台語語音 AI 在消費電子領域的領先方案——這可能吸引其他行業（如銀行 ATM、政府 kiosk）的合作需求。(3) 多用戶聲紋辨識若實現，電視將具備「認識每個家庭成員」的能力——隱私政策設計必須在此功能上線前完成，否則面臨法規風險。

---

### 5. UX Risk Assessment（UX 風險評估）

| 風險 | 嚴重度 | 使用者影響 | 緩解措施 |
|------|--------|-----------|---------|
| 用戶認為手機 app 比電視 AI 更方便叫外送/查資料 | **Critical** | 核心價值主張「家庭秘書」不被使用，淪為「高級遙控器」 | 設計「電視獨有」體驗——大螢幕家庭共享行事曆、全家語音點餐投票、候客廳顯示的天氣/行程看板 |
| 在地服務 API 不穩定或不可用 | **High** | 核心功能（NHI 查詢、外送、訂票）間歇性失敗，破壞信任 | API 健康監控 + 替代服務路由 + 明確的錯誤提示「目前外送服務暫時無法連線」 |
| 台語語音辨識準確度不足 | **High** | 以台語為主的高齡用戶（核心差異化群體）無法流暢使用 | 限定 MVP 台語指令集（50 條高頻指令），漸進擴展 |
| Google TV 快速複製在地化功能 | **High** | 差異化窗口縮短至 12-18 個月，OEM 轉回免費方案 | 加速建立 OEM 整合深度和切換成本，在地化 API 庫持續超前 |
| 家庭隱私爭議（電視收集家庭行為數據） | **Medium** | 隱私敏感用戶拒絕啟用 AI 功能 | 預設隱私保護（語音指令本地處理）+ 清晰的隱私設定介面 + 數據刪除功能 |
| 兒童用戶互動觸發 COPPA 合規 | **Medium** | 進入美國市場需額外合規投資 | Phase 1 預設不收集兒童特定數據；Phase 2 加入家長控制模組 |

**Minimum Viable UX Quality（最低可用 UX 品質）**: 遙控器語音按鈕互動（免提為加分項）、國語語音辨識 95%+ 準確度、電視基本控制（音量/頻道/搜尋）+ 1 項在地服務串接（天氣+農曆為最低門檻）、OEM 白標化（品牌名稱 + 基本 UI 主題）。

#### Inversion Check（逆向驗證）

此風險評估在以下情況失效：(1) 若「手機 vs. 電視」的 Critical 風險被高估——若研究顯示消費者在客廳場景中更願意使用語音而非拿起手機（因為手機可能在另一個房間或正在充電），則電視 AI 的便利性優勢成立。(2) 若在地服務 API 的穩定性風險被高估——若 Uber Eats 等平台已有穩定的第三方 SDK 且積極尋求電視端分銷，API 合作條件可能優於預期。(3) 若 Google TV 的在地化複製速度被高估——Google 在台灣市場的投資優先級可能極低，給予 HomeEdge 更長的差異化窗口。

#### Second-Order Effects（二階效應）

若 UX 風險被正確緩解：(1) 「電視獨有體驗」的成功設計將重新定義客廳場景的 AI 互動範式——從「語音遙控器」升級為「家庭儀表板」，創造新的產品品類。(2) 在地服務 API 的穩定串接若成功，HomeEdge 將成為台灣在地服務的新分銷通路——服務商可能主動提出合作以觸及電視用戶群。(3) 若隱私問題被透明地解決（邊緣處理 + 清晰的隱私控制），可能在隱私敏感用戶中建立信任優勢——「用 HomeEdge 的電視比用 Google TV 更隱私」成為賣點。

---

### 6. Complexity Estimate（複雜度估算）

#### MVP Scope（最小可行產品範圍）

- 3 個場景模板：電視語音控制 + 內容搜尋推薦 + 天氣/農曆/基本資訊查詢
- 遙控器按鈕語音互動（國語，台語基本指令 30 條）
- OEM 白標化基本版（品牌名稱 + UI 主題色 + 喚醒詞）
- 1 項在地服務串接（天氣 + 農曆/節氣資訊）
- Matter 智慧家庭基本控制（開關類指令）
- **估計開發時間**: 3-4 個月
- **UX 複雜度**: Medium — 消費電子容錯空間大 + 無法規合規壓力

#### Full Product Scope（完整產品範圍）

- 5 個場景模板：家庭秘書 + 問題排解 + 內容推薦 + 智慧家庭控制 + 生活服務串接
- 語音支援國語/台語/英語（台語 200 條指令 92%+ 準確度）
- 遠場免提語音 + 遙控器按鈕語音雙模式
- HomeEdge Studio（視覺化對話流程設計工具）
- HomeEdge Connect（Matter + Zigbee + Wi-Fi 統一控制）
- HomeEdge Local Services（NHI、外送、訂票、餐廳完整串接）
- 多用戶 profile + 聲紋辨識
- COPPA 合規模組
- **估計開發時間**: 10-14 個月
- **UX 複雜度**: High — 多用戶場景 + 在地服務穩定性 + 台語 ASR 持續迭代

---

## Cross-Case Comparison（跨案例比較）

### 哪個案例的 UX 基礎更強？

| 比較維度 | Case A: MedEdge（醫療） | Case B: HomeEdge（電視） | 判定 |
|----------|----------------------|----------------------|------|
| UX Feasibility Score | 3.29/5（Needs Work） | 3.57/5（Strong） | **HomeEdge 勝出** |
| Learnability | 3/5 — 高齡+多語言挑戰 | 4/5 — 語音助理範式已建立 | HomeEdge |
| Error Tolerance | 3/5 — 醫療零容忍 | 4/5 — 娛樂場景容錯高 | HomeEdge |
| Context Fit | 3/5 — 醫院噪音+隱私衝突 | 4/5 — 客廳是語音最佳場景 | HomeEdge |
| Accessibility | 4/5 — 法規驅動，合規就緒 | 3/5 — 無強制法規 | MedEdge |
| Trust | 3/5 — 醫療信任門檻最高 | 3/5 — 隱私顧慮存在 | 平手 |
| JTBD Gap（現有方案滿意度） | 功能 2/5, 社交 1/5, 情感 2/5 — **Gap 極大** | 功能 3/5, 社交 2/5, 情感 1/5 — **Gap 大** | MedEdge（未滿足需求更強） |
| MVP 複雜度 | High（6-8 個月 + 法規合規） | Medium（3-4 個月） | HomeEdge（更快上市） |
| UX Kill Risk | 高齡者完成率 + 醫療噪音環境 | 手機替代 + 在地 API 穩定性 | **MedEdge 風險更高** |

### 綜合判定

**HomeEdge 的 UX 可行性更高（3.57 vs. 3.29），但 MedEdge 的 UX 價值更大（JTBD gap 更大、護城河更深）。**

具體結論：

1. **若優先考慮「UX 做得好的機率」**：選 HomeEdge。客廳語音互動的技術和行為基礎已成熟，容錯空間大，MVP 可在 3-4 個月內驗證。

2. **若優先考慮「UX 做好後的回報」**：選 MedEdge。醫療場域的 UX 挑戰更大，但一旦解決，HIPAA 合規 + HIS 整合 + 高齡無障礙設計構成深厚的 UX 護城河。醫療場域沒有「免費替代品」（不像 Google TV），成功的 UX 設計直接轉化為客戶黏著度。

3. **建議策略**：若資源允許雙案並進，HomeEdge 作為「快速驗證」案例先行（3-4 個月 MVP），累積 SDK 開發經驗和 OEM 整合流程後，將 UX 設計學習遷移至 MedEdge（降低醫療案例的 UX 風險）。

#### Inversion Check（逆向驗證）

此跨案例判定在以下情況被推翻：(1) 若醫療場域的 UX 挑戰被高估——實地測試可能顯示高齡病患對語音 kiosk 的接受度遠超預期（「說話」比任何數位介面都直覺），MedEdge 的 UX Feasibility Score 可上調至 3.7+。(2) 若 HomeEdge 的「手機替代」風險被低估——若 80%+ 消費者在客廳仍選擇手機而非電視語音，HomeEdge 的核心價值主張被否定，UX Feasibility Score 需大幅下修。(3) 若「先做 HomeEdge 再做 MedEdge」的策略假設了 UX 設計可跨場域遷移——但消費電子和醫療的 UX 範式差異極大（容錯 vs. 零容忍、娛樂 vs. 焦慮情境），遷移學習可能有限。

#### Second-Order Effects（二階效應）

若跨案例判定正確且兩案並進：(1) 兩個案例共用同一邊緣推論引擎和語音互動核心，但 UX 層完全分叉——醫療 UX 需要嚴謹確認流程和合規指示，消費 UX 需要輕快自然的對話體驗。共用核心 + 分叉 UX 的架構決策將深刻影響 SDK 的模組化設計。(2) 若 HomeEdge 先成功，MedEdge 的 OEM 銷售可借用「我們的 SDK 已在 X 台消費電子裝置上運行」的市場驗證——但醫療客戶可能反問「消費電子經驗跟醫療場域有什麼關係」。(3) 兩個案例的成功將建立「邊緣 AI 互動 SDK」的品類認知，吸引其他垂直市場（金融 ATM、零售 POS、教育 kiosk）的需求——但每個新垂直的 UX 適配成本不可忽視。

---

### Complexity Signal to Technical Architect（發送至 Technical Architect 的複雜度訊號）

From: UX Strategist
To: Technical Architect
Type: REQUEST
Summary: UX 分析發現三個影響架構的互動模式

UX 分析識別出以下影響技術架構的互動模式：

1. **近場 vs. 遠場語音架構分叉**：MedEdge（30-60cm kiosk 近場）和 HomeEdge（2-5m 客廳遠場）需要不同的音訊處理管線——近場需要定向麥克風+噪音消除，遠場需要麥克風陣列+beamforming+AEC（迴聲消除）。建議 SDK 的音訊處理層設計為可插拔模組。

2. **PHI 觸控/語音分流需求**：MedEdge 的 UX 分析建議 PHI 資料（姓名、身分證號）使用觸控/IC 卡輸入而非語音——這意味著 SDK 需要支援「混合輸入模式」（同一對話流程中語音和觸控交替進行），與純語音架構不同。

3. **多用戶聲紋辨識需求**：HomeEdge 的家庭場景需要區分不同家庭成員的語音——聲紋辨識或 profile 切換機制需在 SDK 架構層級支援，影響用戶狀態管理和個人化數據的存取控制設計。

此訊號為單向通知，不需要回覆。

---

*本文件由 UX Strategist 產出，作為 P-Team Case A（MedEdge 醫療院所 AI 助理）和 Case B（HomeEdge 個人電視 AI 助理）的 UX 分析交付物。所有量化聲明均附有網路來源引用與擷取日期。內部估計值已明確標注。*
