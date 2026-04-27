# LLMs vs. AI Tools vs. LLM Agents vs. Agentic AI

Practical, engineer-first reference for understanding where LLMs, AI tools, LLM agents, and agentic AI differ in architecture, behavior, and production usage.

> Audience: Staff Frontend Engineer (8+ years)
> Goal: Build a precise technical mental model, pick the right layer for each problem, and communicate with AI systems effectively.

## Who This Is For

- Frontend and full-stack engineers designing AI features
- Tech leads choosing between tools, agents, and agentic systems
- Builders who want practical patterns, guardrails, and trade-offs

## How To Use This Reference

1. Start with Section 1 and Section 6 for the mental model and comparison table.
2. Use Section 9 (decision tree) to choose the simplest architecture that fits your use case.
3. Use Section 7 and Section 8 as a communication and prompting checklist during implementation.
4. Use Section 11 and Section 12 when moving from prototype to production.

## Table of Contents

- [1. The Mental Model (TL;DR)](#1-the-mental-model-tldr)
- [2. Layer 1 - The LLM (the engine)](#2-layer-1---the-llm-the-engine)
- [3. Layer 2 - AI Tools / AI Features](#3-layer-2---ai-tools--ai-features)
- [4. Layer 3 - LLM Agents](#4-layer-3---llm-agents)
- [5. Layer 4 - Agentic AI (systems)](#5-layer-4---agentic-ai-systems)
- [6. Side-by-Side Comparison](#6-side-by-side-comparison)
- [7. How to Communicate with Each (Prompting Playbook)](#7-how-to-communicate-with-each-prompting-playbook)
- [8. The "Right & Strong" Communication Checklist](#8-the-right--strong-communication-checklist)
- [9. Decision Tree - Which Layer Should I Build?](#9-decision-tree---which-layer-should-i-build)
- [10. Frontend-Engineer-Specific Stack Recommendations](#10-frontend-engineer-specific-stack-recommendations)
- [11. Common Pitfalls (and Fixes)](#11-common-pitfalls-and-fixes)
- [12. A 5-Step Path to Production-Grade AI Features](#12-a-5-step-path-to-production-grade-ai-features)
- [13. Glossary (quick reference)](#13-glossary-quick-reference)

---

## 1. The Mental Model (TL;DR)

Think of it as a **stack of capability**, each layer wrapping the one below it:

```
┌─────────────────────────────────────────────────────────┐
│  4. AGENTIC AI SYSTEM                                   │
│     Multi-agent, goal-driven, planning + memory + tools │
│     (autonomy, self-correction, long horizon)           │
│  ┌───────────────────────────────────────────────────┐  │
│  │  3. LLM AGENT                                     │  │
│  │     LLM + tool-use loop + scratchpad + policy     │  │
│  │     (ReAct / Plan-Execute / function calling)     │  │
│  │  ┌─────────────────────────────────────────────┐  │  │
│  │  │  2. AI TOOL  (a.k.a. AI feature)            │  │  │
│  │  │     Single-purpose call to a model          │  │  │
│  │  │     (summarize, classify, embed, generate)  │  │  │
│  │  │  ┌───────────────────────────────────────┐  │  │  │
│  │  │  │  1. LLM (the raw model)               │  │  │  │
│  │  │  │     Stateless next-token predictor    │  │  │  │
│  │  │  │     (GPT-4o, Claude, Llama, Gemini)   │  │  │  │
│  │  │  └───────────────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

| Layer | What it is | State | Decides next step? | Example |
|---|---|---|---|---|
| **LLM** | A neural network that predicts tokens | Stateless | No | `gpt-4o`, `claude-sonnet-4`, `llama-3.1-70b` |
| **AI Tool** | A wrapped LLM call doing one job | Stateless per call | No | "Summarize this PR", Grammarly, GitHub Copilot inline completion |
| **LLM Agent** | LLM in a loop that calls tools | Short-term (scratchpad) | Yes — within one task | Cursor agent, Copilot Chat agent mode, a LangChain ReAct agent |
| **Agentic AI** | A *system* of agents with planning, memory, autonomy | Long-term (vector DB, episodic memory) | Yes — across many tasks | Devin, AutoGPT, multi-agent CrewAI / LangGraph systems, Manus |

---

## 2. Layer 1 — The LLM (the engine)

### What it really is
A **transformer-based, autoregressive next-token predictor**. Given a sequence of tokens, it outputs a probability distribution over the next token. That's it. Everything else (chat, reasoning, tool use) is *scaffolding* on top.

### Technical properties
- **Stateless**: each request is independent. Memory = whatever you put in the context window.
- **Context window**: the "RAM" (e.g., 200k tokens for Claude, 1M+ for Gemini). Bigger ≠ better recall — see "lost in the middle" effect.
- **Inference knobs**:
  - `temperature` (0 = deterministic-ish, 1+ = creative)
  - `top_p` / `top_k` (nucleus sampling)
  - `max_tokens`, `stop`, `seed`, `logit_bias`
- **No I/O by default**: cannot browse, run code, or call APIs. It only emits text.

### When to use the raw model
- You want full control of the prompt and the response handling.
- You're building the layers above (tools, agents).

### Frontend analogy
The LLM is like a **pure function**: `(prompt) => string`. Stateless, deterministic given the same seed/temp, no side effects.

---

## 3. Layer 2 — AI Tools / AI Features

### Definition
A **single, bounded, deterministic-in-purpose** use of an LLM. One input → one output. No autonomy, no decision-making about *what* to do next.

### Examples
- "Summarize this article" button
- Notion AI rewrite
- Inline Copilot autocomplete
- Semantic search (embeddings + cosine similarity)
- Image alt-text generator
- A `/translate` API endpoint backed by GPT
- Sentiment classifier in a support inbox

### Architecture
```
User input ──► Prompt template ──► LLM call ──► Post-process ──► UI
                    ▲
              (system prompt,
               few-shot examples,
               RAG context)
```

### Technical patterns you'll use
- **Prompt templates** (Jinja-like, or libs: LangChain PromptTemplate, Vercel AI SDK).
- **RAG (Retrieval-Augmented Generation)** — fetch relevant docs from a vector DB (Pinecone, Qdrant, pgvector), inject into prompt.
- **Structured output** — `response_format: json_schema`, Zod schemas, function calling for shape.
- **Streaming** — SSE / WebSocket; on the frontend use the Vercel AI SDK `useChat` / `useCompletion`.
- **Caching** — semantic cache (embedding-similar prompts) or exact-match cache.

### Best practices
1. **One job per tool.** Don't make a "do everything" prompt.
2. **Validate the output.** Always parse with a schema (Zod / Pydantic). Retry on parse failure.
3. **Give it an escape hatch.** "If you don't know, return `{ status: 'unknown' }`." Prevents hallucination.
4. **Pin the model + version.** `gpt-4o-2024-08-06`, not `gpt-4o`. Behavior drifts.
5. **Measure**: log prompt, output, latency, tokens, cost. Build evals (golden set + LLM-as-judge).
6. **Frontend UX**: stream tokens, show a stop button, render markdown safely (DOMPurify), handle partial JSON gracefully.

### Frontend analogy
An AI tool is a **React component with a single responsibility** — like `<Summarize text={...} />`. Predictable props in, predictable JSX out.

---

## 4. Layer 3 — LLM Agents

### Definition
An LLM running **in a loop**, where on each turn it can either:
1. Produce a final answer, or
2. Call a **tool** (function), observe the result, and loop again.

This is the **ReAct** pattern (Reason + Act). The LLM becomes the *controller* that decides the next step.

### The core loop (pseudocode)
```ts
while (!done) {
  const response = await llm.chat({
    messages,
    tools: [searchWeb, readFile, runTests, editFile],
  });

  if (response.tool_calls) {
    for (const call of response.tool_calls) {
      const result = await executeTool(call);
      messages.push({ role: "tool", content: result });
    }
  } else {
    done = true;
    return response.content;
  }
}
```

### Key concepts
- **Tool / Function calling**: a JSON schema describes each tool. The model emits a structured `tool_call` instead of prose.
- **Scratchpad / working memory**: the running message list — the agent's short-term memory.
- **System prompt = the agent's "constitution"**: role, allowed tools, output format, refusal rules.
- **Stop conditions**: max iterations, max tokens, max cost, explicit "DONE" signal.
- **Guardrails**: validation layer between model and tool execution (auth checks, rate limits, dangerous-action confirmations).

### Common agent architectures
| Pattern | How it works | Use it for |
|---|---|---|
| **ReAct** | Thought → Action → Observation, repeat | General-purpose, simple |
| **Plan-and-Execute** | Make full plan first, then execute steps | Multi-step coding, research |
| **Reflexion** | Agent critiques its own output and retries | Quality-sensitive tasks |
| **Tree-of-Thoughts** | Explore multiple branches, score, pick best | Hard reasoning problems |

### Real examples
- **Cursor / Copilot agent mode**: tools = `read_file`, `edit_file`, `run_terminal`, `grep`. LLM loops until your task is done.
- **Perplexity**: tools = `search`, `fetch_url`, `summarize`.
- A **frontend coding agent** with tools: `readComponent`, `runStorybook`, `runVitest`, `applyPatch`.

### Best practices
1. **Few, sharp tools beat many fuzzy ones.** 5 well-named tools > 30 overlapping ones.
2. **Tool descriptions are prompts.** The model picks tools based on the description — write them like API docs.
3. **Always cap the loop** (`maxSteps: 10`). Runaway agents = runaway bills.
4. **Make tools idempotent** when possible. Agents retry.
5. **Return structured tool errors** the model can recover from: `{ error: "FileNotFound", hint: "Try search_files first" }`.
6. **Human-in-the-loop for destructive actions**: file delete, DB write, `git push`, payments.
7. **Observability is non-negotiable**: LangSmith, Langfuse, Helicone, or roll your own trace viewer.

### Frontend analogy
An LLM agent is like a **state machine driven by an LLM** instead of explicit transitions. The LLM is the reducer; tools are the side effects; the message list is the state.

---

## 5. Layer 4 — Agentic AI (systems)

### Definition
A **system** (often multi-agent) that exhibits **autonomy, planning, persistent memory, and goal pursuit over long horizons**. It doesn't just complete a task — it decides *which* tasks to do, in what order, and adapts as the world changes.

The shift: an LLM agent does *what you asked*. An agentic system pursues *what you want*.

### What makes a system "agentic"
| Property | Description |
|---|---|
| **Goal-orientation** | Given a high-level objective, derives sub-goals |
| **Planning** | Decomposes into a DAG of tasks, re-plans on failure |
| **Long-term memory** | Vector store + episodic memory across sessions |
| **Multi-agent collaboration** | Specialized agents (planner, coder, reviewer, researcher) |
| **Self-correction** | Critic loops, evals, retries with different strategies |
| **Environment interaction** | Browsers, file systems, APIs, other agents |
| **Persistence** | Survives restarts; resumes interrupted work |

### Real examples
- **Devin / Cognition** — autonomous SWE: plans, codes, tests, debugs.
- **Manus** — general computer-use agent.
- **AutoGPT / BabyAGI** — early prototypes of goal-driven agents.
- **Multi-agent frameworks**: LangGraph, CrewAI, AutoGen, OpenAI Swarm.
- An internal **"frontend release agent"** that: reads Jira → plans changes → opens PRs → runs Playwright → posts a Slack summary → waits for review → merges.

### Architecture (typical)
```
                ┌──────────────┐
                │  Orchestrator│  ← planner / router
                └──────┬───────┘
         ┌────────────┼────────────┐
         ▼            ▼            ▼
   ┌─────────┐  ┌─────────┐  ┌─────────┐
   │ Researcher│ │  Coder  │ │ Reviewer│   ← specialized agents
   └────┬─────┘  └────┬────┘  └────┬────┘
        │             │            │
        └──────┬──────┴────────────┘
               ▼
      ┌────────────────┐
      │ Shared memory  │  ← vector DB + structured store
      │ + tool registry│
      └────────────────┘
```

### Best practices
1. **Start non-agentic.** Use a deterministic workflow (LangGraph DAG, Temporal, n8n) and only let the LLM decide where it must.
2. **Bound autonomy explicitly**: budget (USD), wall-clock, max tool calls, allowed domains.
3. **Sandbox everything** — Docker, Firecracker, ephemeral VMs. Never let an agent run shell on your laptop unsupervised.
4. **Persist state** (Postgres, Redis) so you can pause/resume/audit.
5. **Critic + actor split** — one agent does, another reviews. Big quality jump.
6. **Evals as CI** — run your agent against a fixed task suite on every prompt/model change.
7. **Cost & safety circuit breakers** — auto-kill on anomaly.

### Frontend analogy
An agentic system is like a **micro-frontend architecture** — multiple specialized apps (agents), an orchestrator (shell), a shared store (memory), and contracts (tool schemas) between them.

---

## 6. Side-by-Side Comparison

| Dimension | LLM | AI Tool | LLM Agent | Agentic AI |
|---|---|---|---|---|
| **Autonomy** | None | None | Bounded (one task) | High (many tasks) |
| **Memory** | Context window only | Per-call | Scratchpad (turn-level) | Long-term (vector + episodic) |
| **Tools** | None | Maybe one (RAG) | Several, dynamically chosen | Many, across agents |
| **Loop** | Single shot | Single shot | Yes (ReAct) | Yes + planner + critic |
| **Determinism** | Tunable | High | Medium | Low |
| **Latency** | ~1s | 1–5s | 10s–minutes | minutes–hours |
| **Cost / task** | $ | $ | $$ | $$$$ |
| **Failure mode** | Hallucination | Bad output | Loops, wrong tool | Wanders, burns budget |
| **Best for** | Building blocks | Embedded features | Coding, research, support | Complex workflows, ops |
| **Frontend example** | OpenAI SDK call | "Improve writing" button | Cursor agent fixing a bug | Auto-release pipeline |

---

## 7. How to Communicate with Each (Prompting Playbook)

### 7.1 Talking to a raw LLM
**Goal:** precise output, no surprises.

Structure every prompt with these blocks:
```
[ROLE]      You are a senior TypeScript reviewer.
[CONTEXT]   The code is React 19 + Next.js 15 App Router.
[TASK]      Review the diff below for accessibility issues.
[INPUT]     <diff>...</diff>
[CONSTRAINTS] Only flag a11y. Max 5 issues. Cite WCAG.
[OUTPUT]    Return JSON: { issues: [{ line, wcag, fix }] }
```

Rules:
- **Be specific about format.** "Return JSON matching this schema" beats "return JSON".
- **Show, don't tell.** Few-shot examples > adjectives.
- **Negative constraints work.** "Do NOT include explanations."
- **Lower temperature** (0–0.3) for code, extraction, classification. Higher (0.7+) for ideation.
- **Use delimiters** (XML tags, triple backticks) to separate instructions from data — defends against prompt injection.

### 7.2 Talking to an AI tool / feature
You usually don't — the developer does. As a *user*, give it the **minimum sufficient context**. As a *builder*:
- Hide the prompt from the user; expose a clean affordance ("Summarize", "Fix grammar").
- Pre-fill context the user can't (selection, file, locale, theme).
- Always offer **undo** and **show the source** (for RAG, cite chunks).

### 7.3 Talking to an LLM agent
**Goal:** clear objective + clear done condition.

Template:
```
GOAL:        <one sentence outcome>
CONTEXT:     <repo, files, constraints, conventions>
SUCCESS:     <how I'll know it's done — tests pass, screenshot matches, etc.>
OUT OF SCOPE:<things NOT to touch>
TOOLS HINT:  <prefer read_file before grep; run tests after each edit>
```

Rules:
- **State the *outcome*, not the steps.** "Make the cart total reactive" beats "edit useCart.ts line 42".
- **Define done** explicitly — agents stop early or loop forever without it.
- **Constrain the blast radius**: "Only touch files under `src/checkout/**`."
- **Ask for a plan first** on big tasks. Approve, then let it execute.
- **Iterate via diffs**, not whole rewrites.

### 7.4 Talking to an agentic system
**Goal:** specify intent, budget, and guardrails — then get out of the way.

Template:
```
OBJECTIVE:    Ship the dark-mode feature behind a flag.
DEFINITION OF DONE:
  - All Storybook stories render in both themes
  - Playwright visual diff < 0.1
  - PR opened, reviewer assigned
BUDGET:       $5, 60 min, 50 tool calls
BOUNDARIES:   Don't touch /infra, /payments. No prod deploys.
ESCALATE IF:  Any failing test you can't fix in 2 attempts
REPORT:       Slack #frontend-bot every 10 min
```

Rules:
- Treat it like onboarding a **junior engineer with infinite energy and zero judgment**.
- Make checkpoints (PR drafts, status updates) so you can intervene.
- Always have a **kill switch**.

---

## 8. The "Right & Strong" Communication Checklist

Use this every time, regardless of layer:

- [ ] **Role** assigned (who is the model being?)
- [ ] **Goal** stated as an outcome
- [ ] **Context** provided (and only the relevant context)
- [ ] **Constraints** listed (must / must not)
- [ ] **Format** specified (schema, length, tone)
- [ ] **Examples** included for non-trivial output shapes
- [ ] **Done condition** defined (especially for agents)
- [ ] **Escape hatch** ("if unsure, say X")
- [ ] **Safety**: untrusted input wrapped in delimiters; no secrets in prompt
- [ ] **Eval**: how will you measure if the output is good?

---

## 9. Decision Tree — Which Layer Should I Build?

```
Is the task one-shot and well-defined?
├── YES ──► AI Tool  (prompt + schema + RAG if needed)
└── NO
    │
    Does it need to choose between multiple actions?
    ├── NO ──► Chain of AI Tools (LangChain LCEL, Vercel AI SDK pipeline)
    └── YES
        │
        Is the goal a single bounded task?
        ├── YES ──► LLM Agent (ReAct, function calling, capped loop)
        └── NO ──► Agentic System (multi-agent, planner, persistent memory)
```

**Rule of thumb:** *Always pick the simplest layer that solves the problem.* Agents and agentic systems are powerful but expensive, slow, and harder to debug. Most "AI features" you'll ship as a frontend lead are Layer 2.

---

## 10. Frontend-Engineer-Specific Stack Recommendations

| Need | Library |
|---|---|
| Chat UI + streaming | **Vercel AI SDK** (`ai`, `@ai-sdk/react`) |
| Structured output | `zod` + `generateObject` (AI SDK) or `instructor` |
| Tool calling | AI SDK `tool()`, OpenAI/Anthropic SDKs |
| Agent orchestration | **LangGraph** (TS), Mastra, Inngest Agent Kit |
| Multi-agent | CrewAI (Py), AutoGen, LangGraph |
| RAG | LlamaIndex.TS, LangChain.js, Vercel AI SDK + pgvector |
| Vector DB | pgvector, Qdrant, Pinecone, Turbopuffer |
| Evals | Promptfoo, Braintrust, Langfuse |
| Observability | Langfuse, LangSmith, Helicone |
| Local dev models | Ollama + `ai-sdk/ollama` |
| Browser-in-agent | Playwright, Browserbase, Stagehand |

---

## 11. Common Pitfalls (and Fixes)

| Pitfall | Fix |
|---|---|
| Model hallucinates facts | RAG + cite sources + "say 'I don't know'" |
| JSON parse fails randomly | Use `response_format: json_schema` or Zod + retry |
| Agent loops forever | Hard `maxSteps`, cost cap, repetition detector |
| Prompt injection from user input | Wrap user data in tags, instruct model to ignore instructions inside |
| Latency feels slow | Stream, show skeletons, parallelize tool calls, smaller model for routing |
| Costs explode | Per-user rate limit, semantic cache, route easy queries to cheap model |
| Behavior changes overnight | Pin model version, run nightly evals |
| Agent does the wrong thing | Add a critic agent or human approval step |
| RAG returns junk | Re-rank (Cohere Rerank), hybrid search (BM25 + vector), better chunking |
| Untestable prompts | Golden dataset + LLM-as-judge in CI |

---

## 12. A 5-Step Path to Production-Grade AI Features

1. **Prototype with a tool** — one prompt, one model, one screen. Hard-code context.
2. **Add structure & evals** — Zod schema, golden dataset of 20–50 cases, LLM-as-judge scoring.
3. **Add RAG** when answers need fresh/private knowledge. Measure retrieval recall separately from generation quality.
4. **Promote to agent** only when the task genuinely needs branching/tool-use. Cap iterations, add tracing.
5. **Go agentic** only when one agent can't span the workflow. Add planner, critic, persistent memory, sandboxing, budgets.

---

## 13. Glossary (quick reference)

- **Token**: ~4 chars / ~0.75 word. Billing unit.
- **Context window**: max tokens the model sees per request.
- **System prompt**: instructions that frame the model's behavior.
- **Function/Tool calling**: model emits structured JSON to invoke a function.
- **RAG**: retrieve relevant docs, stuff into prompt.
- **Embedding**: vector representation of text for semantic search.
- **ReAct**: Reasoning + Acting loop pattern.
- **Scratchpad**: the agent's working message history.
- **Eval**: automated quality test for model output.
- **Guardrails**: pre/post checks around model I/O.
- **MCP (Model Context Protocol)**: standard for exposing tools/data to LLMs (Anthropic-led, now widely adopted).
- **Hallucination**: confident but false output.
- **Temperature**: sampling randomness knob.
- **Few-shot**: examples in the prompt to teach format/style.

---

*Last updated: 2026-04-27*
