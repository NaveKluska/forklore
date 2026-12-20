# Forklore

A shared memory for developers and the AI agents they work with. Forklore collects what is learned during development and gives each agent relevant, up-to-date information for the task in front of it.

## The problem

AI agents on the same project often see only part of it. What they need to know is spread across the code, project documents and separate conversations, and it keeps changing. So an agent may repeat an attempt that already failed, follow a decision the team has since replaced, or change code without knowing what else depends on it.

## How it works

Forklore links three layers of memory:

- **System Component Memory**: how the system is built and how it actually behaves: each component's role, its dependencies and how it has changed.
- **Project Memory**: requirements, team decisions and the reasons behind them, which describe how the system is supposed to work.
- **Agent Memory**: what agents tried, what worked, what failed and under what conditions.

Forklore also tracks changes to the repository and documents. That lets it judge whether past knowledge still applies, show where requirements and actual behavior differ, and warn an agent when its change could affect other components.

## Deliverables

- **Web application**: create and manage projects, connect repositories, manage memory and permissions, and ask a built-in AI assistant questions that it answers with links to its sources.
- **MCP server**: lets development agents read from the shared memory and add findings to it through the Model Context Protocol.

Both run on AWS.

## Team

Nave Kluska and Nitzan Gal, for the Cloud Computing Workshop with AWS at The Academic College of Tel Aviv-Yaffo.
