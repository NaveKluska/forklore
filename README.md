# Forklo

A shared memory for developers and the AI agents they work with. Forklo aims to give each agent relevant, up-to-date information for the task in front of it.

**Planning and design** | [Documentation](docs/README.md) | [Where to resume](PROJECT_HANDOFF.md)

## The problem

AI agents on the same project often see only part of it. What they need to know is spread across the code, project documents and separate conversations, and it keeps changing. So an agent may repeat an attempt that already failed, follow a decision the team has since replaced, or change code without knowing what else depends on it.

## Proposed design

Forklo would link three layers of memory.

- **System Component Memory** describes how each component behaves, what it depends on and how it has changed.
- **Project Memory** captures requirements, team decisions and the reasons behind them.
- **Agent Memory** records what agents tried, what worked, what failed and under what conditions.

The goal is to use repository and document changes to judge whether past knowledge still applies, show where requirements and actual behavior differ, and warn an agent when its change could affect other components.

## Planned deliverables on AWS

- A **web application** lets developers create and manage projects, connect repositories, manage memory and permissions, and ask a built-in AI assistant questions that it answers with links to its sources.
- An **MCP server** lets development agents retrieve permitted context and report findings through the Model Context Protocol. Reporting a finding is separate from changing shared memory.

## Team

Nave Kluska and Nitzan Gal, for the Cloud Computing Workshop with AWS at The Academic College of Tel Aviv-Yaffo.
