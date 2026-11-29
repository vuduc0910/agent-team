---
title: An independent reviewer reads every diff without the coder reports
author: Richard
date: 2026-11-29
branch: main
cost: { minutes: 1, tokens: 2098 }
id: l-2b11acec
scope: repo
status: active
src: agent
touches:
  - rules/LEADER.md
  - docs/flow.md
---

## Decided
- A fourth member, `reviewer`, on opus at effort high reads the diff in every pipeline run. The Leader sends it in the same message as the tester RUN, so it adds no phase when it approves.
- The reviewer brief has the goal, the acceptance criteria, the contract, the changed files and the diff command. It leaves the coder reports out, so the review judges the code and not the coder's account of it.
- Two marks only. `BLOCK` starts a fix round with the coder that owns the file. `NOTE` goes to the report. The fix round shares the limit of 2 with failed tests.
- The Jev verifier stays a separate step 7 for risky changes. It checks the claims in reports. The reviewer checks code.
## Tried and ruled out
- Using the Jev verifier as the reviewer: it scores the coder reports, so it is not independent of them.
## Watch out
- OpenCode on the author's machine moved from 1.15.13 to 2.1.4. `opencode debug agents` on 2.1.4 lists none of the port's agents from `.opencode/agents/`. The OpenCode port needs a check against the v2 layout.
In the code: `agents/reviewer.md`, `rules/LEADER.md` steps 5 to 8, `docs/flow.md`, and steps 5 to 8 of the delegate pipeline file.
