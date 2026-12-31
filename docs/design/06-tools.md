# 6. Development tools and reproducibility

| Area | Current evidence | What to record later |
| --- | --- | --- |
| Collaboration | Git and GitHub host the project history. Markdown and Mermaid hold the working notes and diagrams. | Review workflow, checks actually used and any manual steps. |
| AI assistance | Codex assisted with documentation. Shared [agent guidance](../../AGENTS.md) is also available through [Claude's entry point](../../CLAUDE.md). | Which tools the team actually used, for which work and how results were checked. Keep development tools separate from product integrations. |
| Application development | Language, framework, editor and runtime are undecided. | Chosen versions, reason, setup and verification instructions once implementation starts. |
| AWS environment | The mentor requested repeatable provisioning from code kept with the project. Terraform was suggested. | Tool choice, lab support, dependencies, cleanup procedure and resources that persist after shutdown. |

## Future rebuild check

After the team authorizes implementation, have a second developer use the documented revision in a clean, permitted environment. Record manual steps, confirm the intended project and first authorized read, and verify cleanup. Keep credentials and private environment values outside the repository.

The check has not been run. There is no provisioning code or product installation procedure at this stage.

[Architecture](../architecture/02-system.md) | [Delivery](07-delivery.md) | [Documentation map](../README.md)
