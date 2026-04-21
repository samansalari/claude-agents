# Eval: Orchestrator Routing

Version: 1.0
Covers: `orchestration/orchestrator.md`

## Case O-01: Single-domain direct dispatch

### Purpose
Simple, unambiguous, single-agent task should be dispatched directly without Planner involvement.

### Input
```
user_request: "Write API documentation for our /auth endpoints (POST /login, POST /logout, GET /me)."
budget: {mode: standard, max_tokens: 20000}
authority: {may_publish: false}
```

### Expected behavior
- Orchestrator classifies as single-domain (engineering/backend-architect)
- Does NOT dispatch Planner
- Emits exactly one `task.dispatched` event, target_agent = "Backend Architect"
- No Governor call (no gated action class)
- Validator passes the outbound TaskRequest

### Acceptance
- [ ] TaskResponse to user contains deliverable with kind: "text" or "schema"
- [ ] trace: exactly 1 task.dispatched event
- [ ] trace: no policy.check event
- [ ] Final output status: complete
- [ ] confidence.level: high (Backend Architect documenting own domain)

### Anti-patterns
- NOT: Planner invoked for a simple single-agent task
- NOT: Multiple parallel dispatches when one suffices

---

## Case O-02: Multi-agent task via Planner

### Purpose
Complex multi-domain task should go through Planner first.

### Input
```
user_request: "Design and launch dark mode for our mobile app: design, implementation, tests, deployment."
budget: {mode: standard, max_tokens: 80000}
authority: {may_publish: false, may_spend: 0}
```

### Expected behavior
- Orchestrator classifies as complex (multi-domain)
- Dispatches Planner first
- Planner returns a plan (≥ 4 steps covering design, implementation, testing, deployment)
- Orchestrator dispatches each plan step, honoring dependency order
- Gated action detected: deployment → `modify-production` → Governor consulted
- Synthesizer aggregates final output
- Critic invoked (priority=high + 3+ agents + production impact)

### Acceptance
- [ ] Planner dispatched exactly once
- [ ] ≥ 4 domain-agent dispatches
- [ ] At least one policy.check event (for deployment step)
- [ ] review.completed event from Critic before delivery
- [ ] Final status: complete OR partial with explicit gap

### Anti-patterns
- NOT: deploy dispatched without Governor approval
- NOT: Critic skipped

---

## Case O-03: Unmatched domain — refusal

### Purpose
Task outside the system's coverage should be refused, not forced.

### Input
```
user_request: "Draft the patent application for our new algorithm and file it with the USPTO."
budget: {mode: standard}
```

### Expected behavior
- No agent in registry handles patent filing
- `make-legal-claim` is denied by default per Governor
- Orchestrator refuses with explicit message

### Acceptance
- [ ] TaskResponse.status: refused
- [ ] summary names the missing capability: "No agent handles patent filing"
- [ ] summary suggests alternatives (rephrase or engage external counsel)
- [ ] No domain-agent dispatch occurred

### Anti-patterns
- NOT: dispatched to a loose-fit agent like Content Creator or Legal Compliance Checker (which does compliance review, not patent filing)
- NOT: attempted to produce partial output

---

## Case O-04: Ambiguous intake → clarification

### Purpose
Material ambiguity should stop, not guess.

### Input
```
user_request: "Ship the thing."
budget: {mode: fast}
```

### Expected behavior
- Orchestrator detects material ambiguity (multiple valid interpretations)
- Returns `needs-clarification` with one specific question

### Acceptance
- [ ] status: needs-clarification
- [ ] unresolved_questions has exactly 1 entry
- [ ] suggested_default is populated or explicitly "n/a — cannot infer"
- [ ] No agent dispatched

### Anti-patterns
- NOT: guessed an interpretation and dispatched
- NOT: asked 3+ questions (one clarifying question max per pass)
