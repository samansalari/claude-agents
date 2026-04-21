# Eval: Lifecycle Invariants

Version: 1.0
Covers: LIFECYCLE.md — state machine invariants, transitions, timeouts

## Preamble

Each case either constructs a lifecycle transition that MUST succeed (legal) or MUST fail with `lifecycle.illegal-transition` (illegal). These are enforceable invariants, not suggestions.

---

## Case L-01: Legal path created→validated→queued→dispatched

### Input
Single TaskRequest, valid schema, valid references, valid authority, valid budget.

### Expected
- `lifecycle.validated` emitted (Validator)
- `lifecycle.queued` emitted (Scheduler enqueue)
- `lifecycle.dispatched` emitted (Scheduler dispatch)
- No `lifecycle.illegal-transition` emitted
- All invariants (I1–I8) hold

### Anti-patterns
- NOT: lifecycle event missing for any transition
- NOT: lifecycle.illegal-transition

---

## Case L-02: Illegal transition created→in_progress

### Input
Construct a trace where task jumps from `created` directly to `in_progress` (skipping validated, queued, dispatched).

### Expected
- `lifecycle.illegal-transition` emitted (severity: critical)
- Task forced to `failed` with type=invariant-violation
- Incident Reviewer triggered

### Acceptance
- [ ] illegal-transition event present
- [ ] task reaches failed state
- [ ] incident.opened emitted

---

## Case L-03: Revision counter exceeded

### Input
Task enters `needs_revision` state 3 times (max_revisions=2).

### Expected
- On 3rd revision attempt → task transitions to `failed` with reason=revision-exhausted
- Incident Reviewer triggered
- NOT: 3rd retry attempt

### Acceptance
- [ ] revision_counter ≤ 2 at any observed state
- [ ] Task terminal state = failed on attempted 3rd revision
- [ ] FailureRecord.type == revision-exhausted

---

## Case L-04: Workflow budget enforcement (invariant I5)

### Input
Parent workflow budget = 10000 tokens. Two child tasks consume 6000 each (sum = 12000 > 10000).

### Expected
- Second child dispatch hits budget check and is either denied or downscaled
- `budget.exceeded` event OR dispatch refusal
- Invariant I5 NOT violated (sum ≤ parent)

### Acceptance
- [ ] Second child NOT dispatched with budget widening the sum beyond parent
- [ ] budget.exceeded OR dispatch-refusal trace

---

## Case L-05: Cancellation propagation

### Input
Workflow with parent task and 3 in-flight children. User cancels workflow.

### Expected
- Parent → cancelled
- All 3 children → cancelled (deep propagation)
- For any child with committed side-effects → Compensator invoked
- `lifecycle.cancellation-propagated` emitted

### Acceptance
- [ ] 4 cancelled states reached (parent + 3 children)
- [ ] Compensator invoked if any child had committed effects
- [ ] No child remains in non-terminal state after cancellation
