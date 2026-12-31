# 3. Data and retrieval

**Question to design around** - What did another agent try, under which decision and component revision, and should I try it again on my branch?

The proposed graph expresses relationships. Tables, keys, indexes, storage services and the retrieval algorithm remain open.

## Information a useful answer might need

| Concept | Evidence to retain or locate | Relationship to test |
| --- | --- | --- |
| Access | Project, user, agent role, permitted action and source scope | Can this caller see both the source and facts derived from it? |
| Component | Repository, path or external input, revision, dependency and observed behavior | Which consumer used which version? |
| Decision | Requirement, reason, scope, approval state, date and predecessor | Which rule applied to the attempt, and what replaces it now? |
| Attempt | Task, relevant conditions, action, outcome and supporting test or observation | Was the failure observed, inferred or never reported? |
| Evidence | Source, revision, observation time and access restrictions | Is this conclusion still supported after a change? |

## Work through one relationship

A decision allows guest checkout. A trace on revision A shows the receipt lookup required an account. A later trace on B reaches email delivery. A useful answer distinguishes an unchanged business rule, a changed dependency and the two observations. A branch containing B does not establish that B was released.

Repeat with the trace unavailable. The agent needs to express uncertainty without exposing restricted material. Repeat with two competing edits to one decision. A possible design would surface the conflict for review while retaining independent test reports. Concurrency handling remains open.

## Retrieval study

1. Start with an exact reference, such as a known test and commit. Record the smallest set of sources needed for a correct answer.
2. Ask in different words. Compare direct links and text search with semantic retrieval and following related components. Check whether each additional step finds useful evidence or introduces irrelevant history.
3. Revoke a permission, change a dependency or replace a decision, one at a time. Check the next answer and its citations. A relevance ranking cannot grant access.

Retrieval-augmented generation (RAG) uses retrieved information to inform a generated response. Bring one concrete lookup each and compare evidence coverage, latency, context size and upkeep. Decide separately whether a graph database, vectors or an additional agent would improve those cases.

Once a store is selected, document the choice and its alternatives. Add the required diagram of tables, columns and relationships or confirm how to represent the selected model with the workshop.

[System responsibilities](02-system.md) | [Q8 and Q9](../open-questions.md#q8-retrieval) | [Documentation map](../README.md)
