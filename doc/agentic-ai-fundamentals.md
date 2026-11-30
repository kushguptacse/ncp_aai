# Agentic AI fundamentals

**Single-call inference** generates one model response from a given input. An **agentic AI system** coordinates model calls and tools across multiple steps, keeping track of the goal, prior actions, and their results.

## Agent loop

`Observe → plan → act → check the result → continue or stop`

The agent uses feedback to retry a failed step, revise its plan, or pause for human review. **Grounding** ties outputs and decisions to evidence such as retrieved information or tool results.

## Core components

| Component | Role |
| --- | --- |
| Planning | Breaks a goal into subtasks and decides their execution order. |
| Tool use | Performs actions through APIs, databases, search, or code execution. |
| Memory | Retains task context in the short term and can preserve knowledge across sessions. |
| Safety checks | Enforce policies and verify that actions or outputs meet task criteria. |
| Human-in-the-loop | Pauses execution for decisions that require human approval or judgment. |

## Why enterprises adopt agents

- **Reliability** improves with checkpoints, retries, and verification of results.
- **Traceability** comes from logging actions, tool calls, and the data used at each step.
- **Integration** lets workflows use existing systems such as CRMs, ERPs, data warehouses, and internal APIs.
