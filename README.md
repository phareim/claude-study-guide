# Claude Study Guide

A personal study companion for the [**Claude Certified Architect — Foundations**](https://www.anthropic.com/learn) certification exam.

This is the textbook that the [`claude-quiz`](https://github.com/phareim/skill-claude-architect-trainer) Claude Code skill assumes you've read. The skill is the drill; this guide is the book. Read it cover to cover in an evening, then revisit chapter by chapter to fix the spots where the drill keeps catching you.

## How this guide is organised

One chapter per exam domain, in the order the official guide lists them, plus a fundamentals chapter at the front:

- [Chapter 0 — Fundamentals](./00-fundamentals.md) — what the exam actually tests, the architect mindset, the three platform primitives.
- [Chapter 1 — Agentic Architecture & Orchestration](./01-agentic-architecture.md) — 27% of the exam.
- [Chapter 2 — Tool Design & MCP Integration](./02-tool-design-mcp.md) — 18%.
- [Chapter 3 — Claude Code Configuration & Workflows](./03-claude-code.md) — 20%.
- [Chapter 4 — Prompt Engineering & Structured Output](./04-prompt-engineering.md) — 20%.
- [Chapter 5 — Context Management & Reliability](./05-context-reliability.md) — 15%.

Plus four appendices:

- [Appendix A — Glossary](./appendix-a-glossary.md)
- [Appendix B — The 12 official sample questions, replayed with commentary](./appendix-b-sample-questions.md)
- [Appendix C — A 14-day study plan](./appendix-c-study-plan.md)
- [Appendix D — Two-page cheat sheet](./appendix-d-cheat-sheet.md)

## How to use it

Read **Chapter 0** first — it's short and it makes the rest of the guide read straight. After that, read chapters in either of two orders:

- **Weight-first.** Chapter 1 (27%) → Chapter 3 (20%) → Chapter 4 (20%) → Chapter 2 (18%) → Chapter 5 (15%). Spend most time where the most points live.
- **Weakness-first.** Run the `claude-quiz` skill (`/claude-quiz domains`) for a few sessions, find the domain with the lowest pass rate, and start there.

Every chapter ends with a **Practice prompts** section — three to five concrete `/claude-quiz` invocations that drill that chapter's material interactively. Type them into Claude Code right after finishing the chapter; the questions you get will be grounded in whatever else you're currently working on, which is the part flashcards can't do.

Use **Appendix B** as your dress rehearsal. The twelve questions in there are the official Anthropic sample set — if you can walk through each one and explain in your own words why three of the four options are wrong, you're ready.

## A discipline note

This guide is written from the official exam guide (v0.1, Feb 2025), the [`claude-quiz`](https://github.com/phareim/skill-claude-architect-trainer) reference material, and the public Anthropic documentation. **Every exam-related claim carries an inline citation** — `(Task 2.1)` points at a task statement in the official guide; `(Q4)` points at one of the twelve official sample questions. URLs only ever point at the three top-level Anthropic hubs (`claude.com/resources/courses`, `www.anthropic.com/learn`, `platform.claude.com/docs/en/home`); deep URLs are intentionally not invented.

If you find a claim without a citation or a citation that doesn't check out, that's a bug — file an issue.

## Not affiliated with Anthropic

Built for personal exam prep. Not affiliated with or endorsed by Anthropic. The exam guide referenced is Anthropic's official material; this repo organises it into a readable study textbook.
