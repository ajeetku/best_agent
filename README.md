# Best Agent

**An experimental repository for building an offline AI developer agent with Gemma 4.**

Best Agent is my project for exploring how a local language model can support software-engineering workflows: understanding a codebase, investigating failures, proposing targeted changes, and checking whether those changes are safe.

The project is being developed in the context of the [Kaggle Gemma 4 Developer Agent competition](https://www.kaggle.com/competitions/gemma-4-developer-agent).

> **Project status:** Early scaffold / active development. The repository currently contains the initial configuration, prompt, skill, and sub-agent file structure. The complete agent workflow and runnable implementation are not yet available. Planned capabilities below describe the direction of the project, not features that are already working.

## Vision

Move beyond a chat interface that only explains code. The goal is to build an agentic workflow that can inspect a repository, form a plan, use focused tools, make controlled edits, and validate the result—with a strong emphasis on local/offline execution and predictable behavior.

## Intended workflow

1. **Understand** — inspect the repository structure and identify relevant files and dependencies.
2. **Navigate** — trace code paths and gather the context needed to investigate a task.
3. **Analyze** — reason about the reported failure and identify likely root causes.
4. **Plan** — propose a small, reviewable sequence of changes.
5. **Edit safely** — make focused changes while preserving unrelated code.
6. **Verify** — run relevant checks and inspect the resulting diff before considering the task complete.

## Planned architecture

The current repository layout sketches a modular, multi-agent design:

| Component | Intended responsibility |
|---|---|
| Orchestrator | Coordinate the task lifecycle and delegate work |
| Navigator | Locate relevant files and gather repository context |
| Analyzer | Investigate failures and reason about root causes |
| Editor | Prepare and apply focused code changes |
| Verifier | Review changes and evaluate validation results |
| Skills | Package reusable procedures for failure analysis, localization, and safe editing |
| Prompts | Keep role-specific instructions separate and maintainable |
| Configs | Centralize model sampling and evaluation settings |

These are architectural roles represented by the initial repository scaffold; their implementation and integration are still in progress.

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
