## Candidate C20 — Composer Copilot (DAW-Integrated Agentic Music Assistant)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth).

**Market context absorbed**: Wave 1 MODERATE-STRONG — MIDI Agent closed commercial multi-DAW + BYOK validates demand; DAW market $1-4B; 63% indie musicians on DAWs; 35% YoY growth AI music plugins after Ableton/FL AI features. Technical prioritization emphasizes (1) VST3/AU plugin dev is C++/JUCE-heavy (skill barrier), (2) MIDI-first vs audio-first design choice, (3) BYOK LLM integration with audio-thread safety.

### Existing Implementation Inventory

| Player name | Type | License | Architecture summary | Star count | Last release | Governance |
|---|---|---|---|---|---|---|
| [MIDI Agent](https://www.midiagent.com/) | Closed commercial | Proprietary | VST/AU/AAX; Ableton/FL/Logic/Pro Tools/Cubase/Studio One/Reaper/Bitwig/GarageBand; BYOK ChatGPT/Claude/Gemini/Grok + local | N/A | Active 2026 | Single-vendor product |
| [OBSIDIAN Neural](https://obsidian-neural.com/) | Closed | Proprietary | AI VST, waitlist | N/A | Active 2026 | Startup |
| [juce-framework/JUCE](https://github.com/juce-framework/JUCE) | OSS / dual-license | AGPLv3 or commercial | Industry-standard C++ framework for VST3/AU/AAX/LV2 | Very high (industry) | Active | JUCE (PACE/Raw Material) |
| [Noizefield/audio-plugin-coder (APC)](https://github.com/Noizefield/audio-plugin-coder) | OSS framework | Per repo | LLM-assisted plugin dev framework on JUCE 8; 5-phase workflow for VST3/AU/CLAP from natural language; launched Feb 2026 | Low-medium (new) | Active 2026 | Noizefield |
| Ableton / FL Studio first-party AI | Closed | Proprietary | In-DAW AI features; grow fast with each release | N/A | Active | DAW vendors |
| [CoComposer (arXiv 2509.00132)](https://arxiv.org/html/2509.00132v1) | Academic | Research | Multi-agent LLM composer | N/A | 2025 | Academic |

**Verification**: No OSS VST/AU plugin with agentic LLM composition exists. MIDI Agent + OBSIDIAN closed. APC is adjacent (LLM helps you build plugins) but not a composer-copilot itself. Genuine open category.

### Gap Analysis

- **OSS VST/AU plugin**: No open-source plugin product offers agentic LLM composition as a DAW plugin.
- **MIDI output quality**: Existing MIDI agents emit notes but rarely reason about voice leading, harmonic function, or style consistency across bars.
- **Multi-style variant generation**: "Show me 3 styles for this bridge" requires orchestrating N parallel LLM calls then presenting diff — no OSS exists for this pattern.
- **Offline/local-model option**: MIDI Agent supports local LLMs but is closed; no OSS equivalent despite open audio toolchain (JUCE, CLAP).
- **LLM latency vs audio-callback safety**: Audio thread cannot block on LLM inference. All solutions must asynchronously pre-generate MIDI for producer review rather than real-time. No OSS establishes this pattern canonically.

### OS-C Feasibility Verification

Dev env sketch:

1. `git clone && git submodule update --init` (pull JUCE submodule)
2. Install JUCE license (for AGPLv3 OSS use — no fee) + C++ toolchain (XCode on Mac, Visual Studio on Windows, GCC on Linux)
3. `cmake -Bbuild -DCMAKE_BUILD_TYPE=Release && cmake --build build`
4. Install optional plugin-host (`pluginval`) for automated testing
5. Install Anthropic SDK + HTTP client C++ library (`cpp-httplib` or `libcurl`)
6. Symlink `.vst3`/`.component` into DAW plugin directory
7. Launch DAW; load plugin; BYOK key entry dialog

**Verdict: BORDERLINE.** JUCE setup, C++ toolchain, DAW install, and plugin-signing (macOS notarization critical for distribution) push first productive contribution beyond 1 week for typical OSS contributor unfamiliar with audio dev. Contributors with C++/JUCE experience: PASS (≤5 days). General LLM/OSS contributors: FAIL (2-4 weeks to first meaningful PR).

**TECHNICAL BLOCKER (soft)**: contributor-pool mismatch — OSS contributors are predominantly TypeScript/Python; audio plugin dev requires C++/JUCE.

### Technical Difficulty Assessment

Core challenges:

1. **Audio-thread safety with LLM (HARD)**: LLM inference takes 500ms-5s; audio callback runs 2-10ms. All LLM calls must be fully async, results cached to a MIDI buffer the audio thread reads lock-free.
2. **JUCE + C++ complexity (MEDIUM-HARD)**: JUCE is industry-standard but steep. Plugin-signing (macOS notarization, Windows SmartScreen) has repeated gotchas.
3. **MIDI reasoning quality (MEDIUM)**: LLM produces MIDI via structured JSON output; quality depends heavily on prompt engineering around music theory terminology.
4. **DAW compatibility matrix (MEDIUM)**: Testing on Ableton + FL + Logic + Pro Tools + Reaper + Bitwig + Cubase each exposes different quirks; `pluginval` automates basics.
5. **BYOK LLM integration (MEDIUM)**: Safe API key storage in DAW session files; OAuth or local-keychain.

**Required expertise**: C++ / JUCE, DSP fundamentals, music theory, async networking, DAW plugin lifecycle.

**Estimated MVP effort ranges** (internal estimate):
- Core plugin skeleton + JUCE UI: 4 weeks / 7 weeks / 12 weeks
- LLM integration (async, BYOK, error handling): 3 weeks / 5 weeks / 9 weeks
- MIDI reasoning prompt library + variants UI: 4 weeks / 8 weeks / 13 weeks
- Signing/distribution for Mac + Windows: 2 weeks / 4 weeks / 7 weeks
- **Total MVP**: ~13 weeks / 24 weeks / 41 weeks — order-of-magnitude: two quarters.

### Model Dependency Tag

**Open-capable with degradation.** Frontier (Claude 4, GPT-5, Gemini 3) produces substantially better musical reasoning via tool-use and structured output. Open (Gemma 3, Llama 3.3) capable of basic chord-progression generation; weaker on stylistic consistency and multi-bar form. Load-bearing frontier capability: structured output with musical-theory vocabulary reliability. Local Ollama setup feasible for offline workflow at quality floor.

### Architectural Proposal (sketch)

- **Plugin shell**: JUCE 8, C++, VST3/AU/CLAP targets (CLAP adds Linux + cross-host openness).
- **Async LLM client**: HTTP thread pool producing MIDI-buffer updates visible to audio thread via lock-free SPSC queue.
- **Prompt-library architecture**: named prompt packs ("jazz-substitutions", "pop-bridge-variants") shipped as optional bundles; users toggle.
- **Generation UX**: producer selects MIDI region → requests variant → LLM proposes 3-5 versions → producer auditions and drops chosen variant into timeline.
- **BYOK storage**: OS-keychain integration (macOS Keychain, Windows Credential Manager, libsecret on Linux); never persist in DAW session file.
- **Offline mode**: bundled small-model fallback (gguf format) via llama.cpp embedded; producers without BYOK can still use basic features.

### Confidence Level

**Medium.** Technical path is tractable but engineering-heavy. Main risks are contributor-pool mismatch and Ableton/FL Studio first-party AI absorbing demand.

### Falsification Condition

Gap assessment is wrong if (a) Ableton or FL Studio ships a first-party agentic composer indistinguishable from indie OSS, OR (b) MIDI Agent open-sources a free tier, OR (c) audio-gen models (Suno/Udio evolutions) replace MIDI-first workflow.

### Inversion Check

The gap could be smaller under three conditions. First, JUCE AGPLv3 license creates friction for commercial adopters; users may prefer closed-source alternatives with commercial licenses. Second, the C++ contributor pool is small enough that maintenance may stall after initial release — OSS plugins without at least 2-3 active C++ maintainers historically decay within 18 months. Third, the audio-thread safety pattern is non-obvious; a first release with audio-thread bugs would draw producer community ridicule (sensitive audience), damaging reputation disproportionately.

### Second-Order Effects

If the gap assessment is correct and a polished plugin ships, three patterns emerge. First, the "LLM-via-async-pre-generation" pattern becomes a reference design for other real-time media tools (video editors, DAW-adjacent apps), creating reuse opportunities. Second, the 60-second demo format (producer asks for jazz substitution, LLM answers; A/B audition) is highly viral on YouTube/TikTok, generating attention far beyond GitHub-star cohort. Third, partnership opportunities with DAW vendors (Ableton, Bitwig, Reaper historically support indie devs) could yield integration case studies that move the tool from plugin to "featured DAW extension" — a reputational outcome no pure dev-tool candidate can produce.
