# Product requirements and checks

Use these IDs to discuss a behavior across the design and tests. **Proposal** means the shared proposal describes the goal. **Working** means the current design uses it as a starting point. **Candidate** means a behavior to consider. No row claims implementation or a passing test.

## Setup and joining

| ID | Basis | Desired behavior | Check for the walkthrough |
| --- | --- | --- | --- |
| R1 | Proposal | Create a project or connect an existing one. | Walk a project without code and a repository with scattered documents. Identify missing inputs separately. |
| R2 | Working | Allow a lead to start alone and add people later. | No member list exists. Show the lead's first authorized read. A saved role assignment alone sends no invitation. |
| R3 | Working | Apply access rules to sources and derived information. | Remove document access. Check that restricted content, titles and citations stay hidden in answers, including earlier summaries. |
| R4 | Working | Let an invited developer connect from the development environment without requiring the management site. | Confirm the intended project, person and agent. Try a wrong identity or expired invitation and show a safe recovery. |
| R5 | Candidate | Explain incomplete setup and give a way to recover. | The repository is accessible and one document fails. Identify what was omitted, what can proceed and what needs repair. |

The [setup diagrams](../design/04-setup.md) explore these checks. [Q1 to Q5](../open-questions.md#q1-new-project) own the unresolved inputs, order and readiness criteria.

## Using and maintaining knowledge

| ID | Basis | Desired behavior | Check for the walkthrough |
| --- | --- | --- | --- |
| R6 | Proposal | Find relevant component changes, applicable decisions and past attempts with sources. | Change the branch or revision. Identify which conclusion still applies and flag missing evidence. |
| R7 | Proposal | Let a human add a finding or replace a decision with rationale and scope. | Inspect the history. An open proposal leaves the current rule in effect. An approved replacement retains the earlier rule for its original scope. |
| R8 | Working | Development agents can read permitted context and report an attempt separately. They cannot directly edit the memory graph. | A test report contradicts a requirement. Keep the observation distinct from the rule. The report alone cannot change the rule. |
| R9 | Proposal | Make a useful, permitted finding available to another agent already at work. | Log when the second agent sees a new trace relative to its next action. Repeat when the finding is stale. |
| R10 | Proposal | Reflect relevant changes in code and project documents. | Distinguish a local edit, a pushed branch, a proposed merge, a tested revision and a release. Report unknown deployment state when evidence stops at a test. |
| R11 | Proposal | Let a developer ask the web assistant what was tried and inspect supporting sources. | With the same scope, compare the web and MCP answers. Remove access to a source and repeat. |

**Still to define** - What counts as an attempt, who can promote a report, how clients refresh and how to measure success. See [Q6 onward](../open-questions.md#q6-reporting-and-authority). The [workshop checklist](../design/07-delivery.md) covers external deliverables separately.

[Product overview](overview.md) | [Evaluation](../design/08-evaluation.md) | [Documentation map](../README.md)
