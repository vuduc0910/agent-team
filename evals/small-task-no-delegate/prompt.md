---
description: A task that changes 1 file must not start the delegate skill.
max_turns: 6
allowed_tools: [Read, Glob, Grep, Skill]
---

In `src/config.ts`, rename the constant `DEFAULT_TIMEOUT` to `DEFAULT_TIMEOUT_MS`. Only that file uses it.
