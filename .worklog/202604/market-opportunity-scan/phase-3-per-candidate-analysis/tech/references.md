# Phase 3 Wave 2 — Technical Architect References

All retrieval dates: 2026-04-21 unless otherwise noted.

## Claude Code Skills Ecosystem (C1, C3, C2, C11)

1. [sjnims/cc-plugin-eval — 4-stage evaluation framework for Claude Code plugin triggering](https://github.com/sjnims/cc-plugin-eval) — Direct competitor / inspiration for C1 + C3. Open-source, Active 2026-Q1.
2. [MLflow skills — Testing and Refining Claude Code Skills with MLflow](https://mlflow.org/blog/evaluating-skills-mlflow) — Enterprise test harness. YAML-config based. The reference implementation for C3.
3. [mlflow/skills GitHub repo](https://github.com/mlflow/skills) — Apache-2.0 licensed. Active 2026.
4. [vercel-labs/skills — npx skills tool](https://github.com/vercel-labs/skills) — Shell-based skill runtime. Multi-host install but NOT compilation.
5. [Vercel Skills.sh launch changelog](https://vercel.com/changelog/introducing-skills-the-open-agent-skills-ecosystem) — Feb 2026 launch.
6. [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) — 232+ manually-ported skills (9 hosts). Revealed-preference signal.
7. [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) — 1,400+ curated skills.
8. [agentsmd/agents.md — AGENTS.md spec repo](https://github.com/agentsmd/agents.md) — Portable guidance file adopted by 60k+ OSS projects.
9. [agentsfolder/spec — `.agents/` folder specification](https://github.com/agentsfolder/spec) — Competing portable folder standard directly overlapping C11.
10. [codejunkie99/agentic-stack](https://github.com/codejunkie99/agentic-stack) — 602 stars, portable `.agent/` folder reference impl. Closest head-to-head with C11.
11. [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) — MIT (OpenAI-owned). Regex/schema/JSON assertions. Adaptable substrate for C3.
12. [DeepEval introduction](https://abigailarmijo.substack.com/p/evaluating-llm-responses-a-look-at) — Python pytest-based; 50+ metrics.
13. [OpenLLMetry by Traceloop](https://github.com/traceloop/openllmetry) — 6.6k stars. OpenTelemetry GenAI instrumentation. Adjacent to C1 trigger trace.
14. [Anthropic Claude Code Skills docs](https://code.claude.com/docs/en/skills) — Official skill format. Primary spec input for compilers.
15. [Pere Villega — Claude Code Skills 2.0 breakdown (2026-04-01)](https://perevillega.com/posts/2026-04-01-claude-code-skills-2-what-changed-what-works-what-to-watch-out-for/) — Adds negative-triggers, progressive disclosure.
16. [Agensi — Skills vs Cursor Rules vs Codex comparison](https://www.agensi.io/learn/claude-code-skills-vs-cursor-rules-vs-codex-skills) — Host-semantic divergence source.
17. [Ivan Seleznov — Why Claude Skills don't activate](https://medium.com/@ivan.seleznov1/why-claude-code-skills-dont-activate-and-how-to-fix-it-86f679409af1) — Failure modes taxonomy for C1.
18. [anthropics/claude-code GitHub issues #12679, #21947](https://github.com/anthropics/claude-code/issues/12679) — Active trigger bug threads.
19. [imbflool/cc-plugin-eval fork](https://github.com/imbflool/cc-plugin-eval) — Evidence ecosystem is replicating early.

## Scientific Paper Replication (C7, C24)

20. [arXiv 2510.24591 — ReplicationBench](https://arxiv.org/abs/2510.24591) — 20 papers / 111 tasks. Dataset/code released.
21. [arXiv 2504.01848 — PaperBench](https://arxiv.org/abs/2504.01848) — 8,316 gradable tasks. Claude 3.5 Sonnet 21.0%.
22. [arXiv 2504.17192 — Paper2Code / PaperCoder](https://arxiv.org/abs/2504.17192) — Multi-agent framework, 88% best-rated, 92% helpful.
23. [SakanaAI/AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) — 1.9k stars. Custom Responsible AI License (not OSI-approved).
24. [HKUDS/AI-Researcher](https://github.com/HKUDS/AI-Researcher) — 4.8k stars. NeurIPS 2025. Production version at novix.science.
25. [HKUDS/DeepCode](https://github.com/HKUDS/DeepCode) — 15.2k stars. Scores 75.9% on PaperBench 3-paper subset. Closest to OSS replication/scaffold tool.
26. [going-doer/Paper2Code](https://github.com/going-doer/Paper2Code) — Research-artifact repo (low commit activity post-pub).
27. [PrathamLearnsToCode/paper2code](https://github.com/PrathamLearnsToCode/paper2code) — Claude Code skill wrapper. `/paper2code <arxiv-url>`.
28. [AgentLaboratory](https://agentlaboratory.github.io/) — Academic research agent framework.

## Supply Chain Defense (C5)

29. [Trend Micro — LiteLLM Supply Chain Compromise](https://www.trendmicro.com/en_us/research/26/c/inside-litellm-supply-chain-compromise.html) — 40-min blast radius, 3-stage payload technical detail.
30. [Snyk — Poisoned Security Scanner](https://snyk.io/blog/poisoned-security-scanner-backdooring-litellm/) — Trivy/KICS also compromised.
31. [OWASP Top 10 Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) — ASI04 supply chain risk. 100+ expert contributors.
32. [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) — Red-teaming scans 50+ vuln types. Adaptable to agent supply chain.
33. [DeepTeam — OWASP LLM framework](https://www.trydeepteam.com/docs/frameworks-owasp-top-10-for-agentic-applications) — Agent red-teaming library.
34. [Sigstore — cryptographic signing standard](https://www.sigstore.dev) — Referenced as long-term displacement risk.

## Archivist (C19)

35. [Transcription Pearl](https://github.com/mhumphries2323/Transcription_Pearl) — Python GUI, OpenAI/Anthropic/Google API, 3,907 LOC. OSS reference implementation.
36. [Transkribus / READ-COOP GitLab](https://gitlab.com/readcoop/transkribus/) — GPL-3.0 core. Java/Swing architecture. 235k+ users.
37. [arXiv 2411.03340 — Unlocking the Archives](https://arxiv.org/abs/2411.03340) — LLM CER 5.7-7%, WER 8.9-15.9% on 18th/19th C. English docs.

## Composer Copilot (C20)

38. [MIDI Agent commercial](https://www.midiagent.com/) — VST/AU/AAX. Multi-DAW coverage. Closed-source incumbent.
39. [OBSIDIAN Neural](https://obsidian-neural.com/) — Closed AI VST, waitlist.
40. [juce-framework/JUCE](https://github.com/juce-framework/JUCE) — C++ VST3/AU/AAX framework. AGPLv3 or commercial.
41. [Noizefield/audio-plugin-coder — Audio Plugin Coder (APC)](https://github.com/Noizefield/audio-plugin-coder) — OSS JUCE-8-based LLM plugin framework, launched Feb 2026.

## Code Archaeology (C35)

42. [IBM/watsonx-code-assistant](https://github.com/IBM/watsonx-code-assistant) — Commercial (closed core). Granite LLM family.
43. [Azure-Samples/Legacy-Modernization-Agents](https://github.com/Azure-Samples/Legacy-Modernization-Agents) — Microsoft COBOL→Java Quarkus reference. OSS sample.
44. [Kodesage](https://kodesage.ai/) — Closed commercial. VPC/on-prem. No OSS.
45. [ICSE 2026 FinanSE workshop](https://conf.researchr.org/details/icse-2026/finanse-2026-papers/4/) — Academic validation.
46. [pdavis68/RepoMapper](https://github.com/pdavis68/RepoMapper) — Tree-sitter + PageRank codebase map. MCP server. Useful substrate.
47. [yamadashy/repomix](https://github.com/yamadashy/repomix) — Repo packing for LLM. Widely used.

## NPC Middleware (C31)

48. [undreamai/LLMUnity](https://github.com/undreamai/LLMUnity) — 1.6k stars. Unity-only. MIT. v3.0.3 (2026-03-08). llama.cpp substrate.
49. [nobodywho-ooo/nobodywho — NobodyWho](https://github.com/nobodywho-ooo/nobodywho) — EUPL-1.2. Godot 4.2+ GDextension. Python/Flutter/Godot bindings. Rust core.
50. [Inworld AI Unreal SDK](https://docs.inworld.ai/docs/tutorial-integrations/unreal-engine/) — Closed-core C++ Agent Runtime.
51. [Inworld Godot SDK (community-driven, open-source)](https://docs.inworld.ai/docs/tutorial-integrations/godot/) — Open-source but Inworld-backend-coupled.
52. [Convai Unity Asset Store NPC AI Engine v4.1.0 (2026-04-13)](https://assetstore.unity.com/packages/tools/behavior-ai/npc-ai-engine-dialog-actions-voice-and-lipsync-convai-235621) — 2,764 favorites. Closed-source SDK. Free tier.
53. [Gemma3NPC — Hugging Face blog](https://huggingface.co/blog/chimbiwide/gemma3npc) — Fine-tuned Gemma 3n for role-play dialogue.
54. [Interactive-LLM-Powered-NPCs (AkshitIreddy)](https://github.com/AkshitIreddy/Interactive-LLM-Powered-NPCs) — Python + Unreal plugin, experimental.
55. [code-forge-temple/local-llm-npc — Godot + Gemma 3n](https://github.com/code-forge-temple/local-llm-npc) — Educational demo.

## MCP / Agent Primitives (cross-cutting)

56. [modelcontextprotocol — Python SDK](https://github.com/modelcontextprotocol) — Official MCP org; SDKs for Python, TS, C#, Java, Go, Rust, etc. 97M+ downloads by March 2026.
57. [OpenAI Agents SDK — MCP integration](https://openai.github.io/openai-agents-python/mcp/) — list_tools() per-server discovery.
58. [Model Context Protocol — Wikipedia entry](https://en.wikipedia.org/wiki/Model_Context_Protocol) — Linux-Foundation hosted 2025-Q4.

## Agent Coding Tools (cross-cutting)

59. [bradAGI/awesome-cli-coding-agents](https://github.com/bradAGI/awesome-cli-coding-agents) — Curated CLI agent directory.
60. [cline/cline](https://github.com/cline/cline) — 58.7k stars. Apache-2.0.
61. [generalaction/emdash — Agentic Dev Environment YC W26](https://github.com/generalaction/emdash) — Parallel agents; MIT.
62. [SoftwareSeni SCA framework](https://www.softwareseni.com/supply-chain-security-tool-selection-framework-comparing-snyk-dependabot-and-open-source-alternatives/) — Dependabot + OWASP Dep-Track + OpenSSF Scorecard baseline.
