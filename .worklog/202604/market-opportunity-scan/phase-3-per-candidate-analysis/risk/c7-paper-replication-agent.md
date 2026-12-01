# Candidate C7 — Scientific Paper Replication Agent

## Non-Obvious Obstacles (paranoid scan)

1. **[Social / Legal, HIGH × HIGH = RED]** Academic publishing norms reject agent-generated artifacts as non-citable. NeurIPS, ICML, and ICLR 2025-2026 policies restrict LLM use in peer review and limit LLM-as-coauthor status. An agent-produced replication report is positioned as an unvetted secondary source — even if technically accurate, community institutions will not treat it as authoritative. This means the tool's output cannot enter the citation graph, which collapses the "digital asset" motivation for Willy. Compare: `black-box-lemon/code2paper` and similar 2024 tools were technically working but academic adoption stalled on the "we cannot cite this" barrier.

2. **[Regulatory, MED × HIGH = RED]** EU AI Act GPAI downstream obligations (Aug 2026 effective) may require the replication agent's outputs to include model-card disclosure, training-data provenance, and classification-decision explanation. For an OSS project that hits >10M Claude API calls cumulatively (plausible within 12 months for a popular replication tool), the GPAI-downstream-provider obligations under Article 55 could trigger — requiring technical documentation the indie author cannot feasibly produce solo. The obligation may not apply to strictly-non-commercial OSS, but this is ambiguous in the current text.

3. **[Ecosystem, MED × HIGH = RED]** Papers With Code is now a Meta-owned property and has index-side leverage. If PWC ships a "replicate this paper" button natively (they already have the index, the code links, and the evaluation metadata), it absorbs the primary discovery surface for replication attempts. An indie OSS replication agent cannot compete with PWC distribution, which reaches every paper-download event.

4. **[Scaling, HIGH × MED = RED]** Replication is fundamentally long-horizon with compute costs that scale with paper complexity. A single successful ML paper replication can consume hundreds of GPU-hours. An indie OSS tool without sponsored compute cannot offer "paste URL, get replication" as a service — the tool must either (a) run locally on the user's hardware (most PhDs don't have the GPUs) or (b) route through cloud compute providers (Modal, Runpod) at per-user cost. Either path introduces friction the tool cannot control.

5. **[Governance, MED × MED = YELLOW]** Scientific replication errors have asymmetric downside: false-negative replications (tool says paper fails, paper actually reproduces) damage original authors' reputations, which creates legal liability exposure under defamation-tort frameworks in some jurisdictions. A wrong "this paper did not reproduce" output could generate a cease-and-desist from a paper author or their institution. This is not hypothetical — 2023 retraction-signal tools faced similar pushback from authors claiming false-positive retraction flags.

## Probability × Impact Matrix

| # | Obstacle | Probability | Impact | Priority |
|---|----------|-------------|--------|----------|
| 1 | Academic non-citability | High | High | RED |
| 2 | EU AI Act GPAI downstream obligations | Med | High | RED |
| 3 | Papers With Code (Meta) native absorption | Med | High | RED |
| 4 | Per-replication compute cost structure | High | Med | RED |
| 5 | False-negative replication liability | Med | Med | YELLOW |

## Adjacent Market / Tech Shift Threats

- **Mandatory reproducibility packages collapse the "from scratch" task**: If NeurIPS/ICLR adopt mandatory Docker-plus-dataset submission requirements by 2027 (under discussion per 2025 task forces), the product shifts from "replicate from PDF" to "verify provided package" — a fundamentally smaller and different problem. The reasoning capability the tool is optimizing for becomes under-utilized.
- **Frontier lab exit absorbs indie OSS**: Anthropic AI-for-Science and OpenAI Deep Research both have replication capabilities on their internal roadmaps. If either ships a first-party agent branded for reproducibility (plausible 2026-Q4 or 2027-Q1), the OSS indie project loses narrative momentum and academic users default to the branded tool for citability reasons.

## Confidence Level + Falsification Condition

**Confidence**: High — academic non-citability is historically verified across multiple tool generations; EU AI Act timing is statutory; compute cost structure is mathematical.
**Falsification**: Obstacles overstated if (a) a major conference (NeurIPS 2026+) explicitly sanctions agent-generated replication reports as supplementary-material-acceptable; AND (b) the tool's scope is scoped to self-contained papers with explicit code+data (~30-40% of arxiv cs.LG submissions), which sidesteps the compute-cost obstacle.

## Inversion Check

The obstacles could be overestimated if academic publishing institutions are themselves under pressure to adopt agent-assisted verification — the Nature reproducibility-crisis 2024 citation + ICLR 2025 workshop tracks suggest a genuine opening for agent tools despite current citation-gate friction. If a senior researcher (e.g., a well-published AI-for-Science advocate like Kaiming He or Bengio) publicly endorses agent-generated replication as a legitimate tool category, the social-authority barrier could collapse within 12 months, revalidating the market. Additionally, the non-citability obstacle may apply to "final scientific claims" but not to "pre-submission author self-check" — an OSS tool positioned as an author's internal QA before paper submission sidesteps the citation-graph problem entirely, which could be a productive reframe of the scope.

## Second-Order Effects

If obstacles are correctly identified, the downstream investigation priorities become: (1) Product Strategist must decide between "researcher-facing replication assistant" (non-citable, pre-submission tool) versus "peer-review-supplement tool" (citable, institutional buy-in required) — these are fundamentally different products and the scoping decision determines whether the tool aims for academic institutions or academic individuals. (2) Technical Architect must estimate whether the agent can run on a user's local GPU for self-contained papers (scope-limited to ~30-40% of arxiv cs.LG with public code+data) or requires cloud-subsidized compute that the indie author cannot offer — this is build-vs-buy for compute infrastructure. (3) Risk of EU AI Act classification needs legal review, because indie OSS with EU users may become a quasi-downstream-provider under Article 55 if the tool is widely distributed — this is the exact compliance question that AI-for-Science projects in 2026-H2 will need to answer and the answer is not yet legally settled.
