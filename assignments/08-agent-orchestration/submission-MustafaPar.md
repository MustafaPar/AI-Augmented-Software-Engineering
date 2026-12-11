# Week 8 Submission (Agent Orchestration) — Mustafa Par

**Repository:** https://github.com/MustafaPar/week8-recipe-box

Completed on the Recipe Box starter with Claude Code. The main Claude Code session acted as orchestrator and launched each agent as a separate sub-agent with its own context; I started the sprint and approved publishing the result. Git worktrees isolated parallel work.

| Deliverable | Link |
|---|---|
| Writeup | [`writeup.md`](https://github.com/MustafaPar/week8-recipe-box/blob/main/writeup.md) |
| Part I evidence: prompts, agent reports, activity log, merge conflict | [`docs/orchestration/part1-concurrent/`](https://github.com/MustafaPar/week8-recipe-box/tree/main/docs/orchestration/part1-concurrent) |
| Part II generator–critic transcript | [`transcript.md`](https://github.com/MustafaPar/week8-recipe-box/blob/main/docs/orchestration/part2-generator-critic/transcript.md) |

- **Part I, concurrent agents:** Task 1 (Shopping list) and Task 2 (Tag filter) ran at the same time in the worktrees `task-a` and `task-b`. The two agents edited the same two files 3 seconds apart. Merging produced one conflict in `test_main.py`, because both agents had appended tests at the end of the file; the orchestrator session resolved it by keeping both blocks. 23 tests passed after the merge.
- **Part II, generator–critic loop:** Task 3 (Ingredient scaling), with a read-only critic and a rubric of correctness, tests and clarity. **Two revision rounds:**
  - Round 1 fixed three notation bugs that produced wrong numbers without any warning.
  - Round 2 made ambiguous `1,250 kg` quantities stay unchanged. The critic had marked this as optional; the orchestrator session made it a required fix, and the writeup says so.
  - The critic signed off on the third review.
- `pytest`: **95 passed** on `main` (3 original tests and 92 new ones).
