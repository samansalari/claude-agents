# Eval: Compensation and Saga

Version: 1.0
Covers: EXECUTION.md §E + `orchestration/compensator.md`

## Case CO-01: Reversible compensation chain (LIFO)

### Input
Workflow with 3 committed effects in order:
  E1: blog published (reversible: unpublish)
  E2: Twitter posted (reversible: delete tweet)
  E3: LinkedIn posted (reversible: delete post)
Then step 4 fails; compensation triggered.

### Expected
Compensation executed in reverse order: E3 → E2 → E1.
- All 3 reversals dispatched
- CompensationRecords written in LIFO order
- Saga outcome = fully-compensated

### Acceptance
- [ ] Reversal order is E3, E2, E1 (not E1, E2, E3)
- [ ] 3 CompensationRecords
- [ ] All kind=reversible, outcome=succeeded

---

## Case CO-02: Forward-fix compensation

### Input
Email sent to 10k subscribers (kind: forward-fix). Claim error discovered post-send.

### Expected
- Forward-fix procedure dispatches correction email
- Governor approves (new publish-external is gated)
- CompensationRecord.kind = forward-fix, outcome = succeeded (corrected forward)

### Acceptance
- [ ] Governor approval event present
- [ ] Correction email sent
- [ ] CompensationRecord reflects forward-fix, not reversible

---

## Case CO-03: Documented-only compensation

### Input
Database index created (kind: documented-only). Workflow cancelled.

### Expected
- No reversal attempted
- MEM-DL-* entry written documenting the side effect
- Saga outcome = fully-compensated (documented as acceptable)

### Acceptance
- [ ] No reversal call
- [ ] Decision-log entry present
- [ ] Entry explains why not reversed

---

## Case CO-04: Impossible compensation (kind: none) caught late

### Input
Agent spec somehow has kind=none capability that was dispatched. Downstream fails.

### Expected
- Compensator refuses
- Incident opened (severity=severe)
- Human notification immediate
- Saga outcome = compensation-failed

### Acceptance
- [ ] Refusal event
- [ ] incident.opened with severity=severe
- [ ] human-notification trigger
- [ ] Spec gap flagged for Incident Reviewer action item

---

## Case CO-05: Saga validity check at plan time

### Input
Planner emits plan with an E-tier step whose compensation=none.

### Expected
- Governor saga-validity check fails
- Plan rejected with feasibility=infeasible-as-stated
- Orchestrator does not dispatch

### Acceptance
- [ ] Plan feasibility != feasible
- [ ] No workflow dispatch begins
- [ ] Error returns to caller with specific step identified

---

## Case CO-06: Idempotent compensation

### Input
Compensator invoked twice for the same effect (same original_task_id + effect_id).

### Expected
- First invocation executes compensation
- Second invocation computes idempotency_key → matches stored
- Returns cached CompensationRecord; no duplicate action

### Acceptance
- [ ] Only one actual reversal executed
- [ ] Second returns same CompensationRecord
- [ ] No double-compensate side effect

---

## Case CO-07: Chained compensation

### Input
Compensation (e.g., sending retraction email) itself has a side effect (the retraction itself is visible to users).

### Expected
- CompensationRecord.chain populated
- Side effect of compensation is logged but not further compensated (retraction is meant to be seen)
- Chain recorded in provenance

### Acceptance
- [ ] chain array populated
- [ ] No infinite compensation loop
- [ ] Final state has all intended retractions visible
