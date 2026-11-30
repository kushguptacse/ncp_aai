# Agentic AI fundamentals

**Single-call inference** generates one model response from a given input. An **agentic AI system** coordinates model calls and tools across multiple steps, keeping track of the goal, prior actions, and their results.

## Agent loop

`Observe → plan → act → check the result → continue or stop`

The agent uses feedback to retry a failed step, revise its plan, or pause for human review. **Grounding** ties outputs and decisions to evidence such as retrieved information or tool results.

## Six core components

| Component | Role |
| --- | --- |
| Planning | Breaks a goal into subtasks and decides their execution order. A structured planner makes planning **explicit**. Planning within the model is **implicit**. A **hybrid** approach uses both. |
| Tool use | Reads data or performs actions through APIs, databases, search engines, or code interpreters. |
| Memory | **Working memory** tracks completed steps, pending work, and observed results. **Long-term memory** preserves facts, preferences, or history across sessions. |
| Retrieval and grounding | **Retrieval** finds relevant information through a search index or vector database. **Grounding** uses retrieved information or tool results as evidence for outputs and decisions. |
| Safety and policy | Guardrails filter unsafe outputs, policy checks enforce business rules, and evaluations check behavior and results. |
| Human-in-the-loop (HITL) | Pauses execution and presents the current state to a person when a decision requires approval or judgment. |

## Support ticket example

The agent looks up the customer’s CRM history, retrieves relevant knowledge base articles, and uses them to ground a draft reply. It tracks progress in working memory, checks the draft against support policy, and hands off the ticket with context if it needs human review.

## Why enterprises adopt agents

- **Reliability** improves with checkpoints, retries, and verification of results.
- **Traceability** comes from logging actions, tool calls, and the data used at each step.
- **Integration** lets workflows use existing systems such as CRMs, ERPs, data warehouses, and internal APIs.
