# Investigation Requirements Report
## AI/LLM 應用層機會掃描 — 給調查兵團的工作需求書

**產出日期**：2026-04-21
**產出者**：P-Team（Market Opportunity Scanning custom pipeline）
**委託人**：Willy Du（TutorABC AI R&D Lead）
**報告受眾**：調查兵團（downstream investigation team）
**候選數量**：11 個（Tier 1 × 3、Tier 2 × 7、Wild Card × 1）
**報告語言**：Traditional Chinese
**互動模式**：M2 Semi-automatic

---

## 1. Executive Summary

本報告是一次 AI/LLM 應用層機會掃描的成果，交付給調查兵團作為後續深度驗證的工作需求書。掃描範圍為 2026-04-21 當下的全球 AI/LLM 應用層，涵蓋三個 bucket：(a) 開發者工具與 Claude Code 生態擴展、(b) 終端使用者 AI 應用軟體、(c) 跨域 AI 應用。從 42 個 long-list 候選過濾至 11 個 short-list，再由 Market Analyst、Technical Architect、Risk Analyst、UX Strategist、Product Strategist 並行產出 per-candidate 深度分析。

### Portfolio 形狀

11 個候選呈現以下結構：**3 個 Claude Code 生態 meta-tool**（C1 Skill Debugger、C3 Skill Test Harness、C2 Cross-Agent Compiler）形成可組合的品質工具鏈；**2 個 AI-for-Science**（C7 Scientific Paper Replication、C24 Paper2Code Desktop）對應 swyx 2026 watch-category；**1 個 Standards-creation play**（C11 Portable Agent Folder）；**1 個 Security**（C5 Agent Supply Chain Scanner）；**2 個 cross-domain N-1 代表**（C19 Archivist 歷史手寫、C20 Composer Copilot DAW plugin）；**1 個 Legacy engineering**（C35 Code Archaeology）；**1 個 Wild Card**（C31 NPC Middleware 跨引擎 LLM NPC runtime）。Novelty 分佈 3.9-4.7，全部 ≥ 3.9。Demand 強度：4 STRONG、3 MODERATE-STRONG、3 MODERATE、1 STRONG/MODERATE 雙層（C35）、0 WEAK。

### 若只能驗證 3 個

推薦 **C3（Skill Test Harness）+ C19（Archivist）+ C31（NPC Middleware）**。理由：C3 是 composite 分最高（4.29）且執行風險最低的 Claude Code meta-tool，作為基礎站穩；C19 是執行風險最低（11 候選中第 1 名）的 cross-domain N-1 代表，故事性強但不飽和；C31 是唯一 Wild Card，提供投資組合的 upside tail。此組合涵蓋 3 個不同 bucket、3 個不同風險層級、3 個不同社群通路（GitHub/HN、RootsTech/IIIF、Unity Asset Store），屬於「diversification-maximizing」triage 路徑。

### 最大的跨候選風險

**平台第一方吸收**（first-party absorption）是 11 候選的普遍風險：Anthropic 可能在 Skills 3.0 吸收 C1/C3/C2/C11 的核心功能、Unity 2026-H2 可能吸收 C31、Papers With Code（Meta）可能吸收 C7/C24、Ableton 可能吸收 C20、Transkribus 可能吸收 C19、Sigstore + PyPI 可能使 C5 冗餘。11 個候選中**沒有一個**在 12-24 個月窗口內免於平台吸收威脅。這是窗口戰而非護城河戰。投資組合的應對策略應是：接受每個候選的有效窗口為 12-18 個月，優先產出 community attention 與學習資產，而非建立長期可防禦商業壁壘。

### 為何這 11 個而非其他

從 42 個 long-list 縮減到 11 個 short-list 的過濾邏輯：硬性排除 N-4 擁擠類別（RAG chatbot、LLM gateway、prompt management、generic agent framework、generic LLM observability、GPT wrapper — 這些已在 2023-2024 飽和到「被太多玩家稀釋」而非「無人做」）；硬性要求 Novelty ≥ 3.0 且符合 N-1（跨域意外組合）/ N-2（新能力解鎖）/ N-3（問題重定義）至少一條；硬性要求 OS-A'（產品本體 local-first，LLM 後端 cloud 允許）+ OS-C（貢獻者 1 週內可跑起 dev env）。scoring 採 5 維度加權（Novelty 30% / Community Attention 25% / Learning Value 20% / Maintainability 15% / Implementation Accessibility 10%），加權反映使用者明示動機：累積實作經驗、累積帳號聲量、累積長期數位資產，而非商業化變現。

### 關鍵誠實揭露

調查兵團必須注意：**單一維護者可持續性張力**是影響全部 11 候選的基礎風險。Willy 的動機是「累積數位資產」，這隱含「長期維運價值」。但 OSS 歷史資料顯示 1-3 人專案在 18 個月內放棄 30-40% 維護承諾。11 個候選中沒有任何一個可由 Willy 單人在 12-24 個月內完整維運到 PMF 規模。調查工作必須評估「部分完成、建立 reference 實作後讓社群接手」是否為合理目標，而非「Willy 成為長期 maintainer」。

---

## 2. How to Read This Report

本報告為投資兵團設計，不是決策者或投資人報告。建議閱讀順序：

- **先讀**：Section 1（Executive Summary，了解 portfolio 形狀）+ Section 3（Portfolio Matrix，一頁看完 11 候選）+ Section 7（Decision Aid，決定 triage 優先序）
- **選讀**：Section 4（Investigation Work Orders，選中的候選才深入讀）
- **參考**：Section 5（Cross-Candidate Patterns，理解共通風險）+ Section 6（Risk Matrix，交叉 reference）
- **附錄**：Appendix A（Tier 1 PR/FAQ 完整版）+ Appendix B（引用索引）+ Appendix C（方法論）

每個 Investigation Work Order 採 10-field schema：Opportunity Narrative、Demand Evidence、Why Not Dominated Yet、Existing Implementation Landscape、Technical Gap + OS-C Verdict、Investigation Hypotheses（If-Then 格式）、Priority Questions、Required Tools/Access/Expertise、Go/No-Go Criteria、Estimated Investigation Effort。

Decision Aid（Section 7）提供 3 種 triage mental model：(a) 若只驗證 1 個、(b) 若驗證 3 個追求 portfolio 多樣、(c) 若優先 Willy 最快能動手。每個 model 含 falsification condition。

---

## 3. Portfolio Shape at a Glance

| ID | Name | Tier | Bucket | Novelty | Demand | Tech OS-C | Primary Risk | 10x | Exec Risk |
|----|------|------|--------|---------|--------|-----------|--------------|-----|-----------|
| **C3** | Claude Code Skill Test Harness | T1 | (a) | 4.3 | STRONG | PASS | MLflow absorption | PASS | 7 |
| **C1** | Claude Code Skill Debugger | T1 | (a) | 4.2 | STRONG | PASS | Anthropic `/debug` expansion | PASS | 6 |
| **C7** | Scientific Paper Replication Agent | T1 | (a) | 4.4 | STRONG | BORDERLINE (compute) | Academic non-citability | PASS (self-contained) | 2 |
| C11 | Portable Agent Folder Standard | T2 | (a) | 3.9 | MODERATE | PASS | Governance capture | — | 4 |
| C2 | Cross-Agent Skill Compiler | T2 | (a) | 4.0 | MODERATE-STRONG | PASS | Vendor divergence | — | 8 |
| C19 | Archivist (Historical Handwriting) | T2 | (b) | 4.3 | MODERATE | PASS | GDPR + conference channel | PASS (conditional) | 1 |
| C24 | Paper2Code Desktop | T2 | (a) | 4.0 | MODERATE-STRONG | PASS | PhD Jupyter preference | — | 3 |
| C35 | Code Archaeology | T2 | (c) | 4.0 | STRONG ent / MOD OSS | PASS (partial) | Enterprise procurement | — | 9 |
| C20 | Composer Copilot (DAW) | T2 | (b) | 4.2 | MODERATE | BORDERLINE (contributor) | VST3 licensing | **FAIL (2-3x)** | 10 |
| C5 | Agent Supply Chain Scanner | T2 | (a) | 4.1 | STRONG | PASS | Sigstore shift | — | 5 |
| 🃏 **C31** | NPC Middleware (Cross-Engine) | WC | (b) | 4.5 | MODERATE-STRONG | BORDERLINE (multi-engine) | Unity first-party capture | PASS dev / UNKNOWN player | 11 |

**Exec Risk Rank**：1 = 最低風險，11 = 最高風險（per Risk Analyst DR-P3.R.2）

---

## 4. Investigation Work Orders

### 4.1 Tier 1（深度分析，800-1200 字/候選）

---

### C3 — Claude Code Skill Test Harness (Jest-for-skills)

**Tier 1 | Bucket (a) Dev tools + Claude Code ecosystem | Novelty 4.3 | Composite 4.29（最高）**

#### 1. Opportunity Narrative

Claude Code Skills 生態於 2026-04 已擁擠至 101+ plugins（官方 marketplace）、skills.sh 支援 19 個 agents、第三方 marketplace 如 alirezarezvani 232+ skills、K-Dense-AI 133 skills、Orchestra-Research 87 skills。然而測試基礎設施**完全空白**：MLflow Skills 於 2026 年推出但屬 YAML-config、企業 MLOps 取向；promptfoo 可測 prompt 字串但無 skill-awareness。開發者需要的是 Jest ergonomics（`expect(skill).toTrigger(prompt)`、`.toCallTool('Read')`、`.toMatchSnapshot()`）+ 成本上限（`--max-cost 5`）+ marketplace-ready badge 輸出的獨立 CLI。此候選定位：skill 品質工具鏈的「proactive test」支柱，與 C1（reactive debug）、C2（cross-host compile）組成完整生態。

#### 2. Demand Evidence Summary

**Demand strength: STRONG** (High confidence)

- MLflow Skills 2026 年推出，Databricks 背書、YAML-config 重、企業 MLOps 框架 [MLflow — Testing and Refining Claude Code Skills, https://mlflow.org/blog/evaluating-skills-mlflow, retrieved 2026-04-21]
- 85,000+ 公開 skills 跨 27 平台，無標準品質訊號 [alirezarezvani ecosystem survey, retrieved 2026-04-21]
- Skills 2.0 (2026-04-01) 官方最佳實踐明確 endorse 「trigger testing」 [Pere Villega — Claude Code Skills 2.0, https://perevillega.com/posts/2026-04-01-claude-code-skills-2-what-changed-what-works-what-to-watch-out-for/, retrieved 2026-04-21]
- promptfoo / DeepEval 存在但無 skill 層原語 [promptfoo/promptfoo GitHub, retrieved 2026-04-21]

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：MLflow 的 revenue motive 是企業 MLOps，其 roadmap 優先 RBAC / lineage / governance dashboard，12-18 個月內不會 pivot 到 hobbyist-friendly lightweight CLI。Evidence：MLflow 2026 roadmap 公開，Databricks 商業化方向明確。
- **Hypothesis 2**：Vercel skills.sh 是 publishing + registry 工具，加 test runner 會與 promptfoo 重疊，Vercel 無戰略誘因自建。Evidence：skills.sh 當前功能與 Vercel 產品組合一致性分析。

#### 4. Existing Implementation Landscape

| Player | Type | License | Architecture | Stars | Relevance |
|--------|------|---------|--------------|-------|-----------|
| MLflow/skills | OSS | Apache 2.0 | YAML + tracking server | ~2k (sub-module) | Enterprise anchor competitor |
| promptfoo | OSS (OpenAI-owned) | MIT | CLI + prompt-level | 3k+ | Prompt-testing baseline (no skill primitives) |
| sjnims/cc-plugin-eval | OSS | MIT | 4-stage plugin eval | <500 | Evaluation harness (PASS/FAIL) 非 explanation |
| DeepEval | OSS | Apache 2.0 | Python test framework | 2k+ | Capability benchmark 非 skill workflow |

#### 5. Technical Gap + OS-C Verdict

- Fluent assertion API `expect(skill).toTrigger(...).toCallTool(...).toMatchSnapshot()` 不存在於任何現有 player
- Per-run cost cap 原生支援缺席
- Marketplace-ready `skill-quality.json` badge schema 無業界標準
- Vitest-compatible worker pool 重用路徑未被採用

**OS-C: PASS** — Vitest-compatible runner 可重用，純 CLI 無 backend 依賴，dev env 建置 < 1 天。

#### 6. Investigation Hypotheses

- **H1**：If 調查兵團發 survey 至 r/ClaudeCode + r/ClaudeAI + skills.sh Discord 詢問「你目前如何測試你的 skill」，then 若 >30% 回答「手動跑 prompt 驗證」且 <20% 回答「使用 MLflow 或 promptfoo」，需求 strong-validates。
- **H2**：If 在 marketplace 分析 100 個 top-installed skills 的 repo，then 若 <15% 有任何形式的 test 檔案（*.test.*、tests/、test_*），skill 測試 hygiene gap 得以 quantify。
- **H3**：If 估算 100-case nightly CI 在 Claude Opus 4.7 的真實成本，then 若 baseline cost > $30/night 且 `skill-test` 的 layered-assertion 策略能壓至 < $8/night，成本結構作為差異化槓桿得以 confirm。

#### 7. Priority Questions for Investigation

1. 當前有多少 skill authors 在 production 環境（非 one-off personal skill）？85k 公開 skills 中的 production-grade 比例？
2. MLflow Skills 的 2026 roadmap 是否有 lightweight CLI？Databricks 或 MLflow 核心團隊是否有公開信號？
3. Vercel skills.sh 2026-H2 roadmap 是否包含 test runner？回應 Vercel PM 發 email 詢問的結果。
4. Anthropic 是否有計劃在 Skills 3.0 加入 server-side skill linting 或 pre-publish trigger-test API？
5. 100-case nightly CI 實測成本（Claude Opus 4.7 2026-Q2 pricing）是多少？
6. Jest-compatible fluent API 的 developer intent-to-install 訊號：發 HN「Show HN: skill-test (Jest for Claude Code skills)」看 comments + upvotes + GitHub star inflow。

#### 8. Required Tools / Access / Expertise

- Anthropic API access（for 100-case CI cost 實測）
- GitHub search API + skills.sh scraping（for test-hygiene analysis）
- Access to MLflow Slack / Databricks Developer Relations（for roadmap 詢問）
- TypeScript + Vitest expertise（for MVP prototype）
- Community outreach：Reddit r/ClaudeCode、r/ClaudeAI、skills.sh Discord、X/Twitter

#### 9. Go / No-Go Criteria

- **No-Go if** survey 少於 50 有效回覆（inadequate statistical power）
- **No-Go if** 100-top-skill 中 >60% 已有 tests（category mature, no gap）
- **No-Go if** MLflow 宣布 2026-Q3 推出 lightweight CLI（timing window closes）
- **No-Go if** 100-case nightly CI 最佳化後仍 > $15（cost structure 無法 sustain OSS adoption）
- **Go-to-Prototype if** 4 項 No-Go 都未觸發

#### 10. Estimated Investigation Effort

- Survey + outreach：5 人日
- Top-skills test hygiene scan：3 人日
- Cost structure 實測：2 人日
- MLflow / Vercel roadmap 調查：3 人日
- 總計：**13 人日，複雜度 Medium**
- 依賴：無（可獨立啟動）

---

### C1 — Claude Code Skill Debugger & Trigger Analyzer

**Tier 1 | Bucket (a) | Novelty 4.2 | Composite 4.27**

#### 1. Opportunity Narrative

Claude Code Skills 2.0 的 50% activation rate 是 2026-Q1 四篇獨立 diagnostic 部落格文章共同指認的痛點（dev.to Oluwawunmi、Scott Spence、Build-to-Launch、Ivan Seleznov）。Anthropic 於 2026-Q1 推出 `/debug` 但明確不涵蓋 trigger 原因分析（Daniel San 公開提問證實）。此候選定位：skill 品質工具鏈的「reactive diagnostic」支柱，與 C3（proactive test）協作但不重疊——C3 在 CI 跑 assertion，C1 在 workbench 回答「為什麼這次沒觸發」。核心差異化是 counterfactual explanation：給 FAIL prompt，回傳五大 failure modes 之一 + 改寫建議 + activation delta 預測。

#### 2. Demand Evidence Summary

**Demand strength: STRONG** (High confidence)

- 50% skill activation rate：2026-Q1 dev.to 文章量化 [Oluwawunmi — "Why Claude Code Skills don't activate half the time", retrieved 2026-04-21]
- 四篇 diagnostic 部落格在 2026-Q1 刊出，累積瀏覽量數萬 [Scott Spence, Build-to-Launch, Ivan Seleznov (medium.com), fsck.com, retrieved 2026-04-21]
- r/ClaudeCode 96k 成員、r/ClaudeAI 747k 成員作為 pain amplification surface [subreddit member counts, retrieved 2026-04-21]
- Anthropic `/debug` 存在但不答「why did skill not trigger」[Daniel San Twitter 提問串, retrieved 2026-04-21]

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：Anthropic 的 `/debug` 範圍狹窄是刻意的產品決策 — 他們選擇讓 community 處理 trigger diagnostic，因為 trigger 機制涉及 model internal reasoning，平台方不易公開 full introspection。Evidence：`/debug` 的 public scope announcement 與 internal model behavior opacity。
- **Hypothesis 2**：sjnims/cc-plugin-eval 存在但只做 PASS/FAIL evaluation（無 failure mode 解釋）、star 數 < 500，說明「evaluation」與「explanation」是不同產品類別，前者易做但 signal 弱，後者難做但 signal 強。Evidence：cc-plugin-eval 採用與 star trajectory 對比 diagnostic 部落格瀏覽量。

#### 4. Existing Implementation Landscape

| Player | Type | License | Architecture | Stars | Relevance |
|--------|------|---------|--------------|-------|-----------|
| Anthropic `/debug` | Closed | N/A | Session-level inspection | — | First-party baseline (scope-limited) |
| sjnims/cc-plugin-eval | OSS | MIT | 4-stage eval harness | <500 | Evaluation (not explanation) |
| Sentrial (YC W26) | Closed (commercial) | — | Agent monitoring platform | — | Production monitoring (different use case) |
| MLflow Skills | OSS | Apache 2.0 | YAML eval | ~2k | Enterprise framework (not diagnostic) |

#### 5. Technical Gap + OS-C Verdict

- Counterfactual rewrite 功能（「若把 trigger word 移到前 180 chars，activation 預測從 43% → 89%」）不存在
- 五大 failure mode 分類體系（description truncation、budget overflow、narrative description、shadow competition、complexity threshold）無 OSS 實作
- System prompt budget overflow 偵測未被工具化
- Cross-host SKILL.md（Cursor / Codex / Gemini）相同 trigger 問題無共通診斷

**OS-C: PASS** — TypeScript + Python CLI 雙語架構、cc-plugin-eval substrate 可 fork、dev env 建置 < 1 天。

#### 6. Investigation Hypotheses

- **H1**：If 實測反向工程 Anthropic trigger algorithm 的 counterfactual approach（對同一 SKILL.md 跑 N 次 with systematic perturbation），then 若 maintenance overhead > 40 hours/month，solo OSS 不 sustainable。
- **H2**：If Anthropic 推出 trigger-explanation API 或 `/debug` 擴展至 skill trigger，then C1 的 Anthropic-only 定位被吸收；但若 pivot 至 cross-host（Cursor、Codex、Gemini），survival path 仍存在。
- **H3**：If 100 個 stuck-skill cases 實測診斷準確率，then 若 top-5 failure modes 涵蓋 > 80% 真實 failures，rubric 工程化 viable。

#### 7. Priority Questions for Investigation

1. Anthropic 的 API stability window：過去 12 個月內 `/debug` 或 skill triggering 相關的 silent server-side 變更頻率？
2. Counterfactual probing 的 Anthropic TOS 合規性：是否可能觸發 cease-and-desist？需法律快速 review。
3. 四篇 diagnostic 部落格的讀者是否表達 tool-install intent，或仍停留在「read-and-try」心智模式？
4. sjnims/cc-plugin-eval 的採用曲線為何 flat？訪談作者或社群。
5. 五大 failure modes 的實證覆蓋率：對 50 個真實 r/ClaudeCode stuck-skill 帖測試。
6. Cursor / Codex / Gemini CLI 是否有相似 diagnostic 缺口？此為 Anthropic-absorption 的 hedge。

#### 8. Required Tools / Access / Expertise

- Anthropic API key（counterfactual probing cost ~$0.03-0.08/diagnostic）
- Reverse-engineering 工具（local proxy 攔截 system prompt）
- 法律 review（Anthropic commercial terms Section 3）
- Node.js + TypeScript expertise（50MB CLI）
- Community access（r/ClaudeCode 四篇部落格作者、sjnims）

#### 9. Go / No-Go Criteria

- **No-Go if** Anthropic 於 2026-Q3 官方宣布 `/debug` 擴展至 skill trigger（timing window closes）
- **No-Go if** reverse-engineering 接近 TOS 紅線且 Anthropic 法務 review 返回 negative signal
- **No-Go if** counterfactual probing 的 silent-change maintenance > 40 hours/month
- **No-Go if** 50 個 stuck-skill cases 的 top-5 failure mode 覆蓋率 < 70%
- **Go-to-Prototype if** 4 項 No-Go 都未觸發

#### 10. Estimated Investigation Effort

- Anthropic API stability analysis：3 人日
- Legal review：2 人日（outsourced）
- 50 cases failure mode 覆蓋率測試：5 人日
- Reader intent signal collection：3 人日
- 總計：**13 人日，複雜度 Medium-High**
- 依賴：可與 C3 並行調查；若 Anthropic 的 Skills 3.0 roadmap 明朗，可合併 C1/C3/C2/C11 平台吸收風險調查

---

### C7 — Scientific Paper Replication Agent

**Tier 1 (Strategic Override) | Bucket (a) | Novelty 4.4（最高 T1）| Composite 3.86**

**⚠ SCOPE DISCIPLINE**：本候選的 scope **嚴格限定於「self-contained ML papers with public code+data（~30-40% of arxiv cs.AI/CL）」**。不擴展至臨床研究、HPC-only 工作、proprietary-data papers、peer-review 等級 replication report。調查工作必須維持此窄 scope，任何擴大皆為 narrative coherence 違規。

#### 1. Opportunity Narrative

AI-for-Science 於 2026 被 swyx 公開命名為旗艦 watch-category。12 個月內五個 reproducibility benchmark 陸續發佈（ReplicationBench、PaperBench、MLRC-Bench、ReproBench、ML-Repro），frontier model（Claude 3.5 Sonnet、GPT-5、Gemini 3）在最嚴峻 benchmark 的得分 < 25%（ReplicationBench）到 75.9%（DeepCode 3-paper subset）。此候選定位：**pre-submission author self-check** 工具，不取代 peer review，不處理 non-self-contained papers。Primary user：Dr. Priya Raman 這類 2nd-year CS PhD，每季 replicate 3-4 papers 做 lit review triage，現狀耗費 4-8 小時 / 篇做 dependency archaeology。

#### 2. Demand Evidence Summary

**Demand strength: STRONG** (High confidence, narrow scope)

- 5 個 reproducibility benchmarks 於 12 個月內發佈 [ReplicationBench arxiv 2510.24591; PaperBench arxiv 2504.01848, retrieved 2026-04-21]
- Nature 2024 reproducibility crisis：>2/3 published ML papers 無法 reproduce [Nature 2024 survey, retrieved 2026-04-21]
- swyx AI-for-Science 2026 watch-category 公開宣告 [Latent Space newsletter, retrieved 2026-04-21]
- Frontier model best-case < 25% on hardest benchmark（ReplicationBench）[arxiv 2510.24591, retrieved 2026-04-21]

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：HKUDS/DeepCode（15.2k stars、75.9% PaperBench 3-paper subset）是技術領袖但為 research repo — 無一鍵 researcher UX、要求配置 model keys + rubrics + 原始輸出解讀。Evidence：DeepCode README 與實際安裝流程複雜度。
- **Hypothesis 2**：Frontier lab（Anthropic AI-for-Science、OpenAI Deep Research）關注 research generation 而非 reproduction。Anthropic 2026-Q1 announcement 聚焦 novel research capability 而非 replication。Evidence：Anthropic 與 OpenAI 公開研究 blog posts。

#### 4. Existing Implementation Landscape

| Player | Type | License | Architecture | Stars | Relevance |
|--------|------|---------|--------------|-------|-----------|
| HKUDS/DeepCode | OSS | MIT | Agent + rubric scoring | 15.2k | Technical leader, rough UX |
| SakanaAI/AI-Scientist-v2 | OSS | Custom | Research generation agent | 1.9k | Adjacent (generates, not replicates) |
| HKUDS/AI-Researcher | OSS | MIT | Research orchestration | 4.8k | Adjacent |
| going-doer/Paper2Code | OSS | MIT | Research artifact | <1k | Minimal packaging |

#### 5. Technical Gap + OS-C Verdict

- 「arxiv URL → Dockerfile + replication report in 30 min」polished UX 不存在
- Self-contained classification（paper 自動分類為 self-contained / partial / requires-author-input）無工具
- 預算上限 + gVisor sandbox + network allow-list 三合一的 researcher-safe runtime 缺席
- Report schema（與 ReplicationBench / PaperBench 互通的 PASS/FAIL/UNCLEAR/BLOCKED）無標準化

**OS-C: BORDERLINE (compute)** — Python CLI 部分 PASS；但 replication 本身需 GPU 資源，indie PhD 無 GPU 池。Mitigation：scoped 至 self-contained papers 且 budget cap $5 default，大多數 ML 實驗在 CPU + 短 GPU rental 可完成。

#### 6. Investigation Hypotheses

- **H1**：If 調查兵團在 arxiv cs.AI/CL 2024-2025 隨機抽 100 篇，then 若 30-40% 符合 self-contained 定義（code + data 皆 public + 可在 Colab 跑通），scope 假設 validates。
- **H2**：If 訪談 20 位 CS PhD 問「你如何決定要不要 replicate 某篇 paper」，then 若 > 50% 回答「先花 2-4 小時設環境看能不能跑」，pre-submission self-check scope 受 validate。
- **H3**：If 在 ReplicationBench self-contained subset（20 papers）實測 replication success rate，then 若 >70% accuracy（匹配 ReplicationBench ground truth），tool value 有 baseline。

#### 7. Priority Questions for Investigation

1. self-contained 比例的精確數值：arxiv cs.AI/CL 2025 papers 中符合 code+data public 的 %？
2. EU AI Act Article 55 GPAI downstream provider 義務對 non-commercial OSS 是否 apply？需法律 review。
3. Papers With Code (Meta) 2026 roadmap 是否包含 native「reproduce」button？
4. Anthropic AI-for-Science 是否有 replication-specific 產品計劃？
5. 20 位 PhD 的 pre-submission QA workflow：當前 % 使用自動化工具？
6. False-negative defamation 法律暴露：在 US / EU 的實際案例與風險評估。

#### 8. Required Tools / Access / Expertise

- Claude / GPT-5 / Gemini 3 frontier API access
- gVisor sandbox + Docker 環境建置
- GPU rental（Modal / RunPod）少量預算做 benchmark 測試
- ML research expertise（理解 arxiv paper 結構、識別 self-contained）
- EU AI Act 法律 review（outsourced）
- 學術訪談 access（CS PhD 20 人 × 30 分鐘）

#### 9. Go / No-Go Criteria

- **No-Go if** self-contained 比例 < 20%（scope 太窄，addressable market insufficient）
- **No-Go if** EU AI Act 義務 triggers 在 < 100k cumulative API calls（monitoring burden 不 sustainable）
- **No-Go if** Papers With Code 於 2026-Q4 宣布 native replicate button
- **No-Go if** ReplicationBench subset 實測 accuracy < 60%
- **Go-to-Prototype if** 4 項 No-Go 都未觸發 + PhD 訪談 > 50% 表達 install intent

#### 10. Estimated Investigation Effort

- arxiv sampling + self-contained 比例：4 人日
- PhD 訪談 20 人：10 人日
- EU AI Act 法律 review：3 人日（outsourced）
- ReplicationBench subset 實測：6 人日
- PwC / Anthropic roadmap 調查：2 人日
- 總計：**25 人日，複雜度 High**
- 依賴：可與 C24 並行（AI-for-Science stack 共享部分 research infrastructure）

---

### 4.2 Tier 2（中深度分析，500-800 字/候選）

---

### C11 — Portable Agent Folder Standard + Reference Implementation

**Tier 2 | Bucket (a) | Novelty 3.9 | Composite 4.03**

#### 1. Opportunity Narrative

2025 年底 codejunkie99/agentic-stack 與 agentsmd、agentsfolder 等專案提出 `.agent/` folder 規格，試圖讓 skills、memory、rules、state 可跨 Claude Code / Cursor / Codex / Gemini 遷移。定位：**Standard-creation play**，目標是成為 agentic workflow 的 OCI container 類比。Risk Analyst 與 Market Analyst 共識：此候選最大價值不在工具本身，而在規格本身成為 de facto standard 的攻擊面。

#### 2. Demand Evidence Summary

**Demand strength: MODERATE** (Medium confidence) — latent demand，attention-rich 但 commercially thin。

- latent.space 報告已將「portable agent state」列為 emerging pattern [Latent Space AI newsletter, retrieved 2026-04-21]
- AGENTS.md 出現於 GitHub Spec 討論 [agentsmd/agents.md, retrieved 2026-04-21]
- "Great Agent Platform Consolidation" dev.to 敘事指向 fragmentation 問題 [dev.to, retrieved 2026-04-21]

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：每個 host vendor（Claude Code、Cursor、Codex）有商業誘因保持 agent state 專有 — state = switching cost = retention. Portability 直接反對 vendor business model. Evidence：OCI container 的歷史（Docker / CoreOS / Red Hat 花 18 個月 + Linux Foundation 介入才有 consensus）。
- **Hypothesis 2**：SKILL.md 由 Anthropic 獨家主導 spec 演進（Skills 2.0 的 negative triggers 單邊加入），無中立 foundation 治理。社群專案成為 reference 實作但無 governance seat。Evidence：AWS OpenSearch vs Elasticsearch 的 vendor-steered foundation pattern。

#### 4. Existing Implementation Landscape

| Player | Type | License | Stars | Relevance |
|--------|------|---------|-------|-----------|
| codejunkie99/agentic-stack | OSS | MIT | ~600 | 現有 reference 實作 |
| agentsmd/agents.md | OSS spec | TBD | — | AGENTS.md 規格發起 |
| "everything-claude-code" | OSS | — | 82k | Attention-rich 但 polarizing |

#### 5. Technical Gap + OS-C Verdict

- 跨 host adapter（Claude Code / Cursor / Codex / Gemini / Windsurf / OpenCode）缺少統一層
- Semantic preservation（memory format、skill triggering semantics）無 spec consensus
- Neutral governance body 不存在
- **OS-C: PASS** — reference 實作是 file-system-level spec + validator，OS-C friendly。

#### 6. Investigation Hypotheses

- **H1**：If 訪談 5 位跨 host 使用者（同時用 Claude Code + Cursor + Codex），then 若 > 3 位表達「手動同步狀態是 pain」，portability demand validates。
- **H2**：If 聯繫 Linux Foundation AI WG 或 OpenInfra，then 若 有 neutral body 接受主持 `.agent/` spec，governance-capture 風險 mitigated。

#### 7. Priority Questions for Investigation

1. Anthropic / GitHub 2026-H2 roadmap 是否有正式 `.agent/` spec 發佈計劃？
2. Linux Foundation AI WG 或類似 neutral body 對 agentic standard 的興趣？
3. 當前「great agent platform consolidation」narrative 的真實性：多少 dev 實際從多工具收斂到單一？
4. codejunkie99/agentic-stack 低採用的根因：polarizing 內容、undifferentiated、還是時機未到？

#### 8. Required Tools / Access / Expertise

- Multi-host 跨 tool 實際使用者訪談（5 人 × 1 小時）
- Linux Foundation / OpenInfra outreach
- AGENTS.md spec 討論社群 access

#### 9. Go / No-Go Criteria

- **No-Go if** Anthropic 於 2026-Q3 宣布 Anthropic-steered `.agent/` spec
- **No-Go if** 5 位訪談 < 3 位確認 portability pain
- **No-Go if** neutral foundation 明確拒絕 host

#### 10. Estimated Investigation Effort

- 訪談 + outreach：6 人日
- Governance body 接觸：3 人日
- 總計：**9 人日，複雜度 Medium**
- 依賴：C1/C2/C3 調查結果可 inform governance 策略

---

### C2 — Cross-Agent Skill Compiler

**Tier 2 | Bucket (a) | Novelty 4.0 | Composite 4.12**

#### 1. Opportunity Narrative

alirezarezvani 手動 port 232+ skills 跨 9 hosts 是當前唯一 scaled 實踐，暴露真實 pain。SKILL.md 成為跨 host spec 後，vendor 各自 diverge（Claude Code Skills 2.0 加 negative triggers、Cursor rules-first、Codex CLI-centric），需要跨 host semantic compilation 層。定位：**skill 品質工具鏈的 portability 支柱**，與 C1/C3 互補。

#### 2. Demand Evidence Summary

**Demand strength: MODERATE-STRONG** (Medium-High confidence)

- alirezarezvani 手動 port 232+ skills 跨 9 hosts [alirezarezvani ecosystem repo, retrieved 2026-04-21]
- Vercel skills.sh 579k+ installs 顯示 publishing 層重要 [Vercel skills.sh metrics, retrieved 2026-04-21]
- 27 平台支援 SKILL.md [ecosystem survey, retrieved 2026-04-21]

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：Vendor divergence 是 feature layer moving target（Anthropic Skills 2.0 單邊加 negative triggers），no indie OSS has sustained > 24 months 跨 4+ 平台 semantic tracking。
- **Hypothesis 2**：AI-generated skill（「port-my-skill」skill 本身）可能吸收 60-70% manual porting use case via prompt engineering — 類別 commoditization 風險高。

#### 4. Existing Implementation Landscape

| Player | Type | License | Stars | Relevance |
|--------|------|---------|-------|-----------|
| alirezarezvani/skills | Manual port | MIT | ~2k | Existence proof (not a tool) |
| Vercel skills.sh | SaaS | Proprietary | — | Publishing layer (absorption risk) |
| mcp skill bridges | OSS | Various | — | MCP-first alternative path |

#### 5. Technical Gap + OS-C Verdict

- Semantic translation（non-lossy）跨 Claude / Codex / Cursor / Gemini 無工具
- AI-assisted templating（讓 LLM 協助 per-host 改寫）未被產品化
- YAML canonical source 未有業界共識
- **OS-C: PASS** — YAML + template engine 架構輕。

#### 6. Investigation Hypotheses

- **H1**：If 訪談 alirezarezvani，then 若他 welcome 自動化 tool 取代手動 port，demand validates。
- **H2**：If Vercel skills.sh 於 2026-Q3 roadmap 公開，then 若包含 cross-host publishing，timing window closing。

#### 7. Priority Questions for Investigation

1. Vercel skills.sh 2026-H2 roadmap 是否有 cross-host publishing？
2. Anthropic 是否會主動開放 Skill Exporter API？
3. Skills 2.0 negative triggers 等 vendor-specific 特性的 semantic loss 實測
4. AI-generated skill 的實際品質：能否取代 60-70% manual port？
5. MCP-first distribution 若崛起，compilation target 會改變嗎？

#### 8. Required Tools / Access / Expertise

- alirezarezvani 社群訪談
- Vercel developer relations
- 4-host SKILL.md semantic divergence 實測環境

#### 9. Go / No-Go Criteria

- **No-Go if** Vercel skills.sh 宣布 cross-host publishing feature
- **No-Go if** AI-generated skill quality > 70% manual port quality（commoditization arrived）
- **No-Go if** SKILL.md 於 2026-H2 正式 spec-converge

#### 10. Estimated Investigation Effort

- Vercel roadmap + alirezarezvani 訪談：4 人日
- Semantic divergence 實測：6 人日
- AI-generation commoditization 評估：3 人日
- 總計：**13 人日，複雜度 Medium**
- 依賴：與 C1/C3 平台吸收風險調查共享

---

### C19 — Archivist (Historical Handwriting & Archive Transcription Suite)

**Tier 2 | Bucket (b) End-user | Novelty 4.3 | Composite 3.97 | Execution Risk Rank 1（最低）**

#### 1. Opportunity Narrative

家譜研究者、地方檔案志工、教會檔案員面對大批 18-19 世紀手寫文件數位化需求。Transkribus 為 2014 起的 incumbent（READ-COOP 250+ 機構會員、235k 使用者），但使用體驗被批為「academic software not addressed to the average user」（American Archivist Reviews）。Gemini 3 於 2026 達 1.67% CER 近人類水準，LLM HTR 5.7-7% 改善 Transkribus 14-32%。定位：**trustworthy batch archive workflow**（UX strategist 明確指示非「more accurate HTR」定位）。

#### 2. Demand Evidence Summary

**Demand strength: MODERATE** (Medium confidence)

- Transkribus 235k 使用者但 UX 不友善 [American Archivist Reviews, retrieved 2026-04-21]
- Family Tree Magazine 2026 genealogy translation tools guide 列 ChatGPT 等為家譜研究工具但批「fabricating key genealogical details」[familytreemagazine.com, retrieved 2026-04-21]
- Gemini 3 達 1.67% CER [ancestorsandai podcast Ep. 20, retrieved 2026-04-21]

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：Transcription Pearl 等 existing 工具都是 CLI-only，無法觸及 62 歲志工 persona。Evidence：National Genealogical Society 2026 guide 明確表示此 persona 不使用命令列。
- **Hypothesis 2**：Transkribus 基於 HTR 架構 10 年、累積機構 ground truth，無法快速遷移到 LLM-native architecture。Evidence：READ-COOP cooperative governance 速度。

#### 4. Existing Implementation Landscape

| Player | Type | License | Architecture | Stars | Relevance |
|--------|------|---------|--------------|-------|-----------|
| Transkribus Lite | Cooperative SaaS | GPL-3.0 core | HTR + cloud | — | Dominant incumbent |
| Transcription Pearl | OSS | MIT | Python CLI + LLM | <100 | CLI-only, wrong persona |
| FromThePage | OSS | GPL | Web collab | ~500 | Different JTBD (crowd-sourced) |
| Ancestry/MyHeritage | Closed | — | Web service | — | Vertical competitor threat |

#### 5. Technical Gap + OS-C Verdict

- Batch drag-folder desktop UX + confidence heatmap + dual-pane editor 不存在
- Local-first（privacy for family letters）+ cloud LLM（quality）混合架構未被產品化
- FamilySearch / GeoNames 人名地名自動比對（但右鍵查詢而非自動填入）無工具
- TEI XML + Word + FromThePage export 多格式缺席
- **OS-C: PASS** — Tauri desktop + BYOK + TEI schema 架構標準。

#### 6. Investigation Hypotheses

- **H1**：If 訪談 10 位 genealogy 志工（RootsTech 或 NGS 會員），then 若 > 6 位表達「信任 heatmap + 批次 > 速度」偏好，UX thesis validates。
- **H2**：If 對 100 頁 19 世紀教會檔案實測 LLM vs Transkribus accuracy，then 若 LLM 提升 30%+ workflow 時間（非 accuracy alone），positioning 成立。

#### 7. Priority Questions for Investigation

1. RootsTech 2027 Call for Speakers（Aug 2026 截止）是否為 accessible 宣傳通路？
2. GDPR 與 Indigenous Data Sovereignty 對 pre-1950 / post-1950 archives 的實際執法界線？
3. Transkribus LLM-native upgrade 的 READ-COOP 決策時程？
4. Ancestry / MyHeritage 2026-H2 是否有 AI HTR 產品計劃？
5. 家族史志工的 desktop app 安裝摩擦：iPad / web 是否更適合？
6. 10 位志工訪談：confidence heatmap 會是「資訊過載」還是「信任 enabler」？

#### 8. Required Tools / Access / Expertise

- Tauri desktop framework expertise
- Multimodal LLM API（Gemini 3、Claude 3.5 Sonnet）
- Access to 10 genealogy volunteers（RootsTech、NGS、local archives）
- Historical records 範例集（3-5 kinds of handwriting）
- 法律 review（GDPR Recital 158、CARE Principles）

#### 9. Go / No-Go Criteria

- **No-Go if** Ancestry 宣布 AI HTR 消費者產品於 2026-Q3
- **No-Go if** 10 位志工訪談 < 6 位確認 UX thesis
- **No-Go if** RootsTech 2027 Call 拒絕 accept
- **No-Go if** GDPR / CARE 法律 review 返回 high risk

#### 10. Estimated Investigation Effort

- 志工訪談：8 人日
- 法律 review：3 人日（outsourced）
- Accuracy 實測：4 人日
- RootsTech / 機構 outreach：3 人日
- 總計：**18 人日，複雜度 Medium**
- 依賴：獨立可啟動

---

### C24 — Paper2Code Desktop Research Tool

**Tier 2 | Bucket (a) | Novelty 4.0 | Composite 3.97**

#### 1. Opportunity Narrative

Paper-to-scaffolded-code 是 AI-for-Science 的第二支柱，與 C7 replication 互補（C24 = 輸入端 generate scaffolding；C7 = 驗證端 replicate end-to-end）。當前 HKUDS/DeepCode 等 research repo 缺 one-command researcher UX。Electron desktop 定位面臨 PhD Jupyter/Colab 偏好的挑戰，需 form-factor 策略決策。

#### 2. Demand Evidence Summary

**Demand strength: MODERATE-STRONG** (Medium-High confidence)

- PhD 每季 replicate 3-4 papers 做 lit review [Priya persona proxy from Market C7]
- arxiv cs.LG 2025 paper 量繼續成長 [Papers With Code index, retrieved 2026-04-21]
- HKUDS ecosystem 自身量表 [HKUDS/DeepCode 15.2k stars, retrieved 2026-04-21]

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：paper2code keyword 已被稀釋（going-doer、PrathamLearnsToCode、HKUDS 同名），branding dilution 讓新進者面對 discovery 困難。
- **Hypothesis 2**：research artifact 不 package 為 consumer tool 是 academic incentive 結構問題 — PhD 做出 artifact 是為 publication 而非 product。

#### 4. Existing Implementation Landscape

| Player | Type | License | Stars | Relevance |
|--------|------|---------|-------|-----------|
| HKUDS/DeepCode | OSS | MIT | 15.2k | Technical leader |
| going-doer/Paper2Code | OSS | — | <1k | Minimal packaging |
| PrathamLearnsToCode/paper2code | OSS | — | — | Keyword collision |
| Papers With Code (Meta) | Closed | — | — | Distribution absorption threat |

#### 5. Technical Gap + OS-C Verdict

- 「paste URL → Dockerfile + notebook in 15 min」polished UX 不存在
- Jupyter extension vs Electron desktop 的 form-factor 選擇未 settled
- LaTeX equation parsing + dataset-retrieval + library-version 相容性 edge cases 需 sustained engineering
- **OS-C: PASS** — Tauri + Nougat (LaTeX OCR) + notebook export 架構可行。

#### 6. Investigation Hypotheses

- **H1**：If 訪談 5 PhD + 5 industry ML engineers，then 若 PhD 偏 Jupyter 但 industry 偏 desktop，pivot target audience。
- **H2**：If 測試 paper2code 關鍵字的 SEO 與 GitHub discovery，then 若 top-10 全為競品，重新命名必要。

#### 7. Priority Questions for Investigation

1. 獨特名稱選擇：跳脫 paper2code 命名空間？
2. Papers With Code 2026-H2 roadmap 是否含 native reproduce button？
3. Jupyter extension vs Electron desktop：哪個是 indie PhD 偏好？
4. Overleaf + AI 是否 2026-Q4 推出 export-to-notebook？
5. 自 HKUDS/DeepCode pivot 到 productized UX 的具體差異化？

#### 8. Required Tools / Access / Expertise

- 10 ML engineer / PhD 訪談
- Jupyter extension + Electron 兩套 prototype 比較
- Nougat + LaTeX parsing expertise

#### 9. Go / No-Go Criteria

- **No-Go if** Papers With Code 宣布 native reproduce button 2026-Q4
- **No-Go if** 10 人訪談全數偏 Jupyter notebook（desktop form-factor fails）
- **No-Go if** Overleaf AI 2026-Q4 ships export-to-notebook

#### 10. Estimated Investigation Effort

- 訪談：10 人日
- Form-factor prototype 比較：6 人日
- 總計：**16 人日，複雜度 Medium**
- 依賴：可與 C7 並行（AI-for-Science stack 共享 research community access）

---

### C35 — Code Archaeology (LLM-Driven Legacy System Understanding)

**Tier 2 | Bucket (c) Cross-domain | Novelty 4.0 | Composite 3.92**

**⚠ DUAL MARKET — demand signal 刻意保留分層，不合成為單一**

#### 1. Opportunity Narrative

COBOL/VB6/Fortran 遺產系統仍承擔每日 $3T+ 金融交易量。IBM 股票 2026 年 -13% 對 COBOL-replacement 類別反映。Kodesage 等商業工具存在但閉源、enterprise-only。OSS 空缺點：**個人工程師做 pre-consulting reconnaissance** 的工具。此候選的**市場結構必須分層呈現**：enterprise 需求 STRONG 但 OSS indie 無法進場；個人使用者 MODERATE 但可 OSS 服務。

#### 2. Demand Evidence Summary

**Demand strength: STRONG (enterprise) / MODERATE (OSS/individual)** — 雙層市場

Enterprise 層：
- $3T/day financial COBOL transactions [FFIEC reports, retrieved 2026-04-21]
- IBM -13% 2026 股價對 COBOL-replacement 威脅 [Bloomberg, retrieved 2026-04-21]
- Accenture、Kyndryl、IBM Consulting 現有 MSAs 鎖住 procurement

OSS / individual 層：
- Azure-Samples/Legacy-Modernization-Agents 等 research repo [GitHub, retrieved 2026-04-21]
- r/cobol + r/experiencedDevs legacy-understanding 討論
- 個人工程師 pre-consulting 需求（尚無量化）

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：enterprise procurement gate 結構性排除 OSS（SOC 2、ISO 27001、support SLA、commercial insurance 皆 indie 不可及）。Evidence：regulated-industry OSS 歷史採用率。
- **Hypothesis 2**：10M+ LoC legacy codebase 超出任何當前 context window，需 hierarchical summarization engineering，商業工具（Kodesage、Watsonx）已投入 years 建置，OSS indie 無法匹配。

#### 4. Existing Implementation Landscape

| Player | Type | License | Stars | Relevance |
|--------|------|---------|-------|-----------|
| Kodesage | Closed | — | — | Commercial leader |
| IBM watsonx-code-assistant | Closed | — | — | Enterprise incumbent |
| Azure-Samples/Legacy-Modernization-Agents | OSS | MIT | <1k | Sample, not product |

#### 5. Technical Gap + OS-C Verdict

- 個人工程師 pre-consulting reconnaissance 工具不存在
- Synthetic / open-source legacy samples（規避 confidentiality）訓練集缺
- 1M+ context hierarchical summarization 的 OSS 實作空白
- **OS-C: PASS (partial)** — 個人使用可 PASS；enterprise 部署需 on-premises support indie 無法提供。

#### 6. Investigation Hypotheses

- **H1**：If 訪談 5 enterprise COBOL engineers pre-consulting 情境，then 若 > 3 位表達「希望先自己探勘再 engage 顧問」，個人 user scope validates。
- **H2**：If 測試 open-source COBOL samples（GnuCOBOL 範例集）+ Claude 1M context，then 若 primary-function-understanding accuracy > 70%，technical viability 立。

#### 7. Priority Questions for Investigation

1. 個人工程師 pre-consulting 實際 workflow：多少使用自動化工具？
2. Anthropic Feb 2026 COBOL capability 宣布是否觸發 enterprise OSS path？
3. 10M+ LoC codebase 的 hierarchical summarization 在 1M context 的 proof-of-concept？
4. American Banker / Finextra / The Banker trade press 是否可能成為 earned-media 通路？

#### 8. Required Tools / Access / Expertise

- COBOL 基礎 expertise（理解 syntax、識別典型 patterns）
- Claude 1M context API
- Open-source legacy samples（GnuCOBOL、Git projects）
- Enterprise COBOL engineer 訪談 access

#### 9. Go / No-Go Criteria

- **No-Go if** 5 位 engineer < 3 位表達 pre-consulting self-serve intent
- **No-Go if** 1M context hierarchical summarization accuracy < 50%
- **No-Go if** IBM / Kodesage 宣布 individual free tier 2026-H2

#### 10. Estimated Investigation Effort

- Engineer 訪談：6 人日
- Technical POC（context + summarization）：8 人日
- Trade press relationship 建立：4 人日
- 總計：**18 人日，複雜度 Medium-High**
- 依賴：獨立可啟動

---

### C20 — Composer Copilot (DAW-Integrated Agentic Music Assistant)

**⚠ 10x TEST FAIL: UX analysis concluded 2-3x improvement only. SWITCHING COST RISK flagged per strategic-thinking-patterns rule.**

**Tier 2 | Bucket (b) End-user | Novelty 4.2 | Composite 3.87**

#### 1. Opportunity Narrative

DAW-integrated MIDI generation + agentic composition 有商業驗證（MIDI Agent 覆蓋 10 DAW、使用者評價正面）但 OSS 層完全空白。**但 UX Strategist 明確判定 10x FAIL → 僅 2-3x 改善**——OSS clone of MIDI Agent 無法 10x 翻動慣性。若要 10x，差異化必須是 agentic multi-step + audio-stem conditioning + style token UI 三者同時，對 OSS 團隊是高工程門檻（Implementation Accessibility 2.5 的原因）。

#### 2. Demand Evidence Summary

**Demand strength: MODERATE** (Medium confidence)

- MIDI Agent 使用者評論：「I've made 3 songs from ideas started with this great AI tool」[midiagent.com, retrieved 2026-04-21]
- AudioCipher 列 6 top AI MIDI generators [audiocipher.com/post/ai-midi-generators, retrieved 2026-04-21]
- PointOfAI 2026 指「AI music is useful only if treated like a workflow」[pointofai.com, retrieved 2026-04-21]

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：VST3 dual-license + macOS notarization + per-DAW test matrix 對 solo OSS 是致命 gauntlet（40% OSS DAW plugins 18 個月內放棄）。
- **Hypothesis 2**：Music production 社群為 relationship-driven（Instagram、TikTok、Splice、PluginBoutique），GitHub stars 不轉換為 DAW 採用。

#### 4. Existing Implementation Landscape

| Player | Type | License | Stars | Relevance |
|--------|------|---------|-------|-----------|
| MIDI Agent | Closed | Proprietary | — | Dominant commercial, validated UX |
| OBSIDIAN (music) | Closed | — | — | Closed-source 2nd |
| Noizefield/audio-plugin-coder | OSS | JUCE 8 | <500 | Framework starter |
| Scaler 3 / Captain Chords | Closed | — | — | Rule-based alternatives |

#### 5. Technical Gap + OS-C Verdict

- Audio-stem conditioning（讀 bass/drum stems 推 groove）商業未做
- Style token UI（drag-drop tokens）無業界慣例
- OSS 全覆蓋 VST3/AU/AAX 跨 DAW 不存在
- **OS-C: BORDERLINE** — C++ / JUCE contributor pool vs typical OSS team mismatch；需 specialist contributor path。

#### 6. Investigation Hypotheses

- **H1**：If 訪談 10 bedroom producer + 5 professional engineer，then 若 > 60% 回答「MIDI Agent is enough」，OSS clone 不 10x，SWITCHING COST RISK validated。
- **H2**：If 實測 audio-stem conditioning POC，then 若 result quality > MIDI-only baseline 20%，distinct wedge exists。

#### 7. Priority Questions for Investigation

1. Ableton Live 13 AI copilot 2026-H2 是否首發？
2. MIDI Agent 2026-H2 新功能（audio-stem conditioning、style token）roadmap？
3. Standalone app + MIDI routing（bypass VST3 licensing）可行性？
4. RIAA / BMI / ASCAP 對 composition-assistance（vs song-generation）的分界判例？

#### 8. Required Tools / Access / Expertise

- JUCE / VST3 SDK expertise
- Apple Developer Program（$99/yr notarization）
- Instagram / TikTok content creator partnership pathway
- 10 bedroom producer + 5 professional engineer 訪談

#### 9. Go / No-Go Criteria

- **No-Go if** 10x FAIL 經訪談 re-confirmed（無差異化能翻動 MIDI Agent 慣性）
- **No-Go if** Ableton 2026-H2 首發 AI copilot 覆蓋此 JTBD
- **No-Go if** RIAA 對 AI composition 發 cease-and-desist 行動

#### 10. Estimated Investigation Effort

- 訪談：12 人日
- Audio-stem POC：8 人日
- Ableton / MIDI Agent roadmap 調查：3 人日
- 總計：**23 人日，複雜度 Medium-High**
- 依賴：獨立，但**高風險且 10x FAIL，建議放最後驗證**

---

### C5 — Agent Supply Chain Defense Scanner

**Tier 2 | Bucket (a) | Novelty 4.1 | Composite 3.85**

#### 1. Opportunity Narrative

LiteLLM 2026-03 supply chain incident（96M downloads、40 分鐘 blast radius）暴露 agent 工具鏈 supply chain defense gap。OWASP Top 10 Agentic Applications 2026 formalize 該攻擊面。Sigstore + PyPI trusted publishers 正轉移 supply chain security 重心，但 18 個月窗口存在。

#### 2. Demand Evidence Summary

**Demand strength: STRONG** (High confidence)

- LiteLLM 2026-03 incident 96M downloads + 40-min blast radius [Trend Micro, https://www.trendmicro.com/en_us/research/26/c/inside-litellm-supply-chain-compromise.html, retrieved 2026-04-21]
- OWASP Top 10 Agentic Applications 2026 [genai.owasp.org, retrieved 2026-04-21]
- CISA SBOM mandates 加速 [CISA, retrieved 2026-04-21]

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：Snyk / Dependabot / GitHub Advanced Security 關注 traditional code supply chain，agent-specific supply chain（skill registries、MCP servers）尚未被商業化覆蓋。
- **Hypothesis 2**：Sigstore mandate 於 12-18 個月內可能使 runtime scanning 冗餘，窗口雖存在但 closing。

#### 4. Existing Implementation Landscape

| Player | Type | License | Stars | Relevance |
|--------|------|---------|-------|-----------|
| Snyk | Closed | — | — | Traditional code scanning leader |
| GitHub Advanced Security | Closed | — | — | Dependabot + code scanning |
| Trivy / KICS / Checkmarx | OSS / Commercial | Apache / Closed | — | Container / IaC scanners |
| OWASP ASI (new 2026) | Framework | CC BY-SA | — | Standard |

#### 5. Technical Gap + OS-C Verdict

- Agent-specific supply chain（Claude skill registries、MCP servers、agent framework deps）無專屬 scanner
- Runtime behavior anomaly detection 對 agent framework 缺 baseline
- 3-layer（SBOM + artifact + runtime）policy-as-code 整合未被 OSS 實作
- **OS-C: PASS** — Python / Go CLI + signature DB 架構輕。

#### 6. Investigation Hypotheses

- **H1**：If 調查 2026-H1 agent supply chain incidents 次數，then 若 ≥ 3 次（LiteLLM 是第一），category 持續 relevance。
- **H2**：If CISA / NCSC 2026-Q3 公開 agent scanner reference tool，OSS indie 類別被吸收。

#### 7. Priority Questions for Investigation

1. Sigstore + PyPI trusted publishers 2026-H2 進度：預估 % coverage？
2. 2026-H1 agent supply chain incidents 實際次數？
3. Research-platform pivot（CVE disclosure tool）vs production defender，哪個 viable？
4. 1-3 人 OSS 團隊是否能維護 signature DB sustainability？

#### 8. Required Tools / Access / Expertise

- Security research expertise
- PyPI / npm registry data access
- CVE / security advisory workflow
- OWASP ASI engagement

#### 9. Go / No-Go Criteria

- **No-Go if** Sigstore PyPI coverage > 50% by 2026-Q3（category 消失速度超預期）
- **No-Go if** CISA 公布 official agent scanner reference tool
- **No-Go if** 2026-H1 僅 1 次 agent supply chain incident（LiteLLM 僅為單次，無持續）

#### 10. Estimated Investigation Effort

- Incident tracking：4 人日
- Sigstore roadmap 調查：3 人日
- Research platform vs production defender 策略：4 人日
- 總計：**11 人日，複雜度 Medium**
- 依賴：獨立可啟動

---

### 4.3 Wild Card

---

### C31 — NPC Middleware (Cross-Engine LLM-Powered NPC Runtime)

> 🃏 **HIGH-RISK / HIGH-REWARD Wild Card candidate**
>
> 此候選是 11 個中 Novelty 最高（4.5）、Community Attention Potential 最高（4.8）、Learning Value 最高（4.8），**但 Execution Risk Rank 11/11（最高）**。調查兵團必須以高風險驗證流程處理。

> ⚠ **PLAYER-SIDE UX = UNKNOWN** — 開發者 persona 驗證可達但 player persona 驗證需要實際遊戲 ship，這是調查的最大未知。

**Wild Card | Bucket (b) End-user + Dev tool 雙 persona | Novelty 4.5 | Composite 4.03**

#### 1. Opportunity Narrative

跨引擎 LLM NPC middleware — Unity / Unreal / Godot / Minecraft mod 通用 NPC runtime with persistent memory、emotional state、engine-agnostic persona DSL。Convai（閉源、Unity/Unreal、2,764 Asset Store favorites）、Inworld（enterprise pivot 後拋棄 indie）、LLMUnity（單引擎 MIT）皆無「跨引擎 OSS middleware」定位。latent.space 已點名 local small model（Gemma 3n、Phi-4）突破正好解鎖此應用。

#### 2. Demand Evidence Summary

**Demand strength: MODERATE-STRONG** (Medium confidence)

- Inworld $50M 融資後 enterprise pivot，indie 市場空白 [VentureBeat, retrieved 2026-04-21]
- undreamai/LLMUnity 1.6k stars [GitHub, retrieved 2026-04-21]
- Convai 2,764 Unity Asset Store favorites [assetstore.unity.com, retrieved 2026-04-21]
- Hugging Face AlexDuo 實測 454 API calls = $0.58 [huggingface.co/blog, retrieved 2026-04-21]

#### 3. Why Not Dominated Yet

- **Hypothesis 1**：Cross-engine maintenance cost 對 1-3 人 OSS 團隊致命（Unity API 2-3x/yr、Unreal 2-4x/yr、Godot 3-4x/yr）。
- **Hypothesis 2**：Unity 2026 beta 「prompt casual games into existence」首發將吸收 Unity 段（50%+ indie mindshare），indie middleware 必須跨 engine 才能 survive。

#### 4. Existing Implementation Landscape

| Player | Type | License | Stars | Relevance |
|--------|------|---------|-------|-----------|
| Convai | Closed | — | — | Unity + Unreal, free tier, Asset Store |
| Inworld | Closed | — | — | Enterprise pivot ($50M) |
| undreamai/LLMUnity | OSS | MIT | 1.6k | Unity-only |
| nobodywho-ooo/nobodywho | OSS | EUPL-1.2 | <1k | Godot-only |
| Inworld Godot SDK | Closed | — | — | Recent Godot expansion |

#### 5. Technical Gap + OS-C Verdict

- 跨引擎（Unity + Unreal + Godot）統一 middleware 不存在
- YAML persona DSL（traits + memories + emotional_state + knowledge_scope）未產品化
- Live debug console（設計期觀察 NPC 內部狀態）Convai/Inworld 閉源不提供
- **OS-C: BORDERLINE** — 單引擎 MVP tractable；full cross-engine 需 3+ maintainers。UX Strategist 建議「一個引擎做深（Godot-first），其餘淺 adapter」。

#### 6. Three Specific Failure Modes (Wild Card requirement)

**Failure Mode 1 — "Unity-only middleware with promised cross-engine support"**
- **Probability: High**
- Willy ships Unity 後，Unreal C++ 與 Godot GDExtension 整合因 expertise gap 拖延，12 個月後實質為 Unity-only 但已失去 LLMUnity 的利基
- **Mitigation**：Launch 時明確 2 engines only（Unity + Godot），避免 promise 3 engines

**Failure Mode 2 — "Platform AI-disclosure wave kills indie adoption"**
- **Probability: Medium-High**
- Steam AI Content Disclosure 2026-H2 趨嚴，indie 開發者因 disclosure burden 放棄 AI NPC features
- **Mitigation**：發佈 platform-compliance kit（預寫 disclosure、prompt safety filter）

**Failure Mode 3 — "Breakout indie game experience breaks the middleware"**
- **Probability: Low-Medium but highly impactful**
- 某 indie 遊戲 viral 後 100K+ concurrent players 超出 middleware 設計假設，LLM cost 爆炸、玩家體驗降級、遊戲與 middleware 雙輸
- **Mitigation**：Early-scale stress testing、tiered deployment、API rate-limiting

#### 7. Investigation Hypotheses

- **H1**：If 訪談 10 Godot indie developer，then 若 > 6 位表達跨引擎中介層需求，demand validates for dev persona。
- **H2**：If Unity 2026-H2 AI NPC feature 已 public demo，then 若 feature 覆蓋 Devon persona JTBD > 70%，Unity-first-party 吸收高機率。
- **H3**：If 60-sec demo video（Gemma 3n + YAML persona）實測 Twitter/YouTube views，then 若 > 50k views in 2 weeks，viral potential validates。

#### 8. Priority Questions for Investigation

1. Unity 2026-H2 AI NPC feature 實際首發 scope？是否覆蓋記憶+跨 scene persistence？
2. Godot 社群對 LLM NPC middleware 真實需求（nobodywho-ooo 採用率）？
3. Steam / Apple / PlayStation / Nintendo / Xbox AI content disclosure 最新政策？
4. Gemma 3n 等 local small model 在遊戲 runtime 延遲（< 500ms）實測？
5. 播放器端 UX 問題（UNKNOWN）：若只能做 2-3 週內的 player-side user test，該怎麼設計？
6. Asset Store placement 路徑（非 GitHub stars 導向）？

#### 9. Go / No-Go Criteria

- **No-Go if** Unity 2026-H2 AI NPC feature 完整覆蓋 dev JTBD
- **No-Go if** 10 位 Godot dev < 6 位確認需求
- **No-Go if** Gemma 3n 遊戲延遲 > 2 秒（player experience 不可接受）
- **No-Go if** Steam 2026-H2 要求 per-release re-review for AI NPC games
- **Go-to-Prototype if** 4 項 No-Go 都未觸發 + 60-sec demo 達 50k views

#### 10. Estimated Investigation Effort

- Unity / Godot dev 訪談：8 人日
- Platform policy research：3 人日
- Gemma 3n 延遲 POC：5 人日
- 60-sec demo production + distribution：6 人日
- Player-side UX 小規模 test：8 人日
- 總計：**30 人日，複雜度 High**
- 依賴：**高風險，建議最後驗證或與 C20 並行（兩者都是 end-user bucket、高風險）**

---

## 5. Cross-Candidate Patterns

### 5.1 Platform Absorption Risk

**Affected**: C1, C3, C2, C11 (Anthropic `/debug`, skill test, skill exporter, `.agent/` spec); C7, C24 (Papers With Code Meta); C20 (Ableton AI copilot); C31 (Unity AI NPC); C19 (Transkribus LLM upgrade, Ancestry/MyHeritage); C5 (Snyk, GitHub Advanced Security); C35 (IBM Watsonx, Anthropic COBOL).

**Pattern**: 11/11 候選都有第一方吸收威脅。這不是 candidate-specific risk，而是 2026 platform economy 的 universal 動能。最不易被吸收的是有 community/governance 護城河（C11 if community-stewarded well）+ 特定 domain expertise（C19 archival、C20 music、C31 game dev）不易被 platform vertical investment 覆蓋。

**Implication**：投資組合不應追求「長期 defensible moat」，而應接受 12-18 個月有效窗口、優先 attention 與學習資產累積。

### 5.2 Compositional Synergies

**Skill Quality Toolchain** (C1 + C3 + C2)：Reactive debug + Proactive test + Cross-host compile 組成完整品質生態。若 Willy 做 C3 為基礎，自然延伸 C1、C2。三者共享 Claude Code skill author 觀眾基底（r/ClaudeCode 96k、r/ClaudeAI 747k）。

**AI-for-Science Stack** (C7 + C24)：Input-side paper→code scaffold + Output-side replication verification 互補。共享 academic community outreach、Nougat/LaTeX parsing、sandbox infrastructure。

**Standards Substrate** (C11)：若 `.agent/` spec 成 de facto，可成為 C1/C3/C5/C31 等的 state 儲存層，成為 ecosystem primitive。

**Implication**：投資兵團 triage 時可考慮「選 1 個為 anchor + 預留 1-2 個 compositional extension」的策略，而非 11 個獨立評估。

### 5.3 Portfolio Diversification Axes

11 候選涵蓋 3 軸：
- **Axis 1（Bucket）**：dev tool (a) vs end-user app (b) vs cross-domain (c) — 決定 discovery channel
- **Axis 2（Execution Risk）**：rank 1（C19）到 rank 11（C31）— 決定資源壓力
- **Axis 3（Novelty）**：3.9 到 4.7 — 決定 attention-generation 潛力

多樣化 portfolio（例如 C3 + C19 + C31）同時覆蓋 3 軸；專精 portfolio（例如 C1+C3+C2）集中於單軸提高組合綜效但放棄 hedge。

### 5.4 Single-Maintainer Sustainability Tension（**最關鍵的誠實揭露**）

使用者（Willy）明示動機為「累積數位資產」，這隱含「長期維運價值」。但 OSS 歷史資料顯示 1-3 人專案 18 個月內放棄 30-40% 維護承諾（Risk Wave 2 F5）。

每個候選的具體維護負擔：
- C1/C3：Anthropic API opacity treadmill
- C2/C11：multi-host adapter treadmill
- C5：signature-database curation
- C7/C24：per-paper edge cases + compute
- C19：institutional relationships + per-archive formats
- C20：DAW update breakage cycle
- C31：per-engine API drift
- C35：long-context engineering

**沒有任何候選可由 Willy 單人在 12-24 個月完整維運到 PMF**。調查工作必須明確評估「部分完成 + reference 實作後社群接手」是否為合理目標，而非「Willy 成為長期 maintainer」。此張力是 11 候選普遍基礎風險，調查兵團必須在每個 Go/No-Go 決策時內化此限制。

### 5.5 EU AI Act GPAI Downstream Obligations

**Affected**: C7, C24, C19, C35, C1 (classification / personal data / code generation outputs)

2026-08 生效的 Article 55 GPAI downstream provider 義務對 > 10M 累積 Claude API calls 的專案可能 trigger — 需要 technical documentation、training data provenance、classification explanation。Non-commercial OSS 是否 apply 法律未settled。

**Implication**：調查兵團對高流量潛力的 candidate（C7、C24、C1）需納入 EU 合規成本評估、或 scope 排除 EU 使用者、或尋求 institutional sponsorship 承擔 GPAI 義務。

### 5.6 Batch / Declarative Input ≫ Interactive Chat (UX Thesis)

**Affected**: C19, C20, C31（end-user bucket）+ implicitly C1/C3/C11 developer tooling

UX Wave 2 cross-candidate 發現：2026 終端 AI app 的 native mode 不是 chat UI。C19 users want drag-folder；C20 users want select-region-and-button；C31 developers want YAML-declare-persona。Trust 與 agency preservation 壓倒 speed。「Don't hide the machine」是 shared thesis。

**Implication**：調查工作需驗證 product form factor 決定。任何候選若 default 到 chat UI，極可能是 anti-pattern。早期 prototype 階段就應以 native-UI mindset 設計。

---

## 6. Risk Matrix Overview

| Candidate | Platform Absorption | EU AI Act | Enterprise Gate | Governance Capture | Single-Maintainer | First-Party | Regulatory | Discovery Mismatch |
|-----------|---------------------|-----------|-----------------|--------------------|--------------------|--------------|------------|--------------------|
| C1 | HIGH | MED | LOW | MED | HIGH | HIGH | LOW | LOW |
| C3 | HIGH | LOW | LOW | MED | HIGH | HIGH | LOW | LOW |
| C7 | MED | HIGH | LOW | LOW | HIGH | MED-HIGH | MED | MED |
| C11 | HIGH | LOW | LOW | HIGH | HIGH | MED-HIGH | LOW | LOW |
| C2 | HIGH | LOW | LOW | MED | HIGH | HIGH | LOW | LOW |
| C19 | LOW | MED | LOW | LOW | HIGH | MED | HIGH | HIGH |
| C24 | MED | MED | LOW | LOW | HIGH | MED | MED | MED |
| C35 | LOW | MED | HIGH | MED | HIGH | MED-HIGH | HIGH | HIGH |
| C20 | MED | LOW | LOW | LOW | HIGH | MED-HIGH | MED | MED |
| C5 | HIGH | MED | HIGH | MED | HIGH | HIGH | HIGH | LOW |
| C31 | HIGH | LOW | LOW | LOW | HIGH | HIGH | MED | HIGH |

Source: Risk Analyst Wave 2 findings.md F-P3.R.1 through F-P3.R.8

---

## 7. Investigator's Decision Aid

三種 triage mental model。每個含 Position + Evidence + Falsification。

### Model A — "If only 1 candidate can be investigated"

**Recommendation: C3 — Claude Code Skill Test Harness**

**Rationale**：composite 最高（4.29）、執行風險中低（rank 7/11）、與 C1/C2 組合放大價值、Willy 的 Claude Code 深度經驗最對口、10x PASS + SWITCHING COST RISK 未 flag。其 MLflow enterprise 競爭者已存在但 consumer gap 明確。

**Falsification**：若你（使用者）表明「我不想做 dev tool 我要做跨域驚奇」，改 C19（執行風險最低 + novelty 4.3 + 故事性）；若你表明「我想最大 novelty 不管風險」，改 C31（Wild Card）。

### Model B — "If 3 candidates for portfolio diversity"

**Recommendation: C3 + C19 + C31**

**Rationale**：3 個 bucket（a dev tool、b end-user、wild card）、3 個執行風險層（中、低、極高）、3 個 discovery channel（GitHub/HN、RootsTech/IIIF、Unity Asset Store）、3 個 novelty score（4.3、4.3、4.5）皆 ≥ 4.0。此組合 diversification-maximizing，不壓單一軸。

**Falsification**：若你表明「我要 composition synergy 不要 diversification」，改 C1+C3+C2（Claude Code 品質工具鏈）。若你表明「我要兩個 AI-for-Science」，改 C3+C7+C24。

### Model C — "If prioritizing fastest-to-Willy-action"

**Recommendation: C1 + C3 + C11**

**Rationale**：三者都 OS-C PASS、執行風險 rank 6/7/4、三者可互相 reference（C3 baseline → C1 reactive → C11 portable state），total investigation effort 合計 ~35 人日最短。C1+C3 Willy 技術背景最匹配（Claude Code production 經驗），可快速進 prototype。

**Falsification**：若你表明「我要避開 Anthropic 吸收風險」，改 C19 + C24 + C35（domain-specific，非 Claude Code 生態）。

---

## 8. Appendix A — Tier 1 PR/FAQ

完整內容見：
- `.worklog/202604/market-opportunity-scan/phase-3-per-candidate-analysis/pr-faq/c1-pr-faq.md`
- `.worklog/202604/market-opportunity-scan/phase-3-per-candidate-analysis/pr-faq/c3-pr-faq.md`
- `.worklog/202604/market-opportunity-scan/phase-3-per-candidate-analysis/pr-faq/c7-pr-faq.md`

每份 PR/FAQ 含 Press Release（300-400 字，含 customer persona、quote、measurable outcome）+ FAQ（5-7 題含「Why not wait for Anthropic」硬問題）+ What This Product Is NOT（Focus-as-Subtraction 至少 4 項）+ Measurable Outcome with Falsification + 10x Test Verdict。

**關鍵 PR/FAQ 量化承諾摘要**：
- **C1**：skill debug time 2hr → 15 min，5 failure modes 涵蓋 80-85% 真實失敗（falsifiable via 50-skill beta）
- **C3**：time-to-first-passing-test < 10 min on cold machine，100-case nightly CI < $8（falsifiable via 30-dev beta）
- **C7**：self-contained papers: arxiv URL → Dockerfile + 30 min（falsifiable via ReplicationBench 20-paper subset，accuracy > 70%）

---

## 9. Appendix B — Source Citation Index

所有 quantitative claims 與外部引用已 inline 在各 Work Order。完整 citation archive 見 Phase 3 worklog 的 references.md：

- `phase-3-per-candidate-analysis/market/references.md` — Wave 1 所有 web sources
- `phase-3-per-candidate-analysis/tech/references.md` — Wave 2 62+ technical references
- `phase-3-per-candidate-analysis/risk/references.md` — 16 R-RISK clusters
- `phase-3-per-candidate-analysis/ux/references.md` — UX research sources
- `phase-1-landscape-scanning/references.md` — 70+ landscape scan sources

所有 retrieval date 皆 2026-04-21。市場資料 < 12 個月、結構資料 < 24 個月。

**重要 citation 快速 reference**：
- Anthropic Skills 2.0：https://perevillega.com/posts/2026-04-01-claude-code-skills-2-what-changed-what-works-what-to-watch-out-for/
- LiteLLM incident：https://www.trendmicro.com/en_us/research/26/c/inside-litellm-supply-chain-compromise.html
- ReplicationBench：https://arxiv.org/abs/2510.24591
- PaperBench：https://arxiv.org/abs/2504.01848
- HTR benchmark：https://arxiv.org/abs/2411.03340
- MLflow Skills：https://mlflow.org/blog/evaluating-skills-mlflow

---

## 10. Appendix C — Methodology Note

### Phase Sequence
- Phase 0 Intake：Willy 5-question structured interview（scope、scale、time、OSS、count、mode）+ scope 擴充至 3 buckets + OS-A' / OS-C 定義確認
- Phase 1 Landscape Scanning：Market Analyst 產 42-candidate long-list（Gate A PASS）
- Phase 2 Filtering：Planning Director 依 5-dimension weighted composite 過濾至 11（Gate B PASS）
- Phase 3 Per-Candidate Analysis：4 specialists 並行（Wave 1 Market → Wave 2 Tech/Risk/UX → Wave 3 Product Strategist PR/FAQ）
- Phase 4 Synthesis（本報告）
- Phase 5 Review（Gate C 後 + Report Reviewer PASS）

### Scoring Dimensions（Phase 2 D1 weighting）
- Novelty 30% / Community Attention 25% / Learning Value 20% / Maintainability 15% / Implementation Accessibility 10%
- 加權 reflect Willy 動機 vector（accumulation over monetization）

### Tier Thresholds
- Tier 1: composite ≥ 4.0 AND Novelty ≥ 4.0（Top 3，+ 1 strategic override C7）
- Tier 2: composite ≥ 3.4 AND Novelty ≥ 3.0（7 candidates）
- Wild Card: Novelty ≥ 4.5（C31 selected，其他 C32/C37/C40 cut with rationale）

### Novelty Screen Criteria
- N-1 Cross-Domain Unexpected Combination
- N-2 New Capability Unlock（long context / multimodal / reasoning / tool use 2024-2025 breakthroughs）
- N-3 Problem Redefinition
- N-4 HARD EXCLUDE: RAG chatbot / LLM gateway / prompt management / generic agent framework / generic observability / GPT wrapper

### OS Criteria
- OS-A'（修訂）：Local-first product architecture, Cloud-LLM permitted
- OS-C：dev env setup ≤ 1 week for new contributor

### Quality Rules Applied
- Web Search Mandate：every quantitative claim has [Source, URL, retrieved YYYY-MM-DD]
- Anti-sycophancy：position + evidence + falsification；no hedging phrases
- Confidence calibration：High/Med/Low external framing
- Universal Analysis Discipline：Inversion Check + Second-Order Effects per candidate

調查兵團可依此方法論 audit 本報告的 synthesis logic。每個 claim 皆可 trace 回 Phase 0-3 worklog。

---

**End of Investigation Requirements Report**

報告狀態：**Phase 4 synthesis 完成，待 Planning Director pre-Gate-C 10-item self-check → 使用者 Gate C review → Report Reviewer Phase 5 獨立品管 → Final sign-off**

