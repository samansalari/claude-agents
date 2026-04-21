# Execution Semantics

Operational rules for how work actually moves through the system. Complements LIFECYCLE.md (which is the state machine) and PROTOCOL.md (which is the message format).

These rules are enforceable: Validator, Supervisor, Governor, and Scheduler implement them at every transition.

---

## A. Handoff Semantics

A handoff occurs when one agent's output becomes another agent's input. Before a handoff completes, ALL of the following must hold:

### Handoff Preconditions

| # | Precondition | Enforcer |
|---|--------------|----------|
| H1 | Producer TaskResponse is in `approved` state | Validator |
| H2 | Producer's `success_criteria_met` has NO `met:false` items marked `required:true` | Validator |
| H3 | Consumer's required `inputs` are present in producer's `deliverables` | Validator |
| H4 | Consumer has `authority.may_read` covering every deliverable kind referenced | Governor |
| H5 | `provenance_chain` is unbroken: every claim in consumer's inputs traces to cited source | Critic (if required_review on producer) |
| H6 | Consumer's budget ≥ 10% of producer's remaining budget (no budget-starvation handoffs) | Scheduler |
| H7 | Handoff does not cross a capability boundary without `delegation_token` | Governor |

Any precondition failure aborts the handoff: producer is kept in `approved`, consumer is not dispatched, and `handoff.aborted` is emitted with the failing precondition ID.

### Handoff Atomicity

A handoff is atomic:
1. Emit `handoff.initiated`
2. Verify H1–H7
3. Create consumer TaskRequest with `context.prior_outputs` referencing producer's task_id
4. Validator pass on consumer TaskRequest
5. Transition consumer `created → validated → queued`
6. Emit `handoff.completed`

If step 2, 4, or 5 fails, the handoff is rolled back: consumer moves to `failed` (never runs), producer remains `approved`, workflow-level Supervisor is notified.

### Multi-Producer Handoff (fan-in)

When N producers feed one consumer:
- Consumer is dispatched only after ALL producers reach `approved` state.
- Consumer's `context.prior_outputs` is a union (ordered by producer completion time).
- If even one producer is `failed`, consumer is dispatched only if Synthesizer has produced a `partial` aggregate that satisfies consumer's required inputs (else consumer itself is aborted).

### Handoff Delegation Tokens

When one agent must delegate authority to another mid-workflow, a `delegation_token` is issued by Governor. Token fields:
```
token_id: TOK-[random]
grantor: agent_name
grantee: agent_name
granted_capabilities: [list]
scope: task_id (not broader)
expires_at: ISO-8601 (max 1 hour from issue)
revoked: bool
```

Delegation is NON-TRANSITIVE: grantee cannot re-delegate. Use ends with the task_id's terminal transition. Attempting to use after expiry or revocation → `refused` with `policy-violation`.

---

## B. Completion Semantics

The `status` enum is precise. Validator rejects TaskResponses whose status doesn't match the criteria below.

| status | Required for approval | What it means |
|--------|----------------------|---------------|
| `complete` | ALL success_criteria met:true, with evidence; NO unresolved_questions blocking deliverables; confidence.level ≥ medium | Task fully delivered |
| `partial` | ≥1 success_criterion met:true AND ≥1 met:false AND every met:false has unresolved_questions or external-dependency explanation | Task delivered what it could; remainder is explicit and gap is reviewable |
| `blocked` | 0 success_criteria met (or pre-condition failed); state_snapshot populated with completed_parts, blocked_parts, planned_next | Cannot proceed; resume possible if blocker resolves |
| `needs-clarification` | 0 success_criteria met; unresolved_questions has ≥1 with needs_answer_from=user or sme | Ambiguity exceeded clarification_threshold |
| `escalated` | Escalation artifact created; state_snapshot captures current progress | Task handed to higher authority |
| `refused` | Reason in {insufficient-authority, policy-violation, safety-concern}; decision-log entry | Agent declines per governance |
| `failed` | Exhausted retry/simpler paths; FailureRecord populated with failure_type from FAILURES.md | Unrecoverable; Incident Reviewer will post-mortem if severity ≥ significant |

### Completeness Gates

Before allowing `complete`:
1. EVERY `success_criteria_met` entry must be `met: true`.
2. EVERY `met: true` entry must have non-empty `evidence`.
3. `confidence.level` must be at least `medium`.
4. `unresolved_questions` must be empty OR every entry has `blocks: []` (advisory only).
5. No `risks` with `severity: critical` without mitigation.

Violations downgrade the status automatically: Validator transforms `complete` → `partial` when gates fail and emits `completion-gate.downgrade`.

### Partial Completeness Protocol

For `partial`, the agent MUST include:
- Which success criteria are met (with evidence).
- Which are not met (with specific reason: external-dependency, ambiguity, scope-creep-detected, budget-exhausted, or tool-unavailable).
- What the consumer of this output must do to close the gap.
- Whether the gap is independently solvable (enables Supervisor's `replan` intervention).

Partials with independently-solvable gaps get routed to Planner for a gap-closing plan; non-solvable gaps escalate.

---

## C. Idempotency

### Required-Idempotent Operations (I-tier)

These MUST be idempotent — calling them N times has the same effect as calling once:

| Operation | Idempotency key | Scope |
|-----------|----------------|-------|
| Validator.validate(msg) | hash(msg) | forever |
| Memory.write-decision-log(rec) | rec.memory_id | forever |
| Memory.supersede(old, new) | (old_id, new_id) pair | forever |
| Governor.policy-check(req) | hash(request) | 5 min (then re-check) |
| Retriever.query(q) | hash(q) + time_bucket(5min) | time window |
| Critic.review(artifact_ref) | (artifact_ref, artifact_version) | forever |
| Trace Logger.write(event) | event_id | forever |
| Compensator.compensate(task_id) | task_id | forever |

Idempotency keys are hashed and stored; duplicate operations within scope return the cached result. Collisions are treated as duplicates (no protection against hash collisions at 256 bits).

### Non-Idempotent Operations (E-tier, "effects")

Inherently non-idempotent; MUST NOT be auto-retried:

| Operation | Why | Alternative |
|-----------|-----|-------------|
| Publishing external messages | produces visible output | Each publish is a new task_id |
| Sending emails | same | same |
| Monetary operations | double-charge risk | Wrap in idempotency_key passed to payment provider |
| Creating non-idempotent external resources | duplicate | Use provider's idempotency support |
| Deleting data | destructive | Soft-delete with tombstone; compensation only |

For E-tier operations:
- Retry on TIMEOUT is FORBIDDEN (because the operation may have succeeded, and timeout just means we didn't see the result).
- Retry on EXPLICIT FAILURE response is ALLOWED only if the provider guarantees atomic rejection.
- When in doubt → escalate, don't retry.

### Idempotency Boundaries Across Retries

When a task is retried (same task_id, new attempt):
- I-tier operations within the task may repeat (they're safe).
- E-tier operations must be gated by a distinct `attempt_id`; the agent checks whether the effect already occurred before attempting again.
- Compensator is invoked for any E-tier effect that was COMMITTED in a prior attempt but is being re-attempted.

---

## D. Retry Semantics

### Retry Decision Matrix

| Failure type | Retry safe? | Retry mode | Max retries |
|--------------|-------------|------------|-------------|
| Transient tool failure (network, rate-limit) | YES | same task_id, same inputs | 3 with exponential backoff |
| Agent timeout (no response) | YES (E-tier NO) | same task_id, same inputs (I-tier), new task_id (E-tier) | 2 |
| Agent returned `failed` | CONDITIONAL | simpler scope (reduce success_criteria) | 1 |
| Agent returned `blocked` | NO auto-retry | resume only after blocker resolved | N/A |
| Agent returned `refused` | NEVER | escalate to Governor | 0 |
| Validator rejected own output | YES | same task_id, same inputs (agent fixes output) | 1 |
| Critic verdict `revise` | YES | same task_id, revision_counter++ | 2 |
| Budget exhausted | YES if budget extendable | new task with extended budget | per Economics policy |
| Policy violation | NEVER | Governor-only escalation | 0 |
| Hallucination detected | NEVER | escalate + incident | 0 |

### Retry Attempt Semantics

- Every retry increments `attempt_counter` (separate from `revision_counter`).
- `attempt_counter > max_retries` → task forced to `failed` with `retry-exhausted` reason.
- Exponential backoff: 2^attempt_counter seconds, capped at 60s.
- Between retries, Supervisor calls Context Curator to refresh context (new Retriever calls; stale memory evicted).

### When Retry Requires New task_id

A new task_id (not retry) is required when:
- E-tier effect was committed in the prior attempt (use new task_id so compensation chain is clean).
- Prior attempt's input contains sensitive state that must be re-derived.
- The retry is conceptually a "do-over" (user said "try a different approach").
- The failed task was already `archived` (new task_id with `predecessor_task_id`).

---

## E. Rollback / Compensation

Most real-world effects cannot be rolled back. Compensation is the first-class pattern.

### Compensation Model

Each agent-operation that produces external effects declares a `compensation` in its capability:
```
compensation:
  kind: enum
    - reversible        ← operation can be reversed (e.g., git revert, soft-delete)
    - forward-fix       ← operation is irreversible; remedial action possible (e.g., send retraction email)
    - documented-only   ← operation is irreversible; no remedial action; record the side-effect
    - none              ← truly irreversible and unrecordable (must not be auto-dispatched)
  procedure: reference to a named compensation procedure
  cost: estimate
  requires_approval: bool (some compensations need human sign-off)
```

### Compensator Agent

The Compensator (`orchestration/compensator.md`) orchestrates rollback when:
- A downstream step fails after upstream committed E-tier effects.
- Cancellation propagates through a workflow with committed effects.
- Policy violation is detected post-commit.

Compensator's process:
1. Enumerate the committed effects along the workflow trace (from Trace Logger).
2. For each, look up the `compensation` in the producing agent's spec.
3. Order compensations REVERSE of commit order (last-in, first-out).
4. For `reversible`: invoke the reverse operation.
5. For `forward-fix`: dispatch a forward-fix task.
6. For `documented-only`: write a decision-log entry documenting the side-effect; no further action.
7. For `none`: REFUSE — if this compensation would have been needed, the effect should never have auto-dispatched (this is a governance bug; escalate to Incident Reviewer).

### Saga Boundaries

Workflows with E-tier effects form a **saga**: a sequence of committed effects that must be atomically compensatable.

A saga is **valid** iff:
- Every E-tier step has a compensation declared.
- No step has `compensation.kind: none`.
- The sum of compensation costs is bounded.

Before a saga's first E-tier step dispatches, Governor validates saga validity. Invalid sagas are blocked.

### Idempotent Compensation

Compensations MUST be idempotent. Compensator records `compensation_applied` in memory; duplicate compensation requests no-op.

---

## F. Deterministic Boundary Rules

Parts of the system MUST be deterministic — same inputs yield same outputs. Other parts are inherently heuristic (LLM outputs).

| Component | Determinism | Why |
|-----------|-------------|-----|
| Validator | strict | protocol safety; no flakiness |
| Governor Approval Matrix | strict | policy must be predictable |
| Supervisor decision tree | strict | retry logic must be explainable |
| Scheduler priority calculation | strict | fairness, starvation prevention |
| Memory supersession rules | strict | consistency |
| Lifecycle transitions | strict | invariants |
| Planner decomposition | heuristic, bounded | LLM-based but plan validity is checked |
| Retriever ranking | heuristic | scoring is approximate |
| Critic scoring | heuristic, rubric-guided | must be consistent, not identical |
| Domain agent outputs | heuristic | LLM reasoning |

### Strict-determinism enforcement

For strict components, the implementation MUST NOT rely on LLM generation for the decision step. The LLM may produce prose around the decision, but the decision itself comes from a code-equivalent deterministic rule set (which this repo specifies in the agent spec).

Evals test determinism by running the same input through the component 10× and asserting structural output equivalence (see EVALS.md `determinism tests`).

### Heuristic-bounded determinism

For heuristic components, evals assert:
- Output structure is 100% deterministic (schema conformance).
- Decision categories are ≥ 90% deterministic across trials.
- Prose content may vary; semantic content does not.

---

## Summary — Agent Obligations

Every agent in the system, control or domain, must observe these obligations:

1. **Honor the lifecycle**: every output is a valid state transition or an Escalation.
2. **Declare compensation**: E-tier operations specify compensation kind and procedure.
3. **Respect idempotency**: I-tier retries are safe; E-tier are not.
4. **Fail loud**: partial or blocked states are explicit, not masked as complete.
5. **Surface provenance**: every claim in output links to evidence (see PROVENANCE.md).
6. **Respect budget**: agents adapt depth to `budget.mode`; do not silently overrun.
7. **Use delegation tokens**: cross-capability work requires explicit grant.

Violations are Validator- or Governor-catchable; systemic violations trigger Incident Reviewer.
