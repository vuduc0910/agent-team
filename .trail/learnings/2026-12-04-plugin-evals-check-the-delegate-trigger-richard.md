---
title: Plugin evals check the delegate trigger with free graders that score in both arms
author: Richard
date: 2026-12-04
branch: main
cost: { minutes: 1, tokens: 7420 }
id: l-0ec5e5f1
scope: repo
status: active
src: agent
---

## Decided
- The eval suite checks only when the Leader starts the delegate skill. A task that names 7 files must start it. A task that changes 1 file must not.
- Both graders are `tool_used` on the Skill tool, so a run pays for no judge model.
- Each grader has `arm: both`. In the default two-arm run (with the plugin and without), a `tool_used: Skill` grader without `arm: both` is only a "plugin fired" indicator and is not part of the score.
- `max_turns` is 6.

## Tried and ruled out
- `max_turns: 4`: the baseline run of the 7-file case stopped with "Reached maximum number of turns (4)" and the report marked that run as failed. The graders still scored it, but the failed-run mark is noise.

## Watch out
- Each run starts in an empty temporary folder. The prompts name files that do not exist. That is enough to test the trigger. A case that checks the result of the work needs fixtures: `context.scaffold_script` in a `case.yaml`, and the `--scaffold` flag on the run.
- Per the docs, the child session loads the hooks, skills, and agents of the plugin under test, and nothing else: no user settings, no `~/.claude/CLAUDE.md`, no other plugins. So the `trail` and `jev` rules are absent there.
- Runs cost real tokens. On 2026-12-05 one default run (2 cases, 3 runs each, 2 arms, 12 child sessions) took 32 s and cost 1.04 USD.
- The report is published to claude.ai by default. Pass `--no-publish` to keep it local.

In the code: `evals/delegate-large-task/`, `evals/small-task-no-delegate/`. Run with `claude plugin eval . --no-publish`. Results go to `evals/results/`, which `.gitignore` excludes. Format reference: https://code.claude.com/docs/en/plugin-evals.md
