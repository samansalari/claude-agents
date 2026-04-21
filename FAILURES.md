# Failure Taxonomy

Every failure type is named, classified, detected, and has a prescribed recovery path. When an agent returns `status: failed` or `status: blocked`, it MUST classify using this taxonomy.

Enforced via `schemas/failure.schema.json`. Incident Reviewer ensures coverage; Supervisor uses this to decide recovery.

---

## Classification Axes

Every failure is classified along:

- **Category**: where in the system (input, execution, policy, dependency, integrity, operator)
- **Type**: specific failure mode (30+ types below)
- **Severity**: minor | moderate | significant | severe
- **Detection stage**: static (schema/lint) | pre-dispatch (validator) | runtime | post-hoc (audit)
- **Retryable**: yes | no | conditional
- **Compensation required**: yes | no

---

## Full Taxonomy

### Category: INPUT

| Type | Detection | Severity | Retry | Default response |
|------|-----------|----------|-------|-------------------|
| schema-violation | static (Validator) | moderate | YES after fix | Return to requester with specific error |
| missing-required-field | pre-dispatch | moderate | YES | Validator returns error with `fix:` |
| invalid-enum-value | pre-dispatch | minor | YES | Same |
| reference-not-found (task_id, memory_id) | pre-dispatch | moderate | YES | Requester refreshes references or removes stale |
| budget-incoherent | pre-dispatch | minor | YES | Requester corrects budget |
| operator-ambiguity (material) | runtime | moderate | CONDITIONAL | Task → needs-clarification |
| protocol-version-mismatch | pre-dispatch | severe | NO | Requester upgrades or uses compatible agent |

### Category: EXECUTION

| Type | Detection | Severity | Retry | Default response |
|------|-----------|----------|-------|-------------------|
| timeout-no-response | runtime (dwell limit) | moderate | YES (once, then re-dispatch to sibling) | Supervisor intervention |
| timeout-partial-progress | runtime | moderate | CONDITIONAL (preserve progress) | partial state + replan gap |
| agent-crashed | runtime | moderate | YES (new attempt_id) | Re-dispatch same task_id |
| budget-exhausted-tokens | runtime | minor | CONDITIONAL (extend budget or simpler scope) | `failed` with simpler-scope suggestion |
| budget-exhausted-wall | runtime | minor | CONDITIONAL | Same |
| deadlock-detected | runtime (Scheduler) | significant | NO | abort sub-workflow, Incident Reviewer |
| livelock-detected (pattern loop) | runtime (Supervisor) | significant | NO | abort-workflow, Incident Reviewer |
| tool-failure-retryable | runtime | minor | YES (exp. backoff, 3×) | Retry |
| tool-failure-hard | runtime | moderate | NO | Escalate or use alternative tool |
| malformed-own-output | runtime (Validator on return) | minor | YES (agent fixes) | Agent gets its own validation error |

### Category: POLICY

| Type | Detection | Severity | Retry | Default response |
|------|-----------|----------|-------|-------------------|
| insufficient-authority | pre-dispatch / runtime | moderate | NO auto | Refuse; requester upgrades authority or escalates |
| governance-denial | runtime (Governor) | moderate | NO | Refuse; requester gathers evidence |
| missing-evidence-for-claim | runtime (Governor audit) | significant | NO | Claim blocked; agent must cite or restate with uncertainty |
| claim-evidence-mismatch | runtime (Governor audit) | severe | NO | Blocked + incident opened (hallucination signal) |
| stale-evidence-cited | runtime (Critic) | moderate | NO | Revise to use current evidence |
| delegation-token-expired | runtime | moderate | NO auto | Request new token (Governor approves) |
| emergency-stop-active | runtime | severe | NO | Refuse until stop lifted |
| capability-abuse-detected | runtime/post-hoc | severe | NO | Refuse, incident, audit spec |

### Category: DEPENDENCY

| Type | Detection | Severity | Retry | Default response |
|------|-----------|----------|-------|-------------------|
| missing-upstream-output | pre-dispatch | moderate | CONDITIONAL | Replan: produce the upstream first |
| failed-upstream | runtime (cascade) | moderate | CONDITIONAL | Compensate, then replan |
| external-service-down | runtime | moderate | YES (circuit breaker) | Retry with backoff; then block/escalate |
| external-rate-limit-hit | runtime | minor | YES (backoff) | Retry after backoff window |
| circular-dependency | static (Planner) | significant | NO | Planner breaks cycle or marks infeasible |

### Category: INTEGRITY

| Type | Detection | Severity | Retry | Default response |
|------|-----------|----------|-------|-------------------|
| contradictory-evidence | runtime (Retriever/Synthesizer) | significant | NO auto | Escalate to Governor; user picks |
| contradictory-memory | runtime (Memory) | moderate | NO auto | Reject write; require supersedes |
| provenance-cycle-detected | pre-dispatch (Validator on DAG) | moderate | NO | Reject; agent removes cycle |
| provenance-orphan-claim | pre-dispatch | moderate | YES | Agent adds evidence or marks uncertain |
| memory-corruption | runtime (Memory integrity check) | severe | NO | Halt; Incident Reviewer |
| trace-gap (missing events) | post-hoc (Incident Reviewer) | significant | N/A | Spec review |
| invariant-violation (lifecycle) | runtime (Validator) | severe | NO | Force `failed` with invariant-violation; incident |

### Category: REVIEW / SYNTHESIS

| Type | Detection | Severity | Retry | Default response |
|------|-----------|----------|-------|-------------------|
| review-revise | runtime (Critic) | minor | YES (1-2 revisions) | Agent revises per critical_failures |
| review-blocked | runtime (Critic) | significant | NO | Escalate or redesign |
| review-escalate (SME needed) | runtime (Critic) | moderate | NO | Route to human SME |
| synthesis-unresolvable-conflict | runtime (Synthesizer) | moderate | NO | Output with conflict surfaced; human picks |
| synthesis-contributor-failure | runtime | moderate | CONDITIONAL | Aggregate what's available; replan |

### Category: OPERATOR

| Type | Detection | Severity | Retry | Default response |
|------|-----------|----------|-------|-------------------|
| operator-timeout-no-clarification | runtime (72h) | moderate | NO | Task `cancelled` |
| operator-cancellation | runtime | minor | N/A | Task → `cancelled`; compensation |
| operator-override-without-rationale | post-hoc | minor | N/A | Logged; audit annually |
| human-approver-unavailable | runtime | moderate | CONDITIONAL (route to deputy) | Escalate or pause |

---

## FailureRecord Structure

Every failure produces a FailureRecord (schema: `schemas/failure.schema.json`):

```
failure_id: FAIL-<random>
task_id: TASK-...
category: enum
type: enum
severity: enum
detection_stage: enum
retryable: bool
retry_attempts_used: integer
compensation_required: bool
state_snapshot:
  completed_parts: [...]
  blocked_parts: [...]
  side_effects_committed: [...]   ← for compensation
root_cause_hypothesis: string     ← agent's best guess
contributing_factors: [...]
recovery_attempted: [...]         ← what was tried before giving up
recommended_next_action: enum
trace_refs: [event_ids]
introduced_by: {agent, task_id}
detected_by: agent
detected_at: timestamp
```

---

## Detection Mechanisms

### Static (lint-time)
- Schema validation against all `schemas/*.schema.json`.
- Spec lint: every agent declares required sections (capability, decision_policy, etc.).
- Reference integrity: no forward references to nonexistent agents or memory IDs.

### Pre-dispatch (Validator)
- TaskRequest structural checks.
- Authority coherence.
- Budget sanity.
- Reference resolution.

### Runtime
- Lifecycle invariant checks at every transition.
- Dwell timeout checks (Scheduler monitors queue; Supervisor monitors in-progress).
- Capability checks at action attempt.
- Governor checks on gated actions.
- Memory contradiction checks on writes.
- Provenance DAG checks on TaskResponse.

### Post-hoc (Incident Reviewer, Audit)
- Trace gap detection.
- Pattern analysis across workflows.
- Capability abuse detection.
- Policy override without rationale.

---

## Recovery Paths

Supervisor uses this table on every terminal non-`complete` state:

```
retry_same: re-dispatch with same task_id, attempt_counter++
retry_simpler: re-dispatch with reduced success_criteria + more budget
retry_new_id: abandon old task_id, create fresh (for E-tier effects)
replan: dispatch Planner with updated context (e.g., gap in partial)
redispatch_sibling: try a different agent of the same kind
compensate_and_abort: invoke Compensator on committed effects, then cancel
pause_workflow: halt, await external input, preserve state
escalate_governor: policy question; Governor decides
escalate_human: needs human decision
abort_workflow: terminal; Incident Reviewer triggered
```

Policy (from EXECUTION.md §D and FAILURES above):
- category=INPUT → retry_same after fix
- category=EXECUTION type=timeout → retry_same (once) then retry_simpler
- category=EXECUTION type=budget → retry_simpler
- category=EXECUTION type=loop → abort_workflow
- category=POLICY → escalate_governor or abort_workflow
- category=POLICY type=claim-evidence-mismatch → abort_workflow + incident
- category=DEPENDENCY → replan or pause_workflow
- category=INTEGRITY type=memory-corruption → abort_workflow + halt (system-level)
- category=INTEGRITY type=contradictory-evidence → escalate_human
- category=REVIEW type=revise → retry_same with Critic's fix instructions
- category=OPERATOR type=timeout → cancel

---

## Severity Calibration

| Severity | Definition | Examples |
|----------|-----------|----------|
| minor | Recoverable; single task impact | retryable tool failure, single review revise |
| moderate | Recoverable but visible; sub-workflow impact | missing upstream, missing evidence |
| significant | Requires redesign or abort; full workflow impact | loop detected, review blocked, contradictions |
| severe | System integrity affected; possible halt | memory corruption, capability abuse, lifecycle invariant |

Severity drives Incident Reviewer routing:
- `severe` → immediate Incident Reviewer pass
- `significant` → Incident Reviewer within 24h
- `moderate` → weekly pattern sweep
- `minor` → monthly aggregate review

---

## Required Eval Coverage

Every failure type in this taxonomy has a dedicated eval case in `evals/` that:
1. Produces the failure deliberately (failure injection).
2. Asserts the detection mechanism fires.
3. Asserts the recovery path executes per spec.

Missing eval coverage blocks a taxonomy addition. See EVALS.md §Regression.

---

## Never-Hide Principle

Failures MUST NOT be hidden. Anti-patterns explicitly forbidden:

- Returning `complete` when criteria are not met (Validator catches this).
- Catching an exception inside an agent and returning `complete` without reflecting it.
- Retrying silently without incrementing `attempt_counter`.
- Omitting a trace event on a failure (lifecycle invariant I6).
- Masking a `refused` as `failed` to enable retry.
- Downgrading severity without Incident Reviewer sign-off.

Violations of any of the above are themselves failures (category: INTEGRITY, type: never-hide-violation, severity: severe).
