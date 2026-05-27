# Chapter 4 — Prompt Engineering & Structured Output

Domain 4 is **20%** of the exam — the same weight as Claude Code (Chapter 3), and it owns one of the six scenarios outright (Structured Data Extraction). What makes this domain interesting is that it tests two skills the exam guide treats as one: **writing prompts that produce defensible behaviour** (4.1, 4.2, 4.6) and **getting machine-parseable output reliably** (4.3, 4.4, 4.5). Those are different jobs. The first is mostly about specificity — turning fuzzy guidance into criteria the model can actually grade against. The second is mostly about plumbing — schemas, retries, batches, multi-pass review. Both fail in production for distinct reasons, and the exam loves the questions where you reach for a prompt fix when the right answer is plumbing, or vice versa. The unifying habit: decide which kind of failure you're staring at before reaching for a tool.

## The mental model

One sentence to carry through the whole chapter: **`tool_use` eliminates *syntax* errors but never *semantic* errors — the model can return a perfectly-shaped JSON object with the wrong number in the field** (Task 4.3). Schema-compliant doesn't mean correct. The line items don't have to sum to the stated total; the date can be the invoice date or the payment date; a "vendor name" field can be the customer name; a required field gets fabricated rather than left empty.

Once you've internalised that, two design moves fall out. Validate semantically — `calculated_total` alongside `stated_total`, `conflict_detected` booleans for inconsistent sources, schema-level nullability for fields that may genuinely be absent (Task 4.4). And retry only when the error is something the model can fix from your feedback (a malformed field, a missed enum value) — never when the underlying information is genuinely missing from the document. The retry budget should buy you better extraction, not the same fabrication twice.

## Task 4.1 — Explicit criteria over vague guidance

**Principle:** specific, code-grounded criteria beat prose like "be conservative" or "only report high-confidence issues." When precision matters, define which issues to report, which to skip, and what each severity *means* — with examples (Task 4.1).

The named failure mode: a code-review agent that flags everything because "report any issue" admits anything, or flags nothing because "be conservative" gives no actionable threshold. High false-positive rates kill trust even in the categories that are accurate, because developers stop reading the output. The fix isn't a sterner instruction; it's a definition with teeth.

A vague rule:
> "Flag potential security issues. Be conservative."

The explicit version:
> "**Critical (block merge):** SQL string concatenation with request input; missing auth check on a mutation route; secret committed in plaintext. **High (request changes):** unescaped user input rendered as HTML; weak crypto (MD5/SHA1 for auth). **Skip:** style nits in test fixtures, TODO comments, console.log in development files. Example of *skip*: `console.log` in `__tests__/`. Example of *critical*: `db.query('SELECT * FROM users WHERE id=' + req.params.id)`."

The exam move when noise is the problem: temporarily disable the noisiest categories while you refine criteria, re-enable once tuned. Don't try to fix every category at once (Task 4.1).

## Task 4.2 — Few-shot prompting

**Principle:** when instructions alone produce inconsistent output, 2–4 targeted examples are the most effective fix (Task 4.2). Few-shot is what you reach for when the task is genuinely ambiguous and prose can't pin it down — show the desired output format, show the reasoning that chose option X over option Y, show one borderline case so the boundary is observable.

The named failure mode: instructions-only prompts on judgment tasks. "Flag missing measurements" produces wildly different behaviour across reviewers' favourite document shapes. Two examples — one where the measurement is informal ("around 50 mg"), one where it's genuinely absent — are worth a page of prose about how the model should decide.

A two-example few-shot for an extraction-flagging task:

```
EXAMPLE 1 — flag (informal but present):
Input: "Patient took roughly 50 mg twice a day."
Output: {"dose_mg": 50, "frequency_per_day": 2, "detected_pattern": "informal-quantity"}

EXAMPLE 2 — flag (absent):
Input: "Patient took the prescribed dose."
Output: {"dose_mg": null, "frequency_per_day": null, "detected_pattern": "no-quantity-stated"}
```

Two things to notice. The examples cover *the boundary* — not two easy cases. And `detected_pattern` lets you analyse dismissals later (Task 4.4): without it, you can't tell whether "null" meant "missing in source" or "model fabricated null." Few-shot generalises better when examples surface the dimension of variation, not when they pile on near-duplicates.

## Task 4.3 — Structured output via `tool_use` and JSON schemas

**Principle:** `tool_use` with a JSON schema is the most reliable path to schema-compliant output — it eliminates syntax errors entirely (Task 4.3; Chapter 0 §"Claude API"). The model can't return a string where you asked for a number or omit a required field at the JSON level; the API enforces the shape.

What it *doesn't* fix is semantics. The line items might not sum to the stated total. A `vendor_name` field might receive the customer name. A required field might get fabricated. Schema design is where you protect against this:

```json
{
  "name": "extract_invoice",
  "input_schema": {
    "type": "object",
    "required": ["invoice_number", "stated_total", "line_items"],
    "properties": {
      "invoice_number": {"type": "string"},
      "stated_total": {"type": "number"},
      "calculated_total": {"type": "number"},
      "line_items": {"type": "array", "items": {"type": "object"}},
      "vendor_tax_id": {"type": ["string", "null"]},
      "document_type": {
        "type": "string",
        "enum": ["invoice", "receipt", "credit_note", "other"]
      },
      "document_type_detail": {"type": ["string", "null"]}
    }
  }
}
```

Four moves in one schema. `vendor_tax_id` is **nullable** because it's a field that may genuinely be absent — required-with-no-null forces fabrication (Task 4.3). An `"other"` enum value plus a `document_type_detail` string handles novel cases without breaking validation. `calculated_total` exists alongside `stated_total` so the *next layer* can detect arithmetic mismatches (Task 4.4). And `line_items` is required because if it's missing the extraction failed; that's not a "may be absent" case.

The `tool_choice` ladder is its own short ladder, top to bottom: **`auto`** lets the model reply with plain text instead of a tool call — fine when text replies are valid, wrong when you need structured output every time. **`any`** forces *some* tool call from the available set — the right default when you have multiple extraction schemas and the document type isn't known up front. **Forced** (`{"type":"tool","name":"extract_invoice"}`) compels a specific tool — the right choice when ordering matters or you want exactly one schema (Task 4.3; Chapter 2 §2.3). The exam tests this distinction directly: "multiple extraction types possible" → `any`; "must extract metadata before enrichment" → forced.

## Task 4.4 — Validation, retry, and feedback loops

**Principle:** when a structured-output call fails validation, the right retry appends the **specific validation error** to the next prompt so the model can correct itself (Task 4.4).

The named failure mode is two-headed. First, retrying when the information is *genuinely absent* — a nullable field stays null no matter how many times you ask, and looping wastes tokens (and worse, eventually pressures the model into fabrication). Second, treating semantic errors like syntax errors: if `stated_total` is 100 and `calculated_total` is 87, no retry of the same call will fix the bug — the discrepancy is the signal, and the fix is to flag the document for human review, not to extract again.

A retry that works for format errors:

```
Your previous response had these validation errors:
- "vendor_tax_id" expected string or null, got number
- "document_type" value "memo" is not in enum [invoice, receipt, credit_note, other]
Re-extract using the same schema, returning null for genuinely-absent fields and "other"
(with document_type_detail) for unrecognised types.
```

Track a `detected_pattern` field on every finding (Task 4.4). Without it, an analyst looking at dismissed cases can't tell whether the agent saw a pattern it doesn't have an enum value for, missed the field entirely, or confidently extracted a wrong value. With it, the same data tells you which categories your prompt under-specifies — feedback for the *prompt*, not just the model.

## Task 4.5 — Batch processing strategy

**Principle:** the Message Batches API offers 50% cost savings and a processing window up to 24 hours with **no latency SLA** — and **no multi-turn tool calling** in a single request (Task 4.5; Chapter 0 §"Claude API"). It's the right tool for non-blocking, latency-tolerant workloads. It's the wrong tool for anything that gates user or developer action.

The named failure mode the exam tests: switching a blocking pre-merge check to batch because the cost savings are tempting. "Often faster than 24h" isn't acceptable when the developer is staring at the merge button (Q11). Other anti-patterns: misunderstanding `custom_id` (it correlates each request to its response — you don't lose ordering when you batch); adding a "fallback to real-time if too slow" branch instead of just keeping real-time for the blocking path; refining prompts on the full batch instead of a small sample first (one prompt iteration over 10,000 docs is a lot of wasted cost).

The frequency calculation is worth practising. If your downstream SLA is **30 hours** end-to-end and the batch processing window is **24 hours**, the available submission cadence is `30 − 24 = 6` hours minus your safety margin. **Batch every 4 hours** gives a 2-hour buffer for slow tails and keeps you inside the 30h SLA in the worst case. The exam-shaped move: read the SLA, subtract 24h, subtract a buffer, that's your batch interval.

```json
{
  "requests": [
    {"custom_id": "doc-2026-05-27-001", "params": {"model": "...", "messages": [...]}},
    {"custom_id": "doc-2026-05-27-002", "params": {"model": "...", "messages": [...]}}
  ]
}
```

The `custom_id` is the only durable link between request and response after a batch — log it alongside your source identifier so re-submission of failures is mechanical.

## Task 4.6 — Multi-instance and multi-pass review

**Principle:** self-review is weak. A model retains the reasoning context that produced its own output and is less likely to question it. An *independent* review instance — without generator context — catches issues self-review and extended thinking miss (Task 4.6).

For long-context jobs, the second principle: **multi-pass beats single-pass when attention dilutes** (Task 4.6; Q12; Chapter 1 §Task 1.6). A 14-file pull request reviewed in one call produces deep feedback on some files, superficial comments on others, and contradictory verdicts on identical code across files. The fix is two passes with different scopes: **per-file local issues** (one pass per file, each focused on bugs and style inside that file), then a **cross-file integration pass** (called once, scoped explicitly to data flow, import boundaries, contract changes across the modified files). Single-shot review with a bigger context window doesn't fix this — the failure is attention quality, not raw token capacity.

Combine the two ideas for verification-heavy workflows: have the generator emit structured findings with a `confidence` field, then a separate independent reviewer (no generator context, possibly the same model on a fresh session) re-rates each finding. Disagreements bubble up to a human; agreed-high-confidence findings auto-route. That confidence comes from *structural triangulation*, not from asking the model "how sure are you?" — which calibrates poorly (Q3).

## Worked example — Q11, the pre-merge check that wants to be a batch

The situation. Two automated workflows. One is a **blocking pre-merge check** — developers can't merge until it completes. One is an **overnight technical debt report** read the next morning. Both are real-time today. A manager has done the maths on cost savings and wants both moved to the Message Batches API for the **50%** discount.

The principle. Message Batches has a processing window of up to 24 hours and **no latency SLA** (Task 4.5). The 50% discount is real, but it only earns its keep on **non-blocking, latency-tolerant** workloads. Anything that gates human or pipeline action needs predictable latency — and "predictable" is exactly what batches don't offer.

So the right move splits the two workflows. **Overnight debt reports → batch.** Read the next morning is a 8–12 hour window, comfortably inside 24h, and the discount applies cleanly. **Pre-merge checks → keep real-time.** The blocking step needs to complete in minutes; batches make that an unbounded wait.

Now the three distractors and what each gets wrong. The "switch both with status polling" answer fails because polling doesn't shorten the 24-hour window — "often faster than 24h" is not the same as a usable SLA for a blocking step. The "keep both real-time to avoid ordering issues" answer is built on a misconception — `custom_id` already correlates batch responses to requests, so ordering is not a real problem. And the "switch both with timeout fallback to real-time" answer pays the real-time price *plus* the batch coordination cost, on every job that exceeds the timeout; it's strictly worse than just keeping the blocking workflow real-time.

The takeaway sentence: **Message Batches earns its 50% on latency-tolerant work; the pre-merge gate is the canonical case where you keep paying retail.**

## Anti-patterns the exam likes to distinguish

- Prose like "be conservative" or "only report high-confidence" instead of concrete criteria with examples (Task 4.1).
- Reaching for longer instructions when **2–3 few-shot examples** at the genuine ambiguity boundary would do it (Task 4.2).
- Required fields where the field may genuinely be absent — the model fabricates rather than violate the schema (Task 4.3).
- Retrying when the underlying information isn't in the source — burns tokens and eventually pressures fabrication (Task 4.4).
- Routing a **blocking** workflow through Message Batches because the discount is tempting (Task 4.5; Q11).
- Self-review (or extended thinking on self-output) where an **independent** reviewer would catch more (Task 4.6).
- Single-pass review of many files in one shot, producing contradictory findings on identical code (Q12; Task 4.6).
- Omitting `detected_pattern` from extraction output, so you can't analyse what got dismissed and why (Task 4.4).

## Practice prompts for the trainer

```
/claude-quiz domain 4 hard
```

```
/claude-quiz batch
```

```
/claude-quiz extraction
```

```
/claude-quiz scenario extraction
```

Open-ended reflection (without re-reading the chapter): take one extraction or review system you've shipped. Where is a required field doing the job a nullable one should do? Where is self-review standing in for an independent pass? Pick the change that costs the least and would catch the most — what's the failure mode you'd watch for once it's in place?

## Deeper study

- Anthropic Academy course **Building with the Claude API** — `tool_use` + JSON schemas, `tool_choice`, Message Batches (`https://claude.com/resources/courses`).
- Anthropic Academy course **AI Capabilities and Limitations** — hallucination, calibration, lost-in-the-middle; underlies Tasks 4.4 and 4.6.
- Docs sections **Tool use**, **Structured outputs**, and **Message Batches API** at `https://platform.claude.com/docs/en/home`.
- Cross-reference: Chapter 2 §2.3 (the `tool_choice` ladder in its tool-design home) and Chapter 5 (calibration, lost-in-the-middle, why self-reported confidence is the wrong signal).
