# Sim Runtime+ Roadmap

## Phase 0 — Baseline and Architecture Map

Goal: understand the current Sim execution path before modifying it.

Deliverables:

- Run the fork locally.
- Trace one Agent block execution end to end.
- Identify the code paths for:
  - Agent block configuration
  - Tool resolution
  - MCP tool loading
  - Execution logging
  - Execution snapshots
  - Background jobs
  - Realtime execution updates
- Write a small architecture map documenting extension points.

Acceptance criteria:

- A developer can point to the exact files/functions involved in one Agent → Tool → Agent execution.
- No Runtime+ behavior has been added yet.

---

## Phase 1 — Dynamic Tool Discovery MVP

Goal: allow an Agent to retrieve relevant tools from a larger registry instead of requiring every tool to be attached manually.

### Step 1: Tool metadata model

Define a normalized searchable representation:

```ts
interface RuntimeToolDescriptor {
  id: string
  namespace: string
  name: string
  description: string
  source: 'local' | 'integration' | 'mcp'
  serverId?: string
  inputSchema: unknown
  permissions?: string[]
  version?: string
}
```

### Step 2: Tool index

First implementation:

- keyword/full-text search
- metadata filtering
- Top-K results

Optional second implementation:

- pgvector semantic retrieval
- hybrid ranking

### Step 3: Runtime tool search

Add a runtime capability that can:

1. receive the current task/query
2. retrieve relevant tools
3. validate access permissions
4. create an immutable tool snapshot
5. expose the selected tools to the Agent call

### Step 4: Observability

Record:

- search query
- candidate tools
- selected tools
- snapshot/version
- latency

Acceptance criteria:

- An Agent can complete a demo task without manually attaching the final business tool beforehand.
- The UI can show which tools were dynamically selected and why they entered the runtime context.

---

## Phase 2 — Time Travel / Replay MVP

Goal: fork execution from a previous checkpoint and replay downstream work.

### Step 1: Checkpoint model audit

Determine what the existing Sim snapshot contains and what extra metadata Runtime+ needs:

- workflow version
- model config
- prompt/config version
- tool snapshot
- execution state
- completed side-effecting operations

### Step 2: Replay safety classification

Classify steps into categories such as:

- PURE / safe to rerun
- IDEMPOTENT / rerun with key
- SIDE_EFFECT / require reuse or explicit confirmation

### Step 3: Fork execution API

Target operation:

```text
executionId + checkpointId + overrides
                ↓
           forked execution
```

Overrides may include:

- model
- prompt/config
- selected tools
- workflow node config

### Step 4: Replay UI

Add an execution timeline with:

- checkpoint markers
- Fork From Here
- original vs forked run relation
- state diff

Acceptance criteria:

- A failed workflow can be forked from a previous checkpoint.
- Safe upstream results are reused.
- Side-effecting tool results are not duplicated blindly.

---

## Phase 3 — Agent Evaluation Lab MVP

Goal: test agent changes against datasets instead of relying on one-off manual runs.

### Core entities

```text
EvaluationDataset
EvaluationCase
Experiment
ExperimentVariant
ExperimentRun
EvaluationResult
```

### Step 1: Dataset CRUD

Each test case should support:

- input
- optional expected output
- optional expected tool usage
- tags / metadata

### Step 2: Experiment runner

Run one dataset against variants such as:

```text
Prompt v1 + Claude
Prompt v2 + Claude
Prompt v2 + GPT
```

Use the existing background job system for parallel execution.

### Step 3: Metrics

Record at minimum:

- success/failure
- evaluator score
- latency
- input/output tokens
- estimated cost
- tool-call count
- tool failure count

### Step 4: Comparison UI

Provide a side-by-side table and per-case drill-down.

Acceptance criteria:

- One dataset can be executed against at least two variants.
- The UI can identify which variant performs better by quality, latency, and cost.

---

## Phase 4 — Integration Demo

Build one end-to-end showcase.

Suggested scenario: **Technical Research Agent**

```text
User task
   ↓
Agent searches Tool Registry
   ↓
Dynamically selects GitHub / docs tools
   ↓
Runs research workflow
   ↓
Inspect execution trace
   ↓
Fork from a checkpoint with another model
   ↓
Compare results
   ↓
Add task to evaluation dataset
   ↓
Run model/prompt experiment
```

The demo should make all three Runtime+ capabilities visible in one workflow.

---

## V2 Candidates

Only after the three MVP capabilities work:

- Model router / provider fallback
- Smart long-term memory
- Git-native workflow review and promotion
- Production-trace → regression-dataset workflow
- Agent red-team / security evaluation
- Runtime cost budgets
- Automatic tool pruning based on historical performance
