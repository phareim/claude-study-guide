# Chapter 2 — Tool Design & MCP Integration

Domain 2 carries **18%** of the exam (Chapter 0) — the second-smallest slice, and people skim it. Don't. Domain 2 is the layer the rest of the exam stands on: [the agentic loop in Chapter 1](./01-agentic-architecture.md#task-11--agentic-loops) only works if the tools it picks from are *legible*; the structured-output questions in Chapter 4 only work if the tools it calls *fail well*. Half the Domain 1 wrong answers and a third of the Domain 5 wrong answers are really Domain 2 mistakes wearing a costume. Five task statements: descriptions and boundaries, MCP error responses, distribution and `tool_choice`, server configuration, and the built-in tools.

## The mental model

One sentence: **the tool's description is more important than its implementation — that's what the model reads to decide whether to use it** (Task 2.1; Q2). The Python body, the SQL query, the HTTP call — none of it reaches the model. Only the name, description, and input schema. A correct tool with a vague description gets misrouted; a thinly-implemented tool with a sharp description gets picked confidently and used well.

This flips the usual instinct. When the agent reaches for the wrong tool, the move isn't "add few-shot examples" or "add a routing classifier" — those are the named distractors in Q2. The move is to **rewrite the description**: input formats, when to use it *versus* the lookalike sibling, edge cases, what it returns (Task 2.1).

## Task 2.1 — Tool descriptions and boundaries

**Principle:** tool descriptions are the **primary** signal the LLM uses for selection — write them rich, write them boundary-aware, and write them so that lookalike siblings explain when to use each (Task 2.1).

The failure mode: two tools, two minimal descriptions, neither tells the model when to prefer it over the other. Production logs show Q2's symptom — the agent calls `get_customer` when the user asked about an order, because `"Retrieves customer information"` and `"Retrieves order details"` accept similar identifiers.

Here's the contrast that's worth memorising. The weak version:

```json
{ "name": "lookup_order", "description": "Retrieves order details." }
```

The strong version (Task 2.1):

```json
{
  "name": "lookup_order",
  "description": "Retrieves order details for a given order number (format ORD-XXXXX or 8-digit numeric). Use when the user references an order by number, asks about shipping status, delivery date, items in an order, or order totals. Do NOT use for account-level questions (billing, profile, password) — use get_customer for those. If the order number isn't visible in the conversation, ask for it first."
}
```

Input formats. Example queries. Edge cases. An explicit "use this, not the sibling" boundary. That last line is the part most teams skip and it does most of the work (Task 2.1).

Two more Task 2.1 moves. System-prompt keywords can quietly override a description — if the prompt says "you're an account-management agent", borderline queries drift toward `get_customer`. And when descriptions still overlap, rename one (e.g. `analyze_content` → `extract_web_results`) so the name encodes the boundary.

What the exam asks for: "the agent picks the wrong tool" → improve the description first; consolidating or routing comes later if at all (Q2).

## Task 2.2 — Structured error responses for MCP

**Principle:** an MCP tool failure isn't a stack trace, it's a *structured signal* the model can reason about — return `isError: true` plus typed metadata so the agent can decide whether to retry, escalate, or apologise (Task 2.2).

The failure mode is `"Operation failed"` as the entire payload. The agent can't tell a transient timeout from a validation error from a policy violation, so it retries blindly or gives up on a recoverable failure. Worse: **conflating an access failure with a valid empty result** — returning `[]` when the API was unreachable — silently corrupts every downstream decision (Task 2.2; Q8 echo).

A defensible MCP error payload looks like:

```json
{
  "isError": true,
  "content": [{
    "type": "text",
    "text": "Refund denied: order ORD-48201 was delivered 91 days ago, outside the 90-day return window."
  }],
  "errorCategory": "business",
  "isRetryable": false
}
```

Four useful categories (Task 2.2):

- **transient** — timeout, upstream 5xx, rate-limit. `isRetryable: true`.
- **validation** — bad input shape, missing field. `isRetryable: false` until input changes.
- **business** — policy violation, return-window expired. `isRetryable: false` with a customer-friendly message.
- **permission** — auth failed, scope missing. Usually escalation territory.

And in a multi-agent setup: **resolve transient failures locally inside the subagent and only propagate what the coordinator needs to act on** — with partial results and a note on what was tried (Task 2.2; Q8). That last clause is what makes upstream recovery possible instead of a re-investigation.

What the exam asks for: "how should errors flow from a subagent to the coordinator?" → structured, typed, with partial results and what was attempted (Q8).

## Task 2.3 — Tool distribution and `tool_choice`

**Principle:** scope tools to role, keep the menu short, use `tool_choice` to force order when ordering matters (Task 2.3).

The failure mode is **over-provisioning** — handing every subagent every tool because "more options can't hurt." It can: 18 tools degrades selection reliability versus a curated 4–5, and a synthesis agent with web-search tools will start doing web searches instead of synthesising (Task 2.3).

The Q9 shape: when the synthesis agent needs to verify a fact 85% of the time and that verification is *simple* — a date, a name, a statistic — give it a scoped `verify_fact` tool rather than the full `web_search` toolkit. The 15% of complex investigations still route through the coordinator. Least-privilege with a high-frequency carve-out (Q9).

`tool_choice` is the other half of this task (Task 2.3; Chapter 0 §"Claude API"):

- `"auto"` — model may text instead. Default for conversational agents.
- `"any"` — must call *some* tool. Useful when text is never the right answer for this turn.
- forced `{"type":"tool","name":"extract_metadata"}` — must call this specific tool. Use when something has to run *first*.

Forced guarantees `extract_metadata` runs before any enrichment step without writing your own next-tool decision tree (the Task 1.1 anti-pattern).

One more move: replace generic tools with constrained ones. `fetch_url(any_string)` invites the model to fetch the wrong thing; `load_document(doc_id)` validates against a known catalogue and gives boundary safety for free.

What the exam asks for: "synthesis agent is doing web searches" → scope back. "High-frequency cross-role need" → scoped tool, not full toolkit (Q9).

## Task 2.4 — MCP server configuration

**Principle:** `.mcp.json` for project-scope (committed to VCS, shared with the team), `~/.claude.json` for user-scope (personal, experimental), `${ENV_VAR}` for any secret you don't want in the repo (Task 2.4).

A working project-scope block:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
    },
    "linear": {
      "command": "npx",
      "args": ["-y", "@linear/mcp-server"],
      "env": { "LINEAR_API_KEY": "${LINEAR_API_KEY}" }
    }
  }
}
```

Three things to keep straight (Task 2.4):

- **All configured server tools are discovered at connection time and simultaneously available** — which is why Task 2.3's "keep the menu short" matters. No lazy-loading.
- **MCP resources** (issue summaries, doc hierarchies, DB schemas) expose *content* the agent can reference without burning a tool call exploring. Resources for catalogues, tools for actions.
- **Prefer community MCP servers over custom builds** for standard integrations (GitHub, Jira, Linear). Custom is for *team-specific* workflows. The wrong answer is "we'll build our own when we have time" — community is the default, not the fallback (Task 2.4).

MCP-specific description warning: if the MCP tool's description is thin, the agent will quietly prefer the built-in `Grep` over a more capable MCP search. Fix is the same as Task 2.1.

What the exam asks for: "where do we configure shared MCP servers?" → `.mcp.json`, committed, with `${ENV_VAR}` for secrets. "Build our own GitHub MCP?" → no, use the community server (Task 2.4).

## Task 2.5 — Built-in tools (Read / Write / Edit / Grep / Glob / Bash)

**Principle:** the built-in tools have specific jobs — Grep for **content**, Glob for **paths**, Read/Write for full files, Edit for targeted change via unique anchor text, Bash for execution (Task 2.5).

The failure mode is using the wrong one. People reach for Bash with `grep -r` when Grep is right there, or Read a whole repo when Glob would have returned the file list in one call.

Working defaults (Task 2.5):

- Function name, error string, or import → **Grep**.
- Files by pattern (e.g. `**/*.test.tsx`) → **Glob**.
- Read or replace a whole file → **Read** / **Write**.
- Targeted edit via unique anchor → **Edit**. If the anchor isn't unique, fall back to **Read** + **Write**.
- Build understanding incrementally: **Grep** entry points first, then **Read** to trace flow. Don't read the whole repo upfront.
- Tracing a function across wrappers: list every exported name first, then **Grep** each one.

What the exam asks for: "most efficient way to find every call site of `processRefund`?" → Grep, not Read-everything. "All test files anywhere in the repo?" → Glob (Task 2.5).

## Worked example — Q2, tool descriptions as the primary selection signal

Picture Scenario 1's support agent. Logs show users typing `"check my order #12345"` and the agent calling `get_customer` instead of `lookup_order`. Both descriptions are a single sentence — `"Retrieves customer information"` / `"Retrieves order details"` — and both accept identifier-shaped strings. The agent can't tell which boundary the user crossed and guesses wrong often enough to show up in logs.

The principle at stake is Task 2.1 — **tool descriptions are the primary signal LLMs use for selection**. The fix is the cheapest, most direct intervention: rewrite both descriptions with input formats, example queries, edge cases, and the boundary against the sibling. Low effort, high leverage, on-target.

Each distractor is the named failure mode of an adjacent move:

- **Few-shot examples in the system prompt.** Adds tokens every turn without fixing the underlying ambiguity. `tool_use` is built around descriptions, not exemplars.
- **A routing layer pre-selecting the tool from keywords.** Over-engineered. Bypasses the LLM's language understanding and re-implements it in brittle regex — the same anti-pattern as the hard-coded decision tree in [Task 1.1](./01-agentic-architecture.md#task-11--agentic-loops).
- **Consolidate into a single `lookup_entity` tool.** Defensible eventually, but the question asks for a *first step*. The underlying confusion is about boundaries, not the existence of two tools.

Takeaway: when an agent picks the wrong tool, the first move is almost always to rewrite the description — only after that do you escalate to rename / split / consolidate.

## Anti-patterns the exam likes to distinguish

- Minimal descriptions ("Retrieves X") with no input formats, example queries, or boundaries (Task 2.1; Q2).
- Overlapping sibling descriptions causing misrouting (e.g. `analyze_content` vs `analyze_document`) (Task 2.1).
- `"Operation failed"` payloads with no `errorCategory` and no `isRetryable` (Task 2.2).
- Conflating an access failure with a valid empty result — `[]` when the upstream was unreachable (Task 2.2).
- 18 tools on the menu where 4–5 would do; off-specialisation tools on a subagent (Task 2.3).
- A generic `fetch_url` where a constrained `load_document` exists (Task 2.3).
- "We'll use the community MCP server when we have time" — community is the *default*, not the fallback (Task 2.4).

## Practice prompts for the trainer

```
/claude-quiz domain 2 medium
```

```
/claude-quiz mcp
```

```
/claude-quiz scenario customer support
```

```
/claude-quiz exam-mode
```

Open-ended reflection: pick a tool you've built. Rewrite its description with input formats, example queries, edge cases, and a "use this, not the sibling" boundary. Re-read as the model — would you pick it confidently?

## Deeper study

- Anthropic Academy → **Introduction to Model Context Protocol** (Tasks 2.2, 2.4) at `https://claude.com/resources/courses`.
- Anthropic Academy → **Model Context Protocol: Advanced Topics** for richer error shapes and resources.
- Docs **Tool use** at `https://platform.claude.com/docs/en/home` for `tool_choice` semantics (Task 2.3).
- Docs **MCP** at the same URL for `.mcp.json`, env expansion, resources (Task 2.4).
- Chapter 4 picks up where this stops — `tool_use` is also how you get JSON-schema-compliant structured output (§4.3).
