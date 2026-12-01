## Candidate C31 — NPC Middleware (Cross-Engine LLM-Powered NPC Runtime) [WILD CARD]

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Wild Card (explicit high-risk / high-reward cross-domain complexity).

**Market context absorbed**: Wave 1 MODERATE-STRONG — Inworld $50M @ $500M valuation pivoting to enterprise (indie gap opened); LLMUnity 1.6k stars Unity-only; NobodyWho Godot-only EUPL-1.2; Gemma3NPC fine-tune; no engine-agnostic OSS. Unity 2026 first-party AI NPC announced — biggest threat. Technical prioritization emphasizes (1) engine-agnostic state/memory abstraction, (2) per-engine adapter architecture with bounded scope, (3) local small-model viability (Gemma 3n, Phi-4) for offline gameplay.

### Existing Implementation Inventory

| Player name | Type | License | Architecture summary | Star count | Last release | Governance |
|---|---|---|---|---|---|---|
| [undreamai/LLMUnity](https://github.com/undreamai/LLMUnity) | OSS | MIT | Unity-only C# package; llama.cpp substrate; on-device + cloud; ANN+RAG embedded similarity search | 1.6k | v3.0.3 (2026-03-08) | undreamai |
| [nobodywho-ooo/nobodywho (NobodyWho)](https://github.com/nobodywho-ooo/nobodywho) | OSS | EUPL-1.2 | Rust inference core; Godot GDextension; Python + Flutter bindings; Vulkan/Metal GPU | Low-medium | Active 2026 | Open community |
| [Convai Unity Asset Store (v4.1.0 2026-04-13)](https://assetstore.unity.com/packages/tools/behavior-ai/npc-ai-engine-dialog-actions-voice-and-lipsync-convai-235621) | Closed SDK / free tier | Proprietary | Unity + Unreal plugins; dialog + actions + voice + lipsync; NPC2NPC; cloud backend | 2,764 favorites | Active (April 2026) | Convai |
| [Inworld AI Unreal Runtime + Godot SDK](https://docs.inworld.ai/docs/tutorial-integrations/unreal-engine/) | Mostly closed; Godot community-open | Proprietary (core) | C++ Agent Runtime core; integration SDKs per engine; cloud backend | N/A | Very active | Inworld |
| [Gemma3NPC — fine-tuned](https://huggingface.co/blog/chimbiwide/gemma3npc) | OSS model | Gemma license | Fine-tuned Gemma 3n for role-play dialogue | N/A | 2026 | Community |
| [AkshitIreddy/Interactive-LLM-Powered-NPCs](https://github.com/AkshitIreddy/Interactive-LLM-Powered-NPCs) | OSS prototype | Per repo | Python + Unreal plugin experimental | Low | 2024-2025 | Single dev |
| [code-forge-temple/local-llm-npc](https://github.com/code-forge-temple/local-llm-npc) | OSS demo | Per repo | Godot + Gemma 3n educational demo | Low | 2024-2025 | Single dev |

**Verification**: Every OSS attempt is engine-specific. Inworld closed core but has open Godot SDK layer. Convai closed SDK. The engine-agnostic middleware wedge is empirically open.

### Gap Analysis

- **Engine-agnostic state/memory abstraction**: No OSS defines a cross-engine `NPC State` schema (persona, short-term memory, long-term memory, emotion model, relationship graph) with bindings for Unity/Unreal/Godot/Minecraft-mod.
- **Cross-session consistency**: No OSS serializes NPC state to a save-file format that survives scene transitions, save/load, and engine-version changes.
- **Emotion-model reference**: Beyond "happy/sad" valence vectors, no OSS implements an academically grounded emotion model (OCC, PAD, Plutchik) reusable across engines.
- **Local small-model orchestration at game framerates**: Gemma 3n / Phi-4 are viable but require careful VRAM/framerate interleaving; no OSS middleware handles this uniformly.
- **Relationship graph cross-NPCs**: NPC-to-NPC awareness exists in Convai (proprietary); no OSS cross-engine equivalent.
- **Content safety / player-facing LLM output safety**: Offensive output catastrophically damages games; no OSS standard safety filter layer.

### OS-C Feasibility Verification

Dev env sketch:

1. `git clone && pnpm install && cargo build --release` (Rust core; TS/JS workspace)
2. Per-engine adapter setup:
   - Unity: install package via Unity Package Manager; requires Unity 2022+ LTS
   - Unreal: Unreal 5.3+; C++ build or plugin binary; requires Visual Studio + MSVC (Windows) or XCode (Mac)
   - Godot: GDextension install via AssetLib; requires Godot 4.2+
3. Pull small model: `huggingface-cli download google/gemma-3n-2b-it-gguf`
4. Run sample scene per engine: `./bin/demo unity|unreal|godot`
5. Unit tests: `cargo test` + `pnpm test`

**Verdict: BORDERLINE.** Contributors with single-engine focus can start in ≤1 week. Contributors aspiring to touch multiple engines face a 2-3 week onboarding cliff (each engine has its own IDE, build system, asset pipeline). Documenting "Here's how to contribute to just the Unity adapter" and "just the core Rust engine" as separate paths makes contribution tractable.

**TECHNICAL BLOCKER (soft)**: cross-engine expertise is rare; maintaining ≥3 engine adapters in parallel typically requires ≥3 maintainers. Single-author projects historically degrade toward "one engine well, others stubbed" — which defeats the middleware premise.

### Technical Difficulty Assessment

Core technical challenges:

1. **Cross-engine abstraction (HARD)**: Unity uses C# GameObject + MonoBehaviour; Unreal uses UObject + Actor; Godot uses Node tree + GDScript/C#. A state abstraction that maps cleanly to all three requires minimizing shared surface to persona + memory + dialogue turns, and treating per-engine gameplay hooks as adapter-local.
2. **Local small-model inference at framerate (HARD)**: Budget: ≤50ms per NPC turn during active dialogue; ≤5ms per NPC per frame when passive. Requires llama.cpp with GPU offload, request queuing, speculative decoding. Gemma 3n 2B on modern GPU (RTX 3060+) feasible; CPU-only borderline.
3. **Persistent memory at scale (MEDIUM-HARD)**: Vector DB per save file with TTL decay; episode summarization at daily intervals; player-relationship graph updates per interaction. Requires careful save-file compatibility as the scheme evolves.
4. **Content safety filter (MEDIUM)**: Small classifier (BERT-class or Gemma-guard-style) screens output before display; false positives break immersion.
5. **Per-engine packaging and distribution (MEDIUM-HARD)**: Unity .unitypackage signing, Unreal plugin store submission, Godot AssetLib — each has its own submission and versioning drudgery.

**Required expertise**: Rust (core), C# (Unity adapter), C++ (Unreal adapter), GDScript / Godot GDExtension, llama.cpp, small-model fine-tuning awareness, game-dev workflow.

**Estimated MVP effort ranges** (single engine first, internal estimate):
- Core Rust engine (state, memory, inference): 6 weeks / 11 weeks / 18 weeks
- First engine adapter (Godot — simplest): 3 weeks / 5 weeks / 9 weeks
- Second engine adapter (Unity): 4 weeks / 7 weeks / 12 weeks
- Third engine adapter (Unreal): 5 weeks / 9 weeks / 16 weeks
- **Total for 3-engine MVP**: ~18 weeks / 32 weeks / 55 weeks — order-of-magnitude: two to three quarters.

### Model Dependency Tag

**Open-capable with degradation (but genuinely local-first viable).** Unlike most other candidates, this is a *gameplay* use case where player data privacy + offline gameplay make local models first-class requirements, not fallback. Gemma 3n 2B / Phi-4 / Qwen-2.5 3B are all viable at near-frontier quality for character dialogue (a narrower task than general reasoning). Cloud LLM (Claude / GPT / Gemini) via BYOK remains a premium quality option. Load-bearing frontier capability: sustained persona consistency over 100+ dialogue turns — frontier better but open sufficient with careful prompting.

### Architectural Proposal (sketch)

- **Rust core** (`libnpc-core.so` / `.dll` / `.dylib`): state, memory, inference queue, safety filter. Exposes C ABI for engine adapters.
- **Per-engine thin adapters**: Unity C# package, Unreal C++ plugin, Godot GDExtension — each ≤1500 LOC calling into Rust core.
- **State schema**: `{persona: {name, traits, background}, memory: {short: [...], long: [...]}, emotion: {valence, arousal, relationships: {...}}, dialogue_history: [...]}` in a versioned JSON schema with migration tooling.
- **Inference layer**: llama.cpp subprocess or embedded; request queue with priority (active dialogue > passive perception); GPU offload when available.
- **Safety filter**: small classifier pre-output; red-flag phrases blocked and replaced with neutral fallback; per-game policy configurable.
- **Save-game integration**: serialize state to JSON within engine's native save format; provide migration utilities for schema evolution.

### Confidence Level

**Medium.** Core Rust + 1 engine adapter feasible with single dedicated maintainer in ~15-20 weeks. Maintaining 3+ engines reliably is the execution risk that all prior projects failed at.

### Falsification Condition

Gap assessment is wrong if (a) Unity / Epic / Godot ships a first-party AI NPC framework (Unity 2026 announcement is the primary risk), OR (b) Inworld reverses its enterprise pivot and re-embraces indies, OR (c) Convai or LLMUnity extends to engine-agnostic support.

### Inversion Check

The gap could be smaller under three conditions. First, Unity's announced 2026 beta to "prompt full casual games into existence" directly targets this space with vendor distribution advantage; if they ship any meaningful NPC primitive, the Unity market (~50%+ of indie dev mindshare) evaporates overnight. Second, Convai's free tier (2,764 Unity favorites, Unity + Unreal SDK coverage, NPC2NPC feature) is already engine-agnostic-ish and could absorb demand if they open-source a free tier. Third, the cross-engine abstraction may be structurally too lossy — game developers want engine-native idioms, and a lowest-common-denominator middleware may satisfy none of them.

### Second-Order Effects

If the gap assessment is correct and a viable engine-agnostic middleware ships, three implementation patterns emerge. First, the state schema `{persona + memory + emotion + relationships}` becomes a reference format applicable beyond games — customer service chatbots, companion apps, education NPCs, virtual tutors — generating reuse opportunities across domains. Second, the Rust-core + thin-adapter pattern is a reusable architecture template for any cross-engine middleware (not just NPCs — audio, physics, ECS); future projects can follow the same pattern. Third, a single viral indie game shipping with persistent-memory LLM NPCs ("the NPCs in [Game X] remember what you did 4 sessions ago") is extremely high-leverage — the kind of moment that multiplies attention 100x and attracts all three engine vendors to the project as co-marketing partners. Unlike any other candidate, C31's upside is dominated by a single discontinuous moment rather than gradual adoption.
