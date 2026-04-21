# Claude Agents v3.0

A multi-agent operating system for Claude Code: typed inter-agent protocols, runtime control, four-tier memory, governance enforcement, and full observability.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## What This Is

38+ specialized agents organized in two layers:

- **Control layer (12 agents)** — routes, plans, validates, enforces policy, reviews, aggregates, observes, reviews incidents.
- **Execution layer (34 agents)** — domain specialists across 7 categories: engineering, design, marketing, product, project-management, studio-operations, testing.

Every inter-agent message is typed (JSON Schemas in `schemas/`). Every material action is traced. Every gated action is policy-checked. Every output is evidence-grounded.

---

## Quick Start

### Orchestrated mode (recommended)

```bash
claude --system-prompt orchestration/orchestrator.md \
  "Design and implement dark mode for our mobile app — design through testing, do not deploy."
```

The Orchestrator classifies the request, dispatches Planner if complex, coordinates domain agents, runs Critic review, and returns the result — all traced and governance-checked.

### Single-agent mode (for prototypes)

```bash
claude --system-prompt engineering/backend-architect.md \
  "Design a rate-limiting middleware for our public API"
```

Fastest path; skips the control layer. Good for low-stakes, single-domain work.

### Replay / debug

```bash
claude --system-prompt orchestration/incident-reviewer.md \
  "Produce a post-mortem for trace_id TR-20260422-3F91"
```

---

## Key Documents

| Document | Purpose |
|----------|---------|
| [`CLAUDE.md`](CLAUDE.md) | System architecture, layers, versioning |
| [`PROTOCOL.md`](PROTOCOL.md) | Canonical inter-agent protocol (v3.0) |
| [`GOVERNANCE.md`](GOVERNANCE.md) | Authority, approval gates, anti-hallucination |
| [`OBSERVABILITY.md`](OBSERVABILITY.md) | Traces, queries, metrics, dashboards |
| [`OPERATIONS.md`](OPERATIONS.md) | How to run, debug, extend |
| [`TESTING.md`](TESTING.md) | Testing philosophy |
| [`EVALS.md`](EVALS.md) | Evaluation methodology |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to add or modify agents |

---

## Agent Reference

### Control Layer (`orchestration/`)

| Agent | Purpose |
|-------|---------|
| [Orchestrator](orchestration/orchestrator.md) | Task intake, classification, dispatch |
| [Planner](orchestration/planner.md) | Typed task decomposition with cycle detection |
| [Supervisor](orchestration/supervisor.md) | Runtime monitor, retry/escalate decision tree |
| [Governor](orchestration/governor.md) | Policy enforcement, approval gates, anti-hallucination |
| [Validator](orchestration/validator.md) | Structural validation of every protocol message |
| [Critic](orchestration/critic.md) | Semantic quality review, 7-dimension rubric |
| [Synthesizer](orchestration/synthesizer.md) | Multi-agent output aggregation |
| [Retriever](orchestration/retriever.md) | Ranked, deduplicated context retrieval |
| [Context Curator](orchestration/context-curator.md) | Working context assembly and compression |
| [Memory](orchestration/memory.md) | Four-tier typed memory store |
| [Trace Logger](orchestration/trace-logger.md) | Append-only audit log |
| [Incident Reviewer](orchestration/incident-reviewer.md) | Blameless post-mortems |

### Execution Layer

34 domain agents. See [`CLAUDE.md`](CLAUDE.md) for the full list and [`OPERATIONS.md`](OPERATIONS.md) for when to use each.

- **Engineering** — AI Engineer, Backend Architect, DevOps Automator, Frontend Developer, Mobile App Builder, Rapid Prototyper
- **Design** — Brand Guardian, UI Designer, UX Researcher, Visual Storyteller, Whimsy Injector
- **Marketing** — App Store Optimizer, Content Creator, Growth Hacker, Instagram Curator, Reddit Community Builder, TikTok Strategist, X/Twitter Strategist
- **Product** — Feedback Synthesizer, Sprint Prioritizer, Trend Researcher
- **Project Management** — Experiment Tracker, Project Shipper, Studio Producer
- **Studio Operations** — Analytics Reporter, Finance Tracker, Infrastructure Maintainer, Legal Compliance Checker, Support Responder
- **Testing** — API Tester, Performance Benchmarker, Test Results Analyzer, Tool Evaluator, Workflow Optimizer

---

## Protocol at a Glance

Every TaskRequest looks like this (abbreviated; full schema in `schemas/task-request.schema.json`):

```json
{
  "protocol_version": "3.0",
  "task_id": "TASK-20260422-A3B9",
  "requesting_agent": "Orchestrator",
  "target_agent": "Backend Architect",
  "objective": "Design rate-limiting middleware",
  "success_criteria": ["Handles 1000 req/s with <5ms added latency"],
  "budget": {"mode": "standard", "max_wall_seconds": 300},
  "authority": {"may_read": ["repo"], "may_write": ["memory:episodic"]},
  "escalation_policy": {"on_block": "escalate-to-parent"}
}
```

Every TaskResponse includes:

```json
{
  "status": "complete | partial | blocked | needs-clarification | escalated | refused | failed",
  "summary": "...",
  "deliverables": [...],
  "success_criteria_met": [{"criterion": "...", "met": true, "evidence": "..."}],
  "assumptions_made": [...],
  "confidence": {"level": "high", "basis": "verified-by-execution"},
  "unresolved_questions": [...]
}
```

Full spec in [`PROTOCOL.md`](PROTOCOL.md).

---

## Governance at a Glance

Every gated action requires Governor approval. Classes include:

- `publish-external` — posts, emails, external writes → Critic approved + Brand Guardian pass + human approval
- `spend-money > $100` → Finance check + human approval
- `modify-production` → DevOps checklist + Critic approved + human approval
- `make-legal-claim` / `make-financial-claim` / `make-medical-claim` → SME attestation required
- `access-pii` → declared in task constraints, access logged

Governor runs an anti-hallucination audit on claim-making actions. Unsourced claims in gated categories are denied; citation-to-claim mismatches trigger incidents.

Full matrix in [`GOVERNANCE.md`](GOVERNANCE.md) and [`orchestration/governor.md`](orchestration/governor.md).

---

## Memory at a Glance

Four typed memory kinds:

| Kind | ID prefix | Retention | Use for |
|------|-----------|-----------|---------|
| Working | `MEM-WM-*` | task scope | Current-task scratchpad |
| Episodic | `MEM-EM-*` | 7 days from last access | "What happened" (session history) |
| Semantic | `MEM-SM-*` | Until superseded | Durable facts, architecture |
| Decision-log | `MEM-DL-*` | Permanent, append-only | Explicit decisions with rationale |

Contradictions on semantic writes require explicit supersession. Secrets are rejected at write. Decision-log entries override conflicts at read.

Full spec in [`orchestration/memory.md`](orchestration/memory.md).

---

## Observability at a Glance

Every agent emits `TraceEvent`s. Standard queries via Trace Logger:

- `q:workflow-trace(trace_id)` — full event stream for a workflow
- `q:recent-errors(minutes)` — recent failures
- `q:contradictions(time_range)` — memory hygiene signal
- `q:policy-denials(time_range)` — Governor audit
- `q:retry-hotspots(...)` — agent/objective stability

Metrics include throughput, first-pass success rate, Critic approval rate, retry rate, budget overrun rate, and PII access count.

Full spec in [`OBSERVABILITY.md`](OBSERVABILITY.md).

---

## Testing

Evals live in `evals/`. Every orchestration agent has a dedicated `*.eval.md` file with cases covering happy path, scope boundaries, failure modes, and adversarial inputs.

See [`TESTING.md`](TESTING.md) and [`EVALS.md`](EVALS.md).

---

## Versioning

| Version | Date | Summary |
|---------|------|---------|
| 1.0 | 2025-01 | 28 initial domain agents |
| 1.2 | 2026-01 | 34 agents, MCP, cost guide |
| 2.0 | 2026-04 | Orchestration layer (4), strict I/O contracts |
| **3.0** | **2026-04** | **Typed protocol, control layer (12), four-tier memory, governance, evals** |

See [`CHANGELOG.md`](CHANGELOG.md).

---

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the agent authoring template and review process. v3 requirements: protocol declaration, authority block, evals.
