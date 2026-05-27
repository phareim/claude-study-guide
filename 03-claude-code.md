# Chapter 3 — Claude Code Configuration & Workflows

Domain 3 is **20%** of the exam ([Chapter 0](./00-fundamentals.md)) and the most *hands-on* of the five. The questions are not subtle — they reward people who have actually opened a project with a `.claude/` directory in it and felt how the pieces stack. You cannot fake this domain from a slide deck. Either you've watched a fresh teammate clone the repo and discover that the conventions you wrote into `~/.claude/CLAUDE.md` aren't there (Task 3.1), or you've spent half an evening wondering why your CI job hangs before you remembered the `-p` flag (Task 3.6) — and once you've felt those, the answers fall out. The good news: of the 20% on offer here, almost all of it comes from one principle applied six different ways. We'll unpack the principle, then walk each task.

## The mental model

One sentence to carry through the whole chapter: **CLAUDE.md is always loaded, skills are on-demand, slash commands are invoked, rules are path-conditional**. Every Domain 3 question is really asking *which loading model matches the situation* — universal team standard or personal preference? Cross-cutting convention or directory-local? Called by name from chat or fired automatically by file path? Interactive exploration or non-interactive pipeline? Once you can sort the situation onto the right primitive, the correct option usually announces itself. The three distractors are almost always the *other* primitives misapplied — a skill where a rule belongs (Q6), direct execution where plan mode belongs (Q5), a `CLAUDE.md` instruction where a hook would actually enforce something ([Chapter 1](./01-agentic-architecture.md) Task 1.5).

## Task 3.1 — CLAUDE.md hierarchy and scoping

**Principle:** `CLAUDE.md` is the always-loaded standards file. It comes in three scopes that compose top-down: user → project → subdirectory (Task 3.1).

```
~/.claude/CLAUDE.md                 # personal — your machine only, NOT shared via VCS
<repo>/.claude/CLAUDE.md            # project — committed, applies to everyone on the repo
<repo>/services/api/CLAUDE.md       # directory — applies only inside services/api/
```

User-level is for *you* — your preferred shell, your local paths, your taste in error messages. Project-level is the team contract; it goes in version control so a new teammate gets the conventions the moment they clone. Directory-level scopes down further to one part of the codebase.

The named failure mode the exam tests is putting **team conventions in `~/.claude/CLAUDE.md`** and then wondering why the new hire keeps writing code in the wrong style (Task 3.1). Their machine doesn't have your file, and it never will. The fix is moving the contents into `<repo>/.claude/CLAUDE.md` and committing it. When something seems "loaded for me but not them", that's the bug.

For modularity, prefer `@import` over one giant `CLAUDE.md`:

```markdown
# Project standards

@import ./standards/typescript.md
@import ./standards/testing.md
@import ./standards/api-errors.md
```

You can verify what's actually loaded with `/memory` in any session — useful when you suspect a scoping confusion (Task 3.1).

## Task 3.2 — Slash commands and skills

These are two *different* mechanisms and the exam will reward you for knowing it (Task 3.2; Q4).

**Slash commands** live in `.claude/commands/` (project, shared via VCS) or `~/.claude/commands/` (personal). Each command is a markdown file with a prompt body. They are **invoked by name** — you type `/review` and the body runs. Nothing happens until you call them.

```markdown
<!-- .claude/commands/review.md -->
Run the team review checklist on the current diff:

1. Spot correctness bugs first; ignore style nits.
2. Flag any new public API without a test.
3. Output one section per file changed.
```

That file, committed to the repo, gives every developer `/review` the moment they pull (Q4). Putting it in `~/.claude/commands/` would be the personal scope — your machine, not the team's.

**Skills** live in `.claude/skills/<name>/SKILL.md` and are **on-demand**: Claude reads the skill's frontmatter trigger and invokes the skill itself when the situation matches. You don't type the skill name — you describe the task and Claude picks the skill. Frontmatter is where the contract lives:

```markdown
---
name: aws-deploy
description: Use when deploying to AWS via our terraform stack.
context: fork
allowed-tools: [Read, Edit, Bash(terraform:*)]
argument-hint: <environment>
---
```

Three keys are exam-relevant. `context: fork` runs the skill in an isolated sub-agent so its verbose discovery output doesn't pollute the main conversation (Task 3.2). `allowed-tools` restricts what the skill can do — handy when you want a skill that reads and edits but absolutely never shells out destructively. `argument-hint` prompts the user for required parameters if they invoke without args.

The contrast the exam tests: **skills are on-demand task workflows**, **CLAUDE.md is always-loaded universal standards** (Task 3.2). Different lifecycles, different loading models, different uses. Don't reach for a skill when the answer is a one-line standard everyone needs all the time, and don't reach for `CLAUDE.md` when the answer is a discrete workflow you'll only invoke occasionally.

## Task 3.3 — Path-specific rules

**Principle:** `.claude/rules/<rule>.md` files with a YAML `paths:` frontmatter load automatically when the file you're editing matches the glob — independent of directory (Task 3.3; Q6).

```markdown
---
paths:
  - "**/*.test.tsx"
  - "**/*.test.ts"
---

# Test conventions

- Use `describe` for the component name, `it` for behaviours.
- One assertion per `it` block where reasonable.
- Mock fetch at the network boundary, never inside the component.
```

That file lives in `.claude/rules/tests.md`. Anywhere in the tree, the moment you open a `*.test.tsx`, the rule loads. Anywhere you don't, it doesn't. Two wins: fewer irrelevant tokens in any given session, and conventions that *follow the file type* rather than the folder it happens to live in.

The named failure mode is using directory-bound `CLAUDE.md` for a convention that spans many directories (Task 3.3; Q6). If your tests sit next to the code they test — `Button.test.tsx` beside `Button.tsx`, `handler.test.ts` beside `handler.ts` — no single `CLAUDE.md` location covers them all. The glob does.

## Task 3.4 — Plan mode vs direct execution

**Principle:** plan mode is for *complex, multi-file, architectural* changes where multiple valid approaches exist and you want to think before touching code. Direct execution is for *simple, well-scoped* changes where the move is obvious (Task 3.4; Q5).

A single-function fix or a validation tweak inside one file: direct execution, no ceremony. A monolith-to-microservices restructure across dozens of files with real architectural decisions about service boundaries: plan mode (Q5). The exam likes to dress this up with phrases like "make changes incrementally and let the structure reveal itself" or "switch to plan mode only if you hit unexpected complexity" — both are wrong because the complexity is *already stated*, not emergent. When the scenario tells you it's architecturally hard, the answer is plan first.

A common pattern that comes up in practice: plan mode for investigation, then direct execution for the implementation once the plan is settled. The Explore subagent helps here too — it isolates verbose discovery output and returns summaries to the main thread, so plan-mode reasoning doesn't get drowned in `grep` results (Task 3.4).

## Task 3.5 — Iterative refinement techniques

**Principle:** when Claude's output is wrong in a consistent way, the move is usually to add *examples* — concrete input/output pairs beat more prose every time (Task 3.5).

The named techniques the exam draws from:

- **Concrete examples over prose** when descriptions are being interpreted inconsistently. Two or three input/output pairs clarify a transformation faster than a paragraph trying to describe it.
- **Test-driven iteration**: write the test suite, share the failures with Claude, let the failing output guide refinement. The tests are unambiguous in a way prose isn't.
- **Interview pattern**: ask Claude to ask *you* clarifying questions before implementing. Surfaces hidden assumptions before they become bugs.
- **Interacting problems** → one detailed message that covers them together (so context is shared); **independent problems** → sequential, one at a time (so context stays clean).

The unifying principle: ambiguity is cheaper to remove up front than to debug afterwards.

## Task 3.6 — CI/CD integration

**Principle:** Claude Code runs non-interactively in pipelines via the `-p` (`--print`) flag. Without it, the process hangs waiting for stdin (Task 3.6; Q10).

```yaml
# .github/workflows/review.yml — abridged
- name: Claude review
  run: |
    claude -p "Review the diff in this PR for correctness bugs and missing tests. \
      Only flag issues not already raised in $PREVIOUS_REVIEW_FILE." \
      --output-format json \
      --json-schema ./schemas/review.json \
      > review.json
```

Three exam-relevant pieces sit in that snippet. `-p` makes the run non-interactive — output to stdout, exit, no prompt loop. `--output-format json` gives machine-parseable output, but it only really earns its keep paired with `--json-schema` pointing at a schema the pipeline can validate against. And the prompt itself surfaces the prior review file so the re-run reports only *new* or *still-unaddressed* issues — without that, every CI re-run repeats the same findings, developers learn to ignore them, and you've trained the team to skip your review (Task 3.6).

A few related disciplines worth knowing: provide existing test files in context so generated tests don't duplicate; document testing standards and available fixtures in `CLAUDE.md` so they're always loaded; and keep code-generation and code-review in *separate* sessions — the same session that wrote the code is markedly less effective at reviewing it (Task 3.6).

## Worked example — Q6, path-specific rules for scattered tests

Picture a codebase with three different conventions in three different areas: React components written in functional style with hooks, API handlers using async/await with a specific error envelope, and database models following a repository pattern. Tests live *next to the code* — `Button.test.tsx` beside `Button.tsx`, `users.test.ts` beside `users.ts` — so they're scattered throughout the tree. You want every test, wherever it lives, to follow the same conventions.

The principle at stake is Task 3.3: a `.claude/rules/tests.md` with YAML frontmatter `paths: ["**/*.test.tsx", "**/*.test.ts"]` will activate whenever Claude touches a matching file, regardless of which folder it sits in. The rule's loading model — *conditional on file path* — exactly matches the shape of the problem.

Now the three distractors, each a different primitive misapplied:

- A consolidated root `CLAUDE.md` with conventions sectioned by area relies on Claude *inferring* which section applies to the current file. Inference works most of the time, fails some of the time, and you'll see the failures in code review. Always-loaded ≠ correctly-targeted.
- Skills per code type with conventions baked into `SKILL.md` need to be *invoked* — they're on-demand, not automatic. Conventions that "should apply automatically whenever I edit a test" don't fit a primitive that waits to be called.
- A separate `CLAUDE.md` in each subdirectory works for conventions that *live in a single directory*. It cannot span tests scattered across dozens of directories without copying the file into every one of them, which is a maintenance nightmare and not how `CLAUDE.md` scoping is meant to work.

A simpler cousin worth recognising: Q4 just asks where a project-scoped `/review` command lives so it's available to every developer after a `git pull`. Answer: `.claude/commands/review.md`, committed (Task 3.2). Same loading-model logic, simpler shape.

## Anti-patterns the exam likes to distinguish

- Putting team conventions in `~/.claude/CLAUDE.md` — not shared via VCS, the new hire never gets them (Task 3.1).
- Conflating skills with slash commands — different invocation models, different loading models (Task 3.2).
- Using subdirectory `CLAUDE.md` for cross-cutting conventions that span many directories (Task 3.3; Q6).
- Direct execution for monolith-to-microservices work — complexity is stated, not emergent (Task 3.4; Q5).
- Forgetting `-p` in CI pipelines — the job hangs on stdin (Task 3.6; Q10).
- `--output-format json` without `--json-schema` — machine-readable but unvalidated.
- Re-running CI review without surfacing the prior findings — every re-run re-reports the same issues and developers learn to ignore them (Task 3.6).
- Generating tests without providing existing test files — duplicates and convention drift (Task 3.6).

## Practice prompts for the trainer

```
/claude-quiz domain 3 medium
```

```
/claude-quiz path-specific rules
```

```
/claude-quiz scenario code generation
```

```
/claude-quiz plan mode hard
```

Open-ended reflection: in a repo you've worked on, name one convention that's currently sitting in the wrong primitive — a team standard buried in someone's user `CLAUDE.md`, a path-specific rule jammed into a root `CLAUDE.md`, a skill that should be a slash command. What would moving it cost, and what would it buy?

## Deeper study

- Anthropic Academy **Claude Code 101** — `CLAUDE.md`, slash commands, plan mode, the baseline for the whole domain (`https://claude.com/resources/courses`).
- **Claude Code in Action** — hands-on Domain 3 plus codebase exploration patterns relevant to Domain 5 (`https://claude.com/resources/courses`).
- **Introduction to agent skills** — `SKILL.md` frontmatter, `context: fork`, `allowed-tools`, `argument-hint` (`https://claude.com/resources/courses`).
- Docs **Claude Code** section at `https://platform.claude.com/docs/en/home` — hierarchy, the `-p` flag, plan mode, the lot.
- Cross-reference [Chapter 0](./00-fundamentals.md) §"Three platform primitives" for where Claude Code sits relative to the API and the Agent SDK.
