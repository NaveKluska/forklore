# 4. Setup and joining

**Current boundary** - From creating a project to an agent's first permitted read. Work through the new and existing paths separately. The full session, including reporting and refresh, is a later discussion.

The first diagram reconstructs the saved 31 December sketch. The other three are proposed expansions for discussion. The team has **not** agreed on a final order. See the [decision history](../decisions/README.md#d4-setup-order-reopened).

## What the saved sketch showed

```mermaid
flowchart TD
    S["Sign in"] --> A["Create a project"]
    A --> B{"Starting point?"}
    B -->|New| C["Give a name and purpose"]
    B -->|Existing| D["Connect a repository and documents"]
    C --> E["Define access rules"]
    D --> E
    E --> F["Prepare initial memory"]
    F --> G["Invite teammates if needed"]
    G --> H["Connect an agent through MCP"]
    H --> I["Begin work"]
```

The two notes added to this sketch were both open. No arrows changed in the saved copy.

- **New project** - Does the first box cover only a name and purpose, or should it expand into a separate project definition? Try a project without code or history. [Q1](../open-questions.md#q1-new-project)
- **Existing project** - Can work start from a repository alone? A familiar agent might help locate scattered documents after connecting. That raises a separate option for the lead to connect during setup, before initial memory exists. [Q2](../open-questions.md#q2-existing-project)

## Expand each branch

The following sketches are discussion aids. A question in a box marks an unresolved step.

```mermaid
flowchart TD
    A["New project"] --> B["Lead describes the goal"]
    B --> C{"Enough to start?"}
    C -->|Yes| D["Review the supplied definition"]
    C -->|No| E["Ask for the missing input"]
    E --> B
    D --> F["Consider access rules and readiness"]
```

**New project check** - What should the first agent see if the team has entered only a goal? An empty history should remain empty. Avoid implying that any code, past test or approved rule exists.

```mermaid
flowchart TD
    A["Existing project"] --> B["Identify repository, revision and allowed scope"]
    B --> C{"How might documents be located?"}
    C -->|Manual| D["Select documents now"]
    C -->|Later| E["Start with code alone"]
    C -->|Assisted| F["Explore an early lead MCP connection"]
    F --> G["Lead reviews suggested sources"]
    D --> H["Review authorized inputs and gaps"]
    E --> H
    G --> H
    H --> I["Consider access rules and readiness"]
```

**Existing project check** - A document is inaccessible. Show only information the viewer can see. Decide whether the gap blocks setup or can be flagged and repaired later. Discovery of a source does not grant permission to read or share it.

## Where the order is disputed

| Alternative under discussion | What the lead would do or see | What it helps clarify |
| --- | --- | --- |
| Visible preparation | Define rules, review preparation progress and gaps, then choose whether to invite. | When must a person wait or repair an input? |
| Preparation within setup | Define rules, connect the lead's agent, check the connection, then choose whether to invite. Preparation happens within earlier steps. | Is there a separate user action worth drawing? |

The early discovery connection in the existing-project branch serves a different purpose from a member's later connection. The first sketch also leaves open whether sign-in belongs in a separate flow. Compare both alternatives using [Q3 to Q5](../open-questions.md#q3-access-rules).

## Joining and the first read

```mermaid
flowchart TD
    A{"Who is connecting?"} -->|Lead working alone| B["Use the project connection"]
    A -->|Invited member| C["Open the invitation in the development environment"]
    B --> D["Connect the chosen agent through MCP"]
    C --> D
    D --> E{"Right identity, project and access?"}
    E -->|No| F["Explain the permitted recovery step"]
    F --> D
    E -->|Yes| G["Request a permitted summary or an explicit empty result"]
```

This draft allows a member to join without the management site. Identity verification may still be necessary. Website access, an agent's read scope and the right to invite someone are separate permissions.

## System view for the walkthrough

| Human action | Proposed system response | Unresolved failure |
| --- | --- | --- |
| Select the scope | Check what can be read, retained and disclosed before processing. | A required source cannot be read. |
| Review the setup | Distinguish supplied decisions from inferences. Retain evidence and report gaps. | Preparation finishes only partly. |
| Choose whom to invite | Distinguish assigning a role from sending an invitation. | A rule changes before acceptance. |
| Request the first read | Verify project and access on the response and its references. | An expired invite or restricted source would expose details. |

Map each agreed step to a [screen state](05-screens.md) and [responsibility](../architecture/02-system.md) before considering AWS services. Edit the Mermaid blocks here whenever the sequence changes. Keep the saved sketch above as dated history.

[Requirements R1 to R5](../product/requirements.md) | [Open questions](../open-questions.md) | [Documentation map](../README.md)
