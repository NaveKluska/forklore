# Source register

**Review date** - 31 December 2026. This register identifies evidence by title, date and section so the team can find it without publishing private links. It also explains which document to update.

## What governs each kind of change

| Material | Source of truth | Update rule |
| --- | --- | --- |
| Current product and engineering work | The [owning page](README.md) on the shared default branch, once reviewed and merged | A branch is a proposal until merged. Keep unresolved points explicit. Check approval status even on the default branch. |
| Why a choice was made | [Decision history](decisions/README.md) | Record an agreed change once. Retain prior scope and reasons. |
| Outstanding choices | [Open questions](open-questions.md) | Keep alternatives visible until resolved. Link to the resulting decision. |
| Course instructions and official wording | Workshop announcements and templates, then the students' designated Drive submission documents | Check current originals. Repository notes are for discussion and traceability. |
| Dated evidence | Original research, reviews and meeting records in their existing locations | Preserve originals. Share only a reviewed summary with the relevant date, scope and limitation. |
| Session continuity | [Project handoff](../PROJECT_HANDOFF.md) | Point to the next action. Personal indexes and backups can link here and remain private. |

When two sources differ, compare their purpose, revision and who had authority to decide. A newer suggestion can reopen a discussion without replacing a decision. If evidence is missing, identify the gap in the question register.

## Names and locations

- **Forklo** is the current display name. The English proposal and initial repository used **Forklore**. The Hebrew working draft and research used **Project Memory Engine**. **Personal Context Brain** was an earlier exploration.
- The existing GitHub address retains the older spelling. Follow the [verified repository link](design/07-delivery.md) until a rename is confirmed.
- The December 10 Drive start page anticipated a future repository. The workflow here moves ongoing planning to Git. Drive retains formal documents and source evidence. The earlier local workspace is a backup.

## Product and research

| Source and revision | Use | Qualification |
| --- | --- | --- |
| Team working document, 13 Dec | Roles, handoffs, version scope, possible evidence checks | Prototype size, authorization mechanisms and experiments were proposals. |
| English proposal, 20 Dec, sections 1 to 4 and 6 to 10. Hebrew working draft, 24 Dec | Audience, layers, web application, MCP and AWS direction | The English version is the proposal reference. The later Hebrew edit retains an older name and an empty repository field. |
| Review notes and annotated proposal, 8 to 18 Dec | Why bounded context matters, how to explain agent reporting and version differences | Review suggestions do not approve new scope. The later proposals already describe three layers. |
| User journey, exercise and illustrative demo, 8 to 13 Dec | Distinguish observation from approval in a partial import | Scripted examples vary across snapshots. Use a single consistent fixture per test. |
| Problem map and research topics, 13 Dec | [Cases](research/problem-map.md), alternatives, evidence and comparison design | The reading PDF repeats earlier material. The topic notes contain later clarifications. The experiment log has no runs. |

The November concept material considered personal learning, a different audience and early cost assumptions. Preserve it as history. The prototype sketches and estimates do not select a database or establish product performance.

## Workshop

- **8 Dec mentor summary** - Explain when one agent's finding changes another's action. Verify lab constraints. A service mentioned in an earlier draft may be unavailable.
- **24 Dec design review** - Cleared the design phase. Include live agents, a test plan, success measures and future reproducible AWS setup. Investigate model availability. No evidence here establishes formal submission status.
- **English and Hebrew design templates, 31 Dec**, checked against the earlier workshop template - The eight sections agree. The semester timeline gives planning milestones. The templates defer the deadline to a separate announcement. See [delivery](design/07-delivery.md).

## Setup and joining

The 31 Dec design notebook covers sections 1 to 8. The saved flow adds two unresolved notes to the earlier simple diagram. The later team discussion reopens the order of permissions, initial preparation, MCP and invitations. The notebook's fixed sequence remains a historical draft. [D4](decisions/README.md#d4-setup-order-reopened) explains why.

A proposal can describe agents sharing knowledge while the design restricts direct graph writes. [D3](decisions/README.md#d3-agent-write-boundary) separates reporting from applying a change. The reviewer, timing and write mechanism remain undecided.

[Documentation map](README.md)
