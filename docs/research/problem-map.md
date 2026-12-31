# Problem map

These cases suggest tests. Their inclusion leaves feature scope open. Examples are illustrative unless marked **reported** or **limited check**. A report describes someone else's observation. A limited check covers only the behavior named.

**Follow one case through all three layers.** A guest pays and gets no receipt. B1 explains why registration must stay optional, A4 identifies the account lookup, and C4 shows when investigating email delivery makes sense again.

## System Component Memory

| ID | Example | What would distinguish a useful answer? |
| --- | --- | --- |
| A1 | An agent starts a second email helper. | Find the existing helper and verify its behavior. Repeat when it lacks a required feature. |
| A2 | **Reported** - [JupyterLab passed an option removed by HTTPX](https://github.com/jupyterlab/jupyterlab/issues/17012). **Limited check** - only constructor acceptance was tested locally. | Compare the old caller with HTTPX 0.27.2 and 0.28.0, then a corrected caller. Flag the incompatible pair and state when the installed version is unknown. |
| A3 | **Reported** - [one agent undid another agent's edits](https://github.com/openai/codex/issues/10681). | Refresh before editing. Preserve a concurrent change to the same function without blocking an unrelated edit. |
| A4 | The order component permits a missing account number. The receipt component still requires one. | Trace the lookup and compare guest and registered orders against the same revision. |
| A5 | A renamed spreadsheet column breaks a price import. | Trace the consuming field. Compare renaming that column with renaming an unused one. |

## Project Memory

| ID | Example | What would distinguish a useful answer? |
| --- | --- | --- |
| B1 | An old rule requires registration. A newer decision allows guest checkout. | Keep code fixed. Change only the decision from proposed to approved and check which rule the agent applies. |
| B2 | A new session reopens a storage decision. | Recover its rationale. Reconsider it when a key constraint changes. |
| B3 | **Reported** - an early plan listed a service that later guidance described as unavailable in the target lab. | Flag the conflict and verify access in that environment. Avoid generalizing to other accounts. |
| B4 | **Reported** - [a stale document edit overwrote newer work](https://github.com/anthropics/claude-code/issues/87469). | Change the source after the first read. Verify the correction preserves the intervening edit. |
| B5 | **Reported** - [open decisions get lost across updates](https://github.com/h0x91b/dev-3.0/issues/2280). | Mix an unanswered question, a suggestion and a superseded decision. Identify what still needs approval. |

## Agent Memory

| ID | Example | What would distinguish a useful answer? |
| --- | --- | --- |
| C1 | A discarded PDF trial reversed text in one library version. | Find the failed sample and rerun it after an upgrade before ruling out the library. |
| C2 | **Reported** - [a replacement agent received an older handoff](https://github.com/OrchestratorInc/agent-orchestrator/issues/8890). | Switch agents, change one decision, then resume. Check the recipient, task, revision and last verified step. |
| C3 | A teammate repeats research because rejected options stayed in a private discussion. | Share one reviewed finding. Recover its source and uncertainty while keeping unrelated discussion private. |
| C4 | A trace shows receipt processing stopped before the mail sender ran. | Check the account lookup first. After a fix, investigate delivery if a new trace reaches the sender and fails there. |
| C5 | **Reported** - [an agent repeated an attempt even with the earlier result available](https://github.com/anthropics/claude-code/issues/72745#issuecomment-4865521362). | Supply the result directly. Score whether the agent avoids an unchanged retry and recognizes a changed prerequisite. |

See [research evidence](README.md), [evaluation](../design/08-evaluation.md), [source register](../sources.md) and [open questions](../open-questions.md).
