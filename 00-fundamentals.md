# Chapter 0 — Fundamentals

Before we open Domain 1, three things are worth nailing down: what the exam actually tests, what "architect" means inside the Anthropic vocabulary, and the three platform primitives that everything else in this guide stacks on top of. If you only have an hour, this is the chapter to read.

## What the exam actually tests

**Claude Certified Architect — Foundations** is a multiple-choice exam administered through the Anthropic Academy on `claude.com/resources/courses`. You need **720/1000** to pass. The exam draws from a pool of **six scenarios**; **four are picked at random** per sitting — you don't get to choose, and every architect-y question is anchored to one of those scenarios (exam guide v0.1, Feb 2025).

The six scenarios are worth memorising as story shapes, because the exam frames every question as a problem inside one of them:

| # | Name | Primary domains |
|---|---|---|
| 1 | Customer Support Resolution Agent (Agent SDK + MCP, ≥80% first-contact, escalation) | 1, 2, 5 |
| 2 | Code Generation with Claude Code (slash commands, CLAUDE.md, plan mode) | 3, 5 |
| 3 | Multi-Agent Research System (coordinator + search/analysis/synthesis/report) | 1, 2, 5 |
| 4 | Developer Productivity (built-in tools + MCP) | 2, 3, 1 |
| 5 | Claude Code for CI/CD (`-p`, JSON output, PR review) | 3, 4 |
| 6 | Structured Data Extraction (JSON schemas, tool_use, validation) | 4, 5 |

Domains are weighted (and so is your study time):

| # | Domain | Weight |
|---|---|---|
| 1 | Agentic Architecture & Orchestration | 27% |
| 2 | Tool Design & MCP Integration | 18% |
| 3 | Claude Code Configuration & Workflows | 20% |
| 4 | Prompt Engineering & Structured Output | 20% |
| 5 | Context Management & Reliability | 15% |

Two-thirds of the points live in Domains 1, 3, and 4 — Domain 1 alone is more than a quarter of the exam.

## What "architect" means here

The exam is **not** testing whether you can write a Python loop around the Anthropic SDK. It's testing whether you can read a production scenario and pick **the design tradeoff that Anthropic recommends** — given a real-world failure mode (e.g. "the agent skips `get_customer` 12% of the time"), which of four plausible fixes is the one a senior practitioner would reach for?

Every question follows the same shape: four options where each maps to a real-world misconception, only one is defensible, and the difference between right and wrong is usually a **principle**, not a fact. "Programmatic enforcement beats prompt instructions when compliance is required" (Task 1.4, Task 1.5) is a principle that produces a right answer on Q1, Q4, and most of Q6 if you've internalised it.

A good mental rehearsal for any question: before reading the options, decide on the principle you'd reach for. Then read the four options and check which one matches the principle and which three are the named misconceptions Anthropic likes to test against (sentiment analysis, more model, more tools, more prompt instructions).

## The three platform primitives

Almost every exam question lives inside one of three areas. You should be able to draw the lines between them on a napkin.

### Claude API

The HTTPS-and-JSON layer. Useful concepts at the exam level:

- **`tool_use`** — the model returns a structured tool call instead of plain text. The most reliable way to get schema-compliant output (Task 4.3).
- **`stop_reason`** — `tool_use` means "I want a tool result, send it back"; `end_turn` means "I'm done." Reading `stop_reason` is how an agent loop decides to keep going or stop (Task 1.1).
- **`tool_choice`** — `auto` (model may text instead), `any` (must call *some* tool), or forced `{"type":"tool","name":"…"}` (must call this specific one). Forced is the move when ordering matters (Task 2.3, Task 4.3).
- **Message Batches API** — 50% cheaper, 24-hour SLA-free, no multi-turn tool use in a single request. For overnight reports and offline jobs, not for blocking pre-merge checks (Task 4.5).

### Claude Code

Anthropic's CLI for using Claude as a programming partner inside a repo. Useful concepts:

- **`CLAUDE.md`** — always-loaded standards for a project or user. Hierarchical: user-level `~/.claude/CLAUDE.md` → project-level `.claude/CLAUDE.md` → subdirectory `CLAUDE.md`. Use `@import` for modularity (Task 3.1).
- **Slash commands** — `.claude/commands/` for project-scoped, `~/.claude/commands/` for personal (Task 3.2; Q4).
- **Skills** — `.claude/skills/<name>/SKILL.md` with frontmatter (`context: fork`, `allowed-tools`, `argument-hint`) for on-demand task-specific workflows (Task 3.2).
- **Path-specific rules** — `.claude/rules/<rule>.md` with YAML `paths:` glob patterns; auto-load by file path, regardless of directory (Task 3.3; Q6).
- **Plan mode** — for complex, multi-file, architectural changes. Switch to direct execution once the plan is clear (Task 3.4; Q5).
- **`-p` flag** — non-interactive mode for CI/CD. Without it, the CLI hangs waiting for input (Task 3.6; Q10).

### Agent SDK and MCP

The shape of the world above the API. Useful concepts:

- **Agentic loop** — model returns `tool_use`, you execute the tool, you append the result to history, you call the model again. Lather, rinse, until `stop_reason: end_turn` (Task 1.1).
- **Subagents** — separate Claude instances with isolated context, spawned via the `Task` tool, given an explicit system prompt and `allowedTools`. They do **not** inherit conversation history (Task 1.3).
- **Hooks** — `PostToolUse` and pre-tool hooks intercept tool calls deterministically. The right answer whenever a question says "compliance is required" or "must verify before" (Task 1.5; Q1).
- **MCP servers** — external processes (often community-built) that expose tools and resources over a standard protocol. Configured per-project in `.mcp.json`, per-user in `~/.claude.json`, with `${ENV_VAR}` expansion for secrets (Task 2.4).

The domains stack roughly like this: Domain 1 (agentic loops) sits on Domain 2 (tools), which sits on Domain 4 (prompts that make the tools work). Domain 3 (Claude Code) is how all of this gets shipped to a team. Domain 5 (reliability) is what you need to think about once it's live.

## What's *not* on the exam

Worth knowing what you can stop worrying about. The exam guide explicitly puts these out of scope: fine-tuning, billing and account management, language-specific implementation details, hosting your own MCP server, vision, computer use, streaming, rate limits, OAuth, prompt-caching internals, embeddings or vector databases. If a "correct" answer pulls in any of those, it's wrong.

## How to use this guide from here

Read chapters in any order after this one. If you don't know where you're weakest, start with **Chapter 1** (it's the largest weight and most of the multi-agent vocabulary). If you've drilled the `claude-quiz` skill for a few sessions and know your weakest domain, jump there.

Each chapter ends with a **Practice prompts** block — `/claude-quiz` invocations you can fire into Claude Code right after finishing the chapter to drill the material interactively. The trainer skill turns abstract principles into scenario-style questions; this guide turns the same material into prose you can read once and refer back to.

Onward to Domain 1.

---

## Practice prompts for the trainer

```
/claude-quiz domains
/claude-quiz scenario customer support
/claude-quiz easy
```

Without looking back: name the three platform primitives and one task statement that lives inside each. If you can't, re-read the §"Three platform primitives" section before moving on.

## Deeper study

- Anthropic Academy → **Claude 101** course for the baseline (`claude.com/resources/courses`).
- The official exam guide itself if you can find it on Anthropic Learn (`www.anthropic.com/learn`) — v0.1 (Feb 2025) is the canonical source for the six scenarios, domain weightings, and task statements.
- This guide's [Appendix B](./appendix-b-sample-questions.md) — twelve official sample questions, replayed with the principle each tests.
