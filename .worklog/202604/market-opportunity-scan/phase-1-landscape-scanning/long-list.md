# Phase 1 Landscape Scanning — 候選長清單 (Long-List)

---

## 文件元資料 (Document Metadata)

- **Confidence Level**: Medium — Long-list stage captures exploration breadth; per-candidate confidence varies and is tagged individually. Evidence: 40+ distinct sources cited (see references.md).
- **Falsification Condition**: This long-list is wrong if Phase 2 filtering cannot produce at least 11 candidates meeting the Top 3 / 7 / 1 Wild Card criteria (Novelty >= 3, demand signal verifiable, OS-A' compatible, scope-appropriate).
- **Data Sources**: See `references.md`. All source citations carry retrieval date 2026-04-21.
- **Framework Variant Confirmation**: Custom 5-phase Opportunity Scanning pipeline per Phase 0 D1. Classification: Software/Service hybrid, Growth market stage, New idea scenario. Scanning parameters per Phase 0 D2.

**Total candidate count**: 42
**Bucket distribution**: Bucket (a) = 18, Bucket (b) = 14, Bucket (c) = 10
**Wild Card-eligible**: 4 candidates (C31, C32, C37, C40) flagged for Phase 2 Wild Card selection

---

## Bucket (a) — Developer Tools + Claude Code Ecosystem (18 候選)

### C1. Claude Code Skill Debugger & Trigger Analyzer

**一句定義**: 針對 Claude Code skills 的除錯器 — 當 skill 沒有被 auto-triggered 時回放 prompt + skill description + model reasoning,告訴作者 skill 為什麼沒被啟動。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (使用 long-context + reasoning 做 meta 分析), N-3 (把 skill 作者困擾從「黑箱猜測」重新定義為「可觀測問題」)
- **Sources**:
  - [Claude Code Docs — Skills](https://code.claude.com/docs/en/skills) retrieved 2026-04-21
  - [Composio — Top 10 Claude Code Skills](https://composio.dev/content/top-claude-skills) retrieved 2026-04-21
  - [kissmyskills.com Claude Skills Guide](https://kissmyskills.com/blogs/news/claude-skills-marketplace-complete-guide) retrieved 2026-04-21
- **Demand Signal**: r/ClaudeAI / r/ClaudeCode 重複討論「我的 skill 為什麼不被觸發」(findings F1 + F3);skill marketplace 2026/03 已到 101 plugins 但沒有任何 skill 把自己定位為 debug meta-tool。
- **Existing-Implementation Note**: no known mature attempt. Some skills include "system prompt inspector" feature but not targeted skill triggering diagnostics.
- **Preliminary Novelty Score**: 4.2 — Meta-tooling 是生態系成熟的必然需求,攻擊點清晰但未見產品。

---

### C2. Cross-Agent Skill Compiler (Claude / Codex / Cursor / Gemini → one source)

**一句定義**: 單一 SKILL.md 源碼加工出 Claude Code / Codex CLI / Cursor rules / Gemini instructions 各 host 的最佳化版本,處理各 host 的 trigger 敏感度差異。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (利用 host-specific reasoning patterns knowledge), N-3 (把「手動 porting」變成「單一 source 多編譯 target」)
- **Sources**:
  - [skills.sh Vercel launch](https://skills.sh) retrieved 2026-04-21 — 19 agents supported
  - [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) retrieved 2026-04-21 — 232+ skills manually ported
  - [Anthropic Dec 2025 SKILL.md spec](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) retrieved 2026-04-21
- **Demand Signal**: OpenAI adopted SKILL.md standard December 2025 for Codex CLI/ChatGPT. alirezarezvani repo manually maintains 9 host versions — strong pain signal.
- **Existing-Implementation Note**: early-stage attempts — skills.sh supports publishing but not compilation; no tool automates the translation.
- **Preliminary Novelty Score**: 4.0 — Clear gap, clear users, tractable scope.

---

### C3. Claude Code Skill Test Harness (unit/integration for skills)

**一句定義**: 為 skill 提供 "given this user prompt, assert skill triggers and produces output matching this regex/schema" 的測試框架,類似 Jest for skills。

- **Bucket**: (a)
- **Novelty Tags**: N-3 (把 prompt 工程從「手動試錯」重新定義為「測試驅動開發」)
- **Sources**:
  - [Claude Code Docs — Skills](https://code.claude.com/docs/en/skills) retrieved 2026-04-21
  - [firecrawl.dev Best Claude Code Skills 2026](https://www.firecrawl.dev/blog/best-claude-code-skills) retrieved 2026-04-21
  - [alexop.dev Claude Code full stack](https://alexop.dev/posts/understanding-claude-code-full-stack/) retrieved 2026-04-21
- **Demand Signal**: Skills marketplace has 101+ plugins with no formal review process ("quality varies" — kissmyskills article). Skill publishers need reliability verification.
- **Existing-Implementation Note**: no known attempt — search returns zero results for "claude skill unit test" / "skill regression test framework."
- **Preliminary Novelty Score**: 4.3 — Emergent category with no incumbent.

---

### C4. Parallel Git-Worktree Agent Orchestrator (conflict-aware)

**一句定義**: 執行 N 個 Claude Code agent 於 N 個 git worktrees 同時寫代碼,自動偵測 worktree 之間的檔案衝突並用中央協調 agent 解決。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (利用 frontier model reasoning 做衝突協調), N-3 (重新定義 "multi-agent coding" 從「共用一個 repo」到「worktree isolation + merge agent」)
- **Sources**:
  - [vibecoding.app — Agentmaxxing 2026](https://vibecoding.app/blog/agentmaxxing) retrieved 2026-04-21
  - [termdock — Git Worktree Conflicts with Multiple AI Agents](https://www.termdock.com/en/blog/git-worktree-conflicts-ai-agents) retrieved 2026-04-21
  - [blog.appxlab.io multi-agent git worktrees](https://blog.appxlab.io/2026/03/31/multi-agent-ai-coding-workflow-git-worktrees/) retrieved 2026-04-21
- **Demand Signal**: cmux, NTM, AMUX are thin scripts. Shipyard raised funding on this exact wedge. HN discussion repeatedly references the pain.
- **Existing-Implementation Note**: early-stage — Shipyard commercial, cmux/NTM thin scripts. No dominant open player.
- **Preliminary Novelty Score**: 3.8 — Category active but has open OSS space.

---

### C5. Agent Supply Chain Defense Scanner (post-LiteLLM)

**一句定義**: 掃描 LLM app 的 Python / npm dependency tree 專門偵測 model-tool-chain 攻擊,並對 agent 在執行時的 tool invocation pattern 做 anomaly detection。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (新攻擊面未被傳統 SAST 覆蓋), N-3 (把 SCA 從「dependency snapshot」擴展到「agent runtime behavior」)
- **Sources**:
  - [Trend Micro — Inside LiteLLM Supply Chain Compromise](https://www.trendmicro.com/en_us/research/26/c/inside-litellm-supply-chain-compromise.html) retrieved 2026-04-21
  - [InfoQ — PyPI Supply Chain Attack](https://www.infoq.com/news/2026/03/litellm-supply-chain-attack/) retrieved 2026-04-21
  - [HeroDevs — LiteLLM Supply Chain](https://www.herodevs.com/blog-posts/the-litellm-supply-chain-attack-what-happened-why-it-matters-and-what-to-do-next) retrieved 2026-04-21
- **Demand Signal**: March 2026 LiteLLM breach = 300GB secrets stolen. OWASP Top 10 for Agentic Applications 2026 released 2025/12.
- **Existing-Implementation Note**: no known OSS tool specifically targeting agent supply chain. Traditional SCA tools (Trivy, KICS) themselves compromised.
- **Preliminary Novelty Score**: 4.1 — Timely, high-stakes, defensible wedge.

---

### C6. "Ambient" Literature Rabbit-Hole Agent for IDE

**一句定義**: 背景常駐 agent,觀察你在 Claude Code / Cursor 裡引用的論文 / 程式庫,自動下載原文、追引用鏈、列出你應該讀但沒讀的關聯論文。

- **Bucket**: (a)
- **Novelty Tags**: N-1 (LLM × 學術文獻追蹤結合 IDE 情境), N-2 (long-context + tool use)
- **Sources**:
  - [latent.space AI for Science 2026](https://www.latent.space/p/science) retrieved 2026-04-21
  - [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) retrieved 2026-04-21
  - [Orchestra-Research/AI-research-SKILLs](https://github.com/Orchestra-Research/AI-research-SKILLs) retrieved 2026-04-21
- **Demand Signal**: swyx identified AI for Science as 2026 category. K-Dense and Orchestra are researcher-focused but not "ambient observer" style.
- **Existing-Implementation Note**: no known attempt of "ambient literature agent." Zotero, Papers, and Readwise lack LLM integration at this level.
- **Preliminary Novelty Score**: 3.9 — Cross-domain with clear user need.

---

### C7. Scientific Paper Replication Agent (open ReplicationBench tooling)

**一句定義**: 給定 arxiv paper + repo URL,agent 自動嘗試重現 paper 的關鍵實驗結果,標記 reproduction gap,產出可簽名的 replication report。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (frontier reasoning + 長時間 tool use), N-3 (把「信任論文」從 peer-review 延伸到「agent-signed replication」)
- **Sources**:
  - [arXiv 2510.24591 — ReplicationBench](https://arxiv.org/abs/2510.24591) retrieved 2026-04-21
  - [OpenReview PaperBench](https://openreview.net/forum?id=xF5PuTLPbn) retrieved 2026-04-21
  - [AgentLaboratory](https://agentlaboratory.github.io/) retrieved 2026-04-21
- **Demand Signal**: ReplicationBench best frontier model < 20% — huge room for product. 2024 reproducibility crisis widely cited.
- **Existing-Implementation Note**: academic only — AgentLaboratory, SakanaAI AI-Scientist-v2 are research tools, not replication-focused products.
- **Preliminary Novelty Score**: 4.4 — Timely + N-2 + N-3; genuine frontier work.

---

### C8. Claude Code Skill Performance Profiler

**一句定義**: 自動量測某個 skill 在 1,000 個 sample prompts 下的觸發率、token 耗用、正確率,產生 "skill performance card" 類似 npm package health score。

- **Bucket**: (a)
- **Novelty Tags**: N-3 (把 skill 品質從主觀評論轉為量化指標)
- **Sources**:
  - [skillsmp.com — Agent Skills Marketplace](https://skillsmp.com) retrieved 2026-04-21
  - [kissmyskills.com Claude Skills Guide](https://kissmyskills.com/blogs/news/claude-skills-marketplace-complete-guide) retrieved 2026-04-21
  - [firecrawl.dev Best Claude Code Skills](https://www.firecrawl.dev/blog/best-claude-code-skills) retrieved 2026-04-21
- **Demand Signal**: 101+ plugins in official marketplace, "no formal review process, quality varies." Demand for trust signals.
- **Existing-Implementation Note**: no known attempt. skills.sh has leaderboard but no quantitative benchmarks.
- **Preliminary Novelty Score**: 3.6 — Solid incremental innovation, moderate novelty.

---

### C9. Multi-Agent Code Review Choreography (adversarial review)

**一句定義**: 對一個 PR 同時派三個 agent 扮演 security / maintainability / UX 三個角度互相辯論,輸出帶引用依據的合併意見。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (multi-agent + adversarial reasoning), N-3 (把 code review 從「單視角」變成「辯論式 consensus」)
- **Sources**:
  - [augmentcode 10 open source AI code review 2026](https://www.augmentcode.com/tools/open-source-ai-code-review-tools-worth-trying) retrieved 2026-04-21
  - [kodustech/kodus-ai](https://github.com/kodustech/kodus-ai) retrieved 2026-04-21
  - [vercel-labs/openreview](https://github.com/vercel-labs/openreview) retrieved 2026-04-21
- **Demand Signal**: PR-Agent 10.5k stars, Tabby 33k stars, but all are single-perspective reviewers. Adversarial approach not productized.
- **Existing-Implementation Note**: early-stage academic; Kodus/OpenReview closer but single-pass.
- **Preliminary Novelty Score**: 3.5 — Moderate; competes with saturated category but has differentiation.

---

### C10. CLI "Pairing Partner" — Voice-First Claude Code Companion

**一句定義**: 本地 Whisper + Claude Code,把 terminal 變成真正的 voice-driven pairing partner,支援「暫停」「回到上一步」「對比兩個版本」等會話化 navigation。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (real-time ASR + long-context state tracking), N-1 (coding 與 voice UI 結合在本地架構)
- **Sources**:
  - [OpenWhispr](https://github.com/OpenWhispr/openwhispr) retrieved 2026-04-21
  - [WhisperLive](https://github.com/collabora/WhisperLive) retrieved 2026-04-21
  - [Wispr Flow mentioned in Agentmaxxing](https://vibecoding.app/blog/agentmaxxing) retrieved 2026-04-21
- **Demand Signal**: Wispr Flow commercial closed. OpenWhispr is dictation-only. Gap: "continuous pairing" UX layer missing.
- **Existing-Implementation Note**: early-stage — Wispr commercial, OpenWhispr dictation only, no combined product.
- **Preliminary Novelty Score**: 3.7 — Plausible cross of two OSS primitives.

---

### C11. "Portable Agent Folder" Standard + Reference Implementation

**一句定義**: 單一 `.agent/` folder(memory + skills + protocols)隨身攜帶,插入 Claude Code / Cursor / Codex / Windsurf 自動適配並帶著狀態跨工具遷移。

- **Bucket**: (a)
- **Novelty Tags**: N-3 (把 agent 設定從「host-locked」重新定義為「portable」)
- **Sources**:
  - [latent.space Top Local Models April 2026](https://www.latent.space/p/ainews-top-local-models-list-april) retrieved 2026-04-21
  - [skills.sh](https://skills.sh) retrieved 2026-04-21
  - [bradAGI/awesome-cli-coding-agents](https://github.com/bradAGI/awesome-cli-coding-agents) retrieved 2026-04-21
- **Demand Signal**: latent.space explicitly mentions "portable `.agent/` folder" as emerging pattern. User migration pain is chronic.
- **Existing-Implementation Note**: no standard — ad-hoc dotfiles repos, no conformance tool.
- **Preliminary Novelty Score**: 3.9 — Standard-creation opportunity, often under-commercialized but high attention.

---

### C12. OpenTelemetry-Native Agent Skill Trace Viewer

**一句定義**: 針對 OpenLLMetry 傳出來的 agent + skill 級別 trace,提供 Jaeger 等級的 waterfall UI + AI-assisted 「why did skill X fail」分析。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (OTel GenAI semantic convention 2026 Q1 GA 後新可能)
- **Sources**:
  - [OpenTelemetry — AI Agent Observability](https://opentelemetry.io/blog/2025/ai-agent-observability/) retrieved 2026-04-21
  - [openllmetry](https://github.com/traceloop/openllmetry) retrieved 2026-04-21
  - [Red Hat Dev — distributed tracing agentic workflows](https://developers.redhat.com/articles/2026/04/06/distributed-tracing-agentic-workflows-opentelemetry) retrieved 2026-04-21
- **Demand Signal**: GenAI semantic conventions stable Q1 2026. OpenLLMetry has traces but no agent-skill specific UI.
- **Existing-Implementation Note**: one player exists — OpenLLMetry + Jaeger but no skill-aware visualizer. Commercial Langfuse/Arize offer similar but closed.
- **Preliminary Novelty Score**: 3.4 — Adjacent to generic observability (N-4 risk) but saved by skill-specific angle.

---

### C13. "CommitLens" — LLM-Native Semantic Git History Browser

**一句定義**: 把 git log 重新解讀成「這個 commit 的意圖、影響的 feature、對應的 JIRA 票、替作者寫的 one-sentence narrative」,讓新人 onboarding 看到可理解的歷史。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (long-context reading of entire history), N-3 (redefines "git log" from diff list to narrative)
- **Sources**:
  - [bytebytego Top AI GitHub 2026](https://blog.bytebytego.com/p/top-ai-github-repositories-in-2026) retrieved 2026-04-21
  - [Claude Code Commands Cheat Sheet 2026](https://www.scriptbyai.com/claude-code-commands-cheat-sheet/) retrieved 2026-04-21
  - [Graphite — AI code merge conflict](https://www.graphite.com/guides/ai-code-merge-conflict-resolution) retrieved 2026-04-21
- **Demand Signal**: Claude Code `/team-onboarding` command released April 2026 — strong signal for onboarding agent ecosystem.
- **Existing-Implementation Note**: early-stage — Graphite has related features but closed-source SaaS; no OSS equivalent.
- **Preliminary Novelty Score**: 3.6.

---

### C14. "SkillRegistry CI" — GitOps-Style Skill Marketplace Backend

**一句定義**: 自架 skill marketplace 後端 — 負責 version pinning / rollback / dependency DAG / org-scoped governance,類似 Artifactory 給企業自管 agent skills。

- **Bucket**: (a)
- **Novelty Tags**: N-3 (企業 AI 治理的新敘事點)
- **Sources**:
  - [kissmyskills — Claude Skills Marketplace guide](https://kissmyskills.com/blogs/news/claude-skills-marketplace-complete-guide) retrieved 2026-04-21
  - [Cloudsmith — 2026 Software Supply Chain](https://cloudsmith.com/blog/the-2026-guide-to-software-supply-chain-security-from-static-sboms-to-agentic-governance) retrieved 2026-04-21
  - [liteLLM Claude Code Plugin Marketplace](https://docs.litellm.ai/docs/tutorials/claude_code_plugin_marketplace) retrieved 2026-04-21
- **Demand Signal**: Enterprise teams in findskill.ai Claude Cowork guide asking about governance.
- **Existing-Implementation Note**: no OSS — all offerings (Anthropic, skills.sh, skillsmp) are centralized platforms.
- **Preliminary Novelty Score**: 3.3 — Enterprise-feeling. Lower attention score but high learning value.

---

### C15. Agentic Flaky-Test Eliminator

**一句定義**: 在 CI 裡常駐 agent,對每個 flaky test 做 100 次重跑 + heap / state / network replay,自動產生「這個測試為什麼 flaky」的結構化報告 + 建議修法。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (long-context + multi-trial reasoning), N-3 (把 flaky 從「偶發 noise」重新定義為「可診斷」)
- **Sources**:
  - [bytebytego Top AI GitHub 2026](https://blog.bytebytego.com/p/top-ai-github-repositories-in-2026) retrieved 2026-04-21
  - [ashr monitoring YC W26](https://www.extruct.ai/data-room/ycombinator-companies-w26/) retrieved 2026-04-21
  - [augmentcode — AI code review](https://www.augmentcode.com/tools/open-source-ai-code-review-tools-worth-trying) retrieved 2026-04-21
- **Demand Signal**: Flaky test pain universal. ashr (YC W26) in adjacent category. No OSS leader.
- **Existing-Implementation Note**: no known attempt.
- **Preliminary Novelty Score**: 3.8 — Clear problem, novel solution approach.

---

### C16. Local-First MCP Server for Personal File Ecosystem

**一句定義**: 把使用者本機的 iCloud / Google Drive / Notion export / Obsidian vault / 郵件封存通通暴露給 Claude/ChatGPT 作 MCP tool,但資料不離開機器。

- **Bucket**: (a)
- **Novelty Tags**: N-3 (個人資料 sovereignty + agent 能力結合)
- **Sources**:
  - [tolkonepiu/best-of-mcp-servers](https://github.com/tolkonepiu/best-of-mcp-servers) retrieved 2026-04-21
  - [Intuz — Best MCP Servers 2026](https://www.intuz.com/blog/best-mcp-servers) retrieved 2026-04-21
  - [jaw9c/awesome-remote-mcp-servers](https://github.com/jaw9c/awesome-remote-mcp-servers) retrieved 2026-04-21
- **Demand Signal**: All major MCP servers are SaaS-side (GitHub, Notion, Slack). Local-personal gap is consistently raised on r/LocalLLaMA.
- **Existing-Implementation Note**: early-stage — individual MCP servers exist for file-system and SQLite; no unified "my personal data" MCP bundle.
- **Preliminary Novelty Score**: 3.5 — Incremental but meaningful composition.

---

### C17. Claude Code Skill Marketplace Analytics Platform

**一句定義**: 給 skill 作者看「誰在用我的 skill、在什麼 prompt 下、成功率如何、哪些 edge case 失敗」,類似 npm-stat + amplitude 組合。

- **Bucket**: (a)
- **Novelty Tags**: N-3 (把 skill creator UX 從盲發改成資料驅動迭代)
- **Sources**:
  - [kissmyskills — Claude Skills Marketplace](https://kissmyskills.com/blogs/news/claude-skills-marketplace-complete-guide) retrieved 2026-04-21
  - [skillsmp.com](https://skillsmp.com) retrieved 2026-04-21
  - [skillsllm.com](https://skillsllm.com) retrieved 2026-04-21
- **Demand Signal**: Marketplaces list install counts only. Skill authors report zero visibility into usage patterns (r/ClaudeAI threads).
- **Existing-Implementation Note**: no known product targeting this.
- **Preliminary Novelty Score**: 3.4.

---

### C18. "Time-Travel Debugger" for Agent Execution

**一句定義**: 記錄 agent 每一步的 state / context / tool call 到 append-only log,開發者可以「pause at step 34, change env var, replay from step 30」debug agent 行為。

- **Bucket**: (a)
- **Novelty Tags**: N-2 (state snapshot + determinism hacks), N-3 (agent debugging paradigm shift)
- **Sources**:
  - [Sentrial YC W26](https://www.extruct.ai/research/ycw26/) retrieved 2026-04-21
  - [openllmetry](https://github.com/traceloop/openllmetry) retrieved 2026-04-21
  - [openobserve.ai llm observability tools](https://openobserve.ai/blog/llm-observability-tools/) retrieved 2026-04-21
- **Demand Signal**: Sentrial (YC W26) "Datadog for agent reliability" raised on this exact wedge. OSS gap.
- **Existing-Implementation Note**: Sentrial commercial; no OSS equivalent.
- **Preliminary Novelty Score**: 4.0 — Meta-tool with clear user need.

---

## Bucket (b) — End-User AI Application Software (14 候選)

### C19. "Archivist" — Historical Handwriting & Archive Transcription Suite

**一句定義**: 本地桌面應用給歷史學家 / 家族史研究者 / 檔案館志工,輸入一疊舊信件 / 日記 / 教會紀錄影像,multimodal LLM 逐頁轉錄、命名實體識別、年代校正,輸出帶腳注 Markdown。

- **Bucket**: (b)
- **Novelty Tags**: N-1 (LLM × 檔案學結合桌面應用), N-2 (multimodal vision 2024-2025 突破), N-3 (重新定義 archivist 工具鏈)
- **Sources**:
  - [arXiv 2411.03340 — Unlocking the Archives](https://arxiv.org/abs/2411.03340) retrieved 2026-04-21
  - [arXiv 2410.24034 — Handwriting Recognition Multimodal LLM](https://arxiv.org/abs/2410.24034) retrieved 2026-04-21
  - [Photes.io — OCR Technology 2026](https://photes.io/blog/posts/ocr-research-trend) retrieved 2026-04-21
- **Demand Signal**: LLM 已達 1.8% CER 接近 human;Transcription Pearl 是 OSS 但限定批次命令列;教會、家族、小型地方檔案館是長期 underserved 市場。
- **Existing-Implementation Note**: early-stage attempt (Transcription Pearl); no desktop app targets archivists/genealogists specifically.
- **Preliminary Novelty Score**: 4.3 — High novelty cross-domain, clear user population.

---

### C20. "Composer Copilot" — DAW-Integrated Agentic Music Assistant (MIDI + audio)

**一句定義**: 本地 VST / AU 插件 + OSS LLM agent,在你寫 MIDI 時主動建議:「這段和弦走向在 3 種 style 裡各會怎麼發展」、「第二段 bridge 的典型編曲是什麼」,並即時寫出 MIDI / stem 讓你試聽。

- **Bucket**: (b)
- **Novelty Tags**: N-1 (LLM × 音樂理論 × DAW 整合), N-2 (agent tool use 在音樂 context)
- **Sources**:
  - [MIDI Agent](https://www.midiagent.com) retrieved 2026-04-21 — closed-source incumbent
  - [OBSIDIAN Neural — VST3 AI Music](https://obsidian-neural.com/) retrieved 2026-04-21 — closed
  - [CoComposer arXiv 2509.00132](https://arxiv.org/html/2509.00132v1) retrieved 2026-04-21 — academic
- **Demand Signal**: MIDI Agent and OBSIDIAN Neural both commercial with waitlist demand. No OSS for plugin form factor.
- **Existing-Implementation Note**: one or two closed-source players; no OSS.
- **Preliminary Novelty Score**: 4.2 — Cross-domain with active commercial validation.

---

### C21. "Field Biologist" — Plant / Bird / Insect Identification & Data-Logging Assistant

**一句定義**: 手機本地應用(Android Termux + small multimodal model),野外拍照即時分類 + 辨識物種 + 自動產生 iNaturalist 格式上傳草稿,全程離線可用。

- **Bucket**: (b)
- **Novelty Tags**: N-1 (LLM × 野外自然觀察), N-2 (邊緣裝置的多模態)
- **Sources**:
  - [OpenPlant — PMC article](https://pmc.ncbi.nlm.nih.gov/articles/PMC12986848/) retrieved 2026-04-21
  - [PLLaMa — Hugging Face paper](https://huggingface.co/papers/2401.01600) retrieved 2026-04-21
  - [Sinong Chinese agriculture LLM](https://east-fruit.com/en/trending/china-launches-its-first-open-source-ai-model-for-agriculture-what-sinong-means-for-the-sector/) retrieved 2026-04-21
- **Demand Signal**: iNaturalist has 7M+ users; existing apps are closed (Seek, PictureThis). OSS gap.
- **Existing-Implementation Note**: Seek (closed); Merlin (closed, birds); Pl@ntNet partially open. No unified LLM-agentic OSS.
- **Preliminary Novelty Score**: 3.8.

---

### C22. "Lab Notebook Agent" — Personal Science Journal with Self-Hosted Reasoning

**一句定義**: 本地 Markdown / Obsidian 後端 + Claude/Gemini 3 reasoning,研究者可以自然語言問「過去半年我跑的實驗中,X 變數對 Y 結果的影響趨勢是?」,agent 讀取你的 notebook、日誌、CSV 回答。

- **Bucket**: (b)
- **Novelty Tags**: N-2 (long-context over personal corpus), N-3 (把個人研究筆記從靜態文檔變成可查詢資料庫)
- **Sources**:
  - [Open Notebook — self-hosted AI research](https://blog.brightcoding.dev/2026/04/04/open-notebook-the-revolutionary-self-hosted-ai-research-tool) retrieved 2026-04-21
  - [vucense.com — Build Local AI Second Brain with Obsidian + Ollama](https://vucense.com/ai-intelligence/local-llms/how-to-build-a-second-brain-powered-by-local-ai/) retrieved 2026-04-21
  - [Karpathy LLM Wiki — aimaker substack](https://aimaker.substack.com/p/llm-wiki-obsidian-knowledge-base-andrej-karphaty) retrieved 2026-04-21
- **Demand Signal**: Karpathy 2026/04/02 post on LLM-incremental wiki = viral. Open Notebook exists but researchers want Jupyter integration.
- **Existing-Implementation Note**: Open Notebook is NotebookLM alternative but generic; no science-specific Jupyter integration.
- **Preliminary Novelty Score**: 3.7.

---

### C23. "Reading Coach" — Socratic-Style LLM Book Companion

**一句定義**: 本地桌面應用,上傳 EPUB/PDF 後,agent 用蘇格拉底式提問督促讀者思考、追蹤讀者理解狀態、在讀者忽略某論證時主動提醒。

- **Bucket**: (b)
- **Novelty Tags**: N-3 (把閱讀從 passive 重新定義為 dialog)
- **Sources**:
  - [BookWith](https://github.com/shutootaki/bookwith) retrieved 2026-04-21
  - [Myreader.ai](https://www.myreader.ai/) retrieved 2026-04-21
  - [Show HN 44811387 conversational reader](https://news.ycombinator.com/item?id=44811387) retrieved 2026-04-21
- **Demand Signal**: BookWith = Show HN traction; reading companion category listed on "There's an AI for That"; no Socratic-style variant.
- **Existing-Implementation Note**: BookWith and Myreader exist but both use Q&A style, not Socratic drive.
- **Preliminary Novelty Score**: 3.5.

---

### C24. "Paper2Code" Desktop Research Tool

**一句定義**: 拖入 arxiv PDF,本地 agent 讀完後生成可執行 Python/PyTorch 實作骨架、列缺少的資料集、提出複現風險,幫博士生跳過 2 天的 setup。

- **Bucket**: (b)
- **Novelty Tags**: N-1 (跨 paper 讀 → 程式碼實作流程), N-2 (long-context + reasoning)
- **Sources**:
  - [OpenReview PaperBench](https://openreview.net/forum?id=xF5PuTLPbn) retrieved 2026-04-21
  - [AgentLaboratory](https://agentlaboratory.github.io/) retrieved 2026-04-21
  - [HKUDS AI-Researcher](https://github.com/HKUDS/AI-Researcher) retrieved 2026-04-21
- **Demand Signal**: PaperBench 27% best AI replication = gap. PhD subreddits discuss pain monthly.
- **Existing-Implementation Note**: academic research (AgentLab, AI-Researcher) but not packaged desktop product.
- **Preliminary Novelty Score**: 4.0.

---

### C25. "InboxAutopilot" — Local-Only Email Triage & Draft Assistant

**一句定義**: 本地 Electron 應用,連上你的 IMAP,agent 讀信、分類、拉對話歷史 context、起草回覆,全部在本機。支援 rules engine + human-in-the-loop。

- **Bucket**: (b)
- **Novelty Tags**: N-3 (把 email triage 從 regex 規則重新定義為 reasoning 驅動)
- **Sources**:
  - [inbox-triage-extension](https://github.com/mitchellfyi/inbox-triage-extension) retrieved 2026-04-21
  - [Mail-0/Zero](https://github.com/Mail-0/Zero) retrieved 2026-04-21 — self-hosted AI email
  - [getinboxzero open source](https://www.getinboxzero.com/blog/post/best-open-source-email-automation-tools-for-gmail) retrieved 2026-04-21
- **Demand Signal**: Inbox Zero, Mailogy, Zero all rising. Local-first angle not dominant yet.
- **Existing-Implementation Note**: moderate density (Mailogy, Zero exist), but no dominant local-first + Claude Code skill-compatible option.
- **Preliminary Novelty Score**: 3.2 — Borderline N-4 (incremental wrapper) but saved by local-first + skills integration angle.

---

### C26. "LiveReadings" — Local Accessible-First Reader for Low-Vision Users

**一句定義**: 桌面應用把任何螢幕內容(PDF, web, email)用 vision LLM 重新排版,口語化解釋截圖中的 UI 與圖表,為低視力者提供 beyond-TTS 的 AI 導讀。

- **Bucket**: (b)
- **Novelty Tags**: N-1 (Accessibility × multimodal LLM), N-2 (vision LLM 2024-2025 能力突破)
- **Sources**:
  - [Level Access — AI Assistive Tech 2026](https://www.levelaccess.com/blog/ai-and-assistive-tech-key-advancements-in-accessibility/) retrieved 2026-04-21
  - [Vision2Audio — Hackster](https://www.hackster.io/shahizat/vision2audio-giving-the-blind-an-understanding-through-ai-33f929) retrieved 2026-04-21
  - [Nature Scientific Reports — AURA](https://www.nature.com/articles/s41598-026-43320-2) retrieved 2026-04-21
- **Demand Signal**: Microsoft Seeing AI closed; OSS alternatives limited to Hackster prototypes.
- **Existing-Implementation Note**: early-stage prototypes, academic AURA paper; no packaged OSS desktop app.
- **Preliminary Novelty Score**: 4.0 — High social impact + cross-domain.

---

### C27. "DevDiary" — Personal Dev Journal with Git / Terminal / IDE Auto-Capture

**一句定義**: 背景常駐 daemon 收集你的 shell history / git commits / IDE 活動 / calendar,每日自動產生 "今天我做了什麼、明天卡在什麼、本週結論" 的個人報告。

- **Bucket**: (b)
- **Novelty Tags**: N-3 (把 dev journaling 從手動自省變成被動記錄)
- **Sources**:
  - [dev.to — homelab AI stack 2026](https://dev.to/signal-weekly/the-homelab-ai-stack-in-2026-what-self-hosters-are-actually-running-2d58) retrieved 2026-04-21
  - [kevinzy189 self-hosting AI 2026](https://dev.to/kevinzy189/self-hosting-ai-in-2026-privacy-control-and-the-case-for-running-your-own-59ek) retrieved 2026-04-21
  - [Claude Code team-onboarding command docs](https://www.scriptbyai.com/claude-code-commands-cheat-sheet/) retrieved 2026-04-21
- **Demand Signal**: `/team-onboarding` Claude Code command signals demand for "narrative from activity." Journaling apps (Day One) lack code signal integration.
- **Existing-Implementation Note**: no known attempt.
- **Preliminary Novelty Score**: 3.6.

---

### C28. "HomeLLM" — Voice-First Home Assistant Pipe (Whisper → Ollama → Home Assistant)

**一句定義**: 開箱即用 Docker Compose bundle,把麥克風 → Whisper → local LLM → Home Assistant 接起來,並提供對話式「如果明天下雨請提醒我收衣服」這類條件自動化建立。

- **Bucket**: (b)
- **Novelty Tags**: N-2 (voice → reasoning → action triple chain fully local), N-3 (HA automation 創建從 GUI 轉 NL)
- **Sources**:
  - [acon96/home-llm](https://github.com/acon96/home-llm) retrieved 2026-04-21
  - [creatingsmarthome — Cloud to Local](https://www.creatingsmarthome.com/index.php/2026/03/07/from-cloud-to-local-supercharging-home-assistant-with-local-llms/) retrieved 2026-04-21
  - [stratobuilds Local LLM Ollama HA](https://stratobuilds.com/project/local-llm-ollama-home-assistant/) retrieved 2026-04-21
- **Demand Signal**: Home Assistant 2025.6+ includes native Ollama integration. xda-developers article "5 ways I use HA with local LLM." Strong adoption.
- **Existing-Implementation Note**: home-llm integration exists; Docker bundle + NL automation creation not packaged.
- **Preliminary Novelty Score**: 3.4.

---

### C29. "StoryForge" — Fully Local Agentic Novel Writing Studio

**一句定義**: 桌面應用,多 agent(outline / world / character / voice / editor)協同寫長篇小說,全程本地 + cloud LLM BYOK,支援版本分支與敘事一致性檢查。

- **Bucket**: (b)
- **Novelty Tags**: N-2 (multi-agent long-context writing), N-3 (把寫作從線性再定義為版本樹)
- **Sources**:
  - [StoryCraftr](https://github.com/raestrada/storycraftr) retrieved 2026-04-21
  - [LibriScribe — dev.to](https://dev.to/guerra2fernando/open-source-book-creator-with-multi-agent-ai-1bnl) retrieved 2026-04-21
  - [InkOS — dev.to](https://dev.to/dylan_brown_4c803aefcfe51/building-an-autonomous-ai-agent-that-writes-novels-architecture-of-a-10-agent-pipeline-59pf) retrieved 2026-04-21
- **Demand Signal**: Sudowrite, NovelCrafter commercial $$$$. StoryCraftr, InkOS, LibriScribe are fragmented CLIs. No dominant OSS.
- **Existing-Implementation Note**: multiple early-stage attempts, fragmented.
- **Preliminary Novelty Score**: 3.5.

---

### C30. "WearableOS" — Self-Hosted Health Agent + MCP for Wearable Data

**一句定義**: 自架服務聚合 Apple Watch / Garmin / WHOOP / Oura 資料並用本地 agent 做「你昨晚 REM 下降 30% 的可能原因」這類深度分析,同時暴露 MCP 讓 Claude/ChatGPT 問個人健康。

- **Bucket**: (b)
- **Novelty Tags**: N-1 (wearable data × MCP), N-2 (personal long-context reasoning over health history)
- **Sources**:
  - [Open Wearables](https://github.com/the-momentum/open-wearables) retrieved 2026-04-21
  - [the-momentum — Open Wearables intro](https://www.themomentum.ai/blog/introducing-open-wearables-the-open-source-api-for-wearable-health-intelligence) retrieved 2026-04-21
  - [the-momentum — Apple Health AI fitness coach](https://www.themomentum.ai/blog/turning-apple-health-data-into-actionable-personal-fitness-insights) retrieved 2026-04-21
- **Demand Signal**: Open Wearables already has MCP Server Feb 2026; user product layer on top is open.
- **Existing-Implementation Note**: Open Wearables is backend; no polished user-facing app on top.
- **Preliminary Novelty Score**: 3.8 — Strong primitive to build on.

---

### C31. "NPC Middleware" — Cross-Engine LLM-Powered NPC Runtime [WILD CARD候選]

**一句定義**: 遊戲引擎無關的 middleware — Unity / Godot / Unreal / Minecraft mod 都接得上,用 local small LLM + agent memory 讓 NPC 有持久記憶、emotion model、跨場景 consistency。

- **Bucket**: (b)
- **Novelty Tags**: N-1 (LLM × game dev engine-agnostic), N-2 (local small model breakthroughs Gemma 3n, Phi-4)
- **Sources**:
  - [Interactive-LLM-Powered-NPCs](https://github.com/AkshitIreddy/Interactive-LLM-Powered-NPCs) retrieved 2026-04-21
  - [Nobody — Godot Extension](https://forum.godotengine.org/t/nobody-open-ended-dialogue-with-npcs-using-local-llms/78858) retrieved 2026-04-21
  - [Gemma3NPC — Hugging Face blog](https://huggingface.co/blog/chimbiwide/gemma3npc) retrieved 2026-04-21
- **Demand Signal**: Fragmented prototypes (one per engine). Inworld AI commercial. No OSS engine-agnostic middleware.
- **Existing-Implementation Note**: fragmented early-stage; Nobody (Godot), Gemma3NPC (local fine-tune). No middleware.
- **Preliminary Novelty Score**: 4.5 — **Wild Card candidate**: mind-expanding, underserved, huge narrative potential.

---

### C32. "Kitchen Brain" — Offline Cooking & Pantry Agent [WILD CARD候選]

**一句定義**: 本地應用掃家裡冰箱/櫃子條碼 → 建立 pantry inventory → agent 根據「我今天有 90 分鐘、想吃清淡、兩人份」生成食譜 + 即時應變「蒜頭沒了,可以用蔥替代嗎?」。

- **Bucket**: (b)
- **Novelty Tags**: N-1 (LLM × 烹飪 × pantry management), N-3 (把食譜從靜態重新定義為動態對話)
- **Sources**:
  - [ClaudeAI subreddit trends in 2026](https://medium.com/@unicodeveloper/10-must-have-skills-for-claude-and-any-coding-agent-in-2026-b5451b013051) retrieved 2026-04-21
  - [mejba Top 33 Claude Skills](https://www.mejba.me/blog/top-33-claude-skills-ecosystem) retrieved 2026-04-21
  - [Product Hunt — AI software](https://www.producthunt.com/categories/ai-software) retrieved 2026-04-21
- **Demand Signal**: Plant Jammer / Whisk Kitchen closed-source. OSS gap. Cooking app × AI categorically under-served.
- **Existing-Implementation Note**: no known OSS attempt.
- **Preliminary Novelty Score**: 4.6 — **Wild Card candidate**: unexpected domain with real JTBD, perfect tweet video material.

---

## Bucket (c) — Cross-Domain LLM Applications (10 候選)

### C33. "HistoryLens" — LLM Companion for Museum / Heritage Site Visitors

**一句定義**: 掃描古蹟標示牌或展品 → multimodal LLM 整合考古/建築/社會史語料 → 產生客製化導覽:「告訴我一個小孩能聽懂的故事」、「這個石雕在同時期希臘會是什麼樣子?」

- **Bucket**: (c)
- **Novelty Tags**: N-1 (LLM × 文化遺產 × 行動多模態), N-2 (vision LLM + cross-corpus reasoning)
- **Sources**:
  - [arXiv 2410.24034 Historical Multimodal LLM](https://arxiv.org/abs/2410.24034) retrieved 2026-04-21
  - [arXiv 2411.03340 Unlocking the Archives](https://arxiv.org/abs/2411.03340) retrieved 2026-04-21
  - [photes.io OCR 2026](https://photes.io/blog/posts/ocr-research-trend) retrieved 2026-04-21
- **Demand Signal**: Museum AR tours expanding but LLM-specific pipelines rare. Ars Technica / Smithsonian coverage of AI docent experiments in 2025.
- **Existing-Implementation Note**: no known OSS attempt. Closed pilots only.
- **Preliminary Novelty Score**: 4.1.

---

### C34. "AgriAgent" — Smallholder Farmer Advisory for Western / Temperate Climate

**一句定義**: 本地手機應用(Android 離線為主),讓家庭菜園與小規模農場拍作物照片 → multimodal LLM 診斷病蟲害、給出本地氣候下的排程建議、追蹤季節經驗。

- **Bucket**: (c)
- **Novelty Tags**: N-1 (LLM × 溫帶小農), N-2 (edge multimodal model 2024-2025)
- **Sources**:
  - [PLLaMa plant LLM](https://huggingface.co/papers/2401.01600) retrieved 2026-04-21
  - [AgriGPT arxiv 2508.08632](https://arxiv.org/html/2508.08632v1) retrieved 2026-04-21
  - [Sinong Chinese agriculture LLM](https://east-fruit.com/en/trending/china-launches-its-first-open-source-ai-model-for-agriculture-what-sinong-means-for-the-sector/) retrieved 2026-04-21
- **Demand Signal**: Chinese Sinong shows research interest; western markets have none. Small farms / allotment communities underserved.
- **Existing-Implementation Note**: academic only; no temperate-climate OSS product.
- **Preliminary Novelty Score**: 3.7.

---

### C35. "Code Archaeology" — LLM-Driven Legacy System Understanding Agent

**一句定義**: 對 30 年歷史 COBOL / Delphi / VB6 程式碼,agent 用 long-context + tool use 反向推出 domain model,產生「新 developer 需要知道的 top 50 事情」onboarding 文件。

- **Bucket**: (c)
- **Novelty Tags**: N-1 (LLM × legacy system archeology), N-2 (1M+ context), N-3 (把 legacy 遷移的痛重新定義)
- **Sources**:
  - [arXiv cs.AI/CL 2025-2026](https://arxiv.org/list/cs.AI/current) retrieved 2026-04-21
  - [The Best Open Source LLM for Context Engineering 2026](https://www.siliconflow.com/articles/en/the-best-open-source-llm-for-context-enginneering) retrieved 2026-04-21
  - [EnCompass 80% code reduction — arXiv](https://arxiv.org/list/cs.AI/current) retrieved 2026-04-21
- **Demand Signal**: COBOL modernization is $multi-billion consulting market. Open tooling non-existent.
- **Existing-Implementation Note**: commercial consultancies; no OSS.
- **Preliminary Novelty Score**: 4.0 — High technical challenge, novel angle.

---

### C36. "Music Theory Tutor" — LLM × Interactive Ear Training + Analysis

**一句定義**: 桌面應用,學生錄一段自己唱或彈的片段 → audio LLM 分析 → 教「為什麼這個和弦聽起來緊張?因為你用了 ♭7」並讓 agent 生成個人化練習。

- **Bucket**: (c)
- **Novelty Tags**: N-1 (LLM × 音樂教育 × audio understanding), N-2 (Ultravox / SLAM-LLM audio breakthroughs)
- **Sources**:
  - [Ultravox — fast multimodal LLM](https://github.com/fixie-ai/ultravox) retrieved 2026-04-21
  - [SLAM-LLM — xugj520 guide](https://www.xugj520.cn/en/archives/slam-llm-multimodal.html) retrieved 2026-04-21
  - [Podcastfy](https://github.com/souzatharsis/podcastfy) retrieved 2026-04-21
- **Demand Signal**: Music theory apps (Tenuto, EarMaster) are static. No LLM-personalized alternative.
- **Existing-Implementation Note**: no known attempt.
- **Preliminary Novelty Score**: 3.9.

---

### C37. "Simulated World Engine" — LLM Agent Simulation Sandbox [WILD CARD候選]

**一句定義**: YAML-defined 場景描述 + 角色人格 + 物理規則,框架自動生成多 agent 互動 narrative(如 "小鎮三個 NPC 中其中一個是兇手,產生偵探小說"),可視化輸出。

- **Bucket**: (c)
- **Novelty Tags**: N-1 (LLM × 虛擬世界模擬 for creative exploration), N-2 (agent swarm patterns), N-3 (把寫作 / game design 從「手寫腳本」重新定義為「模擬湧現」)
- **Sources**:
  - [latent.space Top Local Models April 2026 — world engine](https://www.latent.space/p/ainews-top-local-models-list-april) retrieved 2026-04-21
  - [WarAgent — agiresearch](https://github.com/agiresearch/WarAgent) retrieved 2026-04-21
  - [tsinghua-fib-lab LLM Agent Simulation](https://github.com/tsinghua-fib-lab/LLM-Agent-Based-Modeling-and-Simulation) retrieved 2026-04-21
- **Demand Signal**: latent.space explicitly names this category. WarAgent / SocioVerse academic only.
- **Existing-Implementation Note**: academic; no consumer/creative-use OSS.
- **Preliminary Novelty Score**: 4.7 — **Wild Card candidate**: highest novelty; unpredictable output.

---

### C38. "Archaeology Field Kit" — Excavation Site Documentation & Interpretation

**一句定義**: iPad / Android tablet 應用,考古隊在挖掘現場拍照 → multimodal LLM 協助標記 artifact、搭配文化語料做初步年代推測、輸出考古規範格式的 excavation report。

- **Bucket**: (c)
- **Novelty Tags**: N-1 (LLM × 田野考古實地應用), N-2 (vision LLM + expert-corpus reasoning)
- **Sources**:
  - [arXiv 2411.03340](https://arxiv.org/abs/2411.03340) retrieved 2026-04-21
  - [aimultiple — Reproducible AI](https://research.aimultiple.com/reproducible-ai/) retrieved 2026-04-21
  - [Huggingface papers trending](https://huggingface.co/papers/trending) retrieved 2026-04-21
- **Demand Signal**: Archaeology has specialized software (ArcGIS, CAS) but none use LLM. Niche but passionate community.
- **Existing-Implementation Note**: no known attempt.
- **Preliminary Novelty Score**: 4.1.

---

### C39. "Legal Clinic Desktop" — Pro-Bono Lawyer Contract & Policy Analysis

**一句定義**: 律師 / NGO 法務志工的桌面工具,上傳合約 / 政策文件 → 本地 agent 產生爭議點清單 + 風險矩陣 + 引用原文 + 對比同領域慣例。

- **Bucket**: (c)
- **Novelty Tags**: N-2 (long-context legal reasoning), N-3 (把法律援助從「手動閱讀」轉為「AI augmented review」)
- **Sources**:
  - [OpenContracts — self-hosted legal](https://github.com/Open-Source-Legal/OpenContracts) retrieved 2026-04-21
  - [siliconflow — Best OSS LLM for Legal 2026](https://www.siliconflow.com/articles/en/best-open-source-LLM-for-legal-industry) retrieved 2026-04-21
  - [Open Source Legal](https://opensource.legal/) retrieved 2026-04-21
- **Demand Signal**: OpenContracts has backend and Munich law firm case study. No lightweight pro-bono oriented tool.
- **Existing-Implementation Note**: OpenContracts backend exists; no user-facing tool for NGO/volunteer use.
- **Preliminary Novelty Score**: 3.7.

---

### C40. "Melody Line" — LLM-Guided Speech Therapy & Language Rehabilitation Companion [WILD CARD候選]

**一句定義**: 本地應用,中風 / 失語症復健者每日用手機錄音 → audio LLM 偵測語言功能變化 → 針對其缺陷生成個人化練習 → 長期追蹤復健軌跡,全部本地保留隱私。

- **Bucket**: (c)
- **Novelty Tags**: N-1 (LLM × 語言病理學 × 個人追蹤), N-2 (audio LLM + long-term memory)
- **Sources**:
  - [SLAM-LLM toolkit](https://www.xugj520.cn/en/archives/slam-llm-multimodal.html) retrieved 2026-04-21
  - [AURA — Nature Scientific Reports](https://www.nature.com/articles/s41598-026-43320-2) retrieved 2026-04-21
  - [VIALM arXiv 2402.01735](https://arxiv.org/html/2402.01735v1) retrieved 2026-04-21
- **Demand Signal**: Speech therapy profession under-served by OSS. Post-stroke patient population large.
- **Existing-Implementation Note**: no known OSS. Commercial (Constant Therapy, Tactus) closed.
- **Preliminary Novelty Score**: 4.6 — **Wild Card candidate**: high social impact + frontier multimodal.

---

### C41. "NarrativeGIS" — LLM-Driven Geographic Story Mapping

**一句定義**: 輸入歷史事件或新聞資料集 → agent 讀地名、時間、人物 → 自動生成互動地圖 + 時間軸 + 角色關係圖,地理 / 歷史老師製作教材用。

- **Bucket**: (c)
- **Novelty Tags**: N-1 (LLM × 地理資訊 × 敘事分析), N-3 (從「手動 GIS」轉「文本驅動 GIS」)
- **Sources**:
  - [WarAgent](https://github.com/agiresearch/WarAgent) retrieved 2026-04-21
  - [arxiv cs.AI current](https://arxiv.org/list/cs.AI/current) retrieved 2026-04-21
  - [latent.space Science 2026](https://www.latent.space/p/science) retrieved 2026-04-21
- **Demand Signal**: Digital humanities community active; tools like Palladio exist but lack LLM.
- **Existing-Implementation Note**: no known LLM-driven OSS.
- **Preliminary Novelty Score**: 4.0.

---

### C42. "LabsBot" — Autonomous Wet-Lab Protocol Assistant

**一句定義**: 生物 / 化學實驗室專用,研究員用自然語言描述想做的實驗 → agent 產出 step-by-step protocol + 材料清單 + 安全注意事項,並連接 inventory system 檢查庫存。

- **Bucket**: (c)
- **Novelty Tags**: N-1 (LLM × wet lab 實驗設計), N-2 (domain reasoning + tool use)
- **Sources**:
  - [SakanaAI AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) retrieved 2026-04-21
  - [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) retrieved 2026-04-21
  - [HKUDS AI-Researcher](https://github.com/HKUDS/AI-Researcher) retrieved 2026-04-21
- **Demand Signal**: SakanaAI generates autonomous computational research; wet-lab gap remains.
- **Existing-Implementation Note**: K-Dense-AI scientific-agent-skills is closest but focuses on computation.
- **Preliminary Novelty Score**: 4.2.

---

## Scan-Level Inversion Check

This long-list would be **wrong** under any of the following conditions, each supported by specific reasoning from findings:

1. **Incumbent identified ex post**: If Phase 2 web search reveals a dominant open-source player already leads one of the "no known attempt" categories (e.g., a polished OSS Claude Code skill debugger shipped in the last 30 days that we missed), that candidate should be demoted. The search coverage window was past 90 days (GitHub Trending) and past 6 months (Show HN), so very-recent launches are the primary risk vector. Specifically, C1, C3, C8, C15, C17, C27, C32 rely on "no known attempt" claims and need one more verification pass in Phase 2.

2. **User misinterpretation of "cross-domain"**: If Willy's actual intent for cross-domain (bucket c) was narrower — e.g., only AI-for-coding adjacent domains, not music / archaeology / cooking — then candidates C19-C20, C31-C42 are over-scoped. The Phase 0 D4 explicitly states "cross-domain candidates (LLM × cooking / archaeology / music / gaming / science / etc.)" but confirmation at Gate A is warranted.

3. **Implementation accessibility threshold miscalibrated**: The Phase 0 OS-C parameter requires ≤1 week dev env setup. Candidates like C31 (game engine middleware) and C38 (archaeology field kit) have real-world complexity that might exceed this. If OS-C is strict, 3-4 candidates would fail. Phase 2 should verify against actual engine / hardware requirements before short-listing.

4. **Novelty inflation**: Preliminary Novelty Scores were assigned from pattern recognition, not empirical validation. Several scores may drop in Phase 3 if evidence shows the "novelty angle" is in fact present in incumbent products. In particular, C9 (multi-agent code review), C25 (email triage), C28 (home LLM) are borderline N-4 risk.

## Scan-Level Second-Order Effects

If this long-list is correct and Phase 2 produces a high-quality short-list, several downstream consequences follow that the scan itself does not directly measure:

1. **Investigation bandwidth**: Willy's "調查兵團" (investigation team) will inherit Phase 3 per-candidate work orders. Even at only 11 final candidates, that's 11 lightweight investigation briefs — if each brief requires ~3 hours of deep research, total downstream investigation cost is ~30-40 hours. This scales beyond individual capacity and implies Willy either needs to prioritize further (post-Gate B) or accept parallel investigation. Our inclusion of 42 candidates assumes this second-order cost is acceptable.

2. **Reputation & digital asset dynamics**: For candidates chosen and built, community reception will cluster around novelty dimensions. Wild Card candidates (C31, C32, C37, C40) have highest upside but also highest risk of zero traction. The portfolio effect means Tier 1 / Tier 2 candidates anchor reputation while Wild Card explores. If Phase 2 selects correlated candidates (e.g., three Claude Code meta-tools), the portfolio becomes narrow and loses risk diversification.

3. **Ecosystem feedback**: If Willy ships a successful Claude Code meta-tool (e.g., C1 Skill Debugger), that tool itself becomes a reference implementation affecting Anthropic's official roadmap. This is a non-obvious second-order effect — community-contributed tools in the Claude Code ecosystem can become de-facto standards, shifting Anthropic's own feature priorities. The probability of this is moderate for Bucket (a) candidates.

4. **Emergent collaboration surface**: Multiple candidates can become naturally composable (e.g., C1 Skill Debugger + C3 Skill Test Harness + C8 Performance Profiler = a full skill-quality toolchain). Phase 2 selection should keep an eye on compositional synergy, which is not explicitly scored but provides meta-value.

