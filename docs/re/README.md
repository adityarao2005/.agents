# Requirements engineering

Living record for the AI product development system. Update this record as decisions change, keeping agreed direction, candidate requirements, and open questions distinct. This is an elicitation synthesis awaiting review.

First analysis artifact is the [stakeholder goal model and alternatives review](stakeholder-goals.md).
Working diagrams and scenarios are in [system models](system-models.md).
The proposed MCP architecture is in [design notes](../design/README.md).

## Statement of need

Help people build the right product and build it well from scratch using AI agents, across domains, languages, and frameworks. Support the full development lifecycle and take advantage of native capabilities in tools such as Claude Code, Codex, Antigravity, and OpenCode. Broad applicability is a product goal. The initial integration scope remains open.

## Problems observed

- Choosing architecture and tooling requires current evidence, explicit tradeoffs, and room to change implementation choices. In the UML ↔ code attempt, discovering BigUML earlier could have changed the rendering plan.
- Agents need project-specific skills and enough design rationale for their task. Excessive or untrusted skill context can interfere with the work.
- Provider switches can preserve progress while losing scope, rationale, and the reason a particular implementation is appropriate. The same gaps affect QA.
- Writing and distributing issues is laborious. Dependencies and shared interfaces make it difficult to tell what people and agents can work on concurrently.
- Teams need evidence that the product addresses the actual need, meets the agreed requirements, and warrants further investment.

## Lifecycle decisions

| Phase | Agreed direction |
| --- | --- |
| Requirements Engineering | Gather evidence, assess whether to build, model the need, and agree on requirements and ways to check them. The human and agent agree on the depth of work and when to advance. |
| Design | Collaborate on the design and its tradeoffs through the first complete release. The human chooses which design to adopt. Both the human and lead agent must agree the whole design is ready before Implementation starts. |
| Implementation | Generate code and tests and verify work against the approved requirements and design. Deliver through milestones from MVP to first complete release using the issue workflow below. |
| Maintenance | Begin after the first complete release satisfies its agreed criteria. Evaluate features, patches, and dependency updates against the existing requirements, design, and verification rules. |

Validation and verification continue across phases. New evidence can reopen earlier decisions. Milestones are planned in both Requirements Engineering and Design. They organize delivery within the approved design. MVP and first complete release may coincide if the agreed scope supports it.

The user drives approvals and progression by default. The project can define how approval is communicated. Direct confirmation, an issue label, and project status are possible signals. Where mutual agreement is required, that signal records the human side of the decision.

## Requirements Engineering

1. Start with a problem or idea. The human and agent agree on the likely scope, stakeholders, and appropriate depth. A solo project may use a direct conversation and diagram review. A tool for hundreds of developers may require broader elicitation and stakeholder review.
2. Collect and persist evidence. The agent can assist with research, surveys, interview guides, and introductions. Humans engage stakeholders and contribute artifacts from those conversations.
3. Model stakeholder goals and conflicts. Assess existing solutions and stop the build initiative if one meets the need. If material gaps remain, investigate feasibility and flag legal questions for qualified review.
4. Model use cases, domains, entities, lifecycles, scenarios, workflows, and high-level components using UML-based artifacts. The authoring tools are an implementation choice.
5. Derive functional and quality requirements, including relevant availability, security, and performance constraints. Draft validation scenarios for stakeholder needs and verification scenarios for agreed requirements.
6. Review and revise with the client. At agreement, record a versioned requirements baseline and preserve supporting evidence. A human command or an agent action after agreement could initiate the same transition. Design receives read-only access to the baseline, while reopening Requirements Engineering permits revisions.

## Design

- The human and lead agent discuss the design synchronously and work on a shared draft. Either can edit it directly or propose a separate revision. The human can overwrite a draft and ask the agent to review it.
- Version both Requirements Engineering and Design artifacts. Preserve prior revisions, approved baselines, and rationale. Link consequential design choices to the requirements, tradeoffs, and edge cases they address.
- Optionally delegate alternative designs to subagents using the same criteria. Present meaningfully different proposals together for the human to compare. Branches, commits, and web views are implementation options.
- The approval applies to the whole design through the first complete release. Work can still be organized and delivered by milestone after approval.

## Implementation workflow

During Design, the human and lead agent assess each issue against the design and agree on which review stages apply, who performs them, and what evidence the human expects. The steps below describe the full review path. Evidence can include screenshots or video where useful. The orchestrator uses the task graph to select ready issues and tracks their progress through a Kanban-style workflow.

1. **Implement.** The developer agent writes the code and tests and iterates until the relevant checks pass.
2. **Review code and tests.** An engineering QA agent checks that the tests are sound, exercises edge cases, and reviews the code against the approved design. The developer and engineering QA share the issue's environment so they can run the same checks and work with the same code and tests. If QA finds gaps, it can add tests and send findings to the orchestrator, which reactivates the developer and routes the revised work back through QA.
3. **Validate against requirements.** A formal QA reviewer evaluates the changes against the requirements and issue acceptance criteria after engineering QA clears them. The reviewer records findings and evidence for the human.
4. **Open a pull request for human review.** After formal QA clears the issue, the orchestrated workflow opens a pull request with both QA reviews and any evidence agreed during Design. The human reviews the result and can approve it or steer further work.
5. **Route revisions.** The human gives steering to the orchestrator. It passes that direction to the developer and carries it through the applicable QA and review steps so the revised result is checked before returning to the human.

### Integration and dependency readiness

During Design, the human and lead agent agree on what evidence unlocks dependent issues. The criteria can reflect the project's CI pipeline, integration branch, release candidate process, and required checks. For example, a team may require an approved merge followed by fast checks, or wait for slower integration checks on a staged candidate. Eligibility to start dependent work and the human decision to accept or publish a milestone remain separate.

Record the agreed rules in the approved design in a form the orchestrator can apply. At the transition to Implementation, activate orchestration skills configured for those rules and deactivate the Design skills. Preserve both the Design and Requirements Engineering baselines and their supporting artifacts so implementation and QA can trace the rules back to their rationale.

## Maintenance workflow

Maintenance starts from the accepted product baseline. Existing requirements, design decisions, and verification rules govern each increment. Review the impact of incoming changes before implementation, tracing them from stakeholder goals through affected use cases, domain models, requirements, and design. The depth of the review depends on what the change affects.

| Change | Expected workflow |
| --- | --- |
| New feature | Check the proposed behavior against existing goals and commitments. Review affected use cases, domain models, requirements, design, and verification. Agree on and version any needed amendments before implementing the feature and its tests. |
| Bug fix | Confirm the expected behavior against the existing baseline. Use a focused review, add a regression test or verification scenario, and implement the correction under the existing verification rules. |
| Dependency update | Use a lightweight workflow. Check relevant compatibility impact, run the applicable existing checks, and commit the dependency update if those checks pass. |

Before editing artifacts or code, assess the likely impact on existing commitments, consumers, and verification. The human and agent can jointly preauthorize categories of work within explicit limits. If a change falls outside those limits or needs to amend an existing commitment, surface the findings and agree on how to proceed before making the change.

Maintenance can reopen Requirements Engineering or Design for an increment. Prioritize the change against the product's goals, keep the affected scope as small as practical, and amend the affected artifacts before implementation. Preserve prior decisions and verification evidence so changed and unaffected areas can both be accounted for. A larger redesign or rebuild requires an explicit decision justified by its impact and priority.

## Cross-phase candidate requirements

- **Context and traceability.** Carry task scope, exclusions, relevant requirements and design decisions, progress, and acceptance evidence across providers. Give QA the agreed criteria and code standards it needs to verify work.
- **Skills.** Select task- and phase-specific skills. Prefer project-authored skills where project knowledge or trust matters. Address provenance and review for third-party skills. Preserve evidence and baselines when changing the active skill set.
- **Access.** Allow an orchestrator to have a wider view than an implementer or reviewer. Enforce role- and task-specific access to files and project material independently of what context is sent to an agent.
- **Task graph.** Help draft and review issues, dependencies, and acceptance criteria. Show milestones and epics with colors and labels, and make ready and blocked work visible. Expose readiness locally so an orchestrator can dispatch agents as needed in the current parallel work, accounting for work already claimed by humans or agents. How shared-file or interface conflicts affect dispatch is open.

## Milestone and release control

- The human decides whether to accept a milestone and continue to the next iteration of issues. The orchestrator tracks that decision and coordinates scheduling and release work, including tagging and creating a release on GitHub or the project's equivalent when authorized.
- While MVP acceptance is pending, the orchestrator can prepare later-milestone work in a separate branch. It keeps that work associated with the pending decision and holds formal milestone advancement until the human agrees.
- If MVP feedback changes requirements or design, first check whether the change invalidates each in-progress issue. For an invalidated issue, the orchestrator stops execution, records the assignment as canceled, and removes the agent’s resumable state and isolated work. The canceled assignment must be ineligible for dispatch or recovery, including after an orchestrator restart or provider handoff. Retain the issue and cancellation reason for traceability. Otherwise, it parks the issue at a safe point and preserves its branch, references, and progress for reassessment.
- The human and orchestrator decide where to address the feedback. A change to an agreed requirement reopens Requirements Engineering. A change to how the requirements are satisfied reopens Design. Reassess parked work against the revised baseline. Update the issue scope if the change affects it, then resume. If the scope still fits, resume as planned.
- Design determines how to isolate and dispose of canceled work. Options include discarding a container, removing a worktree, or deleting a local branch. The project decides how to handle remote branches.

## Later product trials

The UML ↔ code extension and a digital twin builder for interconnected microcontrollers are trial projects for the AI product development system once it is ready. For the UML trial, the current concept is to reuse BigUML for rendering, explore code generation from source UML, link operations to behavior diagrams, and consider editor-based tests. These are trial inputs rather than current implementation work.

## Open decisions

- Specify how the task graph represents conflicts among otherwise independent issues.
- Validate provider handoff, artifact versioning, access, and phase transition scenarios before selecting implementation mechanisms.
