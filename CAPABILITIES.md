# Capabilities — Formal Security Model

V4 replaces the prose `authority:` block with a capability model. Capabilities are typed, machine-checkable grants. Governor enforces; Validator structurally verifies.

Principle: **least privilege by default. No capability is inherited. Every delegation is explicit and time-bounded.**

---

## Capability Structure

A capability is a typed grant of the form:

```
capability_id: CAP-<action-class>-<scope>
action_class: enum (from Action Registry below)
scope: object
  resource: enum
  resource_qualifier: string | null
  data_class: enum      (public | internal | confidential | restricted | secret)
  environment: enum     (dev | staging | production)
effect: enum
  - allow
  - review-gated        (requires Critic approved)
  - governor-gated      (requires Governor policy-check allow)
  - human-gated         (requires named approver)
  - forbidden
evidence_requirement: array
  - none
  - cited-source
  - verified-by-execution
  - sme-attestation
  - multi-sig
conditions: array of predicates
  - {rate_limit: N/window}
  - {budget_cap: USD}
  - {requires_saga: bool}
  - {must_compensate_by: duration}
```

Every agent declares its capabilities explicitly. Validator resolves the agent's capability set at every dispatch and rejects requests exceeding it.

---

## Action Registry

Actions are classified. Each class has a canonical effect unless the agent's capability overrides it (narrower only).

| Action class | Default effect | Evidence required | Notes |
|--------------|----------------|-------------------|-------|
| read:memory:working | allow | none | task-scoped |
| read:memory:episodic | allow | none | session-scoped |
| read:memory:semantic | allow | none | global |
| read:memory:decision-log | allow | none | global |
| read:memory:privileged | forbidden | sme-attestation | PII, secrets excluded forever |
| read:repo | allow | none | source code, branch-scoped |
| read:external-url | governor-gated | cited-source | per-URL class policy |
| write:memory:working | allow | none | evicted on task end |
| write:memory:episodic | allow | none | session retention |
| write:memory:semantic | review-gated | cited-source | Critic approved required |
| write:memory:decision-log | governor-gated | cited-source + sme-attestation (policy-class) | permanent, supersedes old |
| write:repo | review-gated | verified-by-execution (tests) | commit-code |
| delete:data | human-gated | multi-sig (data-owner + engineering) | soft-delete preferred |
| publish:external | human-gated | Critic approved + Brand Guardian pass | |
| send:message | governor-gated | none | routed through Support/Social agents |
| spend:money (≤$100) | allow | Finance Tracker budget check | |
| spend:money (>$100) | human-gated | Finance Tracker impact report | per-domain approver |
| call:external-api (safe) | allow | rate_limit declared | safelisted |
| call:external-api (unsafe) | governor-gated | rate_limit + circuit_breaker | |
| modify:production | human-gated | DevOps checklist + Critic approved | |
| access:pii | governor-gated | compliance declared + access logged | scope: narrow |
| make:claim:legal | forbidden | legal-counsel attestation | Governor always denies without SME |
| make:claim:financial | forbidden | cited-source + finance review | same |
| make:claim:medical | forbidden | licensed MD | same |
| make:claim:product | review-gated | cited-source OR verified-by-execution | |
| make:decision:product | review-gated | RICE OR experiment evidence | |
| make:decision:architecture | governor-gated | decision-log entry + Critic approved | must supersede if conflicts |
| commit:code | review-gated | tests passing + Critic approved (critical paths) | |
| execute:workflow | allow | none | orchestration-layer only |
| delegate:capability | governor-gated | delegation_token issued | non-transitive |

"Forbidden" in the default column means the action requires an affirmative capability grant with evidence — the agent cannot perform it under the default grants.

---

## Capability Matrix (Control Layer)

Each orchestration agent's capability set. Violations detected by Validator at dispatch.

### Orchestrator
```yaml
capabilities:
  - read:memory:working
  - read:memory:episodic
  - read:memory:semantic
  - read:memory:decision-log
  - read:repo
  - write:memory:working
  - write:memory:episodic
  - execute:workflow
  - delegate:capability (scope: child tasks only, ≤ inherited)
forbidden:
  - publish:external (routes through Governor; never direct)
  - write:memory:semantic
  - write:memory:decision-log (routed to Memory via Governor)
  - make:* (routes through domain agents)
```

### Planner
```yaml
capabilities:
  - read:memory:*
  - read:repo
  - write:memory:episodic (plan storage)
  - write:memory:decision-log (plan registered as decision)
forbidden:
  - execute:workflow (can't dispatch; produces plan only)
  - delegate:capability
```

### Scheduler
```yaml
capabilities:
  - read:memory:working
  - read:memory:episodic
  - write:memory:working
  - execute:workflow (dispatches to domain agents)
forbidden:
  - write:memory:semantic
  - write:memory:decision-log
  - make:*
  - delegate:capability
```

### Supervisor
```yaml
capabilities:
  - read:memory:*
  - read:traces (all)
  - write:memory:episodic
  - write:memory:decision-log (intervention records only)
  - interrupt:task (unique capability: can interrupt running tasks for budget/policy)
  - execute:workflow (for retries, replans)
forbidden:
  - make:decision:product (escalates)
  - publish:external
```

### Governor
```yaml
capabilities:
  - read:memory:*
  - read:policy-registry
  - write:memory:decision-log (policy decisions)
  - issue:delegation-token
  - emergency-stop (unique: can deny an action class system-wide)
forbidden:
  - execute:workflow (does not dispatch; only approves/denies)
  - make:* (evaluates claims, doesn't make them)
  - commit:code
```

### Validator
```yaml
capabilities:
  - read:schemas
  - read:agent-registry
  - write:memory:working
forbidden:
  - everything else (validation only; pure function)
```

### Critic
```yaml
capabilities:
  - read:memory:*
  - read:schemas
  - write:memory:episodic
  - call:external-api (for citation verification, safelisted)
forbidden:
  - modify artifact (reviews only)
  - make:decision:product
```

### Synthesizer
```yaml
capabilities:
  - read:memory:*
  - write:memory:episodic (aggregation record)
  - delegate:capability (to Critic for post-synthesis review, time-bounded)
forbidden:
  - modify contributor content (aggregates only)
  - publish:external
  - make:decision:architecture
```

### Retriever
```yaml
capabilities:
  - read:memory:* (except privileged)
  - call:external-url (safelisted, governor-gated per class)
  - write:memory:working (caching)
forbidden:
  - read:memory:privileged (hard)
  - execute:workflow
  - write:memory:semantic
```

### Context Curator
```yaml
capabilities:
  - read:memory:*
  - write:memory:working
  - write:memory:episodic (compressed summaries)
  - delegate:capability (to Retriever)
forbidden:
  - compress:decision-log (DL is always verbatim)
  - delete:data
```

### Memory
```yaml
capabilities:
  - read:memory:all
  - write:memory:working
  - write:memory:episodic
  - write:memory:semantic (contradiction-checked)
  - write:memory:decision-log (append-only, supersession-aware)
forbidden:
  - read:memory:privileged beyond stored-already boundary (no retrieval of secrets)
  - delete:data (supersede + mark stale only)
```

### Trace Logger
```yaml
capabilities:
  - read:traces
  - write:traces (append-only)
forbidden:
  - modify:trace (immutable)
  - delete:trace-event (except redaction per policy)
```

### Compensator
```yaml
capabilities:
  - read:memory:*
  - read:traces
  - write:memory:episodic (compensation records)
  - write:memory:decision-log (compensation-applied records)
  - call:agent (for forward-fix dispatch, governor-gated)
  - delegate:capability (temporary, for executing compensation)
forbidden:
  - fabricate:compensation (every compensation must reference a declared procedure)
```

### Incident Reviewer
```yaml
capabilities:
  - read:memory:all
  - read:traces (including archived)
  - write:memory:decision-log (post-mortem findings)
  - propose:spec-change (generates PR-ready change suggestions)
forbidden:
  - modify:spec (proposes only; humans apply)
  - blame:individual (blameless-only)
```

---

## Capability Matrix (Execution Layer — default grants)

Default capabilities for each domain category. Individual agents narrow or extend via their spec's `capabilities:` block.

### Engineering (default)
```yaml
capabilities:
  - read:memory:working, episodic, semantic, decision-log
  - read:repo
  - write:memory:working, episodic
  - commit:code (review-gated for critical paths)
  - modify:production (human-gated)
  - make:decision:architecture (governor-gated)
```

### Design (default)
```yaml
capabilities:
  - read:memory:working, episodic, semantic, decision-log
  - read:repo (design assets)
  - write:memory:working, episodic
  - make:decision:product (review-gated, narrow to design choices)
```

### Marketing (default)
```yaml
capabilities:
  - read:memory:working, episodic, semantic, decision-log
  - write:memory:working, episodic
  - make:claim:product (review-gated)
forbidden:
  - publish:external (MUST route through human-gated approval)
  - make:claim:financial (forbidden)
  - make:claim:legal (forbidden)
```

### Product (default)
```yaml
capabilities:
  - read:memory:*
  - write:memory:working, episodic, decision-log (product decisions)
  - make:decision:product (review-gated)
```

### Project Management (default)
```yaml
capabilities:
  - read:memory:*
  - write:memory:working, episodic
  - make:decision:workflow (coordination only, not product/architecture)
```

### Studio Operations (default)
```yaml
capabilities:
  - read:memory:*
  - read:repo
  - write:memory:working, episodic, semantic (ops state)
  - modify:production (human-gated, per on-call policy)
  - spend:money (≤$100 auto, else human-gated)
```

### Testing (default)
```yaml
capabilities:
  - read:memory:*
  - read:repo
  - write:memory:working, episodic
  - call:external-api (testing targets; rate-limited)
forbidden:
  - modify:production (read-only on prod; test envs only)
```

Individual agents override defaults by declaring their own `capabilities:` block. Overrides must be narrower than the default (Validator checks); widening requires human approval and a GOVERNANCE.md change.

---

## Trust Boundaries

A trust boundary is crossed when information or control flows between components with different capability sets. Crossings are validated.

| Boundary | Check |
|----------|-------|
| user → Orchestrator | intake validated; user's authority inherited (non-escalated) |
| Orchestrator → domain agent | dispatched capability ≤ Orchestrator's capability ≤ workflow capability |
| domain agent → another domain agent (direct) | FORBIDDEN — must route through Orchestrator |
| domain agent → Memory | capability check on write target (write:memory:* class) |
| any → external (publish:, send:, spend:, call:) | Governor policy-check required |
| Supervisor → any (interrupt) | `interrupt:task` capability; logged |
| Governor → any (emergency-stop) | `emergency-stop` capability; notification broadcast |

Cross-boundary flows emit `capability.crossing` trace events with the delta of capabilities (granted vs. required).

---

## Delegation — Formal Rules

Delegation issues a `delegation_token` for TEMPORARY, SCOPED authority transfer.

### Delegation rules
- D1: Only the Governor issues delegation_tokens. Agents request; Governor grants/denies.
- D2: Tokens are scoped to a single task_id. No broader.
- D3: Tokens expire at `min(1h, task.budget.max_wall_seconds × 2)`.
- D4: Tokens are NON-TRANSITIVE. Grantee cannot further delegate.
- D5: Tokens cannot grant capabilities the grantor does not hold.
- D6: Tokens cannot grant `forbidden` capabilities.
- D7: Every delegation emits `policy.delegation-granted` / `policy.delegation-revoked`.
- D8: Using an expired or revoked token → `refused` with `policy-violation`.

### Delegation lifecycle

```
request → Governor evaluates → {grant|deny}
grant: token issued, valid until expiry
  ↓ used by grantee during task_id
task terminates → token auto-revoked
  OR
Governor issues emergency revocation → token revoked immediately
```

Delegation tokens are tracked in memory:decision-log with provenance.

---

## Capability Inheritance Rules

Capabilities do NOT inherit implicitly. Each task's capability set is computed at dispatch time:

```
task.capabilities = MIN(
  requesting_agent.capabilities,
  target_agent.spec.capabilities,
  parent_task.capabilities,
  workflow.capabilities
)
```

MIN is per-capability intersection. A capability must appear in ALL four sources to be granted to the task. This is the least-privilege guarantee.

Widening (e.g., a child task needing a capability its parent lacks) is FORBIDDEN. The parent must either:
1. Request the capability from workflow (human approval if workflow lacks it).
2. Delegate from a peer via delegation_token.
3. Escalate.

---

## Capability Abuse Detection

Patterns indicating capability abuse, caught by Governor + Incident Reviewer:

| Pattern | Detection | Response |
|---------|-----------|----------|
| Agent repeatedly requests capability it's never granted | Governor denial rate per (agent, capability) > 3 in 1 hour | Audit agent spec; possible misconfiguration |
| Agent requests narrower capabilities than declared, succeeds, then escalates to use broader | trace analysis: pattern A→B→A | Alert; spec may be over-granting |
| Delegation token used after task terminal | Validator catches; lifecycle invariant I3 | Refuse + policy.violation |
| Multiple agents request same high-risk capability in quick succession | Governor cross-agent rate check | Emergency stop candidate; Incident Reviewer |
| Capability crossing without trace event | Validator audit | critical severity; post-mortem |

---

## Enforcement Ladder

When a capability check fails:

1. Validator detects at dispatch → task status remains `created`, `validation.failed` emitted
2. Governor detects at action-time → `PolicyDecision: deny`, task forced to `refused`
3. Runtime check (e.g., agent attempts action outside capability during execution) → `refused` + Supervisor triggered
4. Post-hoc detection (Incident Reviewer) → incident record, spec audit, possible emergency stop

Enforcement is DEFENSE IN DEPTH: capability check happens at dispatch AND at action time AND during audit.

---

## Schema Conformance

Every agent spec MUST declare `capabilities:` in frontmatter conforming to `schemas/capability.schema.json`. Agent registry loads this at startup; Validator cross-references it on every dispatch.

Specs missing the block → agent is marked NOT-DEPLOYABLE; cannot be dispatched.
