# Candidate C20 — Composer Copilot (DAW-Integrated Music Assistant)

## Non-Obvious Obstacles (paranoid scan)

1. **[Ecosystem, HIGH × HIGH = RED]** VST3 SDK is dual-licensed (GPLv3 or proprietary fee) — closed-source commercial distribution requires a paid Steinberg license; GPLv3 forces derivatives to be GPLv3 which conflicts with many DAW plugin folder norms. AudioUnit (Apple) requires Developer ID notarization ($99/year Apple developer program). AAX (Avid Pro Tools) requires Avid developer program approval (case-by-case). Shipping an OSS plugin across Pro Tools, Logic, Ableton, and FL Studio simultaneously requires navigating four distinct licensing regimes — solo OSS authors routinely fail this gauntlet.

2. **[Platform dependency, MED × HIGH = RED]** macOS notarization (required for any AudioUnit plugin distributed on macOS 10.15+) requires a Developer ID ($99/year) AND the binary must be signed, notarized, and stapled. Many OSS audio projects stumble on notarization because (a) they use GitHub Actions which cannot perform Apple notarization without Apple Developer credentials, (b) the process fails silently for cross-compiled binaries, (c) Apple rejection reasons are opaque. This is a documented failure mode that has killed several OSS VST projects in 2024-2025.

3. **[Legal, MED × HIGH = RED]** RIAA/MPA copyright actions against AI music generation (Suno, Udio lawsuits active in 2026) create regulatory overhang on any AI-assisted music creation tool. Even though C20 is a composition assistant (not a song-generator), the legal distinction is unclear to rights-holders. A well-publicized cease-and-desist campaign against a prominent OSS AI music tool could chill the entire category. Additionally, BMI/ASCAP's position on AI-assisted composition rights ownership is unsettled — musicians may be hesitant to adopt tools whose contribution status is legally ambiguous.

4. **[Scaling, HIGH × MED = RED]** VST/AU plugin maintenance is hostile to solo OSS. DAW vendors release incompatible updates (Ableton Live 13 broke multiple plugins in 2024; Pro Tools major version bumps break 30-40% of plugins historically). The JUCE framework requires per-version migration. Combined with per-DAW quirks, an OSS plugin has ~18-month useful lifespan before maintenance burden exceeds author capacity.

5. **[User behavior, MED × MED = YELLOW]** Music production is relationship-driven; discovery happens via Instagram/TikTok demos, Splice aggregator, Plugin Boutique reviews, YouTube tutorial channels. Indie OSS plugins without content-creator relationships rarely break through — the top 9 AI plugins in PluginBoutique's 2026 roundup are all commercial with marketing budgets. Willy would need to personally produce demo content weekly or partner with a music content creator to get distribution.

## Probability × Impact Matrix

| # | Obstacle | Probability | Impact | Priority |
|---|----------|-------------|--------|----------|
| 1 | VST3 licensing + per-DAW compliance gauntlet | High | High | RED |
| 2 | macOS notarization failure patterns | Med | High | RED |
| 3 | RIAA/MPA copyright chilling effect | Med | High | RED |
| 4 | DAW update maintenance burden | High | Med | RED |
| 5 | Content-creator distribution requirement | Med | Med | YELLOW |

## Adjacent Market / Tech Shift Threats

- **Audio LLMs (Ultravox, MusicGen successors) reach professional quality**: If direct audio-to-audio LLMs become DAW-invokable within 24 months, the MIDI-first layer this tool operates on becomes less valuable — professionals will prefer audio-native workflows over MIDI intermediation.
- **Ableton first-party AI copilot**: Ableton Live 12 already ships AI groove tools; Live 13 (speculated 2026-H2) could add full AI composition assistance. First-party capture is near-certain within 24 months; indie OSS has at most a 12-18 month window.

## Confidence Level + Falsification Condition

**Confidence**: High — plugin licensing gauntlet is documented; OSS DAW plugin mortality rate is historically measurable; RIAA/MPA posture is public record.
**Falsification**: Obstacles overstated if (a) C20 ships as a standalone companion app (not a plugin) avoiding VST3/AU licensing entirely and integrating via MIDI routing — this reframes the product; OR (b) Willy partners with an established music content creator for distribution, solving the relationship-driven market access problem externally.

## Inversion Check

The obstacles could be overestimated if the target use case is MIDI-first indie composers (specifically not professional engineers) — this cohort is more tolerant of rough edges, more willing to use standalone companion apps alongside their DAW, and more community-driven in discovery (Instagram/TikTok tutorials from "bedroom producers"). A standalone MIDI assistant routed to any DAW via virtual MIDI port sidesteps VST3 licensing entirely and inherits a different distribution path. Additionally, the RIAA/MPA chilling effect applies primarily to song-generation tools, not composition-assistance — the legal distinction between "AI composed this song" and "AI suggested this chord" is increasingly recognized in industry discourse, and a well-positioned composition assistant may avoid the lawsuit wave entirely.

## Second-Order Effects

If obstacles are correctly identified, the downstream investigation priorities become: (1) Technical Architect must evaluate standalone-app-plus-MIDI-routing versus native-VST3 plugin — this architectural decision fundamentally changes licensing, maintenance, and distribution cost by 5-10x. (2) UX Strategist should validate target user (professional engineer vs bedroom producer vs music educator) — these segments have wildly different tool-discovery behaviors and willingness-to-pay. (3) Marketing Strategist (if invoked) must plan a content-creator partnership strategy from day one — this is a strategic relationship, not a marketing tactic, and determines whether the tool ever reaches audience.
