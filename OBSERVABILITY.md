# Observability

How to see what the system is doing, debug failures, and measure health.

The **Trace Logger** agent (`orchestration/trace-logger.md`) is the implementation. This document describes the events, queries, metrics, and dashboards that make the system observable.

---

## Observability Stack

```
Agents
  ↓ emit TraceEvent
Trace Logger (append-only log, indexed)
  ↓ exposes
  - Standard queries (named, parameterized)
  - Metrics (aggregated)
  - Raw event stream (for replay)
  ↓ consumed by
Supervisor (real-time patterns), Incident Reviewer (post-mortems), Humans (dashboards)
```

All events conform to `schemas/trace-event.schema.json`.

---

## Emission Policy

### Every agent MUST emit

- `task.accepted` on receiving a valid TaskRequest
- One of: `task.completed`, `task.failed`, `task.escalated`, `task.refused` on terminal state

### Every agent SHOULD emit

- `memory.stored` when writing memory
- `memory.retrieved` when reading ≥ 1 record
- `handoff.initiated` when delegating
- `validation.failed` when Validator rejects something the agent produced

### Control-layer agents MUST emit

- Orchestrator: `task.dispatched`
- Planner: `task.completed` with plan as payload
- Supervisor: `supervisor.intervention`
- Governor: `policy.check`, `policy.violation`, `policy.approval-*`
- Critic: `review.completed`
- Validator: `validation.passed` / `validation.failed`
- Memory: `memory.stored`, `memory.contradiction.detected`, `memory.superseded`
- Incident Reviewer: `incident.opened`, `incident.resolved`

---

## Event Severity

| Severity | When | Action |
|----------|------|--------|
| `debug` | Fine-grained lifecycle events | Not stored in prod by default |
| `info` | Normal lifecycle, successful operations | Stored, queryable |
| `warning` | Recoverable issues (retry, contradiction detected) | Stored, reviewed in weekly audit |
| `error` | Task-level failure | Stored, triggers Supervisor |
| `critical` | System-level issue, policy violation, safety concern | Stored, immediate Supervisor + Incident Reviewer notification |

Every event at `error` or higher triggers a review by Supervisor. Every `critical` triggers an Incident Reviewer pass.

---

## Standard Queries

Available to any agent via Trace Logger. Each is parameterized and indexed.

### `q:workflow-trace(trace_id)`
Full event stream for a workflow, chronological. Use for debugging a specific run.

### `q:recent-errors(minutes)`
All `error`+ events in the last N minutes. Use for health checks.

### `q:agent-activity(agent, time_range)`
Every event emitted by a named agent. Use for agent performance analysis.

### `q:budget-overruns(time_range)`
All `budget.exceeded` events. Use for cost analysis.

### `q:policy-denials(time_range)`
All `policy.violation` + `policy.approval-denied`. Use for Governor audit.

### `q:contradictions(time_range)`
All `memory.contradiction.detected` events. Use for memory hygiene.

### `q:escalation-chain(task_id)`
Full chain of tasks and escalations descending from a task. Use for post-mortems.

### `q:retry-hotspots(time_range, threshold)`
Agents/objectives with retry count > threshold. Identifies flaky or misunderstood tasks.

### `q:critic-rejections(time_range)`
All `review.completed` with verdict != approved. Use for quality trending.

---

## Metrics

Trace Logger computes these on demand or on schedule.

### Throughput
- `tasks_dispatched_per_minute`
- `tasks_completed_per_minute`
- `tasks_failed_per_minute`

### Quality
- `critic_approval_rate` = approved / total reviews
- `first_pass_success_rate` = `complete` on first attempt / total dispatches
- `contradiction_detection_rate` = contradictions detected / semantic writes

### Reliability
- `retry_rate` = retries / task dispatches
- `escalation_rate` = escalations / task dispatches
- `refusal_rate` = refusals / task dispatches
- `p95_wall_time_per_task`
- `p95_tokens_per_task`

### Cost
- `tokens_per_workflow` (histogram)
- `cost_per_workflow_usd` (histogram)
- `budget_overrun_rate`

### Governance
- `policy_check_rate` (per action class)
- `policy_denial_rate` (per action class)
- `human_approval_wait_p95` (time from request to grant)
- `emergency_stops_invoked` (count, should be near zero)

### Safety
- `claim_evidence_mismatch_rate` (anti-hallucination signal)
- `pii_access_events` (count + redaction audit)
- `secrets_rejection_count` (Memory rejections of secret-containing writes)

---

## Dashboards (Recommended)

### System Health

- Throughput: tasks/min, by status
- Error rate: errors / tasks, rolling 1h
- p95 wall time: per agent, last 24h
- Budget: tokens burned in last 24h, trend

### Quality

- First-pass success rate: current vs 7-day rolling
- Critic approval rate: current vs 7-day rolling
- Critic rejection reasons: top 5 by count

### Governance

- Policy check volume: by action class, last 24h
- Denials: top 5 agents denied, top 5 reasons
- Emergency stops: active (should be 0)
- PII access log: volume + redaction audit status

### Memory Hygiene

- Contradictions detected: count / day
- Semantic memory size: total records, growth rate
- Stale ratio: stale / total semantic
- Decision log growth: entries / week

### Incidents

- Open incidents: count, severity
- Mean time to resolution
- Incidents by root cause category (from Incident Reviewer)

---

## Debugging a Failed Workflow

Standard procedure:

1. Get the `trace_id` from the user's failure notification or the aborted workflow record.
2. Run `q:workflow-trace(trace_id)` — full event stream.
3. Look for:
   - First `warning` or `error` event → likely upstream of the cause
   - Supervisor interventions — what decisions were made and why
   - Retry counts — was this a flaky task or a genuine failure?
   - Governor denials — was policy blocking progress?
   - Memory contradictions — is memory hygiene at fault?
4. Cross-reference with `q:contradictions(time_range)` and `q:policy-denials(time_range)` for the same time window.
5. If the cause isn't clear from trace alone, trigger Incident Reviewer with the `trace_id` — it will produce a full post-mortem.

---

## Replay

Given a `trace_id`, the workflow can be replayed:
- Trace Logger returns the full event stream
- Memory state at workflow start can be reconstructed from `memory.*` events
- Agents' inputs at each step are in `task.dispatched` events
- Agents' outputs are in `task.completed` events

Replay is read-only; it does not re-dispatch. Use for:
- Debugging non-deterministic behavior
- Validating that a spec change would have changed the outcome
- Training / eval datasets

---

## Log Retention

(From Trace Logger spec, repeated here for reference.)

| Event class | Active | Archived |
|-------------|--------|----------|
| `task.*` | 90 days | 1 year |
| `memory.*` | 30 days | 90 days |
| `policy.*` | 7 years | permanent |
| `validation.*` | 30 days | — |
| `supervisor.intervention` | 1 year | — |
| `incident.*` | permanent | — |
| `budget.exceeded`, `deadline.missed` | 90 days | — |

Events aging out of active retention are offered to Incident Reviewer for permanent `decision-log` summarization if they informed a decision.

---

## Debug Mode vs. Concise Mode

Agents and the Trace Logger support two verbosity modes:

- **Debug mode**: every intermediate event emitted (debug severity), full payloads, no redaction relaxation. Enabled per workflow or per agent for investigation.
- **Concise mode** (default): only info+ severity, summary payloads. Full payloads retrievable on demand via event_id.

Modes are set at workflow start in `budget.metadata.verbosity`. They affect what is stored (debug mode requires explicit enable and has shorter retention: 14 days).

---

## SLOs (Service Level Objectives)

Recommended starting SLOs for a production deployment:

| SLO | Target |
|-----|--------|
| Task dispatch to `task.accepted` | < 500ms p95 |
| Validator validation | < 200ms p95 |
| Governor policy check | < 500ms p95 |
| Critic review (standard mode) | < 30s p95 |
| Workflow first-pass success rate | > 80% |
| Critic approval rate | > 90% of reviews |
| Escalation rate | < 5% of workflows |
| Emergency stops | 0 in rolling 30 days (alert on > 0) |
| Trace Logger availability | 99.99% |

SLO violations trigger `budget.exceeded` or `deadline.missed` events, which feed Incident Reviewer.

---

## What Observability Does Not Replace

- **Semantic review** (Critic): logs show what happened, not whether the output was correct.
- **Runtime control** (Supervisor): logs show patterns, but intervention is Supervisor's job.
- **Policy enforcement** (Governor): logs show policy decisions, but enforcement is Governor.
- **Post-mortem** (Incident Reviewer): logs are raw data; the post-mortem is the synthesis.

Observability is the foundation on which these agents make decisions. Without the log, the rest of the system is flying blind.
