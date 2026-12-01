# C1 — Claude Code Skill Debugger: PR/FAQ Draft

**Status**: Draft, written 2026-04-21. Customer perspective, fictional launch.

**Framework variant**: Custom 5-phase Opportunity Scanning — Software/Service hybrid, Growth market stage, New idea scenario. Tier 1 candidate. Scoring composite 4.27, Novelty 4.2.

---

## Press Release (fictional launch announcement)

### Headline
**`skill-debug` ships v1.0 — the open-source diagnostic that tells you exactly why your Claude Code skill did not trigger, and how to fix it in 90 seconds.**

### Subhead
Claude Code skill authors face a 50-percent activation rate on carefully written skills. `skill-debug` closes the gap by auto-diagnosing the five most common failure modes — description truncation, system-prompt budget overflow, narrative description, competing skill shadows, task-complexity threshold — and proposing a rewritten description with a predicted activation delta. Users report cutting debug time from ~2 hours per stuck skill to under 15 minutes.

### Opening — the customer story

Mei-Lin Chen publishes eight Claude Code skills on skills.sh. Her most recent release, `markdown-cleaner`, was working locally but failing for roughly half her users on identical prompts. She spent three days re-reading her SKILL.md, comparing against other skills that did trigger, and rewriting the description four times — each rewrite shipping blind to production. The fix, when she finally stumbled on it, was that her skill description exceeded 250 characters and silently truncated mid-sentence, orphaning the trigger words. She had no way to see this.

### Customer quote

"Every skill author has that week where you lose three days to a description that reads fine but the model just will not pick it up. `skill-debug` told me within a minute: 'Description truncated at 250 chars. Reordered version with trigger words in first 180 chars predicts activation lift from 43 percent to 89 percent.' That is what I needed in 2023, and what I will reach for every time from now on."
— Mei-Lin Chen, indie developer, 8-skill author on skills.sh

### Body — what the tool does in plain language

`skill-debug` is a command-line diagnostic tool that you run against your own SKILL.md file and a set of prompts that should have triggered it. It reports, per prompt, the specific failure mode (if any), a human-readable explanation, and a counterfactual rewrite of your description with a predicted activation delta. It reads your full installed-skills list to detect system-prompt budget overflow, warns when two skills are shadow-competing for the same trigger, and emits machine-readable JSON so you can wire it into CI. It ships as a 50MB Node.js CLI installable with `npm install -g skill-debug`, runs against your Anthropic API key with strict budget caps, and never sends your prompts to a third-party cloud.

### Creator quote

"I built this because I watched four independent 2026-Q1 blog posts diagnose the same problem by hand and write walkthroughs afterward. That is a distribution of labor that deserves a tool. We are not replacing Anthropic's `/debug` — we are covering the specific gap `/debug` deliberately left: why the skill did not trigger in the first place."
— the creator

### Call to action

```bash
npm install -g skill-debug
skill-debug ./my-skill/SKILL.md --prompts ./test-prompts.txt
```

Repo: github.com/{org}/skill-debug — MIT licensed, two-command onboarding, first diagnostic report in under 5 minutes.

---

## FAQ

### Q1. Why build this instead of waiting for Anthropic to add trigger diagnostics natively?

Anthropic shipped `/debug` in 2026-Q1 and explicitly scoped it to session-level state inspection — not skill-trigger reasoning. When a skill-author publicly asked Daniel San whether `/debug` would cover "why didn't the skill run," Anthropic's answer was an implicit no. Based on Anthropic's historical cadence (6-12 months from community-demand signal to first-party feature), trigger diagnostics may land late 2026 or 2027. We ship now because authors hitting the 50-percent activation problem today cannot wait. When Anthropic does ship first-party diagnostics, we pivot to the remaining gap: cross-host SKILL.md debugging for Cursor, Codex CLI, and Gemini CLI — a surface Anthropic will never build because it is multi-vendor. That is our survival path, designed in from v1.

### Q2. Why open source and not commercial?

Two reasons. First, the target buyer — indie skill author spending ~2 hours per stuck skill — will not pay a subscription for a tool used sporadically. Second, the diagnostic format becomes more valuable when community marketplaces (skills.sh, SkillsMP, BuildWithClaude) adopt it as a pre-publish lint. That requires zero licensing friction and permissive redistribution. A commercial cloud-replay service for long-tail prompt collection — opt-in, privacy-respecting — is a planned v2 revenue tier, but the core CLI stays MIT forever.

### Q3. Who is this NOT for?

This is not for skill consumers — users who install skills via skills.sh but never write their own. If your Claude Code usage is "install `find-skills` and let it run," this tool is noise. It is also not for enterprise ML-platform teams who already use MLflow Skills for evaluation harnesses — MLflow's tracking-server backend gives governance and versioning this tool does not. And it is not for Claude API power-users who build agents directly with the Agent SDK without the SKILL.md layer — there is no skill description to debug in that architecture.

### Q4. What is the minimum setup to get value?

Two commands: `npm install -g skill-debug` then `skill-debug ./SKILL.md --prompt "your test prompt"`. The tool auto-detects your installed-skills list from `~/.claude/skills/`, uses your existing `ANTHROPIC_API_KEY`, and runs 5-10 API calls per diagnostic (typical cost: $0.03-$0.08). First useful diagnostic in under 90 seconds. No YAML configuration, no tracking server, no project scaffold.

### Q5. How is this different from sjnims/cc-plugin-eval?

`cc-plugin-eval` is a trigger-evaluation harness — given your skill and a prompt, it tells you PASS or FAIL. `skill-debug` is a trigger-**explanation** tool — given a FAIL, it tells you which of the five known failure modes applies and proposes a rewrite with a predicted activation lift. They are complementary: run `cc-plugin-eval` in CI to catch regressions, run `skill-debug` at the workbench when a specific skill is broken. We designed our JSON output to be compatible with `cc-plugin-eval`'s test matrix so both tools plug into the same pipeline.

### Q6. What is the biggest limitation I should know about up front?

The diagnostic rubric reverse-engineers Anthropic's trigger algorithm through counterfactual evaluation (running your prompt N times with systematically varied descriptions). This is accurate on the five documented failure modes (~80-85 percent of real-world triggering failures per Wave 1 analysis), but a new failure mode introduced by a silent Anthropic change will take 2-4 weeks to incorporate into the rubric. If Anthropic ships a structural change that redefines skill triggering entirely — for example, replacing description matching with explicit tool-routing — this tool becomes less useful on the Claude Code target, and we will refocus on Cursor/Codex/Gemini which still use description-based matching.

---

## What This Product Is NOT

- **NOT a Claude Code replacement or a Claude Code feature clone.** We do not ship skill authoring, skill installation, or skill execution. We diagnose why an already-installed skill failed to trigger. Rationale: focus — the diagnostic value is lost if we fragment attention across the full skill lifecycle.

- **NOT an LLM-output quality evaluator.** We do not judge whether your skill's output was "correct." That is the job of C3 (Skill Test Harness). Rationale: strategic choice — trigger diagnostics and output evaluation are different analytical surfaces and deserve different tools.

- **NOT an enterprise governance or compliance platform.** We do not emit audit logs, SSO integration, or role-based access control. Enterprise teams needing governance should use MLflow Skills. Rationale: focus — enterprise features dilute the indie-author developer-experience wedge.

- **NOT a monitoring or observability tool for production agents.** We diagnose at the workbench, not in production. Production agent monitoring is Sentrial's (YC W26) territory. Rationale: technical constraint — we require interactive API budget and prompt mutation, which is not acceptable in a production path.

- **NOT cross-model trigger optimization.** We do not suggest "use GPT-5 instead of Claude because your skill description activates better there." Rationale: technical constraint — cross-model comparison requires running N models per diagnostic, which multiplies cost without serving our primary user's Claude-Code-first workflow.

---

## Measurable Outcome (with falsification)

**Claim**: `skill-debug` reduces median skill-debugging time from ~2 hours (manual reading + trial rewrite) to under 15 minutes (automated diagnostic + counterfactual rewrite review).

**Falsification**: The claim is wrong if, on a sample of 50 real skills submitted via an evaluation program, median time-to-fix exceeds 30 minutes OR if the predicted activation delta is accurate (±10 percentage points) on fewer than 70 percent of rewrites. Both are testable with a standard beta program over 90 days.

---

## 10x Test

**Verdict: 10x improvement.** Before-state baseline is 2-hour manual debug loop with no guarantee of a fix (measured on dev.to Oluwawunmi and Ivan Seleznov walkthroughs). After-state is under-15-minutes automated diagnostic with 70-85 percent rewrite accuracy. Time compression factor ~8-12x on the specific task; pain severity shift (coin-flip outcome to deterministic fix) is categorical. SWITCHING COST RISK not flagged.
