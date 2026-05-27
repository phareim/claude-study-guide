# Chapter 1 — Agentic Architecture & Orchestration

Domain 1 is the biggest slice of the exam — **27%**, more than a quarter of the points (Chapter 0). It also sets the vocabulary every other domain leans on: loops, subagents, hooks, decomposition, handoffs, session state. Three of the six exam scenarios (Customer Support, Multi-Agent Research, Developer Productivity) put Domain 1 in their primary mix, and the questions there reward people who can read a failure mode and reach for the *kind* of fix Anthropic recommends — usually a deterministic mechanism over a prompt instruction, or a structural change over a model-side one. If you only have time to drill one domain, drill this one. The principles travel: get the loop, subagents, and hooks right in your head and you can reason your way through most of the questions in Domains 2 and 5 too.

## The mental model

Hold one sentence in your head for the whole chapter: **Claude picks the next tool from context; you design the consequences** (Task 1.1). Every Domain 1 question is, underneath the wording, asking whether you've understood that split. The model decides — based on tool descriptions, prior tool results, and the system prompt — what to call next. Everything around that decision is yours: which tools the agent can see, what the results look like when they come back, what runs *before* a tool is allowed to fire, how subagents partition work, how a multi-step workflow gates risky actions.

Two concrete moves fall out of this. First, when a question asks "how do we make the agent reliably do X?", the better answer almost always changes the *environment* (descriptions, hooks, prerequisites, scoped tools) rather than the *prompt*. Second, when the question is "why did the system fail?", look upstream — the coordinator that decomposed the task, the description that misled selection, the hook that wasn't there.

## Task 1.1 — Agentic loops

**Principle:** an agent is a loop — call the model, inspect `stop_reason`, execute any tool the model requested, append the result to history, call again, until `stop_reason: end_turn` (Task 1.1).

The named failure mode is using *natural-language signals* to decide when the loop is done — parsing the assistant's text for phrases like "I think I'm finished" — instead of reading `stop_reason`. The same family of mistakes includes capping iterations as the *primary* termination mechanism (caps are a safety net, not a control flow) and writing your own decision tree that picks the next tool instead of letting the model pick from context (Task 1.1; Chapter 0 §"Claude API").

A correct loop looks like this in shape:

```python
while True:
    resp = client.messages.create(model=..., tools=tools, messages=history)
    if resp.stop_reason == "end_turn":
        break
    for block in resp.content:
        if block.type == "tool_use":
            result = run_tool(block.name, block.input)
            history.append({"role": "user", "content": [
                {"type": "tool_result", "tool_use_id": block.id, "content": result}
            ]})
```

Notice what's *not* in there: no string-matching the assistant's text, no `if iterations > 20: break` as the main exit, no `if last_tool == "search": call("summarise")` next-tool logic. The model decides what to call next based on context (the tool descriptions, the prior results, the system prompt). Appending each tool result back into history is what lets the next iteration reason about it — skip that step and the model is making its next decision in the dark (Task 1.1; Chapter 0 §"Agent SDK and MCP").

What the exam asks for: when the agent loops forever, drops out early, or starts hard-coding decisions, the right answer is the one that reads `stop_reason` and lets the model choose. Iteration caps belong as a *safety* net only — they're how you keep a bug from costing $400 in tokens overnight, not how you decide the agent is done.

## Task 1.2 — Coordinator-subagent orchestration

**Principle:** a coordinator owns task decomposition, delegation, aggregation, and routing; subagents do the work inside their scope and report back (Task 1.2). Hub-and-spoke, not mesh — all subagent traffic flows through the coordinator so you have one place to observe and control it.

The named failure mode here is **overly narrow task decomposition** leading to incomplete coverage (Task 1.2; Q7). If the coordinator splits "creative industries" into three flavours of visual art, the subagents will each execute beautifully and the final report will still be wrong, because music, writing, and film were never on anyone's plate. This is the gotcha worked through in the next section.

Two concrete design moves matter. First, partition scope across subagents by distinct subtopic or source type so they don't duplicate work. Second, build an iterative refinement loop: the coordinator looks at the synthesis, spots coverage gaps, and re-delegates with targeted queries. A one-shot "decompose, fan out, aggregate, done" pipeline is brittle.

What the exam asks for: when a multi-agent system "completes successfully" yet the output is incomplete, suspect the *coordinator's decomposition*, not the subagents (Q7). When the question is about communication topology, prefer the answer that routes everything through the coordinator.

## Task 1.3 — Subagent invocation, context passing, spawning

**Principle:** subagents are spawned with the `Task` tool, run in *isolated context*, and only see what you put in their prompt (Task 1.3).

This trips people up. The coordinator's conversation history is **not inherited automatically** — a subagent that needs a previous web search result needs that result passed in explicitly, ideally as structured data so attribution (source URLs, doc names, page numbers) survives the handoff. The coordinator's `allowedTools` has to include `"Task"` or it can't spawn anything. Each subagent has an `AgentDefinition`: a description (so the coordinator knows when to invoke it), a system prompt (its job and quality criteria), and tool restrictions scoped to its role.

```json
{
  "name": "synthesis",
  "description": "Combines findings from research subagents into a unified report.",
  "system_prompt": "You synthesise prior findings into a single report. Cite every claim.",
  "allowed_tools": ["verify_fact"]
}
```

Two further moves. Emit *multiple* `Task` calls in a single response to spawn parallel subagents — same wall-clock cost as one. And spec subagents with goals and quality criteria, not step-by-step procedures; you're delegating judgment, not running a script. For divergent exploration from a shared baseline (e.g. comparing two refactor approaches), use `fork_session` (Task 1.3, Task 1.7).

What the exam asks for: questions about "the subagent didn't have the information it needed" → the coordinator's prompt didn't pass it. Questions about "how do we run these in parallel?" → multiple `Task` calls in one response.

## Task 1.4 — Multi-step workflows with enforcement and handoff

**Principle:** when a step must happen before another step (verify identity before refund; check inventory before order confirmation), enforce it **programmatically**, not via prompt instruction (Task 1.4; Q1).

The named failure mode is the one the exam loves: relying on "the system prompt says X is mandatory" for a compliance-critical sequence. Prompt instructions are *probabilistic compliance* — they work most of the time, fail some non-zero percentage, and you'll see exactly that in production logs (the 12% slip in Q1 is the canonical example). For ordering that matters, you want a *deterministic guarantee*: a hook, a prerequisite gate, a state machine that won't let `process_refund` fire until `get_customer` has returned a verified ID.

Handoffs deserve the same rigour. A mid-process escalation to a human shouldn't be "tell them what's going on"; it should be a structured payload: customer details, root cause as the agent understands it, recommended action, what's already been attempted, and what was tried but didn't work. That last field matters — without it, the human starts from scratch, and the whole point of the handoff is to skip the part the agent already paid for. This is the handoff shape that makes the receiving human (or system) able to act without re-investigating.

What the exam asks for: any question with "compliance is required", "always before", "must verify", or "occasionally leads to incorrect" should pull you toward programmatic enforcement — almost always the hooks answer in Task 1.5.

## Task 1.5 — Agent SDK hooks for interception and normalisation

**Principle:** hooks let you intercept tool calls deterministically — *before* (to block or rewrite the call) and *after* (to normalise or filter the result) — without involving the model (Task 1.5).

The exam phrasing is precise here: **hooks give deterministic guarantees; prompt instructions give probabilistic compliance**. Q1's correct answer is a pre-tool prerequisite hook on `lookup_order` and `process_refund` that blocks the call until `get_customer` has returned a verified customer ID. The three distractors all try to teach the model a rule — system-prompt edit, few-shot examples, routing classifier — and each of those still has a failure rate that someone will hit in production.

`PostToolUse` is the cousin: it normalises results before the model sees them. If three of your tools return timestamps as Unix integers, ISO 8601, and human-readable strings, the model will misread one of them eventually. A `PostToolUse` hook that rewrites all three into one shape gives you a uniform world to reason about and saves tokens at the same time. Same for numeric status codes → descriptive labels.

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "lookup_order|process_refund",
        "command": "node hooks/require-verified-customer.js" }
    ],
    "PostToolUse": [
      { "matcher": ".*", "command": "node hooks/normalise-timestamps.js" }
    ]
  }
}
```

What the exam asks for: "compliance / must verify / financial consequences" → pre-tool hook. "Different tools return different formats" → `PostToolUse` normalisation.

## Task 1.6 — Task decomposition strategies

**Principle:** match the decomposition strategy to the work. **Prompt chaining** (a fixed sequential pipeline) for predictable, multi-aspect tasks. **Dynamic adaptive decomposition** for open-ended investigation where the subtasks only become visible as you go (Task 1.6).

A 14-file code review is the canonical chaining case (Q12): a per-file local-issues pass followed by a separate cross-file integration pass beats throwing everything at the model in one go. The failure mode the exam tests is **attention dilution** — single-pass review of many files produces detailed feedback for some, superficial comments for others, and contradictory verdicts on identical code (flagging a pattern as a problem in `inventory.ts` while approving identical code in `orders.ts`). Splitting into focused passes fixes the root cause; a bigger context window does not, because the issue is attention quality, not raw capacity (Q12; Task 4.6).

The flip side, dynamic decomposition, is what a research coordinator does: it can't enumerate the subtasks up front because the shape of the question only emerges as evidence comes in. That's where the iterative refine loop from Task 1.2 lives — the coordinator looks at what came back, finds the gap, and dispatches a new subagent at the gap. The two strategies have different smell tests: if you can sketch the pipeline on a whiteboard before running it, chain. If "what should I do next?" depends on "what did I just find?", go adaptive.

What the exam asks for: "inconsistent depth across files" → split into focused passes. "Open-ended investigation" → adaptive. Don't conflate the two — chaining for known structure, dynamic for unknown. And don't reach for "use a bigger model" when the real fix is a smaller scope per pass.

## Task 1.7 — Session state, resumption, forking

**Principle:** three primitives for keeping or branching state — `--resume <name>` to continue a specific prior conversation, `fork_session` to branch independently from a shared baseline, and *fresh-with-summary* when prior tool results are stale (Task 1.7).

The non-obvious one is the third. The instinct is "I had a session, I'll just `--resume`." But if the file you analysed has changed, or the API you queried has new data, resuming carries that *stale* history into the new conversation and the model will reason from outdated facts. Starting fresh and injecting a short structured summary of what you know (and what's changed) is more reliable than resuming with rotted context. The summary doesn't need to be elegant — a few bullet points of "previously: file X had Y; since then: Y changed to Z" is enough to seed the new session.

`fork_session` is for parallel exploration — same baseline, two divergent branches you want to compare side-by-side (e.g. two refactor approaches from the same starting analysis). Cheaper than re-running the baseline twice, and you get a clean comparison because both branches start from byte-identical context. When you resume a session to point it at a specific change, inform it explicitly: "I've updated `auth.ts`, re-analyse it" gives the model a target; vague "any updates?" wastes a turn.

What the exam asks for: "I want to continue this exact thread" → `--resume`. "I want two branches off a common starting point" → `fork_session`. "Things have changed since I last looked" → fresh session + injected summary.

## Worked example — Q7, narrow decomposition in the multi-agent research system

Picture the multi-agent research system from Scenario 3: a coordinator delegates to web search, document analysis, synthesis, and report subagents. The system is asked about "impact of AI on creative industries." Every subagent runs cleanly — search finds articles, analysis summarises them, synthesis is coherent. The output, though, only covers visual arts. Music, writing, film are nowhere. The coordinator's logs show it decomposed the topic into "AI in digital art creation," "AI in graphic design," and "AI in photography" (Q7).

The principle at stake is Task 1.2 — **overly narrow decomposition leading to incomplete coverage**. The subagents executed correctly *within the scope they were given*. The scope itself was wrong. That's the coordinator's job and the coordinator failed it.

Now look at the three distractors and notice each is the named failure mode of a *different* domain, dressed up to look plausible:

- **Blame the synthesis agent for missing coverage gaps.** This is the "downstream-agent" failure mode — pinning a coordinator-level decomposition error on a subagent operating within its assignment. It also misreads what synthesis is for (combining findings, not auditing decomposition).
- **Blame the web search agent's queries for not being comprehensive enough.** This is the "query-comprehensiveness" misread — assuming broader queries would have produced broader coverage, when the queries were exactly what the coordinator told them to search for.
- **Blame the document analysis agent's filter strictness.** This is the "filter-strictness" misread — assuming non-visual sources were found and discarded, when they were never searched for in the first place.

The takeaway sentence: **when a multi-agent system "succeeds at every step" yet the final output is incomplete, the bug is upstream of every subagent — in how the coordinator carved the problem.**

## Anti-patterns the exam likes to distinguish

- Parsing assistant text content to decide loop termination instead of reading `stop_reason` (Task 1.1).
- Arbitrary iteration caps as the **primary** stop mechanism (Task 1.1) — caps are a safety net, not control flow.
- Narrow task decomposition that leaves whole subtopics uncovered (Task 1.2; Q7).
- Prompt-instruction-only enforcement for compliance-critical sequences (Task 1.4; Q1) — probabilistic where you need deterministic.
- Assuming subagents inherit the coordinator's context implicitly (Task 1.3) — they don't, you pass it in.
- Treating sentiment or self-reported confidence as a proxy for case complexity or correctness (Q3) — wrong signal.
- Suppressing errors by returning an empty result marked successful (Q8; Task 1.5) — kills the coordinator's ability to recover.
- Hardcoded decision trees or routing classifiers in place of model-driven tool selection from context (Task 1.1) — fragile, and bypasses the thing the model is good at.

## Practice prompts for the trainer

Fire these at the `claude-quiz` skill right after finishing this chapter:

```
/claude-quiz domain 1 hard
```

```
/claude-quiz subagents
```

```
/claude-quiz scenario multi-agent
```

```
/claude-quiz hooks
```

Open-ended reflection (try this without looking back at the chapter): pick one production system you've worked on and identify one place where a prompt instruction is doing the job a hook should be doing. What would the hook look like? What's the failure mode you'd watch for once it's in place?

## Deeper study

- Anthropic Academy course **Introduction to subagents** for Tasks 1.2 and 1.3 — coordinator-subagent patterns and context passing (`https://claude.com/resources/courses`).
- Anthropic Academy course **Building with the Claude API** for Task 1.1 — the agentic loop, `stop_reason`, the inner mechanics of tool use (`https://claude.com/resources/courses`).
- Docs section **Agent SDK** at `https://platform.claude.com/docs/en/home` — agent definitions, hooks, the loop in full (Tasks 1.1, 1.3, 1.5).
- Chapter 2 (Tool Design & MCP) for how tool descriptions, error shapes, and `tool_choice` shape the decisions the loop makes. Chapter 5 (Context Management & Reliability) for what happens when the loop meets real production traffic.
