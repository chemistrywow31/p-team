# Candidate C24 — Paper2Code Desktop Research Tool

## Non-Obvious Obstacles (paranoid scan)

1. **[User behavior, HIGH × HIGH = RED]** PhD workflow preferences strongly skew toward Jupyter + Google Colab, not standalone desktop applications. Electron desktop apps are an anti-pattern for ML researchers, who live in web notebooks with GPU access and collaborative features. A desktop app that does not integrate with Colab/notebook workflow will struggle to cross the adoption threshold regardless of underlying capability.

2. **[Ecosystem, HIGH × MED = RED]** The "paper2code" keyword namespace is already noisy — going-doer/Paper2Code, PrathamLearnsToCode/paper2code, HKUDS/DeepCode, and now potentially a Claude Code skill all compete for search attention. A new entrant faces branding dilution: even strong technical execution yields low discoverability because "paper2code" is searched 10,000+ times/month but attention disperses across competitors.

3. **[Platform dependency, MED × HIGH = RED]** Papers With Code is owned by Meta. Meta has the indexing infrastructure + code-link repository + benchmark-tracking data to ship a "reproduce this paper" button natively — and Meta has strategic incentive to attract researcher mindshare back after the PyTorch ecosystem commoditization. A PWC native reproduction button absorbs the discovery surface for replication attempts, rendering desktop tools secondary.

4. **[Regulatory, LOW × HIGH = YELLOW]** EU AI Act GPAI downstream obligations (Aug 2026 effective) may classify a paper-to-code tool as a "decision support system" if it generates executable code that researchers rely on — this would trigger transparency obligations under Article 50 (AI-generated content marking). Indie OSS compliance is unclear; could be a HOLD event for EU distribution.

5. **[Scaling, MED × MED = YELLOW]** Paper-to-code requires solving many edge cases (LaTeX equation parsing, dataset-retrieval, library-version compatibility, GPU assumption inference). Each edge case requires sustained engineering attention. The academic reference implementations (going-doer, HKUDS) abandoned packaging precisely because this work is tedious and not publication-producing. An indie author faces the same trap.

## Probability × Impact Matrix

| # | Obstacle | Probability | Impact | Priority |
|---|----------|-------------|--------|----------|
| 1 | PhDs prefer Jupyter/Colab over desktop | High | High | RED |
| 2 | paper2code keyword dilution | High | Med | RED |
| 3 | Papers With Code (Meta) native absorption | Med | High | RED |
| 4 | EU AI Act content-marking obligations | Low | High | YELLOW |
| 5 | Edge-case engineering treadmill | Med | Med | YELLOW |

## Adjacent Market / Tech Shift Threats

- **LaTeX-to-executable-notebook via Overleaf + AI**: Overleaf is the dominant LaTeX writing platform and has AI integration signals (2025-2026). If Overleaf adds "export to runnable notebook" natively, the upstream authoring environment handles the conversion, eliminating the downstream scaffolding tool. Plausible within 18 months.
- **Reproducibility package standards**: If NeurIPS/ICML mandate Docker+dataset reproduction packages, the product surface shifts from "generate scaffolding from PDF" to "validate provided package" — a fundamentally smaller use case with different UX.

## Confidence Level + Falsification Condition

**Confidence**: High — PhD Jupyter preference is well-documented; paper2code keyword noise is verifiable; Meta's PWC strategic interest is structural.
**Falsification**: Obstacles overstated if (a) C24 is reframed as a Jupyter extension rather than a desktop app; AND (b) the branding pivots to a distinctive name (not "paper2code" derivative); AND (c) integration with Papers With Code is positioned as complementary rather than competitive.

## Inversion Check

The obstacles could be overestimated if an Electron-style desktop app proves to be the right form factor for non-researcher users — industry ML engineers (data scientists at non-research companies) often cannot use Colab due to corporate firewalls and data-residency requirements, which creates a large "enterprise ML researcher" segment that prefers local tools. If the product is repositioned for industry ML engineers rather than academic PhDs, the Colab-preference obstacle inverts and becomes an advantage. Additionally, the paper2code keyword noise could be a short-term obstacle — if one entrant (this project) emerges as clearly superior in execution, the category coalesces around it and the noise dissipates, similar to how "Docker" consolidated the container namespace after an initial period of divergence.

## Second-Order Effects

If obstacles are correctly identified, the downstream investigation priorities become: (1) Product Strategist must decide the fundamental form factor (Jupyter extension vs Electron desktop vs VSCode extension vs web service) — this is the single most consequential scoping decision because it determines the target audience and addressable market. (2) UX Strategist must validate with at least 5 PhDs + 5 industry ML engineers whether paper-to-code friction is significant enough to pay attention-cost for a new tool. (3) Branding strategy (Marketing Strategist) must find a distinctive name that escapes the "paper2code" noise — this is not cosmetic work, it determines discoverability in a crowded namespace.
