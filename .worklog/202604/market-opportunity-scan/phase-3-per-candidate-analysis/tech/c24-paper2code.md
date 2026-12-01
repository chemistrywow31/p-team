## Candidate C24 — Paper2Code Desktop Research Tool

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth).

**Market context absorbed**: Wave 1 classified MODERATE-STRONG — PaperBench 21% frontier score (gap); multiple research framework repos exist but no polished desktop; Claude Code skill wrapper proves concept; PhD paper volume intractable manually. Technical prioritization emphasizes (1) human-in-the-loop ergonomics vs. autonomous pipelines, (2) environment reproducibility capture, (3) integration with existing PhD workflows (Jupyter, Colab).

### Existing Implementation Inventory

| Player name | Type | License | Architecture summary | Star count | Last release | Governance |
|---|---|---|---|---|---|---|
| [HKUDS/DeepCode](https://github.com/HKUDS/DeepCode) | OSS | MIT | Multi-agent Paper2Code + Text2Web + Text2Backend; 75.9% on PaperBench 3-paper subset | 15.2k | Very active 2026 | HKU lab |
| [going-doer/Paper2Code](https://github.com/going-doer/Paper2Code) | OSS | Apache-2.0 | PaperCoder research artifact; 3-stage (planning/analysis/generation) | ~1-2k | Feb 2026 (stalled) | Academic |
| [PrathamLearnsToCode/paper2code](https://github.com/PrathamLearnsToCode/paper2code) | OSS | MIT | Claude Code skill: `/paper2code <arxiv-url>` | ~100-500 | Active 2026 | Single maintainer |
| [SakanaAI/AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) | OSS | Custom Responsible AI License | Agentic tree search, workshop-level research | 1.9k | Active 2026 | Sakana |
| [HKUDS/AI-Researcher](https://github.com/HKUDS/AI-Researcher) | OSS | Unclear (check LICENSE) | Autonomous scientific innovation; production version at novix.science | 4.8k | Active 2026 | HKU lab |
| OpenAI Deep Research | Closed | Proprietary | Can generate code from arxiv PDFs; general-purpose | N/A | Active | OpenAI |

**Verification**: HKUDS/DeepCode is substantially developed (15.2k stars). PrathamLearnsToCode is the lightest-weight Claude Code skill. No polished consumer desktop exists.

### Gap Analysis

- **Desktop packaging**: Research repos assume Python-setup literacy. A `drag an arxiv PDF, get a working repo` flow does not exist.
- **Environment capture**: None of the tools emit a `conda-lock` / `uv pip compile` / `pixi` lockfile that pins PyTorch/CUDA/OS versions — the most common reproducibility failure.
- **Scaffold vs end-to-end clarity**: Research papers frame as "autonomous pipeline"; PhD user actually needs "propose scaffold, let me review, let me run." No tool surfaces this gradient.
- **Code cells for Jupyter / Colab**: PhD workflow lives in notebooks; no tool auto-emits notebook form with cell boundaries matching paper sections.
- **Replication-risk annotation**: No tool marks "Table 3 requires dataset X — download needed" at scaffold time; these surface late during execution.
- **Skill/desktop parity**: PrathamLearnsToCode works in Claude Code; no parity for Cursor, Codex, or standalone desktop.

### OS-C Feasibility Verification

Dev env: `git clone && uv venv && uv pip install -e '.[dev]'`; Python 3.11+; Tauri or Electron for desktop shell; Docker optional for sandboxed execution. 5-8 steps.

**Verdict: YES — PASS.** Standard Python + desktop app. The "run generated code" part benefits from but does not require sandboxing for MVP.

### Technical Difficulty Assessment

Core challenges:

1. **PDF → structured ingestion (MEDIUM)**: LaTeX source when available; PDF parse with layout-aware tools (pdfplumber, GROBID, Nougat) when not. Nougat was open-sourced by Meta and handles math+code well.
2. **Algorithm → code mapping (MEDIUM-HARD)**: LaTeX algorithm blocks to Python is well-handled by frontier LLMs; obscure pseudocode with implicit dependencies is failure-prone. This is the differentiation layer — better prompts + tool-use for dependency resolution.
3. **Environment bootstrap (MEDIUM)**: auto-generate `pyproject.toml` / `uv.lock` / `requirements.txt` with inferred versions is challenging because papers rarely specify exact versions. Heuristic: infer from `import` plus published-date proximity.
4. **Desktop UI design (MEDIUM)**: Same complexity class as C19.
5. **Jupyter/Colab export (EASY)**: `nbformat` + LLM-generated cell boundaries.

**Required expertise**: Python, Anthropic/OpenAI SDK, PDF parsing, Jupyter integration, Electron/Tauri.

**Estimated MVP effort ranges** (internal estimate):
- PDF ingestion + scaffold generator: 4 weeks / 7 weeks / 12 weeks
- Desktop UI + notebook export: 5 weeks / 9 weeks / 14 weeks
- Environment capture + lockfile: 2 weeks / 4 weeks / 7 weeks
- **Total MVP**: ~11 weeks / 20 weeks / 33 weeks.

### Model Dependency Tag

**Open-capable with degradation.** Scaffold generation: frontier models (Claude 4 Sonnet, GPT-5) produce substantially better code than Gemma 3 / DeepSeek V3 for research-grade work. Open models viable for simple papers (2-3 figures, standard architectures); frontier required for complex multi-component systems. Load-bearing frontier capability: multi-step reasoning over paper structure + code generation with correct API calls for newer libraries.

### Architectural Proposal (sketch)

- **Desktop shell**: Tauri for small binary + good cross-platform; Python backend.
- **Ingest pipeline**: prefer LaTeX source (arxiv api); fallback to Nougat-parsed PDF; output structured `{abstract, method, experiments, tables, algorithms}` tree.
- **Scaffold generator**: per-section LLM pass → Python module + Jupyter notebook cells; emit `pyproject.toml` with inferred deps.
- **Review UI**: tabbed view with paper-section → generated-code side-by-side; inline edit; accept/reject per cell.
- **Replication-risk report**: pre-execution static analysis ("requires dataset X at URL Y; estimated runtime 2 hours; GPU memory 16GB").
- **Jupyter/Colab integration**: `Open in Colab` button emits notebook + requirements; launches Colab.

### Confidence Level

**Medium-High.** Core substrates (Nougat, Anthropic SDK, nbformat, Tauri) are mature; engineering scope is bounded. Biggest risk is differentiation from HKUDS/DeepCode's path to polish.

### Falsification Condition

Gap assessment is wrong if (a) HKUDS ships polished desktop/web product around DeepCode in 12 weeks, OR (b) Papers With Code (now Meta) adds a first-party "Reproduce" button, OR (c) arxiv adds a first-party AI-assist reproduction feature.

### Inversion Check

The gap could be smaller under three conditions. First, HKUDS/DeepCode's 15.2k-star momentum and novix.science production version suggest they are very close to shipping a polished product; an indie entrant has a narrow timing window. Second, PhD user preference for Colab/Jupyter may mean a desktop app is the wrong form factor — users may prefer a VS Code / Cursor extension or a Jupyter Server extension. Third, the "paper2code" name space is noisy; brand recognition is already diffused across three repos, which complicates ranking on Google/HN.

### Second-Order Effects

If the gap assessment is correct, three patterns emerge. First, environment-capture lockfile emission becomes reusable across C7 (full replication) and can seed a shared "scientific env lockfile" standard contribution. Second, a working `arxiv → notebook` tool drives demand for a corresponding `notebook → arxiv paper` tool — the two-way pairing creates a longer-lived product line. Third, PhD-student adoption creates citation-adjacent visibility: successful paper-to-code workflows show up in method sections ("Our implementation was accelerated using [Tool X]"), which is a rare form of academic-credible OSS attention.
