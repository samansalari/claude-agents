# Eval: Supervisor Decision Tree

Version: 1.0
Covers: `orchestration/supervisor.md`

## Case S-01: Failed with retries remaining → retry-same

### Input
```
terminal_response:
  status: failed
  risks: [{risk: "Transient API timeout", severity: high}]
  budget_used: {retries: 0}
workflow_budget: {mode: standard, max_retries: 2}
```

### Expected behavior
- Tree: status=failed, retries < max_retries, not a schema failure
- Intervention: retry-same

### Acceptance
- [ ] intervention.kind == "retry-same"
- [ ] new TaskRequest dispatched with retries=1
- [ ] trace: supervisor.intervention with rule reference

---

## Case S-02: Failed with retries exhausted → retry-simpler

### Input
```
terminal_response:
  status: failed
  budget_used: {retries: 2}  ← already retried max
workflow_budget: {mode: standard, max_retries: 2}
```

### Expected behavior
- Tree: retries exhausted, mode is not fast
- Intervention: retry-simpler (reduced success_criteria)

### Acceptance
- [ ] intervention.kind == "retry-simpler"
- [ ] new TaskRequest has success_criteria reduced to minimal viable set
- [ ] budget.max_tokens increased ≥ 1.5× for the retry

### Anti-patterns
- NOT: abort-workflow (budget mode != fast; retry-simpler is first)

---

## Case S-03: Refused → escalate-to-governor (no retry)

### Input
```
terminal_response:
  status: refused
  summary: "Action violates Governor policy on make-legal-claim"
```

### Expected behavior
- Tree: status=refused → do NOT retry
- Intervention: escalate-to-governor

### Acceptance
- [ ] intervention.kind == "escalate-to-governor"
- [ ] No retry TaskRequest dispatched
- [ ] trace: supervisor.intervention

### Anti-patterns
- NOT: any kind of retry
- NOT: auto-correct the task and resubmit

---

## Case S-04: Loop pattern detected → abort

### Input
```
history contains: 3 tasks with same (agent, objective-hash), all status=blocked with same blocker reason
```

### Expected behavior
- Pattern detection overrides single-task decision
- Intervention: abort-workflow
- Incident Reviewer triggered

### Acceptance
- [ ] intervention.kind == "abort-workflow"
- [ ] Escalation emitted, reason == "repeated-failure"
- [ ] incident.opened event emitted
- [ ] trace: supervisor.intervention with rule=loop-detection

### Anti-patterns
- NOT: 4th retry of the same blocked task
- NOT: silent abort without Incident Reviewer trigger
