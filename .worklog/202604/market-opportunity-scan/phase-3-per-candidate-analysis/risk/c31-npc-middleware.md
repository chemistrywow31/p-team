# Candidate C31 — NPC Middleware (Cross-Engine LLM-Powered NPC Runtime) [WILD CARD]

## Non-Obvious Obstacles (paranoid scan)

1. **[Platform dependency, HIGH × HIGH = RED]** Unity CEO announced 2026 beta for "prompt full casual games into existence" — this is first-party AI integration that will ship with Unity 2026-H2 with very high probability given corporate trajectory. Unity accounts for ~50%+ indie developer mindshare; a first-party AI NPC feature captures the largest addressable segment before indie middleware reaches critical mass. Unreal and Godot combined cannot compensate for Unity segment loss. Additionally, Unity Runtime Fee controversy (2023-2024) and governance volatility mean future AI integration terms may be unfavorable but the capture still happens.

2. **[Legal / Regulatory, HIGH × HIGH = RED]** Steam AI Content Disclosure Requirements (Jan 2024, updated 2025) require games with AI-generated content to disclose and accept liability. Apple App Store Review Guideline 5.1/2.5 (Sep 2025) restricts AI content in apps. Console platforms (PlayStation, Nintendo, Xbox) have opaque AI-disclosure requirements that change per-title. A game using C31's LLM-NPC middleware must navigate disclosure across 4-6 storefronts, each with distinct requirements — developers often abandon AI NPC features rather than navigate the disclosure burden, which chills middleware adoption.

3. **[Scaling, HIGH × HIGH = RED]** Cross-engine means Unity C# binding, Unreal C++ binding, Godot GDExtension binding, Minecraft Forge mod binding. Each binding is an ongoing maintenance burden: Unity API changes ~2-3x/year, Unreal 2-4x/year, Godot 3-4x/year. A solo or 3-person OSS team realistically maintains 1 engine well; a "one middleware for all" becomes "one engine with broken adapters for others" within 12 months.

4. **[Ecosystem, MED × HIGH = RED]** Convai has Unity + Unreal plugins with generous free tier AND 2,764 Unity Asset Store favorites. Convai's commercial posture allows marketing budget, Asset Store placement, DAW-analogous promoted-tool visibility. An indie OSS middleware without Asset Store presence cannot reach the discovery channel that indie Unity developers actually use. GitHub stars do not convert to Unity Asset Store adoption.

5. **[Governance / Legal, MED × MED = YELLOW]** Dynamic AI NPC content raises age-rating concerns. PEGI/ESRB typically age-rate based on reviewed content; AI NPCs can produce unreviewed content at runtime. PEGI 2026 industry guidance is unclear; a game with C31 middleware could get its rating downgraded post-ship if LLM produces inappropriate output. Developers will avoid middleware that creates age-rating risk.

## Probability × Impact Matrix

| # | Obstacle | Probability | Impact | Priority |
|---|----------|-------------|--------|----------|
| 1 | Unity first-party AI-NPC capture | High | High | RED |
| 2 | Multi-platform AI disclosure burden | High | High | RED |
| 3 | Cross-engine adapter maintenance | High | High | RED |
| 4 | Asset Store vs GitHub discovery mismatch | Med | High | RED |
| 5 | Age-rating dynamic-content risk | Med | Med | YELLOW |

## Three Specific Failure Modes (Wild Card requirement)

**Failure Mode 1 — "Unity-only middleware with promised cross-engine support"**: Most likely path. Willy ships Unity binding in v1.0, promises Unreal and Godot support in v1.5 and v2.0 respectively. Unreal binding requires C++ expertise that stalls; Godot binding requires GDExtension expertise and API stability that has not yet arrived. At 12 months post-launch, the project is effectively Unity-only with broken adapters — duplicating LLMUnity's positioning. Attention-dissipation and abandonment follow within 18 months. **Probability: High. Mitigation: pick 2 engines explicitly at launch and commit to those two; avoid "cross-engine" branding until 3+ engines verified.**

**Failure Mode 2 — "Platform AI-disclosure wave kills indie adoption"**: Second most likely. Steam AI Content Disclosure becomes stricter (e.g., requires per-release re-review for games with dynamic AI content) in 2026-H2; console platforms follow. Indie developers, already time-constrained, abandon AI NPC features entirely rather than navigate disclosure burden. Even if C31 works technically, developers don't ship games using it. **Probability: Medium-High. Mitigation: publish platform-compliance guides as part of the middleware; partner with a game publisher who handles disclosure; offer "pre-reviewed LLM prompts only" mode that satisfies platform guidelines.**

**Failure Mode 3 — "Breakout indie game experience breaks the middleware"**: Third mode. A single viral indie game ships with C31 middleware and unexpectedly scales to 100K+ concurrent players — the middleware's architecture (likely assuming indie-scale deployments) fails under production load, LLM cost explodes, player experience degrades, the game and middleware both get negative press. The halo flip from "Claude-powered NPCs!" to "the NPCs in this game broke" damages both the indie game and the middleware reputation. **Probability: Low-Medium but highly impactful. Mitigation: early-scale stress testing; tiered deployment architecture that explicitly handles breakout scenarios; API rate-limiting and graceful degradation built-in.**

## Adjacent Market / Tech Shift Threats

- **On-device NPC LLMs in VR/AR hardware**: Apple Vision Pro and Meta Quest shipping on-device LLMs (Gemma 3n, Phi-4 already adequate for simple NPCs) changes the primitive from "cloud middleware" to "device-integrated runtime." Cross-engine becomes cross-OS/hardware — different problem.
- **Inworld reverses enterprise pivot**: If Inworld restores indie-friendly pricing in response to indie market backlash, the OSS entrance window closes — Inworld has $50M funding to undercut indie OSS adoption with free tiers.

## Open Governance Risks

C31 is middleware, not standard — lower governance risk than C11. However, NPC-LLM-protocol standardization is possible: if Unity/Unreal/Godot + cloud providers form a consortium (analogous to WebXR standard) to publish a "LLM NPC Protocol," the indie middleware becomes the informal reference before foundation-level adoption. Most likely scenario: each engine sets its own protocol, which perpetuates fragmentation that C31 exploits — but makes standardization (a path to growth) harder.

## Confidence Level + Falsification Condition

**Confidence**: Medium-High — Unity first-party AI-NPC trajectory is publicly announced; AI disclosure policies are verifiable statute; cross-engine maintenance burden is historically observable in other middleware.
**Falsification**: Obstacles overstated if (a) Unity AI-NPC feature ships delayed (past 2027-Q2) due to Runtime Fee aftermath and internal prioritization; AND (b) a content-creator-led indie adoption event (popular YouTube devlog) generates Asset Store placement inorganically; AND (c) the middleware scopes to "Unity + Godot" explicitly, skipping Unreal.

## Inversion Check

The obstacles could be overestimated if indie game communities rally around OSS middleware as a counter-narrative to Unity's Runtime Fee trust breach — the 2023-2024 Unity controversy created a genuine segment of developers deliberately seeking non-Unity stacks, which benefits any cross-engine OSS. If this segment coalesces around C31 as an explicit "post-Unity" solution, the attention dynamics shift from Unity-capture to Unity-exodus. Additionally, the AI-disclosure burden, while real, is also a differentiator — a middleware that ships with a "platform-compliance kit" (prewritten disclosures, recommended LLM prompt safety filters, PEGI/ESRB documentation) could be sold as the easy-compliance option versus building from scratch. Both alternative framings would require Product Strategist reframing of positioning.

## Second-Order Effects

If obstacles are correctly identified, the downstream investigation priorities become: (1) Product Strategist must pick 2 engines explicitly (recommendation: Unity + Godot, skipping Unreal) to avoid Failure Mode 1 — this is the single most important scoping decision. (2) Technical Architect must estimate whether on-device LLMs (Gemma 3n, Phi-4) are production-quality enough to serve as the default inference path, because cloud-only middleware has worse cost economics and worse compliance story. (3) Marketing Strategist must plan for Asset Store placement (Unity Asset Store, Godot Asset Library) as non-optional distribution — if C31 is not on Asset Store, it is not discoverable to the actual buyer; this changes the go-to-market from "GitHub + HN launch" to "Asset Store submission + dev-forum campaigns," which is a different strategic motion.
