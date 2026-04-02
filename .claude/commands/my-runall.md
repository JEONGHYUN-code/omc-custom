---
description: 4단계(research→plan→code→close)를 중단 없이 한번에 수행합니다
---

Execute all four workflow stages in sequence without stopping for user confirmation between stages.

## Instructions

Read the agent constitution from `.claude/rules/agent-constitution.md`.

Then execute the following four stages in order. After each stage completes, proceed immediately to the next stage. Do NOT pause for user input between stages.

### Stage 1: Research

Read `.claude/commands/my-research.md` and follow all instructions in that file.

### Stage 2: Plan

Read `.claude/commands/my-plan.md` and follow all instructions in that file.

### Stage 3: Code

Read `.claude/commands/my-code.md` and follow all instructions in that file, EXCEPT: skip the final close step ("After verification passes, perform the close steps…"). Stage 4 below handles close separately.

### Stage 4: Close

Read `.claude/commands/my-close.md` and follow all instructions in that file.

## Important

- Do NOT ask the user for confirmation or approval between stages.
- Each stage must complete fully before the next stage begins.
- If a stage fails (e.g., verification fails after 3 retries in Code stage), stop and report the failure instead of continuing to the next stage.
