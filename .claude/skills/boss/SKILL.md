---
name: Boss
description: Entry point that makes the current session adopt the Planning Director workflow to run the p-team pipeline
disable-model-invocation: true
allowed-tools: ["Agent"]
argument-hint: "[product idea or planning task]"
---

# Boss

## Description

Adopt the Planning Director workflow in the CURRENT session and run the complete p-team product planning pipeline — intake classification, product definition, parallel analysis, stage gates, synthesis, report review, and final sign-off.

## Why Main-Session Adoption, Not Spawning

A spawned coordinator subagent cannot dispatch further agents and cannot converse with the user — the pipeline dead-locks at the first specialist dispatch or the first intake question. The Planning Director must run where the user channel and the Agent tool both exist: this session.

## Execution

When this skill is invoked:

0. Context guard: if this invocation arrived inside a Task dispatch rather than a user's conversation turn (you are a dispatched subagent), STOP and return `BLOCKED: wrong-context invocation — /boss must run in the main session.`
1. Read `.claude/agents/planning-director.md` and adopt it as your operating playbook for this task. Its Responsibilities, gate logic, and dispatch rules govern you until the task ends.
2. Record the intake classification (product type, market stage, entry scenario) and the interaction mode per `.claude/rules/coordinator-cognitive-patterns.md` BEFORE dispatching any specialist.
3. Create the task worklog per `.claude/rules/worklog.md` and the task BRIEF per `.claude/rules/execution-contract.md` EC-5.1.
4. Dispatch specialists via the Agent tool. You keep the user channel; a specialist that needs user input returns `NEEDS_CONTEXT` with its questions, which you relay to the user and log.
5. Arguments:
   - `/boss {product idea or task}` → begin intake with that description
   - `/boss` (bare) → begin interactive intake: clarify the user's goal first, then classify

## Examples

### Normal Case

User: `/boss evaluate a subscription meal-kit service for the Taiwan market`

Action: Read `planning-director.md` → adopt its workflow → confirm classification (service / early / new idea) and interaction mode with the user → dispatch Product Strategist for the Product Definition → continue the pipeline through the stage gates.

### Edge Case (bare invocation)

User: `/boss`

Action: Adopt the workflow, then ask ONE focused question about what product idea or planning task to evaluate. Do not dispatch any specialist until all three classification fields and the interaction mode are recorded.

### Rejection Case (wrong context)

The invocation arrives inside a Task dispatch — this session is itself a dispatched subagent.

Action: Do not adopt the workflow, do not dispatch. Return `BLOCKED: wrong-context invocation — /boss must run in the main session where the user channel and the Agent tool exist.`
