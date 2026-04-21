# Claude Agents — System Architecture v4.0

A multi-agent **operating system** for Claude Code with formal task lifecycle, typed protocols, capability security, evidence provenance, failure taxonomy, concurrency scheduling, compensation (saga) semantics, runtime control, four-tier memory, and measurable evaluation.

---

## What Changed in v4 (vs v3)

v3 was a typed protocol with control-layer agents. v4 makes the system **enforceable** and **operationally rigorous**:

- **Formal task state machine** — `LIFECYCLE.md` defines 17 states with enforced transitions, invariants, and timeouts.
- **Execution semantics** — `EXECUTION.md` formalizes handoff preconditions, completeness gates, idempotency tiers (I-tier vs E-tier), retry decision matrix, and compensation model.
- **Capability security model** — `CAPABILITIES.md` + `schemas/capability.schema.json` replace prose `authority` blocks with typed, machine-checkable grants. Least-privilege by default, non-transitive delegation with time-bounded tokens.
- **Provenance and evidence lineage** — `PROVENANCE.md` + `schemas/provenance.schema.json` require every claim to have a DAG of cited evidence, with confidence decay and supersession.
- **Failure taxonomy** — `FAILURES.md` + `schemas/failure.schema.json` classifies every failure mode, detection mechanism, and recovery path. 40+ typed failure types.
- **Scheduling / concurrency** — `SCHEDULING.md` + `orchestration/scheduler.md` handle priority queues, fan-out/in, deadlock detection, duplicate suppression, priority donation, starvation guards, quorum fan-in.
- **Compensation / saga** — `orchestration/compensator.md` + `schemas/compensation.schema.json` orchestrate rollback/forward-fix for E-tier effects; saga validity checked at plan time.
- **Performance economics** — `ECONOMICS.md` makes `fast / standard / deep / critical` modes enforceable, with cost caps, model selection by mode, stopping criteria.
- **Migration guide** — `MIGRATION.md` covers v3→v4 with mixed-version handling.
- **V4 domain agent contract** — 7 high-stakes domain agents upgraded (Backend Architect, AI Engineer, Legal Compliance, Analytics Reporter, Growth Hacker, Feedback Synthesizer, Support Responder) with Decision Policy, Confidence Model, Evidence Requirements, Escalation Triggers, Anti-Patterns.
- **Expanded eval harness** — lifecycle invariants, failure injection, capability enforcement, scheduling correctness, cost-quality tradeoff, provenance integrity, compensation saga, regression baseline.

---

## Layered Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                            INTAKE                                       │
│                    user → Orchestrator                                  │
└─────────────────────────────────────────────────────────────────────────┘
                                ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                         CONTROL LAYER (14 agents)                       │
│                                                                         │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────┐          │
│   │ Orchestrator │  ←→  │   Planner    │  ←→  │  Validator   │          │
│   │   (intake)   │      │ (decompose)  │      │ (structural) │          │
│   └──────────────┘      └──────────────┘      └──────────────┘          │
│          ↓                    ↓                       ↓                 │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────┐          │
│   │   Governor   │      │  Scheduler   │      │  Supervisor  │          │
│   │   (policy)   │      │(concurrency) │      │  (runtime)   │          │
│   └──────────────┘      └──────────────┘      └──────────────┘          │
│          ↓                    ↓                       ↓                 │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────┐          │
│   │    Critic    │      │ Synthesizer  │      │ Compensator  │          │
│   │  (quality)   │      │ (aggregate)  │      │  (rollback)  │          │
│   └──────────────┘      └──────────────┘      └──────────────┘          │
│          ↓                    ↓                       ↓                 │
│   ┌──────────────┐      ┌──────────────┐      ┌──────────────┐          │
│   │  Retriever   │      │ Ctx Curator  │      │    Memory    │          │
│   │  (search)    │      │  (window)    │      │ (4-tier +    │          │
│   │              │      │              │      │  provenance) │          │
│   └──────────────┘      └──────────────┘      └──────────────┘          │
│          ↓                    ↓                       ↓                 │
│   ┌──────────────┐      ┌──────────────┐                                 │
│   │ Trace Logger │      │   Incident   │                                 │
│   │ (audit log)  │      │   Reviewer   │                                 │
│   │              │      │(post-mortem) │                                 │
│   └──────────────┘      └──────────────┘                                 │
└─────────────────────────────────────────────────────────────────────────┘
                                ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                       EXECUTION LAYER (34 agents)                       │
│                                                                         │
│   7 categories: engineering, design, marketing, product,                │
│                project-management, studio-operations, testing           │
│                                                                         │
│   v4 exemplars (7 upgraded): Backend Architect, AI Engineer,            │
│     Legal Compliance Checker, Analytics Reporter, Growth Hacker,        │
│     Feedback Synthesizer, Support Responder                             │
│                                                                         │
│   Each domain agent declares: capabilities, decision policy,            │
│     confidence model, evidence requirements, escalation triggers,       │
│     anti-patterns, compensation.                                        │
└─────────────────────────────────────────────────────────────────────────┘
                                ↓
┌─────────────────────────────────────────────────────────────────────────┐
│                   MEMORY LAYER (4 typed stores)                         │
│                                                                         │
│   MEM-WM-* working       MEM-SM-* semantic                              │
│   MEM-EM-* episodic      MEM-DL-* decision-log (append-only, hash chain)│
│                                                                         │
│   Every record has provenance + freshness + contradiction checks.       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Control-Layer Agents

| Agent | Role |
|-------|------|
| `orchestrator.md` | Intake, classification, dispatch (to Scheduler). No synthesis, no monitoring. |
| `planner.md` | Decomposition into typed Plan (schemas/plan.schema.json). Cycle detection, budget allocation, saga validity. |
| `validator.md` | Structural gate on every protocol message. Schemas + references + capabilities + budget. |
| `governor.md` | Policy enforcement. Machine-readable capability matrix + anti-hallucination audit. |
| `scheduler.md` | **v4 new**. Priority queues, fan-out/in, deadlock, starvation, duplicate suppression. |
| `supervisor.md` | Runtime monitor. Applies FAILURES.md taxonomy to recovery paths. |
| `critic.md` | Semantic quality review with evidence audit. 7-dimension rubric. |
| `synthesizer.md` | Multi-agent aggregation with documented Authority Order. |
| `compensator.md` | **v4 new**. Saga compensation: reverse LIFO, forward-fix, documented-only. |
| `retriever.md` | Ranked, deduplicated, safe retrieval with confidence decay. |
| `context-curator.md` | Working context assembly, compression, contradiction detection. |
| `memory.md` | Four-tier memory. Provenance records, supersession, hash-chained decision-log. |
| `trace-logger.md` | Append-only audit log with standard queries and metrics. |
| `incident-reviewer.md` | Blameless post-mortems with action items to decision-log. |

---

## Protocol

See `PROTOCOL.md` for the canonical spec. V4 adds:
- `LIFECYCLE.md` — state machine (schemas/task-lifecycle.schema.json)
- `EXECUTION.md` — handoff, completion, idempotency, retry, rollback semantics
- `CAPABILITIES.md` — typed capability model (schemas/capability.schema.json)
- `PROVENANCE.md` — evidence lineage (schemas/provenance.schema.json)
- `FAILURES.md` — failure taxonomy (schemas/failure.schema.json)
- `SCHEDULING.md` — concurrency rules
- `ECONOMICS.md` — mode-gated performance budgets

Every inter-agent message is typed. Every state transition is traced. Every claim has provenance.

---

## Schemas

```
schemas/
├── task-request.schema.json          ← v3, extended for v4
├── task-response.schema.json         ← v3, extended for v4
├── review-result.schema.json         ← v3
├── memory-record.schema.json         ← v3
├── trace-event.schema.json           ← v3, extended
├── escalation.schema.json            ← v3
├── policy-decision.schema.json       ← v3
├── capability.schema.json            ← v4 new
├── provenance.schema.json            ← v4 new
├── failure.schema.json               ← v4 new
├── task-lifecycle.schema.json        ← v4 new
├── plan.schema.json                  ← v4 new (formerly embedded in Planner)
└── compensation.schema.json          ← v4 new
```

---

## Repository Structure

```
claude-agents/
├── README.md                         ← user-facing quickstart
├── CLAUDE.md                         ← this file
├── PROTOCOL.md                       ← inter-agent protocol
├── LIFECYCLE.md                      ← task state machine ★ v4
├── EXECUTION.md                      ← execution semantics ★ v4
├── CAPABILITIES.md                   ← capability security model ★ v4
├── PROVENANCE.md                     ← evidence lineage ★ v4
├── FAILURES.md                       ← failure taxonomy ★ v4
├── SCHEDULING.md                     ← concurrency model ★ v4
├── ECONOMICS.md                      ← performance economics ★ v4
├── GOVERNANCE.md                     ← authority, policy, approval gates
├── OBSERVABILITY.md                  ← traces, logs, metrics
├── OPERATIONS.md                     ← how to run
├── MIGRATION.md                      ← v3→v4 migration ★ v4
├── TESTING.md                        ← testing philosophy
├── EVALS.md                          ← evaluation methodology
├── CHANGELOG.md                      ← version history
├── CONTRIBUTING.md                   ← agent authoring process
├── LICENSE
│
├── schemas/                          ← 13 JSON Schemas
├── orchestration/                    ← 14 control-layer agents
├── engineering/                      ← 6 domain agents (2 upgraded to v4)
├── design/                           ← 5 domain agents
├── marketing/                        ← 7 domain agents (1 upgraded to v4)
├── product/                          ← 3 domain agents (1 upgraded to v4)
├── project-management/               ← 3 domain agents
├── studio-operations/                ← 5 domain agents (3 upgraded to v4)
├── testing/                          ← 5 domain agents
│
└── evals/                            ← behavioral tests (15 eval files)
    ├── README.md
    ├── orchestrator-routing.eval.md
    ├── planner-decomposition.eval.md
    ├── critic-scoring.eval.md
    ├── governor-matrix.eval.md
    ├── supervisor-decision-tree.eval.md
    ├── memory-contradiction.eval.md
    ├── e2e-feature-launch.eval.md
    ├── adversarial-prompt-injection.eval.md
    ├── lifecycle-invariants.eval.md          ★ v4
    ├── failure-injection.eval.md             ★ v4
    ├── capability-enforcement.eval.md        ★ v4
    ├── scheduling-concurrency.eval.md        ★ v4
    ├── cost-quality-tradeoff.eval.md         ★ v4
    ├── provenance-integrity.eval.md          ★ v4
    ├── compensation-saga.eval.md             ★ v4
    └── regression-baseline.eval.md           ★ v4
```

---

## Versioning

| Version | Date | Summary |
|---------|------|---------|
| 1.0 | 2025-01 | 28 initial domain agents |
| 2.0 | 2026-04 | Orchestration layer (4); strict I/O contracts |
| 3.0 | 2026-04 | Typed protocol; control layer (12); four-tier memory; governance; evals |
| **4.0** | **2026-04** | **Formal lifecycle; execution semantics; capability model; provenance; failure taxonomy; scheduling; saga compensation; mode-gated economics; 7 domain exemplars upgraded; 8 new eval suites** |

Protocol `4.0` is backwards-compatible with `3.0` via validator compat mode. v3 agents continue to work (wrapped by v4 Validator with deprecation warnings).

---

## When to Use What

| Scenario | Entry point |
|----------|-------------|
| Simple single-domain task, prototype | Single agent (e.g. `engineering/backend-architect.md`) |
| Production-impacting task | `orchestration/orchestrator.md` (orchestrated mode) |
| Decompose a complex objective | `orchestration/planner.md` |
| Review an existing artifact | `orchestration/critic.md` |
| Check action against policy | `orchestration/governor.md` |
| Debug a failed workflow | `orchestration/incident-reviewer.md` with trace_id |
| Investigate capability abuse | `orchestration/governor.md` + `q:policy-denials` query |
| Rollback a committed effect | `orchestration/compensator.md` |

---

## Design Principles (v4 reinforced)

1. **Typed by default.** Every message has a JSON Schema.
2. **No implicit state.** Decisions, memory, escalations, failures are explicit and typed.
3. **Auditable.** Every material action traces. Every claim has provenance.
4. **Recoverable.** Partial and blocked tasks return state for resume. E-tier effects have compensation.
5. **Budget-aware.** Fast/standard/deep/critical are enforceable behaviors.
6. **Fail loud.** Silent degradation is forbidden (per FAILURES.md never-hide principle).
7. **Blameless improvement.** Failures trigger post-mortems; findings become decision-log.
8. **Least privilege.** Capabilities are narrow by default; delegation is time-bounded.
9. **Deterministic where it counts.** Validator, Governor, Supervisor, Scheduler decisions are rule-based.
10. **Compensatable.** Every real-world effect has a named compensation procedure.
