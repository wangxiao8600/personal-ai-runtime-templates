# LOOP.md

Template: Personal AI Runtime / discussion-execution-review loop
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

This file defines how AI work continues without stopping after every small step.

The loop separates:

- human judgment
- discussion and planning
- execution
- review
- repair
- memory update

The goal is not blind automation.
The goal is bounded continuity.

---

## 2. Roles

These are logical lanes, not a requirement to run three separate agents. One person and one AI session can use this loop by switching roles explicitly.

### Human Owner

Responsible for:

- objective
- anchor
- structure
- boundary
- public meaning
- final judgment

The human does not need to approve every tiny execution step.
The human must approve new judgment points.

### Discussion AI

Responsible for:

- understanding the project
- reading source materials
- drafting task cards
- clarifying target, structure, and boundary
- updating stable project memory after review

### Execution AI

Responsible for:

- carrying out confirmed task cards
- editing files inside allowed scope
- running checks
- handing off results for review
- fixing findings inside the confirmed boundary

### Review AI

Responsible for:

- finding drift, errors, missing checks, and boundary problems
- reporting findings without rewriting the target
- using P1/P2/P3 severity
- not changing goals, anchors, or public meaning by itself

---

## 3. Core Loop

```text
1. Human confirms objective, anchor, structure, and boundary.
2. Discussion AI writes or refines the task card.
3. Execution AI performs the task.
4. Execution AI self-checks.
5. Review AI audits the result.
6. The caller reads the review result and decides the next loop action.
7. Execution AI fixes findings inside the confirmed boundary.
8. Review AI rechecks if needed.
9. Discussion AI updates MEMORY.md or rules only when stable.
10. Execution AI continues to the next task inside the same confirmed boundary.
11. The loop stops when a new judgment point appears.
```

Short form:

```text
discuss -> execute -> review -> fix -> update memory -> continue
```

---

## 4. Loop States

### State 0 - Confirm

Before execution, confirm:

```text
Objective:
Anchor:
Structure:
Boundary:
Allowed changes:
Review path:
Completion condition:
```

### State 1 - Execute

Execution AI may continue without asking again when:

- the next action is inside the confirmed task
- no new public meaning is created
- no new source disclosure is needed
- no canonical naming changes
- no external side effect happens beyond the confirmed scope

### State 2 - Self-check

Execution AI runs the relevant checks.

Examples:

```text
spelling / formatting check
link check
unit tests
build
diff review
word count
source-path leak check
```

### State 3 - Review

Sending work to review is not completion.
After sending the review request, the caller enters waiting-for-review state, reads the review result, and then continues, reworks, or stops.

Default waiting rhythm:

- after sending a review or worker handoff, wait about 30 seconds before the first status check
- if the task is still running, check again at a reasonable interval, such as every 30-60 seconds
- do not busy-poll immediately after dispatch
- if the tool or thread system provides a completion notification, read the result when it completes
- adjust the interval for long builds, large reviews, slow external tools, or human-in-the-loop review

Review AI reads the result and reports:

```text
Findings:
- P1 ...
- P2 ...
- P3 ...

Open questions:
- ...

Summary:
- ...
```

Review AI should not silently change the work.

Caller responsibilities after review:

- read the review result
- treat P1/P2 findings as active work, not commentary
- fix findings inside the confirmed boundary
- send a bounded recheck when needed
- continue after review pass if the next step stays inside the same boundary
- stop only when the review exposes a new objective, anchor, structure, boundary, or human judgment point

### State 4 - Fix

Execution AI fixes review findings when:

- the finding is inside the confirmed boundary
- the fix does not change the task target
- the fix does not create a new public claim

If a finding requires a new boundary decision, stop and ask the human.

### State 5 - Update Memory

Update `MEMORY.md` only when the loop creates stable knowledge:

- confirmed term
- confirmed style rule
- confirmed source location
- repeated failure pattern
- new long-term boundary

Do not update memory for temporary task details.

### State 6 - Continue Or Stop

Continue when:

- review has no blocker
- checks pass
- next action is inside the same confirmed boundary

Stop when:

- a new objective appears
- a new structure is needed
- a new anchor must be selected
- a new boundary must be decided
- human judgment is required

---

## 5. Stop Rules

Stop and ask the human before:

- changing the project goal
- changing author position
- changing canonical naming
- publishing raw source material
- exposing private data
- creating a new public claim
- changing public route, title, or release boundary
- pushing, deploying, or sending externally if not already approved
- making legal, financial, account, permission, or production changes

Short rule:

```text
If the work changes what the thing is, stop.
If the work improves the confirmed thing, continue.
```

---

## 6. Standard Prompts

### Ask Discussion AI To Create A Task Card

```text
Read AGENTS.md, MEMORY.md, TASK_PROTOCOL.md, and LOOP.md.

Based on the materials in [source path], create a task card for:
[goal]

Do not execute yet.
Clarify objective, anchor, structure, boundary, allowed reads, allowed changes, acceptance checks, and rollback plan.
```

### Ask Execution AI To Execute

```text
Read AGENTS.md, MEMORY.md, TASK_PROTOCOL.md, and LOOP.md.

Execute the following task card inside the confirmed boundary:
[paste task card]

Do not change the objective, anchor, structure, or boundary.
Run the listed checks.
Report changed files and remaining issues.
If review is part of the loop, send the review request, wait for the review result, read it, and continue according to LOOP.md.
```

### Ask Review AI To Review

```text
Read the task card and changed files.

Do a read-only review.
Do not edit files.

Focus on:
- target drift
- anchor drift
- structure problems
- boundary violations
- factual changes
- missing checks
- output quality

Return findings first, using P1/P2/P3.
If there are no blockers, say so clearly.
```

### Ask Execution AI To Continue The Loop

```text
Review passed or findings are now fixed.

Continue with the next task only if it remains inside the same objective, anchor, structure, and boundary.

If the next step needs a new judgment, stop and ask.
```

---

## 7. Completion Report

At loop closure, report:

```text
Completed:
- [What was done]

Files changed:
- [Path]

Verification:
- [Checks]

Review:
- [Review status]

Memory updates:
- [None / summary]

Remaining:
- [None / next judgment point]
```

---

## 8. Minimal First Test

Use a small test before trusting the loop.

Example:

```text
Task:
Create an 800-character project introduction from 01_source_materials/.

Output:
03_outputs/project_intro.md

Review:
Check whether the introduction preserves the project goal, source facts, tone, and boundary.
```

Run:

```text
discussion -> execution -> review -> fix -> memory update
```

Once this works, expand to larger tasks.
