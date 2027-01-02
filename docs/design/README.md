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

## Role configuration and orchestration

Project metadata maps roles to agent hosts and, where the host supports it, model selections. Roles include Requirements Engineering, Design, Implementation, review, and Maintenance. Presets can be overridden independently. A role can use a different agent or model from the preceding phase. Replacing a worker on an unfinished issue is a separate handoff that uses the same assignment state.

The default Implementation orchestrator is a rules-based event loop. It reacts to issue, worker, review, CI, and user events. It dispatches eligible workers through MCP operations, recovers pending submissions, and waits for human approval at milestone boundaries. If steering requires judgment or a baseline amendment, it parks or cancels work under the agreed rules and hands the decision to a configured agent working with the human. Maintenance activates its configured agent after the human accepts the first complete release.

A project may opt into an LLM-backed or agent-based orchestrator. It uses the same workflow tools, state, and approval gates. The default loop spends model tokens only when it dispatches an agent.

### Operator visibility and session boundaries

The daemon publishes project events independently of any coding-agent terminal. The MVP candidate is a status view and a live event feed exposed by the binary, showing launched workers, blocked issues, pending approvals, and where to steer. A phase handoff returns enough project information for the user to open that view. A browser dashboard or host-specific terminal integration can display the same events later. Whether a particular host can render updates inline is an adapter capability to verify.

Resolve each role's agent and model at session launch. A change to project defaults applies to future launches. For an in-progress assignment, park at a resumable point and launch a replacement with the recorded task state. An adapter may support in-session model switching, but the core flow does not require it.

## First design experiment

Use a single repository, a lead agent, and a worker that can resume on a second host. Verify that the user can approve a phase transition, the next phase exposes its tools, and the replacement worker receives current scope, rationale, and pending checks. Test that a stale tool invocation cannot advance the old phase and a canceled assignment cannot resume. Start with the local agent interface. Evaluate graph-driven parallel dispatch and the full QA loop as MVP scope decisions.

Host behavior is the main technical uncertainty. Test skill discovery, tool refresh, session launch, and steering on actual clients. If a host retains old instructions in its transcript, enforcing the current phase server-side still protects the transition. A fresh session is a fallback for loading the new skill set. Avoid committing to a daemon or dashboard until the local flow shows which operations need to outlive an agent session.

## Developer-to-review handoff

The bundled handoff skill directs the coding agent to call the MCP review submission tool when ready. The tool reruns the project-required pre-submission checks, verifies the issue workspace copies of RE and Design against their approved snapshots, and commits and pushes the validated changes. A failed check blocks the commit and review request. Any checks that require a pushed revision run afterward under the agreed CI rules.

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
    M->>M: Run required checks and verify baseline files
    M->>G: Commit and push validated changes if checks pass
    alt Checks and push succeed
        M->>M: Record review revision and mark issue in review
        M-->>O: Signal that review is ready
        O->>Q: Launch fresh session in the same issue workspace
        Q->>M: Record findings against submitted revision
    else Checks or push fail
        M-->>D: Return failure and leave issue eligible for retry
    end
```

The reviewer gets review skills, the issue's scope and acceptance criteria, relevant design rationale, and the agreed check evidence. It shares the issue directory and starts with a fresh conversation. Review stages follow the project's Design agreement, including engineering QA and formal requirements review where applicable.

Bind each review request to its submitted revision. Record the pending request before pushing so it can be recovered if the daemon stops between the push and review dispatch.

On startup, the daemon automatically checks pending submissions across every project it manages. It checks whether each submitted revision reached its expected remote branch, then resumes the applicable review step or recovers a missed notification. Use the recorded submission and review state to avoid launching duplicate reviewers. Canceled assignments stay ineligible, and recovery follows each project's existing approval and verification rules. When the project uses several review stages, the same submission can progress through them under the agreed rules.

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

## Design → Implementation walkthrough

1. After the human and lead agent agree the whole design is ready, the handoff skill directs the current agent to call the MCP transition tool.
2. The tool reads project metadata from `.agents/` to identify the approved Design revision, its RE baseline, the applicable issue graph and workflow rules, and the Design skills installed by the binary.
3. Stage copies of the approved artifacts and the project-specific orchestration skills in a transition-specific temporary directory. Preserve relative paths and keep RE, Design, and skills in separate subdirectories. Check destination paths before publishing and stop on collisions. Keep the current Design files usable until the staged material is ready. Archive versus directory remains open.
4. Commit the phase and baseline references to project metadata and switch tool permissions to Implementation. Deactivate the managed Design skills and remove their generated files where applicable. Preserve skills installed independently by the user.
5. Return control to the current session with an explicit bootstrap message pointing it to the approved baselines, task graph, and dispatch and review rules. Start the configured orchestrator with that bootstrap information. By default, the daemon event loop takes over dispatch. If the project selects an agent-based orchestrator, the current session can continue where the host supports the skill switch. A fresh session can use the same bootstrap information.
6. Choose baseline protection to match the isolation design. The orchestrator can supply read-only files or workspace copies verified at the Send to QA gate. Keep the approved snapshot references outside the worker’s write scope so the check has a trusted reference. The server checks current phase and role on each gated action, even when a session still has earlier instructions or tool descriptions.
