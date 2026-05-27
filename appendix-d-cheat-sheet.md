# Appendix D — Cheat Sheet

What to glance at the night before the exam. Each domain gets a mental model, top anti-patterns, and the canonical question.

**Weights:** `D1 27% | D2 18% | D3 20% | D4 20% | D5 15%`. Pass: 720/1000. 4 of 6 scenarios per sitting.

---

## Domain 1 — Agentic Architecture & Orchestration (27%)

- **Model:** Claude picks the next tool from context; you design the consequences (Task 1.1).
- **Anti-patterns:** parsing text for "done"; iteration cap as primary stop; assumed subagent inheritance; prompt-only enforcement for compliance.
- **Canonical:** Q1 — pre-tool hook gates `process_refund` on `get_customer`. **Hooks: deterministic; prompts: probabilistic** (Task 1.5). See [Chapter 1](./01-agentic-architecture.md).

## Domain 2 — Tool Design & MCP Integration (18%)

- **Model:** the description matters more than the implementation — that's what the model reads (Task 2.1).
- **Anti-patterns:** minimal `"Retrieves X"`; conflating access failure with empty result; 18 tools where 4–5 do; custom-building over community MCPs.
- **Canonical:** Q2 — fix selection by rewriting descriptions with input formats, examples, sibling boundaries; not few-shot or routing. See [Chapter 2](./02-tool-design-mcp.md).

## Domain 3 — Claude Code Configuration & Workflows (20%)

- **Model:** `CLAUDE.md` always-loaded, skills on-demand, slash commands invoked, rules path-conditional (Task 3.1–3.3).
- **Anti-patterns:** team conventions in `~/.claude/CLAUDE.md`; subdirectory `CLAUDE.md` for cross-cutting conventions; direct execution on stated architectural complexity; forgetting `-p` in CI.
- **Canonical:** Q6 — scattered tests → `.claude/rules/tests.md` with `paths: ["**/*.test.tsx"]`, not a root `CLAUDE.md` or skill. See [Chapter 3](./03-claude-code.md).

## Domain 4 — Prompt Engineering & Structured Output (20%)

- **Model:** `tool_use` kills syntax errors but never semantic ones — schema-compliant ≠ correct (Task 4.3).
- **Anti-patterns:** "be conservative" prose; required where nullable belongs (forces fabrication); retrying when info is absent; blocking workflows on Message Batches.
- **Canonical:** Q11 — overnight debt report → batch (50% off, ≤24h); pre-merge check → real-time. Batches: **no latency SLA** (Task 4.5). See [Chapter 4](./04-prompt-engineering.md).

## Domain 5 — Context Management & Reliability (15%)

- **Model:** the right answer preserves specific information through every transformation — watch which option *loses* the fact (Task 5.1).
- **Anti-patterns:** summarisation flattening dates/amounts; sentiment or self-reported confidence as routing signal; 97% aggregate without per-segment stratification; arbitrarily resolving conflicts.
- **Canonical:** Q3 — miscalibrated escalation → explicit criteria + few-shot in the system prompt, not a classifier, not sentiment (Task 5.2). See [Chapter 5](./05-context-reliability.md).

---

## Six exam scenarios (primary domains)

| # | Scenario | Domains |
|---|---|---|
| 1 | Customer Support Resolution Agent | 1, 2, 5 |
| 2 | Code Generation with Claude Code | 3, 5 |
| 3 | Multi-Agent Research System | 1, 2, 5 |
| 4 | Developer Productivity (built-ins + MCP) | 2, 3, 1 |
| 5 | Claude Code for CI/CD | 3, 4 |
| 6 | Structured Data Extraction | 4, 5 |

## Tool / concept matrix — when to reach for what

- `Task` tool — spawn subagents; parallel via multiple calls in one response (D1).
- `tool_use` + JSON schema — structured output, kills syntax errors (D4).
- `tool_choice: forced` — ordering matters, e.g. `extract_metadata` first (D2, D4).
- Hooks (`PreToolUse` / `PostToolUse`) — deterministic compliance, normalisation (D1).
- `.claude/rules/<rule>.md` — path-conditional conventions across scattered files (D3).
- Plan mode — multi-file architectural changes; complexity stated, not emergent (D3).
- Message Batches — non-blocking, 50% cost, ≤24h, no SLA, no multi-turn (D4).
- `-p` / `--print` — CI/CD non-interactive mode; without it, the job hangs (D3).
- Case-facts block — preserve transactional facts past summarisation (D5).

Hubs: `claude.com/resources/courses`, `anthropic.com/learn`, `platform.claude.com/docs/en/home`.
