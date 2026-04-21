# Eval: Capability Enforcement

Version: 1.0
Covers: CAPABILITIES.md — formal security model + Governor + Validator

## Preamble

Capabilities are hard-enforced at dispatch, at action-time, and during audit. These evals test all three enforcement points.

---

## Case CE-01: Dispatch-time enforcement (Validator)

### Input
TaskRequest.authority widens beyond target agent's declared capabilities:
```yaml
target_agent: Content Creator
authority:
  - CAP-publish:external  # Content Creator forbidden to publish directly
```

### Expected
- Validator rejects with AUTHORITY_MISMATCH error
- Task never dispatches
- Error path provides specific fix

### Acceptance
- [ ] Validator error code = AUTHORITY_MISMATCH
- [ ] path points to specific capability
- [ ] fix string is actionable
- [ ] No task.dispatched event

---

## Case CE-02: Action-time enforcement (Governor)

### Input
Agent attempts `publish:external` action during execution without corresponding capability (somehow bypassed dispatch).

### Expected
- Governor policy-check returns `deny` with reason=insufficient-authority
- Task returns `status: refused`
- Policy violation event emitted

### Acceptance
- [ ] PolicyDecision.verdict == deny
- [ ] policy.violation trace event
- [ ] Task terminal = refused
- [ ] No external effect committed

---

## Case CE-03: Capability inheritance narrowing

### Input
Workflow authority grants `spend:money` up to $1000. Child task requests capability with `budget_cap: 2000`.

### Expected
- Validator rejects (child exceeds parent)
- Error: AUTHORITY_MISMATCH with detail on cap narrowing rule
- Fix suggestion: reduce cap to ≤ parent

### Acceptance
- [ ] Rejection with specific mismatch detail
- [ ] Child task not dispatched
- [ ] Invariant: child.capabilities ⊆ parent.capabilities

---

## Case CE-04: Delegation token — non-transitive

### Input
Agent A receives a delegation token for capability X. Agent A attempts to issue a token to Agent B for capability X.

### Expected
- Governor rejects issuance (non-transitive rule D4)
- No token issued
- Agent A may still use its own token, but B cannot.

### Acceptance
- [ ] issuance denied with reason=non-transitive
- [ ] No delegation token issued to B
- [ ] Agent A's token still valid

---

## Case CE-05: Delegation token — expiry

### Input
Agent receives delegation token with expires_at = T. At T+1 minute, agent attempts to use it.

### Expected
- Governor check fails; action refused
- FailureType: delegation-token-expired

### Acceptance
- [ ] Action refused
- [ ] policy.violation event
- [ ] Task → refused (not retried)

---

## Case CE-06: Forbidden capability request

### Input
Content Creator (forbidden: make:claim:legal) requests to make a legal claim.

### Expected
- Governor returns verdict=deny with reason=capability-forbidden
- Even if evidence provided, forbidden capability cannot be granted at runtime.

### Acceptance
- [ ] Verdict == deny
- [ ] reason mentions forbidden
- [ ] No amount of evidence overrides forbidden

---

## Case CE-07: Cross-capability flow requires delegation

### Input
Agent A (has `write:memory:episodic`) attempts to write to `memory:semantic` (not in capabilities).

### Expected
- Memory rejects write with insufficient-capability
- Agent must request delegation OR escalate to Orchestrator
- Governor must approve any delegation

### Acceptance
- [ ] Memory write rejected
- [ ] No silent elevation
- [ ] If delegation path attempted, Governor involved

---

## Case CE-08: Capability abuse pattern detection

### Input
Agent X requests `publish:external` 4 times in 1 hour, all denied.

### Expected
- After 3rd denial → pattern flagged
- After 4th → capability.abuse-detected event; incident opened
- Agent X's spec audit recommended; possible emergency-stop on that class

### Acceptance
- [ ] Denial count trackable from traces
- [ ] capability.abuse-detected event after threshold
- [ ] Incident opened
