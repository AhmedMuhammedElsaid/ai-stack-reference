# AI Stack Guide for Engineers

This is a practical, plain-English guide to help you quickly understand the difference between:
- LLM models
- AI tools (single-feature AI)
- LLM agents (tool-using loops)
- Agentic AI systems (autonomous, long-running systems)

It is written for experienced engineers who want both:
- simple explanations for fast understanding
- technical depth for architecture and production decisions

## Quick Navigation

- [60-Second Summary](#60-second-summary)
- [Visual Map of the AI Stack](#visual-map-of-the-ai-stack)
- [The 4 Layers Explained](#the-4-layers-explained)
- [Comparison Table](#comparison-table)
- [Layer-by-Layer Build Comparison (Examples + Pro Links)](#layer-by-layer-build-comparison-examples--pro-links)
- [Complexity, ROI, and Team Readiness Matrix](#complexity-roi-and-team-readiness-matrix)
- [When to Use What (Decision Flow)](#when-to-use-what-decision-flow)
- [Frontend Engineer Examples](#frontend-engineer-examples)
- [How to Communicate with Each Layer](#how-to-communicate-with-each-layer)
- [Prompt and Agent Templates](#prompt-and-agent-templates)
- [Best Practices](#best-practices)
- [Token Cost Control Playbook (Save Tokens, Reduce Burn)](#token-cost-control-playbook-save-tokens-reduce-burn)
- [Common Failure Modes and Fixes](#common-failure-modes-and-fixes)
- [Production Rollout Path](#production-rollout-path)
- [Glossary](#glossary)

---

## 60-Second Summary

If you only remember four things, make it these:

1. LLM is the raw brain: it predicts text tokens.
2. AI tool is one bounded use of that brain: summarize, classify, rewrite, extract.
3. LLM agent is the brain in a loop with tools: read, decide, act, observe, repeat.
4. Agentic AI is a full system of one or more agents with planning, memory, budgets, and long-running goals.

Simple rule that saves time and money:
Use the smallest layer that gets the job done.

---

## Visual Map of the AI Stack

```mermaid
flowchart TB
    A[Layer 1: LLM model<br/>Stateless token prediction] --> B[Layer 2: AI tool<br/>Single bounded task]
    B --> C[Layer 3: LLM agent<br/>Tool loop for one goal]
    C --> D[Layer 4: Agentic AI system<br/>Planner + memory + multi-step autonomy]
```

Another quick way to think about it:

```text
Complexity and autonomy increase from top to bottom.

LLM                 [#.........]
AI Tool             [###.......]
LLM Agent           [######....]
Agentic AI System   [##########]
```

---

## The 4 Layers Explained

## 1) LLM Model

What it is:
A transformer model that predicts the next token from context.

What it does well:
- generation
- transformation
- summarization
- reasoning (bounded by prompt + context)

What it does not do by itself:
- no built-in memory across calls
- no API/browser/file access unless wrapped by external tooling

Technical notes:
- Core controls: `temperature`, `top_p`, `max_tokens`
- Behavior is heavily prompt-sensitive
- Context window size affects what can be considered in one call

Frontend analogy:
A pure function with no side effects.

---

## 2) AI Tool

What it is:
A single-purpose product feature that calls an LLM once (or in a fixed pipeline).

Examples:
- "Improve this paragraph"
- "Generate alt text"
- "Summarize this ticket"
- semantic search answer card

Technical shape:

```text
User input -> Prompt template -> LLM call -> Validation -> UI output
```

Great fit when:
- task is clear
- output format is known
- no branching decisions needed

Frontend analogy:
A focused component with one responsibility.

---

## 3) LLM Agent

What it is:
An LLM that can choose actions through tools in a loop until done.

Core loop:

```text
Think -> Choose tool -> Execute tool -> Observe result -> Repeat or finish
```

Typical tools:
- search docs
- read file
- edit file
- run tests
- call internal API

Great fit when:
- workflow requires conditional branching
- multiple steps depend on intermediate results

Main risks:
- can loop
- can choose wrong tools
- needs clear stop conditions and guardrails

Frontend analogy:
A state machine where transitions are chosen by model reasoning.

---

## 4) Agentic AI System

What it is:
A full autonomous system, usually with multiple agents/roles, long-term memory, and a planner.

Common role split:
- planner (breaks objective into tasks)
- worker/coder (executes)
- reviewer/critic (checks quality and safety)

Great fit when:
- objective spans many tasks and time
- work must continue with limited supervision
- system must re-plan after failures

Engineering reality check:
- highest operational complexity
- highest observability and governance needs
- highest cost risk without budgets and circuit breakers

---

## Comparison Table

| Dimension | LLM | AI Tool | LLM Agent | Agentic AI System |
|---|---|---|---|---|
| Unit of work | One inference | One feature action | One multi-step task | Ongoing objective |
| Autonomy | None | None | Medium (bounded) | High (bounded by policy) |
| Memory | Context only | Per call | Task scratchpad | Persistent memory stores |
| Tool use | No | Usually fixed | Dynamic per step | Dynamic across many agents |
| Determinism | Medium to high | High | Medium | Low to medium |
| Latency | Low | Low to medium | Medium to high | High |
| Cost | Low | Low | Medium | High |
| Failure mode | Hallucination | Bad single output | Loop or wrong action | Goal drift or budget burn |
| Best use | Building block | Product feature | Complex bounded flow | Long-horizon automation |
| Practical example | Generate UI copy variants | "Rewrite selected text" feature in editor | Bug-fix assistant that reads files and runs tests | Continuous optimization system for checkout conversion |
| Best starter implementation | SDK chat/completions call with fixed prompt | Prompt template + schema validation + streaming UI | Tool-calling loop with max steps and action allowlist | Planner + worker + critic + persistent state + budget controls |
| Professional links | [OpenAI Responses API](https://platform.openai.com/docs/guides/responses) <br> [Anthropic Text Generation](https://docs.anthropic.com/en/docs/build-with-claude/text-generation) | [Vercel AI SDK](https://sdk.vercel.ai/docs) <br> [Zod](https://zod.dev/) <br> [Promptfoo](https://www.promptfoo.dev/docs/intro) | [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling) <br> [LangGraph](https://langchain-ai.github.io/langgraph/) <br> [LangSmith](https://docs.smith.langchain.com) | [LangGraph Multi-Agent](https://langchain-ai.github.io/langgraph/concepts/multi_agent/) <br> [AutoGen](https://microsoft.github.io/autogen/stable/) <br> [Temporal](https://docs.temporal.io/) |

---

## Layer-by-Layer Build Comparison (Examples + Pro Links)

| Layer | Build this first | Real product example | Common mistake | Professional helper links |
|---|---|---|---|---|
| LLM | A strict-output endpoint (JSON schema) | "Generate release-note summary from PR diff" | Asking for free-form output, then failing to parse | [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs) <br> [Anthropic API Overview](https://docs.anthropic.com/en/api/overview) |
| AI Tool | A single UI action (rewrite, summarize, classify) | "Make this paragraph concise" button in CMS | Mixing too many jobs into one prompt | [Vercel AI SDK UI](https://sdk.vercel.ai/docs/ai-sdk-ui/overview) <br> [LlamaIndex TS](https://ts.llamaindex.ai/) |
| LLM Agent | A bounded repo assistant with 3-5 tools | "Investigate failing test and propose patch" | No step limits, no guardrails, overlapping tool descriptions | [LangGraph Quickstart](https://langchain-ai.github.io/langgraph/tutorials/get-started/1-build-basic-chatbot/) <br> [Model Context Protocol](https://modelcontextprotocol.io/introduction) |
| Agentic AI System | A planner-worker-reviewer workflow with checkpoints | "Nightly growth experiments with reporting and approvals" | Letting autonomy grow without budgets, traces, or human gates | [AutoGen AgentChat](https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/index.html) <br> [Temporal Durable Execution](https://docs.temporal.io/workflows) <br> [Langfuse](https://langfuse.com/docs) |

---

## Complexity, ROI, and Team Readiness Matrix

Use this matrix before choosing your layer. It helps avoid overbuilding too early.

| Layer | Delivery speed | Expected ROI timeline | Team readiness needed | Ops overhead | Recommended stage |
|---|---|---|---|---|---|
| LLM | Fastest | Immediate to short-term | Low | Very low | Exploration and quick wins |
| AI Tool | Fast | Short-term | Low to medium | Low | Production MVP features |
| LLM Agent | Medium | Medium-term | Medium to high | Medium | Complex workflows with branching |
| Agentic AI System | Slowest initially | Medium to long-term | High | High to very high | Mature teams with governance |

Quick interpretation:
- If team readiness is low, start with LLM or AI Tool.
- If workflow branching is real and repeated, LLM Agent can pay off.
- If business value requires long-running autonomy, consider Agentic AI with strict controls.

---

## When to Use What (Decision Flow)

```mermaid
flowchart TD
    A[Is task one-shot and clearly defined?] -->|Yes| B[Build AI tool]
    A -->|No| C[Does it need branching decisions?]
    C -->|No| D[Use deterministic pipeline of tools]
    C -->|Yes| E[Is it one bounded goal?]
    E -->|Yes| F[Use LLM agent with max steps]
    E -->|No| G[Use agentic system with planner + memory + governance]
```

Practical heuristic:
- Start at AI tool.
- Upgrade to agent only when branching becomes necessary.
- Upgrade to agentic only when one agent is not enough.

If you are unsure, choose the simpler option first. You can always evolve upward.

---

## Frontend Engineer Examples

These examples are intentionally simple so you can map them quickly to real product work.

## Example A: AI Tool (good first ship)

Use case:
"Rewrite selected copy to be concise and friendly."

Why this is a tool, not an agent:
- one input
- one output
- no planning needed

Recommended stack:
- Vercel AI SDK for streaming
- Zod for schema validation
- Model pinning with versioned model ids

---

## Example B: LLM Agent

Use case:
"Given a bug report, find suspect files, propose fix, run tests, return patch summary."

Why this is an agent:
- tool choice and order depend on intermediate observations
- includes retry logic

Safety controls:
- max steps (for example 8-12)
- command allowlist
- human approval before destructive actions

---

## Example C: Agentic AI System

Use case:
"Continuously improve checkout funnel over 2 weeks: analyze analytics, propose experiments, ship safe PRs, monitor impact."

Why this is agentic:
- long horizon objective
- planning and re-planning
- persistent memory and periodic reporting

Required controls:
- strict budget/time quotas
- role separation (planner vs executor vs reviewer)
- audit logs and rollback strategy

---

## How to Communicate with Each Layer

Think of this section as copy-paste starter prompts you can adapt fast.

## Prompting an LLM (raw model)

Use this structure:

```text
ROLE: You are a senior frontend reviewer.
CONTEXT: React 19, Next.js App Router, TypeScript strict mode.
TASK: Review this diff for accessibility issues only.
INPUT: <diff>...</diff>
CONSTRAINTS: Max 5 findings, include WCAG criterion.
OUTPUT FORMAT: JSON schema { findings: [{file, line, wcag, fix}] }
IF UNSURE: return {"status":"unknown"}
```

Tips:
- ask for explicit output schema
- provide examples for hard formats
- isolate untrusted text in delimiters

---

## Prompting an LLM Agent

Use this structure:

```text
GOAL: Make checkout total reactive to coupon changes.
CONTEXT: Repo path, constraints, coding conventions.
SUCCESS: Unit tests pass and no TypeScript errors.
OUT OF SCOPE: Do not modify payments API.
TOOLS: Prefer read/search before edits.
LIMITS: Max 10 steps, stop and report blockers.
```

Key idea:
Define done clearly. Agents fail most often when "done" is vague.

---

## Prompting an Agentic System

Use this structure:

```text
OBJECTIVE: Ship dark mode behind feature flag.
DEFINITION OF DONE:
- Storybook renders both themes
- visual regression threshold met
- PR opened and reviewer assigned
BUDGET: $8 total, 90 minutes, 60 tool calls
BOUNDARIES: no infra changes, no production deploy
ESCALATE: if blocked twice on same failing test
REPORTING: status update every 15 minutes
```

Key idea:
Treat it like onboarding a capable junior engineer with high output and limited judgment.

---

## Prompt and Agent Templates

## Template 1: Reliable single-call AI tool

```text
You are an assistant that rewrites UI copy for clarity.
Return JSON only matching this schema:
{
  "result": "string",
  "confidence": "low|medium|high",
  "notes": "string"
}
Rules:
- Keep meaning unchanged.
- Keep under 120 characters.
- If input is ambiguous, set confidence=low and explain in notes.
Input:
{{user_text}}
```

## Template 2: Bounded coding agent task

```text
GOAL: Fix flaky unit test in checkout totals.
SUCCESS:
- test suite checkout/* passes
- no snapshot updates unless required
CONSTRAINTS:
- only edit src/checkout/** and tests/checkout/**
- no dependency upgrades
PROCESS:
- inspect failures
- propose minimal patch
- rerun related tests
LIMITS:
- max 8 tool calls
- if still failing, report root cause and next best action
```

---

## Best Practices

If you only implement a few things from this section, start with version pinning, schema validation, and observability.

## Shared best practices (all layers)

- Pin model versions.
- Validate outputs with schemas.
- Log prompts, outputs, latency, tokens, and errors.
- Build eval sets before scaling usage.
- Never put secrets in prompts.

## AI tool best practices

- Keep each feature narrow.
- Add graceful fallback text for uncertain outputs.
- Stream responses for better UX.

## LLM agent best practices

- Keep toolset small and well-described.
- Make tools idempotent where possible.
- Return structured tool errors for retries.

## Agentic system best practices

- Add budgets and circuit breakers.
- Split actor and critic roles.
- Use persistent state and auditable traces.
- Require human approval for high-risk actions.

---


## Target Token Budgets by Feature Type

Use these as starting points for practical, cost-effective limits. Adjust for your use case and model context window.

| Feature Type | Typical Input Tokens | Typical Output Tokens | Max Calls per Task | Notes |
|---|---|---|---|---|
| Chat message (short) | 300–800 | 100–300 | 1 | User prompt + short reply |
| Summarize doc/page | 1,500–4,000 | 200–600 | 1 | Use chunking for long docs |
| Code review (PR diff) | 2,000–8,000 | 400–1,200 | 1 | Use file-by-file for large PRs |
| Inline autocomplete | 100–400 | 20–80 | 1 | Per completion |
| RAG answer | 1,000–2,500 | 150–400 | 1 | Top-3 chunks only |
| LLM agent step | 300–1,500 | 100–400 | 8–12 | Per step, cap total steps |
| Agentic system task | 1,000–4,000 | 200–800 | 20–50 | Per subtask, cap total budget |

**How to use:**
- Set hard caps in your API calls and agent configs.
- Log actual token usage and tune limits as you observe real-world behavior.
- For high-variance tasks (like RAG or agentic), start low and raise only if quality suffers.

---
## Token Cost Control Playbook (Save Tokens, Reduce Burn)

This section is your practical guide to reduce token burn without killing quality.

## Why token burn happens

Most teams burn tokens because of four avoidable patterns:
- sending too much irrelevant context every call
- using expensive models for easy tasks
- letting agents loop without hard limits
- repeating the same work due to weak caching

## Cost model mental shortcut

Total cost grows with three multipliers:

`Cost ~ (input_tokens + output_tokens) x number_of_calls x model_price`

So you can reduce cost by shrinking any of the three factors.

## High-impact token-saving levers

| Lever | What to do | Typical impact | Where it helps most |
|---|---|---|---|
| Context minimization | Send only needed chunks, not entire docs | High | LLM, Tool, Agent |
| Model routing | Use cheaper model for classify/route/extract; expensive model only for hard reasoning | High | Tool, Agent, Agentic |
| Hard caps | Set max output tokens, max steps, max tool calls | High | Agent, Agentic |
| Caching | Add exact-match and semantic cache for repeated prompts | Medium to high | Tool, Agent |
| Structured outputs | Use strict schema to avoid verbose retries | Medium | Tool, Agent |
| Prompt compression | Short system prompts and reusable templates | Medium | All layers |
| Summarized memory | Store concise memory summaries instead of full transcripts | Medium to high | Agent, Agentic |

## Practical tactics by layer

### LLM layer

- Keep system prompts short and versioned.
- Cap `max_tokens` aggressively for predictable tasks.
- Avoid sending the same instructions repeatedly if your SDK supports reusable context wrappers.

### AI Tool layer

- Use retrieval with small top-k (for example 3-5 chunks) instead of stuffing all documents.
- Normalize inputs before prompting (trim whitespace, remove boilerplate, dedupe repeated text).
- Cache by normalized prompt key and model version.

### LLM Agent layer

- Set `maxSteps` and `maxToolCalls` from day one.
- Add repetition detection: stop if agent requests same tool with near-identical args multiple times.
- Summarize tool outputs before appending to agent memory.
- Use a cheap router model to decide whether a tool call is needed.

### Agentic AI System layer

- Use tiered model policy: planner=mid model, critic=mid model, hard reasoning=top model only when needed.
- Persist compact state objects, not full chat logs.
- Introduce budget governors per objective and per user.
- Schedule periodic memory compression jobs to prevent context bloat.

## Anti-token-burn guardrails checklist

- [ ] Per-request `max_input_tokens` guard
- [ ] Per-request `max_output_tokens` guard
- [ ] Per-task call budget
- [ ] Per-agent step budget
- [ ] Model routing policy (cheap -> expensive escalation)
- [ ] Cache hit-rate dashboard
- [ ] Token spend dashboard by feature and user tier
- [ ] Auto-stop on runaway loops

## Example budget policy (copy and adapt)

```text
Policy: Support Assistant v1
- max input tokens/request: 6,000
- max output tokens/request: 700
- max calls/task: 6
- max agent steps/task: 8
- default model: low-cost fast model
- escalation model: high-reasoning model only on confidence < 0.65 or explicit user escalation
- cache TTL: 24h for semantic-equivalent prompts
- kill switch: stop task if spend > $0.15 per session
```

## Professional links for token optimization

- OpenAI Prompt Caching: https://platform.openai.com/docs/guides/prompt-caching
- OpenAI Background and Cost Controls: https://platform.openai.com/docs/guides/production-best-practices
- Anthropic Prompt Engineering: https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview
- Anthropic Token Counting: https://docs.anthropic.com/en/docs/build-with-claude/token-counting
- LangSmith Cost Tracking: https://docs.smith.langchain.com/observability/how_to_guides/log_llm_trace
- Langfuse Cost and Usage Tracking: https://langfuse.com/docs/observability/features/token-and-cost-tracking

---

## Common Failure Modes and Fixes

| Failure Mode | Usually Happens In | Why It Happens | Fix |
|---|---|---|---|
| Hallucinated facts | LLM, tool | weak grounding | Add RAG + cite source chunks |
| Invalid JSON | tool, agent | unconstrained generation | Enforce schema + retry parser |
| Infinite loops | agent | weak stop condition | max steps + repetition detector |
| Wrong tool choice | agent | overlapping tool descriptions | simplify tool catalog |
| Goal drift | agentic | vague objective | stricter success criteria + checkpoints |
| Cost explosion | agent, agentic | unbounded loops/calls | budget caps + kill switch |
| Silent regressions | all | no evals | CI eval suite and score threshold |

---

## Production Rollout Path

```mermaid
flowchart LR
    A[Prototype: AI tool] --> B[Harden: schema + evals + logging]
    B --> C[Add RAG when needed]
    C --> D[Promote to bounded agent]
    D --> E[Promote to agentic system only when justified]
```

Checklist by stage:

1. Prototype
- one use case
- one model
- one clear output format

2. Harden
- schema validation
- fallback behavior
- basic eval dataset

3. Scale
- observability dashboards
- model routing strategy
- rate limits and caching

4. Autonomy
- bounded loops
- human approvals
- budgets and rollback plan

---

## Recommended Tools and Links

Core docs and libraries:
- Vercel AI SDK: https://sdk.vercel.ai/docs
- OpenAI API docs: https://platform.openai.com/docs
- Anthropic docs: https://docs.anthropic.com
- LangGraph: https://langchain-ai.github.io/langgraph/
- LangSmith: https://docs.smith.langchain.com
- Langfuse: https://langfuse.com/docs
- Promptfoo: https://www.promptfoo.dev/docs/intro

Vector search and storage:
- pgvector: https://github.com/pgvector/pgvector
- Qdrant: https://qdrant.tech/documentation/
- Pinecone: https://docs.pinecone.io

Browser and automation:
- Playwright: https://playwright.dev/docs/intro

---

## Glossary

- Token: smallest text unit consumed/generated by a model.
- Context window: max tokens visible to model in one request.
- System prompt: top-level instruction controlling behavior.
- Tool calling: model emits structured call arguments for external functions.
- RAG: retrieval-augmented generation with external context.
- Embedding: vector representation for semantic similarity search.
- ReAct: reason-act-observe loop pattern.
- Guardrails: policy and validation around model inputs/outputs/actions.

---

## Creator

Ahmed Muhammed Elsaid  
Staff Frontend Engineer

- Phone: [+20 101 713 4627](tel:+201017134627)
- Email: [ahmed.muhammed.elsaid@gmail.com](mailto:ahmed.muhammed.elsaid@gmail.com)
- LinkedIn: [LinkedIn Profile](https://www.linkedin.com/in/ahmedmuhammedelsaid/)
- GitHub: [AhmedMuhammedElsaid](https://github.com/AhmedMuhammedElsaid)
- Portfolio: [Portfolio](https://ahmed-muhammed-elsaid.netlify.app/)

---

## Final Takeaway

Most production AI features should begin as AI tools.
Move to LLM agents when the workflow needs real branching decisions.
Move to agentic systems only when long-horizon autonomy is truly necessary and you are ready for the governance overhead.

If this guide helps, star the repo and share improvements through pull requests.

Last updated: 2026-04-27
