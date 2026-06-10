# MEMORY.md

Template: Personal AI Runtime / project memory
Template pack version: v0.1.0
Release date: 2026-06-10
Template author: Wang Xiao
Website: https://oathai.io
Workspace owner field: [Your name or project owner]
Project: [Project name]
Status: starter template
License suggestion: CC BY-SA 4.0 for this template text, unless your project uses another license.

---

## 1. Purpose

This file stores stable project memory for AI collaborators.

It should help future AI sessions understand:

- what this project is
- what has already been confirmed
- which terms and names must remain stable
- where source material lives
- what is currently in progress
- what should not be repeatedly asked again

This is not a diary.
It is a compact memory layer.

---

## 2. Project Snapshot

Project name:

```text
[Project name]
```

One-sentence description:

```text
[What this project does or is trying to produce]
```

Current project stage:

```text
[idea / research / drafting / build / review / publication / maintenance]
```

Primary human owner:

```text
[Name]
```

Main AI roles:

```text
Discussion AI: [thread or tool name]
Execution AI: [thread or tool name]
Review AI: [thread or tool name]
```

These are logical lanes. They may be separate tools, separate threads, one AI session switching roles, or a human-AI workflow.

---

## 3. Confirmed Goals

Record only goals that have been confirmed by the human owner.

```text
1. [Confirmed goal]
2. [Confirmed goal]
3. [Confirmed goal]
```

Do not add speculative goals here.
Put open ideas under `Open Questions`.

---

## 4. Core Anchors

Anchors are facts, decisions, terms, source documents, or author positions that should not drift.

```text
- [Anchor name]: [What must stay stable]
- [Anchor name]: [What must stay stable]
```

Examples:

```text
- Project title: use "[canonical title]" unless the human owner changes it.
- Author position: preserve the claim that [confirmed claim].
- Source folder: source materials live in 01_source_materials/.
```

---

## 5. Canonical Names And Terms

Use this section to prevent accidental renaming.

| Term | Canonical form | Do not replace with | Notes |
| --- | --- | --- | --- |
| [term] | [canonical form] | [bad variants] | [usage note] |

Rules:

- do not rename for visual consistency alone
- do not rewrite historical names into current names unless asked
- distinguish public title, internal codename, file name, and route name when needed

---

## 6. Source Map

Where to read:

| Source area | Path or link | Use for | Boundary |
| --- | --- | --- | --- |
| Source materials | `01_source_materials/` | raw facts and drafts | read-only unless instructed |
| AI workdocs | `02_ai_workdocs/` | memory, tasks, reviews | may update when stable |
| Outputs | `03_outputs/` | deliverables | write task outputs here |

Sensitive sources:

```text
- [Path or category]: [read-only / paraphrase only / do not publish / ask first]
```

---

## 7. Style And Preference Memory

Confirmed preferences:

```text
- [Preference]
- [Preference]
```

Avoid:

```text
- [Known unwanted wording or behavior]
- [Known unwanted pattern]
```

When unsure, preserve the original authorial intent and ask before changing the public meaning.

---

## 8. Current State

Last updated:

```text
[YYYY-MM-DD]
```

Current focus:

```text
[What the project is currently working on]
```

Recently completed:

```text
- [Completed item]
- [Completed item]
```

Pending:

```text
- [Pending item]
- [Pending item]
```

Blocked:

```text
- [Blocker and what is needed]
```

---

## 9. Open Questions

These require human judgment.

```text
1. [Question]
2. [Question]
```

Do not silently resolve these unless the task explicitly asks for analysis options.

---

## 10. Memory Update Rules

Update `MEMORY.md` when:

- a goal is confirmed
- a term becomes canonical
- a source location changes
- a stable style preference is established
- a recurring error needs future prevention
- a task creates a new long-term boundary

Do not update `MEMORY.md` for:

- one-off task details
- temporary wording experiments
- speculative ideas
- unreviewed model guesses

When updating, add a short entry here:

```text
YYYY-MM-DD - [What changed and why]
```
