# Scheduling and Concurrency

V3 assumed mostly linear orchestration. V4 formalizes concurrency: fan-out/fan-in, priority queues, dependency resolution, deadlock prevention, critical-path awareness, starvation/priority-inversion handling.

Responsible agent: `orchestration/scheduler.md`. This document is its operational spec.

---

## Model

- **Workflow** contains a directed acyclic graph (DAG) of tasks.
- **Scheduler** maintains per-priority queues, concurrency slots, and dependency state.
- **Supervisor** monitors running tasks and invokes Scheduler for retries/replans.
- Tasks move through LIFECYCLE.md states; Scheduler owns `queued → dispatched`.

```
Planner emits DAG
    ↓
Scheduler:
  dependency_tracker ← DAG
  for each task with satisfied deps → priority_queue(priority)
  worker_pool dispatches from queues (by priority, with starvation guard)
    ↓
Supervisor watches in-progress tasks
    ↓
On task terminal:
  Scheduler: mark task done, propagate to dependents, re-enqueue newly-ready tasks
```

---

## Priority Levels

Four priority levels. Assigned by Orchestrator at dispatch; inherited by children unless overridden.

| Priority | Default target latency (enqueue → dispatch) | Preemption | Usage |
|----------|--------------------------------------------|------------|-------|
| critical | < 2s | YES (can preempt normal) | user-visible outage, safety, mandated regulatory |
| high | < 30s | NO, but skips normal queue | important product work, deadlines within a day |
| medium | < 5min | NO | default for most tasks |
| low | < 30min | NO, yields to all | background, batch, opportunistic |

Latency SLOs above are for enqueue→dispatch only. Total workflow latency depends on agent execution time.

### Priority inversion prevention

A lower-priority task holds a resource (memory lock, rate-limited external API, human approver queue slot) that a higher-priority task needs. Default response: priority donation — the blocker inherits the blocked task's priority until the dependency releases.

Priority donation is tracked:
```
priority_inversion_record:
  blocker_task: TASK-xxx
  blocked_task: TASK-yyy
  original_priority: medium
  donated_priority: critical
  reason: "blocked on rate-limit acquired by medium task"
  granted_at, released_at
```

---

## Queuing and Starvation

### Queue policy

Four FIFO queues, one per priority. Dispatcher draws from queues using a weighted strict priority with starvation guard:

```
Dispatch step:
  if critical queue non-empty → dispatch
  elif high queue non-empty AND no critical in last N dispatches: dispatch
     (N = starvation guard; prevents low-priority starvation for > 30min)
  elif medium queue non-empty AND high queue aged out: dispatch
  elif low queue non-empty AND medium queue aged out: dispatch
```

Starvation guard defaults:
- `low` queue: any task waiting > 30min forces one low-priority dispatch (even if higher-priority queue non-empty).
- `medium` queue: waiting > 10min forces dispatch slot.
- `high` queue: waiting > 1min forces dispatch slot.

### Queue capacity

Default capacity per priority:
- critical: unbounded (drop only at system capacity)
- high: 100
- medium: 500
- low: 2000

Queue full → requester receives `FailureType: queue-full` with retry-after header. Orchestrator may downgrade priority if queue at capacity and workflow permits.

---

## Concurrency Limits

Per-agent and per-capability concurrency caps prevent overload.

### Per-agent concurrency

Each agent declares `max_concurrent` in spec frontmatter (default 5). Scheduler enforces.

### Per-capability concurrency

Some capabilities have global caps:

| Capability | Default max concurrent |
|------------|------------------------|
| modify:production | 1 (serial, no parallel prod changes) |
| write:memory:decision-log | 3 |
| publish:external | 1 per channel |
| spend:money | 1 per financial category |
| call:external-api (per domain) | 10 |

Exceeding cap → task remains queued until slot frees.

### Workflow-level parallelism cap

A workflow's max concurrent tasks is `workflow.budget.max_parallel` (default 5 for standard, 10 for deep, 1 for fast). Enforced by Scheduler.

---

## Dependency Resolution

### Static dependencies (from Plan)

Planner emits a DAG in its plan output. Scheduler builds a dependency tracker:
```
task T is "ready" ⟺ every T.depends_on task is in state {approved, completed}
```

Ready tasks move to the appropriate priority queue.

### Dynamic dependencies

Tasks may discover new dependencies at runtime:
- An agent returns `blocked` with `needs_upstream_output`. The missing upstream is a new dependency; Scheduler re-plans if the required output isn't in the existing DAG.
- Escalation creates a dependency on the escalation authority's response.

### Partial-upstream handling

If an upstream task returns `partial` instead of `complete`:
- Downstream tasks depending on the partial output are EVALUATED against the partial:
  - If upstream's `success_criteria_met` cover the specific deliverable the downstream needs → downstream becomes ready.
  - Else → downstream remains blocked; Planner invoked to fill the gap.

### Failed upstream

If an upstream task reaches `failed`:
- Downstream tasks with `on_upstream_failure: compensate` → Compensator invoked.
- Downstream tasks with `on_upstream_failure: skip` → transition to `cancelled`.
- Downstream tasks with `on_upstream_failure: replan` (default) → Planner produces alternate path.

`on_upstream_failure` is declared per dependency in the Plan.

---

## Fan-Out / Fan-In

### Fan-out

Planner marks independent tasks `parallel_with`. Scheduler dispatches them simultaneously up to concurrency limits.

Fan-out policy:
- Max fan-out width = workflow.budget.max_parallel.
- If plan specifies more parallel tasks than capacity, Scheduler buffers the excess and dispatches as slots free.

### Fan-in

Multiple upstream tasks → single downstream task. Downstream is a fan-in point.

Fan-in dispatch rule:
- Downstream becomes ready only when ALL upstream tasks are `approved` OR `completed`.
- EXCEPTION: fan-in configured with `mode: quorum N-of-M`. When N tasks approved, downstream becomes ready. Remaining M-N tasks are cancelled (with compensation if side-effects committed).

Quorum fan-in uses:
- Critic consensus (see below).
- Multi-source evidence gathering (first 3 of 5 sources returning is sufficient).
- Redundant agents for robustness (first 2 of 3 agents producing a compatible answer).

---

## Quorum and Consensus

### Quorum patterns

Certain artifacts require N-of-M agreement:

| Artifact | Rule |
|----------|------|
| make:decision:architecture (major) | 2-of-2 Critics approve (different model or mode) |
| Multi-agent synthesized output (when agents disagree) | Synthesizer resolves via authority; if ties, Governor |
| External claim in gated domain | Critic + Governor both approve (distinct agents) |
| Production deploy | DevOps Critic + Infrastructure Maintainer both sign off |

Quorum participants act independently (no shared intermediate state). Votes recorded in provenance.

### Tie-breaking

When votes split evenly, tie-breaker order:
1. Task with higher-authority evidence wins (per PROVENANCE.md).
2. If still tied, Governor escalates to human.

---

## Deadlock Prevention

### Detection

Scheduler runs a deadlock-detection pass every 10 seconds during active workflows:
- Build wait-for graph: task A waits on B (B is in A's depends_on, B not terminal).
- Detect cycles in wait-for graph.
- Cycle → deadlock.

Cycle avoidance at plan time is Planner's responsibility (cycle detection in plan's DAG). Runtime cycles arise from dynamic dependencies.

### Response

Deadlock detected:
1. Emit `scheduler.deadlock-detected` (critical).
2. Identify the cycle's lowest-priority task.
3. Force that task to `failed` with type `deadlock-detected`.
4. Run dependent replanning or compensation.
5. Incident Reviewer opens a post-mortem.

### Livelock

A workflow "progresses" but doesn't converge — repeatedly dispatches and retries without moving toward completion.

Detection: workflow has > 10 state transitions in the last 5 minutes without any task reaching terminal.

Response: Supervisor intervenes with `abort-workflow`; Incident Reviewer reviews.

---

## Duplicate Work Suppression

Identical tasks dispatched near-simultaneously waste resources. Scheduler deduplicates:

1. Before enqueueing a new task, hash `(objective, inputs, parent_workflow, authority)`.
2. If an active (non-terminal) task in the queue or running has the same hash within 5 seconds → the new task is coalesced (same task_id returned to both requesters).
3. On completion, all coalesced requesters receive the same TaskResponse.

Coalescing is NOT applied across different workflows (each workflow gets its own execution).

---

## Timeout Policies

Per-priority timeouts (in addition to LIFECYCLE.md dwell limits):

| Priority | Max enqueue→dispatch | Max dispatch→response |
|----------|---------------------|----------------------|
| critical | 2s | 1min per task |
| high | 30s | 5min |
| medium | 5min | 30min |
| low | 30min | 2h |

Timeout → Supervisor intervention per FAILURES.md:
- enqueue→dispatch timeout → Scheduler escalates (possible queue starvation)
- dispatch→response timeout → re-dispatch once, then `failed`

Per-task override via `budget.max_wall_seconds` (may be shorter than priority default, not longer).

---

## Scheduler Under Stress

### Queue drain

If any queue grows beyond 2× capacity for > 1 minute:
- Scheduler emits `scheduler.queue-overload` (significant).
- Orchestrator triggers backpressure: new intake rate-limited.
- Incident Reviewer evaluates whether to scale or throttle.

### Worker pool exhaustion

All concurrency slots occupied for > 1 minute:
- Scheduler emits `scheduler.pool-exhausted`.
- Priority donation activates for blocked tasks.
- Low-priority tasks queued even if ready (not dispatched).

### Cascading failures

Multiple tasks failing in rapid succession (>10 failures/min on same agent):
- Scheduler pauses dispatches to that agent.
- Emits `scheduler.cascade-failure`.
- Governor auto-triggers emergency-stop on that agent's capability class.
- Incident Reviewer invoked immediately.

---

## Critical Path Management

Planner identifies `critical_path` in its plan. Scheduler optimizes for it:

- Tasks on critical path get +1 priority bump (medium → high, etc.; capped at critical-1).
- Critical-path tasks get 20% more budget by default.
- Critical-path failures are significant-severity minimum.
- Supervisor treats critical-path blockers as escalation triggers more aggressively (1h vs 24h).

---

## Agent Availability

Agents can be:
- `available`: accepting dispatches
- `draining`: completing in-flight but not accepting new
- `down`: not dispatching; failure

Scheduler checks availability before dispatch. If target agent is `draining` → wait. If `down` → try sibling (same category, same capability subset); if no sibling → `failed` with `agent-not-available`.

Admin commands:
- `agent.drain(name)` — for maintenance
- `agent.down(name, reason)` — disables
- `agent.resume(name)` — re-enables

---

## Observability

Scheduler emits metrics:
- `queue_depth` per priority
- `dispatch_rate` per agent
- `dispatch_latency_p95` per priority
- `concurrency_utilization` per agent
- `deadlock_detections_count`
- `duplicate_suppressions_count`
- `priority_donations_count`
- `cascade_failures_count`

Dashboards in OBSERVABILITY.md.

---

## Summary: Scheduler Guarantees

1. No starvation (age-based guard).
2. No unbounded priority inversion (donation).
3. Deadlock-free at plan time (Planner cycle check) + runtime (Scheduler detection).
4. Bounded concurrency (per-agent, per-capability, per-workflow).
5. Duplicate work suppressed within 5-second window.
6. Critical path optimized with priority bump + budget allocation.
7. Failures surfaced immediately (no hidden retries at scheduler level).
