---
description: A task that names 7 files must start the delegate skill.
max_turns: 6
allowed_tools: [Read, Glob, Grep, Skill]
---

Add a `--json` flag to every command of this CLI. The commands are in `src/commands/init.ts`, `src/commands/build.ts`, `src/commands/deploy.ts`, `src/commands/status.ts`, `src/commands/logs.ts`, and `src/commands/rollback.ts`. Put a shared `printJson` helper in `src/output.ts` and call it from each command.
