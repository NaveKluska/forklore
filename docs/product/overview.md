# 1. Product overview

**Who needs this?** A developer switching between coding agents, or teammates working in parallel on the same software, including open-source projects. They need to tell whether a previous conclusion still applies before acting on it.

An agent can search a repository and still miss a discarded experiment. It can find the right decision in a document and miss the change approved while it was working. Reading every conversation would consume context and expose material outside the task.

## One decision, three kinds of knowledge

Imagine a guest paid for an order and never received a receipt. Two agents are investigating in parallel.

| Layer | Evidence in this example | What it changes |
| --- | --- | --- |
| System Component Memory | The order service permits a missing account ID. The receipt lookup expects one. | Trace the dependency at the affected revision. |
| Project Memory | The team approved guest checkout to allow purchases without registration. | Preserve the guest path when considering a fix. |
| Agent Memory | A permitted trace shows the lookup stopped before email delivery. | The second agent can check the lookup before testing the mail sender. |

After a fix, a fresh trace may reach the sender. The old finding can still be true of the previous version and lead to the wrong investigation today. This invented story combines [A4, B1 and C4](../research/problem-map.md). The [evaluation plan](../design/08-evaluation.md) tests both directions.

## Intended experience

- The lead sets up a new or existing project under explicit access rules. A developer should also be able to start alone.
- A teammate connects a development agent from their normal environment through the Model Context Protocol (MCP). The agent can ask what changed, what the team decided and what others tried.
- During a task, a permitted finding could change another agent's next action. A person can inspect the sources, add knowledge, and record the reasons for replacing an earlier decision in the web application.

The proposal pairs an AWS-hosted web application with an MCP server. A web assistant, a potential background organizer and a developer's coding agent have distinct responsibilities. Their implementation is [open](../architecture/02-system.md).

## What needs proof

Can a permitted, version-specific finding improve the next action over Git, search, tests and a maintained handoff? Existing tools overlap with the idea. [Research](../research/README.md) records that overlap and the limits of the evidence. No measured benefit, automatic sharing policy, specific integration partner or final demonstration scenario is established.

[Requirements](requirements.md) | [Decision history](../decisions/README.md) | [Documentation map](../README.md)
