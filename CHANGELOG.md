# Changelog

## v4.0 — 2026-04-22

**Theme**: from agent operating system (v3) to execution-grade agent platform.

V3 had typed protocol, control-layer agents, memory typology, and evals. V4 adds the operational rigor needed for production: formal state machine, execution semantics, capability security, evidence provenance, failure taxonomy, concurrency scheduling, saga compensation, and mode-gated performance economics.

### Added — Core Operational Docs

- **LIFECYCLE.md** — 17-state formal task state machine with enforced transitions, invariants (I1–I8), dwell timeouts, lineage (workflow/trace/parent/predecessor), cancellation propagation, supersession, retention.
- **EXECUTION.md** — handoff preconditions (H1–H7), atomicity, multi-producer fan-in, delegation tokens; completion semantics per `status`; idempotency (I-tier vs E-tier); retry decision matrix; rollback via Compensator; saga semantics; deterministic boundary rules.
- **CAPABILITIES.md** — formal capability model. Replaces prose `authority:` with typed grants. Action Registry (40+ classes), effects (allow / review-gated / governor-gated / human-gated / forbidden), evidence requirements, conditions, compensation declaration, delegation rules (D1–D8), trust boundaries, capability inheritance (MIN-intersection, least-privilege), capability abuse detection.
- **PROVENANCE.md** — claim/evidence/decision lineage. DAG construction, evidence kinds with authority weights, supersession rules, freshness/confidence decay formulas, source authority hierarchy, provenance seal at task completion, audit queries.
- **FAILURES.md** — failure taxonomy. 40+ typed failure types across 7 categories, detection mechanisms (static/pre-dispatch/runtime/post-hoc), severity calibration, retryability flags, compensation requirements, recovery paths, eval coverage requirements.
- **SCHEDULING.md** — concurrency model. Four priority queues with starvation guards; priority inversion with donation; concurrency caps (per-agent, per-capability, per-workflow); fan-out/fan-in (including quorum N-of-M); deadlock/livelock detection; duplicate work suppression; queue drain and backpressure.
- **ECONOMICS.md** — enforceable depth modes (`fast`/`standard`/`deep`/`critical`) with mode-gated behaviors, cost accounting, model selection by mode, prompt caching mandate, selective evidence retrieval, stopping criteria, cost caps.
- **MIGRATION.md** — v3→v4 migration path with mixed-version handling, default translations, rollback plan, phased timeline.

### Added — Schemas (6 new)

- `schemas/capability.schema.json` — typed capability grants
- `schemas/provenance.schema.json` — claim/evidence lineage
- `schemas/failure.schema.json` — failure records
- `schemas/task-lifecycle.schema.json` — state transitions
- `schemas/plan.schema.json` — formal Plan artifact
- `schemas/compensation.schema.json` — compensation records

### Added — Control Agents (2 new)

- `orchestration/scheduler.md` — v4 runtime scheduler (separate from Supervisor). Owns `queued → dispatched`. Deterministic dispatch loop with priority + starvation guard + deadlock detection.
- `orchestration/compensator.md` — saga compensation orchestrator. Reverse-LIFO compensation ordering, forward-fix for irreversible effects, documented-only for accepted side effects, idempotent compensation via keys.

### Changed — Control Agents (5 upgraded)

- **Orchestrator** → v4: delegates dispatch to Scheduler; constructs explicit lifecycle transitions; requests delegation tokens for cross-capability work; triggers Compensator on workflow cancellation with committed effects.
- **Supervisor** → v4: drives recovery from FAILURES.md taxonomy (classify → lookup → execute path); tracks priority donation; defers capability-abuse patterns to Governor; uses LIFECYCLE.md invariants.
- **Governor** → v4: reads CAPABILITIES.md Action Registry (machine-checkable); issues typed delegation tokens per D1–D8; validates saga-validity; detects capability-abuse patterns; emits `policy.capability-crossing` events; anti-hallucination audit against Provenance DAG.
- **Memory** → v4: every write produces ProvenanceRecord; freshness/decay metadata; supersession requires reason string; decision-log is append-only hash chain (predecessor_hash for tamper detection); secret-rejects open incidents.
- **Planner** → v4: emits Plan conforming to `schemas/plan.schema.json`; saga-validity check (every E-tier step has compensation declared); explicit `on_upstream_failure` per dependency; mode-per-step allocation; `open_questions` with `impact_if_default`; sub-plan boundary at `effort: xl`.

### Changed — Domain Agents (7 upgraded to v4 exemplars)

Every upgraded agent adds: `capabilities:` (replacing `authority:`), `forbidden:`, `model_preferences:`, `compensation:`, plus sections for Decision Policy, Confidence Model, Evidence Requirements, Partial Completion Behavior, Escalation Triggers, Anti-Patterns.

- `engineering/backend-architect.md`
- `engineering/ai-engineer.md`
- `studio-operations/legal-compliance-checker.md`
- `studio-operations/analytics-reporter.md`
- `marketing/growth-hacker.md`
- `product/feedback-synthesizer.md`
- `studio-operations/support-responder.md`

The remaining 27 domain agents will be upgraded incrementally per MIGRATION.md Phase 2. They continue to function under v4 Validator in compat mode.

### Added — Evals (8 new)

- `evals/lifecycle-invariants.eval.md` — state machine enforcement (5 cases)
- `evals/failure-injection.eval.md` — failure taxonomy (7 cases, coverage matrix)
- `evals/capability-enforcement.eval.md` — capability model (8 cases)
- `evals/scheduling-concurrency.eval.md` — Scheduler correctness (8 cases)
- `evals/cost-quality-tradeoff.eval.md` — Economics mode enforcement (7 cases)
- `evals/provenance-integrity.eval.md` — evidence lineage (7 cases)
- `evals/compensation-saga.eval.md` — saga semantics (7 cases)
- `evals/regression-baseline.eval.md` — release gate for v3 backwards compatibility

### Migration

Protocol 4.0 is backwards-compatible with 3.0. v3 agents continue to function under v4 Validator in compat mode (deprecation warnings emitted). See `MIGRATION.md` for full migration plan.

---

## v3.0 — 2026-04-22 (same day as v4 for clarity)

Typed protocol + control-layer + four-tier memory + governance + evals. Added 8 control agents (supervisor, governor, validator, synthesizer, retriever, context-curator, trace-logger, incident-reviewer) + 7 JSON schemas + 6 operational docs + 8 eval files.

## v2.0 — 2026-04

Orchestration layer (4 agents: orchestrator, planner, critic, memory). Strict agent I/O contracts. Agent v2 structure (10 sections including Failure Modes and Examples).

## v1.2 — 2026-01

34 domain agents, MCP integration patterns, cost guide.

## v1.1 — 2025-09

Updated AI Engineer, Legal Compliance, X/Twitter Strategist.

## v1.0 — 2025-01

28 initial agents.
