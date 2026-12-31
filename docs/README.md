# Forklo documentation

**Start with [the current handoff](../PROJECT_HANDOFF.md)** or read the [product overview](product/overview.md) for the first time. These are planning notes for the team. The students write the formal workshop document in their own words.

## Find the file to edit

Each row points to the working file for a workshop section. The numbering follows the template. Start with the question you are trying to answer.

| Section | Owning file | What belongs here |
| --- | --- | --- |
| 1 | [Product overview](product/overview.md) | Audience, problem, intended value and scope |
| 2 | [System responsibilities](architecture/02-system.md) | Boundaries, options and eventual AWS diagram |
| 3 | [Data and retrieval](architecture/03-data.md) | Evidence, relationships and criteria for a database choice |
| 4 | [Setup and joining](design/04-setup.md) | Editable flowcharts, user actions and system responses |
| 5 | [Screen states](design/05-screens.md) | What people need to see, do and recover from |
| 6 | [Development tools](design/06-tools.md) | Tools actually used and future reproducibility checks |
| 7 | [Delivery checklist](design/07-delivery.md) | Workshop requirements and outstanding verification |
| 8 | [Evaluation](design/08-evaluation.md) | Success criteria, comparisons and live demonstration plan |

## Cross-cutting records

| Question | Where to look |
| --- | --- |
| What should the user be able to do? | [Requirements and observable checks](product/requirements.md) |
| Why did we choose or revisit something? | [Decision history](decisions/README.md) |
| What still needs an answer? | [Open questions](open-questions.md) |
| What did we learn and how strong is the evidence? | [Research](research/README.md) and [15 candidate cases](research/problem-map.md) |
| Which source governs a disagreement? | [Source register](sources.md) |

## Updating the docs

1. **Start from current work.** Check the latest shared branch and your local changes. Use a short branch for one topic. Read the owning file and any linked questions before editing.
2. **Write once.** Put the proposed behavior and check in the requirements file, the sequence in its design file and the evidence in research. Edit Mermaid diagrams in place. Link to details from other pages. A saved export is a snapshot.
3. **Record the outcome.** For an unresolved choice, add the options and the test that could distinguish them to the question register. After explicit agreement, append a dated decision with rationale, alternatives, evidence and effects. Replace the open entry with a link to the decision, retaining its ID. Mark an older decision as superseded and link both ways.
4. **Hand off.** Update the handoff when the next step changes. State what was checked and what remains unknown. Add new topic files to this map. Check links, diagrams, privacy and the diff together.
5. **Review together.** When publication is authorized, open a focused pull request. Summarize the question, evidence and unresolved points. Ask the other teammate to review. Merging documentation that describes an option leaves the option open unless the team explicitly accepts it.

For example, if the team settles [Q3](open-questions.md#q3-access-rules), record the reason in the [decision history](decisions/README.md), update the relevant [requirement](product/requirements.md) and [setup flow](design/04-setup.md), then link Q3 to that record in the same change.

Keep the root README short. The [handoff](../PROJECT_HANDOFF.md) owns the next step. [AGENTS.md](../AGENTS.md) owns agent instructions for both tools, including the [Claude entry point](../CLAUDE.md).

When implementation begins, update the handoff and agent scope together. Include changes to behavior, checks, diagrams and decisions in the same pull request as the relevant code. Record what a test actually covered and the revision it ran against. Track deployment separately.
