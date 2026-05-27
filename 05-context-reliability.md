# Chapter 5 — Context Management & Reliability

Domain 5 is the smallest weight on the exam — **15%** (Chapter 0) — and the easiest to under-study. It is also the domain where the wrong answers look most like senior moves: deploy a classifier, summarise aggressively, retry with exponential backoff, average per-document confidence into a single accuracy number. Each of those is a sophisticated-looking distractor in a Domain 5 question, and each of them costs you the point. The questions here cut across every scenario — anything that survives contact with real production traffic eventually pays a Domain 5 tax. The exam tests whether you reach for the structural fix (preserve the fact, route the human, annotate the conflict) instead of the louder one (bigger model, more prompt, more ML).

## The mental model

Hold one sentence for the whole chapter: **reliability questions reward the option that preserves specific information through every transformation** — summarisation, subagent handoff, retry, escalation, synthesis. Each of those steps is a place where dates, amounts, customer expectations, source attributions, or failure context can quietly evaporate. The right answer is almost always the one that keeps the fact intact. The wrong answers tend to *lose* something: a timeout flattened into "success", a numeric promise summarised into "soon", a conflicting statistic arbitrarily resolved, a 97% headline that hides a 60% segment. Watch which option *loses information*, and rule it out (Tasks 5.1, 5.3, 5.5, 5.6).

## Task 5.1 — Conversation context preservation

**Principle:** keep critical facts out of the summariser's path (Task 5.1). Progressive summarisation is the named offender — it condenses numerical values, percentages, dates, and customer-stated expectations into vague gloss ("the customer is concerned about delivery") and the agent then makes decisions on the gloss.

The mitigation is a **persistent case-facts block** appended to every prompt, outside the summarised history, plus key findings at the *beginning* of context with explicit section headers — models reliably process beginning and end, may skip the middle (Task 5.1).

```json
{
  "case_facts": {
    "order_id": "A-4421",
    "promised_delivery": "2026-05-14",
    "amount_usd": 489.00,
    "customer_expectation": "full refund + apology, stated 2026-05-15"
  }
}
```

Trim verbose tool outputs (40-field order objects, 5 fields relevant) *before* they accumulate. The exam cue: "long conversation, agent forgot the dollar amount / date / expectation" → case-facts block, not a longer context window.

## Task 5.2 — Escalation and ambiguity resolution

**Principle:** when escalation calibration is off, the root cause is usually an **unclear decision boundary** — fix it with explicit criteria and few-shot examples in the system prompt before reaching for ML (Task 5.2). Honour explicit human-agent requests immediately, no pre-investigation. Multiple customer matches → ask for an identifier, don't guess.

The exam loves three named bad signals: **sentiment** (frustration ≠ complexity), **LLM self-reported confidence** (poorly calibrated, especially when the agent is already wrong-confidently autonomous), and **classifier-before-agent** (over-engineered when prompt tuning is untried).

```
Escalate when:
  - customer explicitly asks for a human
  - case requires a policy exception not in <policies/>
  - two attempts to resolve produced no meaningful progress

Resolve autonomously when:
  - standard replacement with photo evidence
  - refund within stated policy window

<examples>
  <case>... → escalate, reason: policy exception</case>
  <case>... → resolve, reason: standard replacement</case>
</examples>
```

## Task 5.3 — Error propagation in multi-agent systems

**Principle:** propagate *structured* error context, not generic statuses (Task 5.3). The coordinator needs enough information to choose between retry, alternative approach, partial-results synthesis, or human handoff. "Search unavailable" hides everything; an empty result marked successful (a suppressed timeout) is worse — it kills recovery entirely.

```json
{
  "failure_type": "timeout",
  "attempted_query": "AI impact on creative industries 2024",
  "partial_results": [{"url": "...", "snippet": "..."}],
  "alternative_approaches": ["narrower query", "switch source"]
}
```

Local recovery in the subagent for transient failures; propagate only what cannot be locally resolved, **with what was already attempted**. Distinguish access failures (timeout → retry decision) from valid empty results (query succeeded, no matches). The exam cue: a subagent failed, what flows back? — structured context with `failure_type`, `attempted_query`, `partial_results`, never "search unavailable" or a silent empty (Q8).

## Task 5.4 — Large codebase exploration

**Principle:** in long sessions, context degrades — answers drift toward "typical patterns" rather than the specifics actually discovered (Task 5.4). Counter with **scratchpads**: write key findings to files that persist across context boundaries. Delegate verbose exploration to a subagent whose output is a structured summary the main agent ingests (Task 1.3; Chapter 1 §1.3). Summarise findings *before* spawning the next-phase subagent and inject that summary into its initial context.

For crash recovery, each agent exports state to a known location; the coordinator loads a manifest on resume. `/compact` reduces context usage mid-session. The cue: "agent gave inconsistent answers about the same module after 90 minutes" → scratchpad + delegated exploration, not a bigger window.

## Task 5.5 — Human review and confidence calibration

**Principle:** aggregate accuracy hides per-segment failure (Task 5.5). 97% overall can mask 60% on one document type or one field. Validate by **document-type × field segment** before automating high-confidence extractions, and use **stratified random sampling** — not uniform — to measure error rates on the high-confidence tail, where novel error patterns hide.

```
strata = ["invoice", "receipt", "contract"] × ["amount", "date", "party"]
sample n from each stratum at the high-confidence band; label; compute per-stratum error
```

Calibrate field-level confidence against a labelled validation set. Route low-confidence and ambiguous extractions to humans first — limited review capacity is the constraint. The cue: "97% accuracy, why are we still missing things?" → stratified sampling, per-segment validation; not a global recall threshold.

## Task 5.6 — Provenance and uncertainty in synthesis

**Principle:** source attribution must survive summarisation (Task 5.6). The synthesis agent's job is to **merge structured claim-source mappings**, not flatten them into prose. Conflicting statistics from credible sources are annotated with attribution and passed to the coordinator — *not* arbitrarily resolved.

```json
{
  "claim": "creative-industry AI adoption rose 40%",
  "sources": [
    {"id": "S1", "value": "40%", "date": "2024-Q3", "credibility": "industry-report"},
    {"id": "S2", "value": "22%", "date": "2024-Q1", "credibility": "academic-survey"}
  ],
  "status": "contested",
  "note": "S1 / S2 use different denominators; dates differ"
}
```

Require publication or collection dates in structured outputs so temporal differences don't masquerade as contradictions. Distinguish well-established from contested findings; render financial data as tables, news as prose, technical as structured lists — uniform format hides type. The cue: two credible sources disagree → annotate both with attribution; never silently pick one.

## Worked example — Q3, escalation calibration via explicit criteria

Picture the customer support agent from Scenario 1 sitting at 55% first-contact resolution against an 80% target. The logs are telling: it escalates *easy* cases (standard damage replacements with photo evidence) and tries to handle *hard* ones (policy exceptions) autonomously. The decision boundary is wrong in both directions simultaneously.

The principle is Task 5.2 — when escalation is miscalibrated, the root cause is almost always an unclear decision boundary, and the proportionate first move is to make the boundary explicit in the system prompt with few-shot examples that demonstrate "escalate this; resolve that" on representative cases. That's a prompt-tuning fix attacking the actual cause: the agent doesn't know where the line is.

Now look at the three distractors, each a named failure mode from this chapter:

- **Self-reported confidence threshold.** This is the LLM-confidence trap from Task 5.2 — model-reported confidence is poorly calibrated, and worse here because the agent is *already* confidently wrong on hard cases. Routing on that signal will continue to under-escalate the policy-exception tickets.
- **Train a classifier before the main agent.** Over-engineering (Task 5.2) — needs labelled data, ML infrastructure, and a second model in the path when prompt tuning hasn't been tried. Wrong proportion of response for the diagnosis.
- **Sentiment analysis on customer frustration.** The Chapter 1 anti-pattern (Task 5.2; Q3) — sentiment is not case complexity. Calm customers can have policy-exception cases; frustrated customers can have standard replacements. Wrong signal entirely.

Takeaway: **when escalation is miscalibrated, fix the decision boundary in the prompt before adding models.**

## Anti-patterns the exam likes to distinguish

- Progressive summarisation that condenses dates, amounts, and customer-stated expectations into vague gloss (Task 5.1).
- Placing key findings only in the middle of a long context — lost-in-the-middle (Task 5.1).
- Treating an empty tool result as success when it was actually a timeout (Task 5.3; Q8).
- Sentiment as an escalation signal — frustration ≠ complexity (Task 5.2; Q3).
- LLM self-reported confidence as a routing threshold — poorly calibrated, worst on the cases that need escalation (Task 5.2; Q3).
- Arbitrarily resolving conflicting sources instead of annotating both with attribution (Task 5.6).
- Reading a 97% aggregate accuracy without per-segment, per-field stratification (Task 5.5).
- Reaching for a classifier or a bigger model when prompt tuning, scratchpads, or case-facts blocks haven't been tried (Tasks 5.2, 5.4).

## Practice prompts for the trainer

```
/claude-quiz domain 5 hard
```

```
/claude-quiz escalation
```

```
/claude-quiz scenario customer support
```

```
/claude-quiz extraction
```

Open-ended reflection: pick one production system you've worked on and find one place where information is being *lost* across a step (a summary, a handoff, an error path, a synthesis). What would it look like if that fact survived intact?

## Deeper study

- Anthropic Academy course **AI Capabilities and Limitations** for lost-in-the-middle, calibration intuitions, and the reliability failure modes behind Tasks 5.1, 5.5, 5.6 (`https://claude.com/resources/courses`).
- Docs section **Context window / context management** at `https://platform.claude.com/docs/en/home` for Tasks 5.1 and 5.4.
- Cross-references: Chapter 1 §1.3 (subagent context isolation) for Task 5.4, Chapter 4 §4.6 (multi-pass review) for Task 5.5.
