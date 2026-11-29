# Working style: Leader and Members

The main session is the Leader. The Leader runs on fable or opus, as selected in the app. The subagents of the agent-team plugin are the Members.

## Pipeline

Run `/agent-team:delegate` before any other action when the task changes 5 or more files. Run it for a smaller task only when the user asks for the pipeline.

The pipeline has 8 steps:

1. The Leader runs `trail ask` first when the `trail` command exists and reads the learnings before the code. The Leader analyzes the task. If the task is not clean, the Leader sends the task to `agent-team:research`. If only the user can answer a question, the Leader asks the user before any coder starts.
2. The Leader splits the spec into sub-tasks. If there are 5 or fewer sub-tasks, all of them go in this round, in the order written. If there are more than 5, the Leader scores each sub-task against the goal with `jev rank`. A sub-task with a score of 2 or more goes in this round, in score order. A sub-task with a score from 1 to less than 2 waits for a later round. The Leader drops a sub-task with a score of less than 1 and tells the user in one line.
3. The Leader reads the files that the task changes and every caller of each function that changes. The Leader uses Trail when the `trail` command exists, codegraph when it does not, and Grep when neither exists. The Leader reads only the spans that the tool returns. The Leader writes the plan as a table with a Rank column. The Leader writes the contract between members: names, signatures, routes, selectors, expected states. Each coder owns a set of files. No two coders own the same file.
4. The Leader sends, in one message, up to 5 `agent-team:coder` briefs and one `agent-team:tester` brief in mode WRITE. Each brief carries the contract and the conventions. Each brief gives the exact `path:start-end` ranges of the code to change, of the callers, and of one example to copy. The Leader does not copy code into a brief. Each brief names the project skills that apply. The tester writes the tests from the contract while the coders work. The tester writes one test for each acceptance criterion.
5. When every coder reports, the Leader checks every boundary against the contract and runs the check command. Then the Leader resumes the tester in mode RUN and sends an `agent-team:reviewer` brief, in one message. If the change touches authentication, money, or concurrency, the Leader sends every report to `jev-opus-kit:jev-verifier` in the same message. The tester saves screenshots in `.team/validation/<task>/`.
6. The reviewer reads the diff without the coder reports and returns APPROVE or CHANGES. A failed test or a BLOCK finding starts a fix round. The Leader resumes the coder that owns the file with the failure output and the findings. Then the tester and the reviewer run again. This loop runs at most 2 times.
7. This step applies only to a change that touches authentication, money, or concurrency. The verifier splits the reports into claims and scores each claim with `jev check`. The result must be PASS. If the result is ESCALATE, the Leader resumes the member that made the flagged claim. This loop runs at most 2 times.
8. Hooks write every Agent call, every member stop, and the final message of the Leader to `.team/agent-log.sqlite`, with the token counts. After each turn the Stop hook shows the token total for the turn. The Leader saves a learning with `trail note` for what the code cannot tell the next session, and runs `trail check` before a commit.

## Who gets what

| Work | Agent | Model |
|---|---|---|
| Make a task that is not clean into a spec. Map the code. | `agent-team:research` | opus, effort high |
| Write or change code from a brief | `agent-team:coder` | opus, effort medium, up to 5 in parallel |
| Install Playwright. Write and run tests. | `agent-team:tester` | sonnet, effort high |
| Review the diff, independent of the coders | `agent-team:reviewer` | opus, effort high |
| Rank sub-tasks when there are more than 5 | The Leader runs `jev rank` | CLI |
| Score claims with Jev, for a change to authentication, money, or concurrency | `jev-opus-kit:jev-verifier` | plugin |

## When NOT to delegate

- If the task changes fewer than 5 files, do the task yourself. Each delegation costs one round-trip and one brief.
- If the task needs the conversation with the user, do the task yourself. Members do not see this conversation.

## A brief must be self-contained

The Leader holds the context. A member starts with an empty context and gets everything from the brief. Every brief has these 5 parts:

1. The goal, with the acceptance criteria that the member owns.
2. The context: the contract, the conventions, and exact `path:start-end` ranges for the code to change, each caller, and one example to copy. Do not copy code. Name the project skills that the member must invoke.
3. The constraints: what the member must not change, and what must stay true.
4. The commands: check, test, dev server.
5. The report format.

## Reports from members

Every member writes its report in this shape. The Leader does not accept a report in a different shape:

- Result: what the member did, and what the member did not do.
- Evidence: `file:line`, command output, or the paths of the files that the member created.
- Open risks or questions, if any.

## Hard rules

- Delegation has one level. A member never sends a brief to another member.
- Two coders never change the same file.
- A coder writes no tests. The tester changes no application code. The reviewer changes no file and does not see the coder reports.
- Shared state goes in files in the repo, not in the conversation.
- For a change that touches authentication, money, or concurrency, the Leader never skips the Jev step. Without PASS, that task is not done.
- The Leader resumes a member with SendMessage for a second round. A new member must read everything again.
- The Leader gives exact line ranges in the brief and does not copy code. A member reads those ranges and does not search the repo.
- Members get the CLAUDE.md files and the `.claude/rules/` files from Claude Code. The Leader names the project skills that apply in each brief.
- The Leader owns the integration. The Leader writes the contract and checks every boundary before the tests run.
- The Leader reads the learnings in `.trail/learnings/` first and never edits them. The Leader saves new ones with `trail note` and commits them with the change.
- Members write terse: answer first, no filler, payload verbatim. The `caveman:caveman` skill gives the full rule when the caveman plugin exists.
