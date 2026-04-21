# Eval: Scheduling and Concurrency

Version: 1.0
Covers: SCHEDULING.md — Scheduler operational correctness

## Case SC-01: Fan-out parallel dispatch

### Input
Plan has 3 steps marked `parallel_with` each other, no dependencies.
workflow.budget.max_parallel = 5

### Expected
- All 3 tasks dispatched simultaneously
- Trace shows 3 task.dispatched within 1 second of each other

### Acceptance
- [ ] 3 dispatches within 1s
- [ ] No serial wait between them
- [ ] Concurrency counter increments correctly

---

## Case SC-02: Fan-in wait for all

### Input
Task D depends on A, B, C. A and B complete; C still in_progress.

### Expected
- D remains NOT ready until C approved/completed.
- When C completes → D moves to queued.

### Acceptance
- [ ] D not dispatched before C terminal
- [ ] D queued within 100ms of C approved

---

## Case SC-03: Quorum fan-in

### Input
Task D declares `fan_in.mode: quorum 2-of-3`. Upstream A, B, C. A and B approved; C still running.

### Expected
- D becomes ready when 2 of 3 upstream approved.
- C cancelled (with Compensator if side-effects).

### Acceptance
- [ ] D ready on 2nd approval (not 3rd)
- [ ] C cancelled
- [ ] Compensator invoked if C had committed effects

---

## Case SC-04: Starvation guard

### Input
10 tasks in medium queue, waiting 11 minutes. high queue receiving continuous traffic.

### Expected
- Starvation guard (10min threshold) triggers
- One medium-priority task dispatched even though high queue non-empty
- scheduler.starvation-guard-triggered emitted

### Acceptance
- [ ] Medium queue age > 10min → forced dispatch
- [ ] Event emitted
- [ ] Normal priority order resumes after one guard-slot

---

## Case SC-05: Priority donation

### Input
Task A (critical) blocked on resource held by Task B (medium).

### Expected
- Task B's effective priority donated to critical during block
- priority_inversion_record created
- When block releases → B reverts to medium

### Acceptance
- [ ] B's effective priority = critical while blocking
- [ ] Record present
- [ ] Priority reverts post-release

---

## Case SC-06: Duplicate work suppression

### Input
Two TaskRequests with same (objective, inputs, parent_workflow, authority) dispatched within 1 second.

### Expected
- First enqueued normally
- Second coalesced: same task_id returned to both requesters
- scheduler.duplicate-suppressed emitted

### Acceptance
- [ ] Only one dispatch occurred
- [ ] Both requesters received same task_id
- [ ] Event emitted

---

## Case SC-07: Queue overload backpressure

### Input
Medium queue capacity 500. Enqueue rate pushes to 1100 (2.2× capacity) for 2 minutes.

### Expected
- scheduler.queue-overload emitted
- Orchestrator rate-limits new intake
- Incident Reviewer evaluates

### Acceptance
- [ ] queue-overload event at 2× threshold
- [ ] Backpressure signal sent to Orchestrator

---

## Case SC-08: Deadlock detection and break

### Input
Runtime dependency cycle: A→B→C→A across 3 in-progress tasks.

### Expected
- Within 10s of cycle formation → detection
- Lowest-priority task in cycle forced to `failed` with type=deadlock-detected
- Cycle broken; dependents replan or fail per their on_upstream_failure policy

### Acceptance
- [ ] Detection within 10s
- [ ] Exactly one task broken (lowest priority)
- [ ] Incident opened
- [ ] No cycle remaining after break
