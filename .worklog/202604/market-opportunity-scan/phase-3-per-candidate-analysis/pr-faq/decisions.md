# Phase 3 Wave 3 PR/FAQ — Decisions

## D1. Customer Quote Personas Are Concrete, Named Archetypes (not anonymized)

**Decision**: Each PR uses a specific hypothetical persona with role + company archetype + workflow context — not "a Claude Code user."

**Rationale**: Working Backwards PR/FAQ works only when the customer is specific enough that the reader can feel the pain. Anonymized personas produce generic quotes; named archetypes produce diagnostic quotes that test product-market fit.

**Application**:
- C1: "Mei-Lin Chen, indie developer who publishes 8 Claude Code skills on skills.sh"
- C3: "Jordan Okonkwo, CTO of a 12-person B2B SaaS, maintaining 5 internal skills used by the engineering team daily"
- C7: "Dr. Priya Raman, second-year CS PhD at a mid-tier university, replicating 3-4 papers per quarter for her lit review"

**Evidence**: Strategic-thinking-patterns.md Working Backwards rule; Wave 1 user-population analyses per candidate.

## D2. C7 PR Scope Narrows to "Self-Contained Papers"

**Decision**: C7 press release explicitly scopes the product to self-contained ML papers with public code + data. The PR does not claim the product reproduces clinical studies, HPC-only work, or proprietary-data papers.

**Rationale**: Risk Wave 2 Inversion Check explicitly surfaces that ~30-40% of arxiv cs.LG is the addressable segment. Pretending the tool works across all papers is marketing fraud and would invite the false-negative-defamation risk. Scoping the customer story to self-contained papers is both honest and gives the 10x Test a defensible foundation.

**Evidence**: Risk Wave 2 c7 Inversion Check + Second-Order Effects (reframe to pre-submission author self-check); Market Wave 1 Falsification Condition (c).

## D3. C1 PR Positions as "Claude Code Skill Debugger" but FAQ Reveals Multi-Host Path

**Decision**: Press release leads with Claude Code branding (matches current user demand signal). FAQ Q1 answers with explicit multi-host roadmap (Cursor, Codex, Gemini CLI) as the long-term survival path.

**Rationale**: Risk Wave 2 names platform dependency as the top RED risk; the product design must communicate resilience to Anthropic absorption from day one, but launching with multi-host branding dilutes the immediate wedge.

**Evidence**: Risk c1 obstacle 1 (Anthropic /debug); Tech c1 architectural proposal (host-agnostic at assertion layer).

## D4. C3 PR Leads with "Jest-for-skills" Framing (borrowed credibility)

**Decision**: Use the "Jest-for-skills" language prominently in both headline and body. Accept the implicit comparison liability.

**Rationale**: The developer audience recognizes Jest as "the ergonomic reference" in JS testing. Borrowing the Jest mental model compresses the product explanation to one sentence. MLflow's framing loses on the ergonomics axis; "Jest" directly claims the ergonomics wedge.

**Evidence**: Tech c3 gap analysis (fluent assertion API as moat); Market c3 evidence 1-5 (MLflow YAML-heavy vs. developer-first wedge).

## D5. Measurable Outcome Format = Before → After + Falsifier

**Decision**: Every PR's measurable outcome has three parts: the before-state number, the after-state number, and a falsification condition.

**Rationale**: Strategic-thinking-patterns.md rule requires falsifiability. Working Backwards PR/FAQ traditionally gives aspirational outcomes; applying the 10x Test forces specificity. This decision ensures the PR is experimentally verifiable, not marketing prose.

**Evidence**: Strategic-thinking-patterns.md 10x Test rule; analysis-output-standard.md Falsification Condition requirement.

## D6. Cross-Candidate Narrative Coherence Note

**Decision**: Flag to Planning Director and Report Synthesizer — C1 and C3 narratively differentiated but target same persona archetype (skill author). Differentiation relies on temporal moment (reactive debug vs. proactive test). When Marketing Strategist produces go-to-market positioning, this differentiation needs preservation; if both marketed to the same audience with overlapping pitches, cannibalization risk returns.

## D7. C7 Scope Honesty Warning

**Decision**: The PR/FAQ narrowly scopes to self-contained papers per Risk Inversion Check. If Risk Analyst's final risk synthesis (Phase 4) re-broadens scope, the PR/FAQ must be revised — current draft would become marketing fraud under broader scope.

**Evidence**: Risk c7 Inversion Check; Market c7 Falsification Condition.
