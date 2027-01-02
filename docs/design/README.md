# MCP-based lifecycle tooling

Proposed design for discussion. See the [requirements record](../re/README.md) and [stakeholder goals](../re/stakeholder-goals.md).

## Distribution

Ship one installable binary. It bundles the lifecycle skills and manages their installation, activation, updates, and cleanup for supported coding agents. Developers can use the workflow without manually maintaining its skill files. Project requirements, designs, and tasks remain versioned workspace artifacts. How the binary exposes or installs skills for each host is an implementation choice.

## Runtime and installation boundary

Go and Rust are initial candidates for shipping the MCP server and daemon as one binary. Leave the language decision open until we measure daemon idle memory and CPU, orchestration overhead under concurrent assignments, and child-process startup and cleanup. Measure worker processes separately from the controller so we can see where resource use comes from.

Install the executable outside worker-writable directories and enforce that boundary with process permissions or workspace isolation. A compiled executable reduces accidental source edits. Write permissions determine whether a worker can overwrite or replace it. Apply the same protection to bundled skill sources and controller configuration that grants access.

## Proposed responsibilities

- **Existing coding agent.** The developer continues to use their preferred agent and its native workflow where supported. The binary manages the product’s skills for that agent.
- **MCP server.** Expose phase- and role-specific tools, coordinate skill activation and cleanup, and authorize transitions against the project's agreed gates. Use agent metadata to select capabilities. Bind permissions to the assignment rather than trusting a role claimed in a tool call.
- **Agent adapters.** Launch and steer workers through the host's supported interfaces, including native subagents where usable. Provide overridable role-to-agent and model presets. Parallel dispatch follows the project's dependency and access rules.
- **Execution state.** Persist phase, assignment, approval, and cancellation state so workers can resume safely across hosts. Keep runtime state distinct from the versioned decisions and evidence that humans review.
- **Issue workspace.** Developer and engineering QA can share a task-scoped environment. Worktrees are candidates for separating Git changes. Filesystem access enforcement requires a separate boundary, such as a suitably configured container or VM. Choose isolation to match the project's needs.
- **Optional integrations.** A long-lived daemon could support telemetry, agent routing, and remote steering. A dashboard could show progress and relay messages where the agent exposes an interface. Issue sync can target Jira or GitHub Issues and Projects, with GitHub Actions supplying CI evidence.

## First design experiment

Use a single repository, a lead agent, and a worker that can resume on a second host. Verify that the user can approve a phase transition, the next phase exposes its tools, and the replacement worker receives current scope, rationale, and pending checks. Test that a stale tool invocation cannot advance the old phase and a canceled assignment cannot resume. Start with the local agent interface. Evaluate graph-driven parallel dispatch and the full QA loop as MVP scope decisions.

Host behavior is the main technical uncertainty. Test skill discovery, tool refresh, session launch, and steering on actual clients. If a host retains old instructions in its transcript, enforcing the current phase server-side still protects the transition. A fresh session is a fallback for loading the new skill set. Avoid committing to a daemon or dashboard until the local flow shows which operations need to outlive an agent session.

## Developer-to-review handoff

The bundled handoff skill tells the coding agent when to submit and directs it to call the MCP review submission tool after the agreed checks. The tool performs the workflow updates and returns the submission result to the agent.

The orchestrator provisions the issue workspace through an MCP tool before dispatch. With Git worktrees, it creates the branch and worktree using the project's naming rules and records both against the assignment.

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant M as MCP workflow tools
    participant D as Developer agent
    participant G as Git remote
    participant Q as Reviewer agent
    O->>M: Provision issue workspace and assignment
    M-->>O: Return branch, workspace, and assignment
    O->>D: Dispatch with coding skills and scoped context
    D->>D: Implement and run agreed checks
    D->>M: Submit assignment for review
    M->>G: Push submitted revision
    alt Push succeeds
        M->>M: Record review revision and mark issue in review
        M-->>O: Signal that review is ready
        O->>Q: Launch fresh session in the same issue workspace
        Q->>M: Record findings against submitted revision
    else Push fails
        M-->>D: Return failure and leave issue eligible for retry
    end
```

The reviewer gets review skills, the issue's scope and acceptance criteria, relevant design rationale, and the agreed check evidence. It shares the issue directory and starts with a fresh conversation. Review stages follow the project's Design agreement, including engineering QA and formal requirements review where applicable.

Bind each review request to its submitted revision. Proposed recovery behavior: a retry for the same submission recovers a completed push or missing notification without starting duplicate reviewers. When the project uses several review stages, the same submission can progress through them under the agreed rules.

## End-to-end lifecycle

Tool names below describe responsibilities. Each handoff skill guides the agent through the checks and the relevant MCP call. The controller applies the project's agreed rules before changing state.

```mermaid
flowchart TD
    Start["Open project · load lifecycle state from .agents/"] --> RE["RE skills · gather evidence, compare alternatives, agree scope and checks"]
    RE --> Build{"Decision to build?"}
    Build -->|Adopt or defer| Close["Record decision and close initiative"]
    Build -->|Proceed| REReady{"Human and lead agent agree RE is ready?"}
    REReady -->|More work| RE
    REReady -->|Agreed| REH["RE handoff skill → transition tool · capture approved RE baseline"]
    REH --> Design["Switch to Design skills · review read-only RE baseline"]
    Design --> Options{"Explore alternatives?"}
    Options -->|Yes| Explore["Orchestrator launches design workers · compare proposals"]
    Options -->|No| Agree
    Explore --> Compare["Open browser comparison · review tradeoffs and assumptions"]
    Compare --> Agree{"Human and lead agent agree on whole design?"}
    Agree -->|More work| Design
    Agree -->|Agreed| DH["Design handoff skill → transition tool · capture design baseline and project workflow rules"]
    DH --> Orch["Activate orchestration skills · expose read-only RE and Design baselines"]
    Orch --> Ready{"Issue eligible under the agreed rules?"}
    Ready -->|Wait| Event["Wait for dependency, approval, or integration evidence"]
    Event --> Orch
    Ready -->|Yes| Provision["MCP tool provisions named branch and issue workspace · launch coder"]
    Provision --> Code["Coding skills · implement and run agreed checks"]
    Code --> Submit["Handoff skill → submission tool · push revision, mark In review, notify orchestrator"]
    Submit --> Review["Launch fresh reviewer in same issue directory · apply agreed QA stages"]
    Review -->|Findings or implementation steering| Code
    Review -->|Cleared| PR["Open PR with QA evidence · follow agreed human review and CI rules"]
    PR -->|Implementation changes requested| Code
    PR -->|Approved and integrated| Milestone{"Milestone ready for human decision?"}
    Milestone -->|No| Orch
    Milestone -->|Accepted and more milestones remain| Orch
    Milestone -->|First complete release accepted| Maint["Maintenance skills · assess impact and authorization"]
    Orch -.->|Steering changes requirements or design| Impact
    Milestone -->|Feedback changes requirements or design| Impact["Orchestrator checks affected issues · cancel and clean invalid work, park resumable work"]
    Impact --> Amend["Activate RE or Design skills · propose versioned amendments"]
    Amend -->|Review and revise| Amend
    Amend -->|Agreement and refreshed baselines| Resume["Reassess parked issues · adjust scope as needed"]
    Resume --> Orch
    Maint -->|Baseline amendment needed| Amend
    Maint -->|Authorized change within baseline| Orch
    Milestone -->|Maintenance increment complete| Maint
```

### Phase snapshots and project metadata

- At RE → Design, capture the approved requirements and relevant source artifacts. At Design → Implementation, capture the approved design, refer to the exact RE baseline, and include the agreed dispatch, verification, and approval rules. A flat directory and an archive with a readable view are both packaging options.
- Give Design read-only access to the approved RE snapshot. Give implementation and review sessions read-only access to both snapshots. Enforce that through the workspace's permissions or mounts. Preserve the versioned source artifacts for traceability.
- Keep project lifecycle metadata under `.agents/`. Record the current phase, active baseline references, workflow rules, and issue and assignment references. Persist the submitted revision, review status, and parked or canceled disposition so a restart or provider switch can recover the current state. The exact format and which entries belong in version control remain design decisions.
- When steering requires an amendment, switch to the appropriate phase skills in a session that can propose edits. Preserve the prior snapshot, capture agreement on the revision, and publish a replacement snapshot before resuming affected work. A maintenance increment uses this loop while the released product remains in Maintenance.

## Browser review of design alternatives

Give alternative authors a shared document structure linked to the same RE baseline and decision scope. Capture the proposed design and diagrams, requirements addressed, assumptions, tradeoffs, edge cases, supporting evidence, and open questions. Include references to the full versioned proposal.

When the user asks to compare proposals, a design skill can call a browser review tool. The page shows the same sections side by side, highlights where assumptions and tradeoffs differ, and links back to the source documents. Label missing evidence and open questions so the user can distinguish them from agreed facts. Keep the proposal revisions visible so the comparison can be reproduced.

The human and lead agent can use the comparison to adopt a proposal, combine parts, or request revisions. Record the decision and rationale in the versioned design artifacts. Whole-design approval follows the existing phase gate. A local page served or generated by the binary is one implementation option.
