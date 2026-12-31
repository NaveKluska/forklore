# 2. System responsibilities

**Design input** - The proposal describes a web application and an MCP server on AWS. GitHub supplies code and change evidence. Language model services are an expected dependency. The boxes below describe responsibilities that could share a process or run separately.

```mermaid
flowchart TD
    U["Developer or lead"] --> W["Web application and assistant"]
    A["Development agent"] --> M["MCP server"]
    W --> P["Check identity, project, scope and action"]
    M --> P
    P -->|Read| R["Find evidence for the current task"]
    P -->|Proposal or report| H["Review changes to knowledge"]
    G["Permitted repository and document changes"] --> H
    H -->|If authorized| K["Shared project knowledge"]
    R -->|Only allowed evidence| K
```

**Reading the diagram** - Arrows describe requests or evidence entering a responsibility. The review box leaves the actor and approval rules open. Only a permitted change could become shared knowledge. The diagram is a discussion model, with no network or deployment decisions.

## Follow a request

| Activity | Proposed responsibility | Decision needed |
| --- | --- | --- |
| Connect a project | Check source permissions before reading, keep the selected revision and describe gaps. | Can the lead use an existing agent to discover documents? |
| Answer a task question | Restrict evidence to the caller's scope, then check relevance, version and uncertainty. Let the caller follow the sources. | When does a direct lookup suffice? When does an organizer add value? |
| Receive a finding | Identify its task, conditions, outcome and supporting evidence. Separate a report from authority to change knowledge. | Which findings stay private, require review or become visible immediately? |
| Handle a change | Distinguish observed events from inferred effects. Reassess dependent conclusions and keep the original evidence. | Which updates can come from version control or tests, and when should a live session check again? |

A report from a test agent can contradict a requirement without changing the requirement. A lead's development agent has no agreed exception to the [read boundary](../decisions/README.md#d3-agent-write-boundary).

## Options to compare before choosing

- **Processing** - Contrast direct lookups and structured checks with a model-assisted organizer. Compare work per request, event-driven updates and scheduled batches. A report processed only at day end could miss an active session.
- **Runtime** - Estimate separate workloads for initial preparation, small reads and longer maintenance. Compare short-lived execution and a persistent worker, including idle cost, restart needs and lab constraints. EC2 and Lambda are candidates.
- **Model access** - Mentor guidance prioritized investigating Anthropic. Access, model, interface and quota remain unverified. A separate decision covers embeddings, if needed. Earlier references to Bedrock do not establish lab availability.
- **Access and storage** - Separate identity, authorization, source storage and retrieval. A service name in an earlier draft or an ignore pattern is insufficient grounds to choose a service.

For the workshop, add the actual AWS architecture diagram only after decisions are made. Include network boundaries, compute, data storage, databases and third parties. Link every selection to its workload, tradeoffs, cost assumptions and [decision record](../decisions/README.md).

[Data questions](03-data.md) | [Setup](../design/04-setup.md) | [Open questions](../open-questions.md) | [Documentation map](../README.md)
