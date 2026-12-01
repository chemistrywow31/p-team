# Phase 1 Landscape Scanning — Findings

Evidence chain: each finding below traces to references.md entries.

## F1. Claude Code Ecosystem Has Reached Scale But Quality Gaps Remain

**Finding**: The Claude Code plugin marketplace launched February 2026 with 101 official plugins by March 2026. Vercel's skills.sh (launched 2026-01-20) supports 19 AI agents. Third-party marketplaces (SkillsMP, KissMySkills, claudemarketplaces, jamesrochabrun/skills) exist. Total community entries cited at 9,000+ within a year.

**Implication**: The first-mover window for generic "awesome skills" lists has closed. But there is no dominant player in **three adjacent gaps**:
- (a) Agent skill observability / debugging tools (meta-tooling for skill authors)
- (b) Cross-agent skill compilers (write once, run in Claude Code / Codex / Cursor / Windsurf with per-host adjustments) — `alirezarezvani/claude-skills` targets this but is mostly manual porting
- (c) Domain-vertical skill packages targeting non-coder use (academic writing, PM, legal review done, but verticals like music production, historical archive research, city government, field biology remain open)

**Reference trace**: Claude Code ecosystem sources — skills.sh, claudemarketplaces, kissmyskills, jamesrochabrun, alirezarezvani, K-Dense-AI, Orchestra-Research.

## F2. Cross-Domain LLM Applications Are Actively Scouted But Under-Populated

**Finding**: searches across music, agriculture, archaeology/handwriting, 3D/CAD, game NPCs, and accessibility show real demand and working research prototypes — but few mature open-source products have emerged. The pattern is: strong academic paper + tiny GitHub prototype + no packaging.

- **Music × LLM**: MIDI Agent (closed-source VST), OBSIDIAN Neural (closed), MusicGPT and ACE-Step (open but not agentic) — no open agentic composition assistant for DAW users.
- **Handwriting × LLM**: Transcription Pearl exists but narrow; arxiv 2411.03340 shows 1.8% CER is achievable — no scaled archive-grade workflow tool.
- **CAD × LLM**: BlenderLLM, CQAsk prototypes exist; NVIDIA GTC26 multi-agent CAD paper is very recent; no production-ready dev tooling.
- **Agriculture × LLM**: Sinong and AgriGPT are academic; no farmer-facing OSS agent exists for Western markets.
- **Game NPC × LLM**: Several niche prototypes, fragmented across engines (Godot, Unity, Minecraft). No cross-engine NPC middleware.

**Implication**: High novelty (N-1) cross-domain candidates exist with real academic foundations but immature products. This is exactly the "hay stack" Willy asked for.

**Reference trace**: MusicGPT, ACE-Step-1.5, MIDI Agent, arxiv 2411.03340, BlenderLLM, CQAsk, Interactive-LLM-Powered-NPCs, Nobody (Godot), Gemma3NPC, AgriGPT, Sinong.

## F3. Agentic Coding Category Is Saturated — But Edge Tools Are Open

**Finding**: Cline (5M+ installs), OpenCode, OpenHands (69.3k stars), Aider, Goose, codex-cli (66.1k) occupy the main coding agent space. This is N-4 territory (generic agent frameworks, wrapper CLIs) — candidates here require very specific angles.

**Open edges observed**:
- **Parallel agent orchestration on git worktrees** (cmux, NTM, AMUX, Shipyard) — most are thin scripts; an ergonomic open system for "10 agents in 10 worktrees, conflict-aware" has strong signal (vibecoding.app blog, termdock.com article).
- **Agent supply chain security** — LiteLLM incident March 2026 created urgent demand with no OSS defensive tool mature yet.
- **Agent observability (not eval)** — OpenLLMetry covers traces but "why did my skill fail to trigger?" debugging is unsolved.
- **Cross-agent portable `.agent/` folder** — mentioned in r/LocalLLaMA / latent.space as emerging pattern; no reference implementation dominates.

**Implication**: Straight "coding agent" candidates fail N-4. Candidates adjacent to coding agents (meta-tools, orchestration, supply chain defense) pass N-2 / N-3.

**Reference trace**: bradAGI/awesome-cli-coding-agents, augmentcode reviews, Cline, OpenCode, OpenHands, LiteLLM incident sources, ReversingLabs, InfoQ March 2026 article, vibecoding.app Agentmaxxing, termdock git worktree conflicts.

## F4. AI for Science Is the Next Named Category — Still Early

**Finding**: swyx (Latent Space) named "AI for Science" as the 2026 category to watch (parallel to AI for Coding in 2025). Both OpenAI and Anthropic spun up AI-for-Science divisions in the 4 months before April 2026. Academic: AgentLaboratory, AI-Researcher (HKUDS NeurIPS 2025), AI-Scientist-v2 (SakanaAI), ReplicationBench, PaperBench.

**Products shipping**: K-Dense-AI scientific-agent-skills (133 skills), Orchestra-Research AI-research-SKILLs (87 skills), Open Notebook (self-hosted NotebookLM).

**Open gaps**:
- Single-researcher lab notebook agent that bridges Jupyter / Obsidian / Zotero with long-context reasoning and strict citation discipline — Open Notebook is closest but lightweight.
- Reproducibility agent: given paper + code, validate claims (ReplicationBench benchmark < 20% best frontier model — huge gap).
- "Literature rabbit-hole agent" that runs in background, tracks citation chains, surfaces missing context to your IDE.

**Reference trace**: latent.space 2026 / science posts, AgentLaboratory, AI-Researcher (HKUDS), SakanaAI AI-Scientist-v2, ReplicationBench, PaperBench, Open Notebook, Orchestra-Research, K-Dense-AI.

## F5. Local-First + Cloud LLM (OS-A') Is Now Standard Architecture Pattern

**Finding**: The "local product + BYOK cloud LLM" pattern is no longer novel architecture — it is the default in 2026. Examples: OpenWhispr (local Whisper + BYOK cloud LLM), Home Assistant + Ollama, nanobrowser, BookWith, Open Wearables. This reduces OS-A' scoring friction — almost every candidate is architecturally compatible.

**Implication**: OS-A' is not a differentiator. Candidate scoring should focus on Novelty and implementation accessibility, not architecture fit.

**Reference trace**: OpenWhispr, home-llm, nanobrowser, BookWith, Open Wearables, rapidclaw OTel self-hosted article, stratobuilds home assistant guide.

## F6. Category-Density Map (For Filtering Guidance)

**Dense / saturated** (mostly N-4 territory — candidates need explicit novelty angles):
- Generic LLM chat wrappers / RAG chatbots
- Prompt management platforms
- Generic agent frameworks (LangChain-style)
- Generic LLM observability / eval
- LLM gateways
- Basic coding assistants

**Moderate density** (space exists but competitive):
- Claude Code skills packaging
- Terminal agents / CLIs
- Knowledge management (Obsidian-like) integrations
- Voice-to-text
- Email triage
- Browser automation extensions
- Generic health / wearable dashboards

**Sparse / open** (promising for candidates):
- Claude Code ecosystem meta-tooling (skill debugger, cross-host compiler, skill testing harness)
- Agent supply chain / security defense
- Multi-agent git worktree orchestration
- Cross-domain LLM (music composition, archaeology, agriculture, historical archives, accessibility)
- Scientific reproducibility / replication agents
- Domain-vertical "Claude Code for X" (legal review, financial modeling, medical chart)
- LLM × NPC middleware (cross-engine)
- Embodied / simulation agents for non-academic use

**Reference trace**: Cross-source category analysis from GitHub Trending, Product Hunt, YC W26, HN, and marketplace inventories.

## F7. Demand Signal Patterns Observed

**Strong demand signals** (high GitHub star velocity, active discussion):
- Parallel agent orchestration (vibecoding.app, termdock, Agentmaxxing) — recent HN front page repeatedly.
- Local LLM + Home Assistant (5+ articles, xda-developers post).
- Scientific agent skills (K-Dense-AI, Orchestra-Research both trending early 2026).
- Claude Code skill debugging — repeatedly asked on r/ClaudeAI.

**Medium demand signals**:
- Historical handwriting / archive (academic-backed, small user base).
- OSS agentic novel writing (Ralph, InkOS, StoryCraftr — fragmented).
- Self-hosted email with AI (Zero, Inbox Zero, mailogy).
- LLM-powered NPCs (Gemma3NPC, Nobody, NPC-Playground — community scattered).

**Weak but high-novelty signals**:
- CAD × LLM multi-agent (NVIDIA academic only, GTC26 unreleased).
- LLM for assistive tech (AURA Nature paper; no mass OSS tool).
- LLM × Agriculture for Western markets (Chinese market only).

**Reference trace**: aggregation across all source categories.

## F8. Open Source Motivations × Novelty Tension

**Finding**: User motivation (star trajectory + HN exposure + learning value, not monetization) creates selection bias toward:
- High Novelty (enables "oh, that's clever" social sharing)
- Agentic tool use (current Claude/GPT-5/Gemini 3 era attention magnet)
- Cross-domain surprise (defeats "yet another X wrapper" dismissal)
- Manageable scope (3-10 people × 12-24 months, so not "build our own foundation model")

**Implication**: Candidates with pure commercial logic (big TAM but low narrative) score lower. Candidates with "story-worthy" demos (showable in a 60-second tweet video) score higher. This is reflected by giving Novelty Score a preliminary 1-5 estimate per candidate and reserving a Wild Card slot (Novelty >= 4.5).

**Reference trace**: Phase 0 findings F4, D5, D8.

## F9. Candidate Supply Is Sufficient (>15 Threshold Met)

**Finding**: After pattern mapping, **at least 40 distinct candidate concepts** were identified that pass N-1/N-2/N-3 and avoid N-4 exclusion. The long-list can comfortably reach 40-50 without scraping the bottom. Target: 42 candidates.

**Implication**: Gate threshold (>=15 basic-criteria candidates) is met with substantial margin. Phase 2 filtering will have genuine selection, not forced inclusion.

**Reference trace**: Aggregate across all findings + Phase 0 decisions.md D7.
