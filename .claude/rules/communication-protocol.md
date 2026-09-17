---
name: Communication Protocol
description: Inter-agent messages must use the defined format; P2P channels restricted to 4 pairs; broadcasts limited to 4 triggers
---

# Communication Protocol

## Applicability

- Applies to: All agents

## Rule Content

### Primary Model: Coordinator-Relayed via Task Dispatch

Coordinator relay is the primary communication model. By default, all inter-agent communication routes through the Planning Director via the Task tool: the Director dispatches each specialist, receives its EC-1 report, and relays whatever a downstream specialist needs by passing worklog paths in the next dispatch. Agents do not message each other directly under this model. The four peer-to-peer channels and the broadcast triggers below apply ONLY when the optional Agent Teams mode is explicitly enabled in `settings.json` (`env.CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"`); when that flag is absent, treat every P2P channel as a coordinator-relayed exchange and every BROADCAST as a coordinator sequential dispatch.

### Message Format

Every inter-agent message must include these four fields before the message body:

```
From: {agent name}
To: {agent name or ALL}
Type: {HANDOFF | REQUEST | RESPONSE | BROADCAST | REVISION}
Summary: {one-line description of message content}
```

A message without all four fields is malformed and must be rejected by the recipient. Under coordinator relay, these fields ride inside the Task dispatch and report; under Agent Teams mode they head a direct peer message.

### Peer-to-Peer Channels (Agent Teams mode only)

When Agent Teams mode is enabled, direct messaging between agents is permitted only on these 4 channels:
1. UX Strategist → Technical Architect (optional complexity signals, one direction only)
2. Financial Analyst ↔ Operations Planner (cost data exchange, maximum 2 rounds)
3. Risk Analyst → Report Synthesizer (verdict framing, one direction only)
4. Report Reviewer → Report Synthesizer (revision requests, one direction only)

All other agent-to-agent communication must route through the Planning Director. When Agent Teams mode is not enabled, these four exchanges route through the Planning Director instead of firing as direct messages.

### Coordinator-Only Flows

The following actions are exclusively the Planning Director's authority:
- Task assignment and re-assignment
- Stage gate decisions (GO / KILL / HOLD / RECYCLE / CONDITIONAL GO)
- Conflict resolution between agents
- Priority changes
- Interaction mode selection or changes

Agents must not self-assign tasks or advance the pipeline to the next stage without coordinator authorization.

### Broadcast Triggers (Agent Teams mode only)

When Agent Teams mode is enabled, BROADCAST messages (To: ALL) are permitted only for these 4 events:
1. Product Definition document finalized
2. Scope change affecting multiple agents
3. Interaction mode change
4. Critical risk discovered that may invalidate other analyses

No other broadcast triggers are permitted. When Agent Teams mode is not enabled, each of these events is handled by a coordinator sequential dispatch to the affected agents instead of a broadcast.

## Violation Determination

- Message missing any of the four required header fields → Violation
- Under Agent Teams mode, agent sends a direct message to an agent outside the 4 permitted P2P channels → Violation
- Under Agent Teams mode, agent sends a BROADCAST outside the 4 defined trigger events → Violation
- Agent sends a direct peer message or BROADCAST while Agent Teams mode is not enabled instead of routing through the Planning Director → Violation
- Agent self-assigns a task or advances the pipeline without coordinator authorization → Violation

## Exceptions

This rule has no exceptions.
