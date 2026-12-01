## Candidate C11 — Portable Agent Folder Standard + Reference Implementation

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 2 (mid-depth technical analysis).

**Market context absorbed**: Wave 1 classified demand as MODERATE with latent signals — 60k+ OSS projects adopt AGENTS.md; affaan-m/everything-claude-code at 82k stars; OSS Insight calls Agent Skills "transitional layer." Technical prioritization therefore focuses on standard-setting rather than feature completeness — the winning play is a clean spec that others adopt.

### Existing Implementation Inventory

| Player name | Type | License | Architecture summary | Star count | Last release | Governance |
|---|---|---|---|---|---|---|
| [agentsmd/agents.md](https://github.com/agentsmd/agents.md) | OSS spec | Per repo | AGENTS.md single-file guidance spec; 60k+ files across GitHub | ~3-5k | Very active 2026 | Community governance |
| [agentsfolder/spec](https://github.com/agentsfolder/spec) | OSS spec | Per repo | `.agents/manifest.yaml` directory spec with profiles/scopes/overlays; aims at multi-agent coverage | Low (new) | 2026 | Community |
| [codejunkie99/agentic-stack](https://github.com/codejunkie99/agentic-stack) | OSS ref impl | Per repo | Four-layer memory (working/episodic/semantic/personal), 5 seed skills, adapters for 8 harnesses, nightly staging cycle | 602 | Active 2026 | Single maintainer |
| affaan-m/everything-claude-code | OSS harness | Per repo | Large cross-harness agent system — adjacent to portable folder but Claude-Code-anchored | 82k | Active 2026 | Single maintainer + community |
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | OSS runtime | Apache-2.0 | `npx skills` shell-based skill runtime; multi-host install but not portable state | ~2-3k | Active 2026 | Vercel Labs |

**Verification**: Two spec efforts already exist (agentsmd, agentsfolder/spec). codejunkie99/agentic-stack is the closest reference implementation for stateful portability specifically. This is a crowded category, not an empty one — but no spec has locked in as definitive, which is the C11 window.

### Gap Analysis

- **State portability, not only config**: AGENTS.md covers project instructions. `.agents/` (agentsfolder/spec) covers configuration. Neither fully addresses persistent memory + skill-trigger state + conversation-history lineage portability.
- **Adapter maturity**: agentic-stack has eight harness adapters but each is a thin shim. Production-grade adapters need bidirectional sync (Claude Code's memory writes must flow back into the canonical `.agent/`).
- **Conformance testing**: No test suite exists to verify "this folder conforms to the spec" — essential for interop guarantees.
- **Migration ergonomics**: `./agent migrate claude-code cursor` doesn't exist. Users hand-edit.
- **Schema versioning**: Neither spec has a well-defined SemVer for evolution; adopters fear lock-in to a v0 schema.

### OS-C Feasibility Verification

Dev env sketch: `git clone && pnpm install && npx agent-folder validate <path>`; Node 20+; TypeScript + Python for adapter scripts; 6-10 steps total. Reference spec is markdown + JSON Schema.

**Verdict: YES — PASS.** Trivial setup. This is a spec-plus-tooling project with low technical complexity.

### Technical Difficulty Assessment

Core challenges:

1. **Semantic preservation across hosts (MEDIUM-HARD)**: Claude Code auto-triggers; Cursor explicitly invokes; Codex falls between. A portable skill must serialize intent while each host's adapter applies host-appropriate triggering behavior.
2. **Memory conflict resolution (MEDIUM)**: When two hosts write to the same working-memory slot, last-write-wins fails. Needs a simple vector-clock or CRDT-lite approach.
3. **Adapter maintenance burden (MEDIUM)**: Host APIs change; adapters drift. Automated integration tests per host per release is the only defense.
4. **Spec politics (NON-TECHNICAL but load-bearing)**: Adoption depends on community coordination. GitHub as neutral ground, OSS foundation membership, or reference-implementation quality can tilt this.

**Required expertise**: TypeScript/Python, JSON Schema, multi-host agent SDK familiarity, community facilitation.

**Estimated MVP effort ranges** (internal estimate):
- Spec + conformance suite: 3 weeks / 5 weeks / 9 weeks
- Reference implementation (4 hosts): 4 weeks / 7 weeks / 12 weeks
- Migration CLI + docs: 2 weeks / 4 weeks / 7 weeks
- **Total MVP**: ~9 weeks / 16 weeks / 28 weeks.

### Model Dependency Tag

**N/A (non-LLM at its core).** The spec and tooling itself is schema-and-adapter work with no frontier-model dependency. Optional LLM-assisted "port my state from Cursor to Claude Code" feature could use any model; Gemma 3n / Phi-4 sufficient.

### Architectural Proposal (sketch)

- **Canonical schema**: `.agent/manifest.yaml` (version, defaults, enabled skills) + `.agent/memory/{working,episodic,semantic,personal}/` + `.agent/skills/` + `.agent/protocols/` (guardrails).
- **Adapter plugin interface**: `@agent-folder/adapter-claude-code`, `@agent-folder/adapter-cursor`, etc., each ≤300 LOC doing bidirectional sync.
- **Conformance CLI**: `agent-folder validate` checks schema; `agent-folder sync --host claude-code` applies one direction; `agent-folder diff --host-a cursor --host-b codex` shows drift.
- **Versioning**: SemVer with explicit deprecation windows and migration utilities `agent-folder upgrade v0.3→v0.4`.
- **Interop stance**: embrace existing AGENTS.md — the `.agent/AGENTS.md` file is a first-class citizen; skills are `.agent/skills/<name>/SKILL.md` co-compatible with Claude Code.

### Confidence Level

**Medium.** Technical feasibility is high, adoption dynamics are the real risk. agentsmd and agentsfolder/spec both already exist — any new spec must co-opt or out-organize them.

### Falsification Condition

The gap assessment is wrong if (a) agentsfolder/spec reaches critical mass (≥10 host adapters, ≥500 real project adoptions) within 6 months, OR (b) GitHub/Anthropic/OpenAI announces a first-party portable-state standard, OR (c) agentic-stack evolves its 8-adapter base into a de facto reference implementation with ecosystem funding.

### Inversion Check

The gap could be smaller under three conditions. First, agentsfolder/spec has already formalized profiles/scopes/overlays — if they add conformance tests and adapters rapidly, the C11 wedge closes. Second, host vendors may actively resist portability (lock-in preserves DAU) and simply refuse to expose the APIs adapters need, rendering any spec cosmetically portable but operationally broken. Third, developers may tolerate per-host duplication because they only switch hosts at project boundaries — the "sync across hosts in real time" premise may be an over-solved problem for the actual user population.

### Second-Order Effects

If the gap assessment is correct and a spec locks in, three patterns emerge. First, the spec's schema shape becomes infrastructure that other candidates plug into: C1's debugger reports can be stored under `.agent/diagnostics/`; C3's tests under `.agent/tests/`; C5's supply-chain lockfile under `.agent/security/`. A single spec upgrades the cross-candidate integration surface. Second, marketplace discovery (skills.sh, SkillsMP) gains a new hook — "install this skill into your `.agent/`" becomes a one-click action because the target path is standardized. Third, the standard-setting motion typically earns the author a governance-seat reputation (similar to how Ryan Dahl earned one with Node.js) that compounds across future OSS work — attention-wise high even if commercial capture is thin.
