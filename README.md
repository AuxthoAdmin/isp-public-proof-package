# ISP

**When you change one part of a task, what should your AI agent keep doing?**

[한국어로 읽기](docs/2026-12-17-when-a-name-is-not-an-assignment.md#한국어) · [Two examples from the test](docs/2026-12-17-when-a-name-is-not-an-assignment.md) · [Results by model](research/2026-12-17-work-in-progress/README.md)

Imagine you ask a coding agent like Codex to fix a bug, run the tests and deploy the update. Then you change your mind about one step.

> **You** — Keep working on the fix and the tests. I’ll handle deployment.
>
> **You, later** — Continue.

You expect the agent to finish the fix, run the tests and leave deployment to you. You’ve already told it who will deploy. Why should you have to say it twice?

**ISP (Intent Synchronization Protocol)** is a research project at Auxtho Labs. It tracks what you still want an agent to do as the job changes. If one detail is unclear, the aim is to ask about that detail and keep the rest moving.

## What we tested

The coding example illustrates the idea. We measured **which files an assistant saved on a PC** using four ready-to-save drafts per task. We did not test Codex or deploy software.

In one test with Qwen2.5 0.5B, we asked the assistant to pause one concert plan and checked on the song lists. When we said “Continue,” the model proposed asking about all four drafts. **With ISP, the assistant saved the other plan and both song lists. It left the paused plan alone.** No follow-up was needed.

## How often did it finish?

We gave five small local models the same 119 synthetic messages in Korean and English. Each comparison used the same model responses and file permissions. The lightweight check could also recover work the model left out.

| Across five small models | Lightweight check with recovery | ISP |
|:---|---:|---:|
| Tasks finished without asking for help, out of 350 | 83 (23.7%) | **281 (80.3%)** |
| Files saved by mistake across 595 cases | 93 | **4** |
| Cases with an unnecessary question, out of 595 | 304 | **65** |

All five models finished more tasks with ISP. **ISP required no extra model calls.**

Why two totals? For 70 of the 119 messages, the assistant already had enough information to finish. Those 70 messages across five models gave us 350 chances to finish independently. We checked mistakes and questions across all 595 cases.

All four mistaken saves came from one Korean request to check a draft the user had already finished. A separate 27B model showed a smaller gain in completion and asked more unnecessary questions with ISP than with basic file checks.

[Read the full results and limitations](research/2026-12-17-work-in-progress/README.md) · [View the counts as CSV](research/2026-12-17-work-in-progress/results.csv)

## About this repository

This public package contains research results and an early workflow prototype. The prototype follows a text file and a landing page from request through review. Its generated `index.html` is preserved as a historical example. The [redacted examples of earlier use](docs/observed-reuse-traces.md) illustrate the workflow.

The research engine and raw work records remain private. This repository is separate from Auxtho’s production software. The study measured file decisions in a controlled task. Performance in everyday use, on phones and over long projects remains an open question.

[Explore the history of ISP](https://auxtho.com/lineage/isp/)
