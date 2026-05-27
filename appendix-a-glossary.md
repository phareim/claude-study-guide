# Appendix A — Glossary

The vocabulary the exam expects you to recognise without thinking. Each definition is one sentence and points back to the chapter where the term lives.

## A

**Agent SDK** — Anthropic's framework on top of the API for building agentic loops, subagents, hooks, and session state ([Chapter 0](./00-fundamentals.md) §"Agent SDK and MCP"; [Chapter 1](./01-agentic-architecture.md) throughout).

**`AgentDefinition`** — the subagent spec: `name`, `description`, `system_prompt`, `allowed_tools`. Coordinator reads `description` to decide when to invoke (Task 1.3).

**`allowedTools`** — per-agent (or per-skill) tool restriction list; a coordinator needs `"Task"` in this list to spawn subagents (Task 1.3, Task 3.2).

**Anti-pattern** — a named failure mode the exam tests against, dressed up to look plausible; each chapter ends with a list of them ([Chapter 0](./00-fundamentals.md) §"What 'architect' means").

**Attention dilution** — quality drop when a single pass reviews too many files: deep on some, superficial on others, contradictory on identical code. Fix is multi-pass, not a bigger window (Task 1.6, Q12).

## B

**Batch API / Message Batches API** — 50% cheaper, ≤24h window, no latency SLA, no multi-turn tool calling. Overnight reports yes, blocking pre-merge checks no (Task 4.5, Q11).

## C

**`CLAUDE.md`** — always-loaded standards file: user → project → subdirectory. Team conventions belong in the project scope, committed to VCS (Task 3.1).

**`claude-quiz`** — the trainer skill that ships with this guide; picks one scenario-style question keyed to your current Claude Code context and coaches the reasoning.

**`context: fork`** — `SKILL.md` frontmatter key that runs a skill in an isolated sub-agent context so verbose output doesn't pollute the main conversation (Task 3.2).

**Coordinator** — hub in a multi-agent system: decomposes the task, delegates to subagents, aggregates results, re-delegates on coverage gaps (Task 1.2, Q7).

## E

**`errorCategory`** — typed field on a structured MCP error payload: `transient`, `validation`, `business`, `permission`. Lets the agent decide retry vs escalate (Task 2.2).

## F

**`fork_session`** — creates an independent branch from a shared session baseline; the right primitive for comparing two refactor approaches without re-running setup (Task 1.7).

## H

**Hub-and-spoke** — the multi-agent topology where every subagent talks to the coordinator and never to each other. One place to observe and control flow (Task 1.2).

## I

**`isError`** — MCP boolean on a tool result indicating failure; pairs with `errorCategory` and `isRetryable` to give the agent a typed signal instead of a stack trace (Task 2.2).

## J

**JSON schema (in `tool_use`)** — the schema attached to a tool's `input_schema` that eliminates *syntax* errors in structured output; does not catch semantic errors like wrong-field or arithmetic mismatch (Task 4.3).

## L

**Lost-in-the-middle** — the model reads beginning and end of long inputs reliably but may skip findings in the middle. Mitigation: key facts at the top, case-facts block (Task 5.1).

## M

**MCP** — Model Context Protocol: the standard for external processes exposing tools and resources to Claude over a uniform interface (Task 2.4).

**MCP resources** — content the agent can read without a tool call (issue summaries, doc hierarchies). Resources for *catalogues*, tools for *actions* (Task 2.4).

**`.mcp.json`** — project-scope MCP server config, committed to VCS for shared team tooling; user-scope equivalent is `~/.claude.json`, with `${ENV_VAR}` expansion for secrets (Task 2.4).

## P

**Plan mode** — Claude Code mode for complex, multi-file, architectural changes with multiple valid approaches; switch to direct execution once the plan is clear (Task 3.4, Q5).

**`PostToolUse` hook** — Agent SDK hook that normalises tool results *after* execution and *before* the model sees them — e.g. unifying timestamp formats (Task 1.5).

**Programmatic enforcement** — deterministic guarantees (hooks, prerequisite gates) instead of prompt instructions, which are only probabilistic. The right move when the exam says "must verify" or "compliance required" (Task 1.4, Q1).

## S

**Scratchpad** — a file the agent writes key findings to so they persist across context boundaries in long codebase exploration sessions (Task 5.4).

**Skill** — `.claude/skills/<name>/SKILL.md` with frontmatter (`context: fork`, `allowed-tools`, `argument-hint`); an *on-demand* task workflow Claude invokes when the situation matches the description (Task 3.2).

**Slash command** — markdown file in `.claude/commands/` (project) or `~/.claude/commands/` (personal) that runs when typed by name; invoked, not auto-loaded (Task 3.2, Q4).

**`stop_reason`** — API field that drives the agent loop: `tool_use` means continue, `end_turn` means stop. Read this, never parse assistant text (Task 1.1).

**Subagent** — separate Claude instance with isolated context, spawned via the `Task` tool. Does *not* inherit history — pass what it needs explicitly (Task 1.3).

## T

**`Task` tool** — the Agent SDK tool the coordinator calls to spawn a subagent; emit multiple `Task` calls in one response for parallel fan-out (Task 1.3).

**`tool_choice`** — `auto` (model may text), `any` (must call *some* tool), or forced `{"type":"tool","name":"..."}` (must call this one). Forced is the move when ordering matters (Task 2.3, Task 4.3).

**`tool_use`** — API content block where the model returns a structured tool call; the most reliable path to schema-compliant output (Task 4.3, [Chapter 0](./00-fundamentals.md) §"Claude API").

---

If a term you saw on the exam isn't here, it is probably out of scope ([Chapter 0](./00-fundamentals.md) §"What's not on the exam").
