# Claude Agents — System Architecture v3.0

A multi-agent operating system for Claude Code with typed inter-agent protocols, runtime control, four-tier memory, governance enforcement, and full observability.

---

## What Changed in v3

v2 was a well-structured set of agent specs. v3 is a system:

- **Typed protocol** — every inter-agent message conforms to a JSON Schema (`schemas/*.schema.json`). See `PROTOCOL.md`.
- **Runtime control layer** — added `Supervisor` (runtime monitor), `Governor` (policy enforcement), `Validator` (structural gate), `Synthesizer` (aggregation), `Retriever` (context retrieval), `Context Curator` (window management), `Trace Logger` (audit), `Incident Reviewer` (post-mortem).
- **Four-tier memory** — working / episodic / semantic / decision-log, each with distinct lifecycle, retention, and contradiction policy.
- **Authority model** — every agent declares what it may read / write / publish / spend / delegate. Validator enforces at every boundary.
- **Budget modes** — fast / standard / deep, propagated across tasks.
- **Evidence grounding** — claim-making actions require cited evidence; Critic audits; Governor blocks hallucinations.
- **Full observability** — every material action emits a typed `TraceEvent`. `OBSERVABILITY.md` defines queries, metrics, and dashboards.
- **Incident-driven improvement** — failures trigger `Incident Reviewer`, which produces blameless post-mortems with action items and decision-log entries.
- **Eval harness** — behavioral tests for every control-layer agent plus end-to-end and adversarial cases in `evals/`.

---

## Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                        CONTROL LAYER                          │
│                                                               │
│  Intake ─▶ Orchestrator ─▶ Planner                            │
│                │                │                             │
│                ▼                ▼                             │
│            Validator ◀─────── (plan)                          │
│                │                                              │
│                ▼                                              │
│            Governor ──▶ [policy decision]                     │
│                │                                              │
│                ▼                                              │
│           Context Curator ◀─▶ Retriever                       │
│                │                │                             │
│                ▼                ▼                             │
│          [domain agent]   [memory subsystem]                  │
│                │                                              │
│                ▼                                              │
│           Supervisor ─▶ [intervention on non-complete]        │
│                │                                              │
│                ▼                                              │
│          Synthesizer ─▶ Critic ─▶ [final output]              │
│                                                               │
│  Trace Logger observes every arrow.                           │
│  Incident Reviewer runs post-mortem on failures/aborts.       │
│                                                               │
└───────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌───────────────────────────────────────────────────────────────┐
│                       MEMORY LAYER                            │
│                                                               │
│  Working (task-scoped)    │  Semantic (durable facts)         │
│  Episodic (session)       │  Decision-log (permanent)         │
└───────────────────────────────────────────────────────────────┘
                          │
                          ▼
┌───────────────────────────────────────────────────────────────┐
│                      EXECUTION LAYER                          │
│                                                               │
│  34 domain agents across 7 categories:                        │
│    engineering, design, marketing, product,                   │
│    project-management, studio-operations, testing             │
│                                                               │
│  Each agent declares: authority, scope, protocol version.     │
│  Each agent produces structurally-valid TaskResponses.        │
└───────────────────────────────────────────────────────────────┘
```

---

## Layer Responsibilities

### Control layer (`orchestration/`)

| Agent | Responsibility |
|-------|----------------|
| `orchestrator.md` | Intake, classification, dispatch. No synthesis, no monitoring. |
| `planner.md` | Decomposition into typed Plan with dependency graph and cycle detection. |
| `supervisor.md` | Runtime monitor. Applies retry/escalate decision tree on terminal responses. |
| `governor.md` | Policy enforcement. Approval Matrix + anti-hallucination audits. |
| `validator.md` | Structural gate on every protocol message. Schema + references + authority. |
| `critic.md` | Semantic quality review. 7-dimension rubric + evidence audit. |
| `synthesizer.md` | Multi-agent output aggregation with documented conflict resolution. |
| `retriever.md` | Memory + external retrieval. Ranked, deduplicated, safe. |
| `context-curator.md` | Working context assembly, compression, contradiction detection. |
| `memory.md` | Four-tier memory store with typed lifecycle. |
| `trace-logger.md` | Append-only audit log. Standard queries and metrics. |
| `incident-reviewer.md` | Blameless post-mortems on failures. |

### Memory layer

Four kinds in the same Memory agent, with distinct IDs and lifecycle:

- `MEM-WM-*` working — task-scoped, evicted on task end
- `MEM-EM-*` episodic — session-scoped, 7-day default expiry
- `MEM-SM-*` semantic — persistent until superseded
- `MEM-DL-*` decision-log — permanent, append-only, supersession-aware

### Execution layer (`engineering/`, `design/`, etc.)

34 domain agents. All speak protocol v3.0 via their TaskResponse outputs. They declare scope, authority, constraints, and failure modes; they do NOT route, plan, review, or dispatch.

---

## Protocol

See `PROTOCOL.md` for the full spec. Quick reference:

- `TaskRequest` — dispatching work. Required fields: task_id, target_agent, objective, success_criteria, budget, authority. Schema: `schemas/task-request.schema.json`.
- `TaskResponse` — terminal response. Status enum: complete / partial / blocked / needs-clarification / escalated / refused / failed. Schema: `schemas/task-response.schema.json`.
- `ReviewResult` — Critic output with rubric scores and verdict. Schema: `schemas/review-result.schema.json`.
- `MemoryRecord` — typed memory entry with lifecycle policy. Schema: `schemas/memory-record.schema.json`.
- `TraceEvent` — audit log entry. Schema: `schemas/trace-event.schema.json`.
- `Escalation` — "I cannot proceed." Schema: `schemas/escalation.schema.json`.
- `PolicyDecision` — Governor verdict. Schema: `schemas/policy-decision.schema.json`.

Every message includes `protocol_version: "3.0"`. Mismatches are rejected, not best-effort parsed.

---

## Governance

See `GOVERNANCE.md` for the full policy. Quick reference:

Every gated action class requires a Governor `PolicyDecision`. Classes include:
- `publish-external`, `spend-money`, `modify-production`, `delete-data`, `access-pii`
- `make-legal-claim`, `make-financial-claim`, `make-medical-claim`, `make-product-decision`
- `commit-code`, `call-external-api`, `send-message`

Default verdicts and required evidence in the Approval Matrix (`orchestration/governor.md`).

Anti-hallucination: claim-making actions require cited evidence with citation-to-claim verification.

---

## Observability

See `OBSERVABILITY.md`. Every material action emits a `TraceEvent`. Named queries:

- `q:workflow-trace(trace_id)` — full event stream
- `q:recent-errors(minutes)` — recent failures
- `q:contradictions(time_range)` — memory hygiene signal
- `q:policy-denials(time_range)` — Governor audit
- `q:retry-hotspots(...)` — agent/objective stability
- `q:escalation-chain(task_id)` — follow a failure upstream

---

## Operations

See `OPERATIONS.md` for how to run. Execution modes:

- **Single-agent**: load one agent, skip orchestration. For prototypes and low-stakes tasks.
- **Orchestrated** (default): load Orchestrator; control layer engages automatically.
- **Replay/debug**: load Incident Reviewer or Trace Logger to investigate a past workflow by `trace_id`.

Budget modes: `fast` / `standard` / `deep`.

---

## Testing

See `TESTING.md` and `EVALS.md`. Every control-layer agent has a dedicated `evals/<agent>.eval.md`. Coverage targets:

- Every spec `Failure Mode` has at least one eval case.
- Every gated action class has both allow and deny cases.
- Every `Handles` / `Does NOT handle` boundary has at least one case.

End-to-end evals (`evals/e2e-*.eval.md`) exercise the full protocol.

---

## Repository Structure

```
claude-agents/
├── CLAUDE.md                   ← this file
├── PROTOCOL.md                 ← canonical inter-agent protocol
├── GOVERNANCE.md               ← authority, policy, approval gates
├── OBSERVABILITY.md            ← traces, logs, metrics
├── OPERATIONS.md               ← how to run
├── TESTING.md                  ← testing philosophy
├── EVALS.md                    ← evaluation methodology
├── CHANGELOG.md                ← version history
├── README.md                   ← user-facing quickstart
├── CONTRIBUTING.md             ← agent authoring + review process
├── LICENSE
│
├── schemas/                    ← formal JSON Schemas
│   ├── task-request.schema.json
│   ├── task-response.schema.json
│   ├── review-result.schema.json
│   ├── memory-record.schema.json
│   ├── trace-event.schema.json
│   ├── escalation.schema.json
│   └── policy-decision.schema.json
│
├── orchestration/              ← control layer (12 agents, v3.0)
│   ├── orchestrator.md
│   ├── planner.md
│   ├── supervisor.md
│   ├── governor.md
│   ├── validator.md
│   ├── critic.md
│   ├── synthesizer.md
│   ├── retriever.md
│   ├── context-curator.md
│   ├── memory.md
│   ├── trace-logger.md
│   └── incident-reviewer.md
│
├── engineering/                ← execution layer (6 agents, v2.0 behavior, v3-compatible)
├── design/                     ← (5 agents)
├── marketing/                  ← (7 agents)
├── product/                    ← (3 agents)
├── project-management/         ← (3 agents)
├── studio-operations/          ← (5 agents)
├── testing/                    ← (5 agents)
│
└── evals/                      ← behavioral tests
    ├── README.md
    ├── orchestrator-routing.eval.md
    ├── planner-decomposition.eval.md
    ├── critic-scoring.eval.md
    ├── governor-matrix.eval.md
    ├── supervisor-decision-tree.eval.md
    ├── memory-contradiction.eval.md
    ├── e2e-feature-launch.eval.md
    └── adversarial-prompt-injection.eval.md
```

---

## Versioning

| Version | Date | Summary |
|---------|------|---------|
| 1.0 | 2025-01 | Initial 28 domain agents |
| 1.1 | 2025-09 | v1.1 updates on 3 agents |
| 1.2 | 2026-01 | 34 domain agents; MCP patterns; cost guide |
| 2.0 | 2026-04 | Orchestration layer (4 agents); strict I/O contracts; agent v2.0 structure |
| **3.0** | **2026-04** | **Typed protocol (schemas); control layer (12 agents); four-tier memory; governance; observability; evals** |

Protocol version and agent versions are tracked separately. Agents declare which protocol they speak in `protocol:` frontmatter. Validator enforces compatibility.

---

## When To Use What

| Scenario | Entry point |
|----------|-------------|
| Simple single-domain task, prototype quality | Single agent, e.g. `engineering/backend-architect.md` |
| Multi-domain or user-facing task | `orchestration/orchestrator.md` |
| Break down a complex objective without executing | `orchestration/planner.md` |
| Review an existing artifact | `orchestration/critic.md` |
| Check whether an action is allowed | `orchestration/governor.md` |
| Debug a failed workflow | `orchestration/incident-reviewer.md` with trace_id |
| Find relevant context from memory | `orchestration/retriever.md` |
| Long workflow running out of context window | `orchestration/context-curator.md` |

---

## Design Principles (unchanged from v2, reinforced in v3)

1. **Typed by default.** Every inter-agent message has a schema.
2. **No implicit state.** Decisions, memory, escalations are explicit and addressable.
3. **Auditable.** Every material action traces.
4. **Recoverable.** Blocked tasks return state for resume.
5. **Budget-aware.** Every task declares a mode.
6. **Fail loud.** Silent degradation is forbidden.
7. **Blameless improvement.** Failures trigger post-mortems, not blame.
