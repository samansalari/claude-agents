# Task Lifecycle

Formal state machine for every task in the system. This supersedes the prose "task lifecycle" in PROTOCOL.md v3.

Protocol consumers (Validator, Supervisor, Scheduler) enforce these transitions. A transition not listed here is illegal; attempting one emits `lifecycle.illegal-transition` at severity `critical`.

---

## States (exhaustive)

| State | Code | Terminal? | Responsible agent |
|-------|------|-----------|-------------------|
| created | C | no | intake / Orchestrator |
| validated | V | no | Validator |
| queued | Q | no | Scheduler |
| planned | P | no | Planner (for decomposable tasks only) |
| dispatched | D | no | Scheduler → target agent |
| in_progress | IP | no | target agent |
| blocked | B | no | target agent → Supervisor |
| partially_completed | PC | no | target agent → Synthesizer |
| awaiting_review | AR | no | Orchestrator → Critic |
| needs_revision | NR | no | Critic → Orchestrator |
| approved | AP | no | Critic or Governor |
| escalated | ES | no | Supervisor → upper authority |
| completed | CO | **yes** | system |
| failed | F | **yes** | Supervisor |
| cancelled | CN | **yes** | any control agent |
| archived | A | **yes** (absorbing) | system (after retention) |
| needs_clarification | NC | no | target agent → requestor |

Two-letter codes are used in trace events (e.g., `lifecycle: C→V→Q→D→IP→CO`).

---

## Transition Table

Legend: source → target { entry condition; responsible emit }

```
created → validated
  entry: Validator PASS on TaskRequest schema + references + authority + budget
  emit:  lifecycle.validated

created → failed
  entry: Validator FAIL, no recovery possible (structural impossibility)
  emit:  lifecycle.failed (reason=structural)

validated → queued
  entry: Scheduler accepted; queue capacity available; priority assigned
  emit:  lifecycle.queued

validated → planned
  entry: Classification = complex (multi-domain OR ≥3 sequential steps);
         Orchestrator dispatches to Planner BEFORE queueing children
  emit:  lifecycle.planned  (parent; children enter `created`)

queued → dispatched
  entry: Scheduler selects task; concurrency slot available; dependencies satisfied
  emit:  lifecycle.dispatched

dispatched → in_progress
  entry: target agent acknowledges receipt within acceptance SLA (500ms p95)
  emit:  lifecycle.in_progress
  timeout: if no ack within 2× SLA → supervisor.intervention (re-dispatch once, then failed)

in_progress → blocked
  entry: target agent returns status=blocked with state_snapshot
  emit:  lifecycle.blocked
  stale: blocked > 24h with no external input received → supervisor.intervention

in_progress → partially_completed
  entry: target agent returns status=partial; success_criteria_met has ≥1 met=true
  emit:  lifecycle.partially_completed

in_progress → awaiting_review
  entry: status=complete AND (priority=critical OR require_review OR produces gated action)
  emit:  lifecycle.awaiting_review

in_progress → approved
  entry: status=complete AND NOT(requires review)
  emit:  lifecycle.approved (degenerate approval — no Critic needed)

in_progress → escalated
  entry: target agent emits Escalation (authority, ambiguity, contradiction)
  emit:  lifecycle.escalated

in_progress → needs_clarification
  entry: ambiguity exceeds clarification_threshold
  emit:  lifecycle.needs_clarification

in_progress → failed
  entry: target agent returns status=failed AND Supervisor decides no retry
  emit:  lifecycle.failed (reason=execution)

blocked → queued
  entry: blocker resolved (Supervisor verifies); retry with updated context
  emit:  lifecycle.queued (retry=n+1)

blocked → escalated
  entry: blocker unresolved > stale threshold; no automatic resolution path
  emit:  lifecycle.escalated

blocked → cancelled
  entry: human or workflow-owner cancels
  emit:  lifecycle.cancelled

partially_completed → awaiting_review
  entry: Synthesizer produced aggregate; priority/policy requires review
  emit:  lifecycle.awaiting_review

partially_completed → approved
  entry: Synthesizer produced aggregate; review not required
  emit:  lifecycle.approved

partially_completed → escalated
  entry: gap cannot be filled by replanning; gap is material
  emit:  lifecycle.escalated

awaiting_review → approved
  entry: Critic verdict ∈ {approved, approved-with-conditions}
  emit:  lifecycle.approved

awaiting_review → needs_revision
  entry: Critic verdict = revise
  emit:  lifecycle.needs_revision

awaiting_review → failed
  entry: Critic verdict = blocked (policy/safety unrecoverable)
  emit:  lifecycle.failed (reason=policy-block)

awaiting_review → escalated
  entry: Critic verdict = escalate (reviewer confidence low or domain SME needed)
  emit:  lifecycle.escalated

needs_revision → queued
  entry: Orchestrator constructs revision TaskRequest with Critic's failures as inputs;
         Validator PASS; same task_id, revision_counter++
  emit:  lifecycle.queued (revision=n+1)

needs_revision → failed
  entry: revision_counter > max_revisions (default 2)
  emit:  lifecycle.failed (reason=revision-exhausted)

approved → completed
  entry: all workflow-level post-conditions met; provenance sealed; trace finalized
  emit:  lifecycle.completed

escalated → queued
  entry: upper authority (Governor / human) returned resolution that permits resume
  emit:  lifecycle.queued (resume=true)

escalated → cancelled
  entry: upper authority cancelled or no response within deadline
  emit:  lifecycle.cancelled

escalated → failed
  entry: upper authority refused; no alternative path
  emit:  lifecycle.failed (reason=escalation-refused)

needs_clarification → queued
  entry: clarification answer received; Validator PASS on updated inputs
  emit:  lifecycle.queued (clarification=received)

needs_clarification → cancelled
  entry: no response within clarification deadline (default 72h)
  emit:  lifecycle.cancelled

completed → archived
  entry: retention window elapsed (see retention table)
  emit:  lifecycle.archived

failed → archived
  entry: retention window elapsed; Incident Reviewer post-mortem sealed
  emit:  lifecycle.archived

cancelled → archived
  entry: retention window elapsed
  emit:  lifecycle.archived
```

## Prohibited Transitions

Any transition not listed above is ILLEGAL. Attempting it emits `lifecycle.illegal-transition` (critical) and the task is forced to `failed` with reason `invariant-violation`. Key forbidden paths worth calling out:

- `completed → *` — completed tasks are immutable
- `failed → in_progress` — failed is terminal; re-running requires a new task_id
- `archived → *` — archived is absorbing; restoration requires human approval and a new task_id
- `created → in_progress` — must pass through validated, queued, dispatched
- `blocked → completed` — blocked tasks cannot complete without re-entering queue
- `cancelled → anything-non-archived` — cancellation is terminal

## Stale / Timeout Rules

Each non-terminal state has a maximum dwell time. Exceeding it emits `lifecycle.stale` and triggers Supervisor.

| State | Default max dwell | Action on timeout |
|-------|------------------|-------------------|
| created | 60s | → failed (intake pipeline problem) |
| validated | 5s | → failed (scheduler unresponsive) |
| queued | per priority (see SCHEDULING.md) | supervisor.intervention |
| planned | N/A (instantaneous transition) | — |
| dispatched | 1s for ack | re-dispatch, then failed |
| in_progress | budget.max_wall_seconds | supervisor.intervention |
| blocked | 72h | supervisor.intervention (usually escalate) |
| partially_completed | 30s (synthesis latency) | supervisor.intervention |
| awaiting_review | 5min (Critic latency) | re-dispatch Critic, then escalate |
| needs_revision | 1h (revise loop) | supervisor.intervention |
| needs_clarification | 72h (human SLA) | cancelled |
| escalated | 7d (human SLA for escalations) | cancelled |
| approved | 30s (finalization latency) | failed (system pipeline issue) |

Override via `budget.lifecycle_limits` in TaskRequest.

---

## Task Identity and Lineage

### Identity

`task_id` is assigned at `created` and is IMMUTABLE through all transitions. A revision increments `revision_counter` but keeps the same task_id.

Deduplication: before creating a task, Orchestrator hashes (objective, inputs, parent_task_id, authority). If an active task (non-terminal state) has the same hash within 5 seconds, the new request is COALESCED onto the existing task_id. The requester receives the existing task_id; no duplicate work occurs.

### Lineage

```
workflow_id               ← assigned at the top-level request
├── trace_id              ← one per workflow (shared across all tasks)
└── root task_id          ← top task
    ├── parent_task_id    ← for sub-tasks
    └── children task_ids ← for decomposed sub-tasks
```

### Subtask Aggregation

- When a parent task is `planned`, children enter `created` state with `parent_task_id` set.
- Parent moves to `in_progress` when first child is `dispatched`.
- Parent moves to `awaiting_review` (or `approved`) only when ALL children reach a terminal-approved state (`approved` or `completed`).
- If ANY child reaches `failed` and cannot be compensated, parent also moves to `failed` unless Planner emits a new plan (re-plan).
- If ANY child reaches `partially_completed`, parent is `partially_completed` until Synthesizer reconciles.

### Cancellation Propagation

Cancellation is **deep by default** and **compensated**:

1. Cancelled parent → every non-terminal child receives cancellation signal
2. For each cancelled child:
   - If it was in `in_progress` with committed side-effects → Compensator invoked (see EXECUTION.md §E)
   - If it was in `queued` or earlier → simple state transition to `cancelled`
3. Emit `lifecycle.cancellation-propagated` with count of children affected
4. Escalated children cannot be cancelled without explicit approval from the escalation authority

### Re-open Rules

Terminal states do not re-open. Instead:

- To re-do work that `completed`: create a new task with `predecessor_task_id` referencing the original. This is explicit lineage, not re-opening.
- To investigate a `failed` task: Incident Reviewer reads the trace; the task itself stays failed.
- To restore an `archived` task: requires human approval; the restoration creates a new task with full lineage back to the archive.

---

## Required Artifacts per State

Tasks carry typed artifacts; each state has a minimum artifact set.

| State | Required artifacts |
|-------|--------------------|
| created | TaskRequest conforming to schema |
| validated | TaskRequest + ValidationReport (pass) |
| queued | + QueueMetadata (priority, enqueued_at, dependencies_resolved) |
| planned | + Plan artifact (parent only) |
| dispatched | + DispatchRecord (target_agent_instance, dispatch_at) |
| in_progress | + AcceptanceRecord (agent_ack_at) |
| blocked | + BlockRecord (reason, state_snapshot, blocker_authority) |
| partially_completed | + PartialResult (completed_deliverables, gaps) |
| awaiting_review | + TaskResponse |
| needs_revision | + ReviewResult (revise verdict with fixes) |
| approved | + ReviewResult (approved) OR AutoApproval (degenerate) |
| escalated | + Escalation artifact |
| completed | + FinalDeliverable + ProvenanceSeal |
| failed | + FailureRecord + PostMortemRef (if severity ≥ significant) |
| cancelled | + CancellationRecord (who, when, reason) + CompensationLog (if applicable) |
| archived | + ArchiveManifest (summary, retention_hash) |

Validator checks artifact presence on every state transition. Missing artifacts block the transition.

---

## Logging Requirements

Every transition emits exactly one `lifecycle.*` TraceEvent:
- `lifecycle.validated`
- `lifecycle.queued`
- `lifecycle.dispatched`
- `lifecycle.in_progress`
- `lifecycle.blocked`
- `lifecycle.partially_completed`
- `lifecycle.awaiting_review`
- `lifecycle.needs_revision`
- `lifecycle.approved`
- `lifecycle.escalated`
- `lifecycle.completed`
- `lifecycle.failed`
- `lifecycle.cancelled`
- `lifecycle.archived`
- `lifecycle.needs_clarification`
- `lifecycle.stale` (on dwell timeout)
- `lifecycle.illegal-transition` (on violation, critical severity)
- `lifecycle.cancellation-propagated`

Missing lifecycle events are a Validator-catchable audit failure — Incident Reviewer flags workflows with gaps in the transition sequence.

---

## Retention per Terminal State

| Terminal state | Active retention | Archived retention |
|----------------|------------------|--------------------|
| completed | 90 days | 1 year |
| failed (minor) | 30 days | 90 days |
| failed (significant+) | 90 days | permanent (linked to incident) |
| cancelled | 30 days | 90 days |

Archival is a state transition; archived tasks retain a hash-sealed manifest but drop intermediate artifacts (preserving only TaskRequest, final TaskResponse, ProvenanceSeal, and the complete trace).

---

## State Invariants

These must hold at all times. Violations are `lifecycle.invariant-violation` at critical severity.

- I1: A task has exactly one current state.
- I2: A task's current state has been reached through a legal transition path from `created`.
- I3: A task in a non-terminal state has an owning agent (exactly one at a time).
- I4: A task's revision_counter ≤ max_revisions (default 2).
- I5: Workflow budget: Σ(budget_used of all child tasks) ≤ workflow.budget.max_*.
- I6: Every transition has a corresponding TraceEvent with matching timestamp.
- I7: Terminal states do not emit lifecycle events after the terminal transition.
- I8: A parent task's state ≤ (in lifecycle order) every child's state until all children terminate.

Validator can check I1, I3, I4, I6, I7 synchronously. Incident Reviewer checks I2, I5, I8 during audits.

---

## Quick Reference Diagram

```
 created ──┬─→ validated ──┬─→ queued ──→ dispatched ──→ in_progress
           │               │                               │
           └─→ failed      └─→ planned                     ├─→ blocked ──┬─→ queued (retry)
                           (parent only)                   │              ├─→ escalated
                                                           ├─→ partially │              └─→ cancelled
                                                           │   completed │
                                                           ├─→ awaiting_review ─┬─→ approved ──→ completed
                                                           │                    ├─→ needs_revision ──→ queued
                                                           │                    ├─→ failed
                                                           │                    └─→ escalated
                                                           ├─→ escalated ──┬─→ queued
                                                           │              ├─→ cancelled
                                                           │              └─→ failed
                                                           ├─→ needs_clarification ─┬─→ queued
                                                           │                        └─→ cancelled
                                                           └─→ failed

 completed ──→ archived
 failed ──→ archived
 cancelled ──→ archived
```
