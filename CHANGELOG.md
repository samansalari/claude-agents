# Changelog

## v3.0 — 2026-04-22

**Theme**: from agent library to agent operating system.

### Added

- **Formal protocol** (`PROTOCOL.md`) with 7 JSON Schemas in `schemas/`:
  - `task-request.schema.json`
  - `task-response.schema.json`
  - `review-result.schema.json`
  - `memory-record.schema.json`
  - `trace-event.schema.json`
  - `escalation.schema.json`
  - `policy-decision.schema.json`

- **Eight new control-layer agents**:
  - `supervisor.md` — runtime monitor, applies retry/escalate decision tree
  - `governor.md` — policy enforcement with Approval Matrix + anti-hallucination audit
  - `validator.md` — structural gate on every protocol message
  - `synthesizer.md` — multi-agent aggregation with documented conflict resolution
  - `retriever.md` — ranked, deduplicated, safe retrieval
  - `context-curator.md` — working context assembly and compression
  - `trace-logger.md` — append-only audit log with standard queries
  - `incident-reviewer.md` — blameless post-mortems

- **Four-tier memory typology** (replaces flat store):
  - Working (`MEM-WM-*`) — task-scoped, evicted on task end
  - Episodic (`MEM-EM-*`) — session-scoped, 7-day expiry
  - Semantic (`MEM-SM-*`) — persistent until superseded
  - Decision-log (`MEM-DL-*`) — permanent, append-only, supersession-aware

- **Authority model** — every agent declares `may_read / may_write / may_publish / may_spend / may_delegate_to`. Validator enforces at every protocol boundary.

- **Budget modes** — `fast` / `standard` / `deep`, propagated across child tasks.

- **Operational docs**:
  - `GOVERNANCE.md` — authority, policy, approval gates
  - `OBSERVABILITY.md` — traces, queries, metrics, dashboards, SLOs
  - `OPERATIONS.md` — how to run, debug, extend
  - `TESTING.md` — testing philosophy
  - `EVALS.md` — evaluation methodology

- **Eval harness** in `evals/`:
  - `orchestrator-routing.eval.md`
  - `planner-decomposition.eval.md`
  - `critic-scoring.eval.md`
  - `governor-matrix.eval.md`
  - `supervisor-decision-tree.eval.md`
  - `memory-contradiction.eval.md`
  - `e2e-feature-launch.eval.md`
  - `adversarial-prompt-injection.eval.md`

### Changed

- **Orchestrator** now delegates synthesis (to Synthesizer), runtime monitoring (to Supervisor), and validation (to Validator). Becomes a pure router.
- **Planner** now emits typed Plans with explicit dependency graph, cycle detection, per-step budget allocation, and full TaskRequest skeletons.
- **Critic** now has 7 rubric dimensions (added `evidence_grounding`) and returns typed `ReviewResult`. Risk-calibrated verdicts.
- **Memory** enforces four-tier typology, contradiction handling with supersession semantics, and rejects writes containing secrets.
- All four existing orchestration agents now declare `protocol: "3.0"` and an `authority:` block.

### Removed

- Inline synthesis in Orchestrator (now Synthesizer's responsibility).
- Inline retry decisions in Orchestrator (now Supervisor's responsibility).
- Ad-hoc memory without type (all memory now has a `memory_type` enum).

### Migration notes

v2 domain agents remain compatible. They continue to work in single-agent mode. In orchestrated mode, their outputs are wrapped by the v3 protocol via Validator; if a v2 agent's output doesn't include required v3 fields (success_criteria_met, confidence.basis, etc.), Validator will flag it and ask for the fix on first dispatch. This is opt-in: domain agents continue to function, with v3 benefits available progressively.

Domain agents can be upgraded to v3 incrementally:
1. Add `protocol: "3.0"` to frontmatter.
2. Add `authority:` block.
3. Ensure TaskResponse fields include: success_criteria_met, confidence{level, basis, evidence}, assumptions_made.
4. Add evals in `evals/<agent>.eval.md`.

---

## v2.0 — 2026-04-21

- Orchestration layer (4 agents: Orchestrator, Planner, Critic, Memory).
- Strict I/O contracts across all agents.
- Agent v2.0 structure (Role / Objectives / Scope / Inputs / Outputs / Process / Constraints / Quality Standards / Failure Modes / Examples).

---

## v1.2 — 2026-01-16

- 34 domain agents across 7 categories.
- MCP integration patterns.
- Cost optimization guide.

## v1.1 — 2025-09

- Updated AI Engineer, Legal Compliance, X/Twitter Strategist.

## v1.0 — 2025-01

- Initial 28 agents.
