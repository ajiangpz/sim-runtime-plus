# Sim Runtime+ Development Backlog

This file temporarily tracks work items while GitHub Issues are disabled for the repository.

## P0 — Foundation: map the Sim execution path

**Goal:** understand the existing runtime before changing it.

Tasks:

- Run the fork locally.
- Trace one Agent → Tool → Agent execution end to end.
- Locate Agent block configuration, tool resolution, MCP loading, logging, snapshots, background jobs, and realtime events.
- Create `docs/runtime-plus/architecture.md`.

Acceptance criteria:

- Exact files/functions for the execution path are documented.
- Runtime+ hook points are identified.
- No executor rewrite is introduced.

---

## P1 — Dynamic Tool Discovery MVP

**Goal:** retrieve relevant tools at runtime instead of pre-attaching every possible tool.

Tasks:

- Define a normalized `RuntimeToolDescriptor`.
- Build a searchable registry for local/integration/MCP tools.
- Implement keyword/full-text Top-K retrieval first.
- Add permission filtering.
- Create immutable runtime tool snapshots.
- Expose selected tool metadata in execution logs/UI.

Acceptance criteria:

- A demo Agent can discover and use a tool that was not manually attached as its final business tool.
- The execution trace shows the search query, candidates, selected tools, and snapshot version.

---

## P2 — Time Travel / Replay MVP

**Goal:** fork a run from an earlier checkpoint and replay downstream work safely.

Tasks:

- Audit existing execution snapshot contents.
- Define replay metadata and parent/fork relationships.
- Classify operations as PURE, IDEMPOTENT, or SIDE_EFFECT.
- Add a fork-from-checkpoint API.
- Add execution timeline UI and state diff.

Acceptance criteria:

- A failed execution can be forked from a previous checkpoint.
- Safe upstream results are reused.
- Side-effecting tools are not blindly executed twice.

---

## P3 — Agent Evaluation Lab MVP

**Goal:** evaluate workflow/model/prompt variants against reusable datasets.

Tasks:

- Add dataset and evaluation-case entities.
- Add experiment/variant/run entities.
- Execute dataset cases through the existing Sim runtime/job system.
- Record quality score, latency, tokens, cost, and tool metrics.
- Build a comparison UI with case-level drill-down.

Acceptance criteria:

- One dataset can run against at least two variants.
- Results can be compared by quality, latency, and cost.

---

## P4 — Integrated Demo

**Scenario:** Technical Research Agent

Demo flow:

1. User submits a research task.
2. Agent searches the Dynamic Tool Registry.
3. Agent selects GitHub/docs tools at runtime.
4. Run is inspected in the execution trace.
5. A checkpoint is forked with a different model or prompt.
6. Original and forked results are compared.
7. The task is added to an evaluation dataset.
8. Multiple variants are evaluated side by side.

This demo is the portfolio acceptance test for Runtime+ MVP.
