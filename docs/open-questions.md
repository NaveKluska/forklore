# Open questions

Start with Q1 through Q5, one branch at a time. Each item names a choice and a way to examine it. Keep the ID when resolved and link to the [decision record](decisions/README.md).

## Setup and joining

### Q1. New project

Is a name and purpose enough, or does the lead need to define an initial requirement, source or approval rule? Walk a project with no code. Write down what the first authorized read could truthfully return. [New branch](design/04-setup.md#expand-each-branch)

### Q2. Existing project

Can the lead start with code alone and add documents later? Compare manual selection with a lead's existing agent helping locate sources through an early MCP connection. Try scattered documents and a source outside the allowed scope. [Existing branch](design/04-setup.md#expand-each-branch)

### Q3. Access rules

What must a human authorize before acquisition and before disclosure? Can access roles be prepared without named members? Compare a manual choice with suggestions from a role document or chat. Check what the site, a member's agent and the lead's agent can each see. [R2 to R4](product/requirements.md#setup-and-joining)

### Q4. Preparation and readiness

Should initial preparation be visible or run inside another step? Define the human action, progress signal and blocker in each alternative. Decide what to do if code succeeds and one document fails. [Compare the two orders](design/04-setup.md#where-the-order-is-disputed)

### Q5. Connection and invitation

What must be checked before the lead invites members? When must the lead connect compared with a new member? Try solo setup, an invitation to only one of several assigned members, an expired invitation and the wrong project. Identify what the invitation must convey without requiring the management site. [Joining flow](design/04-setup.md#joining-and-the-first-read)

## Later design work

### Q6. Reporting and authority

What makes an attempt a failure worth sharing? Compare an incomplete command, a reproducible test failure and an obsolete observation. Define what stays local, who may submit a report, who validates it and who can apply a change. Can a prior finding be selectively imported without exposing its conversation? [Write boundary](decisions/README.md#d3-agent-write-boundary)

### Q7. An active session

If a finding changes during another task, when does that agent learn about it? Compare checkpoints during work, end-of-session reports, repository events and scheduled processing. Trace the second agent's next action. Test a missed or duplicate report. [R8 to R10](product/requirements.md#using-and-maintaining-knowledge)

### Q8. Retrieval

How can an agent discover a relevant dependency outside its immediate task while respecting access? Compare exact references, text, relationship traversal and semantic search. Would a short reading guide or a small set of related records help? Measure both missed evidence and irrelevant context. [Retrieval study](architecture/03-data.md#retrieval-study)

### Q9. Architecture and storage

Which checks can run directly and which need an organizer or model? Decide how to build and maintain links, represent access, identify sessions and handle concurrent reports. Compare runtime and storage options with a preparation workload and a first read. Verify lab support, cost and rebuild needs. [System responsibilities](architecture/02-system.md)

### Q10. Model and client access

Which model, quota and interface are actually available? Are embeddings needed and available separately? Which MCP client supports a real read and report, including a session that closes early? Record observed behavior before relying on automation. [Tools](design/06-tools.md)

### Q11. Success criteria

Which task will the live agents perform? Choose a baseline, primary outcome, failure conditions and a meaningful threshold before running the comparison. Decide whether an independent example or an optional open-source host better fits the constraints. [Candidate demonstration](design/08-evaluation.md)

For administrative checks, see [delivery](design/07-delivery.md). For the current discussion, see [the handoff](../PROJECT_HANDOFF.md).
