# Claude Agents v4.0

An **execution-grade agent operating system** for Claude Code. Typed protocols, formal state machine, capability security, evidence provenance, failure taxonomy, concurrency scheduling, saga compensation, and measurable evaluation.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## What This Is

- **14 control-layer agents** that route, plan, validate, schedule, review, aggregate, retrieve, compensate, trace, and post-mortem.
- **34 execution-layer agents** across 7 categories (7 upgraded to v4 exemplars).
- **13 JSON schemas** for every inter-agent message.
- **Formal task lifecycle** with 17 states, enforced transitions, invariants, and timeouts.
- **Capability security** with typed grants, time-bounded delegation, least-privilege inheritance.
- **Evidence provenance** with DAGs of cited sources, supersession, confidence decay.
- **40+ failure types** with detection mechanisms and recovery paths.
- **15 eval files** testing lifecycle, capability, scheduling, provenance, compensation, cost/quality, and adversarial scenarios.

---

## Quick Start

### Orchestrated (recommended default)

```bash
claude --system-prompt orchestration/orchestrator.md \
  --mode standard \
  "Design, implement, and test a dark mode feature for our mobile app. Do not deploy."
```

Orchestrator classifies → Planner decomposes → Validator verifies → Scheduler dispatches → domain agents execute → Supervisor monitors → Synthesizer aggregates → Critic reviews → final output returned with trace_id.

Every step is traced. Every claim has provenance. Every gated action is policy-checked.

### Single-agent (prototype only)

```bash
claude --system-prompt engineering/backend-architect.md \
  "Design a rate-limiting middleware"
```

Skips the control layer. Not for production-impacting work.

### Debugging a failed workflow

```bash
claude --system-prompt orchestration/incident-reviewer.md \
  "Post-mortem for trace_id TR-20260422-3F91"
```

Blameless root-cause analysis with action items.

---

## Key Documents

| Doc | Content |
|-----|---------|
| [`CLAUDE.md`](CLAUDE.md) | System architecture, layers, versioning |
| [`PROTOCOL.md`](PROTOCOL.md) | Inter-agent message protocol |
| [`LIFECYCLE.md`](LIFECYCLE.md) | **v4** Task state machine |
| [`EXECUTION.md`](EXECUTION.md) | **v4** Handoff, idempotency, retry, rollback |
| [`CAPABILITIES.md`](CAPABILITIES.md) | **v4** Capability security model |
| [`PROVENANCE.md`](PROVENANCE.md) | **v4** Evidence lineage |
| [`FAILURES.md`](FAILURES.md) | **v4** Failure taxonomy |
| [`SCHEDULING.md`](SCHEDULING.md) | **v4** Concurrency and scheduling |
| [`ECONOMICS.md`](ECONOMICS.md) | **v4** Performance budgets |
| [`GOVERNANCE.md`](GOVERNANCE.md) | Authority, approval gates |
| [`OBSERVABILITY.md`](OBSERVABILITY.md) | Traces, metrics, dashboards |
| [`OPERATIONS.md`](OPERATIONS.md) | How to run, debug, extend |
| [`MIGRATION.md`](MIGRATION.md) | **v4** v3→v4 migration |
| [`TESTING.md`](TESTING.md) | Testing philosophy |
| [`EVALS.md`](EVALS.md) | Evaluation methodology |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Agent authoring |

---

## Control Layer (14 agents)

| Agent | Role |
|-------|------|
| [Orchestrator](orchestration/orchestrator.md) | Intake + classification + dispatch |
| [Planner](orchestration/planner.md) | Typed Plan decomposition |
| [Validator](orchestration/validator.md) | Schema + reference + capability checks |
| [Governor](orchestration/governor.md) | Policy enforcement + delegation tokens |
| [Scheduler](orchestration/scheduler.md) | **v4** Priority queues + concurrency + deadlock |
| [Supervisor](orchestration/supervisor.md) | Runtime monitor + recovery |
| [Critic](orchestration/critic.md) | Quality review + evidence audit |
| [Synthesizer](orchestration/synthesizer.md) | Multi-agent aggregation |
| [Compensator](orchestration/compensator.md) | **v4** Saga compensation |
| [Retriever](orchestration/retriever.md) | Ranked retrieval |
| [Context Curator](orchestration/context-curator.md) | Working context management |
| [Memory](orchestration/memory.md) | 4-tier typed memory + provenance |
| [Trace Logger](orchestration/trace-logger.md) | Append-only audit log |
| [Incident Reviewer](orchestration/incident-reviewer.md) | Blameless post-mortems |

---

## Execution Layer (34 agents, 7 categories)

- **Engineering**: AI Engineer ★, Backend Architect ★, DevOps Automator, Frontend Developer, Mobile App Builder, Rapid Prototyper
- **Design**: Brand Guardian, UI Designer, UX Researcher, Visual Storyteller, Whimsy Injector
- **Marketing**: App Store Optimizer, Content Creator, Growth Hacker ★, Instagram Curator, Reddit Community Builder, TikTok Strategist, X/Twitter Strategist
- **Product**: Feedback Synthesizer ★, Sprint Prioritizer, Trend Researcher
- **Project Management**: Experiment Tracker, Project Shipper, Studio Producer
- **Studio Operations**: Analytics Reporter ★, Finance Tracker, Infrastructure Maintainer, Legal Compliance Checker ★, Support Responder ★
- **Testing**: API Tester, Performance Benchmarker, Test Results Analyzer, Tool Evaluator, Workflow Optimizer

★ = Upgraded to v4 exemplar structure (Decision Policy, Confidence Model, Evidence Requirements, Escalation Triggers, Anti-Patterns, Capabilities).

Remaining 27 domain agents operate under v3 compat mode; upgrade incrementally per `MIGRATION.md`.

---

## Protocol at a Glance

Every TaskRequest carries typed fields (schemas/task-request.schema.json) including `objective`, `success_criteria`, `budget.mode`, `capabilities` (inherited least-privilege), `escalation_policy`.

Every TaskResponse carries `status` (one of 7 terminal enum values), `deliverables`, `success_criteria_met`, `confidence {level, basis, evidence}`, `provenance`, `lifecycle_transition`, and optional `compensation_available`.

Every claim has a ProvenanceRecord tying it to cited sources with authority weights.

Every gated action (publish, spend, modify-production, delete-data, make-claim, etc.) requires a Governor PolicyDecision before execution.

---

## Lifecycle at a Glance

```
 created → validated → queued → dispatched → in_progress ─┬→ approved → completed
                                                          ├→ partially_completed
                                                          ├→ blocked → queued (retry)
                                                          ├→ escalated
                                                          ├→ needs_revision → queued
                                                          └→ failed
                                                                   ↓
                                                              archived
```

17 states, enforced transitions. Violations emit `lifecycle.illegal-transition` (critical). Dwell timeouts per state. Lineage: workflow_id → trace_id → root task_id → parent/predecessor task_ids.

---

## Failure Taxonomy at a Glance

40+ typed failures across 7 categories (INPUT, EXECUTION, POLICY, DEPENDENCY, INTEGRITY, REVIEW, OPERATOR), each with detection mechanism, severity, retryability, and recovery path. Supervisor maps every terminal non-`complete` state through the taxonomy to the correct recovery.

---

## Versioning

| Version | Date | Highlight |
|---------|------|-----------|
| 1.0 | 2025-01 | 28 agents library |
| 2.0 | 2026-04 | Orchestration layer + v2 agent structure |
| 3.0 | 2026-04 | Typed protocol + 12 control agents + 4-tier memory |
| **4.0** | **2026-04** | **Lifecycle + execution semantics + capabilities + provenance + failures + scheduling + saga** |

v4 is backwards-compatible with v3 via Validator compat mode. See [`MIGRATION.md`](MIGRATION.md).

---

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the v4 agent template + review process. Every new agent requires: `capabilities:` block, Decision Policy, Confidence Model, Evidence Requirements, Escalation Triggers, Anti-Patterns, ≥ 3 eval cases.
