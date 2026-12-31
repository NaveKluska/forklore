# Decision history

This log preserves the reasoning behind the working design. **Direction** records a design baseline. **Constraint** records an external requirement. **Open** records a choice that has been reopened. None establishes implementation. Dates refer to the discussion or source, even when documented later.

## D1. Shared project memory

**13 December 2026 | Direction |** [Proposal and research](../sources.md#product-and-research)

The concept moved from individual knowledge recall to software work across agents and teammates. A source search alone can miss why a change was made or what failed without a commit. The proposal therefore connects component behavior, project decisions and agent experience. It includes an individual switching agents as well as teams working in parallel.

Keep the [three layer definitions](../product/overview.md) and the broader [problem map](../research/problem-map.md). The receipt story gives one example. Earlier PDF and import examples remain useful tests. The claim that this approach improves decisions still needs a comparison.

## D2. Design before implementation

**24 December 2026 | Constraint |** [Design review and templates](../sources.md#workshop)

The project can proceed to design. The reviewer needs to see agents use knowledge, including how a new finding changes a later action. A walkthrough of the website alone would miss that behavior. Include a [test plan and live demonstration](../design/08-evaluation.md). Keep future setup code with the project so the environment can be rebuilt if the lab changes.

The review requested investigation of available models. It did not select a database, runtime, provisioning tool or refresh policy. Older cost estimates used different assumptions and should be recalculated for the selected workload.

## D3. Agent write boundary

**31 December 2026 | Working boundary for the first version |** [Design discussion](../sources.md#setup-and-joining)

Development agents read within their permitted scope. They can report an attempt separately. They cannot directly change the shared graph. A failed test is evidence about an observation. It cannot silently replace the team's rule.

This narrows the proposal's broad wording about agents updating memory. The authority to apply a change, the scope of reads and when another session sees the result remain [open](../open-questions.md#q6-reporting-and-authority). No exception has been agreed for the lead's agent.

## D4. Setup order reopened

**31 December 2026 | Open |** [Saved flow and subsequent discussion](../sources.md#setup-and-joining)

Start with section 4 to discover the needs of the user and system before mapping them to services. Distinguish a new project from an existing one, and setup from day-to-day use. Both branches need access rules.

The earlier working draft put a visible preparation step before invitations. The rationale was to show missing sources and readiness. An alternative folds preparation into earlier steps and checks a lead's MCP connection before inviting anyone. That avoids drawing a separate step when a person has nothing to do. Early assistance gathering documents for an existing project is another possibility.

The later discussion reopened the order. It did not approve a replacement. Preserve the [saved sketch and alternatives](../design/04-setup.md) until the team resolves [Q1 through Q5](../open-questions.md#q1-new-project).

## D5. Project name

**31 December 2026 | Current name |** [Naming and earlier records](../sources.md#names-and-locations)

Use **Forklo** in current project material. Preserve original titles when citing older work so it remains discoverable. The repository address is independent of the display name.

## Adding a record

Use the next stable ID, date and status. State the question, outcome, reason, alternatives, consequences and source or reviewed change. Identify what it replaces and link back from the earlier record. Use [open questions](../open-questions.md) while agreement is pending. Split a long record into its own file only when helpful, and keep its original heading here as a link.

[Documentation map](../README.md)
