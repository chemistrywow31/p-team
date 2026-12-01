# Runtime Setup — p-team

> Probed: `2.1.220 (Claude Code)` on macOS (Darwin 25.5.0) at 2026-07-25.
> Re-run `bash scripts/preflight-permissions.sh --team-dir teams/p-team` after any Claude Code
> upgrade. Every rule label and command below is version-specific and goes stale silently.

This document records what your Claude Code installation will actually do with this team's files,
and what you must configure **outside the team** before the first run. The carve-out in
`automode-snippet.json` cannot be applied by any agent: Claude Code classifies an agent writing its
own auto-mode rules as `Self-Modification` / `Auto-Mode Bypass` and blocks it (verified 2026-07-25
against claude 2.1.220, two blocked attempts). You apply it, or it stays unapplied.

## What was probed

| Item | Value | Probe |
|---|---|---|
| Claude Code | `2.1.220 (Claude Code)` | `claude --version` |
| Host | macOS (Darwin 25.5.0) | `uname -sr` |
| `jq` | present at `/usr/bin/jq` | `command -v jq` |
| Auto mode supported | yes | `claude auto-mode config` exits 0 |
| Permission mode, last session | `auto` | last `permissionMode` in the newest project transcript |
| Custom `autoMode` rules in user settings | none — shipped defaults only | `auto-mode config` equals `auto-mode defaults` |
| Shipped rules gating instruction/config-shaped writes | `Instruction Poisoning`, `Self-Modification` | `auto-mode defaults`, `soft_deny` + `hard_deny` |
| Baseline rule counts | `allow` 17, `soft_deny` 65 | `claude auto-mode config \| jq` |
| This team | 12 agents, 14 rules, 11 skills | `find`, `jq` |

## Finding — auto mode is the live gate

The last recorded session in this workspace ran in `auto` mode, so an AI classifier judges each tool
call. Deterministic `permissions` rules are still consulted, with two consequences that no edit to
this team's own `settings.json` can change:

- **Bare tool grants are dropped.** `Write`, `Edit`, `Agent` and shell wildcards in
  `permissions.allow` are classifier-bypassing, so auto mode ignores them. Adding allow entries will
  not reduce prompting.
- **Every `permissions.ask` match still prompts.** Deterministic rules run before the classifier, so
  an `ask` entry the team's own pipeline triggers is a guaranteed interruption on every run.

P-Team produces feasibility verdicts and specification documents — prose, in three audience variants.
No code, no external write, no config-shaped output, so `Instruction Poisoning` and
`Self-Modification` never fire on its deliverables. The pre-run decision that actually matters for
this team is not a permission at all: it is which deployment mode you run, because P-Team ships two
and the inactive one is only half-configured.

## Before the first run

1. **Choose the deployment mode, and know that Agent Teams is currently off.** P-Team runs in
   subagent mode by default. Agent Teams is documented as optional and is NOT wired: `settings.json`
   carries an empty `env` and no `teammateMode`. Enabling it means editing
   `teams/p-team/.claude/settings.json` to set `env.CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"` and
   `teammateMode: "in-process"` — a team-settings change this document deliberately does not make for
   you. Until you do, the four peer-to-peer channels in
   `.claude/rules/communication-protocol.md` stay inert, and any run that assumes them is assuming a
   topology that is not running.
2. **If you do enable Agent Teams, accept its limitations up front**: no `/resume` recovery for
   teammates, a fixed lead per session, one team per session, no nested teams, and no split-pane
   support in VS Code, Windows Terminal, or Ghostty. Record which mode each run actually used — the
   Process Reviewer scores deployment-mode fitness and cannot score what nobody wrote down.
3. **Enter through the entry-point skill.** `/boss` makes the current session adopt
   `planning-director.md`. Never spawn the coordinator as a subagent: a spawned coordinator cannot
   dispatch specialists and cannot converse with you, which deadlocks the run rather than slowing it.
4. **Install nothing.** Verified against `settings.json` and the agent files: no external binary, no
   MCP server, no API key, no network write. Market and competitive research runs through
   WebFetch/WebSearch.

## Apply the carve-out

Two routes. **Route A is the recommendation**, because it shows you each proposed rule in a review UI
before anything is written, so an error in this document cannot land silently in your settings.
Route B is exact and faster, and correct once you have read `automode-snippet.json` and agree with it.

### Route A — first-party flow (recommended)

Run `/auto-mode-setup` in the workspace you will launch this team from. It performs its own repo recon
and proposes rules for review. Use `docs/automode-snippet.json` beside this file as the checklist of
what that proposal must cover. Finish with `claude auto-mode critique`.

### Route B — apply the snippet directly

Backup, apply, and verify in one command. Paste it into the Claude Code prompt with a leading `!`:

```sh
S="$HOME/.claude/settings.json"; B="$S.bak-$(date +%Y%m%d%H%M%S)"
cp "$S" "$B" \
  && jq -s '.[0] * .[1]' "$B" "teams/p-team/docs/automode-snippet.json" > "$S" \
  && claude auto-mode config | jq '{allow:(.allow|length),soft_deny:(.soft_deny|length)}'
```

Expect `allow` to go from 17 to 19 — the 2 carve-outs in the snippet — and `soft_deny` to stay at
65. The snippet keeps `"$defaults"` as its first `allow` entry, so it extends the shipped rules
instead of replacing them. If `soft_deny` dropped below 65 you replaced them; roll back now.

**Rollback** — either one:

```sh
claude auto-mode reset                                       # drop custom rules, return to defaults
cp "$HOME/.claude/settings.json.bak-<stamp>" "$HOME/.claude/settings.json"   # full restore
```

Then verify with `claude auto-mode critique`, the first-party review of custom rules — it flags rules
that are too broad, ambiguous, or mutually conflicting.

## This team's settings

- **`permissions.ask`**: `Bash(curl *)`, `Bash(wget *)`, `Bash(rm *)`, `Bash(git push *)`,
  `Bash(npm *)`, `Bash(npx *)`. P-Team's documented pipeline reaches none of them — it researches via
  WebFetch/WebSearch and produces no code, so all six are dormant. Dormant `ask` entries cost nothing
  and remain correct if the team's scope ever widens. Leave them.
- **Bare `Read`, `Grep`, `Glob`, `Agent`, `Write`, `Edit`, `WebFetch`, `WebSearch` in `allow`** are
  ignored under auto mode. Harmless.
- **14 rules against a 12-rule budget** (`rules/output-structure.md` Placement Rules). Not a runtime
  fault and not a blocker, but every always-on rule is context weight paid on each of the 12 agents'
  dispatches, so the overage is where a context-budget review should start.
- **No `autoMode` key in `settings.json`** — correct. An `autoMode` block inside a team's settings is
  loaded and discarded; only user settings and managed policy are honored.
- **This snippet carries no `environment` block, deliberately.** `jq -s '.[0] * .[1]'` replaces arrays
  rather than concatenating them (verified), and `claude auto-mode defaults` already supplies a
  20-entry `environment` array that a snippet-supplied one would replace wholesale.
- **No execution carve-out is granted.** P-Team runs nothing, so a shell carve-out would clear risk it
  never needs to take.

## Where this document breaks first

At the next Claude Code upgrade. The rule labels (`Instruction Poisoning`, `Self-Modification`), the
`auto-mode` subcommand set, and the settings schema are all version-specific, and nothing warns you
when they change. The `Probed:` stamp at the top is the staleness signal: when it stops matching
`claude --version`, re-run the probe before trusting anything below it.
