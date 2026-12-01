## Candidate C35 — Code Archaeology (LLM-Driven Legacy System Understanding Agent)

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth).

**Market context absorbed**: Wave 1 STRONG (enterprise) / MODERATE (OSS indie) — COBOL runs $3T/day transactions; 43% global banking; Anthropic's COBOL announcement dropped IBM 13%; ICSE 2026 FinanSE workshop. Technical prioritization emphasizes (1) long-context ingestion of legacy codebases (COBOL/VB6/Delphi), (2) domain-model extraction rather than direct code translation, (3) onboarding document generation format.

### Existing Implementation Inventory

| Player name | Type | License | Architecture summary | Star count | Last release | Governance |
|---|---|---|---|---|---|---|
| [IBM/watsonx-code-assistant](https://github.com/IBM/watsonx-code-assistant) | Closed core (GitHub repo is wrapper) | Proprietary | ADDI scanner + Metadata DB + Refactoring Assistant + Granite LLM | ~100-500 (public) | Active 2026 | IBM |
| [Azure-Samples/Legacy-Modernization-Agents](https://github.com/Azure-Samples/Legacy-Modernization-Agents) | OSS sample | MIT | COBOL→Java Quarkus agents using Microsoft Agent Framework | ~500-1.5k | Active 2026 | Microsoft |
| [Kodesage](https://kodesage.ai/) | Closed commercial | Proprietary | COBOL, Oracle Forms, PowerBuilder, SAP, PL/SQL understanding; VPC/on-prem | N/A | Active 2026 | Kodesage |
| [pdavis68/RepoMapper](https://github.com/pdavis68/RepoMapper) | OSS | Per repo | Tree-sitter + PageRank code map; MCP server; useful substrate | ~500-1k | Active 2026 | Single maintainer |
| [yamadashy/repomix](https://github.com/yamadashy/repomix) | OSS | MIT | Repository packaging for LLM context; widely used | 10-15k | Very active | Single maintainer |
| Anthropic Claude Code (COBOL capability) | Closed | Proprietary | Feb 2026 announcement; reads and refactors COBOL | N/A | Active | Anthropic |

**Verification**: No dedicated OSS "legacy code archaeology agent" product exists. Azure Samples is task-specific (COBOL→Java). Kodesage and IBM Watsonx are closed commercial. The OSS wedge is at the "understanding-first" layer before any consulting engagement.

### Gap Analysis

- **Domain-model reverse-engineering**: Azure Samples transpiles; IBM refactors. Neither produces the "this program implements the following business rules, with these invariants" Markdown document that a new developer reads first.
- **Multi-language legacy coverage**: No OSS tool simultaneously handles COBOL + VB6 + Delphi + AS/400 RPG + PowerBuilder. Each has its own parser requirement.
- **Copybook / INCLUDE resolution**: COBOL copybooks and VB6 `.bas`/`.frm` modules share state across thousands of files; naive flat ingestion loses this structure.
- **JCL / deployment script analysis**: Business logic often lives in JCL job flow, not just source. No OSS tool reads JCL as first-class input.
- **Onboarding-document template**: "Top 50 things a new dev should know" is a product format not a framework — no tool has settled on a canonical schema.
- **Change-impact mapping**: For "I'm modifying this COBOL paragraph — what downstream programs break?" no OSS tool exists; this is core consulting IP.

### OS-C Feasibility Verification

Dev env: `git clone && uv pip install -e '.[dev]'`; Python 3.11+; optional Tree-sitter grammars for COBOL (`tree-sitter-cobol`), VB6, Delphi, etc.; test with sample `examples/vintage-cobol-banking.cbl`. 5-7 steps.

**Verdict: YES — PASS for OSS contribution setup**, but **BORDERLINE for realistic testing** — legal access to real legacy codebases is restricted. Contributors can test on synthetic or open-source legacy samples (GnuCOBOL examples, old VB6 shareware) but full-scale validation requires enterprise contacts.

### Technical Difficulty Assessment

Core challenges:

1. **Long-context ingestion (MEDIUM-HARD)**: Legacy codebases are 10M-100M lines. Requires Gemini 3 / Claude 4 / GPT-5 long-context (1M+) plus hierarchical chunking plus agent-orchestrated "read this module, summarize, then reason across summaries."
2. **Parser breadth (MEDIUM)**: COBOL (dialects: IBM Enterprise, Micro Focus, GnuCOBOL), VB6, Delphi (DFM + Object Pascal), RPG — each needs a grammar. Tree-sitter community has partial coverage; gaps require GNU or homegrown parsers.
3. **Domain-model extraction (HARD)**: Inferring business rules from source is inherently lossy; invariants may live in comments, database schemas, or tribal knowledge. LLM can produce plausible hypotheses but marking confidence levels is essential to avoid hallucinated-rule liability.
4. **Copybook / INCLUDE graph (MEDIUM)**: Static analysis to resolve cross-file references before chunking; well-defined problem.

**Required expertise**: Python + long-context LLM SDK, compiler/parser literacy (Tree-sitter, ANTLR), legacy-language familiarity (huge moat — few AI/LLM devs know COBOL), MLOps.

**Estimated MVP effort ranges** (internal estimate):
- Core ingestion + agentic analysis: 6 weeks / 11 weeks / 18 weeks
- Domain-model extraction + onboarding doc: 4 weeks / 8 weeks / 14 weeks
- Parser breadth + copybook resolution: 4 weeks / 7 weeks / 12 weeks
- **Total MVP**: ~14 weeks / 26 weeks / 44 weeks — order-of-magnitude: two quarters.

### Model Dependency Tag

**Closed-only for quality-competitive performance.** Frontier long-context reasoning (1M+ effective) is load-bearing; Claude 4 Sonnet and Gemini 3 Pro lead here. Open models (Llama-3.3-70B 128k, Qwen-2.5 128k) saturate at the context threshold legacy codebases require. Load-bearing frontier capability: million-plus effective context with needle-in-haystack reasoning over business logic cross-references. Open degradation is severe.

### Architectural Proposal (sketch)

- **Parse layer**: multi-grammar Tree-sitter + extensions (jcl, cobol, vb6, pascal) feeding a normalized AST graph.
- **Hierarchical summarization**: agent-orchestrated summaries at file, module, system levels stored in a local SQLite + vector DB.
- **Domain-model extractor**: per-module LLM pass producing `{business_rule, confidence, source_evidence, invariants}`; uncertainty preserved.
- **Onboarding document generator**: Markdown template "What This System Does / Top 50 Concepts / Known Fragilities / Data Flow" assembled from extracted facts.
- **Change-impact graph**: call-graph + data-flow + JCL-flow merged into a queryable graph exposing `blast_radius(paragraph_x)`.
- **Local-first operation**: no source leaves the machine; cloud LLM is optional and configurable per-file so sensitive files stay local.

### Confidence Level

**Medium-High.** Technical substrates exist (Tree-sitter, Gemini/Claude long-context, RepoMapper patterns). Main risks are legal/data-access for realistic validation and the legacy-language parser breadth.

### Falsification Condition

Gap assessment is wrong if (a) IBM/Microsoft/Kodesage open-sources a lightweight tier absorbing the indie use case, OR (b) Anthropic ships a first-party COBOL skill for Claude Code that covers domain-model extraction, OR (c) a consulting firm (Accenture, TCS) open-sources their internal legacy-analysis tooling as a developer-relations move.

### Inversion Check

The gap could be smaller under three conditions. First, Microsoft's Azure-Samples/Legacy-Modernization-Agents is already in MIT and actively maintained — if Microsoft adds a domain-model mode, the wedge closes. Second, the indie OSS audience for COBOL analysis is structurally small (legacy-system engineers are not on GitHub); attention-wise this candidate has a ceiling even with technical excellence. Third, the true customer value lives in enterprise consulting engagements; an indie OSS reference implementation may be cherry-picked and never commercially compensated.

### Second-Order Effects

If the gap assessment is correct, three patterns emerge. First, the onboarding-doc schema becomes a standard template for technology due diligence in M&A / divestitures — a high-value use case well beyond modernization. Second, the parser breadth (COBOL + VB6 + Delphi + RPG) becomes shared infrastructure across any "legacy LLM tool" — potentially an anchor OSS contribution that future legacy-AI startups build on. Third, a successful demo (LLM explains a 30-year COBOL system in 30 minutes) is high-leverage trade-press content: American Banker, Finextra, and IEEE Software would cover it, generating attention disproportionate to GitHub stars and positioning the author for enterprise consulting side work that compensates for the indie-audience limitation.
