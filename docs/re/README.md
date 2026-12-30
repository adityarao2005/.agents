# Requirements engineering

Living record for the AI product development system. Update this record as decisions change, keeping agreed direction, candidate requirements, and open questions distinct. This is an elicitation synthesis awaiting review.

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
| Implementation | Generate code and tests and verify work against the approved requirements and design. Deliver through milestones from MVP to first complete release. Detailed workflow remains to be elicited. |
| Maintenance | Begin after the first complete release satisfies its agreed criteria. Evaluate new features and patches as increments and revisit earlier phases as needed. Detailed workflow remains to be elicited. |

Validation and verification continue across phases. New evidence can reopen earlier decisions. Milestones are planned in both Requirements Engineering and Design. They organize delivery within the approved design. MVP and first complete release may coincide if the agreed scope supports it.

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

## Cross-phase candidate requirements

- **Context and traceability.** Carry task scope, exclusions, relevant requirements and design decisions, progress, and acceptance evidence across providers. Give QA the agreed criteria and code standards it needs to verify work.
- **Skills.** Select task- and phase-specific skills. Prefer project-authored skills where project knowledge or trust matters. Address provenance and review for third-party skills. Preserve evidence and baselines when changing the active skill set.
- **Access.** Allow an orchestrator to have a wider view than an implementer or reviewer. Enforce role- and task-specific access to files and project material independently of what context is sent to an agent.
- **Task graph.** Help draft and review issues, dependencies, and acceptance criteria. Show milestones and epics with colors and labels, and make ready and blocked work visible. Expose readiness locally so an orchestrator can dispatch agents as needed in the current parallel work, accounting for work already claimed by humans or agents. How shared-file or interface conflicts affect dispatch is open.

## Later product trials

The UML ↔ code extension and a digital twin builder for interconnected microcontrollers are trial projects for the AI product development system once it is ready. For the UML trial, the current concept is to reuse BigUML for rendering, explore code generation from source UML, link operations to behavior diagrams, and consider editor-based tests. These are trial inputs rather than current implementation work.

## Open decisions

- Elicit the Implementation and Maintenance workflows and their completion criteria.
- Decide whether milestone acceptance can gate dispatch of otherwise ready work assigned to a later milestone.
- Specify how the task graph represents conflicts among otherwise independent issues.
- Validate provider handoff, artifact versioning, access, and phase transition scenarios before selecting implementation mechanisms.
