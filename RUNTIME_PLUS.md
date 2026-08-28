# Sim Runtime+

Sim Runtime+ is a developer-focused extension of [Sim](https://github.com/simstudioai/sim) for building, debugging, replaying, and evaluating AI agents.

The project intentionally keeps Sim's existing visual workflow builder and execution stack, then adds runtime engineering capabilities that are useful when an agent moves from demo to production.

## Product Positioning

**Original Sim**

Build → Run → Deploy AI agents

**Sim Runtime+**

Build → Run → Observe → Replay → Evaluate → Optimize

## Core Features

### 1. Dynamic Tool Discovery

Instead of attaching every possible tool to an Agent block at design time, Runtime+ introduces a searchable tool registry.

Target flow:

```text
User Task
   ↓
Agent
   ↓
Tool Search
   ↓
Dynamic Tool Registry
   ↓
Top-K Relevant Tools
   ↓
Runtime Tool Snapshot
   ↓
LLM Tool Selection
```

Goals:

- Index local tools, integrations, and MCP tools.
- Search tools by semantic relevance and metadata.
- Inject only the most relevant tools into the model context.
- Record a tool snapshot/version for every execution step.
- Preserve permission and namespace boundaries.

### 2. Execution Time Travel / Replay

Runtime+ makes execution checkpoints directly inspectable and replayable.

Target flow:

```text
Step 1  Planner       ✓
Step 2  Search        ✓
Step 3  Analyze       ✓
Step 4  Report        ✗

Fork from Step 3
        ↓
Change model / prompt / tool config
        ↓
Replay downstream execution
```

Goals:

- Persist execution checkpoints that can be inspected from the UI.
- Fork a run from a previous checkpoint.
- Reuse completed upstream results when safe.
- Compare original and forked executions.
- Show state differences between checkpoints.

### 3. Agent Evaluation Lab

Runtime+ adds dataset-driven evaluation instead of relying only on one-off manual tests.

Target flow:

```text
Dataset
   ↓
Workflow Version
   ↓
Model / Prompt Variants
   ↓
Parallel Experiment Runs
   ↓
Evaluator
   ↓
Quality / Cost / Latency Comparison
```

Goals:

- Create reusable evaluation datasets.
- Run the same dataset against multiple workflow/model/prompt variants.
- Record latency, token usage, cost, tool success, and evaluator scores.
- Compare experiment results side by side.
- Promote failed production traces into regression cases later.

## MVP Scope

The first usable version focuses on three features only:

1. Dynamic Tool Discovery MVP
2. Checkpoint Replay / Fork MVP
3. Dataset Evaluation MVP

Out of scope for the first version:

- Full Langfuse replacement
- Full Promptfoo red-team suite
- Rewriting Sim's executor with LangGraph
- Replacing Sim's database or job system
- Building a second workflow editor

## Tech Stack

Runtime+ keeps Sim's native stack wherever possible:

- Next.js + React + TypeScript
- ReactFlow
- Tailwind CSS + shadcn/ui
- Zustand + TanStack Query
- PostgreSQL + Drizzle ORM
- Zod
- Socket.io
- Trigger.dev
- MCP
- Existing Sim executor / execution snapshots

Additional capabilities should be implemented as small extensions to this architecture rather than introducing a second backend stack.

## Engineering Principles

- **Upstream-friendly:** minimize unnecessary changes to Sim core files.
- **Execution-first:** runtime state and replay matter more than adding more node types.
- **Observable:** every important runtime decision should be inspectable.
- **Deterministic where possible:** store model/tool/workflow versions used by a run.
- **Safe replay:** never blindly repeat side-effecting tools.
- **Measurable:** new agent behavior should be validated through datasets and experiments.

## Development Branch

Initial foundation work is tracked on:

`feature/runtime-plus-foundation`

See `docs/runtime-plus/roadmap.md` for the implementation plan.
