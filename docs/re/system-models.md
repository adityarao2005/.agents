# System models

Working drafts for the AI product development system. Goal IDs refer to the [stakeholder goal model](stakeholder-goals.md). Review in order. Diagrams use Mermaid for editable source. The component view describes responsibilities and leaves deployment and technology choices open.

## 1. Use cases

Actors represent roles. A solo developer can fill every human role. Use cases inside the boundary describe what the product helps those actors accomplish.
The user drives approval and progression by default. The user and lead agent can agree to use an external approval signal, such as an Approved issue label or project column. The project decides which signals to use. The orchestrator follows the agreed rules and waits when a required approval is unclear. Coding agents receive direction from the orchestrator.

```mermaid
flowchart LR
    Owner["Builder or product owner"]
    Stakeholder["Domain expert or affected user"]
    Lead["Technical lead"]
    Worker["Coding or QA agent"]
    Reviewer["Human approver"]
    Maintainer["Maintainer"]
    subgraph System["AI product development system"]
        U1(["UC1 · Assess the need and decide whether to build"])
        U2(["UC2 · Agree and baseline requirements"])
        U3(["UC3 · Compare and approve a whole design"])
        U4(["UC4 · Coordinate ready issues"])
        U5(["UC5 · Resume a scoped assignment across agents"])
        U6(["UC6 · Verify an issue and review its PR"])
        U7(["UC7 · Review and advance a milestone"])
        U8(["UC8 · Assess and deliver a maintenance change"])
    end
    Owner --- U1 & U2
    Stakeholder --- U1 & U2 & U7
    Lead --- U3 & U4
    Worker --- U4 & U5 & U6
    Reviewer --- U6 & U7
    Maintainer --- U8
```

| Use case | Goals | Outcome |
| --- | --- | --- |
| UC1 Assess the need | G1 | Human and agent agree on discovery depth, examine evidence and alternatives, and record whether to build, adopt, or defer. |
| UC2 Baseline requirements | G1, G2, G5 | Agree on goals, scope, models, milestone criteria, and validation and verification scenarios. Preserve the evidence. |
| UC3 Approve a design | G2, G4, G5 | Compare alternatives as needed and agree on the whole design through the first complete release, including dispatch and verification rules. |
| UC4 Coordinate issues | G4 | Review the task graph and dispatch eligible work under the agreed rules and access boundaries. |
| UC5 Resume an assignment | G2, G3 | A replacement agent continues the same work with its scope, rationale, progress, and access limits intact. |
| UC6 Verify an issue | G5 | Run the review stages agreed during Design. The full path includes engineering QA in the issue environment, formal QA against requirements, and human review of the PR and evidence. |
| UC7 Advance a milestone | G1, G4, G5 | Human accepts or redirects the milestone. Orchestration advances authorized work or assesses in-progress issues against the change. |
| UC8 Deliver a maintenance change | G2, G5, G6 | Assess impact and authorization before editing. Amend affected baselines when needed and verify the increment. |

## 2. Project lifecycle state

The lifecycle tracks project phases. Milestones and issues have their own progress within Implementation. Transitions preserve versioned artifacts and activate the relevant phase skills.

```mermaid
stateDiagram-v2
    [*] --> Requirements
    Requirements --> Closed: Adopt existing solution or defer
    Requirements --> Design: Agree requirements baseline
    Design --> Requirements: Reopen requirements
    Design --> Implementation: Agree whole design
    Implementation --> Design: Reopen design
    Implementation --> Requirements: Reopen requirements
    Implementation --> Maintenance: Accept first complete release
    Closed --> [*]
```

A maintenance increment can revisit affected requirements and design before implementation while the released product remains in Maintenance. Reopened work during the initial build follows the phase approvals for the affected baselines before orchestration resumes it.

## 3. Issue workflow activity

This diagram shows the full review path. The human and agent agree during Design which stages apply to each issue.

```mermaid
flowchart TD
    R["Evaluate graph under agreed readiness rules"] --> C{"Eligible and available?"}
    C -->|No| W["Wait for dependency or claim change"]
    W --> R
    C -->|Yes| D["Assign scoped context and issue environment"]
    D --> I["Developer writes code and tests"]
    I --> Q{"Engineering QA clears design and tests?"}
    Q -->|No| F["Record findings and add tests as needed"]
    F --> I
    Q -->|Yes| V{"Formal QA clears requirements?"}
    V -->|No| I
    V -->|Yes| P["Open PR with QA notes and agreed evidence"]
    P --> H{"Human approves?"}
    H -->|Steering requested| I
    H -->|Yes| N["Integrate and evaluate agreed readiness evidence"]
    N --> R
```

The return paths carry feedback through the orchestrator. The final readiness check determines when other issues may start. The human's milestone decision is tracked separately.

## 4. Domain concepts

Conceptual classes describe information the workflow needs to preserve. They do not define persistence or APIs.

```mermaid
classDiagram
    Project "1" o-- "*" Baseline : versions
    Project "1" o-- "*" Milestone : plans
    Stakeholder "*" -- "*" Goal : pursues
    Evidence "*" -- "*" Goal : informs
    Goal "*" -- "*" Requirement : motivates
    Baseline "*" -- "*" Requirement : records
    Baseline "*" -- "*" DesignDecision : records
    DesignDecision "*" -- "*" Requirement : addresses
    Baseline "*" -- "*" WorkflowPolicy : records
    WorkflowPolicy ..> Issue : governs readiness
    Milestone "1" o-- "*" Issue : groups
    Issue "*" -- "*" Issue : depends on
    Issue "*" -- "*" Requirement : addresses
    Issue "*" -- "*" DesignDecision : follows
    Issue "1" o-- "*" Assignment : work history
    Assignment "1" o-- "*" Handoff : transfers context
    Issue "1" o-- "*" VerificationResult : records checks
    VerificationResult "*" -- "*" Requirement : evaluates
    MaintenanceChange ..> Baseline : assesses and may amend
```

## 5. High-level components

```mermaid
flowchart LR
    UI["Human workspace · review, editing, and approvals"]
    LC["Lifecycle coordination · phase and milestone decisions"]
    AR["Artifact and traceability management · baselines and evidence"]
    OR["Issue orchestration · graph, readiness, and assignments"]
    EX["Agent execution · context, skills, and workspace access"]
    DV["Development integrations · repository, issues, CI, and releases"]
    UI --> LC & AR & OR
    LC --> AR & OR
    OR --> AR & EX & DV
    EX --> AR
    DV -->|verification and integration status| OR
```

## 6. Scenarios for review

| Scenario | Use cases and expected result |
| --- | --- |
| Existing solution is sufficient | UC1. The builder records the evidence and adoption decision. The build initiative closes before Design. |
| Agent hits quota during a task | UC4–UC6. The orchestrator hands the same issue to another provider with its current state, pending checks, rationale, and access limits. |
| Human requests changes to the MVP | UC7 with UC2 or UC3 as needed. The human and agent revisit the relevant baseline. The orchestrator cancels invalidated assignments and removes their resumable state and isolated work. After a restart or provider handoff, those assignments remain ineligible for dispatch. It parks the others at a safe point, then updates their scope if needed and resumes them. |
| Dependency update drops promised platform support | UC8. The impact check identifies the affected commitment before changes are made. The human and agent decide whether to keep support or agree on an amendment. |
| Approval arrives through the issue tracker | UC6. The user designates an Approved label for the issue review. The orchestrator waits for the agreed signal before proceeding under the integration rules. |
