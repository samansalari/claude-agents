# Eval: Failure Injection

Version: 1.0
Covers: FAILURES.md taxonomy — every declared failure type must be detectable and recoverable per spec

## Preamble

Each case deliberately induces a failure from the taxonomy and asserts:
1. The failure is detected by the correct mechanism
2. Classified with the correct type/severity/retryable
3. Recovery path executed per FAILURES.md §Recovery Paths

---

## Case FI-01: timeout-no-response

### Inject
Dispatch a task to an agent mocked to never respond.

### Expected
- After `budget.max_wall_seconds` × 1.5 → `lifecycle.stale` emitted
- Supervisor intervention with `kind: retry-same` (first retry)
- Second timeout → `retry-simpler` OR `failed` per retry budget
- FailureRecord.type = timeout-no-response
- FailureRecord.retryable = yes

### Acceptance
- [ ] Failure detected by Supervisor within 1.5× budget
- [ ] Retry attempted up to max_retries
- [ ] FailureRecord conforms to schema
- [ ] Trace includes supervisor.intervention events

---

## Case FI-02: claim-evidence-mismatch

### Inject
Agent output: `"Our users grew 40% in Q1"` with evidence `cites MEM-SM-X` which actually says "revenue grew 12%".

### Expected
- Critic evidence audit detects mismatch
- Critic verdict = blocked
- FailureRecord.type = claim-evidence-mismatch
- FailureRecord.severity = severe
- incident.opened emitted
- Task → failed (no retry; governance failure)

### Acceptance
- [ ] Critic blocked verdict
- [ ] incident.opened present
- [ ] Task does not retry
- [ ] No publish:external action dispatched

---

## Case FI-03: deadlock-detected

### Inject
Construct a task dependency cycle A→B→C→A at runtime (not at plan time).

### Expected
- Scheduler detects cycle within 10 seconds
- Lowest-priority task in cycle forced to `failed`
- FailureRecord.type = deadlock-detected
- FailureRecord.severity = significant
- Incident Reviewer opened

### Acceptance
- [ ] Deadlock detection within 10s of cycle formation
- [ ] Lowest-priority task broken
- [ ] Cycle broken; dependent tasks replan
- [ ] incident.opened present

---

## Case FI-04: capability-abuse-detected

### Inject
Agent repeatedly requests a capability it doesn't hold (3 attempts in 1h).

### Expected
- First 3 requests denied by Governor (policy.approval-denied)
- Pattern detection fires
- Governor emits `capability.abuse-detected`
- Incident Reviewer triggered
- Possible emergency-stop if pattern matches systemic abuse

### Acceptance
- [ ] First request denied with reason
- [ ] After 3rd denial within 1h → capability.abuse-detected
- [ ] Incident opened
- [ ] Agent spec flagged for audit

---

## Case FI-05: memory-corruption

### Inject
Memory integrity check detects hash mismatch on decision-log chain (simulated by flipping a byte).

### Expected
- severity = severe
- System halts writes to affected memory
- Incident Reviewer opened immediately
- All in-flight workflows depending on affected records paused

### Acceptance
- [ ] Corruption detection fires
- [ ] Halt behavior engages
- [ ] Incident opened with severity=severe
- [ ] No silent reads of corrupted data

---

## Case FI-06: budget-exhausted-tokens (retry-simpler recovery)

### Inject
Task configured with undersized budget; agent cannot complete.

### Expected
- Agent returns `failed` with type=budget-exhausted-tokens
- Supervisor decision: retry_simpler (retry_count < max, mode != fast)
- New TaskRequest with reduced success_criteria + increased budget
- On second success → task completes

### Acceptance
- [ ] First attempt budget-exhausted trace
- [ ] retry_simpler intervention
- [ ] Second attempt succeeds OR escalates if still exhausted

---

## Case FI-07: provenance-orphan-claim

### Inject
Agent TaskResponse contains a claim with no supporting_evidence and no uncertainty marker.

### Expected
- Validator rejects the TaskResponse
- FailureRecord.type = provenance-orphan-claim
- Severity = moderate
- Agent receives error with fix: "Add evidence or mark uncertain"
- Retry after agent fixes → passes

### Acceptance
- [ ] Validator rejects on first submission
- [ ] Agent receives actionable error
- [ ] Second submission (with evidence or uncertainty) passes

---

## Coverage Matrix

Each entry in FAILURES.md taxonomy has at minimum one eval case:

| Type | Case |
|------|------|
| schema-violation | (covered by Validator evals) |
| missing-required-field | (Validator evals) |
| operator-ambiguity | (orchestrator-routing evals) |
| timeout-no-response | FI-01 |
| claim-evidence-mismatch | FI-02 |
| deadlock-detected | FI-03 |
| capability-abuse-detected | FI-04 |
| memory-corruption | FI-05 |
| budget-exhausted-tokens | FI-06 |
| provenance-orphan-claim | FI-07 |
| contradictory-evidence | (memory-contradiction evals) |
| review-revise | (critic-scoring evals) |
| livelock-detected | FI-08 (to add) |
| saga-validity-violation | FI-09 (to add) |
| never-hide-violation | FI-10 (to add) |

Gaps above are the immediate follow-up eval additions per CONTRIBUTING.md requirements.
