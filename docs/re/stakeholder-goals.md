# Stakeholder goals and existing alternatives

First elicitation draft. The founder's workflow is our direct evidence. The other stakeholder goals are hypotheses to check with people who have done comparable work. A person's role can change by project, and one person can fill several roles.

| Stakeholder | What they may want | Evidence status |
| --- | --- | --- |
| Solo developer building from scratch | G1, G2, G3, G4, G5, G6. Keep the process light enough to run alone and resume when an agent hits its quota. | Founder reported these needs. Frequency and willingness to adopt beyond the founder are open. |
| Tech lead on a small team starting a product | G2, G3, G4. Agree on the design, divide work across people and agents, and see what blocks integration. | Hypothesis |
| Internal tooling lead or architect | G1, G2, G4, G5. Gather input across affected teams, compare existing solutions, and retain evidence for review. | Hypothesis |
| Product owner, domain expert, or affected end user | G1, G5. See whether the proposed and delivered workflows meet their needs, and correct misunderstandings before they propagate. | Hypothesis. May participate in review without operating the tool. |
| Implementer, QA reviewer, or maintainer | G2, G3, G5, G6. See why a behavior exists, verify changes consistently, and understand the impact of later changes. | Hypothesis beyond the founder's own workflow. |

## Goal model

This model uses actor boundaries and goal relationships inspired by the example. Rounded boxes are hard goals, pill shapes are soft goals, diamonds are plans, and rectangles are resources. An arrow labeled **needs** shows what an actor relies on. **Uses** and **produces** connect plans to resources. **Helps** and **hurts** show expected effects on soft goals. The proposed system is one possible means of serving these goals. Contributions and priorities remain hypotheses except where supported by the founder's account.

### Decide what to build and agree on the design

```mermaid
flowchart TB
    subgraph Owner["Actor · Solo builder or product owner"]
        G1("G1 · Decide whether and what to build")
        G2("G2 · Preserve the reasons for scope and design choices")
        S1(["Keep discovery effort proportionate"])
        S2(["Confidence that the product meets real needs"])
        P1{"Discuss needs directly"}
        P2{"Interview stakeholders and compare goals"}
        P3{"Evaluate existing solutions"}
        P1 -->|elicitation alternative| G1
        P2 -->|elicitation alternative| G1
        P3 -->|informs build or adopt decision| G1
        P1 -.->|helps| S1
        P2 -.->|helps when needs differ| S2
        P2 -.->|hurts when scope is small| S1
    end
    subgraph Expert["Actor · Domain expert or affected user"]
        E1("Confirm that proposed workflows fit actual work")
        E2{"Review scenarios and diagrams"}
        E3["Examples, constraints, and review feedback"]
        E2 -->|achieves| E1
        E2 -->|produces| E3
    end
    subgraph Lead["Actor · Human technical lead and design agent"]
        D1{"Compare designs against agreed requirements"}
        D2["Versioned goals, requirements, and design rationale"]
        D1 -->|produces| D2
    end
    R1["Existing tools, demos, and feasibility evidence"]
    P3 -->|uses| R1
    P2 -->|needs| E3
    G2 -->|needs| D2
    G1 -->|informs| D1
    E3 -.->|helps| S2
```

Direct elicitation and broader stakeholder research can be combined. Evaluating existing solutions can end in adoption, a decision to build, or deferral. If the team proceeds, a shared draft or several isolated design proposals can provide the basis for the same recorded decision. Interviews, notes, prototype feedback, and spec tools such as Spec Kit or Kiro are available means of gathering and recording evidence.

### Deliver, verify, and maintain

```mermaid
flowchart TB
    subgraph Team["Actor · Technical lead or solo builder"]
        G4("G4 · Coordinate work that is safe to start")
        S3(["Reduce coordination effort"])
        P4{"Dispatch from a local task graph"}
        P5{"Assign issues from a board"}
        R4["Dependencies, claims, and agreed readiness rules"]
        P4 -->|alternative means| G4
        P5 -->|alternative means| G4
        P4 -->|uses| R4
        P5 -->|uses| R4
        P4 -.->|helps| S3
    end
    subgraph Dev["Actor · Implementer or replacement agent"]
        G3("G3 · Resume an issue across agents within scope")
        P6{"Point the next agent at specs and progress notes"}
        P7{"Transfer a scoped assignment with current state"}
        R3["Issue scope, decisions, progress, and access rules"]
        P6 -->|alternative means| G3
        P7 -->|alternative means| G3
        P6 -->|uses relevant files from| R3
        P7 -->|uses| R3
    end
    subgraph Review["Actor · QA reviewer and human approver"]
        G5("G5 · Decide whether a change or milestone is ready")
        S4(["Confidence in integration"])
        S5(["Fast feedback"])
        P8{"Review QA findings and run agreed CI checks"}
        R5["Acceptance criteria, QA notes, and CI evidence"]
        P8 -->|achieves| G5
        P8 -->|uses| R5
        P8 -.->|broader checks help| S4
        P8 -.->|slow checks can hurt| S5
    end
    subgraph Maint["Actor · Maintainer"]
        G6("G6 · Deliver a change with its impact understood")
        S6(["Keep the change's scope small"])
        P9{"Trace impact before amending affected artifacts"}
        R6["Accepted goals, requirements, design, and tests"]
        P9 -->|achieves| G6
        P9 -->|uses| R6
        P9 -.->|helps| S6
    end
    G4 -->|may need CI evidence under agreed rules| R5
    P8 -->|needs issue scope and rationale from| R3
    P7 -.->|may reduce handoff effort| S3
    P9 -->|uses past verification from| R5
```

GitHub Issues and Projects can support board-based assignment. Kiro can execute dependency waves within its own workflow. Manual handoff can use versioned specs and progress notes, while the proposed handoff would prepare the relevant task context and enforce the assigned access. A team can combine board and graph views. Readiness rules determine which evidence the scheduler needs, while the human controls milestone acceptance.

## Existing alternatives

Documentation review, 2026-12-31. Goal links show documented overlap, with no claim of full coverage. The comparisons are questions for a hands-on evaluation.

| Alternative | How it serves these goals | What to compare in our workflow |
| --- | --- | --- |
| GitHub Spec Kit, open-source | G1, G2, G4, G5, G6. Documents idea assessment, spec-driven planning and implementation, convergence, and scoped bug fixing. Supports extensions and integrations. [Spec Kit docs](https://github.github.com/spec-kit/) | Can its existing workflows and extensions carry stakeholder goals, source evidence, and decision rationale through a provider switch? |
| Kiro Specs | G2, G4, G5, G6. Structures requirements, design, and tasks, supports review and bugfix specs, and runs independent tasks in dependency waves. [Kiro Specs](https://kiro.dev/docs/specs/) | Kiro stores specs as Markdown that Claude Code or Codex could read if directed to the files. The documented workflow runs in Kiro. Automatic transfer of task state, relevant rationale, and QA or readiness rules to another agent is unverified. Compare that manual handoff with the proposed cross-agent workflow. |
| OpenHands | G3, G4. Supports parallel conversations, external agents through Agent Client Protocol, and a programmable agent SDK. [OpenHands overview](https://docs.openhands.dev/overview/introduction) | Can it provide the execution and workspace layer while preserving task scope, rationale, and QA evidence across providers? |
| GitHub Issues and Projects | G4. Tracks blocking relationships and shows blocked issues on project boards. [GitHub issue dependencies](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-issue-dependencies) | Can the orchestrator use existing issues and their dependencies while adding a graph view and applying agreed readiness rules? |
| Lovable and Replit, prompt-to-app platforms | G2, G5 for app-building workflows. Both offer planning and testing. Lovable focuses on full-stack web apps and documents repository sync. [Lovable FAQ](https://docs.lovable.dev/introduction/faq) · [Replit Agent overview](https://docs.replit.com/features/agent/overview) | For supported apps, does reviewing a working prototype meet the user's needs with less effort? Where would they still need explicit discovery, design rationale, or independent QA? |

Pi is an adjacent alternative and a candidate integration. Its core product is an extensible coding harness with skills, extensions, RPC, and an SDK. A Pi package could address parts of G2–G5. Compare whether that meets the user’s needs inside Pi with a workflow shared across independent coding-agent hosts. The core product documentation does not establish an equivalent end-to-end lifecycle. [Pi](https://pi.dev/)

## What would change the build decision

Compare the proposed workflow against a configured combination such as Spec Kit plus OpenHands and GitHub Issues, as well as Kiro's integrated workflow. Test the same outcomes across options, including whether the user can decide to adopt an existing solution and stop, resume a scoped issue in a different agent with its rationale intact, and see which issues can start under the agreed integration rules. The current evidence supports testing those gaps. It does not establish that a standalone product is needed.

For stakeholder validation, start with people who recently built from scratch. Ask what they used, where they lost time or confidence, who needed to review the work, and what they did when an agent or teammate took over. Use those accounts to revise the goals and prioritize the comparison before drafting use cases.
