# TASK_PROTOCOL.md

Template: Personal AI Runtime / task execution protocol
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

This file defines how AI collaborators should receive, execute, verify, and hand off tasks.

It exists to prevent:

- unclear objectives
- scope drift
- source confusion
- hidden public-meaning changes
- work that cannot be reviewed or rolled back

Use this file before non-trivial work.

---

## 2. Minimum Task Card

Every non-trivial task should start with a card.

```text
TASK CARD

Task title:

Objective:

Non-goals:

Current state:

Allowed reads:

Allowed changes:

Forbidden changes:

Invariants:

Acceptance checks:

Rollback plan:

Handoff notes:
```

If the human gives only a short request, the discussion AI may draft this card and ask for confirmation when the boundary is unclear.

---

## 3. Field Guide

### Task title

A short operational name.

Example:

```text
Create first project introduction draft
```

### Objective

What must be completed.

### Non-goals

What this task is not trying to solve.

### Current state

Known facts before work starts.

### Allowed reads

Which files, folders, links, or notes may be read.

If sensitive sources are involved, specify:

```text
read only
paraphrase only
do not quote
do not publish
ask before using
```

### Allowed changes

Which files or output areas may be changed.

### Forbidden changes

What must not be touched.

### Invariants

What must remain true after the task.

Examples:

```text
- Keep canonical title unchanged.
- Do not change author position.
- Do not publish raw private notes.
- Do not create new routes or public claims.
```

### Acceptance checks

How to verify the work.

Examples:

```text
- Output file exists.
- Word count under 800 Chinese characters.
- No private path appears in public output.
- Review AI returns no P1/P2 findings.
```

### Rollback plan

How to undo the task if needed.

---

## 4. Default Execution Flow

Use this flow unless the task defines another one.

```text
1. Read AGENTS.md.
2. Read MEMORY.md.
3. Read this TASK_PROTOCOL.md.
4. Read task-specific sources.
5. Restate objective and boundary.
6. Execute only inside allowed changes.
7. Run acceptance checks.
8. Hand off to review.
9. Fix review findings inside the confirmed boundary.
10. Update MEMORY.md only for stable new knowledge.
```

---

## 5. Review Finding Levels

Use simple severity labels.

```text
P1 = blocker; must fix before use or publication.
P2 = important issue; fix in current loop unless it changes the boundary.
P3 = minor issue or polish; fix if cheap and aligned.
Note = observation, no required action.
```

Review output should start with findings.

Example:

```text
Findings

- P2: [file/path:line] The draft changes the confirmed project goal.
- P3: [file/path:line] The output location is not listed in the task card.

Open questions

- Should this phrase become canonical?
```

---

## 6. Stop Conditions

AI must stop and ask the human when a task requires:

- new objective
- new public meaning
- new source disclosure
- new canonical naming
- new route, file hierarchy, or project structure
- legal, copyright, financial, identity, reputation, or production-risk decision
- publishing raw material
- changing author position
- external side effects

Short rule:

```text
Judgment belongs to the human.
Execution belongs to the AI inside confirmed boundaries.
```

---

## 7. Output Placement

Default output paths:

```text
Drafts: 02_ai_workdocs/
Final deliverables: 03_outputs/
Task notes: 02_ai_workdocs/tasks/
Review notes: 02_ai_workdocs/reviews/
```

If these folders do not exist, the execution AI may create them only when the task allows workspace setup.

---

## 8. Verification Checklist

Before saying a task is complete, check:

```text
- Objective satisfied.
- Non-goals not pulled in.
- Only allowed files changed.
- No forbidden source disclosed.
- No canonical names changed without confirmation.
- Public meaning did not drift.
- Output exists at expected path.
- Review findings handled or recorded.
- MEMORY.md updated only if stable memory changed.
```

---

## 9. Handoff Format

Use this short completion report:

```text
Done:
- [What changed]

Files:
- [Path]

Checks:
- [Check run]

Review:
- [No blocker / findings fixed / pending review]

Needs human:
- [Only if judgment is needed]
```
