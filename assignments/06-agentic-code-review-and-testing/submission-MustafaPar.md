# Week 6 Submission (AI Code Review & Testing) — Mustafa Par

**Repository:** https://github.com/MustafaPar/week6-habit-tracker

Completed on the Habit Tracker starter. Implementation agent: Claude Code. AI PR reviewer: **CodeRabbit**. Tasks implemented: **1 — Streak** and **2 — Validation**.

| Deliverable | Link |
|---|---|
| PR — Streak (`GET /habits/{id}/streak`) | [#2](https://github.com/MustafaPar/week6-habit-tracker/pull/2) |
| PR — Validation (blank names, malformed `day`) | [#3](https://github.com/MustafaPar/week6-habit-tracker/pull/3) |
| Guardrails (black, ruff, pytest, GitHub Actions) | [`.github/workflows/ci.yml`](https://github.com/MustafaPar/week6-habit-tracker/blob/main/.github/workflows/ci.yml), [`starter/pyproject.toml`](https://github.com/MustafaPar/week6-habit-tracker/blob/main/starter/pyproject.toml) |
| Failing test fails the build (real CI run) | [run 47693226803](https://github.com/MustafaPar/week6-habit-tracker/actions/runs/47693226803) |
| Writeup | [`writeup.md`](https://github.com/MustafaPar/week6-habit-tracker/blob/main/writeup.md) |

- Each feature was implemented from one one-shot prompt, then reviewed line by line and fixed in a separate commit. The line-by-line review was done by **Claude Code** (the main session, not the sub-agent that wrote the code). I approved its 12 findings and decisions from a summary table; the writeup says so explicitly. A later ChatGPT check is listed there separately, also as AI review.
- CodeRabbit reviewed both PRs. To compare reviews on the same code, it also reviewed the agent-only commits in two temporary draft PRs ([#4](https://github.com/MustafaPar/week6-habit-tracker/pull/4), [#5](https://github.com/MustafaPar/week6-habit-tracker/pull/5)), which were closed without merging. One of its findings (an undeclared Pydantic v2 requirement) was new and is fixed in the PR.
- `pytest`: **10 passed** on the streak branch and **19 passed** on the validation branch; ruff and black are clean, and CI is green on both PR head commits.
- Known limitation: on this repository, `push` and `pull_request` events did not start workflow runs, so CI was started with `workflow_dispatch`. The writeup documents this.
