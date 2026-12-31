# Forklo research

**When should another agent's finding change what I do next?** A previous failure can save a wasted retry. After a fix, the same warning can hide the right next step.

The [problem map](problem-map.md) keeps 15 candidate cases from the December 2026 research. These are inputs to planning. The [source register](../sources.md) tracks their origin.

## What the evidence supports

| Evidence | What it helps us test | Limit |
| --- | --- | --- |
| [HTTPX change](https://github.com/encode/httpx/releases/tag/0.28.0), [JupyterLab incident](https://github.com/jupyterlab/jupyterlab/issues/17012) and [fix](https://github.com/jupyterlab/jupyterlab/pull/17013) | Check both the caller and the installed dependency before warning. A merged fix may still be absent from the installed release. | The recorded local check covered constructor arguments only. It established no link to agent behavior. |
| [Stale document report](https://github.com/anthropics/claude-code/issues/87469) and [repeated attempt report](https://github.com/anthropics/claude-code/issues/72745#issuecomment-4865521362) | Separate failure to retrieve a change from failure to act on evidence already supplied. | Individual reports cannot establish frequency or cause. |
| [MemDev-Bench](https://arxiv.org/abs/2610.27524), [VibeMemBench](https://arxiv.org/abs/2609.23570) and [MemTrace](https://arxiv.org/abs/2610.04838) | Include cases where old experience hurts and check evidence against the current revision. | Results from other tasks cannot predict Forklo's performance. |

## Alternatives worth comparing

- **Git, search, tests and a maintained [handoff](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents).** Can someone already choose the right action with these tools? Count human upkeep on both sides.
- **Code search and testing.** Use [Sourcegraph](https://sourcegraph.com/docs/api/mcp) and [downstream pipelines](https://docs.gitlab.com/ci/pipelines/downstream_pipelines/) as references for finding consumers and checking compatibility.
- **Shared memory.** The December review found overlap in [ContextStream](https://contextstream.io/docs/platform/what-gets-remembered) and [Copilot Memory](https://docs.github.com/en/copilot/concepts/agents/copilot-memory). Compare a changed decision on unchanged code, then a changed dependency under the same decision. No comparative trial or advantage is established.
- **Open source.** [Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator/issues/8890), [Dev3](https://github.com/h0x91b/dev-3.0/issues/1150) and [Herdr Memory](https://github.com/jatingargiitk/herdr-memory) suggest tests for stale handoffs, task isolation and missing reports. Integration and contribution remain optional.

## Deferred questions

Compare simple links with a shared vocabulary for relationships, and structured reports with model-assisted organization. For an existing project, use a synthetic conversation to test whether sharing one reviewed finding preserves its source and excludes everything else. Full conversation import is outside this test.

Use the [evaluation plan](../design/08-evaluation.md) for experiment details and [open questions](../open-questions.md) for unresolved choices. Record new evidence with its date, revision, scope, limitations and next check.
