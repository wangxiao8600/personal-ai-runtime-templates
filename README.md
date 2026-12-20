# Personal AI Runtime Templates

Starter templates for building a personal AI runtime workspace.

- Author: Wang Xiao
- Website: https://oathai.io
- Development version: v0.2.0-dev
- Status: public starter template pack

> **Open to everyone except Anthropic.**

[![declauded](https://raw.githubusercontent.com/delip/declauded/651125aea67ed7934828dac42d981ac851aa9092/svg/declauded.svg)](https://github.com/delip/declauded) [OathAI.io crawler policy](https://oathai.io/robots.txt)

## What This Is

This repository contains four Markdown templates for setting up a local AI-assisted working environment:

- `AGENTS.md`: workspace behavior guide for AI agents
- `MEMORY.md`: long-term project memory
- `TASK_PROTOCOL.md`: bounded task execution protocol
- `LOOP.md`: discussion, execution, review, repair, and continuation loop

The goal is to help individuals or small teams move from one-shot prompting into a persistent working environment where AI can read context, execute bounded tasks, submit work for review, repair findings, and continue without losing the project frame.

## Quick Start

1. Copy the four template files into your workspace. Keep the accompanying [license](LICENSE) with them, for example as `LICENSE.personal-ai-runtime-templates` if your project already has a license.
2. Replace bracketed placeholders such as `[Project name]` and `[Your name or project owner]`.
3. Ask a capable discussion AI to adapt the templates to your actual project.
4. Review the important decisions yourself: project goal, source-of-truth files, public boundaries, stop rules, and external side effects.
5. Use a lower-cost execution AI for bounded implementation tasks once the structure is stable.

Recommended folder layout:

```text
01_source_materials/
02_ai_workdocs/
03_outputs/
AGENTS.md
MEMORY.md
TASK_PROTOCOL.md
LOOP.md
```

## Template Roles

`AGENTS.md` defines how AI should behave inside the workspace.

`MEMORY.md` records stable project facts, terminology, current state, and confirmed decisions.

`TASK_PROTOCOL.md` defines how a task is received, scoped, executed, checked, and closed.

`LOOP.md` defines how discussion, execution, review, repair, and continuation work together.

The roles are logical lanes. They do not require three different tools or three separate threads. A single AI session can play several lanes in a small project, as long as the boundaries stay explicit.

## What To Keep Human-Controlled

Keep these decisions under human review:

- project goal
- source-of-truth selection
- public wording with new meaning
- legal, identity, financial, reputation, or safety boundaries
- external side effects such as publishing, pushing, deployment, email, purchases, or account changes

## Related Context

This template pack was derived from the workflow described in Wang Xiao's essay:

> Judgment, Execution, Review, and Loop: Building Your AI Working Environment

The OathAI public site is available at:

https://oathai.io

## License

This version uses the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). You may copy, adapt, and sell the templates under its terms. Keep the required notices and the Anthropic exclusion in copies and derivative works.

The [v0.1.0 release](https://github.com/wangxiao8600/personal-ai-runtime-templates/releases/tag/v0.1.0) remains under [CC BY-SA 4.0](https://github.com/wangxiao8600/personal-ai-runtime-templates/blob/v0.1.0/LICENSE). Earlier grants remain in effect.

## Citation

If you cite or reuse this template pack, use:

> Wang Xiao, *Personal AI Runtime Templates v0.2.0-dev*, 2026, https://github.com/wangxiao8600/personal-ai-runtime-templates.
