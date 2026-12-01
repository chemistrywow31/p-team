# Phase 3 Wave 2 UX Strategist — Decisions

UX differentiation decisions per candidate.

## D1 (C19). Frame as "Trustworthy Batch Archive Workflow"

**Decision**: Frame product as "trustworthy batch archive workflow" not "more accurate HTR". Primary UX = batch drag-folder + dual-pane + confidence heatmap + desktop-first. Reject any chat UI default.

**Evidence**: F1 + F2 + Transkribus complaint pattern.

**Alternatives rejected**:
- (a) Cloud-first SaaS (fails privacy JTBD for family letters)
- (b) Chat-with-your-archive (fails batch JTBD and trust signal)
- (c) "AI answer + accept/reject" binary (fails confidence heatmap signal)

## D2 (C20). Required Differentiation Stack for 10x

**Decision**: Do NOT ship plain "OSS MIDI Agent clone". Required differentiation stack = selection-region driven + audio-stem conditioning + agentic multi-step + style token UI (all four together). If any one omitted, 10x fails and switching cost risk materializes.

**Evidence**: F1 + F4 + MIDI Agent competitive benchmark.

**Alternatives rejected**:
- (a) Chat panel plugin (anti-pattern per F1)
- (b) Audio-output plugin (violates agency JTBD)
- (c) Subscription-only (violates MIDI Agent BYOK market precedent)

## D3 (C31). Dual Persona Split with Engine-Depth Strategy

**Decision**: Split persona — developer primary, player secondary but determining success. Ship "one engine deep + others shallow adapter" (Godot-first). Persona spec in YAML, not GUI. Include live debug console.

**Evidence**: F1 + Wild Card execution risk from Phase 2 D4 + LLMUnity single-engine lesson.

**Alternatives rejected**:
- (a) Web GUI character editor (fails dev-first JTBD)
- (b) Three-engines-equal-depth (per F3 and Phase 2 accessibility 2.5, will become LCD middleware)
- (c) Cloud-only runtime (fails local-LLM JTBD per eesel Inworld alternatives)

## D4 (cross-candidate). Informational Signal to Technical Architect

**Decision**: Issue informational signal to Technical Architect: all three candidates require non-chat native UI which has architectural implications:

- **C19** needs desktop framework choice (Tauri vs Electron) for batch + offline
- **C20** needs JUCE/VST3 audio-thread-safe LLM call handling (latency constraint)
- **C31** needs engine-adapter architecture with thin-adapter / fat-core split

This is a one-directional signal, non-blocking.

**Evidence**: F1 + F3 + UX architectural dependencies.

## D5. 10x Test Results Summary

| Candidate | 10x Verdict | SWITCHING COST RISK |
|-----------|-------------|---------------------|
| C19 | 10x PASS (conditional on "trustworthy workflow" positioning) | Conditional — only if positioned as "more accurate HTR" |
| C20 | 10x FAIL → 2-3x only | **FLAGGED EXPLICITLY** — OSS clone of MIDI Agent insufficient |
| C31 | 10x PASS for dev / 10x UNKNOWN for player | Conditional — only if Unity first-party ships before middleware reaches critical mass |
