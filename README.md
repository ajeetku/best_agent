# Best Agent

**An experimental repository for building an offline AI developer agent with Gemma 4.**

Best Agent is my project for exploring how a local language model can support software-engineering workflows: understanding a codebase, investigating failures, proposing targeted changes, and checking whether those changes are safe.

The project is being developed in the context of the [Kaggle Gemma 4 Developer Agent competition](https://www.kaggle.com/competitions/gemma-4-developer-agent).

> **Project status:** Early scaffold / active development. The repository currently contains the initial configuration, prompt, skill, and sub-agent file structure. The complete agent workflow and runnable implementation are not yet available. The architecture below is a target design, not a claim that these components are already implemented or integrated.

## Vision

Move beyond a chat interface that only explains code. The goal is to build an agentic workflow that can inspect a repository, form a plan, use focused tools, make controlled edits, and validate the result—with a strong emphasis on local/offline execution and predictable behavior.

## Architecture

The diagram below illustrates the intended flow. A task is coordinated by the orchestrator, specialist agents handle focused responsibilities, and a guarded tool layer mediates repository access, edits, and validation. The verifier can send failed checks back for further investigation and correction.

```mermaid
flowchart TB
    U["Developer / Coding Task"] --> O["Orchestrator"]
    
    subgraph LOCAL["Local Agent Runtime"]
        M["Gemma 4 Model"]
        O <--> M
        
        O --> N["Navigator Agent"]
        O --> A["Analyzer Agent"]
        O --> E["Editor Agent"]
        O --> V["Verifier Agent"]
        
        N --> C["Repository Context"]
        C --> A
        A --> P["Change Plan"]
        P --> E
        E --> V
        V -->|"Checks fail: investigate / revise"| A
    end

    subgraph TOOLS["Guarded Developer Tools"]
        FS["Repository & File Tools"]
        ED["Controlled Edit Operations"]
        TEST["Test / Lint / Validation"]
    end

    N <--> FS
    E <--> ED
    V <--> TEST
    V --> R["Reviewed Result & Change Summary"]
    R --> U

    SK["Reusable Skills<br/>Failure Analysis · Localization · Safe Editing"] -.-> N
    SK -.-> A
    SK -.-> E
    SK -.-> V

    style LOCAL fill:#eaf3ff,stroke:#3973ac,stroke-width:1px
    style TOOLS fill:#f4f4f4,stroke:#777,stroke-width:1px
```

### Architecture responsibilities

| Component | Intended responsibility |
|---|---|
| **Gemma 4 model** | Local reasoning and language-model capability for agent tasks |
| **Orchestrator** | Coordinate the task lifecycle, manage context, and delegate work |
| **Navigator** | Locate relevant files and gather repository context |
| **Analyzer** | Investigate failures, trace likely causes, and propose a change plan |
| **Editor** | Prepare and apply focused, controlled code changes |
| **Verifier** | Review the diff and run relevant checks |
| **Guarded tools** | Provide constrained repository, editing, and validation operations |
| **Reusable skills** | Capture procedures for failure analysis, localization, and safe editing |

These are planned roles represented by the initial repository scaffold. Their implementation, tool contracts, and integration are still in progress.

## Intended workflow

1. **Understand** — inspect the repository structure and identify relevant files and dependencies.
2. **Navigate** — trace code paths and gather the context needed to investigate a task.
3. **Analyze** — reason about the reported failure and identify likely root causes.
4. **Plan** — propose a small, reviewable sequence of changes.
5. **Edit safely** — make focused changes while preserving unrelated code.
6. **Verify** — run relevant checks and inspect the resulting diff before considering the task complete.

## Repository structure

```text
.
├── agent.yaml
├── eval_config.yaml
├── configs/
│   └── sampling.yaml
├── prompts/
│   ├── analyzer.md
│   ├── editor.md
│   ├── navigator.md
│   ├── orchestrator.md
│   └── verifier.md
├── skills/
│   ├── analyze_failure/
│   ├── localize/
│   └── safe_edit/
└── sub_agents/
    ├── analyzer.yaml
    ├── editor.yaml
    ├── navigator.yaml
    └── verifier.yaml
```

## Design priorities

- **Local-first:** target an offline-capable workflow using Gemma 4, subject to the model/runtime constraints of the competition.
- **Repository awareness:** use codebase context rather than relying only on isolated snippets.
- **Controlled changes:** favor small, explainable edits over broad, unreviewed rewrites.
- **Verification:** distinguish a proposed fix from a fix that has passed relevant checks.
- **Modularity:** keep orchestration, specialist roles, prompts, skills, and configuration independently maintainable.

## Current development focus

The next milestones are to:

- Define the agent input/output contract and execution entry point.
- Implement repository navigation and task-context collection.
- Connect the specialist roles through an orchestrator.
- Add safe file-editing and validation tools.
- Configure Gemma 4 inference for the target competition environment.
- Test against representative software-engineering tasks and report measured results.

## Competition

This project is being developed for the [Gemma 4 Developer Agent Kaggle Competition](https://www.kaggle.com/competitions/gemma-4-developer-agent). Competition compatibility, runtime behavior, and evaluation results will be documented as they are implemented and tested.

## Feedback and collaboration

I welcome feedback from developers, AI engineers, and agent researchers—especially around:

- Reliable repository-level reasoning
- Multi-agent orchestration versus a simpler single-agent design
- Safe code modification and verification
- Running capable coding agents within offline or constrained environments

If you have suggestions, feel free to open a GitHub issue or start a discussion.

## Links

- **Repository:** https://github.com/ajeetku/best_agent
- **Competition:** https://www.kaggle.com/competitions/gemma-4-developer-agent

---

*Built as an ongoing experiment in practical, reliable agentic software engineering.*
