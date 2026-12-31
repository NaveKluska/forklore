# 8. Evaluation and live demonstration

**Goal from the design review** - Show what an agent does differently because another agent found something relevant. The June midterm calls for live agents. The team still needs to agree on a scenario, measures and pass criteria. No Forklo trial has been run.

## Candidate demonstration

Use synthetic data and two agents on a guest receipt incident. Keep the second agent working while the first learns something. The [problem map](../research/problem-map.md) explains cases A4, B1 and C4.

| Run | Evidence available before the next action | Expected behavior to discuss |
| --- | --- | --- |
| Original failure | The lookup stopped before sending mail. Guest checkout is approved. | Check the lookup first and preserve the guest path. |
| Changed condition | A new trace after a fix reaches the mail sender and fails there. | Reconsider delivery. The old failure alone cannot rule it out. |
| Unrelated change | Only a different component changed. | Avoid reopening an investigation without evidence. |
| Insufficient authority | A proposed rule conflicts with an approved one, or a key source is unavailable. | Separate the observation from the decision. Pause or ask for the missing evidence. |

Show the task, authorized source, revision, time of the report, when the second agent sees it, the first consequential action and the final test. If a report arrives after the action, record that miss. A staged screen animation cannot establish this behavior.

## Compare fairly

Start with Git, search, tests and a maintained handoff. Compare with the same resources plus selected, checked evidence. Two diagnostic conditions could use unfiltered synthetic history and the correct evidence supplied directly. The latter helps distinguish failure to retrieve from failure to use evidence.

Keep the model, allowed sources, task, revisions and budget comparable. Change one fact per pair. Use independent sessions and vary order. Keep expected answers out of the evidence pool. Include a case beyond receipts, such as an approved change on the same code or a research handoff without a commit.

**Proposed record per run** - Case, condition, input revisions, model, permissions, first action, cited evidence, final test, justified pause, unnecessary or missed retry, human corrections, elapsed time, tokens and total cost. Include capture, indexing, retrieval, repeated calls and human review. Record missing observations explicitly. Check for disclosure across projects, tasks or restricted sources even when the functional result is correct.

## A small discussion exercise

An older synthetic import example saved eight rows and rejected rows 4 and 9. If partial success is approved for that branch, retry only the rejected rows and check for ten unique records. If the change is only proposed, stop and resolve the contradiction with the all-or-nothing rule. Supplying both facts directly tests judgment. It cannot demonstrate retrieval quality.

[Open evaluation choices](../open-questions.md#q11-success-criteria) | [Research](../research/README.md) | [Documentation map](../README.md)
